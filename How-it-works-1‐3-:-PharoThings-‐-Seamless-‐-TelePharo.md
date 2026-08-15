# How it works - PharoThings

> Technical reference document, written from a direct reading of the PharoThings source code (`pharo-ide/PharoThings`) and all of its dependencies (Firmata, WiringPi, TelePharo, Seamless), available locally under `pharo-local/iceberg`. Every code excerpt cited here was read from a real file during this analysis — where a conclusion is an inference (rather than a direct reading), this is explicitly noted in the text.
>
> Target audience: someone who already knows programming but is new to Pharo/Smalltalk. Terms specific to the Pharo ecosystem are explained the first time they appear, and there is a glossary at the end.

---

## 1. What PharoThings is, in one sentence

PharoThings is a Pharo library that models a hardware board (Arduino, Raspberry Pi) as a **graph of ordinary Smalltalk objects** — the board is an object, each physical connector is an object, each pin is an object — and that knows how to translate messages sent to those objects (`turn this pin on`, `read this sensor`) into real commands sent to the hardware, either over a serial protocol (Arduino) or via direct GPIO access (Raspberry Pi). It also includes a **live remote development** layer: you program and test on your laptop while the code actually runs inside a Pharo image physically connected to the Raspberry Pi, with no file copying required.

Two central ideas underpin the entire project and are worth fixing in mind before diving into code:

1. **Live programming.** In Pharo, you do not write a `main.py` and restart from scratch every time. You have an **image** — a snapshot of a universe of live objects, running in memory — and you interact with it through a **Playground** (a graphical REPL of sorts where you select an expression and ask it to be evaluated right there). PharoThings is designed for this style: you create the `board` object in the Playground, it is immediately "connected" to the hardware, and you keep sending messages to it while the program runs — with no restarts.
2. **Everything is an object, everything is a message.** There is no standalone function `digitalWrite(pin, value)`. There is a pin object, and you send it a message: `pin writeDigitalValue: 1`. This philosophy (classical Smalltalk) is why almost every class name starts with `Pot` (the project prefix, from **P**har**oT**hings or similar) and why the modelling looks "excessively object-oriented" to someone coming from C/Arduino — it is intentional.

---

## 2. Architecture overview

The system has three well-separated layers, plus an optional remote development layer on top of everything:

```mermaid
flowchart TB
    subgraph L1["Layer 1 — Domain model (PharoThings-Hardware-Core)"]
        direction TB
        A1["PotBoard<br/>(the board)"]
        A2["PotBoardConnector<br/>(a physical connector, e.g. GPIO header)"]
        A3["PotBoardPin / PotGPIO<br/>(a pin)"]
        A4["PotDevice<br/>(a device: button, LED, sensor...)"]
    end

    subgraph L2["Layer 2 — Driver (hardware access abstraction)"]
        direction TB
        B1["PotBoardDriver<br/>(abstract class)"]
        B2["ArduinoFirmataDriver"]
        B3["RpiWiringPiDriver"]
    end

    subgraph L3["Layer 3 — Protocol / native library"]
        direction TB
        C1["Firmata<br/>(serial protocol, own package)"]
        C2["WiringPi<br/>(C library via FFI)"]
    end

    subgraph HW["Physical hardware"]
        direction TB
        D1["Arduino Uno<br/>(via USB serial)"]
        D2["Raspberry Pi GPIO<br/>(the board's own physical pins)"]
    end

    L1 -->|"delegates all I/O to"| L2
    B2 --> C1 --> D1
    B3 --> C2 --> D2

    subgraph REMOTE["Optional layer — Remote development"]
        direction TB
        E1["TelePharo<br/>(live remote IDE)"]
        E2["Seamless<br/>(transparent network object proxies)"]
        E3["PotRemoteBoard<br/>(Raspberry Pi board as seen from your laptop)"]
    end

    REMOTE -.->|"connects a remote PotBoard as if it were local"| L1
```

Each layer has a single responsibility:

