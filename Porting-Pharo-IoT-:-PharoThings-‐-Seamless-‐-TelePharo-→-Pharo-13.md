## Porting the Pharo IoT suite from Pharo 9 to Pharo 13

**PharoThings** — and its full dependency chain: **TelePharo**, **Seamless**, **Calypso**, **Mocketry**, **Ghost**, **StateSpecs**, **Basys**, **ObjectStatistics**, **TostSerializer**, **ObjectTravel**, **ReadWriteLock**, **TCPServer**, **Firmata**, **WiringPi** — to run on **Pharo 13**.

> Consolidated porting reference document for the PharoThings + TelePharo + Seamless stack, covering the migration from Pharo 9 to Pharo 13. Written from a direct investigation of the breakages encountered when loading the original packages into a Pharo 13 image — every incompatibility documented here was observed in a real image, not inferred. Where a fix was applied, the before/after is shown explicitly.
>
> This is the English version 2 (v2-EN) of the consolidated document. It assumes the reader already knows what PharoThings, Seamless, and TelePharo do — the three individual "How it works" documents in this series cover the internal architecture of each project. This document focuses exclusively on **what changed between Pharo 9 and Pharo 13** and what needs to be done to make the stack work again.
>
> Covers: deprecated APIs, removed classes, changed method signatures, Inspector migration (`GTTools` → `StInspector`), Spec1 → Spec2 incompatibilities, and any Metacello/Iceberg loading issues encountered during the port.
>
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*

**Current status, in one sentence: `BaselineOfPharoThings` loads completely on a fresh Pharo 13.1.0SNAPSHOT image, from the `LocalDev` group all the way to `RemoteDev`/`RemoteDevServer`, with only expected, non-blocking warnings remaining — no fatal `Error` blocks the load anymore.** This is the furthest point the project has reached so far; the rest of this document details the architecture, the road that got here, what was fixed, and what is still needed to consider the port functionally complete (not just loadable).

Methodology adopted: fork each required repo to `oliveiraallex/<repo>`, a working branch per repo, editing each `BaselineOfX` to point its dependencies at the own forks/branches instead of upstream, iterative loading via Metacello/Iceberg until it compiles clean, and finally actually using the ported tools (opening browsers, debuggers, editing classes) to find bugs that only show up at runtime, not at load time. Division of labor: the assistant reads, queries and tests the image via MCP-Pharo; the user decides what goes into the image, applies fixes through the System Browser or delegates direct application to the assistant, and takes care of anything visual or hardware-related. Verification rule followed throughout the project: nothing goes into a deliverable without having been checked against disk or the live image — never inherited as fact just because a previous session claimed it. Where that wasn't possible, the item is marked as unverified rather than restated as certain. PRs to the upstream projects are left for later, only after full validation.

The work started on the **Pharo 11.0 - 64bit - v1/v2/v3** images (three debugging sessions, section 1), moved to **Pharo 13.0 - 64bit - v1** (static reading + first real loads), went through **v2** and **v3** (baseline fixes, architecture findings), and closed the current arc of work on the **v4** and **STOCK** images — used to reproduce fresh loads from scratch and confirm that the fixes genuinely solve the problem on a new image, not just on the image where they were discovered.

---

## 1. Legacy: three debugging sessions on Pharo 11

These sessions investigated the portability of PharoThings and its dependencies (Firmata, WiringPi, TelePharo, Seamless, Calypso) to Pharo 11, before any Pharo 13 work began. Methodology: a first round of brainstorming/baseline reading; a second round that re-read the actual physical files (Tonel) and corrected/refined the first; a third that investigated Calypso by combining code reading with real execution in the Playground — including a kernel bug found, fixed, and validated live.

**Group 1 — Help System (closed on Pharo 11, zero risk).** `CustomHelp`/`WelcomeHelp` no longer exist in the Pharo 11 kernel; `Mocketry`/`StateSpecs` had already solved this upstream in versions 7.0.2/5.0.2. Fix: bump the Mocketry pin from v6.0.3→v7.0.2 in the baseline.

**Group 2 — `PharoThings-GTTools` (Inspector) — entire orphaned package.** GT-Toolkit/Glamour no longer exists on Pharo 11. Three confirmed landmines (`ghEvaluatorScriptFor:in:`→`GLMPharoScriptPresentation`; `gtInspectorActionsForDevice:`→`GLMGenericAction`; `PotBoardConnectorInspector`→superclass `GLMCompositePresentation`). Refinements: `gtInspectorConnectorsIn:`/`gtInspectorPinsIn:` are a dormant landmine, not dead code; the tables port to `StInspector` (`<inspectorPresentationOrder:title:>`/`inspectionXxx:`); the visual helpers (`gtNameMorph`, etc.) port directly, low effort.

**Group 3 — Remote Playground (TelePharo + Seamless) — the biggest item on the plan.** Four classes with a broken foundation (`TlpPlayground`→`GTPlayground`+`GTPlayPage`; `TlpScriptEditorRequest`→`GLMTextEditorRequest`; `SeamlessRemoteScriptPresentation`→`GLMPharoScriptPresentation`). `Seamless-GTSupport` has 13 orphaned classes, only 2 on the critical path. The remote compilation engine (`SeamlessRemoteClassCompiler`, etc.) was found, at the time, not to depend on GT/GLM — that finding was partially overturned by the Pharo 13 analysis, section 9 below.

**Calypso — real scope + kernel bug confirmed by execution.** TelePharo pins external Calypso v0.16.5 only for Debugger/ProcessBrowser/ProcessQueries. `ClyFullBrowser` was refactored in the kernel (`ClyFullBrowserMorph`+`ClyFullBrowserState`). Kernel bug found and fixed live on Pharo 11: `ClyMethodDefinitionProperty class >> of: aMethod` assumes `aMethod` always responds to `#protocol` — `CompiledBlock` doesn't implement that, so `ClyProcessBrowser` breaks when decorating any process parked inside a block (e.g. `Delay>>wait`). The fix only lived in the image, never committed to a versioned package, on Pharo 11. **This same bug family (`CompiledBlock` vs. `CompiledMethod`) resurfaced on Pharo 13, was confirmed by real execution, and was finally fixed and committed permanently — see section 6, item 11.**

