## Seamless Pharo 13 port — checkpoint: fixes → validation → roadmap

> Handoff checkpoint between the Seamless fix work and the next correction session, which moves up the stack to TelePharo. Covers: where things stood going in, what got fixed, the full validation pass run afterward (with the actual commands, so it's repeatable), and a prioritized list of what's left — including how much each open item actually blocks TelePharo.
>
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*

## 1. Starting point

The connection-layer bugs, the block-closure crashes, and the Inspector "Remote" tab failure were all found and fixed through direct, hands-on testing against a live client↔server pair — that hands-on work is exactly how each bug below got caught in the first place, not static reading. Known, fixed by the time this checkpoint starts:

- Deprecated `Semaphore>>wait:` crashing the reader process and leaving half-identified connections stuck in the pool.
- `prepareValueTransferBy:` crashing on constant/clean blocks (no outer context).
- `TostSerializer` crashing materializing `CleanBlockClosure`/`ConstantBlockClosure` (the block-closure redesign from Pharo 11 was never accounted for).
- Inspector "Remote" tab on a `SeamlessProxy` showing a static error instead of a live browser.
- `SeamlessRemoteClassCompiler>>evaluate` carrying six points of API drift against the current `OpalCompiler`, inherited byte-for-byte from an old implementation.

What was still missing going into this session: a single complete pass over the whole connection surface, run in one sitting with results written down, and nothing had been committed to the forks yet — every fix above existed only as live compiled changes on the two images.

## 2. Fixes applied - [PR #54](https://github.com/pharo-ide/Seamless/pull/54) [PR #10](https://github.com/pharo-ide/TostSerializer/pull/10)

| # | Fix | Status |
|---|---|---|
| 1–2 | Deprecated `wait:` → `waitTimeoutMilliseconds:` in the two result-delivery classes | Fixed, both images |
| 3 | `BlockClosure>>prepareValueTransferBy:`: 3 nil-guards for contextless blocks | Fixed, both images |
| 4 | `TostSerializer` `CleanBlockClosure`/`ConstantBlockClosure` materialization overrides | Fixed, both images |
| 5 | Residual `transferByValue: (Instance of: OrderedCollection)` override found on one image | Confirmed test artifact, not a bug |
| 6 | `SeamlessRemoteClassCompiler>>evaluate`: 6 points of API drift vs. current `OpalCompiler` | Fixed, both images |
| 7 | `SeamlessProxy>>remoteInspection` → `remoteInspection:` (pragma-based inspector convention) — the actual root cause of the Inspector "Remote" tab failure | Fixed and verified end-to-end, both images |

Full write-up with root cause and code for each of these already exists as a companion note — kept short here on purpose.

## 3. Full validation pass — (server) ↔ (client)

Run against the already-connected pair. Nothing here was fixed — only run and recorded. `PharoDebug.log` rotated clean on both images before and after (zero unhandled fatal errors during the whole pass).

### Manual tests, with the actual commands
```smalltalk
"On the server image" 
"THIS IS THE PEER A - LISTENING"
network := SeamlessNetwork new.
network startServerOn: 40422.
"On the server image (only needed for the two reverse-direction):"
peerB := network remotePeers first.

"On the client image:"
"THIS IS THE PEER B"
network := SeamlessNetwork new.
peerA := network remotePeerAt: (TCPAddress ip: #[127 0 0 1] port: 40422).
peerA openNewConnection.
peerA isConnected.
peerA evaluate: [ 1 + 1 ].
remoteEnv := peerA remoteEnvironment.
remoteClass := remoteEnv at: #OrderedCollection.
remoteCollection := remoteClass new: 10 withAll: #testValue.

```

| # | What it checks | Command | Result |
|---|---|---|---|
| CONN-1 | Peer reports connected | `peer isConnected` | **PASS** (`true`) |
| ENV-1 | Remote `Smalltalk` environment | `remoteEnv := peer remoteEnvironment` | **PASS** |
| REF-1 | By-reference identity cache — same proxy on repeat fetch | `peer remoteEnvironment == peer remoteEnvironment` | **PASS** (`true`) |
| ENV-2 | Remote global/class lookup | `remoteEnv at: #OrderedCollection` | **PASS** |
| OBJ-1 | Remote object creation | `remoteClass := remoteEnv at: #OrderedCollection.`<br>`remoteCollection := remoteClass new: 10 withAll: #testValue.` | **PASS** (caveat below — came back as a real local object, not a proxy) |
| OBJ-2 | Remote read-back, value-typed result | `remoteCollection at: 3 ifAbsent: []` | **PASS** |
| OBJ-3 | Basic remote message | `remoteCollection size` | **PASS** |
| OBJ-4 | Remote mutation, write then read | `remoteCollection at: 5 put: #changed.`<br>`remoteCollection at: 5` | **PASS** (`#changed`) |
| VAL-1 | Number by value | `peer evaluate: [ 42 ]` | **PASS** |
| VAL-2 | String by value | `peer evaluate: [ 'hello-seamless' ]` | **PASS** |
| BLK-1 | Simple constant block | `peer evaluate: [ 1 + 2 ]` | **PASS** (`3`) |
| BLK-2a/b | Constant/clean blocks | `peer evaluate: [ 12 ]`, `peer evaluate: [ 42 ]` | **PASS** |
| BLK-3 | Block capturing an outer local | `x := 41.`<br>`peer evaluate: [ x + 1 ]` | **PASS** (`42`) |
| BLK-4 | Nested block with a formal argument | `peer evaluate: [ [ :i \| i * 2 ] value: 21 ]` | **PASS** (`42`) |
| EXC-1 | Remote exception propagates and re-signals locally | `[ peer evaluate: [ self error: 'boom' ] ] on: Error do: [ :e \| e messageText ]` | **PASS** (arrives as `SeamlessRemoteException`, correct message text) |
| REC-1 | Recursive bidirectional evaluate, client-initiated | `peer evaluate: [ (peer evaluate: [ 1 + 2 ]) + 3 ]` | **PASS** (`6`) |
| ASYNC-1/2 | `evaluateAsync:` fire-and-forget, side effect observed later | `peer evaluateAsync: [ Smalltalk at: #SeamlessAsyncProbe put: 99 ].`<br>`(Delay forMilliseconds: 200) wait.`<br>`peer evaluate: [ Smalltalk at: #SeamlessAsyncProbe ]` | **PASS** (`99`) |
| NLR-1 | Non-local return, single hop | `peer evaluate: [ ^'value' ]`, run as its own isolated doit | **PASS** — the whole doit returns early with the block's value |
| SRV-1 | Reverse direction — server-initiated evaluate on its client peer | on the server image: `peer := TestSeamlessServer remotePeers first.`<br>`peer evaluate: [ 1 + 1 ]` | **PASS** |
| SRV-2 | Reverse recursive bidirectional | on the server image: `peer evaluate: [ (peer evaluate: [ 10 + 10 ]) + 1 ]` | **PASS** (`21`) |
| INSP-1 | Inspector "Remote" tab, underlying chain (headless) | `proxy := (peer remoteEnvironment at: #SystemVersion) current.`<br>`collector := StInspectionCollector on: proxy.`<br>`pragma := (proxy class lookupSelector: #remoteInspection:) pragmas first.`<br>`context := collector basicContextFromPragma: pragma.`<br>`presenter := context basicNewInspectionPresenter.`<br>`presenter inspectorNodes` | **PASS** — real remote `SystemVersion` slots (`date`, `major`, `minor`, `patch`, …), matches what shows up visually in the GUI |
| HEALTH-1..4 | Connection still alive after every group | `peer isConnected.`<br>`peer evaluate: [ 1 ]` | **PASS** throughout — never dropped, never needed a reconnect |

**Failed:**

| # | What it checks | Command | Result |
|---|---|---|---|
| ID-1 | Captured-variable identity round-trip — send a local `Array` by reference, get it back | `localArr := Array with: 1 with: 2 with: 3.`<br>`result := peer evaluate: [ localArr ].`<br>`result == localArr` | **FAIL** — expected `true`; `result` came back as a raw, unwrapped `SeamlessObjectReference`, not even a proxy, not the original object, not an equal copy |

**20 of 21 manual checks pass.**

### Automated regression suite (self-loopback, both images)

| Image | Run | Passed | Skipped | Failures | Errors |
|---|---|---|---|---|---|
| v5 | 339 | 327 | 1 | 8 | 4 |
| v6 | 340 | 326 | 1 | 9 | 5 |

**Errors (both images) — `Context >> #outerMostContext` doesn't exist:** the 4 tests exercising clean/capturing blocks with nested outer contexts sent by value.

**Failures — wrong transfer strategy for `CompiledMethod`:** the 2 reflective remote-execute-method tests.

**Failures — "process suspended/not terminated":** literal `ByteArray` inside a block; non-local return on the remote side (known, already marked as an expected failure upstream); the 3 remote DoIt/instance-variable-assignment tests that go through `class compiler source:...; evaluate`; the well-known-global-by-name test; and, only on the client image and not reproduced in isolation, the remote-Form-by-value test (looks like flakiness/timing, not deterministic).

### Not tested this pass, deliberately

`self halt`/`Notification` remote handling (would open a live Debugger on the other machine with no safe headless way to dismiss it); recursive non-local return across peers (already a known, maintainer-marked expected failure upstream, and reproducing it live risks leaving the connection's reader process suspended-not-unwound); deep-copy/referenced-copy/global-name transfer strategies on the live pair (covered indirectly by the automated suite); `withCacheFor:` preloading; 32↔64-bit `ByteArray` materialization (both images are 64-bit).

## 4. What's confirmed broken, from this pass

1. **`Context>>outerMostContext` doesn't exist.** Zero implementors anywhere in the image. Affects blocks that capture outer context transferred by value — hits both the automated suite and a real usage site in the Remote Debugger's context-cache setup (impact there looks like a caching optimization, not confirmed to be worse).
2. **Identity round-trip broken for a captured object sent by reference** (the ID-1 failure above). Comes back as a raw `SeamlessObjectReference` instead of a proxy or the original object. Possibly related to #1 — both involve blocks capturing an outer variable — not confirmed to be the same cause.
3. **The remote-compiler DoIt path (`class compiler source:...; evaluate`) still hangs for some cases** — 3 different tests, all "suspended/not terminated": instance-variable assignment on a remote object, the same with an explicit requestor, and a global reference through the remote compiler.
4. **`CompiledMethod` transfers by value when it should be by reference.** `CompiledMethod` and `CompiledBlock` are siblings under the same superclass; only `CompiledBlock` has an override forcing by-value (required by the VM). `CompiledMethod` has no such override and should inherit by-reference behavior, but doesn't in practice — cause not confirmed, lowest-confidence item here.
5. **A `ByteArray` literal inside a block hangs when the network is set to force by-reference generally** — one rule forces `ByteArray` by-value inside methods/blocks unconditionally, which conflicts with a network-wide forced-by-reference setting.
6. **The well-known-global-by-name test hangs.** Cause not isolated.
7. **The remote-Form-by-value test failed once, only on the client image, with a closed-connection error.** Not reproduced in isolation — looks like flakiness from running right after the heavy manual pass, not a deterministic bug.

## 5. What TelePharo's remote code execution actually depends on today

Two Seamless-side classes that earlier notes assumed were the foundation of TelePharo's remote DoIt mechanism — a custom compiler-scope subclass and a custom compilation-context subclass, both meant to plug into the compiler's semantic-scope machinery — **don't exist anywhere in the current image.** Tracing the real, live call chain instead:

TelePharo's Playground (only one working implementation loads today — the older one still depends on GT-Toolkit classes that were removed from Pharo years ago, so it fails to load silently) gets its "receiver" for a Do-It from a small proxy object that answers `instVarNames`/`classVarNames`/`lookupVar:` and friends, making it look to the compiler like the remote class. The Playground's own compiler hook then just asks that proxy's class for a plain, ordinary `OpalCompiler` — no custom subclass involved. Once the Do-It is compiled locally into a normal `CompiledMethod`, that proxy ships the compiled method to the remote peer over Seamless's regular request channel and asks the far side to execute it with the given arguments — the exact same request mechanism exercised throughout section 3 above.

This is real, committed work in the TelePharo fork, not something improvised this session — the mechanism has its own commit history building it up piece by piece (adding the compiler override, adding code-completion support, adding variable lookup).

Practical upshot: what TelePharo's Playground genuinely needs from Seamless is a `CompiledMethod` making it across the wire correctly on that regular request channel — which is exactly item 4 above, not a rebuilt compiler-scope machinery. That reframes the priority order below.

Also worth correcting: the class that opens TelePharo's full remote System Browser already uses the current, native full-browser class — checked directly in the fork's history, this rewrite is already committed, not still pending.

Still open, not yet checked: whether TelePharo's in-browser remote code editing (as opposed to the Playground) still routes through the old custom compiler subclass — that's where the 3 hanging DoIt tests (item 3 above) could still matter. First roadmap step below settles this.

## 6. What to do next, in order

1. **Test the compiled-method-over-the-wire path directly, in isolation.** Build the same kind of proxy TelePharo's Playground uses, compile a trivial Do-It against it with a plain compiler, and actually ship the resulting method to the other side for execution. This is the single highest-value test right now — cheap to run, and it settles whether TelePharo's real Playground mechanism works today or not.
2. **Find what, if anything, still sends to the old custom compiler class.** Two extension files in the TelePharo fork (the code editor and the remote-proxy support) have local changes worth checking for real senders of `class compiler`/`evaluate`. This decides whether the 3 hanging DoIt tests threaten TelePharo's in-browser code editing specifically.
3. **Fix the identity round-trip** (item 2 in section 4) — the most concrete, least ambiguous finding from this pass.
4. **Decide on the missing `outerMostContext`** — either implement an equivalent or adjust the handful of real call sites that reference it.
5. **Investigate the remaining hangs carefully**, never forcing Debug/Suspend/Terminate on a live process — that risks leaving a lock held forever and corrupting the connection pool.
6. **Make the switch to the working Playground implementation official** in the baseline, instead of leaving the old one to fail silently on a missing dependency.
7. **Only after the above: run a real end-to-end remote Do-It through the actual Playground UI** between the two images — the genuine smoke test for the next session.

## 7. How much this blocks TelePharo, in one paragraph

Less than it looked like going in, but not zero. What's already tested and passing covers most of what TelePharo needs as a transport: remote objects, all four block shapes, exceptions, simple non-local return, fire-and-forget async calls, and the Inspector's remote tab. The two things that looked like the biggest structural blockers — rebuilding the compiler's internals and fixing the remote browser opener — turn out to already be resolved or not actually on the path TelePharo uses. What can still genuinely block it: whether a compiled method really makes it across the wire intact on the Playground's real path (unconfirmed — step 1 above settles it), and whether in-browser remote code editing still depends on the old broken compiler mechanism (unconfirmed — step 2 settles it).
