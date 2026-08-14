## Calypso Pharo 13 port — handoff: fixes → validation → what the next session depended on

> Handoff checkpoint between the Calypso port work and the session that picked up next (Seamless). Covers where things stood going in, what got fixed and how it was verified, what's still open, and how much of it actually mattered for the work that followed.
>
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*

## 1. Starting point

`BaselineOfPharoThings` didn't load at all past Calypso. Fresh loads on Pharo 13 died with real, non-resumable errors — both `BaselineOfCalypso` and `BaselineOfTelePharo` still declared and required dozens of Calypso packages (`Calypso-Browser`, `Calypso-NavigationModel(-Tests)`, `Calypso-SystemQueries`, `Calypso-SystemTools-Core/FullBrowser/QueryBrowser`, and more) that simply don't exist anywhere in the fork's git tree anymore — a fresh clone of the fork physically contains only about 11 package folders. On top of that mismatch, several classes inside those 11 real packages carried stale names from before Pharo 7 started vendoring its own copy of Calypso into the kernel (`ClyContextSelectionStrategy` instead of `...Annotation`, `...TestCase`-suffixed test superclasses that never existed under that name in any checked version), and one class (`ClyUpdateBrowserCommand`) had gone missing entirely, leaving only an orphaned extension file behind.

None of it had been exercised at runtime yet — the loading problems above blocked getting that far.

## 2. Fixes applied - [PR #502](https://github.com/pharo-ide/Calypso/pull/502)

15 problems found and fixed across two rounds: first getting the four Calypso packages TelePharo actually needs to load cleanly (structural/naming issues), then a second round of bugs that only showed up once the tools were actually opened and used live — a process parked inside a block gets browsed, a debugger gets spawned, a class gets edited.

| # | What | Type | Status |
|---|---|---|---|
| 1–3, 10 | 4 classes across the Debugger/ProcessBrowser packages still called `ClyContextSelectionStrategy`/`ClyTabActivationStrategy` where even Pharo 9 already used the `...Annotation` name | Stale internal naming | Fixed |
| 4–7 | 4 test classes in `Calypso-ProcessQueries-Tests` subclassed a `...TestCase`-suffixed superclass name that never existed under that name in any Pharo version checked | Typo/copy error in the fork | Fixed |
| 8 | `ClyUpdateBrowserCommand` had gone missing entirely (only an orphaned extension file remained) | Missing class | Reconstructed from the last-known-good definition — mechanical, its whole API is unchanged in Pharo 13 |
| 9 | `ClyProcessStackTest` was missing an instance variable (`actualObjects`) its own methods already used | Incomplete class declaration | Fixed |
| 11 | `CompiledBlock` doesn't answer 5 selectors (`protocolName`, `protocol:`, `isExtension`, `isLiteralMethod`, `critiques`) that native Calypso code assumes any "method behind a browser item" understands — breaks the instant you browse a process parked inside a block instead of a method | Genuine Pharo 13 kernel gap | Fixed via 5 delegating extension methods on `CompiledBlock`, isolated in the fork's own package — no native class touched |
| 12 | `ClyDebugger` never implemented `navigateSpawnedFullBrowser:`, so spawning a full browser from inside a live debugger crashed | Missing method on a fork-owned class | Fixed, mirroring the sibling `ClyProcessBrowser` implementation |
| 13 | `OCBlockNode` doesn't answer `compiledMethod` (only `OCMethodNode` does), which broke closing an image while a block's source was open in the code editor | Same kernel-gap family as #11, one layer down in the compiler's AST | Fixed with a one-line extension |
| 14 | Both baselines declared dozens of Calypso packages the fork's repository doesn't actually contain | Baseline/repository mismatch | `BaselineOfCalypso` trimmed to its real ~11 packages; `BaselineOfTelePharo`'s three phantom package declarations removed one at a time |
| 15 | `ClyClassChange` — a small class TelePharo's class-editor sync depends on — didn't exist anywhere, native or fork; only an orphaned Seamless-transfer-strategy extension referencing it survived | Real feature lost in an unrelated 944-file bulk-deletion commit, not a Pharo-version API break | Reconstructed verbatim from the original pristine source, plus the missing `attachToSystem` hook it needs |

Full root cause, code, and per-item Pharo-9-vs-13 comparison already exist in a companion note — kept short here on purpose.

## 3. Full validation pass

Two kinds of validation, matching the two kinds of bugs: automated test suites for the packages that have them, and live, hands-on tool usage for everything that doesn't — Calypso's own Browser/Debugger/ProcessBrowser packages carry essentially no test coverage of their own.

### Automated

Run through the test runner against the package names directly:

- `Calypso-ProcessQueries-Tests` (covers items 4, 5, 6, 7, 9) → **80/80 passing**.
- The native suites most exposed to the `CompiledBlock` extension (item 11) — `Calypso-SystemQueries-Tests`, `Calypso-SystemTools-FullBrowser`, `Calypso-SystemPlugins-Critic-Queries-Tests` — run after the fix to catch any regression → **1687/1687 passing combined**.

### Live, by hand