---

## 2. PharoThings, TelePharo and Seamless architecture

- [How it works: PharoThings](https://github.com/pharo-iot/PharoThings/wiki/How-it-works-1%E2%80%903-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo): 3 layers (hardware-agnostic domain → abstract driver → concrete protocol/FFI). Core in `PharoThings-Hardware-Core`. Two drivers: `ArduinoFirmataDriver` (serial, Firmata) and `RpiWiringPiDriver` (direct FFI). Baseline groups: `LocalDev` (default), `RemoteDev`, `RemoteDevServer`.
- [How it works: Seamless](https://github.com/pharo-iot/PharoThings/wiki/How-it-works-2%E2%80%903-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo): distributed transparent proxy built on Ghost (`GHObjectGhost`, `superclass: nil`), Basys (networking) and TostSerializer (serialization). Six transfer strategies — the one most relevant to this project is `defaultByValue` vs. `defaultByReference` (see section 9).
- [How it works: TelePharo](https://github.com/pharo-iot/PharoThings/wiki/How-it-works-3%E2%80%903-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo): orchestrates Seamless+Calypso for a remote IDE. Hijacks the server's `UIManager`. The remote Playground compiles locally and actually executes on the server via `withArgs:executeMethod:`.

---

## 3. Dependency tree and forks

All the repositories below have been (or need to be) forked to the `oliveiraallex` account. The diagram shows the original owner (upstream) of each, the fork, and the real dependencies between packages (arrows = "requires/loads").

```mermaid
graph TD
    subgraph upstream_pharo_iot["Upstream: pharo-iot (archived/sleeping org)"]
        U_PT["pharo-iot/PharoThings"]
    end

    subgraph upstream_pharo_ide["Upstream: pharo-ide"]
        U_TP["pharo-ide/TelePharo"]
        U_SL["pharo-ide/Seamless"]
        U_GH["pharo-ide/Ghost"]
        U_BS["pharo-ide/Basys"]
        U_OS["pharo-ide/ObjectStatistics"]
        U_TS["pharo-ide/TostSerializer"]
        U_OT["pharo-ide/ObjectTravel"]
        U_CY["pharo-ide/Calypso"]
        U_RWL["pharo-ide/ReadWriteLock (not forked)"]
        U_TCP["TCPServer (not forked, origin not reconfirmed)"]
    end

    subgraph upstream_dionisiydk["Upstream: dionisiydk (original author of Calypso/TelePharo/Seamless)"]
        U_MK["dionisiydk/Mocketry"]
        U_SS["dionisiydk/StateSpecs"]
    end

    subgraph fork_oliveiraallex["Fork: oliveiraallex"]
        F_PT["oliveiraallex/PharoThings : dev13-1"]
        F_TP["oliveiraallex/TelePharo : dev13-1"]
        F_SL["oliveiraallex/seamless : dev13-1"]
        F_GH["oliveiraallex/Ghost : dev13-1"]
        F_BS["oliveiraallex/Basys : dev13"]
        F_OS["oliveiraallex/ObjectStatistics : dev13"]
        F_TS["oliveiraallex/TostSerializer : dev13"]
        F_OT["oliveiraallex/ObjectTravel : dev13"]
        F_CY["oliveiraallex/Calypso : dev13-1"]
        F_MK["oliveiraallex/Mocketry : dev13"]
        F_SS["oliveiraallex/StateSpecs : dev13"]
    end

    U_PT -.fork.-> F_PT
    U_TP -.fork.-> F_TP
    U_SL -.fork.-> F_SL
    U_GH -.fork.-> F_GH
    U_BS -.fork.-> F_BS
    U_OS -.fork.-> F_OS
    U_TS -.fork.-> F_TS
    U_OT -.fork.-> F_OT
    U_CY -.fork.-> F_CY
    U_MK -.fork.-> F_MK
    U_SS -.fork.-> F_SS

    F_PT -->|requires| F_TP
    F_TP -->|requires Calypso packages| F_CY
    F_TP -->|requires| F_SL
    F_TP -->|requires| F_SS
    F_SL -->|requires| F_BS
    F_SL -->|requires| F_GH
    F_SL -->|requires| U_RWL
    F_SL -->|requires| F_TS
    F_SL -->|optionally requires Logging| F_OS
    F_SL -->|requires for tests| F_MK
    F_BS -->|requires| U_TCP
    F_BS -->|requires| F_MK
    F_OS -->|requires| F_SS
    F_OS -->|requires| F_MK
    F_TS -->|requires| F_SS
    F_TS -->|requires| F_OT
    F_OT -->|requires, confirmed| F_SS
```

### 3.1 Per-repository status table

| Repository | Original upstream | Fork | Working branch | Status |
|---|---|---|---|---|
| PharoThings | `pharo-iot/PharoThings` (archived, "sleeping mode") | `oliveiraallex/PharoThings` | `dev13-1` | Baseline points at the correct forks; the `LocalDev` group has loaded 100% clean for a while; `RemoteDev`/`RemoteDevServer` now also loads completely (section 10) |
| TelePharo | `pharo-ide/TelePharo` (original author: dionisiydk) | `oliveiraallex/TelePharo` | `dev13-1` | `BaselineOfTelePharo` fixed over multiple rounds — the dead `pharo7.x` block removed, three Calypso package declarations that don't exist in the fork removed (`Calypso-NavigationModel-Tests`, `Calypso-Browser`, `Calypso-SystemQueries` — see section 6, item 14). All fixes committed and confirmed by the user. |
| Seamless | `pharo-ide/Seamless` (original author: dionisiydk) | `oliveiraallex/seamless` | `dev13-1` | Loads; native support (`Seamless-NewToolsSupport`) is the active default path, `Seamless-GTSupport` (old, GT/GLM-dependent) deliberately abandoned. The UUID fixes from PR #53 (section 9) are believed already integrated; the presence of `ByteArray>>seamlessDefaultTransferStrategy` was not directly reconfirmed in this round. |
| Mocketry | `dionisiydk/Mocketry` | `oliveiraallex/Mocketry` | `dev13` | OK, fixed — `loads: #('ObjectGhost' 'ToolsSupport' 'ObjectMutation')`, no longer references the old `GTSupport` group |
| StateSpecs | `dionisiydk/StateSpecs` | `oliveiraallex/StateSpecs` | `dev13` | OK — internal reference to Ghost on `dev13-1` confirmed |
| Ghost | `pharo-ide/Ghost` | `oliveiraallex/Ghost` | `dev13-1` | OK, no broken external dependencies; core mechanism (`superclass: nil` + `doesNotUnderstand:` + VM primitives) confirmed intact |
| Basys | `pharo-ide/Basys` | `oliveiraallex/Basys` | `dev13` | OK — every `Socket`/`SocketStream` selector used confirmed identical on Pharo 13 |
| ObjectStatistics | `pharo-ide/ObjectStatistics` | `oliveiraallex/ObjectStatistics` | `dev13` | OK |
| TostSerializer | `pharo-ide/TostSerializer` | `oliveiraallex/TostSerializer` | `dev13` | OK, depends on ObjectTravel; the dead `Integer>>byteAt:`/`bytesCount` shim identified as harmless (dead code, `SmallInteger`/`LargeInteger` have their own implementations taking precedence) |
| ObjectTravel | `pharo-ide/ObjectTravel` | `oliveiraallex/ObjectTravel` | `dev13` | OK — `BaselineOfObjectTravel`→`oliveiraallex/StateSpecs:dev13` confirmed |
| Calypso | `pharo-ide/Calypso` | `oliveiraallex/Calypso` | `dev13-1` | The most extensive work of the project — 15 problems found and fixed, `BaselineOfCalypso` rewritten to reflect the fork's actual package inventory. See section 6 for the full breakdown (dedicated document: `calypso-pharo13-fixes-v4.md`). |
| ReadWriteLock | `pharo-ide/ReadWriteLock` | not forked | — | Used directly from upstream, tag `v3.0.0`. Low-probability-of-triggering finding: `PrimitiveLock>>resetLockFlag:in:` uses `criticalContext debuggerMap tempNamed:in:put:`, a removed API (`Context>>debuggerMap` no longer exists); the current API is `Context>>tempNamed:put:`. Only triggers when a process is terminated by another while waiting to acquire the lock. Not fixed yet. |
| TCPServer | not reconfirmed | not forked | — | Used directly from upstream |
| Firmata | pharo-iot (upstream) | not forked in this tree (used directly) | — | Loads 100%; breaks at runtime (`SerialPort` missing since Pharo 9/10) — see section 8 |
| WiringPi | pharo-iot (upstream) | not forked in this tree (used directly) | — | Loads 100%; breaks at runtime (`unixLibraryName` hook removed) — see section 8 |

Practically every working fork received an extensive round of baseline fixes in a single session day, all with commit messages following the pattern "Fixed/Fix baseline (to) compatib*lity to Pharo 13", followed by several additional rounds of fixes concentrated on Calypso and TelePharo (detailed in section 6) until reaching the complete load reported in section 10.

---

## 4. Iceberg — registered repositories and working rules

### 4.1 Repositories registered only for reference/comparison — never to be loaded
The user manually registered three repositories in Iceberg purely as read references, with an explicit, permanent working rule:

> **`pharo` (kernel), `NewTools` and `Spec2` are registered in Iceberg only for reference/comparison. They must NOT be loaded (`load:`) into the working image — the project is mid-migration and loading these baselines could break the image.** Distinct from that: `pharo-apps/NewTools`, `pharo-apps/Spec-Pharo11/13/14` (outside Iceberg, under `pharo-apps/`) are clones made by hand by the user purely as read references — they are not the same clone Iceberg has registered, have no branch/commit relationship to the Iceberg registration, and must never be treated as a working repository or load source.

`pharo` (kernel) has a HEAD that matches exactly the hash of the working image's `.sources` file — a positive cross-check, useful for quickly confirming exactly which kernel version the image is running.

---

## 5. Why Calypso became a separate repository, and what's native in Pharo 13 today

Calypso was a research project by Denis Kudriashov (dionisiydk), 2016–2018, to rethink the architecture of Pharo's system browser (which at the time was Nautilus): a new navigation model, its own fast table (FastTable), tabs instead of a single pane, explicit commands instead of a duplicated menu, a plugin architecture, and — the point most relevant to TelePharo — designed from the start to be "suitable for remote scenario". It was incubated outside the main monorepo because it was experimental, and was promoted to the official default browser starting with Pharo 7 (confirmed by `pharo-ide/Calypso`'s own README: "The Pharo system browser (now live in Pharo 7)").

**Confirmed two independent ways that Calypso is the native browser of Pharo 13 today:** (1) on the live image, `Smalltalk tools toolNamed: #browser` returns `ClyFullBrowserMorph`; (2) on disk, the `pharo-project/pharo` clone (the official repo) already contains, vendored inside itself, ~55 `Calypso-*` packages (`Calypso-Browser`, `Calypso-NavigationModel`, `Calypso-SystemQueries`, `Calypso-Ring`, `Calypso-SystemPlugins-*`, `Calypso-SystemTools-FullBrowser`, `Calypso-SystemTools-QueryBrowser`, `Calypso-SystemTools-Core`, etc.), loaded by `BaselineOfPharo` itself, using the same repository URL as the rest of the kernel — no dependency on an external network, no version drift.

**Central point that guides every Calypso-porting decision in this project:** `pharo-ide/Calypso` (which the `oliveiraallex/Calypso` fork descends from) is not a generic package — it's built to measure for TelePharo. Outside of TelePharo, in theory, much of it wouldn't need to exist separately from native Calypso. This is why certain classes used by TelePharo (like `ClyClassChange`, section 6, item 15) don't exist in native Pharo 13 Calypso — it's not a generic gap to fill, it's a TelePharo-specific feature that needs to travel with the port. **This means the correct decision, whenever a class from `pharo-ide/Calypso` is missing from either the fork or the native image, is never simply "drop it because native doesn't have it" — it's to investigate whether it's genuinely needed by TelePharo and, if so, reconstruct it.**

Important finding specific to TelePharo: `Calypso-SystemTools-ProcessBrowser` and `Calypso-ProcessQueries` **don't exist anywhere in Pharo's native repo**. They were never adopted into the core. What Pharo 13 uses natively for processes, the debugger, and search is a different family, based on Spec2/Sindarin (not hand-rolled Morphic like Calypso-Browser):

| Native Pharo 13 tool | Package | Replaces |
|---|---|---|
| `StProcessBrowser` | `NewTools-ProcessBrowser` | `ClyProcessBrowser` |
| `StDebugger` | `NewTools-Debugger` | `ClyDebugger` |
| `StSpotter` (Cmd+O) | `NewTools-Spotter` | `ClyBrowserSearchDialogWindow` |
| `StPlayground` | `NewTools-Playground` | `GTPlayPage`/Glamour |
| `StObjectInspectorPresenter` | `NewTools-Inspector` | old GT-Inspector (`gtInspectorXxxIn:`) |

These `NewTools-*` tools aren't vendored inside `pharo-project/pharo` (unlike Calypso) — they're fetched from their own external repository (`BaselineOfNewTools`), but are still officially maintained by the Pharo team. This is exactly the external repository the user registered in Iceberg purely for reference (section 4.1).

**Practical implication:** it's not "replace Calypso with something else" in a generic way — it's recognizing that the **code navigation** part (browser, queries, search) is already native, so simply swapping the baseline's source resolves it, with nothing lost; and the **process, debugger, playground, inspector** part was never actually based on native Calypso — it's NewTools, and TelePharo (section 6) was already in the process of migrating there when it stopped being maintained by its original authors.

---

## 6. The 9 TelePharo/PharoThings features built on Calypso/GT-Toolkit

Survey performed via a complete grep (`Cly*`, `GLM*`, `GT*`) across the entire TelePharo and PharoThings source code — not just the baselines. Each feature lists: what it does, where it comes from, its current status, and what it migrates to.

**Feature 1 — Full (remote) System Browser.** `TlpSystemBrowser` (`open`, `openOnClass:`, `newBrowser`, `spawnQueryBrowserOn:`), package `TelePharo-Browser-Client`, using `ClyFullBrowserMorph`. Works today via the fork, but historically pointed at the external snapshot `pharo-ide/Calypso:v0.16.5` — today it already resolves against native Pharo 13's own Calypso, same class, no API change. **Effort: low, essentially already done.**

**Feature 2 — Navigation environment / system scope.** `TlpSystemBrowser>>systemScope`/`navigationEnvironment`, `TlpRemotePharoCommandLineHandler>>activate`, `TlpRemoteUIManager>>cleanupEnvironmentFromRemoteTool`, using `ClyNavigationEnvironment`, `ClySystemEnvironmentScope`, `ClySystemEnvironmentPlugin`. Works; migrates to native (`Calypso-NavigationModel`/`Calypso-SystemQueries` already in the core). TelePharo's own README documents an optimization script for slow machines (e.g. Raspberry Pi): `ClyNavigationEnvironment reset. ClySystemEnvironmentPlugin disableSlowPlugins` — worth preserving.

**Feature 3 — Code search (senders / implementors / references).** `TlpSystemBrowser>>browseSendersOf:`/`browseImplementorsOf:`/`browseReferencesTo:from:`, using `ClyMessageSendersQuery`, `ClyMessageImplementorsQuery`, `ClyClassReferencesQuery`. Works; migrates to native. **Effort: low.**

**Feature 4 — Query/result serialization for remote transport (Seamless).** `TelePharo-Browser-Server` — around 25 `.extension` files, adding transfer methods (the `seamlessDefaultTransferStrategy`-and-friends pattern) to Calypso's internal query/scope/property/change model classes: `ClyQuery`, `ClyQueryResult`, `ClyQueryResultMetadata`, `ClyScope`, `ClyCompositeScope`, `ClyMultipleClassRelationScope`, `ClyProperty`, `ClyCompositeTestResultProperty`, `ClyItemGroup`, `ClyInheritedMethodGroup`, `ClyItemFilter`, `ClyItemChildrenTag`, `ClyMethodChange`, `ClyClassChange`, `ClyPackageChange`, `ClyEnvironmentChanged`, `ClySortFunction`, `ClySortSystemItemFunction`, `ClyStringPattern`, `ClyMergedHierarchy`, `ClyClassHierarchy`, `ClyClassScript`, `ClyConstantMethodQuery`, `ClyCompositeQuery`, `ClyMessageBasedQuery`, `ClyMethodVisibilityLevel`, `ClyVariable`, `ClyBrowserItem`, `ClyBrowserQueryCache`, `ClyBrowserQueryCursor`, `ClyBrowserQueryUpdate`. Works — it's TelePharo's own code, it just needs Calypso's base classes to exist (which already happens in the core, except for `ClyClassChange`, which had to be reconstructed — see section 6, item 15, and the architectural explanation in section 5). **Effort: low, with the one-off exception of `ClyClassChange` already resolved.**

**Feature 5 — Remote Process Browser.** `TlpRemotePharo>>openProcessBrowser`, using `ClyProcessBrowser`. Works today via the fork; `Calypso-SystemTools-ProcessBrowser` was never adopted into Pharo's core (confirmed — it doesn't exist in the `pharo-project/pharo` repo). The official long-term path would be migrating to `StProcessBrowser` (`NewTools-ProcessBrowser`, Spec2 API, not a drop-in replacement), but that wasn't needed this round: **the fork's own class (`ClyProcessBrowser`) was directly stabilized instead** — every loading and runtime bug it had (items 1–3, 8, 10–12 in section 6) was fixed, so this feature is functional on top of the fork's Calypso, without needing the rewrite to NewTools for now. **Remaining effort: nothing urgent; the rewrite to `StProcessBrowser` remains a long-term option, not a blocker.**

**Feature 6 — Remote Debugger.** `TlpDebugger class>>openOn:withFullView:andNotification:`. No longer depends on anything Calypso/GT — the code calls `Smalltalk tools debugger openOn:withFullView:andNotification:`, an indirection through the tool registry that resolves to the native `StDebugger`. A comment in the source code confirms this was intentional: "temporal solution to optimize process/context items while we still using GTDebugger in remote scenario" — the original authors already knew GTDebugger was temporary. **Effort: none, already migrated.**

**Feature 7 — Remote Playground.** `TlpPlayground class>>openFor:`, using `GTPlayPage` (GT-Toolkit, confirmed absent from Pharo 13) — broken, the source of the `Package TelePharo-Playground depends on: GTPlayground` warning. A second class exists in the same package, `TlpPlayground2`, superclass `StPlayground` (native, Spec2/NewTools) — TelePharo's own authors had already started this migration and never finished/activated it. `TlpPlayground2` already has `openFor:`, `newDefaultPlaygroundPage`, `remotePharo`/`remotePharo:`, `windowTitle` implemented. **Migrates to `TlpPlayground2` (already exists, just needs to become the path actually used instead of `TlpPlayground`). Effort: low — activate what already exists and test it.**

**Feature 8 — Code actions in the remote editor (Browse it / Senders of it / Implementors of it / References to it, from the Playground).** `SeamlessRemoteScriptPresentation` (extension in `TelePharo-Browser-Client`, class defined in Seamless under `Seamless-GTSupport`, superclass `GLMPharoScriptPresentation`), `TlpScriptEditorRequest`. GT/Glamour classes involved: `GLMTextEditorRequest`, `GLMPharoScriptPresentation`, `GLMMorphicPharoScriptRenderer`, `GLMPrintPopper`. The feature also resolved variable bindings against the remote peer (`workspaceBindingsStrategy`/`findCustomBindingFor:in:existing:`, via `SeamlessRemoteWorkspaceVariable`) — this was what made `x printNl` in the remote Playground inspect the `x` on the other side of the network.

**A native replacement already exists and is active**, confirmed by three findings: (1) `TelePharo-Playground.package/RemotePlaygroundInteractionModel` already implements `bindingOf:` and `doItReceiver` — the same remote-binding-resolution logic, plugged into Spec2's native hook (`SpCodeInteractionModel`) instead of Glamour's hook; (2) `RemotePlaygroundPagePresenter` (superclass `StPlaygroundPagePresenter`, 100% native) already assembles the code pane with `interactionModel: RemotePlaygroundInteractionModel new` and uses `contextMenu: [(self menuActionsFor: text) asMenuPresenter]`, inherited from the native class, which already includes Browse it/Senders/Implementors/References for free; (3) the fork's `BaselineOfSeamless` has two parallel packages — `Seamless-GTSupport` (old) and `Seamless-NewToolsSupport` (new, same `SeamlessRemoteWorkspaceVariable` class re-implemented) — only `Seamless-NewToolsSupport` is declared in the `default` group today; `Seamless-GTSupport` was deliberately abandoned and confirmed absent from the image's actual load. The residual warning `Package ... depends on the following classes: SeamlessRemoteScriptPresentation GLMTextEditorRequest ...`, observed on the most recent load (section 10), is exactly this old, abandoned path — safe to dismiss (Proceed), not a regression. **What it migrates to:** `TlpPlayground2` + `RemotePlaygroundPage` + `RemotePlaygroundPagePresenter` + `RemotePlaygroundInteractionModel`, all already built on 100% native pieces. **Effort: low — delete (or don't port) `SeamlessRemoteScriptPresentation.extension` and `TlpScriptEditorRequest.class`, and replace every reference to `TlpPlayground` with `TlpPlayground2`.**

**Feature 9 — Custom Inspector for IoT hardware (boards, connectors, pins).** The entire `PharoThings-GTTools` package (17 files). Uses nothing from Calypso — it's pure GT-Toolkit/Glamour. What the feature does, in detail:
1. **Visual connector pinout table** — `PotBoardConnectorInspector` (subclass of `GLMCompositePresentation`), draws the pins in 2 rows × N columns (breadboard-style layout), a name/function/value cell per pin, alternating row color, colors by pin type. Uses Glamour's "tabulator" to organize sub-panes.
2. **Table of connected devices** — `PotBoard>>gtInspectorDevicesIn:`: name/status/peripherals per device, with dynamic actions on selection (Browse, Connect/Disconnect, Delete) via `GLMGenericAction`.
3. **Live code evaluator per connector, with persisted snippets** — `evaluatorIn:`: a code pane bound to the specific connector, which saves the typed script across sessions via `GTSnippets snippetAt:put:`.
4. **Custom morphs per pin** — `PotBoardPin`, `PotGPIO`, `PotDigitalInputPinMode`/`PotDigitalOutputPinMode`/`PotPWMOutputPinMode`: name/function in bold colored text; value rendered by `PotDigitalInputValueMorph`/`PotDigitalOutputValueMorph` (these two are PharoThings's own classes, not GT's).

What's already native (doesn't need porting): `FTCellMorph`/FastTable, the base of the whole table/cell assembly, confirmed present in the Pharo 13 kernel (`Morphic-Widgets-FastTable`), not exclusive to Glamour — native Calypso uses the very same thing. What's genuinely GT-Toolkit and missing: `GLMCompositePresentation` (Glamour's composite/tabulator), `GLMGenericAction`, `GLMPharoScriptPresentation`, and `GTSnippets` (persisted storage, confirmed no longer present). **Status: no ready-made replacement found** (unlike features 7 and 8) — the modern native Inspector extension convention (`NewTools-Inspector-Extensions`) exists and is loaded, but no kernel class checked had a live example of a `gtSomethingIn:`/`gtSomethingFor:`-style method to empirically confirm the exact name/pragma of the modern API — recommended to confirm this live (open the native Inspector on any object and look at a real example, or check the `NewTools` repo, already registered in Iceberg purely for reference, section 4.1) before designing the port. **Suggested porting plan, by difficulty:** devices table + actions — low (a standard table-with-buttons widget, any Spec2 framework); pinout table without the tabulator — low/medium (the FastTable base already exists, just swap the `GLMCompositePresentation` shell for a simple Spec2 presenter); live per-connector evaluator — the hardest part, but reuses the same piece that solved feature 8 (`RemotePlaygroundInteractionModel`), only needing `GTSnippets` replaced by simple storage of its own (e.g. a `Dictionary` on `PotBoardConnector` itself).

