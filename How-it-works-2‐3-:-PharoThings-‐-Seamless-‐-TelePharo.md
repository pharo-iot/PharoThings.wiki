# How it works - Seamless

> Technical reference document, written from a direct reading of the Seamless source code (`pharo-ide/Seamless`) and its dependencies (Ghost, Basys, TostSerializer, ReadWriteLock), available locally under `pharo-local/iceberg`. Every code excerpt cited here was read from a real file during this analysis — where a conclusion is an inference (rather than a direct reading), this is explicitly noted in the text.
>
> This document follows the same format as the previous document on PharoThings, and assumes the reader already has a basic understanding of Pharo (image, Playground, messages). New terms specific to Seamless are explained the first time they appear, and there is a glossary at the end.
>
> Connection to the previous document: PharoThings uses Seamless under the hood to implement `PotRemoteBoard` and the entire "remote development" flow (section 8 of that document). This document explains **how Seamless makes that magic work**, from the inside out.
>
> *This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*

---

## 1. What Seamless is, in one sentence

Seamless is a Pharo framework that makes an object living in **another Pharo image, running on another machine**, look like an ordinary local object in your own image — you send messages to it normally (`remoteTranscript show: 'hello'`), and behind the scenes that message travels over the network, executes for real on the other side, and the result comes back to you, all transparently. This technique has a name: **transparent distributed proxy**, and it is the same general principle behind RMI in Java or distributed objects in Erlang/Akka — taken to the extreme that only a reflective environment like Smalltalk allows, as we will see in section 4.