For items 1/2/3/8/10 (renames/reconstruction, no test suite covers them), the check was structural: run the strategy/command lookup that used to raise `doesNotUnderstand:` and confirm it now returns a real instance. For items 11–13 and 15, it took actually using the tools:

- Open `ClyProcessBrowser`, select a process parked inside a block (a timer, a semaphore wait, a `Delay wait` — the single most common state for any idle process), browse its stack, open the method/context editor on that block frame, and run a critique query over a package/class/method scope — all 6 of item 11's crash sites exercised, zero `doesNotUnderstand:`.
- From inside a live `ClyDebugger` on that same process, spawn a full System Browser positioned at the current selection — the crash item 12 fixed.
- With a block's source open in the method/context editor, close the image — the crash item 13 fixed.
- Edit a class through the class editor tool and confirm the editor stays in sync with the change — the feature item 15 restored.

Two spot-checks done directly against the live image, safe to rerun any time:

```smalltalk
"Confirms the reconstructed class is real and in the right package:"
ClyClassChange instanceCount.

"Confirms ClyDebugger genuinely gained the method — returned false before the fix:"
ClyDebugger canUnderstand: #navigateSpawnedFullBrowser:.  "→ true"
```

### Result

A fresh load of `BaselineOfPharoThings` on a clean image completes end to end — every package loads, with only expected, already-triaged warnings left over (dead references to an old, already-abandoned remote-scripting path). First time in the project a load had gotten this far unattended.

## 4. What's still open

- **The 944-file bulk-deletion commit that dropped `ClyClassChange` was never reviewed file by file.** Only that one casualty has actually been found and confirmed, and only because a load-time warning happened to surface it — nothing guarantees it's the only one. The method that found it works: confirm the symbol genuinely doesn't exist anywhere live, check whether the pristine upstream clone had it and what it did, reconstruct it if it's a real TelePharo-specific feature. Worth repeating as more of Calypso's functionality gets exercised.
- **Functional verification of items 12, 13, and 15 stopped at "the crash is gone."** Actually spawning a full browser from `ClyDebugger` and confirming it lands on the right selection, closing an image with a block-context editor open and confirming nothing corrupts on restart, editing a class with its editor open and watching it stay in sync end-to-end — none of these were pushed past "no error" toward confirming the feature genuinely behaves right.
- **Whether any of this actually round-trips over a live remote connection was completely unknown at this point** — no real two-image Seamless connection had been tested yet at all.

## 5. What the work that came next actually depended on

Two direct links connect this work to what followed. First, the reconstructed `ClyClassChange`, along with roughly 30 sibling classes (`ClyMethodChange`, `ClyPackageChange`, `ClyQuery`, and others), all override the default remote-transfer behavior to force a real copy across the wire instead of a proxy — the same design decision, for the same reason, later confirmed independently on the transport side for `ByteArray`:

```smalltalk
ByteArray>>seamlessDefaultTransferStrategy
	"Raw binary data should always be transferred as a real copy, never as
	 a remote reference/proxy..."
	^SeamlessTransferStrategy defaultByValue
```

Same pattern, confirmed on both sides independently — small, value-like objects transfer by value, proxies are reserved for things with real remote-side state.

Second, and more direct: the last open item here was explicitly that a real end-to-end connection test, client and server on two separate images, had never been run in the whole project. That's exactly what the next session picked up and closed — a full manual and automated pass against a real client↔server pair, run for the first time. With that connection now validated, the class-editor/change-tracking machinery this work restored has since been exercised live over it: the Inspector's remote-object view, which leans on the same pragma-based tooling convention Calypso and the rest of the toolchain share, was driven end-to-end against a live proxy and returned real remote data with no error.

## 6. What's left to do, in order

1. **Push items 12, 13, and 15 from "no crash" to "confirmed correct behavior."** Spawn a full browser from a live `ClyDebugger` and check it lands on the right method; close an image mid-edit on a block and reopen it; edit a class with its editor open and watch the sync actually happen, not just fail to error.
2. **Audit more of the 944 files the bulk-deletion commit touched**, using the same method that found `ClyClassChange`.
3. **Now that a real client↔server connection is validated, re-test the class-editor/change-tracking classes specifically over that live connection**, not just locally — they were fixed and verified before any real remote connection existed to run them through.
4. **Watch the code-editing and browsing paths for the same remote-compiler dependency risk already flagged on the transport side.** If TelePharo's in-browser remote code editing (as opposed to its Playground) still routes through the old custom remote-compiler mechanism, the Calypso classes that drive that editing inherit whatever risk sits there.

## 7. How much this blocked what came next, in one paragraph

Completely, until it didn't. Before these fixes the image couldn't even finish loading past Calypso, so nothing downstream — the transport layer's real connection behavior, any of the higher-level tools — could be tested at all. Once the load completed and the live-usage bugs were cleared, this stopped being a blocker for the rest of the stack; the one thing it explicitly handed forward — an untested real remote connection — became the next session's starting point and got closed there. What's left today isn't blocking anything downstream on its own; it's follow-through (deeper functional verification, finishing the bulk-deletion audit) that's cheap to defer but shouldn't be forgotten once the browser-editing features get exercised harder in the next round of work.