### 6.1 Summary for the 9 features

| # | Feature | Status |
|---|---|---|
| 1 | Full System Browser | Essentially done |
| 2 | Navigation/system scope | Done |
| 3 | Code search | Done |
| 4 | Query serialization (Seamless) | Done (the one gap, `ClyClassChange`, already resolved) |
| 5 | Remote Process Browser | Stabilized on top of the fork, no need to rewrite for NewTools |
| 6 | Remote Debugger | Already migrated |
| 7 | Remote Playground | `TlpPlayground2` already exists, just needs activating |
| 8 | Code actions in the remote editor | Native replacement already wired in, old path safe to drop |
| 9 | Custom IoT Inspector (PharoThings) | The only feature without a ready migration path — needs a fresh design |

---

## 7. Recurring bug pattern identified in the project

Practically every loading or runtime problem found across the project fell into one of these categories:

1. **Partial cherry-picking of Calypso packages** — `BaselineOfTelePharo` pulls individual Calypso packages directly, without going through the full `BaselineOfCalypso`, so transitive dependencies that aren't explicitly declared produce `Warning: Package X depends on...` (or, when the target package simply doesn't exist in the destination repository, a fatal `KeyNotFound` — see item 14 in section 6).
2. **Renames/removals within the fork itself, unrelated to any API change** — most of items 1–10 in section 6 are this: names that were never right to begin with, not an old version of an API that later changed.
3. **Pharo APIs genuinely renamed/removed between Pharo 7–9 (when these projects were written) and Pharo 13** — `DialogWindow`→`DialogWindowMorph`, `RPackageOrganizer`→`PackageOrganizer`, the classic Help system removed, GT-Toolkit/Glamour removed from the core, `OCClassScope` restructured in the compiler (section 9), `FFILibrary>>unixLibraryName` no longer carrying the old shim (section 8).
4. **Kernel behavior genuinely missing for an object type that only shows up in specific scenarios** — items 11 and 13 in section 6 (`CompiledBlock`/`OCBlockNode` vs. `CompiledMethod`/`OCMethodNode`): real Pharo 13 bugs, not fork bugs, that only appear when the "browser item" is a block instead of a method — the most common state for an idle process, which is why they trigger almost guaranteed in real use.
5. **Bulk deletions never reviewed file by file** — the `b27e2d3b` commit finding (item 15 in section 6): a legitimate compatibility cleanup that also swept away at least one real, needed feature, because it wasn't reviewed file by file.

