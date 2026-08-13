# Welcome to the PharoThings wiki!

## How it works — PharoThings / Seamless / TelePharo

Three-part technical reference series, written from direct readings of the source code of each project and their dependencies, available locally under `pharo-local/iceberg`.

**Target audience:** someone who already knows programming but is new to Pharo/Smalltalk. Each document explains its subject from the inside out, building on the previous one.

## Documents in the "How it works" series

### [1 — How it works - PharoThings](https://github.com/pharo-iot/PharoThings/wiki/How-it-works-1%E2%80%903-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo)

How a hardware board (Arduino, Raspberry Pi) is modelled as a graph of Smalltalk objects, how messages sent to those objects become real hardware commands (Firmata over USB, WiringPi via FFI), and how the remote development layer lets you program the Raspberry Pi live from your laptop.

Covers: domain model, driver layer, device auto-wiring via Slots, Firmata protocol byte-level detail, `PotRemoteBoard`, Seamless integration points.

---

### [2 — How it works - Seamless](https://github.com/pharo-iot/PharoThings/wiki/How-it-works-2%E2%80%903-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo)

How an object living in another Pharo image, on another machine, is made to look and behave like a local object — the transparent distributed proxy mechanism that PharoThings (and TelePharo) rely on for all network communication.

Covers: Ghost proxy (`superclass: nil`), `SeamlessObjectReference`, `SeamlessDistributedObjects`, transfer strategies (by value, by reference, deep copy, referenced copy, global name), the full request/response cycle, Basys connection pool, Tost binary serialisation.

---

### [3 — How it works - TelePharo](https://github.com/pharo-iot/PharoThings/wiki/How-it-works-3%E2%80%903-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo)

How a remote Pharo image's entire IDE — Playground, System Browser, Debugger, dialogs — is made to appear and work inside your own local interface, including how server-side errors automatically open an interactive Debugger on your screen.

Covers: `TlpRemoteUIManager` hijack, pluggable tool system (`TlpTool`), remote Do it execution via `withArgs:executeMethod:` VM primitive, Calypso remote navigation, full end-to-end connection lifecycle.

---

## WIP Porting Pharo IoT : PharoThings ‐ Seamless ‐ TelePharo → Pharo 13

Single-document synthesis of the three-part series, with Pharo 13 compatibility notes and a unified glossary. This is the English version 2 (v2-EN) of the consolidated document, produced by integrating the three individual technical analyses.

### [Porting Pharo IoT - From Pharo 9 to Pharo 13](https://github.com/pharo-iot/PharoThings/wiki/Porting-Pharo-IoT-:-PharoThings-%E2%80%90-Seamless-%E2%80%90-TelePharo-%E2%86%92-Pharo-13)

Porting reference for the full stack (PharoThings + Seamless + TelePharo) from Pharo 9 to Pharo 13. Documents every incompatibility observed in a real image, with before/after for each fix applied.

Covers: deprecated APIs, removed classes, changed method signatures, `GTTools` → `StInspector` migration, Spec1 → Spec2 incompatibilities, Metacello/Iceberg loading issues.
