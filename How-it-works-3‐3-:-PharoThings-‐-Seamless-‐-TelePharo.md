# How it works - TelePharo

> Technical reference document, written from a direct reading of the TelePharo source code (`pharo-ide/TelePharo`), available locally under `pharo-local/iceberg`, and its direct dependencies (Seamless, Calypso). Every code excerpt cited here was read from a real file during this analysis — where a conclusion is an inference (rather than a direct reading), this is explicitly noted in the text.
>
> This is the third document in a series (PharoThings → Seamless → TelePharo). It assumes the reader already understands the concepts from the Seamless document (transparent proxy, peer, reference, transfer strategy) — those terms are not re-explained here in detail, only reused. New terms specific to TelePharo are explained the first time they appear, and there is a glossary at the end.
>
> Connection to the previous documents: PharoThings uses TelePharo (via `PharoThings-RemoteToolsClient`/`Server`) for the entire "program the Raspberry Pi from afar" flow (section 8 of the PharoThings document). TelePharo in turn uses Seamless (previous document) as its "network pipe" — everything TelePharo does specifically is decide **what** to send through that pipe, and **when**.
>
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*

---

## 1. What TelePharo is, in one sentence

TelePharo turns an ordinary Pharo image running on another machine (or even on the same machine, on a different port) into something you program, debug, browse, and test **as if it were your own local image** — opening a real Playground, System Browser, and Debugger, with the difference that everything you see and do there happens on the other side of the network.

The essential difference between TelePharo and Seamless: Seamless (previous document) only solves *"how do I make a remote object look local"*. TelePharo uses that to solve a far more specific and ambitious problem: *"how do I make the entire IDE (Playground, Browser, Debugger, dialogs, errors) of a remote image appear and work inside my own local graphical interface"*. This includes a surprising detail we will cover in section 4: TelePharo **hijacks the entire system's UI manager** (`UIManager`) in the remote image, so that even an unhandled error occurring on the server automatically opens an interactive Debugger on the client's screen.

---

## 2. Where TelePharo fits

```mermaid
flowchart TB
    subgraph App["You, in the local Playground"]
        A1["remotePharo := TlpRemoteIDE connectTo: address.<br/>remotePharo openPlayground."]
    end

    subgraph Tele["TelePharo (this document)"]
        direction TB
        T1["TlpRemoteIDE / TlpRemotePharo<br/>(connection, lifecycle)"]
        T2["TlpRemoteUIManager<br/>(hijacks the system UIManager)"]
        T3["TlpTool and subclasses<br/>(Playground / Browser / Debugger,<br/>pluggable tool registry)"]
    end

    subgraph Seamless["Seamless (previous document)"]
        S1["SeamlessNetwork / SeamlessRemotePeer<br/>(proxies, references, transfer strategies)"]
    end

    subgraph Calypso["Calypso (external dependency)"]
        C1["ClyFullBrowser / ClyNavigationEnvironment<br/>(Pharo's modern System Browser)"]
    end

    App --> T1
    T1 --> S1
    T2 --> S1
    T3 --> Calypso
    T3 --> T1
```

In other words: TelePharo neither reimplements networking nor builds a new browser — it **orchestrates** two ready-made pieces (Seamless for networking, Calypso for the code-navigation UI) and adds the logic of "which tools exist, how to connect, and how to make the system UI think the remote side is local".

---

## 3. How a connection is born: `TlpRemoteIDE`, `TlpRemotePharo`, `TlpRemoteUIManager`

Three key classes, each with a well-defined role — and the three similar-sounding names ("Remote-something") hide quite different responsibilities, so it is worth spelling out each one:

- **`TlpRemoteIDE`** — lives on the **client**. It is a singleton (`TlpRemoteIDE class >> default`) that manages the list of active connections and avoids reconnecting twice to the same address.
- **`TlpRemotePharo`** — also lives on the **client**. It is the object you receive back when you connect (the `remotePharo` variable from the quick-start) — it represents "that specific remote image", with all the operations you can perform on it (`evaluate:`, `openPlayground`, `saveImage`, `disconnect`...).
- **`TlpRemoteUIManager`** — this is the most unusual one: an instance of it exists **on the server**, registered as the system's own `UIManager`. This piece is detailed in section 4.

### 3.1 Connecting: `connectTo:`

Read directly from the code (`TlpRemoteIDE >> connectTo:`):

```smalltalk
connectTo: aTCPAddress 
	| remotePeer remotePharo |
	connectedSystems at: aTCPAddress ifPresent: [:found | 
		found isDisconnected ifFalse: [ ^found ]].
	
	remotePeer := connectingNetwork remotePeerAt: aTCPAddress.
	remotePharo := TlpRemotePharo peer: remotePeer.
	remotePharo registerTools: tools.
	
	connectedSystems at: aTCPAddress put: remotePharo.
	^remotePharo
```