- **Layer 1 (domain):** knows nothing about Firmata, WiringPi, or serial ports. It only knows abstract concepts: "this pin is in output mode", "this device has these pins". This is what lets you write `board installDevice: aButton` without caring whether the board is an Arduino or a Raspberry Pi.
- **Layer 2 (driver):** is the boundary. It implements the same 5 abstract methods (`setIOMode:into:`, `writeDigitalValue:into:`, `readDigitalValueFrom:`, `writePWMValue:into:`, `setPUDResister:into:`) in two completely different ways, one per board type.
- **Layer 3 (protocol):** is where things become real bytes — either a MIDI-style serial packet (Firmata) or a C function call (WiringPi via FFI, "Foreign Function Interface" — Pharo's mechanism for calling native `.so`/`.dll` libraries written in C).

---

## 3. How the project is organised into packages

Pharo does not use `npm install` or `pip install`. It uses **Iceberg** (Pharo's Git integration — each package is a folder of `.st` files, one per method, in the format called **Tonel**) to bring code into the image, and **Metacello** (Pharo's dependency/build manager, analogous to a `pom.xml`/`package.json` but written in executable Smalltalk) to declare which packages exist and how they relate. That declaration lives in a special class called `BaselineOfPharoThings`.

```mermaid
flowchart LR
    subgraph Deps["External dependencies (other GitHub repositories)"]
        Mocketry["Mocketry<br/>(mock framework for testing)"]
        TelePharo["TelePharo<br/>(remote IDE)"]
        WiringPi["WiringPi<br/>(C lib binding)"]
        Firmata["Firmata<br/>(serial protocol)"]
    end

    subgraph Core["PharoThings core packages"]
        HWCore["PharoThings-Hardware-Core<br/>(211 files — the heart of the project)"]
        HWCoreTests["PharoThings-Hardware-Core-Tests"]
        GTTools["PharoThings-GTTools<br/>(Inspector panels)"]
    end

    subgraph Boards["Concrete boards"]
        Arduino["PharoThings-Hardware-Arduino"]
        Rpi["PharoThings-Hardware-RaspberryPi"]
    end

  subgraph Devices["Devices<br>(one package per<br>sensor/actuator)"]
        direction TB
        
        %% Row 1 (3 nodes)
        Button["...-Devices-Button"]
        Switch["...-Devices-Switch"]
        HCSR04["...-Devices-HCSR04 (ultrasonic)"]
        
        %% Row 2 (3 nodes)
        BME280["...-Devices-BME280 (temp/humidity/pressure)"]
        MCP9808["...-Devices-MCP9808 (temperature)"]
        ADXL345["...-Devices-ADXL345 (accelerometer)"]
        
        %% Row 3 (2 nodes)
        HD44780["...-Devices-HD44780 (LCD display)"]
        I2C["...-Devices-I2C (shared protocol)"]

        Button ~~~ BME280 ~~~ HD44780
        Switch ~~~ MCP9808 ~~~ I2C
        HCSR04 ~~~ ADXL345
    end

    subgraph RemoteDev["Remote development"]
        RTServer["PharoThings-RemoteToolsServer<br/>(runs INSIDE the Raspberry Pi)"]
        RTClient["PharoThings-RemoteToolsClient<br/>(runs on YOUR laptop)"]
    end

    HWCore --> Mocketry
    Arduino --> Firmata
    Arduino --> HWCore
    Rpi --> WiringPi
    Rpi --> HWCore
    Devices --> HWCore
    RTServer --> TelePharo
    RTClient --> RTServer
    RTClient --> TelePharo
    GTTools --> HWCore
```

`BaselineOfPharoThings` also defines **groups** — named sets of packages that you load at once. These are literally what you used in Iceberg when you clicked "Install default" or "Install RemoteDev". Read directly from the `baseline:` method of the class:

- **`LocalDev`** (the `default` group, i.e. what loads if you choose nothing): Arduino + Raspberry + GTTools + Tests + Apps + all Devices. Everything you need to program and test locally, without involving any networking.
- **`RemoteDev`**: the full `LocalDev` + `PharoThings-RemoteToolsClient`. This is what you use on your laptop when you want to control a remote Raspberry Pi.
- **`RemoteDevServer`**: only the `Hardware` (no GTTools, no full Devices) + `PharoThings-RemoteToolsServer`. This is what runs **inside** the Raspberry Pi — kept lean on purpose, because that image exists only to expose the hardware over the network, not for you to work in directly.

This client/server separation is the most important point of the network architecture, and comes back in section 8.

---

## 4. The core domain model

This is the heart of the `PharoThings-Hardware-Core` package, the piece that everything else depends on. Class diagram with the main relationships (read directly from each `.class.st`):

```mermaid
classDiagram
    class PotBoard {
        -connectors: OrderedCollection
        -devices: OrderedCollection
        -driver: PotBoardDriver
        +installDevice(aDevice)
        +connect()
        +disconnect()
        +writeDigitalValue(bit, pin)
        +readDigitalValueFrom(pin)
    }
    class PotBoardConnector {
        -board
        -name
        -pins: Array
        +pinWithId(id)
        +gpioPins()
    }
    class PotBoardPin {
        -board
        -position
        +isGPIO() bool
    }
    class PotGPIO {
        -id
        -ioMode: PotIOPinMode
        -function
        -pudResister
        -lastValue
        +beDigitalInput()
        +beDigitalOutput()
        +value()
        +value(v)
    }
    class PotDevice {
        -name
        -board
        +peripherals() Array
        +connect()
        +disconnect()
        +isConnected()
    }
    class PotBoardDriver {
        <<abstract>>
        +setIOMode(mode, pin)
        +writeDigitalValue(bit, pin)
        +readDigitalValueFrom(pin)
        +writePWMValue(n, pin)
    }
    class PotIOPinMode {
        <<abstract>>
        +directionString()
    }
    class PotDigitalInputPinMode
    class PotDigitalOutputPinMode
    class PotPWMOutputPinMode
    class PotUnknownIOPinMode

    PotBoard "1" o-- "*" PotBoardConnector
    PotBoard "1" o-- "*" PotDevice
    PotBoard "1" --> "1" PotBoardDriver : delegates I/O
    PotBoardConnector "1" o-- "*" PotBoardPin
    PotBoardPin <|-- PotGPIO
    PotGPIO "1" --> "1" PotIOPinMode
    PotIOPinMode <|-- PotDigitalInputPinMode
    PotIOPinMode <|-- PotDigitalOutputPinMode
    PotIOPinMode <|-- PotUnknownIOPinMode
    PotDigitalOutputPinMode <|-- PotPWMOutputPinMode
    PotDevice "1" --> "*" PotBoardPin : peripherals
```

Classes marked `<<abstract>>` (`PotBoardDriver`, `PotIOPinMode`) are never instantiated directly — their methods are implemented as `self subclassResponsibility`, a Smalltalk message that raises an error if a subclass does not override the method. This is the idiomatic Pharo way of declaring "this must be implemented" without the language having an `abstract` keyword.

### 4.1 `PotBoard` — the Facade

`PotBoard` is the [Facade pattern](https://en.wikipedia.org/wiki/Facade_pattern): every I/O operation you call on it is just a one-line delegation to the `driver`:

```smalltalk
writeDigitalValue: aBit into: aPin
	driver writeDigitalValue: aBit into: aPin
```

`PotBoard` is also a **special kind of Singleton**. The class keeps the current instance in a class variable `Current`, accessible via `PotBoard class >> current`. The interesting detail — discoverable only by reading the code, not at all obvious — is that instance creation **already connects the driver at that moment**:

```smalltalk
"PotBoard class >> new"
new
	^super new driver: self defaultDriver
```
```smalltalk
"PotBoard >> driver: (instance method)"
driver: aBoardDriver
	driver := aBoardDriver.
	self connectDriver          "connects right here, at creation!"
```

In other words: `ArduinoBoardUno new` already opens the serial port. There is no separate "now connect" step. This is a design decision worth understanding before touching anything: creating the board object **is** the act of connecting to it.

`PotBoard` also registers itself with the **`SessionManager`** (`current: aBoard` calls `SessionManager default registerUserClassNamed: self name`) — Pharo's mechanism for "run something when the image saves/opens/closes". That is why the class-side methods `startUp:`/`shutDown:` exist. Their behaviour, read directly from the code:

- **`startUp: true`** (image opening after a full restart — the typical "reopen on Pi reboot" case): calls `Current connect` — full reconnect, reconfigures everything from scratch.
- **`startUp: false`** (image resuming after a mid-session snapshot save): calls `Current connectWithExistingState` — reconnects the driver but preserves the pin configuration already in memory, without resending mode/value commands that would disturb manually adjusted pin states.
- **`shutDown: quitting`**: calls `Current disconnect` — always, whether quitting or just snapshotting.

In other words: restarting the Pi image reconnects fully; saving a snapshot and continuing reconnects minimally. Either way, the board is never left in an undefined state after an image lifecycle event.

### 4.2 `PotBoardConnector` and `PotBoardPin`/`PotGPIO` — physical topology

A `PotBoardConnector` represents a physical header on the board (for example, the GPIO pin row of a Raspberry Pi, or the digital connector of an Arduino). It holds an array of pins **in real physical order**, and computes each pin's position automatically:

```smalltalk
"PotBoardConnector >> pins: (called when assembling the connector)"
pins: anArray
	pins := anArray.
	pins doWithIndex: [:pin :i |
		pin board: board.
		pin position: (i - 1 \\ 2 + 1) @ (i + 1 // 2)	]
```

This arithmetic (`\\` is modulo, `//` is integer division) distributes the pins into two columns — the same physical layout as a 2-row header you see on any Raspberry Pi pinout. This is what later lets you ask "which pin is at row 3, column 1" with `pinAtRow:column:`.

`PotBoardPin` is the abstract class; `PotGPIO` is the concrete subclass representing **an actual programmable pin** (the other pin types that exist — `PotPowerPin`, `PotGroundPin` — are fixed power/ground pins with no I/O mode).

A `PotGPIO` holds:
- `id` — the pin number in the manufacturer's numbering (e.g. pin 13 of an Arduino).
- `ioMode` — a **State pattern** object: `PotUnknownIOPinMode` (initial state), `PotDigitalInputPinMode`, `PotDigitalOutputPinMode`, or `PotPWMOutputPinMode`. Changing the mode is literally swapping this object:

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> DigitalInput: beDigitalInput
    Unknown --> DigitalOutput: beDigitalOutput
    DigitalOutput --> PWMOutput: bePWMOutput
    DigitalInput --> DigitalOutput: beDigitalOutput
    DigitalOutput --> DigitalInput: beDigitalInput
```

Each state knows how to respond differently to the same two messages (`readValueFrom:` and `writeValue:into:`) — pure polymorphic dispatch, with no `ifTrue:`/`caseOf:` scattered through the code checking "what is the current mode". This is a good example of Smalltalk idiom for a junior developer to observe: instead of `if (mode == INPUT) {...} else if (mode == OUTPUT) {...}`, each mode is a separate class that knows how to behave.

- `function` — what that pin does *beyond* being generic (SPI, I2C, Serial RX/TX, PWM, Clock...) — there is a parallel family of classes `PotSPIFunction`, `PotI2CFunction`, `PotPWMFunction` etc., used primarily for the Inspector's visual panels (colouring/labelling the pin) and for knowing whether a specific pin supports PWM before trying to use it.

### 4.3 `PotDevice` — the most elegant mechanism in the project

This is the part most worth understanding well, because it is the central "trick" that makes PharoThings feel magical: you write a device **without knowing which board it will be connected to**, using placeholder pins, and the framework swaps those placeholders for the real pins at install time.

Confirmed by reading the test `testInstallDeviceConfiguredWithHeaderNumbers`, you can declare a device like this:

```smalltalk
device := PotDeviceExample pin1: 1 gpioHeader pin2: 3 gpioHeader.
board installDevice: device.
"afterwards: device pin1 id = 10, the real physical pin on the connector"
```

What happens internally, in `PotDevice >> connectTo:`:

```smalltalk
connectTo: aBoard
	board := aBoard.
	self syncPeripheralsWithBoard.
	self connect.
```

And `syncPeripheralsWithBoard`:

```smalltalk
syncPeripheralsWithBoard
	| boardPin |
	self peripherals do: [ :each | 
		(each isPeripheralsPin and: [ each isGPIO ]) ifTrue: [ 
			boardPin := each correspondingPinIn: board.
			self setUpActualPeripherialsPin: boardPin insteadOf: each]	]
```

And the actual swap, using **Slots** (Pharo's reflection mechanism for accessing/writing instance variables generically — by metadata, without needing to know the getter/setter name at compile time):

```smalltalk
setUpActualPeripherialsPin: connectedBoardPin insteadOf: declaredPeripheralsPin
	self class allSlots 
		select: [ :each | (each read: self) == declaredPeripheralsPin ]
		thenDo: [ :each | each write: connectedBoardPin to: self ]
```

In plain terms: "iterate over all instance variables of this object; find the one(s) that currently point to this placeholder pin; overwrite them with the real board pin." This is **auto-wiring** via reflection, which is why the device never needs an explicit `setPin1:` after installation — the variable has already been swapped underneath.

```mermaid
sequenceDiagram
    participant Dev as "You (Playground)"
    participant Board as "PotBoard"
    participant Device as "PotDevice (new, with placeholder pins)"
    participant Conn as "PotBoardConnector"

    Dev->>Device: PotDeviceExample pin1: 1 gpioHeader pin2: 3 gpioHeader
    Note over Device: pin1/pin2 = "loose" pins,<br/>not yet bound to any board
    Dev->>Board: board installDevice: device
    Board->>Device: connectTo: board
    Device->>Device: syncPeripheralsWithBoard
    loop for each declared pin (peripherals)
        Device->>Board: correspondingPinIn: board
        Board->>Conn: pinWithId: / position in header
        Conn-->>Device: REAL board pin
        Device->>Device: swap variable via Slot (allSlots)
    end
    Device->>Device: self connect (device's own logic)
    Board-->>Dev: device installed, pins already resolved
```

This also explains why tests like `testInstallDeviceConfiguredWithUnexistingHeaderNumbers` exist — they verify that `installDevice:` **fails** (raises an error) if you request a header pin that does not exist on that connector, because resolution is validated at exactly that moment.

---

## 5. A complete real example: a button controlling an LED on an Arduino Uno

To make everything concrete, we follow a real example from the source code itself: the classes `PotButton` (package `PharoThings-Devices-Button`) and `PotSwitch` (package `PharoThings-Devices-Switch`, which **depends** on the Button package, as declared under `devices` in the baseline). `PotSwitch` is literally a toggle switch: a button that, when released, toggles the state of a digital output pin — the classic "button turns an LED on and off" use case.

### 5.1 Code, exactly as the project expects it to be written

```smalltalk
| board button switch |

"1. Create the board — this already opens the Arduino's serial port"
board := ArduinoBoardUno new.

"2. Declare the button: runs from GND to GPIO pin 2,
    not yet knowing what pin 2 'really is' on the board"
button := PotButton named: 'door' fromGroundTo: 2 gpio.

"3. Declare the switch: controls GPIO pin 13 (the Uno's onboard LED),
    triggered by the button above"
switch := PotSwitch named: 'door-led' for: 13 gpio using: button.

"4. Install both devices on the board — THIS is where the section 4.3 magic happens"
board installDevice: button.
board installDevice: switch.
```

### 5.2 What each class does, read directly from the code

`PotButton` (instance created by `fromGroundTo:`):

```smalltalk
"class side: creates a button wired between the given pin and GND"
fromGroundTo: aGPIOPin
	^self new 
		energyPin: PotGroundPin new;
		gpioPin: aGPIOPin

"when installed: configures the pin as digital input and
 starts a background process that continuously reads the button state"
connect
	gpioPin beDigitalInput.
	energyPin configureConnectedButton: self.
	stateProcess := [ self stateTrackingLoop ] 
		forkAt: Processor userBackgroundPriority named: self printString, ': state tracking'

"the loop, running forever in that separate process:"
stateTrackingLoop
	[ pollingRate wait. self checkState ] repeat

"every 100ms (default pollingRate), compare the read value to the previous one:"
checkState
	| currentState |
	currentState := gpioPin value.
	lastState ~= currentState ifTrue: [ 
		lastState := currentState.
		self announceState ]

"and if it changed, publish an event via Announcer:"
announceState
	lastState = releaseState 
		ifTrue: [ announcer announce: PotButtonReleased ]
		ifFalse: [ announcer announce: PotButtonPressed ]
```

`forkAt:named:` creates a **new green process** (a lightweight process owned by Pharo itself, cooperatively scheduled inside the image — not an OS thread). This is how the button can "keep listening" without blocking the rest of the program. `Announcer` is Pharo's standard event system: any object can subscribe with `when: anEventClass send: aSelector to: anObject`, and `announcer announce: anEvent` fires the notification to all subscribers — the Smalltalk equivalent of an `EventEmitter`.

`PotSwitch`:

```smalltalk
"class side: binds the output pin to the button that will fire the toggle"
for: aGPIOPin using: aButton
	^self new
		affectedPin: aGPIOPin;
		button: aButton

"when installed: configures the pin as digital OUTPUT, starts at 0 (off),
 and subscribes to the button-released event"
connect
	affectedPin beDigitalOutput.
	affectedPin value: 0.
	button when: PotButtonReleased send: #toggle to: self

"the event handler: flips the pin's bit"
toggle
	affectedPin toggleDigitalValue
```

Notice that `PotSwitch` **knows nothing about Firmata, the driver, or the serial port** — it only manipulates `PotGPIO`s and subscribes to a `PotButton` event. This is Layer 1 (section 2) staying pure, with no hardware detail leaking through.

### 5.3 Tracing the full path to the LED actually turning on

Here is the complete sequence, from you physically releasing the button to the Arduino actually changing the voltage on pin 13 — crossing all three layers from section 2. Every step below was confirmed by reading the real method (nothing is assumption):

```mermaid
sequenceDiagram
    participant HW as "Physical button (user's hand)"
    participant Proc as "Background process<br/>(stateTrackingLoop)"
    participant Btn as "PotButton"
    participant Ann as "Announcer"
    participant Sw as "PotSwitch"
    participant Pin as "PotGPIO (pin 13)"
    participant Mode as "PotDigitalOutputPinMode"
    participant Board as "PotBoard"
    participant Driver as "ArduinoFirmataDriver"
    participant Firmata as "Firmata (protocol)"
    participant Serial as "USB serial port"
    participant Arduino as "StandardFirmata firmware<br/>on the Arduino Uno"

    HW->>Proc: button released (pin 2 level changes)
    Note over Proc: every 100ms, checkState runs
    Proc->>Btn: gpioPin value (reads pin 2)
    Btn->>Ann: announcer announce: PotButtonReleased
    Ann->>Sw: fires #toggle (subscribed via when:send:to:)
    Sw->>Pin: affectedPin toggleDigitalValue
    Pin->>Pin: value: (readDigitalValue = 0) asBit
    Pin->>Mode: writeValue: newBit into: self
    Mode->>Pin: aPin writeDigitalValue: newBit
    Pin->>Board: board writeDigitalValue: newBit into: self
    Board->>Driver: driver writeDigitalValue: newBit into: pin13
    Driver->>Firmata: firmata digitalWrite: 13 value: newBit
    Firmata->>Firmata: assembles 3 bytes (command 0x90 | port, LSB, MSB)
    Firmata->>Serial: port nextPutAll: digitalWriteBuffer
    Serial->>Arduino: bytes arrive over USB
    Arduino->>Arduino: sets pin 13 HIGH/LOW
    Note over Arduino: the LED turns on/off physically
```

The "Firmata assembles 3 bytes" step deserves detail — it is the only point in the entire system where we leave the world of objects and enter the world of real bits travelling over USB. The method, read from `Firmata >> digitalWrite:value:`:

```smalltalk
digitalWrite: pin value: value 
	| portNumber adjustment digitalWriteBuffer |
	portNumber := (pin bitShift: -3) bitAnd: 15.
	adjustment := 1 bitShift: (pin bitAnd: 7).
	digitalWriteBuffer := ByteArray new: 3 withAll: 0.
	value = 0
		ifTrue: [ ... bitAnd: adjustment bitInvert ]   "clears only this pin's bit"
		ifFalse: [ ... bitOr: adjustment ].             "sets only this pin's bit"
	digitalWriteBuffer
		at: 1 put: (FirmataConstants digitalMessage bitOr: portNumber);   "0x90 | port"
		at: 2 put: (... bitAnd: 127);      "7 least-significant bits"
		at: 3 put: (... bitShift: -7).     "7 most-significant bits"
	self port nextPutAll: digitalWriteBuffer
```

This is the **Firmata protocol**, inherited from the MIDI world (the same protocol used by electronic musical instruments!) — every message is 3 bytes: a command byte (`0x90` = "write digital port", OR-ed with the 8-pin port number), and two 7-bit data bytes (in MIDI, the most-significant bit of each byte is reserved as a "this is a status byte" marker, so data is limited to 7 useful bits per byte — that is why the value is split into two halves with `bitAnd: 127` and `bitShift: -7`). Digital pins are grouped into "ports" of 8 (pin 13 falls in port 1: `13 bitShift: -3` = 1), and each port sends a single byte representing the state of all 8 pins in that port simultaneously — that is why the driver first sets or clears only the corresponding bit (`bitOr:`/`bitAnd: ... bitInvert`) within the full port byte, without affecting the other 7 pins.

The other side of the connection is the **StandardFirmata firmware**, which comes pre-loaded (or needs to be flashed once) on the Arduino itself — it is the firmware that listens for those bytes over the serial line and actually calls the Arduino C function `digitalWrite()`. This firmware is not part of the PharoThings repository (it runs on the microcontroller, not in Pharo) — **not verified** here because it is not present in any of the locally cloned repositories; it is a standard sketch from the Firmata project (`firmata.org`) pre-flashed onto the board.

### 5.4 The same example, but for `beDigitalInput` / mode configuration

Before the first toggle happens, the button and LED also travel through the same three-layer chain just to **configure the pin mode** (input or output) — this happens once, inside `connect`, before the polling loop starts:

```
PotGPIO>>beDigitalOutput
  → self ioMode: PotDigitalOutputPinMode new
  → board setIOMode: ioMode into: self
  → driver setIOMode: aPinMode into: aPin      "ArduinoFirmataDriver"
  → firmata digitalPin: aPin id mode: aPinMode asFirmataConstant
  → self pin: pinNumber mode: mode
  → port nextPutAll: (ByteArray with: FirmataConstants setPinMode with: pin with: mode)
```

`asFirmataConstant` is an **extension method** — a method added from outside to a class that already exists, a technique widely used in Smalltalk to "teach" a general class (here, `PotDigitalOutputPinMode`, which is 100% protocol-agnostic) to speak a specific protocol, without polluting the original class. Read from `PharoThings-Hardware-Arduino.package/PotDigitalOutputPinMode.extension`:

```smalltalk
asFirmataConstant
	^FirmataConstants pinModeOutput   "= 1"
```

This is the same pattern as section 4.2: the pin mode class knows nothing about Firmata by default; it is the **Arduino package** that extends it to know how to translate to the correct Firmata constant (`0` = input, `1` = output, `3` = PWM — read from `FirmataConstants`).

---

## 6. The driver layer: two very different worlds

The most instructive point of the project is comparing how the **same contract** (`PotBoardDriver`) is fulfilled in two radically different ways:

```mermaid
flowchart TB
    subgraph Contract["Common contract (PotBoardDriver, abstract)"]
        M["setIOMode:into: · writeDigitalValue:into: · readDigitalValueFrom: · writePWMValue:into: · setPUDResister:into:"]
    end

    Contract --> Arduino
    Contract --> Rpi

    subgraph Arduino["ArduinoFirmataDriver"]
        direction TB
        A1["Knows nothing about the Arduino directly"]
        A2["Delegates everything to a Firmata object"]
        A3["Firmata talks to the Arduino via SERIAL PORT (USB)"]
        A4["Protocol: MIDI-style byte packets"]
        A5["Latency: a few milliseconds per command<br/>(round-trip over USB)"]
    end

    Arduino ~~~ Rpi

    subgraph Rpi["RpiWiringPiDriver"]
        direction TB
        R1["Knows nothing about the library directly"]
        R2["Delegates everything to a 'lib' object (WiringPi)"]
        R3["WiringPi talks to GPIO via FFI<br/>(direct call to a C function, e.g. wiringPiSetupGpio)"]
        R4["No 'protocol' — it is memory-mapped I/O"]
        R5["Latency: essentially zero<br/>(the Raspberry Pi IS running the Pharo image)"]
    end
```

In other words: **the Arduino is always an external device** — Pharo runs on your computer/laptop and talks to the Arduino over a USB cable using the Firmata protocol. **The Raspberry Pi, by running the Pharo image directly on it, controls its own GPIO as local hardware** — with no network or serial protocol, just a native function call (FFI) that directly manipulates the chip's memory registers.

`RpiWiringPiDriver`, read in full (far shorter than the Arduino driver, because there is no protocol parsing — it is a direct call):

```smalltalk
connectToBoard
	lib wiringPiSetupGpio

writeDigitalValue: aBit into: aPin
	lib pin: aPin id write: aBit

setIOMode: aPinMode into: aPin 
	lib pin: aPin id mode: aPinMode asWiringPiConstant
```

This explains why in practice you run the **Server** image of PharoThings (group `RemoteDevServer`) physically inside the Raspberry Pi — it needs to be there to have direct access to that local GPIO, and this is precisely why the entire remote development layer described next exists: so you do not need to physically sit in front of the Raspberry Pi with a keyboard and monitor to edit that code.

---

## 7. Built-in devices: the catalogue

The baseline (read from `BaselineOfPharoThings >> devices`) declares these devices, each in its own package:

| Device | What it is | Depends on |
|---|---|---|
| `PotButton` | simple physical button, publishes pressed/released events | — |
| `PotSwitch` | toggle switch: one button controlling an output pin (shown in section 5) | `Button` |
| `PotWaterAlarm` (package `WaterAlarm`) | alarm, presumably reacting to a water-level sensor | `Apps` |
| `HCSR04` sensor | ultrasonic distance sensor | — |
| `ADXL345` sensor | accelerometer (3 axes) | `I2C` |
| `MCP9808` sensor | precision temperature sensor | `I2C` |
| `BME280` sensor | temperature + humidity + atmospheric pressure sensor | `I2C` |
| `HD44780` display | character LCD display (the classic "16x2 LCD" in blue/green) | `I2C` |

The last four share the `PharoThings-Devices-I2C` package as a dependency — **I2C** is a two-wire serial bus (SDA/SCL) widely used for inexpensive sensors; the board communicates with these devices through the method we have already seen in the facade:

```smalltalk
"PotBoard >> connectToI2CDevice:"
connectToI2CDevice: deviceAddressInt
	^driver connectToI2CDevice: deviceAddressInt
```

— once again delegating directly to the driver, which in the Raspberry Pi case calls `lib openI2C: deviceAddressInt` (WiringPi has native I2C support via `/dev/i2c-*`). **The individual sensor packages were not opened method by method** in this analysis (the focus was the core architecture) — each of them is, in spirit, a `PotDevice` that uses `PotI2CFunction` on its declared pins, following exactly the same "peripherals + auto-wiring" mechanism from section 4.3.

---

## 8. Remote development: programming the Raspberry Pi from afar

This is technically the most sophisticated part of the project. The idea: you have a **Server** Pharo image running inside the Raspberry Pi (group `RemoteDevServer`), and a **Client** image on your laptop (group `RemoteDev`). You want to manipulate the real `PotBoard` (which physically exists only inside the Pi) as if it were in your own image, including opening an Inspector on it and watching the state update live.

This is solved with two components that come from outside PharoThings:

- **TelePharo** — a "remote IDE": opens a TCP connection between two Pharo images and lets you open remote Playground, System Browser, and Process Browser, and also evaluate code remotely.
- **Seamless** — a framework of **transparent network object proxies**: you obtain a reference to an object that lives in the remote image, and it behaves (almost) as if it were local — sending it a message actually travels over the network, executes there, and returns the result.

The official flow, as documented in the project's own quick-start guide (read from `WelcomeHelp.extension>>pharoThings`, real content of the help screen embedded in PharoThings):

```smalltalk
"Inside the Raspberry Pi, once (or via command line: pharo --headless Server.image remotePharo --startServerOnPort=40423)"
TlpRemoteUIManager registerOnPort: 40423.

"On your laptop, connecting by IP:"
remotePharo := TlpRemoteIDE connectTo: (TCPAddress ip: #[127 0 0 1] port: 40423).

"Getting the remote board:"
remoteBoard := remotePharo evaluate: [ RpiBoard3B current ].
remoteBoard inspect.

"Full tools, all remote:"
remotePharo openPlayground.
remotePharo openBrowser.
remotePharo openProcessBrowser.
```

```mermaid
sequenceDiagram
    participant You as "You (laptop, Client image)"
    participant Tele as "TelePharo (client)"
    participant Net as "Network / TCP"
    participant TeleS as "TelePharo (server, on the Pi)"
    participant Real as "Real PotBoard (RpiBoard3B current)"

    Note over TeleS: on the Raspberry Pi:<br/>TlpRemoteUIManager registerOnPort: 40423
    You->>Tele: TlpRemoteIDE connectTo: (Pi IP, port 40423)
    Tele->>Net: TCP handshake
    Net->>TeleS: connection accepted
    You->>Tele: remotePharo evaluate: [ RpiBoard3B current ]
    Tele->>Net: serialises the block, sends it
    Net->>TeleS: executes the block INSIDE the Pi's image
    TeleS->>Real: RpiBoard3B current
    Real-->>TeleS: the real board instance
    TeleS-->>Net: returns a REFERENCE (proxy), not a copy
    Net-->>Tele: SeamlessObjectReference
    Tele-->>You: remoteBoard (a local PotRemoteBoard on your laptop)
```

### 8.1 `PotRemoteBoard` — the "stand-in" board that points to the real one

On the PharoThings side, the bridging piece is `PotRemoteBoard` (package `PharoThings-RemoteToolsServer`, despite the name — it is also used on the client but defined there alongside the transfer strategies). It is a local object, on your laptop, that **does not hold the board state inside itself** — it holds a `proxy` (the `SeamlessProxy` from the Seamless framework) that points to the real board on the other side of the network.

Two interesting details, read directly from the code:

**1. It implements `doesNotUnderstand:`** — the Smalltalk metaprogramming hook that intercepts **any message the object does not know how to handle** (the "magic method" equivalent to `__getattr__`/`method_missing` in other languages):

```smalltalk
doesNotUnderstand: aMessage
	^aMessage sendTo: self localCopy
```

In other words: any message not explicitly handled is redirected to a **locally cached copy** (`localCopy`) — used, for example, for the Inspector to show the board state without requiring a network round-trip for every click.

**2. Operations that need to change real state (write, install) explicitly go through the `proxy`, not the local copy:**

```smalltalk
writeValue: aNumber into: aPin
	| remotePin |
	remotePin := proxy pinLike: aPin.
	remotePin value: aNumber

installDevice: aDevice
	| installed |
	installed := proxy installDevice: aDevice asTransferredByValue.
	self updateLocalCopy.
	^installed
```

`asTransferredByValue` is from the Seamless framework: it forces that specific object to be **copied** to the remote side (rather than becoming another proxy) — which makes sense for a new `PotDevice` that does not yet exist over there.

The project also defines, per class, **exactly what should be transferred by value (copy) and what should remain a reference** (extensions in the `PharoThings-RemoteToolsServer` package):

```smalltalk
"PotBoard: connectors and devices remain REFERENCE only (don't duplicate the whole board)"
PotBoard >> prepareValueTransferBy: aSeamlessObjectTransporter
	aSeamlessObjectTransporter transferByReference: connectors.
	aSeamlessObjectTransporter transferByReference: devices

"PotBoardConnector: PINS travel by VALUE (they are data, not identity)"
PotBoardConnector >> prepareValueTransferBy: aSeamlessObjectTransporter
	aSeamlessObjectTransporter transferByValue: pins.
	pins do: [:each | aSeamlessObjectTransporter transferByValue: each]
```

This distinction (reference vs. value) is the kind of decision that only makes sense once you understand you are in a distributed architecture: pins are "data" (cheap to copy, and you want the local snapshot for fast display); the board and devices themselves are "identity" (you do not want two diverging copies of the same button).

### 8.2 Writing code that runs directly on the remote board

There is also a third piece, `PotRemoteConnectorDoItReceiver` (package `PharoThings-RemoteToolsClient`), which extends `TlpRemoteDoItReceiver` from TelePharo itself. It allows opening a Playground **whose `self` points to the remote connector**, so any code you select and ask to evaluate actually runs on the Raspberry Pi side:

```smalltalk
withArgs: argArray executeMethod: aCompiledMethod
	| context result |
	context := remotePharo createSyncRequestContext.	
	result := context sendMessage: (MessageSend 
		receiver: connector selector: #withArgs:executeMethod: arguments: { argArray. aCompiledMethod }).
	connector board updateLocalCopy.
	^result
```

After running, it automatically updates the local copy (`updateLocalCopy`) — this is how, after running `self writeDigitalValue: 1 into: pin` in a remote Playground, the board's Inspector on your laptop already shows the new value without you having to refresh manually.

---

## 9. Inspector visual tools (GTTools) — note on current status

The `PharoThings-GTTools` package adds extra panels when you open the **Inspector** (Pharo's standard tool for examining the state of an object) on a `PotBoard`/`PotBoardConnector` — a connectors tab, a devices tab, a pins tab, and a mini-editor for running commands right there. **Relevant context from this analysis session**: this layer was built on top of the old GT-Toolkit/Glamour (pragma `<gtInspectorPresentationOrder:>`), which **is no longer processed by the Inspector starting from Pharo 11** — the pragma and the GLM builder code (`composite fastTable`, `GLMGenericAction`) are still present in the image, but the current Inspector (`StInspector`, in the `NewTools` package) does not recognise them. It uses a different convention (`<inspectorPresentationOrder:title:>` with `inspectionXxx:` methods). This does not affect hardware operation at all (you can still write `board writeDigitalValue:into:` normally) — it only affects this extra visual Inspector layer, which is the subject being ported in parallel to this analysis.

---

## 10. Tests: how the project tests hardware without hardware

Worth noting because it explains something about the code's quality and maturity: the `PotBoard` tests (package `PharoThings-Hardware-Core-Tests`) use **Mocketry**, a mock object framework for Pharo (a "stand-in" object that records which messages it received, so you can later verify behaviour). This allows testing the board's orchestration logic (`connect`, `disconnect`, call ordering) without needing a real Arduino or Raspberry Pi plugged in:

```smalltalk
setUp
	driver := Mock new.
	board := PotBoard driver: driver

testConnection
	[:device :connector |
		board connectors: { connector }.
		board devices: { device }.
		board connect.
		[driver connectToBoard.
		connector recoverState.
		device connect] should beDoneInOrder
	] runWithMocks
```

`should beDoneInOrder` verifies that those three calls happened **in exactly that order** — it is a behaviour/interaction test, not a state test, the kind that is only possible when the code was already designed with dependency injection in mind (here, the `driver` is passed in from outside via `PotBoard driver:`, never created internally during the test).

---

## 11. Full end-to-end flow summary

```mermaid
flowchart LR
    A["You write Smalltalk<br/>in a Playground"] --> B["Domain objects<br/>PotBoard/PotDevice/PotGPIO<br/>(protocol-agnostic)"]
    B --> C{"Local board<br/>or remote?"}
    C -->|"local"| D["Concrete PotBoardDriver<br/>(Arduino or Raspberry)"]
    C -->|"remote"| E["Seamless proxy<br/>+ TelePharo<br/>to the Pi's image"]
    E --> D
    D -->|"Arduino"| F["Firmata: byte packets<br/>over USB serial port"]
    D -->|"Raspberry"| G["WiringPi: direct FFI call<br/>to the board's own GPIO"]
    F --> H["Firmware on the microcontroller<br/>interprets the bytes"]
    G --> I["GPIO memory register<br/>changes state"]
    H --> J["Physical pin changes voltage"]
    I --> J
```

---

## 12. Quick glossary

- **Image:** the binary file that holds the entire live state of a Pharo system (all objects, all classes, everything in memory) — you do not "run a script from scratch", you wake up an image that was already running.
- **Playground:** a REPL-like window where you write Smalltalk snippets and ask Pharo to evaluate (execute) the selected snippet right there, against the image's live objects.
- **Iceberg:** Pharo's Git integration tool — treats each package as a git repository/folder, in **Tonel** format (one `.st` file per method/class, instead of one giant file per class).
- **Monticello:** Pharo's older package manager (the "loading layer" underneath Iceberg/Metacello).
- **Metacello / Baseline:** Pharo's dependency manager. A `BaselineOfX` is an executable Smalltalk class that declares packages, external dependencies (other GitHub repositories), and loading groups — the equivalent of a `package.json`/`pom.xml`, except it is real code, not a declarative configuration file.
- **Message / method:** in Smalltalk there is no "calling a function" — there is **sending a message to an object**; the object decides (based on its class) which method will respond. `pin writeDigitalValue: 1` means "send the message `writeDigitalValue:` with argument `1` to the object `pin`".
- **Class-side method vs. instance-side method:** a class-side method (`PotBoard class >> new`) is called on the class itself (which is also an object in Smalltalk!); an instance-side method is called on a concrete instance.
- **Extension method (`ClassName.extension`):** a method added to an existing class from another package — used to "teach" a class to do something specific to a domain (e.g. `Number >> powerPin`) without modifying the class's own package.
- **Cascade (`;`):** in Smalltalk, `obj msg1; msg2` sends `msg1` and then `msg2` to the **same** `obj` without repeating the receiver — very common in fluent constructors (`^self new pin1: a; pin2: b`).
- **Block (`[ ... ]`):** a Smalltalk closure/lambda — a piece of code that can be stored in a variable and executed later with `value`. Used for everything: callbacks (`when:send:to:`), loops (`forkAt:` takes a block), conditionals.
- **`self subclassResponsibility`:** the Smalltalk convention for declaring an abstract method — raises an error if the subclass does not override it.
- **`doesNotUnderstand:`:** the hook that intercepts messages the object does not know how to handle — the foundation of any proxy or dynamic object in Smalltalk (used by `PotRemoteBoard`, section 8.1).
- **Green process (lightweight process):** Pharo's concurrency unit, scheduled inside the image (not an OS thread) — created with `aBlock forkAt: aPriority`.
- **Announcer:** Pharo's standard event/observer framework — `announcer announce: anEvent` publishes; `object when: EventClass send: #selector to: anotherObject` subscribes.
- **Slot / reflection:** Pharo's mechanism for accessing instance variables generically (by metadata, not by a name fixed at compile time) — used by pin auto-wiring (section 4.3).
- **FFI (Foreign Function Interface):** Pharo's mechanism for calling native code (`.so`/`.dll` libraries written in C) directly from inside a Pharo image — how `RpiWiringPiDriver` talks to the WiringPi library.
- **Firmata:** a serial protocol (based on MIDI) for controlling a microcontroller (Arduino) remotely from another computer, without needing to reflash the firmware on every change.
- **I2C:** a two-wire serial bus widely used for inexpensive sensors; allows multiple devices on the same pair of wires, each with its own address.
- **PWM (Pulse Width Modulation):** a technique for simulating an "analogue" output value (e.g. LED brightness, motor speed) by switching a digital pin on and off very rapidly, varying the proportion of time it stays on.
- **Mock (Mocketry):** a stand-in object used in tests that records which messages it received and in what order, so you can verify behaviour without needing the real object (here: without needing real hardware).
- **Seamless:** a transparent network object proxy framework — lets an object "appear" local but actually live in another Pharo image, on another machine.
- **TelePharo:** a remote IDE tool — lets you open a Playground/System Browser/Process Browser from a Pharo image running on another machine, and execute code in it remotely.

---

## 13. What this analysis does not cover (transparency)

To be honest about the limits of what was actually verified in this pass (LLM Analysis):

- The individual sensor packages (`HCSR04`, `ADXL345`, `MCP9808`, `BME280`, `HD44780`) were not opened method by method — only confirmed that they exist, their dependencies as declared in the baseline, and that they follow the same general `PotDevice` pattern (peripherals + `connect`/`disconnect`) by architectural inheritance, not by line-by-line reading of each one.
- The `StandardFirmata` firmware that runs inside the Arduino microcontroller is not in any locally cloned repository — it was not read; it is mentioned only because it is the necessary hardware-side counterpart.
- The Seamless framework itself (how it serialises objects, how it decides when to create a proxy vs. copy) was understood through the extension points that PharoThings uses (`prepareValueTransferBy:`, `transferByValue:`/`transferByReference:`, `asTransferredByValue`), not by a complete reading of the Seamless repository itself.
- `PharoThings-Apps` (the `PotAppDevice`, a generic scaffold for "process in a loop") was read, but no concrete subclass of it was found inside PharoThings beyond the test/mock — it appears to be an extension point for framework users to build their own "application devices" (e.g. periodically pushing data to the cloud, as the quick-start guide mentions), rather than something used internally.

*This document was generated using AI assistance. Created, manual reviewed and adjusted by: Allex OLIVEIRA*