## Fixes to the `pharo-ide/Calypso` branch (dev13) for Pharo 13 - [PR #502](https://github.com/pharo-ide/Calypso/pull/502)

> Reference document for every problem found and fixed while porting Calypso to Pharo 13.1.0SNAPSHOT, covering the full arc: loading `Calypso-ProcessQueries`, `Calypso-ProcessQueries-Tests`, `Calypso-SystemTools-Debugger` and `Calypso-SystemTools-ProcessBrowser`; runtime bugs found afterwards while actually using `ClyProcessBrowser` and `ClyDebugger` on live processes; a structural mismatch between both `BaselineOfCalypso` and `BaselineOfTelePharo` and what the fork's git repository actually contains; and a class that had gone missing from the fork during an earlier, unrelated bulk-deletion commit and had to be reconstructed. As of this session, `BaselineOfPharoThings` loads completely on a fresh Pharo 13.1.0SNAPSHOT image — every package loads, and only a small number of expected, non-blocking warnings remain (covered at the end of this document).
> 
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*


Where relevant, "Pharo 9" refers to the last version where `pharo-ide/Calypso` (the external, TelePharo-tailored project this fork descends from) is confirmed to have worked as intended, before Pharo's own kernel began vendoring its own copy of Calypso starting around Pharo 7. It's important to keep in mind throughout this document that `pharo-ide/Calypso` is not a generic, drop-in-replaceable dependency — it's a package built specifically to support TelePharo's remote-browsing features. Anything present there but absent from native Pharo 13 Calypso is not automatically dead weight; it may be a TelePharo-specific feature that needs to travel with the port rather than being dropped for convenience.

## Table of all 15 problems