And the constructor of `TlpRemotePharo`, which already makes the connection's first network call — fetching the `TlpRemoteUIManager` that must be running on the server side:

```smalltalk
remotePeer: aRemotePeer
	remotePeer := aRemotePeer.
	remoteUIManager := remotePeer evaluate: [ TlpRemoteUIManager registeredInstance]
```

And then, `registerTools:` — the final step of the connection, which "introduces" the client to the server:

```smalltalk
registerTools: toolsDictionary
	tools := toolsDictionary collect: [ :toolClass | toolClass for: self ].
	remoteUIManager 
		registerRemoteTools: tools asTransferredByValue 
		of: self
```

```mermaid
sequenceDiagram
    participant You as "You (local Playground)"
    participant IDE as "TlpRemoteIDE (client)"
    participant SNet as "SeamlessNetwork (client)"
    participant Wire as "network"
    participant Mgr as "TlpRemoteUIManager (server)"
    participant RP as "TlpRemotePharo<br/>(object you receive)"

    You->>IDE: TlpRemoteIDE connectTo: address
    IDE->>SNet: remotePeerAt: address
    SNet-->>IDE: BasysRemotePeer (via Seamless)
    IDE->>RP: TlpRemotePharo peer: remotePeer
    RP->>Wire: remotePeer evaluate: [TlpRemoteUIManager registeredInstance]
    Wire->>Mgr: executes on server, returns the installed UIManager
    Mgr-->>RP: proxy to the remote TlpRemoteUIManager

    RP->>RP: registerTools: (Playground, Browser, Debugger...)
    RP->>Wire: remoteUIManager registerRemoteTools: (my tools, BY VALUE) of: self
    Wire->>Mgr: executes on server
    Note over Mgr: stores "who is the connected client"<br/>(remoteIDE := proxy pointing back to client)
    Mgr-->>RP: ok
    IDE-->>You: returns remotePharo (ready to use)
```

A subtle but important detail here: when `tools asTransferredByValue` (a dictionary of tool instances) crosses the network, each individual tool inside it is an ordinary object — and, by Seamless's default rule (previous document: `Object` transfers by reference), each one arrives on the server side as a **proxy pointing back to the client**. This is how the server can later send messages back to the client saying "open a window here" — it literally holds valid references to objects that live on the client's machine.

---

## 4. The most surprising mechanism: hijacking the entire system's `UIManager`

This is by far the boldest part of TelePharo's architecture, and the one that most needs context to make sense.

### 4.1 What `UIManager` is in Pharo

In Pharo, every time a piece of code needs to interact with "the user" in a generic way — show a confirmation dialog, ask for text input, display an error message, or (most importantly) **open a Debugger when something goes wrong** — it does not open a window directly. It sends a message to `UIManager default`, a system singleton that centralises all such interaction. This exists precisely to allow swapping the behaviour (for example, running Pharo "headless", with no graphical interface at all, where `UIManager default` becomes a version that only prints to the terminal instead of opening windows).

### 4.2 `TlpRemoteUIManager class >> registerOnPort:` — the hijack

This is literally the line from PharoThings's official quick-start (`TlpRemoteUIManager registerOnPort: 40423`), read from the real code:

```smalltalk
registerOnPort: connectingPort
	| remoteManager |
	self isRegistered ifTrue: [ ^self logRegistration ].
	
	remoteManager := TlpRemoteUIManager new.
	remoteManager localUIManager: UIManager default.  "saves the ORIGINAL UIManager as backup"
	remoteManager startServerOn: connectingPort. 
	
	UIManager installRemoteUIManager: remoteManager.  "replaces the system Default with it!"
	self logRegistration
```

