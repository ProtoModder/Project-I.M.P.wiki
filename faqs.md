**[Toybox Riot Mod](Home)**  /  Alpha V1  /  [ProtoModder](https://github.com/ProtoModder/Project-I.M.P)

# Frequently asked questions

## Can I keep using the Toybox app?

That's the goal of the [factory-board modification](Toybox-Alpha-Jail-Break-Mod). Treat that route as experimental. The SKR Pico conversion replaces the factory controller; plan on using Klipper instead of the Toybox ecosystem.

## Which hardware has run Klipper?

The project tested a Pi Zero 2 and SKR Pico communicating over UART. The [sample configuration](https://github.com/ProtoModder/Project-I.M.P/blob/main/Software/readme.md) needs host files and a transport check. It does not establish support for the factory board. The Marlin notes describe a different test on a GD32F303VET6. Check your chip marking before comparing boards.

## Can I undo the conversion?

Keep your original electronics, screws and wiring intact, and photograph the connections. Don't assume you can download or reflash the factory image. Physical changes may be difficult to reverse and may affect warranty coverage.

## What does local slicing buy me?

You can inspect the toolpath and change supports, layer height and speed before sending a print. You also take responsibility for motion limits, temperatures and start/end G-code. Compare them with the [factory settings](stock%E2%80%90slicer%E2%80%90settings) before printing.

## Is this a beginner kit?

No. Expect to identify connectors, check wiring and troubleshoot a printer. Read [the preparation notes](Introduction) before dismantling anything. A V1 mounting bracket fitting a V2 doesn't mean the electronics match.

## Where can I get help?

[Open an issue](https://github.com/ProtoModder/Project-I.M.P/issues) with your board revision, build route and symptoms. Follow the [reporting guide](https://github.com/ProtoModder/Project-I.M.P/blob/main/CONTRIBUTING.md). Toybox Riot Mod is independent of Toybox Labs.