The excerpt below, taken literally from the class comment of `SeamlessNetwork` (the framework's entry point), summarises the practical effect better than any explanation:

```smalltalk
network := SeamlessNetwork new.
network startServerOn: 40422.

"on the other side (or the same side, for testing):"
remoteSmalltalk := network environmentAt: (TCPAddress ip: #[127 0 0 1] port: 40422).
remoteTranscript := remoteSmalltalk at: #Transcript.
remoteTranscript open; show: 'remote message'; cr.
```

These four lines actually open the Transcript (the log/console window) **in the remote image**, and write to it — text that only appears on the other computer's screen, not on yours. `remoteTranscript` looks like an ordinary variable, but every message sent to it (`open`, `show:`, `cr`) travels over the network.

---

## 2. Where Seamless fits: four layers, each from a different repository

Unlike PharoThings (which is a single cohesive project), Seamless is built **on top of three independent frameworks**, each solving a specific problem. This became clear by reading the superclass declarations of the central objects — `SeamlessRemotePeer` inherits from `BasysRemotePeer`, `SeamlessNetwork` inherits from `BasysNetwork`, `SeamlessProxy` inherits from `GHObjectGhost`, and the transport uses `TostTransport`/`TostTransporter`. None of these four is part of Seamless itself — they are separate libraries, cloned as their own repositories.

```mermaid
flowchart TB
    subgraph App["Your code (application layer)"]
        A1["remoteObj doSomething: 42"]
    end

    subgraph Seamless["Seamless (this document)"]
        direction TB
        S1["SeamlessProxy / SeamlessObjectReference<br/>(identity of the remote object)"]
        S2["SeamlessNetwork / SeamlessDistributedObjects<br/>(registry of what has been exported)"]
        S3["SeamlessRequest / SeamlessRequestContext<br/>(request/response protocol)"]
        S4["SeamlessTransferStrategy<br/>(by value? by reference? deep copy?)"]
    end

    subgraph Ghost["Ghost (separate repository)"]
        G1["GHObjectGhost<br/>('hollow' object that intercepts EVERYTHING)"]
        G2["GHGhostBehaviour<br/>(what to do with the intercepted message)"]
    end

    subgraph Tost["TostSerializer (separate repository)"]
        T1["Compact binary format<br/>for object graphs"]
    end

    subgraph Basys["Basys (separate repository)"]
        B1["BasysNetwork / BasysRemotePeer<br/>(peers, connection pool)"]
        B2["BasysConnection<br/>(real TCP socket)"]
    end

    App --> S1
    S1 --> G1
    S2 --> B1
    S3 --> B1
    S1 -.uses for serialisation.-> T1
    B1 --> B2
    G1 --> G2
```

Each layer answers its own question:

- **Ghost** answers: *"how do I make an object that intercepts absolutely any message, even the most basic ones like `==` or `printString`?"* — it is purely about object metaprogramming, and knows nothing about networking.
- **Basys** answers: *"how do I manage TCP connections to multiple machines, asynchronously, with a connection pool and automatic reconnection?"* — it is purely about networking, and knows nothing about Smalltalk objects.
- **TostSerializer** ("Tost") answers: *"how do I turn an arbitrary Smalltalk object graph into bytes, and back again, compactly?"* — it is purely about binary serialisation, and knows nothing about proxies or networking.
- **Seamless** is the glue that binds the three: it uses Ghost to create the proxies, Basys for the connection, Tost to encode requests — and adds the specific "distributed object" logic (registry of what has been exported, transfer strategies, exception propagation).

---

## 3. The deepest mechanism: how a Ghost proxy intercepts *everything*

This is the most sophisticated piece in the entire stack, and it is worth understanding before the rest, because it explains why Seamless can be more "transparent" than a handcrafted solution (like the `PotRemoteBoard` from PharoThings, which used `doesNotUnderstand:` in the conventional way).

### 3.1 The `superclass: nil` trick

Every normal Pharo class inherits, at the end of the chain, from `Object`. That means it already comes with dozens of ready-made methods: `printString`, `==`, `class`, `respondsTo:`... If you want to create a "ghost object" that intercepts *any* message via `doesNotUnderstand:`, those methods inherited from `Object` will **never fall through to `doesNotUnderstand:`**, because the class already knows how to respond to them — they are not "not understood".

The root class of Ghost's proxies, `GHObjectGhost`, solves this in a radical way, read directly from the file:

```smalltalk
Class {
	#name : #GHObjectGhost,
	#superclass : #nil,     "<<< does not inherit from Object! Inherits from NOTHING."
	#traits : 'GHTMinimalGhost',
	...
}
```

In Pharo, a class **can** have `superclass: nil` — an advanced feature, rarely used, that creates a completely "empty" class: no inherited methods at all, not even the most basic ones. This means that virtually **any message** sent to an instance of that class falls into `doesNotUnderstand:`, because there is no inherited implementation to intercept it first:

```smalltalk
GHObjectGhost >> doesNotUnderstand: aMessage [ 
	^self ghostBehaviour intercept: aMessage to: self
]
```

The price of this total transparency is that even operations considered "primitive" and universal (`==`, `perform:`, `identityHash`) must be **reimplemented manually**, because they come from nowhere. That is what the *traits* (reusable behaviour mixins) declared by the class are for — `GHTMinimalGhost` (defines `==`, `perform:`, `yourself`), `GHTNotNilGhost` (defines `isNil`, `ifNil:` — because a Ghost is never `nil`, but without this trait it would not even know how to answer that), `GHTIdentifiedGhost` (defines `=`/`hash` using identity). These three traits, read in full, reveal the exact list of what had to be "brought back" manually:

```mermaid
classDiagram
    class GHObjectGhost {
        <<superclass is nil>>
        +doesNotUnderstand(aMessage)
        +ghostBehaviour()
    }
    class GHTMinimalGhost {
        <<trait>>
        +isIdenticalTo(anObject)
        +isNotIdenticalTo(anObject)
        +perform(selector, args)
        +yourself()
    }
    class GHTNotNilGhost {
        <<trait>>
        +isNil()
        +ifNil(block)
    }
    class GHTIdentifiedGhost {
        <<trait>>
        +equals(anObject)
        +hash()
        +identityHash()
    }
    class SeamlessProxy {
        -reference: SeamlessObjectReference
        +asLocalObject()
        +performRemoteMessage(aMessage)
    }
    class SeamlessProxyBehaviour {
        +send(aMessage, aProxy)
    }

    GHObjectGhost <|-- SeamlessProxy
    GHTMinimalGhost <|.. GHObjectGhost : used via trait
    GHTNotNilGhost <|.. SeamlessProxy : used via trait
    GHTIdentifiedGhost <|.. SeamlessProxy : used via trait
    SeamlessProxy --> SeamlessProxyBehaviour : ghostBehaviour
    SeamlessProxy --> SeamlessObjectReference : reference
```

`SeamlessProxy`, the class you actually receive when you ask for a remote object, is declared as follows (read directly from the file):

```smalltalk
Class {
	#name : #SeamlessProxy,
	#superclass : #GHObjectGhost,
	#traits : 'GHTNotNilGhost + GHTIdentifiedGhost',
	#instVars : [ 'reference' ],
	...
}
```

In other words: a `SeamlessProxy` is, in practice, **an empty object that carries only one reference** (`reference`, a `SeamlessObjectReference`, section 5) pointing to where the real object lives.

### 3.2 "Meta messages": the exception that proves the rule

There is an interesting detail that avoids a practical problem: if **every** message were intercepted and sent over the network, common Pharo development tools (Inspector, Debugger) would break when trying to display a proxy on screen, because `printString` would also travel over the network — slow, and a problem if the network is down right at the moment you want to inspect an error.

`GHGhostBehaviour` solves this with the concept of a **meta message** — a configurable set of selectors (default is `GHMetaLevel standard`) that are **not** intercepted and are instead executed locally, "the normal Smalltalk way":

```smalltalk
GHGhostBehaviour >> intercept: aMessage to: anObject [
	^(self isMetaMessage: aMessage)
		ifTrue: [ self executeMetaMessage: aMessage on: anObject ]
	 	ifFalse: [ self send: aMessage to: anObject ]
]
```

And `SeamlessProxyBehaviour`, the concrete implementation used by Seamless, is short and direct — any message that is **not** a meta message falls straight through to the reference:

```smalltalk
SeamlessProxyBehaviour >> send: aMessage to: aSeamlessProxy [
	^aSeamlessProxy performRemoteMessage: aMessage
]
```

---

## 4. `SeamlessObjectReference`: the identity of the remote object

If the `SeamlessProxy` is "empty", the object it holds internally does the heavy lifting: `SeamlessObjectReference`. It represents, on this side, **the identity** of an object that lives on the other side — like a "tracking number" that never changes, even if the real object passes through several network hops.

The central excerpt, read from the file (`performRemoteMessage:` is called by `SeamlessProxy >> performRemoteMessage:`, which in turn is called by `SeamlessProxyBehaviour >> send:to:` from the previous section):

```smalltalk
SeamlessObjectReference >> performRemoteMessage: aMessageSend [
	messagesCache ifNotNil: [ 
		messagesCache at: aMessageSend selector ifPresent: [ :v | ^v ] ].
	^self performRemoteMessageWithoutCache: aMessageSend
]

SeamlessObjectReference >> performRemoteMessageWithoutCache: aMessageSend [
	| context |
	context := senderPeer createSyncRequestContext.
	^context sendMessage: aMessageSend
]
```

Each `SeamlessObjectReference` holds three essential things, directly from `instVars`:

- **`id`** — a number, unique **within the peer that created the reference** (not globally unique on its own).
- **`ownerPeerId`** — identifies **who really owns** the object (who holds the real copy, not a reference).
- **`senderPeer`** — the peer from whom this specific reference **just arrived** — which may not be the owner! An object can pass through several hands in a network with more than two peers, and the reference remembers the last "postman", not necessarily the "original sender".

The pair **(`id`, `ownerPeerId`)** together form a globally unique identity — this is how `=`/`hash` are implemented (`id = anObject id and: [ ownerPeerId = anObject ownerPeerId ]`), which guarantees that if the same reference circulates through three different machines, it is still recognised as "the same object".

Another elegant detail: `messagesCache`. Some transfer-by-reference strategies (section 6.2) allow **preloading** the result of certain messages alongside the reference itself, to save a network round-trip later — for example, the name of an object, or its type. If the message you sent is already in the cache, not even a network request is fired.

```mermaid
flowchart LR
    Proxy["SeamlessProxy<br/>(local 'empty' object)"] -->|holds| Ref["SeamlessObjectReference"]
    Ref -->|id| ID["3 (unique only IN THIS peer)"]
    Ref -->|ownerPeerId| Owner["peer that owns the real object"]
    Ref -->|senderPeer| Sender["last peer that forwarded this reference"]
    Ref -->|messagesCache| Cache["Optional Dictionary:<br/>selector → precomputed result"]
```

---

## 5. `SeamlessNetwork` and `SeamlessDistributedObjects`: the registry of what has been exported

Each Pharo image participating in a Seamless network runs an instance of `SeamlessNetwork` (which extends `BasysNetwork`, the pure Basys layer for peers/connections). Inside it lives a `SeamlessDistributedObjects` — a bidirectional, thread-safe registry between **local objects** and **their references**:

```smalltalk
Class {
	#name : #SeamlessDistributedObjects,
	#instVars : [
		'network', 'lock', 
		'objectsToReferences',      "IdentityDictionary: local object → reference"
		'referencesToObjects',      "Dictionary: reference → local object"
		'lastReferenceId'
	],
	...
}
```

`lock` is a `ReadWriteLock` (another external library, reused) — because multiple connections may be processing requests simultaneously (each network connection has its own process, section 8), so this registry must be safe for concurrent access.

The key point is understanding that **each peer only creates a reference for an object the first time it needs to be exported** — subsequent calls to the same object reuse the existing reference (this is what `objectsToReferences` guarantees, being an `IdentityDictionary`: same object identity → same reference always):

```smalltalk
SeamlessDistributedObjects >> referenceFor: anObject ifNewUse: refCreationBlock [
	| reference |
	reference := lock criticalRead: [ objectsToReferences at: anObject ifAbsent: [ nil ] ].
	reference ifNil: [ 
		lock criticalWrite: [ 
			reference := self createNewReferenceFor: anObject by: refCreationBlock.
			objectsToReferences at: anObject put: reference.
			referencesToObjects at: reference put: anObject ]
	].
	^reference
]
```

And the reverse path — when a reference **arrives from outside**, the local peer decides whether it already knows this object (and returns the real object, if it is the owner) or whether it needs to create a proxy to represent it:

```smalltalk
SeamlessNetwork >> objectFor: aSeamlessObjectReference [
	^distributedObjects 
		at: aSeamlessObjectReference
		ifAbsentUseProxy: [ aSeamlessObjectReference createProxy]
]
```

This is the heart of what makes references **bidirectional and recursive** with no extra effort: when a reference comes back to the peer that originally created it, it does not create a proxy — it recognises that it is the owner, and returns the real object from its own table. This is why an object can "go around" the network (A sends to B, B sends back to A) and A receives the original object itself, not a copy or a proxy of itself.

```mermaid
sequenceDiagram
    participant Local as "Peer A (you)"
    participant Reg as "SeamlessDistributedObjects (of A)"
    participant Net as "network"
    participant Reg2 as "SeamlessDistributedObjects (of B)"
    participant Remote as "Peer B"

    Note over Local: you have a local object, e.g. an Array
    Local->>Reg: referenceFor: myArray
    Reg->>Reg: does a reference already exist for this object?
    alt not yet
        Reg->>Reg: creates a new SeamlessObjectReference<br/>(incremental id, ownerPeerId = A)
    end
    Reg-->>Local: reference
    Local->>Net: sends the REFERENCE (not the object) to B
    Net->>Reg2: reference arrives at B
    Reg2->>Reg2: is the reference's ownerPeerId B?
    Note over Reg2: no, it is A — so B is not the owner
    Reg2->>Reg2: objectFor: creates a SeamlessProxy<br/>and registers it in B's own table
    Reg2-->>Remote: SeamlessProxy (points back to A)
```

Another detail worth noting is automatic cleanup: when a `SeamlessSyncRequestContext` for a request finishes (`return:`), it calls `self network removeDistributedObject: self` — request contexts are themselves temporary distributed objects (used so the network knows where to send the response back), and they are removed from the registry as soon as the request completes, to avoid memory leaks from stale request entries.

---

## 6. Transfer strategies: what travels over the network and how

This is, in practice, the most important decision you make when using Seamless in a real project: **when you send an object as an argument (or receive one as a result), does it become a copy of data, or a live reference that still points back to its origin?** Seamless answers this with a pluggable strategy system, with a class comment (`SeamlessTransferStrategy`) that describes the general mechanism well.

### 6.1 The six strategies, read one by one

| Strategy | What happens | Default for |
|---|---|---|
| **By value** (`SeamlessTransferByValueStrategy`) | Shallow copy of the object — but the object itself can customise how its internal content is copied (via `prepareValueForTransferBy:`) | `Number`, `String`, `Boolean`, `Character`, `DateAndTime`, `UUID`, `nil` |
| **By reference** (`SeamlessTransferByReferenceStrategy`) | Creates a `SeamlessObjectReference` and transmits it; the other side receives a `SeamlessProxy`. Identity preserved, but every message costs a network round-trip (unless you use `withCacheFor:`) | `Object` in general (and therefore any class that does not override the method) |
| **Deep copy** (`SeamlessTransferByDeepCopyStrategy`) | Recursively copies the ENTIRE reachable object graph — no connection to the original survives | no class by default; only on explicit request |
| **Referenced copy** (`SeamlessTransferByReferencedCopyStrategy`) | Sends a full copy, but still creates a reference linking the remote copy to the original — a middle ground between copy and reference | no class by default; explained in more detail below |
| **By global name** (`SeamlessTransferByGlobalNameStrategy`) | Sends no state at all — sends only a *name* (`SeamlessWellKnownObject`), and the other side resolves it locally using the global variable of the same name. Used to represent remote classes/globals as if they were the equivalent local globals | no class by default; used on explicit request, typically for classes known on both sides |
| **Default strategy** (`SeamlessDefaultTransferStrategy`) | Not really a strategy — it is a "wildcard" that defers to the object itself to decide, by calling `anObject seamlessDefaultTransferStrategy`. Useful for reconfiguring a network without losing the default behaviour of a specific subset of objects | used internally as a fallback |

Confirming with real code where each class defines its default (read from the `.extension.st` files in the Seamless package itself):

```smalltalk
"Object.extension.st — every object, by default, is transferred by reference"
Object >> seamlessDefaultTransferStrategy [
	^SeamlessTransferStrategy defaultByReference 
]

"Number.extension.st — numbers are the exception, they travel as data"
Number >> seamlessDefaultTransferStrategy [
	^SeamlessTransferStrategy defaultByValue
]
```

This explains a phrase that may sound strange at first: *"by default, objects are transferred by reference"* — which is the opposite of what most developers assume coming from other languages (where, without a distributed-object framework, anything crossing a network boundary normally becomes a data copy, like JSON). In Seamless, the default posture is "preserve identity" — only the types considered "pure data" (number, string, boolean, date) have an automatic exception.

### 6.2 Message cache: optimising the by-reference case

The by-reference strategy has an interesting performance trick — `withCacheFor:`, which lets you say "when you create this reference, go ahead and evaluate these messages right now and send the results along for free":

```smalltalk
SeamlessTransferByReferenceStrategy >> prepareTransferObjectFor: anObject by: anObjectTransporter [
	| reference |
	reference := anObjectTransporter referenceFor: anObject.
	reference pointsToRemoteObject ifTrue: [ ^reference ]. 
	cachedMessages do: [ :each | 
		reference cacheMessage: each with: (anObject perform: each)].
	^reference
]
```

We saw exactly this pattern being used by **PharoThings** in the previous document — `PotRemoteDeviceTransferStrategy` and `PotRemotePinTransferStrategy` (which extend `SeamlessTransferByReferenceStrategy`) use `cacheMessage:with:` to bundle `name`, `isPeripheralsPin`, and `id` alongside a pin/device reference, avoiding 3 extra network round-trips just to display basic information in the Inspector.

### 6.3 Deep copy vs. referenced copy: the subtle difference

`ByDeepCopy` and `ByReferencedCopy` look similar (both send a real copy, not a simple reference), but they have an important identity difference, confirmed by real tests in the repository itself (`SeamlessRealCommunicationTests`):

- **Deep copy:** the object that arrives on the other side **has no link** back to the original — it is, for all purposes, a new independent object.
- **Referenced copy:** the object that arrives **is a copy**, but Seamless creates an internal reference linking the two — if the original owner is queried (or reached via `objectFor:`), the identity structure still exists underneath.

The test `testGettingRemoteObjectAsReferencedCopy` illustrates the use case well: you send a `Point` by referenced copy; the array that comes back to the sender side **is the same original `Point` object** (`returnedOriginalPoint should be: point`), while the server side holds **a separate, equal but non-identical copy** (`serverSideArray first should equal: point. serverSideArray first should not be: point`). Each side sees the identity that makes sense for it — the side that created the object continues to see the real object; the other side sees a copy that behaves identically but does not share state.

```mermaid
flowchart TB
    Obj["A Point (2@3)"] --> Choice{"Which strategy?"}

    Choice -->|"By value"| V["Simple shallow copy.<br/>No identity tracking."]
    Choice -->|"By reference"| R["SeamlessObjectReference + SeamlessProxy.<br/>Every message = 1 network round-trip<br/>(unless cached)"]
    Choice -->|"Deep copy"| D["Full recursive copy.<br/>Zero connection to the original."]
    Choice -->|"Referenced copy"| RC["Full copy AND registered.<br/>Original stays original on one side;<br/>independent copy on the other."]
    Choice -->|"Global name"| GN["Neither copy nor reference:<br/>just a Symbol.<br/>Resolved locally by name."]
```

---

## 7. The request protocol: how a message becomes a round-trip

We now reach the operational core: what actually happens, step by step, when `SeamlessProxyBehaviour >> send:to:` decides a message needs to go over the network.

### 7.1 `SeamlessRequestContext`: who asked, who answers

Every communication in Seamless goes through a **request context** — an object that represents "who made the request" and knows how to return the result to that someone. The most commonly used variant is `SeamlessSyncRequestContext` — **synchronous**, meaning the process that made the request **blocks** (waits) until the response arrives:

```smalltalk
SeamlessSyncRequestContext >> sendRequest: aSeamlessRequest [ 
	aSeamlessRequest context: self.
	senderProcess := Processor activeProcess.
	self performRequestSend: aSeamlessRequest.
	^resultDelivery deliverResultFor: aSeamlessRequest
]
```

`resultDelivery deliverResultFor:` is the blocking point — internally it uses a waiting mechanism (I did not open `SeamlessRequestResultDelivery` in full during this analysis, so I will not assert exactly which synchronisation primitive it uses underneath — **not verified** for this specific detail — but the observable behaviour, confirmed by the class comment and the tests, is: the Pharo process that called `evaluate:`/sent the message literally pauses there, and only continues when the response arrives over the network).

### 7.2 The complete cycle of a remote message

Putting together everything we have seen so far (Ghost intercepts → Proxy delegates to Reference → Reference creates a Context → Context sends a Request over the network → on the other side the Request executes → result comes back), the complete cycle for `proxy foo: 42` looks like this:

```mermaid
sequenceDiagram
    participant Code as "Your code"
    participant DNU as "doesNotUnderstand:<br/>(GHObjectGhost)"
    participant Behav as "SeamlessProxyBehaviour"
    participant Ref as "SeamlessObjectReference"
    participant Ctx as "SeamlessSyncRequestContext"
    participant Peer as "SeamlessRemotePeer (local)"
    participant Basys as "BasysConnection<br/>(TCP socket)"
    participant PeerR as "remote peer"
    participant Req as "SeamlessMessageSendRequest<br/>(executing on the other side)"
    participant RealObj as "real object (remote owner)"

    Code->>DNU: proxy foo: 42
    DNU->>Behav: ghostBehaviour intercept:to:
    Behav->>Ref: performRemoteMessage: (foo: 42)
    Ref->>Ctx: senderPeer createSyncRequestContext
    Ctx->>Ctx: sendMessage: → sendRequest:<br/>(wraps as SeamlessMessageSendRequest)
    Ctx->>Peer: performRequestSend:
    Peer->>Basys: sendObject: (serialised with Tost)
    Basys-->>PeerR: bytes arrive over the network
    PeerR->>Req: network process:receivedFrom: → executeFor:
    Req->>RealObj: valuable value<br/>(the real MessageSend executes here)
    RealObj-->>Req: result (or exception, or non-local return)
    Req-->>Basys: SeamlessReturnValueResult (or another type)
    Basys-->>Peer: bytes return
    Peer->>Ctx: context return: result
    Ctx->>Ctx: resultDelivery shipResult:<br/>(releases the waiting process)
    Ctx-->>Code: returns the value,<br/>original process continues
```

The subtle and elegant point here: when `RealObj` (the real object, on the owner side) executes the method, it executes **normally**, with no knowledge that it was called remotely — because the `MessageSend` that arrived already had its `receiver` resolved back to the real local object (by the same `SeamlessDistributedObjects >> objectFor:` logic from section 5), not a reference or proxy. From the perspective of the object being called, it is an ordinary method call.

### 7.3 The four possible outcomes of a remote execution

`SeamlessEvaluationRequest` (the parent class of `SeamlessMessageSendRequest`) documents, in its own class comment, the four possible outcomes of running something on the remote side — and I confirmed each one by reading the related code:

1. **Normal success** → wrapped in `SeamlessReturnValueResult`, whose `returnValue` simply returns the value.
2. **An exception was signalled** → wrapped in `SeamlessThrowExceptionResult`, containing a `SeamlessRemoteException` (a "flattened" copy of the original error, holding only the text — `SeamlessRemoteException class >> for: anException [ ^self new messageText: anException printString ]`). On the requesting side, `returnValue` re-signals that error (`exception signal`), so the `on:do:` handler you wrote locally catches the exception normally — it just came from another machine.
3. **A non-local return** (`^value` from inside a block, attempting to "escape" out of a method that is no longer on the local call stack) → wrapped in `SeamlessNonLocalReturnResult`, holding the `homeContext` (where the `^` was trying to return to) and the value. If that `homeContext` happens to be **local** to the peer that received the result, the return is completed right there (`homeContext return: value`); if it is still a proxy (the true "home" is on a THIRD machine, further along the chain), it **re-raises** the same non-local-return mechanism (`BlockCannotReturn result:from:`) to keep propagating — allowing a `^` to cross **multiple network hops** until it finds its real home.
4. **Halt or Notification** → nothing is returned to the caller; handled locally, on the side where they occurred (so `self halt` inside a remote block opens the Debugger on the remote machine, not on yours).

```mermaid
flowchart TB
    Exec["valuable value<br/>(executing on the remote side)"] --> Outcome{"What happened?"}
    Outcome -->|"returned normally"| R1["SeamlessReturnValueResult"]
    Outcome -->|"Exception signalled"| R2["SeamlessThrowExceptionResult<br/>(SeamlessRemoteException)"]
    Outcome -->|"non-local return (^)"| R3["SeamlessNonLocalReturnResult<br/>(homeContext + value)"]
    Outcome -->|"Halt / Notification"| R4["handled LOCALLY,<br/>nothing returned to caller"]

    R1 --> Back1["caller receives the value normally"]
    R2 --> Back2["caller receives the re-signalled exception,<br/>their on:do: works normally"]
    R3 --> Choice{"is homeContext local here?"}
    Choice -->|"yes"| Back3a["^ completes right here"]
    Choice -->|"no, it's a proxy"| Back3b["re-raises BlockCannotReturn,<br/>propagates one more network hop"]
```

This last case (a non-local return crossing multiple hops) is confirmed by a real test named exactly `testEvaluatingBlockWhichCallRecursiveBlockEvaluationToSenderPeerWithNonLocalReturn` — which, notably, is marked `<expectedFailure>` in the repository itself (with the comment `self error: 'todo'`), so that **specific** case (a non-local return inside a recursive cross-peer call) is a scenario the Seamless maintainers themselves have documented as not yet fully resolved. Reporting this honestly is important, since the analysis found the test marked as an expected failure, not as a success.

---

## 8. Under the network: Basys and byte transport

Going one layer deeper, `SeamlessNetwork` extends `BasysNetwork`, and `SeamlessRemotePeer` extends `BasysRemotePeer` — Seamless does not reinvent socket management, it delegates to Basys.

Key points, read from Basys class comments:

- A `BasysNetwork` maintains a **connection pool** per remote peer, not a single fixed connection — multiple simultaneous requests can use different TCP connections in parallel.
- Peers can be **active** (open new connections on demand — typically the initiating side, "the client") or **passive** (only accept connections that arrive from outside — typically the listening side, "the server", via `BasysServer`). This distinction is exactly analogous to the one we saw in PharoThings between `RemoteToolsClient` and `RemoteToolsServer`.
- Each `BasysConnection` runs **its own dedicated Pharo process** waiting for incoming data (`incomingDataProcess`) — when an object arrives, processing it (deserialising, executing the Request) also runs in a separate process, so multiple simultaneously received requests do not block each other.

```mermaid
flowchart LR
    subgraph PeerA["Image A (e.g. your laptop)"]
        NA["BasysNetwork"]
        PA["BasysRemotePeer<br/>(active — opens connections)"]
        PoolA["Pool of BasysConnection"]
    end
    subgraph PeerB["Image B (e.g. server)"]
        NB["BasysNetwork"]
        SrvB["BasysServer<br/>(accepts connections)"]
        PB["BasysRemotePeer<br/>(passive — only receives)"]
        PoolB["Pool of BasysConnection"]
    end

    NA --> PA --> PoolA
    PoolA <==>|"1 or more TCP sockets"| PoolB
    PoolB --> PB --> NB
    SrvB --> PoolB
```

The actual encoding of bytes (what physically travels inside each connection) is done by `SeamlessTransport`, which is a specialisation of `TostTransport` (from the TostSerializer repository). The class comment of `SeamlessTransport` explains the most interesting optimisation at this layer: there is a pre-registered list of **"well-known" classes and selectors** (`collectWellKnownClasses`, `collectWellKnownObjects`) — things like `printString`, `class`, `at:put:`, `Point`, `Rectangle` — that receive a fixed short numeric index, rather than needing to write their full name every time they appear in the byte stream. This is a classic binary protocol compression technique: pay the cost of writing the full name only once; after that, repeated references cost just a few bytes.

---

## 9. A complete real example, end to end

Putting everything together, we follow an example based directly on real tests from the repository itself (`SeamlessRealCommunicationTests`), which actually spin up two real Pharo networks (well, two `SeamlessNetwork` instances in the same test image, connected via a local socket — this is how Seamless tests itself) and exchange real messages over the network.

### 9.1 Setting up both sides

```smalltalk
"SERVER side"
serverSideNetwork := SeamlessNetwork new.
serverSideNetwork startServerOn: 40422.

"CLIENT side"
clientSideNetwork := SeamlessNetwork new.
```

### 9.2 Connecting and obtaining the "remote environment"

```smalltalk
remoteEnv := clientSideNetwork environmentAt: (TCPAddress ip: #[127 0 0 1] port: 40422).
```

This returns a `SeamlessProxy` pointing to the **`Smalltalk` object on the server side** (the system's global dictionary — confirmed by reading `SeamlessRemotePeer >> remoteEnvironment`, which sends `SeamlessGetEnvironmentRequest new`). From here, any class or global variable on the server side is accessible as if it were a dictionary entry:

```smalltalk
remoteClass := remoteEnv at: #OrderedCollection.
"remoteClass is a SeamlessProxy pointing to the OrderedCollection CLASS on the server"
```

### 9.3 Creating and manipulating a real remote object

```smalltalk
remoteCollection := remoteClass new: 10 withAll: #testValue.
result := remoteCollection at: 3 ifAbsent: [ ].
```

This is a real test from the repository (`testRemoteEnvironmentInteraction`), and the expected result is `#testValue`. Notice what happened, layer by layer:

```mermaid
sequenceDiagram
    participant Client as "your code (client)"
    participant CNet as "clientSideNetwork"
    participant Wire as "network (Basys + Tost)"
    participant SNet as "serverSideNetwork"
    participant OC as "real OrderedCollection<br/>(lives only on the server)"

    Client->>CNet: environmentAt: (server address)
    CNet->>Wire: SeamlessGetEnvironmentRequest
    Wire->>SNet: executes on server side: returns Smalltalk
    SNet-->>Wire: reference by Object (default), becomes proxy on client
    Wire-->>Client: remoteEnv (SeamlessProxy for remote Smalltalk)

    Client->>CNet: remoteEnv at: #OrderedCollection
    CNet->>Wire: MessageSend(remoteEnv, #at:, #OrderedCollection)
    Note over Wire: #OrderedCollection is a Symbol → transferred BY VALUE<br/>(String/Symbol travel as data)
    Wire->>SNet: executes Smalltalk at: #OrderedCollection (on server)
    SNet-->>Wire: the OrderedCollection CLASS (it is a plain Object → by reference)
    Wire-->>Client: remoteClass (new SeamlessProxy)

    Client->>CNet: remoteClass new: 10 withAll: #testValue
    CNet->>Wire: MessageSend(remoteClass, #new:withAll:, {10. #testValue})
    Wire->>SNet: creates the real OrderedCollection on the server
    SNet->>OC: new: 10 withAll: #testValue
    OC-->>SNet: the real instance
    Note over SNet: OrderedCollection does not override<br/>seamlessDefaultTransferStrategy →<br/>uses Object's → BY REFERENCE
    SNet-->>Wire: reference (not the collection itself)
    Wire-->>Client: remoteCollection (SeamlessProxy)

    Client->>CNet: remoteCollection at: 3 ifAbsent: [ ]
    CNet->>Wire: MessageSend + empty block (transferred by value,<br/>it is a "clean" block with no external references)
    Wire->>SNet: executes at:ifAbsent: on the real collection
    SNet-->>Wire: #testValue (Symbol → by value)
    Wire-->>Client: result = #testValue (real value, no longer a proxy)
```

The most instructive detail of this example: the entire `OrderedCollection` **never leaves the server**. The client only manipulates a reference to it throughout; each operation (`at:ifAbsent:`) is a network round-trip that executes on the other side and brings back only the small piece of result needed (here, the symbol `#testValue`, which does travel by value because it is a symbol).

### 9.4 The other extreme: forcing everything by value

The test repository shows the opposite behaviour, useful for comparison — if you explicitly request that `OrderedCollection` travel by value:

```smalltalk
serverSideNetwork transferByValue: (Instance of: OrderedCollection).

remoteCollection := remoteClass new: 3 withAll: #testValue.
"remoteCollection is NO LONGER a SeamlessProxy — it is a normal
 OrderedCollection, copied, already materialised on the client side"
remoteCollection should equal: #(testValue testValue testValue)
```

The comment of the test itself (`testGettingRemoteOrderedCollectionByValueWhenItContentsPrimitiveObjects`) contains an interesting observation worth quoting directly: *"Fuel always transfers internal array of OrderedCollection as value"* — meaning that even when requesting "by value" for the collection as a whole, its internal array (`instVarNamed: 'array'`) follows the same rules recursively. **Transparency note**: this reference to "Fuel" in the test comment is interesting — Fuel is the name of another well-known binary serialiser in the Pharo ecosystem; I did not verify whether the comment is merely comparing behaviour or whether there is a direct dependency on Fuel in Tost — **not verified** in depth, this is an observation from the source code itself, not an assertion of mine.

### 9.5 The most impressive example: recursive calls between peers

To close with the case that best demonstrates how truly bidirectional Seamless is, this real test (`testEvaluatingBlockWhichCallRecursiveBlockEvaluationToSenderPeer`) has the **server** call back the **client itself**, in the middle of executing a request the client had just sent to the server:

```smalltalk
remotePeer := self connectToServerPeer.
result := remotePeer evaluate: [ (remotePeer evaluate: [ 1 + 2 ]) + 3 ].
"result should be 6"
```

The outer block `[ (remotePeer evaluate: [ 1 + 2 ]) + 3 ]` is sent to run **on the server**. But inside it, `remotePeer` (which from the client's perspective is "the proxy to the server") continues to exist as a valid reference — except that now, running physically on the server, sending `remotePeer evaluate: [1 + 2]` means **the server asking the client to run `1 + 2`** (because, on the server side, that object captured in the block points back to the client). `1 + 2` runs on the client, the result `3` comes back to the server, which adds `+ 3` = `6`, and only then does the final result return to the original client.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Server"

    Client->>Server: evaluate: [ (remotePeer evaluate: [1+2]) + 3 ]
    Note over Server: block starts running HERE
    Server->>Client: remotePeer evaluate: [ 1 + 2 ]<br/>(call BACK to the client, right in the middle of execution)
    Note over Client: 1 + 2 runs on the client
    Client-->>Server: 3
    Note over Server: continues execution: 3 + 3
    Server-->>Client: 6 (final result)
```

This is only possible because, as we saw in section 5, each peer recognises when a reference "has come home" and returns the corresponding real object rather than creating a circular proxy — in this case, the `remotePeer` object on the server side, when examined, corresponds to the identity of the original client itself.

---

## 10. Full flow summary

```mermaid
flowchart TB
    A["Your code sends a message<br/>to an object that LOOKS local"] --> B{"Is it a SeamlessProxy?"}
    B -->|"not a proxy, it is a normal object"| C["executes locally, end of story"]
    B -->|"yes, it is a proxy"| D["doesNotUnderstand:<br/>(Ghost intercepts, superclass nil)"]
    D --> E["SeamlessProxyBehaviour → SeamlessObjectReference"]
    E --> F["creates SeamlessSyncRequestContext"]
    F --> G["assembles SeamlessMessageSendRequest"]
    G --> H["Tost serialises to bytes<br/>(SeamlessTransport)"]
    H --> I["Basys sends over TCP socket"]
    I --> J["on the other side: Basys receives,<br/>Tost deserialises"]
    J --> K["SeamlessNetwork resolves the receiver<br/>back to the real object (if owner)<br/>or creates a proxy (if not owner)"]
    K --> L["executes the message for real"]
    L --> M{"result, exception or non-local return?"}
    M --> N["wraps in the correct SeamlessRequestResult"]
    N --> O["comes back the same route"]
    O --> P["SeamlessSyncRequestContext releases<br/>the waiting process"]
    P --> Q["your code receives the value,<br/>as if nothing special happened"]
```

---

## 11. Quick glossary (Seamless-specific terms)

- **Transparent proxy:** a local object that represents a remote object and intercepts every message sent to it, redirecting over the network — from the caller's perspective it is indistinguishable from the real object (except for latency and possible network errors).
- **Ghost:** the framework (separate repository) that implements the total message interception mechanism using a class with `superclass: nil`. Provides the "empty shell" that Seamless uses for its proxies.
- **`doesNotUnderstand:`:** the special Smalltalk method that intercepts any message an object does not know how to handle — the foundation of every dynamic proxy in the language.
- **Trait:** a reusable behaviour mixin in Pharo — a set of methods that can be "mixed into" multiple classes without using single inheritance. Used by Ghost to reconstruct, piece by piece, the minimal behaviour that a `superclass: nil` class has lost.
- **Meta message:** a message (such as `printString`) that a Ghost does **not** intercept — it executes locally, in the standard Smalltalk way, so it does not break development tools like the Inspector.
- **Peer:** each endpoint in a Seamless/Basys network connection — can be local (you) or remote (the other side).
- **Basys:** the framework (separate repository) for network/socket/peer management underneath Seamless. Knows nothing about Smalltalk objects being transferred — only about connections.
- **Tost / TostSerializer:** the framework (separate repository) for binary serialisation of object graphs used by Seamless to convert requests/objects into bytes and back.
- **`SeamlessObjectReference`:** the "token" that represents the identity of a remote object — carries an id, the owner peer, and the last peer that sent it.
- **`SeamlessDistributedObjects`:** the registry (bidirectional dictionary) that each peer maintains between its exported objects and the references that represent them.
- **Transfer strategy (`SeamlessTransferStrategy`):** the policy that decides whether an object crossing the network becomes a copy (by value or deep copy), a live reference (by reference), a hybrid (referenced copy), or just a name (global name).
- **Non-local return:** when a Smalltalk block uses `^value` to force the return of the **method** that created it (not just the block) — even if that block is running "far away" from the original call stack. Seamless propagates this behaviour across the network, including over multiple hops.
- **`BlockCannotReturn`:** the standard Smalltalk exception that normally signals an error (trying to return from a method context that has already finished) — repurposed by Seamless as a signalling mechanism for chaining non-local returns between peers.
- **Synchronous vs. asynchronous process:** Seamless offers `evaluate:` (blocks the calling process until the response arrives) and `evaluateAsync:` (fires and forgets) — both seen in `SeamlessRemotePeer`.
- **Connection pool:** a set of TCP sockets kept open between two peers, so multiple simultaneous requests do not have to compete for a single connection.
- **Active vs. passive peer:** an active peer can open new connections on its own initiative (typically whoever initiates communication, "the client"); a passive peer only uses connections that have already arrived from outside (typically whoever waits for connections, "the server").

---

## 12. What this analysis does not cover (transparency)

To be honest about the limits of what was actually verified in this pass (LLM Analysis):

- The exact blocking/releasing mechanism inside `SeamlessRequestResultDelivery`/`SeamlessRequestResultTimelyDelivery` (the piece that makes `SeamlessSyncRequestContext >> sendRequest:` "wait" for the response) was not opened in full — I described the observable behaviour (blocks until the response arrives, with an optional timeout configurable via `requestProcessingTimeout`), but did not confirm the exact synchronisation primitive used underneath.
- The binary format of Tost (`TostFormat` and its subclasses — `TostDuplicatedObjectFormat`, `TostNewObjectOfNewClassFormat` etc.) was understood in general terms (incremental format, reusing references to objects/classes already seen in the stream) but not byte by byte, unlike the Firmata protocol which I documented byte by byte in the PharoThings document — Tost is significantly more complex (it is a generic object-graph serialiser, not a fixed protocol with a handful of message types) and a complete treatment would require its own dedicated analysis.
- `Basys` was read through the class comments of the central pieces (`BasysNetwork`, `BasysRemotePeer`, `BasysConnection`) — I did not open the connection pool implementations (`BasysActiveConnectionPool`, `BasysPassiveConnectionPool`) method by method.
- `SeamlessLearningProxy` (mentioned inside the Ghost package as `Ghost-Learning`) appears to be a mechanism related to "learning proxies" (possibly adaptive behaviour caching) — this part was not investigated; it did not appear on the main path used by PharoThings nor in the central tests I read.
- The test `testEvaluatingBlockWhichCallRecursiveBlockEvaluationToSenderPeerWithNonLocalReturn` is marked `<expectedFailure>` in the repository itself — meaning the "non-local return crossing a recursive cross-peer call" scenario has a known gap documented by the maintainers, reported here as found, without attempting to explain or minimise it.
- The `Seamless-GTSupport` and `Seamless-Logging` packages were not investigated — by their names they appear to be integrations with GT visual tools (which, as seen in the PharoThings document, are largely obsolete in Pharo 11) and a request logging system, respectively, but neither was opened.