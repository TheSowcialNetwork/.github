# The Sowcial Network

**The social network for soil.**

The Sowcial Network is an open-source soil monitoring system for allotments,
gardens, and anywhere else someone wants to know what the ground is doing.
One box in the soil, hourly readings, a private MQTT broker, and a dashboard
that tells you stuff.
No vendor lock-in, no cloud you don't control, no subscription you can't cancel.

We are building this in public: schematics, firmware, server code, and the
mistakes. Everything is open source. Everything is documented.

## Status

**One box. In progress.** The first prototype is a cellular NB-IoT node
publishing soil moisture to a Mosquitto broker over MQTT. When that has run
for a month without being touched, the roadmap continues.

## Roadmap

**Step 1: The box**
A weatherproof node with a capacitive soil moisture sensor and an NB-IoT
modem. Wakes hourly, reads the soil, publishes a tiny MQTT message over TLS,
goes back to sleep. Powered by a single cell.

**Step 2: Hub and spoke**
Cheap sensor pucks talk to a router box over ESP-NOW. The router owns the
cellular modem, the SIM, and the power budget.

**Step 3: Reticulum**
The router box gains a Reticulum node, bridging the local radio network and
the cellular uplink. Off-grid locally, reliable backhaul to the internet.
This step probably requires new hardware in the router box, who knows.
That's fine.

**Step 4: More sensors?**
Why not? Dream big!

## Repositories

| Repo | What it is |
| :--- | :--- |
| [firmware](https://github.com/TheSowcialNetwork/firmware) | ESP32 code for the node: sensor reads, NB-IoT attach, MQTT publish |
| [server](https://github.com/TheSowcialNetwork/server) | Go MQTT subscriber, SQLite storage, dashboard API |
| [hardware](https://github.com/TheSowcialNetwork/hardware) | Schematics, breadboard diagrams, enclosure files, BOMs |
| [docs](https://github.com/TheSowcialNetwork/docs) | Build guides, calibration instructions, [PROTOCOL.md](https://github.com/TheSowcialNetwork/docs/blob/main/PROTOCOL.md) |

The MQTT topic and payload format is defined in `docs/PROTOCOL.md`. Firmware
and server both link to it. It is the contract. If you change one end, change
the document.

## Licences

We picked these deliberately. The reasoning is in each repo's README.

- **Firmware**: GPL-3.0
- **Server**: AGPL-3.0
- **Hardware**: CERN-OHL-S v2
- **Docs**: CC BY-SA 4.0

## Building in public

The build is documented as it happens, and the dead ends are documented too —
they are usually more useful than the successes. Episodes are tagged in the
firmware repo (`ep01-nbiot-hello`, `ep02-sensor`, and so on) so you can check
out the exact code from any video.

## Contributing

Everyone is welcome. Start with [`CONTRIBUTING.md`](https://github.com/TheSowcialNetwork/.github/blob/main/CONTRIBUTING.md) for the
global ground rules and the code of conduct, then dive into whichever repo you
fancy.

Made with ❤️ between a potato and a cabbage.