---

## 8. Low-level layer: WiringPi, Firmata, Ghost, Basys, TostSerializer, ReadWriteLock

**WiringPi** — `WiringPiLibrary`/`WiringPiDevLibrary` use the old `unixModuleName` hook to name the `.so`. Pharo 11 still had a compatibility shim in `FFILibrary>>unixLibraryName` that called `self unixModuleName`; that shim was removed between Pharo 11 and 12 — today `FFILibrary>>unixLibraryName` is `self subclassResponsibility`. The package compiles and loads fine, but the first real FFI call (`WiringPiLibrary>>initialize`→`wiringPiSetup`) breaks with `subclassResponsibility`. Trivial fix: implement `unixLibraryName` (or `unix64LibraryName`) on both classes. **Confirmed on the last clone checked that only `unixModuleName` exists — the fix hasn't been applied yet.**

**Firmata** — `Firmata>>connectOnPort:baudRate:` uses `SerialPort new`. `SerialPort` doesn't exist on Pharo 13 — the Serial Port plugin was removed from the Pharo VM itself in Pharo 9/10 (documented externally in the `robvanlopik/picod-pharo` project). Not a Pharo 13 regression, it's prior technical debt never resolved on the pinned baseline (`Firmata:v0.2.0`). The community already has a fix (`robvanlopik/SerialPort`, identical API); the Firmata upstream (master branch) already declares this dependency — the pin just needs bumping. **Confirmed the fix hasn't been applied yet on the current clone.**

