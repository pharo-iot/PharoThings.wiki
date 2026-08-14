## Fixes to the `pharo-iot/seamless` and `pharo-iot/tostserializer` branch (dev13) for Pharo 13 - [PR #54](https://github.com/pharo-ide/Seamless/pull/54) [PR #10](https://github.com/pharo-ide/TostSerializer/pull/10)

> First end-to-end client↔server test of Seamless in this project (previously only validated by loading). Images: **v5** = server (`TestSeamlessServer`, port 40417), **v6** = client (`TestSeamlessClient3`/`4`), **v1** = read-only pristine reference clone of `pharo-ide/Seamless`/`Calypso` (`Pharo 13.0 - 64bit - v1\pharo-local\iceberg\pharo-ide\`).
>
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*

"Pharo 9" below = last confirmed-matching API version. Local source trees for 9/11/12/13 used for direct comparison where noted.

## Table of all problems

| # | Package | Class | Method | Before | After | Type | Status |
|---|---|---|---|---|---|---|---|
| 1 | Seamless | `SeamlessRequestResultTimelyDelivery` | `waitResult` | `wait: 100 milliSeconds` | `waitTimeoutMilliseconds: 100` | Deprecated API | Fixed, both images |
| 2 | Seamless | `SeamlessRequestResultDelivery` | `waitResult` | `wait: 100 milliSeconds` | `waitTimeoutMilliseconds: 100` | Deprecated API | Fixed, both images |
| 3 | Seamless | `BlockClosure` ext. | `prepareValueTransferBy:` | assumed non-nil outer-context chain (3 spots) | 3 nil-guards | Missing nil-handling | Fixed, both images |
| 4 | TostSerializer | `CleanBlockClosure` ext. | `correctTostMaterializationWith:`, `createTostInstanceWith:`, `writeTostBodyWith:` | not implemented, fell through to broken `BlockClosure` original | 3 no-op/simplified overrides mirroring `FullBlockClosure` | Missing override, post-block-redesign | Fixed, both images |
| 5 | Seamless | `SeamlessNetwork` instance | `transferStrategies` | left overridden by an earlier, unreverted test (forced `OrderedCollection` by-value) | override cleared | Test artifact, not a bug | Resolved |
| 6 | Seamless-NewToolsSupport | `SeamlessRemoteClassCompiler` | `evaluate` | 6 calls to APIs removed/renamed since Pharo 9 | updated to current `OpalCompiler` API | API drift | Fixed, both images |
| 7 | Seamless-NewToolsSupport | `SeamlessProxy` ext. | `remoteInspection` → `remoteInspection:` | 0-arg method (old inspection-pragma convention) | `remoteInspection: aBuilder`, using `aBuilder instantiate: SeamlessRemoteObjectInspection on: self` | API drift | Fixed, applied and verified both images |

## Starting point → final point

Connection layer (1–5): fixed, stable, self-healing. `evaluate:`/`evaluateAsync:` work for all block types. Full regression pass on every scenario in `Seamless-Como-Funciona.md` (creation/manipulation by reference, forced by-value, exceptions, non-local return, recursive evaluate, identity round-trip) — all pass. Sessions/servers closed clean on both images.

Inspector layer (6–7): item 6 is a real, separately-confirmed bug, fixed but **not** the cause of the reported symptom (Inspector "Remote" tab on a `SeamlessProxy` showing a static error instead of a live browser). Actual cause isolated and fixed in item 7: `remoteInspection` used the old zero-arg pragma convention NewTools no longer supports. Reshaped to `remoteInspection: aBuilder`, applied on both images, and verified end-to-end against a live client↔server connection — the presenter now builds cleanly and returns real remote-object data instead of the "no presenter builder" warning.

## Items 1–2: deprecated `Semaphore>>wait:` in two result-delivery classes

**Symptom:** connections handshake fine, then later the reader process crashes with `Error: it should not happen` (`SeamlessTransporter>>readObjectReference:`), or requests silently time out (`SeamlessRequestTimeout`).

**Root cause:** `Semaphore>>wait:` is deprecated; the resulting `Deprecation` isn't auto-resumed outside an interactive debugger prompt, so it aborts mid-call. `SeamlessRequestResultDelivery>>waitResult` is used specifically by `identifyLocalPeerOn:` — when the abort happens there, it fires *before* `ensureIdentity:`, leaving the connection `isOpened: true` / `isIdentified: false`. `BasysConnection>>isValid` only checks socket health, not identification, so the pool keeps reusing the half-identified connection until it crashes the reader process on next use.

**Why it didn't self-heal:** the reader process runs as `[ self incomingDataLoop ] ensure: [ self close ]`. `close` (the actual cleanup) only fires on process *unwind*, not suspension — a debugger opened on the crash leaves the process suspended, not unwound, so the pool stays corrupted until the debug session is **terminated** (not resumed).

**Why two fixes:** fixing `SeamlessRequestResultTimelyDelivery` alone fixed already-identified connections, but every new/reconnecting connection still hit the sibling class in `identifyLocalPeerOn:`. Found only after previously-working scenarios started timing out again.

**Fix (both classes, both images):**
```smalltalk
waitResult
	"Instead of blindly wait for delivery result forever we periodically check the connection status
	and consider the deliver as unavailable when senderPeer is not connected anymore."
	[requestResult isNil and: [ senderPeer isConnected ] ]
		whileTrue: [ synchronizationSemaphore waitTimeoutMilliseconds: 100 ].
	requestResult ifNil: [ SeamlessResultDeliveryUnavailable signal ]
```
Confirmed via `method_compile` → `changeKind: replaced` on both images.

## Item 3: `prepareValueTransferBy:` crashes on blocks with no outer context

**Symptom:** `peer evaluate: [1 + 2]` worked; `peer evaluate: [12]`/`[42]` (constant/clean blocks — legitimately `outerContext == nil`) crashed on the sending side.

**Root cause — `BlockClosure(Seamless)>>prepareValueTransferBy:`, three unguarded nil sends:**
1. `self hasMethodReturn` — only exists on `CompiledBlock`, not `BlockClosure` → needed `self method hasMethodReturn`.
2. `mostOuterContext closure notNil` — sends to nil once the walk reaches a contextless block → needed `mostOuterContext notNil and: [...]`.
3. `aSeamlessTransporter transferByValue: mostOuterContext method` — same, unconditional → needed `mostOuterContext ifNotNil: [...]`.

**Fix:** all three guarded, both images. Verified: `[12]`, `[42]`, `[1+2]`, and an argument-taking block all transfer clean.

## Item 4: TostSerializer materialization crash — stale `startpc` on `CleanBlockClosure`

**Symptom:** after item 3, sending succeeds but the receiver crashes materializing it: `UndeclaredVariableRead: startpc`.

**Root cause:** block-closure representation changed in Pharo 11 (confirmed against local Pharo 9/11 source; Pharo 11 release notes: "Extended Full Blocks and Constant Clock closures support"). Pre-11: `BlockClosure` had `outerContext`/`startpc`/`numArgs`, bytecode inline. Pharo 11+: split into `outerContext`/`compiledBlock`/`numArgs`, three concrete subclasses (`FullBlockClosure`, `CleanBlockClosure`, `ConstantBlockClosure` < `CleanBlockClosure`).

TostSerializer's `BlockClosure>>correctTostMaterializationWith:` does a word-size correction on `startpc` — meaningless post-redesign (no `startpc`; bytecode lives on `compiledBlock`, already handled by Tost's generic `CompiledCode` path). `FullBlockClosure` already has a correct no-op override; `CleanBlockClosure`/`ConstantBlockClosure` never got one and fell through to the broken original.

Checked `origin/pharo9-deprecation-methods` branch — same broken code, no fix there either. Grepped `seamless`/`Ghost`/`Basys` for `startpc`/`CleanBlockClosure`/`ConstantBlockClosure`/`FullBlockClosure` — zero hits outside TostSerializer, confirming the blast radius is contained to it.

**Fix (mirrors `FullBlockClosure`, covers `ConstantBlockClosure` via inheritance):**
```smalltalk
correctTostMaterializationWith: materializedWordSize
	"No difference in binary presentation in 32/64 bit images. Nothing to do."

createTostInstanceWith: aTostTransporter   "class-side"
	^self basicNew: aTostTransporter readPositiveInteger

writeTostBodyWith: aTostTransporter
	aTostTransporter writePositiveInteger: self size
```
Verified: `peer evaluate: [12]` → `12`, `peer evaluate: [1 + 2]` → `3`.

**Not verified:** `CompiledBlock`/`CompiledCode` Tost materialization across word sizes (32↔64-bit) — both images are 64-bit, scenario never arose. Flag before any 32-bit target.

## Item 5: identity round-trip "gap" — test artifact, not a bug

**Symptom:** sending a local `OrderedCollection` and getting it back returned a content-equal but non-identical (`==` false) copy.

**Root cause:** an earlier by-value-transfer test (manual section 9.4) had called `net transferByValue: (Instance of: OrderedCollection)` and never reverted it — this persistently reconfigures the network object itself, so every later test on it silently copied `OrderedCollection`s by value.

**Fix:** `net instVarNamed: #transferStrategies put: SortedCollection new`. Re-ran identity tests (captured-variable and message-argument) — both `true`. No framework defect.

## Regression pass

All manual-documented scenarios pass on both images: creation/manipulation by reference, forced by-value, exception propagation, identity round-trip, recursive bidirectional evaluate, `evaluateAsync:`, simple non-local return. Known, untouched, out-of-scope failure: `testEvaluatingBlockWhichCallRecursiveBlockEvaluationToSenderPeerWithNonLocalReturn` (non-local return through a recursive cross-peer call), marked `<expectedFailure>` upstream.

Sessions closed clean at end of this arc on both images — zero registered peers, zero listening servers, zero stuck debug sessions.

## Item 6: `SeamlessRemoteClassCompiler>>evaluate` — six points of API drift since Pharo 9

**Found via:** Inspector "Remote" tab on a `SeamlessProxy` showing `MessageNotUnderstood: #getSourceFromRequestorSelection` instead of a live browser. (Later shown in item 7 to be an incidental trigger, not the actual cause of the tab failure.)

**Git history (`oliveiraallex/seamless`):**
- `961bc3e` "moved from smalltalkhub" — original pre-2021 inline implementation.
- `bb6fa74` — Marcus Denker <marcus.denker@inria.fr>, 2021-06-17 — rewrote to use `getSourceFromRequestorSelection`/`compileDoit`/`noPattern:`, all valid Pharo 9 `OpalCompiler` API at the time (authored by a Pharo core dev, not a fork mistake).
- `8f8879d` — "Remove previous extensions..."
- `91af5c0` — dionisiydk <dionisiydk@gmail.com>, 2022-12-22 — created `Seamless-NewToolsSupport/SeamlessRemoteClassCompiler.class.st` fresh; method body carried over byte-for-byte from the GTSupport version. The NewTools port migrated the presentation layer but never re-validated the compiler internals against post-Pharo-9 `OpalCompiler`.
- `origin/pharo9-deprecation-methods` branch checked — same broken code, abandoned, not a source of a fix.

**`noPattern:` vs `isScripting:` discrepancy (live image vs. git):** confirmed technically as Pharo's own automatic rewrite mechanism, not manual editing. `OpalCompiler>>noPattern:` self-deprecates via `deprecated:transformWith:` (`Deprecation` < `AutomaticRewriting`), which auto-rewrites call sites when the deprecated selector executes.

**Six drift points, all from the Pharo 11+ `semanticScope`-based compiler redesign:**

1. `getSourceFromRequestorSelection` — removed; caller now configures `source:` before calling `evaluate`. Delete.
2. `compileDoit` → renamed `compile`.
3. Bare `context`/`receiver` ivars — removed. `receiver` survives as computed accessor (`self receiver`); `context` has no getter at all (write-only via `context:`). Real setup site `SpCodeInteractionModel>>compiler` configures `context:`/`receiver:`/`requestor:` on construction — since there's no getter for `context`, fixed to read `self requestor doItContext` instead.
4. `self compilationContext requestor` — `OCCompilationContext` doesn't understand `#requestor`; it's an `OpalCompiler` accessor. Fixed to `self requestor`.
5. `self compilationContext failBlock` — same pattern. Fixed to `self failBlock`.
6. `SyntaxErrorNotification` → renamed `OCSyntaxErrorNotice`.

Plus: `self logDoIt` doesn't exist. Modern equivalent, from `OpalCompiler>>evaluate`'s own tail: `self logged == true ifTrue: [ self semanticScope announceDoItEvaluation: source by: self class codeSupportAnnouncer ]`.

**Fix (both images):**
```smalltalk
evaluate
	| value doItContext |
	self isScripting: true.
	doItContext := self requestor doItContext.
	self class: (doItContext
			 ifNil: [ self receiver remoteClass ]
			 ifNotNil: [ doItContext compiledCode methodClass ]).
	compilationContext productionEnvironment: self class environment.
	value := [
		self receiver
			withArgs: (doItContext ifNil: [ #(  ) ] ifNotNil: [ { doItContext } ])
			executeMethod: self compile ]
		on: OCSyntaxErrorNotice
		do: [ :exception |
			self requestor
				ifNotNil: [
					self requestor
						notify: exception errorMessage , ' ->'
						at: exception location
						in: exception errorCode.
					self failBlock value ]
				ifNil: [ exception pass ] ].
	self logged == true ifTrue: [
		self semanticScope announceDoItEvaluation: source by: self class codeSupportAnnouncer ].
	^ value
```

**Side note:** the debug repro panel (`StInspectionContext>>debugInspectorPresenter:`) prepends a literal string line before real temp-var declarations (`| collector pragma context |`). Selecting from line 1 and executing raises `variable expected in assigment` — Smalltalk requires temp declarations to be the first statement. Select from line 2 onward.

**Status:** applied, compiled on both images, matches source above. Verified via `method_compile` (`changeKind: replaced`) and headless `image_evaluate`. Did **not** fix the Inspector "Remote" tab symptom — see item 7.

## Item 7: actual root cause of the "Remote" tab failure

**Reproduced headlessly** (client v6 ↔ server v5, restarted on port 40417), walking `StInspectionContext`'s own internal call chain:
1. `collector := StInspectionCollector on: self` — ok.
2. `pragma := (SeamlessProxy lookupSelector: #remoteInspection) pragmas first` — ok.
3. `context := collector basicContextFromPragma: pragma` — ok.
4. `context basicNewInspectionPresenter` — **fails**: `Warning: Inspections made without presenter builder are no longer supported...`

Confirms item 6's fix was a real bug but an incidental trigger, not the cause — it was only reached because the debug repro snippet's own `self` binds to the proxy, routing that snippet's compilation through `SeamlessRemoteClassCompiler`.

**Root cause (`StInspectionContext`, current NewTools):**
```smalltalk
basicNewInspectionPresenter: aBuilder
	^ self methodSelectorNeedsBuilder
		ifTrue: [ self inspectedObject inspectorPerform: self methodSelector with: aBuilder ]
		ifFalse: [
			Warning signal: 'Inspections made without presenter builder are no longer supported...'.
			^ nil ]

methodSelectorNeedsBuilder
	^ self methodSelector last = $:
```
`remoteInspection` (`SeamlessProxy.extension.st`, `Seamless-NewToolsSupport`) is a **zero-argument** method — selector doesn't end in `:`, so `methodSelectorNeedsBuilder` is false and the Inspector refuses to build the presenter. Confirmed against a known-working sibling using the modern convention:
```smalltalk
inspectionMeta: aBuilder
	<inspectorPresentationOrder: 999 title: 'Meta'>
	^ aBuilder instantiate: StMetaBrowserPresenter on: self
```
`SeamlessRemoteObjectInspection` itself (< `GHGhostRawInspection` < `StRawInspectionPresenter`, same base the "Raw" tab uses) is fine — tested headlessly against a live proxy, `inspectorNodes`/`setAttributeTable` work correctly. The bug is purely in how `remoteInspection` is declared, not in what it builds.

**Invocation mechanism (how a new `xxx: aBuilder` method gets called with nothing referencing it by name):** NewTools discovers inspection methods reflectively via `Pragma allNamed:from:to:`, scanning for `<inspectorPresentationOrder:title:>` regardless of method name/arity, then invokes through `ProtoObject>>inspectorPerform:with:` (primitive 83 — a reflective send that works even on `SeamlessProxy`'s `superclass: nil` Ghost object). No call site needed; same mechanism already invokes `inspectionMeta:`.

**Fix, applied on both images:**
```smalltalk
remoteInspection: aBuilder
	"This is the most basic presentation showing the state of the object"
	<inspectorPresentationOrder: 1000 title: 'Remote'>
	^ aBuilder instantiate: SeamlessRemoteObjectInspection on: self
```
Applied via `method_selector_update` (reshape `remoteInspection` → `remoteInspection:`, arg `aBuilder`, `force: true` — the only warning was the expected "no senders understand the new selector yet," harmless before the fix exists), then `method_compile` to correct the body to use `aBuilder instantiate:on:` instead of the old bare `SeamlessRemoteObjectInspection on: self`.

**Verified end-to-end**, reproducing the same call chain as the original diagnosis, against a live client↔server connection (v6 client reconnected to v5's server, restarted on port 40417):
```smalltalk
| peer proxy collector pragma context presenter |
peer := TestSeamlessClient3 remotePeers first.
proxy := (peer remoteEnvironment at: #SystemVersion) current.
collector := StInspectionCollector on: proxy.
pragma := (proxy class lookupSelector: #remoteInspection:) pragmas first.
context := collector basicContextFromPragma: pragma.
presenter := context basicNewInspectionPresenter.
```
`presenter` now returns `a SeamlessRemoteObjectInspection` — no `Warning`. Confirmed it's not just constructing empty: `presenter inspectorNodes` returns the real remote object's slots (`date`, `highestUpdate`, `type`, `major`, `minor`, `patch`, `suffix`, `build`, `commitHash` — the actual instance variables of the remote `SystemVersion current`), each wrapped correctly as a `SeamlessInspectorRemoteSlotNode`.

**Status: fixed and verified on both images**, headlessly, end-to-end through the real Inspector construction path. Not separately confirmed via an actual GUI screenshot (no visual tool available against these MCP-connected images), but every step of the mechanism NewTools itself uses to render the tab — pragma discovery, context construction, presenter construction, node population — was exercised directly and returns correct data with no error, which is the full chain the GUI itself calls into.

## Old GTTools-era Seamless inspection code — reference only

Read from the pristine `pharo-ide/Seamless` clone (v1). `Seamless-GTSupport/SeamlessObjectVariablesBrowser` — read-only table browser, roughly equivalent to today's `SeamlessRemoteObjectInspection`. `SeamlessProxy.extension.st` (GT era) had `gtInspectorRawIn:` (`<gtInspectorPresentationOrder: 10>`, plain Inspector — ancestor of today's "Remote" tab) and `gtDebuggerEvaluatorIn:` (`<gtDebuggerPresentationOrder: 10>`, genuinely interactive evaluator via `SeamlessRemoteScriptPresentation`, but **Debugger-scoped only**).

Confirms: interactive remote evaluation was never a plain-Inspector feature, so its absence today isn't a regression. Only support classes (`SeamlessRemoteScriptResult`, `SeamlessRemoteWorkspaceVariable`) survived the NewTools port — the actual presenter (`SeamlessRemoteScriptPresentation`/`Renderer`) was never ported. Building it in the Inspector would need fresh NewTools/Spec2 work, not reactivation.

## What still needs to be done

- Visually confirm item 7's fix by actually opening the Inspector GUI on a `SeamlessProxy` and selecting the "Remote" tab — everything below the GUI layer is now verified, but the rendered tab itself has not been screenshotted/eyeballed.
- Not verified: `CompiledBlock`/`CompiledCode` Tost materialization across word sizes (32↔64-bit).
- Out of scope, known upstream gap: recursive non-local-return test, `<expectedFailure>`.
- Deferred: WiringPi/Firmata fixes, TlpPlayground2 activation.
- **Nothing committed yet.** All seven fixes (items 1–4, 6, 7; item 5 needed no code change) exist only as live compiled changes on v5/v6. No commits made against `oliveiraallex/seamless` or `oliveiraallex/TostSerializer`.
- Unaudited risk: item 6 showed one method can accumulate several compounding points of drift across Pharo compiler redesigns without being caught until actually exercised. No systematic sweep of the rest of `Seamless-NewToolsSupport`/`Seamless-GTSupport` against current APIs has been done — items 6 and 7 were found only because real usage surfaced them.