| # | Package | Class | Definition/Method | Before | After | Type | Comparison with Pharo 9 |
|---|---|---|---|---|---|---|---|
| 1 | Calypso-SystemTools-Debugger | `ClyDebuggerStackContext` | `class >> selectionStrategy` | `ClyContextSelectionStrategy for: ClyDebugger selectionType: Context` | `ClyContextSelectionStrategyAnnotation for: ...` | Rename | `ClyContextSelectionStrategy` never existed as a standalone class, not even in Pharo 9 — only the `...Annotation` name is used, which has been the real class all along. |
| 2 | Calypso-SystemTools-ProcessBrowser | `ClyProcessContextOfProcessBrowser` | `class >> selectionStrategy` | `ClyContextSelectionStrategy for: ClyProcessBrowser selectionType: Process` | `ClyContextSelectionStrategyAnnotation for: ...` | Rename | Same pattern as item 1, in a different class. |
| 3 | Calypso-SystemTools-Debugger | `ClyMethodContextEditorToolMorph` | `class >> browserTabActivation` | `ClyTabActivationStrategy for: Context asCalypsoItemContext` | `ClyTabActivationStrategyAnnotation for: ...` | Rename | In Pharo 9, `ClyTabActivationStrategy` already existed, but as a **deprecated shim** (`class >> isDeprecated [ ^true ]`), subclass of `...Annotation`. The shim was removed later; only the real class remains. |
| 4 | Calypso-ProcessQueries-Tests | `ClyAllProcessesQueryTest` | class definition (`#superclass`) | `ClyTypedQueryTestCase` | `ClyTypedQueryTest` | Rename | Checked against Pharo 9: the base class was already named `ClyTypedQueryTest`, without "Case". The "TestCase" suffix does not exist in any version checked — a typo/copy error in the fork itself, not an API drift. |
| 5 | Calypso-ProcessQueries-Tests | `ClyActiveContextOfProcessesQueryTest` | class definition | `ClyTypedQueryTestCase` | `ClyTypedQueryTest` | Rename | Same case as item 4. |
| 6 | Calypso-ProcessQueries-Tests | `ClyProcessStackTest` | class definition | `ClyBrowserQueryResultTestCase` | `ClyBrowserQueryResultTest` | Rename | Confirmed against Pharo 9: the class was already named `ClyBrowserQueryResultTest`. |
| 7 | Calypso-ProcessQueries-Tests | `ClySortProcessByPriorityFunctionTest` | class definition | `ClySortFunctionTestCase` | `ClySortFunctionTest` | Rename | Confirmed against Pharo 9: the class was already named `ClySortFunctionTest`. |
| 8 | Calypso-SystemTools-ProcessBrowser | `ClyUpdateBrowserCommand` | entire class | did not exist (only an orphaned `.extension.st` with class-side methods) | class recreated: superclass `ClyBrowserCommand`, methods `defaultMenuIconName`, `defaultMenuItemName`, `execute` | Reconstruction | The only item in 1–11 that isn't a rename — a genuine removal. Recreated from the original Pharo 9 definition. Every API it uses (`ClyBrowserCommand`, `CmdContextMenuActivation byRootGroupItemFor:`, `ClyToolbarActivation byRootGroupItemOrder:for:`, the `defaultMenuIconName`/`defaultMenuItemName` hooks) is unchanged in Pharo 13 — a mechanical reconstruction, no API adaptation needed. |
| 9 | Calypso-ProcessQueries-Tests | `ClyProcessStackTest` | class `#instVars` | instVars `process`, `contexts` (missing `actualObjects`) | added `actualObjects` | Missing instance variable | Found during reconstruction: the methods `buildStackFrom:` and `testIncludesAllContextsWhenTheyFitInCache` use `actualObjects`, but it was never declared — not in the fork, not in any superclass, not even in Pharo 9 (Pharo 9's `ClyBrowserQueryResultTest` only has `cursor`/`items`). An incomplete class declaration, not previously catalogued. |
| 10 | Calypso-SystemTools-ProcessBrowser | `ClyStackContextOfProcessBrowser` | `class >> selectionStrategy` | `ClyContextSelectionStrategy for: ClyProcessBrowser selectionType: Context` | `ClyContextSelectionStrategyAnnotation for: ...` | Rename | Same bug as items 1/2, found in a third class while reconstructing ProcessBrowser — not on the original list. |
| 11 | `CompiledBlock` (native kernel class; extension shipped in `Calypso-SystemTools-ProcessBrowser`) | `CompiledBlock` | `protocolName`, `protocol:`, `isExtension`, `isLiteralMethod`, `critiques` (5 new methods) | none of the 5 existed on `CompiledBlock` | each delegates to the real method: `^self method <original selector>` | Missing behavior on a native class, resolved via extension | Not a fork bug — a genuine Pharo 13 kernel bug (also reproducible on Pharo 11). Found only after everything loaded, while actually opening `ClyProcessBrowser` and navigating a process parked inside a block. |
| 12 | `ClyDebugger` (fork's own class, `Calypso-SystemTools-Debugger`) | `ClyDebugger` | instance method `navigateSpawnedFullBrowser:` | did not exist | delegates to the stack selection, same shape as `ClyProcessBrowser`'s implementation | Missing method on a fork-owned class | Not verified against a Pharo 9 source dump; inferred from the two native siblings that implement the same hook (`ClyFullBrowserMorph`, `ClyQueryBrowserMorph`) plus `ClyProcessBrowser`'s own implementation. |
| 13 | `OCBlockNode` (native kernel class, `AST-Core`/`OpalCompiler-Core`; extension in `Calypso-SystemTools-Debugger`) | `OCBlockNode` | instance method `compiledMethod` | did not exist | `^self methodNode compiledMethod` | Missing behavior on a native class, resolved via extension | Not verified against Pharo 9; same bug family as item 11 (block AST node vs. method AST node), so plausibly present on earlier versions too, but not confirmed. |
| 14 | `BaselineOfCalypso` (repo `oliveiraallex/Calypso`) and `BaselineOfTelePharo` (repo `oliveiraallex/TelePharo`) | — | `requires:`/`spec package:` declarations | both baselines declared/required dozens of Calypso packages that do not physically exist in the fork's git tree (`Calypso-Browser`, `Calypso-NavigationModel(-Tests)`, `Calypso-SystemQueries`, `Calypso-SystemTools-Core/FullBrowser/QueryBrowser`, etc.) | `BaselineOfCalypso` trimmed to only the ~11 packages that actually exist in the fork; `BaselineOfTelePharo` had its three phantom package declarations/requires removed one at a time as each surfaced | Structural/repository mismatch, not a code bug | Not applicable — this is about the fork repository's own package inventory diverging from its baseline's declarations, unrelated to Pharo 9 vs. 13 API differences. |
| 15 | `ClyClassChange` (fork's own class, `Calypso-SystemTools-Debugger`) + `ClyClassEditorToolMorph>>attachToSystem` (native extension, same package) | `ClyClassChange`, `ClyClassEditorToolMorph` | entire class `ClyClassChange` + instance method `attachToSystem` | `ClyClassChange` did not exist anywhere in the live image (native or fork); only an orphaned `TelePharo-Browser-Server` extension (`seamlessDefaultTransferStrategy`) referenced it | class reconstructed verbatim from the pristine `pharo-ide/Calypso` source, plus the missing `attachToSystem` hook added on `ClyClassEditorToolMorph` | Reconstruction of a TelePharo-specific feature that had been silently dropped by an earlier, unrelated commit | Confirmed present and used in the pristine `pharo-ide/Calypso` clone (image v1, unmodified reference). Absent from native Pharo 13 Calypso by design — it's TelePharo-specific, not a generic Calypso feature, so native Pharo never needed it. |

## Item 11 in detail: `CompiledBlock` does not understand several `CompiledMethod` selectors

Unlike items 1–10 (which were about getting the 4 packages to *load*), item 11 only showed up afterwards, while actually exercising `ClyProcessBrowser`: opening the browser, selecting a process parked inside a block (the single most common state for any idle process — a timer, a semaphore, a `Delay wait`), and browsing its stack triggered `doesNotUnderstand:` repeatedly, one at a time, as each different Calypso code path was exercised.

**Root cause:** several classes in native Calypso (`Calypso-SystemQueries`, `Calypso-SystemTools-Core`, `Calypso-SystemPlugins-Critic-Queries`) assume that "the method behind a browser item" is always a `CompiledMethod`. In practice it can also be a `CompiledBlock` (the block literal inside a method, when the item comes from a live process's stack rather than a class definition). `CompiledBlock` does not implement `protocolName`, `protocol:`, `isExtension`, `isLiteralMethod`, or the Renraku extension `critiques` — all `CompiledMethod`-specific selectors.

**Six confirmed crash sites**, all in native Pharo 13 code (not in the fork):
1. `ClyMethodDefinitionProperty class >> of:` (`Calypso-SystemQueries`)
2. `ClyMethodCodeEditorToolMorph >> updateProtocolAndPackage` — two broken selectors in the same method (`Calypso-SystemTools-Core`)
3. `ClyMethodCodeEditorToolMorph >> setMethodProtocol:` (`Calypso-SystemTools-Core`)
4. `ClyMethodEditorToolMorph >> editProtocolOf:` (`Calypso-SystemTools-Core`)
5. `ClyMethodCodeEditorToolMorph >> applyDecorations` (`Calypso-SystemTools-Core`)
6. `ClyAllCritiqueQuery >> buildResult:` (`Calypso-SystemPlugins-Critic-Queries`) — this one is polymorphic (`each` can be a `Package`, a `Class`, a `CompiledMethod`, or a `CompiledBlock`), so a straight substitution would not have worked here.

**Two approaches considered:**
- *Patch each of the 6 call sites in place* (first attempt) — works, but touches native kernel code spread across 3 different packages, and any new caller in the future would carry the same risk.
- *Implement the missing behavior directly on `CompiledBlock`* (final approach, adopted) — as an extension owned by the fork's own `Calypso-SystemTools-ProcessBrowser` package, without touching any native class:
```
CompiledBlock >> protocolName        ^self method protocolName
CompiledBlock >> protocol: aProtocolName  ^self method protocol: aProtocolName
CompiledBlock >> isExtension          ^self method isExtension
CompiledBlock >> isLiteralMethod      ^self method isLiteralMethod
CompiledBlock >> critiques            ^self method critiques
```
Since `CompiledBlock` already implements `method` (`^self outerCode method`, resolving to the real enclosing `CompiledMethod`) and `CompiledMethod>>method` is polymorphic (`^self`), these 5 lines fix all 6 crash sites at once, without touching any of them — including site 6, which now works again without a conditional, because `CompiledBlock` responds to `critiques` just like the other types. The 6 native methods were reverted to their original state before committing; **the entire fix ended up contained in these 5 new methods, isolated inside the fork's own package**.

## Item 12 in detail: `ClyDebugger` does not understand `navigateSpawnedFullBrowser:`

Found live, not during loading: opening `ClyProcessBrowser`, selecting a process, opening its `ClyDebugger`, then trying to spawn a full System Browser from within the debugger raised `Instance of ClyDebugger did not understand #navigateSpawnedFullBrowser:`.

`navigateSpawnedFullBrowser:` is a hook that `ClyBrowserMorph>>spawnFullBrowser` (native, `Calypso-SystemTools-FullBrowser`) calls on `self` whenever any Calypso browser subclass wants to open a companion full browser positioned at the current selection. Three implementors exist in the live image: `ClyFullBrowserMorph` (native), `ClyProcessBrowser` (fork, `Calypso-SystemTools-ProcessBrowser`), and `ClyQueryBrowserMorph` (native). `ClyDebugger` — also a fork-owned class, in `Calypso-SystemTools-Debugger` — had no implementation at all (`ClyDebugger canUnderstand: #navigateSpawnedFullBrowser:` returned `false` before the fix). `ClyProcessBrowser`'s implementation was mirrored exactly, since `ClyDebugger` uses the same `stackView`-based navigation machinery (same instance-variable name, same `newNavigationView`/`showQuery:` pattern):

```smalltalk
navigateSpawnedFullBrowser: aFullBrowser
	| context |
	context := stackView createSelectionContext.
	context isMethodSelected ifTrue: [
		aFullBrowser selectMethod: context lastSelectedMethod ]
```

Since `ClyDebugger` is a class the fork itself owns (not a native class), this is a plain instance method addition, not an extension — protocol `navigation`, same as `ClyProcessBrowser`'s.

**Status: applied by the user and committed.**

## Item 13 in detail: `OCBlockNode` does not understand `compiledMethod`

Found while closing an image: `ClyMethodCodeEditorToolMorph>>resetASTCache` (native, `Calypso-SystemTools-Core`) runs `cm := ast compiledMethod` as part of an AST-cache cleanup announcement handler. When the tool instance was displaying the source of a **block** (the same "process parked inside a block" scenario as item 11), `ast` is an `OCBlockNode` rather than an `OCMethodNode`, and `OCBlockNode` does not implement `compiledMethod` — only `OCMethodNode` does (`^self propertyAt: #compiledMethod ifAbsent: [nil]`, package `OpalCompiler-Core`).

This is the same conceptual bug family as item 11, one layer down: instead of `CompiledBlock` vs. `CompiledMethod` at the bytecode level, it's `OCBlockNode` vs. `OCMethodNode` at the compiler's AST level. `OCProgramNode` (the common ancestor of both) already implements a recursive `methodNode` accessor (`^parent ifNotNil: [parent methodNode]`) that walks up to the enclosing `OCMethodNode`, and `OCMethodNode>>methodNode` is `^self`. The fix follows the same delegation pattern as item 11:

```smalltalk
compiledMethod
	^ self methodNode compiledMethod
```

Added as an extension on `OCBlockNode`, isolated in the fork's own `Calypso-SystemTools-Debugger` package (protocol `*Calypso-SystemTools-Debugger`) — don't edit native kernel classes in place, keep the fix contained and traceable in the fork.

**Status: applied by the user and committed.**

## Item 14 in detail: both baselines reference Calypso packages the fork repository does not actually contain

Unlike items 1–13, this is not a bug in a class — it's a mismatch between what `BaselineOfCalypso` (the fork's own baseline) and `BaselineOfTelePharo` declare, and what the fork's git repository actually contains.

A fresh clone of `oliveiraallex/Calypso:dev13-1` physically contains only these package folders:

```
BaselineOfCalypso, Calypso-ProcessQueries, Calypso-ProcessQueries-Tests,
Calypso-SystemTools-Debugger, Calypso-SystemTools-ProcessBrowser,
Calypso-SpecBrowser,
Calypso-SystemPlugins-ClassScripts-Queries-Tests,
Calypso-SystemPlugins-FileOut-Browser,
Calypso-SystemPlugins-Monticello-Queries,
Calypso-SystemPlugins-Spotter,
Calypso-SystemPlugins-Traits-Queries-Tests-PExtendingTrait
```

Both baselines assumed a much larger package set existed in this same repository. `BaselineOfCalypso` itself declared the full historical Calypso package set (~50 packages: `Calypso-NavigationModel`, `Calypso-SystemQueries`, `Calypso-SystemTools-Core/FullBrowser/QueryBrowser`, `Calypso-Browser`, dozens of `Calypso-SystemPlugins-*`, etc.) with a transitive `requires:` chain — none of which exist in the tree, producing `KeyNotFound: key '...' not found in Dictionary`, raised from `IceWorkingCopy>>packageNamed:` while Metacello tries to resolve a `spec package:` name against the repository's actual package list. `BaselineOfTelePharo` had the same problem in three separate spots, each found and fixed one at a time as a fresh load hit it:

1. `spec package: 'Calypso-NavigationModel-Tests' with: [ spec repository: 'github://oliveiraallex/Calypso:dev13-1' ]`, required by `Calypso-ProcessQueries-Tests` — package doesn't exist in the fork.
2. `spec package: 'Calypso-Browser' with: [ ... same repository ... ]`, required by `Calypso-SystemTools-ProcessBrowser` — same problem.
3. `spec package: 'Calypso-SystemQueries'`, required directly by `TelePharo-Browser-Server` — found later, via `PharoDebug.log` analysis, after the first two fixes were applied and a fresh load still failed. The log showed a single new `THERE_BE_DRAGONS_HERE` fatal entry with the key `'Calypso-SystemQueries'`, distinct from an earlier, unrelated `Name not found: core` entry belonging to a different project's baseline (`BaselineOfPCRE2`/`BaselineOfMCP`) — confirming this was a genuinely new, distinct problem rather than a repeat of the first two.

None of these missing packages were actually needed: every one of them already ships natively inside a stock Pharo 13 image (confirmed — e.g. `resetASTCache`, the method behind item 13, lives natively in `Calypso-SystemTools-Core`; `ClyTypedQueryTest`/`ClyBrowserQueryResultTest`/`ClySortFunctionTest`, behind items 4–7, already resolve live from a native `Calypso-NavigationModel-Tests` package with no associated external Metacello project — the kernel's own vendored copy, not the fork's).

**The "two classes, same global name" complication.** Diagnosing this was made harder by the fact that `BaselineOfCalypso` exists as two entirely separate classes that happen to share the same global Smalltalk name: one vendored inside the native Pharo 13 kernel (via `pharo-project/pharo`'s own `BaselineOfPharo`), and one inside the external `oliveiraallex/Calypso` fork's own repository. Only one can be bound to the name `BaselineOfCalypso` in the image at any given time — whichever was loaded or compiled last wins. This is why, mid-investigation, searching the live image for "the real" `BaselineOfCalypso` sometimes returned the native version and sometimes the fork's, depending on what had been loaded most recently, and why a byte-for-byte comparison against the native kernel source (`.../STOCK/.../pharo-project/pharo/src/BaselineOfCalypso/BaselineOfCalypso.class.st`) was needed to confirm which one was live before editing it.

**Fixes applied:**

`BaselineOfCalypso` (`oliveiraallex/Calypso`) was rewritten directly in the live image via MCP (`method_compile`), trimming its `baseline:` method down to only the ~11 packages that genuinely exist in the fork's tree, and isolating `Calypso-SpecBrowser`/`Calypso-SystemPlugins-Spotter` into a separate `'Extras'` group outside of `'default'` (since they're optional, not required by the core debugger/process-browser packages). **Status: applied via MCP, confirmed committed by the user.**

`BaselineOfTelePharo` (`oliveiraallex/TelePharo`) had all three phantom package declarations and their matching `requires:` removed — `Calypso-NavigationModel-Tests`/`Calypso-Browser` in one pass, `Calypso-SystemQueries` (plus the `requires:` on `TelePharo-Browser-Server`) in a second pass once the `PharoDebug.log` evidence came in. **Status: applied and committed by the user (both fixes confirmed).**

## Item 15 in detail: `ClyClassChange` and `ClyClassEditorToolMorph>>attachToSystem`

After the `Calypso-SystemQueries` baseline fix was applied, the next fresh load produced a new symptom — not a hard `Error`, but a resumable Monticello **Warning**: `Package TelePharo-Browser-Server depends on the following classes: ClyClassChange`.

This is a structurally different situation from `KeyNotFound`. `MCPackageLoader>>warnAboutDependencies` (`self notify: self dependencyWarning`) fires when a package's method definitions reference classes that aren't part of the current load transaction's known package set. Unlike `Dictionary>>errorKeyNotFound:` (a real, non-resumable `Error` that halts the whole load), this Warning is resumable — Monticello isolates the affected definitions into `unloadableDefinitions` and proceeds to apply everything else normally. Clicking "Proceed" is safe whenever the target class genuinely doesn't exist and there's nothing left to reconcile — but that assumption had to be checked first, not assumed.

`class_search` for `ClyClassChange` returned zero results anywhere in the live image — neither native Pharo 13 nor the fork. The only trace left was an orphaned old-format Monticello extension file, `TelePharo-Browser-Server.package/ClyClassChange.extension/instance/seamlessDefaultTransferStrategy.st`:

```smalltalk
*TelePharo-Browser-Server
seamlessDefaultTransferStrategy
	^SeamlessTransferStrategy defaultByValue
```

The first hypothesis — that this was simply obsolete, safe to discard — was wrong, and was corrected directly: a class referenced by a real extension method doesn't just vanish for no reason, and the initial assumption skipped the step of checking whether it used to be real and used. Following that correction, the pristine `pharo-ide/Calypso` clone (image v1, `iceberg/pharo-ide/Calypso/src/Calypso-SystemQueries/ClyClassChange.class.st` — an unmodified copy of the original upstream source, never touched by any port work) was read directly, and it settled the question:

```smalltalk
"
I represent all possible changes with class.
I am used to subscribe with single subscription to any changes related to classes.
So you can write code like this:

	SystemAnnouncer uniqueInstance when: (ClyClassChange of: MyClass) do: [ :ann | ann logCr ].

I provide more general subscription logic than subscribing on base ClassAnnouncement class. Many other events can be also related to class changes like renaming package or running class tests. They are not covered by ClassAnnouncement hierarchy.
I reuse logic of queries how they detect that their result is affected by system changes:

	ClyClassChange>>handlesAnnouncement: anAnnouncement
 		^anAnnouncement affectsClass: affectedClass

I am used by class editor tools to be updated when editing class is changed.

Internal Representation and Key Implementation Points.

    Instance Variables
	affectedClass:		<Class>
"
Class {
	#name : #ClyClassChange,
	#superclass : #Object,
	#instVars : [ 'affectedClass' ],
	#category : #'Calypso-SystemQueries-Domain'
}

ClyClassChange class >> of: aClass [ ^self new affectedClass: aClass ]
ClyClassChange >> affectedClass [ ^affectedClass ]
ClyClassChange >> affectedClass: anObject [ affectedClass := anObject ]
ClyClassChange >> handlesAnnouncement: anAnnouncement [ ^anAnnouncement affectsClass: affectedClass ]
```

A real class, with a real purpose. The same pristine clone's `ClyClassEditorToolMorph.class.st` (in `Calypso-SystemTools-Core`) showed exactly how it was consumed:

```smalltalk
attachToSystem
	browser system when: (ClyClassChange of: editingClass) send: #triggerUpdate to: self
```

Cross-checked against the current native Pharo 13 `ClyClassEditorToolMorph` (`STOCK` image): `attachToSystem` doesn't exist there at all — only `detachFromSystem` remains. So this feature is absent from Pharo 13 both natively and in the current fork.

**Why this is a legitimate reconstruction, not dead code to discard.** `pharo-ide/Calypso` is a package built specifically for TelePharo, not a generic dependency. `ClyClassChange`'s only job is exactly the kind of thing TelePharo needs and native Calypso doesn't: a single-subscription way to be notified when a specific class changes, used to keep a class editor tool's UI in sync. That's why it doesn't exist in native Pharo 13 Calypso (and possibly never existed in native Pharo 9 Calypso either) — it's not a generic Calypso feature, it's a TelePharo-tailored one. Since the port's goal is to bring every TelePharo feature across, not just whatever native Pharo 13 happens to already cover, discarding this class simply because native Calypso doesn't need it would have quietly dropped a real feature.

**How it disappeared.** It didn't happen during this session's package-trimming work (item 14) — that only touched `BaselineOfCalypso`'s declarations, not its `Calypso-SystemQueries` package. Git archaeology on the fork (`git log --all --diff-filter=D --summary -- '**/ClyClassChange*'`) traced the deletion to a single commit, `b27e2d3b` ("Fixed packages to compatibility Pharo 13"), authored by the user before this session began, which deleted 944 files in one bulk operation while trimming the fork down for Pharo 13 compatibility — evidently without an individual per-file review. `ClyClassChange` was one of its casualties.

**Two native siblings prove the underlying pattern still works unmodified in Pharo 13 today** — `ClyMethodCodeEditorToolMorph` and `ClyPackageRichTextCommentEditorToolMorph` both still implement their own `attachToSystem`, subscribing to their own respective `Cly*Change` announcement types with the exact same `browser system when: ... send: #triggerUpdate to: self` shape. This confirmed the reconstruction would be mechanical, not speculative.

**Reconstruction applied:**

```smalltalk
"New class, Calypso-SystemTools-Debugger, tag 'TelePharo Support'"
Class {
	#name : #ClyClassChange,
	#superclass : #Object,
	#instVars : [ 'affectedClass' ],
	#category : #'Calypso-SystemTools-Debugger'
}

ClyClassChange class >> of: aClass [ ^self new affectedClass: aClass ]
ClyClassChange >> affectedClass [ ^affectedClass ]
ClyClassChange >> affectedClass: anObject [ affectedClass := anObject ]
ClyClassChange >> handlesAnnouncement: anAnnouncement [ ^anAnnouncement affectsClass: affectedClass ]
```

```smalltalk
"Extension, protocol *Calypso-SystemTools-Debugger, on native ClyClassEditorToolMorph"
attachToSystem
	browser system when: (ClyClassChange of: editingClass) send: #triggerUpdate to: self
```

The class was added by the user via the System Browser; the extension method was added the same way once it was clarified that it needed to be compiled directly on the native `ClyClassEditorToolMorph` class with the `*Calypso-SystemTools-Debugger` protocol prefix (not a new class, not a class-side method) for it to register as an extension owned by the fork's package rather than a modification to the native package itself. Both pieces were verified live afterwards (`class_get`/`method_get` matched the proposed source exactly).

**Status: applied and verified live; commit message provided; commit status pending final confirmation from the user.**

### The `b27e2d3b` bulk-deletion commit — residual risk

Since `ClyClassChange` was a genuine, real casualty of a 944-file bulk deletion that was never reviewed file-by-file, it's reasonable to expect it might not be the only one. No systematic sweep of the other 943 deleted files against their actual usage has been performed — item 15 was found only because a load-time Warning happened to surface it. The established methodology for handling any future case from the same commit: (a) `class_search`/`method_implementor_search` to confirm the symbol genuinely doesn't exist anywhere in the current image; (b) check the pristine `pharo-ide/Calypso` clone (image v1, untouched reference) to see whether it existed there and what it did; (c) if it existed and had real use, reconstruct it isolated in the fork's own package, following the TelePharo-specific-feature principle established above; if it never existed or is genuinely redundant with what native Pharo 13 already provides, leave it out and document why.

## Seamless PR #53 and the `seamlessDefaultTransferStrategy` pattern

The orphaned `ClyClassChange.extension` found while investigating item 15 (`seamlessDefaultTransferStrategy` → `SeamlessTransferStrategy defaultByValue`) is an instance of a broader, pre-existing pattern in `TelePharo-Browser-Server`: roughly 30 extension methods across classes like `ClyMethodChange`, `ClyPackageChange`, `ClyClassChange`, `ClyQuery`, etc., all overriding `Object>>seamlessDefaultTransferStrategy`.

By default, `Object>>seamlessDefaultTransferStrategy` returns `SeamlessTransferStrategy defaultByReference` — meaning that when an object of that class crosses the Seamless remote boundary, it becomes a remote proxy rather than a real local copy. For small, value-like, effectively-immutable objects (which is exactly what these `Cly*Change`/`ClyQuery` value objects are — they just wrap a reference to a class/package/etc. and carry no meaningful remote state of their own), proxying by reference is wasteful and can cause unwanted round-trips or deadlocks. Overriding it to `defaultByValue` makes these objects transfer as real copies instead.

This is the exact same fix pattern the user independently applied to `ByteArray` in `pharo-ide/Seamless` PR #53 — `ByteArray` is another small, value-like type that should transfer by value rather than by reference, for the same underlying reason. The relationship confirms that the `ClyClassChange` extension wasn't an isolated one-off: it's part of a consistent, intentional TelePharo/Seamless design decision (small value objects transfer by value), applied consistently across ~30 classes in the fork, of which `ClyClassChange` was simply the one whose *class itself* had gone missing (via `b27e2d3b`) while its transfer-strategy extension survived as an orphan.

## Pharo 9 comparison detail (items 1–8)

This section preserves the original, more granular Pharo 9 source comparison performed for the first 8 renaming/reconstruction items, using the Pharo 9 source tree (`pharo-source/pharo-Pharo9/src/Calypso-Browser`, `Calypso-NavigationModel-Tests`) and the live Pharo 13 image (v3) as references.

**Items 1–2 — `ClyContextSelectionStrategy` → `ClyContextSelectionStrategyAnnotation`.** In Pharo 9, `ClyContextSelectionStrategyAnnotation` already existed in `Calypso-Browser` as the real class (subclass of `ClassAnnotation`). No separate `ClyContextSelectionStrategy.class.st` file was found in the copied packages — only a usage reference inside `ClyBrowserDialogContext.class.st`. The "short" name never was a standalone class, even in Pharo 9; the correct pattern was already the `...Annotation` name. Confirmed live in Pharo 13: `ClyContextSelectionStrategyAnnotation` is present and functional. Conclusion: not an API break between versions — a name that never existed as a standalone class in the first place.

**Item 3 — `ClyTabActivationStrategy` → `ClyTabActivationStrategyAnnotation`.** In Pharo 9, `ClyTabActivationStrategy.class.st` existed, but already as a deprecated shim:
```smalltalk
Class {
    #name : #ClyTabActivationStrategy,
    #superclass : #ClyTabActivationStrategyAnnotation,
    #category : #'Calypso-Browser-Tabs'
}
ClyTabActivationStrategy class >> isDeprecated [ ^true ]
```
`ClyTabActivationStrategyAnnotation` (the real class) also already existed in Pharo 9. In Pharo 13, the deprecated shim no longer exists (removed, as expected of a deprecation that had already been active for two versions) — only `...Annotation` remains. Same pattern as items 1–2: the "original call" already pointed, in practice, at the `Annotation` class (the shim only redirected to it).

**Items 4–7 — `Calypso-ProcessQueries-Tests`: `...TestCase` suffix → `...Test`.** `ClyAllProcessesQueryTest` and `ClyActiveContextOfProcessesQueryTest` had superclass `ClyTypedQueryTestCase` (should be `ClyTypedQueryTest`); `ClyProcessStackTest` had superclass `ClyBrowserQueryResultTestCase` (should be `ClyBrowserQueryResultTest`); `ClySortProcessByPriorityFunctionTest` had superclass `ClySortFunctionTestCase` (should be `ClySortFunctionTest`). Checked directly against Pharo 9's `Calypso-NavigationModel-Tests`: the three base classes were already named `ClyTypedQueryTest`, `ClyBrowserQueryResultTest`, `ClySortFunctionTest` — without the "TestCase" suffix. No `ClyTypedQueryTestCase`/`ClyBrowserQueryResultTestCase`/`ClySortFunctionTestCase` class exists anywhere in the copied Pharo 9 source. Important conclusion: this is **not** API drift between Pharo 9 and Pharo 13 (no version-to-version rename occurred) — the "TestCase"-suffixed name appears to never have existed in any checked version, most likely a typo/copy error within the fork itself, not a reference to a once-valid older API.

**Item 8 — `ClyUpdateBrowserCommand`, entirely absent.** Only an orphaned `.extension.st` remained (`Calypso-SystemTools-ProcessBrowser/ClyUpdateBrowserCommand.extension.st`), adding class-side methods to a class that existed nowhere — not natively, not elsewhere in the fork. The full original Pharo 9 definition (`Calypso-Browser/ClyUpdateBrowserCommand.class.st`):
```smalltalk
Class {
    #name : #ClyUpdateBrowserCommand,
    #superclass : #ClyBrowserCommand,
    #category : #'Calypso-Browser-Commands'
}
ClyUpdateBrowserCommand class >> browserContextMenuActivation [
    <classAnnotation>
    ^CmdContextMenuActivation byItemOf: CmdExtraMenuGroup for: ClyBrowserContext
]
ClyUpdateBrowserCommand >> defaultMenuIconName [ ^#smallUpdate ]
ClyUpdateBrowserCommand >> defaultMenuItemName [ ^'Update' ]
ClyUpdateBrowserCommand >> execute [ browser update ]
```
Every symbol it references was verified live in Pharo 13 and found present and unchanged: `ClyBrowserCommand` (native superclass, `Calypso-Browser`), `CmdContextMenuActivation byItemOf:for:` and `byRootGroupItemFor:` (`Commander-Core`), `ClyToolbarActivation byRootGroupItemOrder:for:` (`Calypso-Browser`), and the `defaultMenuIconName`/`defaultMenuItemName` hook pattern (still implemented by dozens of sibling command classes today). This is the only item among 1–8 that's a genuine class removal rather than a rename or typo — but since 100% of its underlying API is untouched in Pharo 13, the reconstruction was purely mechanical: copy the Pharo 9 definition, keep the fork's existing (and equivalent) `.extension.st` class-side methods as-is.

**Summary of items 1–8:** none required any API adaptation between Pharo 9 and Pharo 13 — every symbol the fork's code relies on still exists, unchanged, in Pharo 13 today. Seven were simple renames (the "correct" name already existed in Pharo 9, whether as the real implementation or as a shim pointing to it); one (`ClyUpdateBrowserCommand`) was a straightforward mechanical reconstruction.

## Why each type of decision was made

**Renames (items 1, 2, 3, 4, 5, 6, 7, 10).** In every case, the "correct" class (with the final name) already existed in Pharo 9, either as the real implementation (`...Annotation`, `...Test`) or as a deprecated shim pointing to it. None of these renames represent an API change between Pharo 9 and Pharo 13 — they are names that, in the fork, had gone stale or were never right to begin with. The decision was always the same: use the name that was already valid in Pharo 9 and is still valid in Pharo 13.

**Class reconstruction from an unchanged API (item 8).** Unlike the renames, this class simply does not exist anywhere in the current source — not natively, not in the fork (only an orphaned extension file referencing a nonexistent class remained). The decision to reconstruct it (rather than drop the extension) was made because all the infrastructure the class relies on is still present and unchanged in Pharo 13, making the reconstruction safely mechanical.

**Missing instance variable (item 9).** Not a naming or API problem — an incomplete declaration in the fork's own class. The decision was simply to complete the instVar declaration to match what the class's own methods already expected.

**Native-class extension (items 11, 13).** Unlike everything above, these are not fork bugs — they're genuine Pharo 13 kernel gaps (native code, reproducible on a stock image). The decision to fix them via extensions isolated in the fork's own package, rather than editing the native classes in place, was made to keep the fork free of diffs against the official kernel — the entire fix stays contained and traceable in one place, and remains valid even if Pharo fixes this officially later (in which case the extension methods become redundant but do not conflict with anything).

**Missing method on a fork-owned class (item 12).** `ClyDebugger` is a class the fork owns outright, not a native class — so this is a plain method addition, not an extension, mirroring an existing sibling implementation (`ClyProcessBrowser`) rather than needing any new design.

**Baseline/repository trimming (item 14).** Not a code bug at all — a mismatch between declared dependencies and what physically exists in the repository. The decision was to make both baselines honestly reflect the fork's actual package inventory, relying on native Pharo 13's own vendored Calypso to satisfy everything the missing packages used to provide.

**Reconstruction of a TelePharo-specific feature (item 15).** Different in kind from item 8: this isn't about a class whose absence is a fork bug to fix mechanically — it's about a feature that legitimately belongs to the TelePharo-tailored fork of Calypso and was lost as collateral damage from an unrelated, unreviewed bulk deletion. The guiding principle here, and for any future case like it: `pharo-ide/Calypso` exists specifically to serve TelePharo, so features it provides that generic/native Calypso doesn't need are not automatically safe to drop — every TelePharo feature needs to travel with the port, reconstructed when genuinely traceable to a real prior implementation.

## Verification

- **Calypso-ProcessQueries-Tests** (items 4, 5, 6, 7, 9): run via `test_run` — **80/80 tests passing**.
- **Calypso-SystemTools-Debugger** (items 1, 3) and **Calypso-SystemTools-ProcessBrowser** (items 2, 8, 10): no test suite of their own; verified by live method resolution — every selection strategy and command activation that used to raise `doesNotUnderstand` now returns real instances (`ClyContextSelectionStrategyAnnotation`, `CmdContextMenuActivation`, etc.).
- **Item 11**: verified end-to-end by the user — `ClyProcessBrowser` opened, a process parked inside a block selected, its stack browsed, the method/context editor opened on a block frame, and a critique query run over a package/class/method scope — no `doesNotUnderstand:` at any of the 6 sites. Related native test suites (`Calypso-SystemQueries-Tests`, `Calypso-SystemTools-FullBrowser`, `Calypso-SystemPlugins-Critic-Queries-Tests`) run after the fixes: 1687/1687 passing.
- **Item 12**: verified live via `method_get`/`class_get` after the user applied it — `ClyDebugger` now understands `navigateSpawnedFullBrowser:` with the exact proposed source.
- **Item 13**: verified live the same way; also cross-checked against `PharoDebug.log` (2295 lines, read in full) to confirm no new fatal `Error` occurred related to this fix.
- **Item 14**: verified by direct listing of the fork's actual package folders on multiple fresh clones, cross-referenced against both baselines' declarations before and after the fix; fresh loads on images "v4" (from stock) and later confirmed no more `KeyNotFound` errors for any of the three previously-failing package names.
- **Item 15**: verified live via `class_get`(`ClyClassChange`) and `method_get`(`ClyClassEditorToolMorph>>attachToSystem`) matching the proposed source exactly; git archaeology (`git log --all --diff-filter=D --summary`) confirmed the deletion commit (`b27e2d3b`) and its date/author, independent of this session's own work.
- **End-to-end (this session's closing state):** a fresh load of `BaselineOfPharoThings` on the working image now completes fully — every package loads, with only expected/benign warnings remaining (see below). This is the first time in the project that a complete, unattended-except-for-warnings load has been achieved.

## Remaining warnings after a full load (assessed, not blocking)

Two categories of warning were observed on the most recent full loads, both assessed as safe:

- **`SeamlessRemoteScriptPresentation`/`GLMTextEditorRequest`/`TlpScriptEditorRequest`** (`Warning: Package ... depends on the following classes: ...`) — these belong to the old GT-Toolkit/Glamour-based Playground remote-scripting path (`Seamless-GTSupport`). GT-Toolkit/Glamour (`GLM*`/`GT*` classes) is confirmed absent from Pharo 13 across the whole project, and this old path has already been superseded by `TlpPlayground2`/`Seamless-NewToolsSupport`/`RemotePlaygroundInteractionModel` (documented in `PharoThings-TelePharo-Pharo13-CONSOLIDADO-v1.md`, features 7/8). This is deliberately abandoned, known dead code — safe to Proceed.
- Any other `Warning: Package X depends on the following classes: ...` should be triaged with the same method used for item 15: confirm via `class_search`/`method_implementor_search` that the class truly doesn't exist anywhere; if it does exist only in the pristine `pharo-ide/*` clones (image v1), evaluate whether it's a legitimate TelePharo-specific feature (reconstruct) or genuinely obsolete/superseded (Proceed and document why).

Any `KeyNotFound: key '...' not found in Dictionary` on a fresh load remains a hard blocker, not a warning to dismiss — it means some baseline (in any of the repos in the suite, not just Calypso/TelePharo) still declares a package that doesn't physically exist in its target repository, the same root cause as item 14.

## Commit status

- **Commit 1** (done): `Calypso-ProcessQueries`, `Calypso-ProcessQueries-Tests` — items 4, 5, 6, 7, 9, plus loading the base package `Calypso-ProcessQueries` (never loaded before, no bugs of its own). Commit `d7db2ebe`.
- **Commit 2** (done): `Calypso-SystemTools-Debugger`, `Calypso-SystemTools-ProcessBrowser` — items 1, 2, 3, 8, 10. Commit `4901dccc`.
- **Commit 3** (done): `CompiledBlock` extension (item 11) — the 5 new methods in `Calypso-SystemTools-ProcessBrowser`. Commit `df8c0f3a`.
- **Commit 4** (done): `BaselineOfCalypso` trimmed to match the fork's real package inventory (item 14, Calypso side). Applied via MCP, confirmed committed by the user.
- **Commit 5** (done, `oliveiraallex/TelePharo`): `BaselineOfTelePharo` — removed `Calypso-NavigationModel-Tests` and `Calypso-Browser` declarations/requires (item 14, TelePharo side, part 1).
- **Commit 6** (done, `oliveiraallex/TelePharo`): `BaselineOfTelePharo` — removed `Calypso-SystemQueries` declaration/requires (item 14, TelePharo side, part 2, found via `PharoDebug.log`).
- **Item 12** (done, `ClyDebugger>>navigateSpawnedFullBrowser:`): applied live by the user, verified. Commit status: done (user confirmed applying and committing in a separate image).
- **Item 15** (done, `ClyClassChange` + `ClyClassEditorToolMorph>>attachToSystem`): applied live by the user, verified. Commit status: done (user confirmed applying and committing in a separate image).

## Open questions and residual risk

- Why the fork's `dev13-1` branch ended up with only its current ~11-package subset (rather than either the full historical Calypso package set, or exactly the packages TelePharo needs) is now understood in outline (`b27e2d3b`'s unreviewed bulk deletion) but not audited file-by-file — there may be more casualties like `ClyClassChange` waiting to be discovered as more functionality is exercised. See the dedicated residual-risk note under item 15.
- A genuine end-to-end Seamless connection test (client + server, two separate images) has never been performed in this whole project. The UUID/`ByteArray` transfer-strategy fix from PR #53 is believed to already be integrated in the fork, but `ByteArray>>seamlessDefaultTransferStrategy`'s actual presence in the current `Seamless/ByteArray.extension.st` has not been re-verified directly against the live image in this session.
- Functional (not just load-time) verification of items 12, 13, and 15 — actually spawning a full browser from inside `ClyDebugger`, closing an image with a block-context editor open, and editing a class while its editor tool is open to confirm it stays synced — is still outstanding.