**Ghost** — core mechanism intact. Only finding: `GHStandardMetaMessages>>inspect`/`basicInspect` use `Smalltalk tools inspector`, an API that changed to `Smalltalk tools toolNamed: #inspector` (reference to `pharo-project/pharo#11803`) — only affects manually opening an Inspector on a Ghost proxy, not the RPC mechanism itself. Not fixed yet, low risk.

**Basys/TCPServer** — no breakage found.

**TostSerializer** — the `Integer>>byteAt:`/`bytesCount` shim is harmless dead code (`SmallInteger`/`LargeInteger` have their own implementations taking precedence). `MirrorPrimitives class>>setClass:to:` confirmed to still exist (used, with caveats, by the old UUID mechanism described in section 9).

**ReadWriteLock** — see the note in the section 3.1 table; a low-probability-of-triggering finding, not fixed.

**Mocketry v7.0.2 / StateSpecs v5.0.2** — confirmed cloned with the right tags; the fix (removing `*-Help` from the `Tests` group) is a Metacello group reorganization, already applied on Mocketry. The same problem may repeat in `BaselineOfBasys` (pins Mocketry v6.0.3 for `Basys-Tests`) and `BaselineOfTostSerializer` (pins StateSpecs v4.0.2 for `TostSerializer-Tests`) — both only affect test suites, not individually revalidated in this final round.