And the "install" is in fact a direct, raw replacement of the class variable that holds the singleton (an extension the TelePharo package itself adds on top of the kernel's `UIManager` class):

```smalltalk
"UIManager class extension"
installRemoteUIManager: aRemoteUIManager 
	Default := aRemoteUIManager
```

From that moment on, **every** call **anywhere in the system** that says `UIManager default somethingOrOther` is in fact talking to `TlpRemoteUIManager`. This includes things written long before TelePharo existed — none of those call sites need to know that TelePharo is running.

### 4.3 The routing: local by default, remote when someone is connected

`TlpRemoteUIManager` does not replace all behaviour — it decides, message by message, what to do. For what it does **not** explicitly handle, it delegates to the original `UIManager` it saved as backup (`doesNotUnderstand:`, the same "simple proxy" pattern we saw in PharoThings):

```smalltalk
doesNotUnderstand: aMessage
	^aMessage sendTo: localUIManager
```

And for the operations it **does** handle (`confirm:`, `inform:`, `request:initialAnswer:title:`, `chooseFrom:lines:title:`), the real decision happens in `requestUserBy:`:

```smalltalk
requestUserBy: uiRequestBlock
	self ensureWorkingTools.
	self isRemoteIDEConnected ifTrue:[ ^uiRequestBlock value: remoteIDE].
	^uiRequestBlock value: localUIManager
```

In other words: **if nobody is connected**, the server behaves exactly as it always did (uses its own `localUIManager`, saved as backup). **If a client is connected**, the question/confirmation/message is redirected to `remoteIDE` — the reference back to the client, stored during the `registerRemoteTools:of:` we saw in section 3. And the `confirm:` method on the `TlpRemotePharo` side (which actually runs on the client, since `remoteIDE` is a reference pointing there) simply delegates to the client's **own local `UIManager default`** — the real one, on the screen in front of you:

```smalltalk
"TlpRemotePharo (runs on the CLIENT side when called via the remoteIDE proxy)"
confirm: queryString
	^UIManager default 
		confirm: queryString 
		label: 'Remote question from ', self addressString
```

```mermaid
sequenceDiagram
    participant Code as "some arbitrary code<br/>running on the SERVER"
    participant Mgr as "TlpRemoteUIManager<br/>(= UIManager default, on server)"
    participant Wire as "network (Seamless)"
    participant RP as "TlpRemotePharo<br/>(on CLIENT, via proxy)"
    participant RealUI as "REAL UIManager default<br/>(the client's screen)"

    Code->>Mgr: UIManager default confirm: 'Proceed anyway?'
    Mgr->>Mgr: isRemoteIDEConnected?
    alt client is connected
        Mgr->>Wire: remoteIDE confirm: '...' (message to the proxy)
        Wire->>RP: actually executes on the client
        RP->>RealUI: UIManager default confirm: '...' label: 'Remote question from (server)'
        Note over RealUI: REAL dialog<br/>opens on the client's screen
        RealUI-->>RP: user's answer (yes/no)
        RP-->>Wire: result
        Wire-->>Mgr: result
    else nobody connected
        Mgr->>Mgr: uses localUIManager (server's normal behaviour)
    end
    Mgr-->>Code: answer
```

This mechanism is why `cleanupEnvironmentFromRemoteTool`'s own comment mentions that, when the network drops, it is necessary to clean up "old announcers" — because while the client is connected, a large part of the server's system reactivity is, in practice, pointing back to the client's machine.

### 4.4 The most impressive case: server errors open a Debugger on the client

This same "tool registration" mechanism applies to **any** tool registered in `Smalltalk tools` (Pharo's central registry of "what to do when someone asks to inspect/debug/browse something"), not only to `UIManager`. `TlpRemoteUIManager >> registerRemoteTool:as:` records the remote tool under a name (for example `#debugger`), saving the original LOCAL tool aside, exactly as it did with `UIManager`:

```smalltalk
registerRemoteTool: aSeamlessProxy as: aNameSelector
	| existingTool |
	self shouldBeRegistered.
	existingTool := Smalltalk tools remoteToolNamed: aNameSelector.
	existingTool isSeamlessProxy
		ifFalse: [ localTools at: aNameSelector ifAbsentPut: existingTool ].
	Smalltalk tools registerRemoteTool: aSeamlessProxy as: aNameSelector.
	...
```

And `TlpDebugger`, the tool registered under `#debugger`, has this method (executed on the server side whenever a real error occurs there):

```smalltalk
TlpDebugger >> openOn: aDebugSession withFullView: aBool andNotification: aString
	UIManager default defer: [ 
		Smalltalk tools debugger openOn: aDebugSession withFullView: aBool andNotification: aString].
```

Put the two pieces together: an unhandled error anywhere in the server's code falls into Pharo's standard "open debugger" mechanism (`Smalltalk tools debugger openOn:...`) — except that `Smalltalk tools debugger` is now **a proxy pointing to the client**, because it was registered that way during the connection. The result: **an error that occurs physically on the Raspberry Pi (or any remote server) opens a real, interactive Debugger window on your laptop's screen** — with access to the server's real call stack (via proxies of `Context`/`CompiledMethod`, configured with a specific property cache, as seen in `TlpDebugger class >> configureRemotePharoNetwork:`):

```smalltalk
TlpDebugger class >> configureRemotePharoNetwork: aSeamlessNetwork
	aSeamlessNetwork
		transferByReference: (Kind of: CompiledMethod) withCacheFor: #(selector methodClass isTestMethod argumentNames);
		transferByReference: (Kind of: Context) withCacheFor: #(receiver method methodClass methodSelector isBlockContext home tempNames isDead selector sender debuggerMap outerContext outerMostContext closure);
		transferByValue: (Kind of: Slot);
		transferByReference: (Kind of: Class) withCacheFor: #(name allInstVarNames allSlots);
		transferByReference: (Kind of: Metaclass) withCacheFor: #(name allInstVarNames allSlots);
		transferByValue: (Kind of: OrderedCollection);
		transferByValue: (Kind of: Set);
		transferByValue: (Kind of: Interval);
		transferByValue: (Kind of: Array);
		transferByValue: (Kind of: DebugSession)
```

Notice the careful choice: `Context` (a call stack frame) and `CompiledMethod` (a method's compiled code) travel **by reference with cache** — you want to be able to inspect real local variables, step by step, on the real server, not a static copy. Generic data structures (`OrderedCollection`, `Set`, `Array`, `Interval`) that commonly appear inside inspected variables travel **by value** — it makes no sense to pay a network round-trip per element just to display a list in the Debugger.

---

## 5. The pluggable tool system: `TlpTool`

Neither `TelePharo-Core` knows what a Playground is nor what a Browser is — those are responsibilities of **optional** packages (`TelePharo-Playground`, `TelePharo-Browser-Client/Server`, `TelePharo-Debugger`). The bridge between "the generic core" and "the specific tools" is the abstract class `TlpTool`:

```smalltalk
TlpTool class >> for: aRemotePharo
	^self new remoteSystem: aRemotePharo

TlpTool class >> registerOn: toolsDictionary
	self subclassResponsibility   "each subclass decides under which name it registers"

TlpTool class >> configureRemotePharoNetwork: aSeamlessNetwork
	"each subclass can customise the network's transfer strategies"
```

`TlpRemoteIDE` (on the client), at initialisation, dynamically scans **all known subclasses of `TlpTool`**:

```smalltalk
TlpRemoteIDE >> setUpAvailableTools
	TlpTool allSubclassesDo: [ :each | each registerOn: tools]

TlpRemoteIDE class >> prepareRemotePharoNetwork
	| network |
	network := SeamlessNetwork new.
	TlpTool allSubclassesDo: [ :each | each configureRemotePharoNetwork: network].
	^network
```

This is a recognisable design pattern: **self-registering plugin** — you simply create a new subclass of `TlpTool`, implement `registerOn:` and `configureRemotePharoNetwork:`, and it automatically becomes available in any `TlpRemoteIDE`/`TlpRemoteUIManager`, with no need to edit any central list. Confirmed by reading the three real subclasses that exist today:

```mermaid
classDiagram
    class TlpTool {
        <<abstract>>
        -remoteSystem
        +for(aRemotePharo)$
        +registerOn(toolsDictionary)$
        +configureRemotePharoNetwork(aSeamlessNetwork)$
    }
    class TlpSystemBrowser {
        -navigationEnvironment
        -systemScope
        +registerOn(tools)
        +open()
        +browseClassNamed(aString)
        +browseImplementorsOf(aSelector)
    }
    class TlpDebugger {
        +registerOn(tools)
        +openOn(session, fullView, notification)
    }
    class TlpPlayground {
        <<actual superclass: GTPlayground>>
        -remotePharo
        +openFor(aRemotePharo)$
        +codePresentationIn(composite)
    }

    TlpTool <|-- TlpSystemBrowser
    TlpTool <|-- TlpDebugger
    note for TlpPlayground "Does NOT inherit from TlpTool!<br/>Created directly via TlpPlayground openFor:,<br/>called by the TlpRemotePharo>>openPlayground extension"
```

Worth noting a real inconsistency the code reading revealed: `TlpPlayground`, unlike `TlpSystemBrowser` and `TlpDebugger`, does **not** inherit from `TlpTool` — its actual superclass is `GTPlayground` (the class of the old GT-Toolkit Playground). It does not go through the self-registration mechanism described above; instead, it is opened directly by an explicit call (`TlpPlayground openFor: aRemotePharo`), triggered by an extension method that the `TelePharo-Playground` package adds to the `TlpRemotePharo` class itself (detail in section 7).

### 5.1 "Teaching" `TlpRemotePharo` to open each tool

Each optional package extends `TlpRemotePharo` (the central class representing "the connection") with the corresponding `openXxx` method — the same extension method pattern we saw in both previous documents (PharoThings teaching `Number` to become a `PotEnergyPin`; Seamless teaching `Object`/`Number` their `seamlessDefaultTransferStrategy`):

```smalltalk
"added by the TelePharo-Playground package:"
TlpRemotePharo >> openPlayground
	^TlpPlayground openFor: self

"added by the TelePharo-Browser-Client package:"
TlpRemotePharo >> openBrowser
	^self browser open

TlpRemotePharo >> openProcessBrowser
	^ClyProcessBrowser
		openOn: self browser navigationEnvironment 
		systemScope: self browser systemScope

TlpRemotePharo >> browser
	^tools at: #browser
```

This is why `TelePharo-Core` alone (without the Playground/Browser/Debugger packages) does not know how to open anything visual — it only knows how to connect and evaluate code (`evaluate:`). It also explains why the `Server` group of `BaselineOfTelePharo` does **not** load `TelePharo-Playground` or `TelePharo-Browser-Client`: the server does not need to know how to open a local Playground window, because opening windows is always the client's job.

---

## 6. The remote Playground: how a "Do it" actually executes on the server

This is the most technically subtle piece of the entire TelePharo, and it connects directly to a mechanism we already saw in the Seamless document (section 7.3 of that document: `processMethodExecutePrimitiveFailure:`).

### 6.1 The problem that needs solving

When you write code in the Playground and ask for "Do it" (or "Print it"), Pharo **compiles** that text into a temporary `CompiledMethod` and executes it against a receiver (`self`) and a variable context. In a normal Playground, that receiver is some local object. In a **remote** Playground, you want `self` (and any referenced variable) to resolve against the **server's** environment, and the execution to actually happen there — not for the text to be executed locally first and only the final result to "seem" remote.

### 6.2 `TlpPlayground` and `TlpRemoteDoItReceiver`

`TlpPlayground` (which, as we saw, is a subclass of `GTPlayground`) configures its code editor to use a special receiver:

```smalltalk
TlpPlayground >> codePresentationIn: composite
	| doItReceiver |
	doItReceiver := TlpRemoteDoItReceiver for: remotePharo.
	^(composite custom: (SeamlessRemoteScriptPresentation remotePeer: remotePharo))
		doItReceiver: [ :object | doItReceiver ];
		smalltalkClass: [ :object | doItReceiver ]
```

`TlpRemoteDoItReceiver` is an object that pretends to be "the receiver's class" for compilation purposes — it answers `allInstVarNames`, `allSlots`, `bindingOf:` in a way that redirects name resolution to the remote environment (`bindingOf: aString ^remotePharo remoteEnvironment bindingOf: aString`), and the `compiler` method's own comment admits it is a *"Shameless hack to get at the CompilerContext of the remote system"* — a direct quote from the source code, with no euphemisms about the nature of the trick.

And the crucial point, the method that actually fires the remote execution:

```smalltalk
TlpRemoteDoItReceiver >> withArgs: argArray executeMethod: aCompiledMethod
	^remotePharo executeDoItMethod: aCompiledMethod withArgs: argArray
```

Which in turn, on the `TlpRemotePharo` side:

```smalltalk
executeDoItMethod: aCompiledMethod withArgs: argArray
	| context |
	context := remotePeer createSyncRequestContext.	
	^context sendMessage: (MessageSend 
		receiver: nil selector: #withArgs:executeMethod: arguments: { argArray. aCompiledMethod})
```

### 6.3 Why this is not a "normal" remote call

`withArgs:executeMethod:` is not a regular Smalltalk method — it is implemented as a **VM primitive** (executing an arbitrary `CompiledMethod` against an array of arguments, without requiring the method to already be installed on a class). In the Seamless document, we saw that `SeamlessEvaluationRequest` has **special** handling precisely for when this primitive "fails" on the wrong side of the network (`processMethodExecutePrimitiveFailure:`) — it detects that the primitive's failing arguments are Seamless proxies, resolves them back to local objects, and re-executes the primitive correctly on the side that actually holds the data. This means that **the very `CompiledMethod` you just compiled in your local Playground** (the source code you typed) travels over the network as data, and is actually executed by the virtual machine on the server side — not a reinterpretation; it is remote bytecode being run by the remote VM.

```mermaid
sequenceDiagram
    participant You as "You type code<br/>in the remote Playground"
    participant Compiler as "SeamlessRemoteClassCompiler<br/>(compiles locally)"
    participant Receiver as "TlpRemoteDoItReceiver"
    participant RP as "TlpRemotePharo (client)"
    participant Wire as "Seamless"
    participant VM as "server VM"

    You->>Compiler: compiles the Playground text
    Compiler->>Receiver: bindingOf: 'someRemoteVariable'<br/>(resolves names against the REMOTE ENVIRONMENT)
    Note over Compiler: generates a real CompiledMethod,<br/>still only local, not yet executed
    Compiler->>Receiver: withArgs: #() executeMethod: theCompiledMethod
    Receiver->>RP: executeDoItMethod: theCompiledMethod withArgs: #()
    RP->>Wire: MessageSend(nil, #withArgs:executeMethod:, {#(). theCompiledMethod})
    Wire->>VM: arrives on server, primitive runs
    Note over VM: #withArgs:executeMethod: primitive<br/>executes the CompiledMethod FOR REAL,<br/>in the server's VM
    VM-->>Wire: real result of the remote execution
    Wire-->>RP: result
    RP-->>You: value appears in the Playground,<br/>as if it had run right there

```

PharoThings (first document in this series) uses exactly this same technique — `PotRemoteConnectorDoItReceiver`, which we saw in that document, is a **direct** subclass of `TlpRemoteDoItReceiver`, reusing this mechanism to allow you to write `self writeDigitalValue: 1 into: pin` in a Playground pointed at a remote hardware connector.

---

## 7. The remote Browser: navigating code that lives on another machine

`TlpSystemBrowser` (the tool registered under `#browser`) is a thin but well-designed bridge to **Calypso** — Pharo's modern System Browser (the same `Calypso-Browser` that came up in the PharoThings bug investigation for Pharo 11, in the first document of this series).

The central trick: instead of reimplementing a browser, TelePharo takes the real object that Calypso uses internally to know "which classes/packages exist" — the `ClyNavigationEnvironment` — but **asks for the instance that lives on the server**, and holds a proxy to it:

```smalltalk
TlpSystemBrowser >> navigationEnvironment
	^navigationEnvironment ifNil: [ 
		navigationEnvironment := remoteSystem evaluate: [ ClyNavigationEnvironment currentImage ] ]
```

From there, an ordinary Calypso `ClyFullBrowser` is opened **locally**, but configured to navigate using that remote environment:

```smalltalk
TlpSystemBrowser >> open
	self spawnBrowser: ClyFullBrowser withState: [ ].

TlpSystemBrowser >> spawnBrowser: aBrowserClass withState: navigationBlock
	| browser |
	browser := aBrowserClass on: self navigationEnvironment systemScope: self systemScope.
	browser disableSlowPlugins.
	browser prepareInitialStateBy: navigationBlock.
	^browser open
```

`disableSlowPlugins` is a direct and honest optimisation: some Calypso plugins (probably heavy analyses, like dead code detection or metrics) would make sense running locally, but would cost far too much in network requests if each internal query required a round-trip — so they are disabled specifically for remote browsing. This was not confirmed by reading the `disableSlowPlugins` implementation itself (it belongs to Calypso, not TelePharo — **not verified** exactly), but the intent is clear from the method name and the context in which it is called.

All navigation queries — "implementors of", "references to", "senders of" — become Calypso queries (`ClyMessageImplementorsQuery`, `ClyClassReferencesQuery`, `ClyMessageSendersQuery`) executed against that remote environment, which fires real network requests underneath but transparently to Calypso (which does not know, and does not need to know, that it is browsing something remote).

### 7.1 Navigating from within the Playground's own code editor

A subtle but interesting integration: inside the code editor of the remote Playground itself, menu actions like "Browse it", "Implementors of it", "References to it" also work, remotely:

```smalltalk
"extension in SeamlessRemoteScriptPresentation, used by the Playground"
browseIt
	self announce: (TlpScriptEditorRequest for: #browseRemoteClass: inContext: remotePeer)
```

**Continuity note with the first document in this series**: `TlpScriptEditorRequest` has `GLMTextEditorRequest` as its superclass — exactly the same class from the old GT-Toolkit/Glamour that we identified as **obsolete in Pharo 11** during the PharoThings bug investigation (Group 3 of that analysis). In other words: this specific feature — navigating the browser from a text selection inside the remote Playground — is subject to the same compatibility issue already mapped, this is not a new discovery, but it is worth reinforcing here because this is exactly the kind of functionality that this broken mechanism affects.

---

## 8. A complete real example, end to end

Putting everything together, we follow the official script from the PharoThings quick-start guide (already verified in the first document of this series, read directly from the embedded `WelcomeHelp`), complemented with what we learned by reading each step's source code.

### 8.1 Preparing the server

```smalltalk
"inside the Raspberry Pi's image (or via command line:
 pharo --headless Server.image remotePharo --startServerOnPort=40423)"
TlpRemoteUIManager registerOnPort: 40423.
```

At this moment (section 4.2): a `SeamlessNetwork` is created, a Seamless server starts listening on port 40423, and the `UIManager default` of that image is replaced by the newly created `TlpRemoteUIManager` — but still **without** any client connected, so everything continues to behave exactly as before (`requestUserBy:` falls through to `localUIManager`).

### 8.2 Connecting from the client side

```smalltalk
remotePharo := TlpRemoteIDE connectTo: (TCPAddress ip: #[127 0 0 1] port: 40423).
```

This triggers the entire sequence from section 3.1: creates/reuses the local `SeamlessNetwork`, obtains a `BasysRemotePeer`, fetches the server's `TlpRemoteUIManager`, and **registers** the client's tools in it — this is the exact moment when the server begins to know someone is connected, and the routing from section 4.3 activates.

### 8.3 Inspecting the remote hardware (bridge to the PharoThings document)

```smalltalk
remoteBoard := remotePharo evaluate: [ RpiBoard3B current ].
remoteBoard inspect.
```

`evaluate:` (seen in section 3, it is simply a pass-through to Seamless's `remotePeer evaluate:`) executes the block `[ RpiBoard3B current ]` **entirely** on the server — which, as we saw in the first document, triggers the initialisation of a real `PotBoard` if one does not yet exist, already connected to the Raspberry Pi's physical GPIO. The returned `PotBoard` becomes a `SeamlessProxy` on the client side (transferred by reference, the `Object` default), and `inspect` opens a local Inspector **on that proxy** — which, as we saw in the PharoThings document (section 9, on `StInspector`/GTTools), tries to dynamically query the object for its "presentations" — every click in the Inspector, every tab, is potentially a new network round-trip.

### 8.4 Opening the full tools

```smalltalk
remotePharo openPlayground.
remotePharo openBrowser.
remotePharo openProcessBrowser.
```

Each of these triggers exactly the flows from sections 6 and 7: a new local `TlpPlayground`, with `TlpRemoteDoItReceiver` configured to run "Do it" on the server; a local `ClyFullBrowser` navigating the remote `ClyNavigationEnvironment`; a `ClyProcessBrowser` showing the processes (green threads) actually running in the server's image.

### 8.5 The moment something goes wrong

Continuing the example: suppose that inside the newly opened remote Playground you write and execute:

```smalltalk
remoteBoard writeDigitalValue: 1 into: (remoteBoard pinWithId: 999).
"pin 999 does not exist on this board!"
```

Following the complete chain already documented across the three documents in this series: the code is compiled locally (section 6.2), sent as a real `CompiledMethod` for remote execution (section 6.3), and when running on the server, `pinWithId: 999` (recalling from the PharoThings document: `connectors detect: [...]`) finds no connector with that id and signals a `SystemExceptions.NotFound` (or similar) — a real error, on the real server.

```mermaid
sequenceDiagram
    participant You as "You, in the remote Playground"
    participant Client as "Your image (client)"
    participant Wire as "network"
    participant Server as "Raspberry Pi image (server)"
    participant Kernel as "server's Pharo kernel<br/>(detects the error)"

    You->>Client: runs Do it (writeDigitalValue:into: with invalid pin)
    Client->>Wire: withArgs:executeMethod: (real CompiledMethod)
    Wire->>Server: executes for real
    Server->>Kernel: pinWithId: 999 → not found → signals error
    Kernel->>Kernel: no local handler catches the error →<br/>falls through to the "open debugger" standard mechanism
    Kernel->>Kernel: Smalltalk tools debugger openOn:...
    Note over Kernel: but #debugger was registered as<br/>a proxy pointing to the CLIENT (section 4.4)!
    Kernel->>Wire: (remote message to the client)
    Wire->>Client: TlpDebugger opens for real, locally
    Client-->>You: Debugger window appears on YOUR screen,<br/>with the server's real call stack
```

This is the perfect closing of the cycle: you wrote a "Do it" that ran physically on another machine, and when it broke, the debugging tool appeared on your own screen, with real interactive access to the error state — not a log, not a text stack trace, a complete and navigable Debugger.

### 8.6 Closing the session

```smalltalk
remotePharo saveImage.
TlpRemoteIDE disconnectAll.
```

`saveImage` (section 3, read in full) fires an asynchronous `Smalltalk saveSession` on the server, inside its own dedicated process, and carefully closes and reopens the connection before continuing — because saving a Pharo image is a state-sensitive operation, and it would not be safe to leave pending network calls during the process. `disconnectAll` closes everything and, on the server side, fires `restoreLocalTools` on each affected `TlpRemoteUIManager` — returning to the server its original `UIManager` and tools, as if TelePharo had never been there.

---

## 9. Full flow summary

```mermaid
flowchart TB
    A["Server: TlpRemoteUIManager registerOnPort:<br/>hijacks the system UIManager"] --> B["Client: TlpRemoteIDE connectTo:<br/>connects via Seamless, registers tools"]
    B --> C{"What do you do next?"}

    C -->|"openPlayground"| D["TlpPlayground + TlpRemoteDoItReceiver<br/>Do it compiles locally, EXECUTES remotely<br/>via withArgs:executeMethod:"]
    C -->|"openBrowser"| E["TlpSystemBrowser + Calypso<br/>navigates remote ClyNavigationEnvironment"]
    C -->|"openProcessBrowser"| F["ClyProcessBrowser over the<br/>remote environment"]
    C -->|"evaluate: [...]"| G["entire block runs on server,<br/>result comes back as proxy or value"]

    D --> H{"Error on server?"}
    G --> H
    H -->|"yes"| I["Smalltalk tools debugger<br/>= proxy to client<br/>→ Debugger opens ON YOUR SCREEN"]
    H -->|"no"| J["normal result comes back"]

    E --> K["confirm:/inform:/request:<br/>fired by the remote Calypso"]
    K --> L["TlpRemoteUIManager redirects<br/>to the client's REAL UIManager"]
```

---

## 10. Quick glossary (TelePharo-specific terms)

- **`UIManager`:** the Pharo kernel singleton responsible for all generic user interaction (confirmations, prompts, opening the Debugger). TelePharo replaces it entirely on the server while an active connection exists.
- **`UIManager` hijacking:** the technique, seen in section 4, of directly replacing the `Default` class variable of `UIManager` with an instance of `TlpRemoteUIManager`, redirecting all system interaction.
- **`TlpTool`:** the abstract class that defines the "pluggable remote tool" pattern — each concrete tool (Browser, Debugger) self-registers via reflection, without the TelePharo core needing to know it exists.
- **Self-registering plugin:** the `TlpTool allSubclassesDo: [...]` pattern — dynamically scanning all known subclasses of a class to discover "what exists", instead of maintaining a hardcoded central list.
- **`TlpRemoteDoItReceiver`:** the object that pretends to be "the receiver's class" during compilation of a "Do it" in the remote Playground, redirecting variable name resolution to the server's environment.
- **`withArgs:executeMethod:`:** a low-level VM primitive that executes an arbitrary `CompiledMethod` against an array of arguments — used by TelePharo to send freshly compiled code to be truly executed on the remote side.
- **Calypso:** Pharo's modern System Browser framework (not part of TelePharo or Seamless — it is a reused external dependency). TelePharo does not reimplement it; it simply feeds it a `ClyNavigationEnvironment` that points to the remote side.
- **`ClyNavigationEnvironment`:** the central Calypso object that knows "which classes, methods, and packages exist" in a system — when obtained remotely via Seamless, it makes the entire Browser navigate data from another machine without knowing it.
- **Remote processes (via `ClyProcessBrowser`):** the green processes (Pharo's own lightweight processes) shown in the remote Process Browser are the real processes running in the server's image, not a local simulation.
- **`TlpRemotePharo`:** the central client-side object representing a specific connection — it is the object to which the `openPlayground`/`openBrowser`/`openProcessBrowser` extensions, added by optional packages, are attached.
- **Extension method "teaching" an existing class:** the same pattern seen in both previous documents — optional packages (`TelePharo-Playground`, `TelePharo-Browser-Client`) add methods to `TlpRemotePharo` from outside, without the core (`TelePharo-Core`) needing to know they exist.

---

## 11. What this analysis does not cover (transparency)

To be honest about the limits of what was actually verified in this pass (LLM Analysis):

- The ~30 `Cly*.extension` extensions inside `TelePharo-Browser-Server` (which teach Calypso's internal objects — queries, scopes, tree items — to behave well when transferred by Seamless) were sampled (I read 3 of them in full: `ClyScope`, `ClyQuery`, `ClyBrowserItem`) to understand the general pattern, not read one by one. The pattern identified — several Calypso internal classes using `SeamlessTransferStrategy defaultByGlobalName` or `defaultByValue` instead of the `Object` default (by reference) — is consistent in the three I read, but I make no claim that the remaining ~27 follow exactly the same logic without exception.
- I did not open the implementation of `SeamlessRemoteClassCompiler` or `SeamlessRemoteClassCompilationContext` (mentioned as the special compiler used by `TlpRemoteDoItReceiver` and for code styling in the remote Browser) — their role was described by name, by the `"Shameless hack..."` comment found in the code, and by the observable effect, but not line by line.
- `TlpRemotePharoCommandLineHandler` (the class that enables `pharo --headless Server.image remotePharo --startServerOnPort=40423` on the command line) was identified and confirmed as a real `CommandLineHandler`, but the body of the `activate` method was not opened — the exact details of command-line argument parsing were not confirmed.
- `disableSlowPlugins` (called by `TlpSystemBrowser` when opening a remote browser) belongs to Calypso, not to TelePharo — the intent was described by name and context, not by the actual implementation, which was not opened.
- `SeamlessRemoteScriptPresentation` (used by both the Playground and parts of the Browser) was not read in full — only the extensions that TelePharo adds to it (`browseIt`, `implementorsOfIt`, etc.).
- I did not trace who exactly listens to the `announce:` of the `TlpScriptEditorRequest` event on the other side (presumably something in `TlpSystemBrowser` or in `SeamlessRemoteScriptPresentation` itself, but the exact subscriber was not confirmed).