### 8.1 Low-level layer effort table

| Item | Effort | Risk | Status |
|---|---|---|---|
| WiringPi: implement `unixLibraryName` | Low | High if not fixed | **Pending** |
| Firmata: declare `SerialPort` (fork `robvanlopik/SerialPort`) | Low (config) | High if not fixed | **Pending** |
| Ghost: `Smalltalk tools inspector`→`toolNamed: #inspector` | Low | Low | Pending |
| ReadWriteLock: `debuggerMap tempNamed:in:put:`→`tempNamed:put:` | Low | Medium, rare | Pending |
| TostSerializer: clean up dead shim | Low | None | Cosmetic, pending |
| Bump Mocketry→v7.0.2 / StateSpecs→v5.0.2 in Basys/TostSerializer | Low (config) | Low | Confirmed on PharoThings/Mocketry; Basys/TostSerializer not revalidated |

---

## 9. Seamless: the remote compilation engine

The four foundational classes of the remote Playground known to be missing (`GTPlayground`, `GTPlayPage`, `GLMTextEditorRequest`, `GLMPharoScriptPresentation`) remain missing, unchanged — resolved by the feature migration already described (section 6, feature 7/8). But the "remote compilation engine" itself, which an earlier analysis on Pharo 11 had judged safe (not depending on GT/GLM), turned out to have three more serious breaks once investigated in depth for Pharo 13:

1. **`SeamlessRemoteClassScope` (superclass `OCClassScope`) — a class removed from the compiler.** On Pharo 13, `OCClassScope` no longer exists — the scope hierarchy was rewritten into `OCSemanticScope`/`OCMethodSemanticScope`/a new family of "DoIt scopes". Not a simple rename, an architectural restructuring.
2. **`SeamlessRemoteClassCompilationContext` (superclass `CompilationContext`→`OCCompilationContext`) — the very extension point Seamless uses was eliminated.** Seamless overrides the `scope` method expecting the compiler to call it lazily; on Pharo 13, `OCCompilationContext>>class:` already resolves and stores an `OCMethodSemanticScope` immediately, never consulting `scope` at all. Fixing just the superclass name wouldn't solve anything — the injection point needs to be redesigned around `semanticScope:`.
3. **`generateWithSource` no longer exists** (used in `SeamlessRemoteClassCompiler>>evaluate`) — the only one of the three that's a cheap, pinpoint fix: the modern equivalent is `OCMethodNode>>generateMethod`.

These three breaks remain **unfixed** — the largest open technical item in the project after Calypso.

### 9.1 Diff of external Calypso v0.16.5 × Pharo 13 kernel (static-reading findings, still valid)

`ClyMessageImplementorsQuery`, `ClyClassReferencesQuery`, `ClyMessageSendersQuery`, `ClyScope` — 100% identical (0 selector differences). `ClyBrowserMorph` — additive divergence (9 new methods in the kernel), none of the 4 external packages use the one lost method (`searchDialog`). `ClyFullBrowser` missing / `TlpSystemBrowser>>newBrowser` (`browser := ClyFullBrowser on: ... systemScope: ...`) — breaks, the same refactoring landmine (`ClyFullBrowserMorph`+`ClyFullBrowserState`), not yet rewritten. The 4 packages TelePharo fetches externally without a version guard no longer exist as packages in the Pharo 13 kernel — zero risk of definition collision.

### 9.2 Seamless/remote Playground effort table

| Item | Effort | Risk | Status |
|---|---|---|---|
| PR #53 UUID fixes (`writeUUID:`/`readUUID` + `ByteArray>>seamlessDefaultTransferStrategy`) | Low (already written and tested by the user on Pharo 14) | Blocker if not applied | Believed integrated, **presence in the file not reconfirmed this round** |
| Confirm whether the Ghost `v6.0.2`→`master` bump from PR #53 is also needed on Pharo 13 | Low (test) | Low | Unverified |
| `SeamlessRemoteClassScope` on top of `OCSemanticScope`/`OCMethodSemanticScope` | High (redesign) | Blocker (remote Do Its) | **Not fixed** |
| `SeamlessRemoteClassCompilationContext` on top of `semanticScope:` | High (redesign) | Blocker (same) | **Not fixed** |
| `generateWithSource`→`OCMethodNode>>generateMethod` | Low | High if not fixed | **Not fixed** |
| `TlpPlayground`→`TlpPlayground2` | Low | — | Not activated yet (feature 7, section 6) |
| Rewrite `TlpSystemBrowser>>newBrowser` on top of `ClyFullBrowserMorph` | High | High | **Not fixed** |
| End-to-end Seamless connection test (server+client, two Pharo 13 images) | — | — | **Never performed in this project** |

---

## 10. Complete load achieved — current status and remaining warnings

This is the project's most recent and most important milestone: a working image, loading `BaselineOfPharoThings` from scratch, now completes the entire load — going through the `LocalDev` group (confirmed clean early on) all the way to `RemoteDev`/`RemoteDevServer` (historically the biggest obstacle, section 9 and items 12–15 in section 6) — with no fatal `Error` interrupting the process anymore. Only warnings remain, all identified and assessed as safe:

- **`SeamlessRemoteScriptPresentation`/`GLMTextEditorRequest`/`TlpScriptEditorRequest`** — belong to the old GT-Toolkit/Glamour-based Playground remote-scripting path (`Seamless-GTSupport`), confirmed absent from Pharo 13 across the whole project, and already replaced by the native path (`TlpPlayground2`/`Seamless-NewToolsSupport`/`RemotePlaygroundInteractionModel`, feature 8 in section 6). Known, deliberately abandoned dead code — safe to Proceed.
- Any other `Warning: Package X depends on the following classes: ...` that shows up should be triaged with the same method used in item 15 of section 6: confirm via class/implementor search that the class genuinely doesn't exist anywhere today; if it only exists in the pristine `pharo-ide/*` clone, assess whether it's a legitimate TelePharo-specific feature (reconstruct it, following the principle from section 5) or genuinely obsolete/superseded (Proceed and document it).

A `KeyNotFound: key '...' not found in Dictionary` on a fresh load remains a real blocker, not a warning to dismiss — a sign that some baseline (from any of the project's repos, not just Calypso/TelePharo) still declares a package that doesn't physically exist in its target repository, the same root cause as item 14 in section 6.

**What "loading completely" doesn't mean yet:** loading without errors isn't the same as working end to end. The items genuinely still pending to consider the port functionally complete, not just loadable, are consolidated in section 11.

The old contradiction recorded in earlier versions of this document — `BaselineOfTelePharo` still using the `project: ... copyFrom: 'Seamless'` idiom, which an earlier session had documented as broken under the current Metacello engine (`MessageNotUnderstood: receiver of "projectSpec" is nil`), while packages appeared loaded under the `TelePharoClient` project — is now resolved in practice: the most recent complete load did not hit that error. The exact mechanism behind why `copyFrom:` resolves correctly today wasn't investigated in depth (it could be that the Iceberg-driven load path resolves differently from a raw Metacello script, or that the cumulative baseline fixes eliminated the condition that used to trigger the bug) — but the empirical result, tested repeatedly on fresh images (v4, from STOCK), is that it works.

---

## 11. What's still needed for the port to be functionally complete

**Functional verification of the Calypso fixes (section 6, items 12, 13, 15):** loading without error doesn't prove the functionality itself works. Still needed: opening `ClyDebugger` on a process parked inside a block and spawning a full browser from within it (item 12); closing the image with a method/context editor open on a block (item 13); editing a class in the browser and confirming the class editor stays in sync (item 15).

**Real, end-to-end Seamless connection test** (server + client, two images) — never done in this project. Depends on first confirming whether the 3 UUID fixes from PR #53 are actually present in the current fork's `ByteArray.extension.st` (section 9.1).

**The three breaks in Seamless's remote compilation engine** (`OCClassScope`/`OCCompilationContext`/`generateWithSource`, section 9) — still unfixed, they block any remote Do It actually executed through the Playground, even after `TlpPlayground2` is activated.

**Activate `TlpPlayground2`** in place of `TlpPlayground` (feature 7, section 6) and remove/don't port the old `SeamlessRemoteScriptPresentation`/`TlpScriptEditorRequest` path (feature 8).

**Rewrite `TlpSystemBrowser>>newBrowser`** on top of `ClyFullBrowserMorph` instead of the no-longer-existing `ClyFullBrowser`.

**Low-level layer (section 8):** WiringPi (`unixLibraryName`) and Firmata (`SerialPort`) still don't have their trivial fixes applied — without them, the hardware drivers load but break on the first real call.

**Feature 9 (Custom IoT Inspector, section 6):** the only feature with no confirmed migration target — needs a dedicated spike to confirm the modern native Inspector API before designing the port, plus a simple replacement for `GTSnippets`.

**Watch for more victims of the `b27e2d3b` commit** (section 6, item 15) as more of Calypso's functionality gets exercised.

**Minor, low-risk items, never revalidated in this final round:** the `DialogWindow`→`DialogWindowMorph` fix in Calypso — whether it was actually committed is unconfirmed; the Mocketry/StateSpecs bump in `BaselineOfBasys`/`BaselineOfTostSerializer`; `Ghost>>inspect`/`basicInspect` on `Smalltalk tools inspector`; the dead `TostSerializer` shim; `ReadWriteLock>>debuggerMap`.

---

## 12. Environment notes

**Images.** Over time, the project used `Pharo 13.0 - 64bit - STOCK`, `v1`, `v2`, `v3` and `v4` — the first half of the work on `v1`/`v2`/`v3` (architecture, first baseline fixes, findings about native Calypso), the home stretch on `v4` and on fresh reloads from `STOCK`, used specifically to confirm that the committed fixes genuinely solve the problem on a new image, not just on the image where they were discovered and applied live. Always confirm, at the start of a new session, which image the MCP is connected to (`Smalltalk version` plus the `.sources` hash cross-checked against the kernel clone, never by assumption) — confusion about which image is "the working one" has already happened more than once in this project.

**`PharoDebug.log`.** Never populated by resumable Warnings (`MCPackageLoader>>notify:`→`Warning signal:`) — it only logs when there's an unhandled Error that actually brings down a process. There's no point checking this file to diagnose dependency warnings — but it's the right tool to confirm whether a `KeyNotFound` (a real Error) is still happening or not, and to tell apart two similar-looking problems that happened at different times (used successfully to find item 14, part 3, of section 6).

**Fixed working rules.**
- `pharo-apps/NewTools`, `pharo-apps/Spec-Pharo11/13/14` are manual clones purely for reference reading — never a working repository or a load source.
- `pharo`, `NewTools` and `Spec2`, when registered in a working image's Iceberg, are for reference/comparison only (section 4.1) — hard rule: never load (`load:`) these baselines into the working image while the migration is in progress, risk of breaking the image.
- Division of labor: the assistant reads, queries and tests the image via MCP; the user decides what goes into the image, applies changes through the System Browser (or delegates direct application to the assistant when it makes sense), and takes care of anything visual/hardware-related.
- Extensions on native classes never edit the native class in place — always an extension method isolated in the responsible fork's package, protocol `*Package-Name`.
- Nothing goes into a deliverable without being checked against disk or the live image in this or an explicitly recorded earlier session — never inherited as fact just because a document stated it before. Where that wasn't possible, the item is marked as pending verification rather than restated as certain.
- `pharo-ide/Calypso` is built to measure for TelePharo, not a generic dependency — every decision about keeping, dropping, or reconstructing a class from external Calypso must take this into account before assuming "native already covers it" (section 5).
