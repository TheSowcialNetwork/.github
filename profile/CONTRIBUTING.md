# Contributing

Everyone's welcome. This is an early project run by one person, so a few
ground rules keep things sane.

## Before you build something big

Open an issue first. Not for a typo fix, just do those, but for anything
that touches the MQTT protocol, changes a payload field, adds a dependency, or
moves files around. The interfaces are still moving and a large PR against a
moving target is sad for everyone.

## What's useful right now

- Bug reports with the serial log or the error message pasted in
- Documentation fixes, if a build guide confused you, it'll confuse the next
  person too
- Hardware photos of your build, working or not
- Calibration data for the soil sensor, especially if you have different soil

What's less useful right now: new features, refactors, and formatting-only
PRs. Not forever, just until step 1 is stable.

## Pull requests

- One thing per PR. "Fix typo and also rewrite the MQTT client" is two PRs.
- Say what you tested and how. "Ran it on a T-SIM7080G-S3 with a capacitive
  sensor, published to a local Mosquitto" is perfect.
- If it touches the payload or topic structure, update `docs/PROTOCOL.md` in
  the same PR.

## Secrets

Don't commit `secrets.h`, `.env`, `*.pem`, `*.key`, or anything with your
broker hostname, SIM details, or WiFi credentials. Every repo's `.gitignore`
covers these. If you do leak one, rotate it and say so in the PR. It happens,
we move on.

## Licence

By contributing you agree your work is licensed under the same licence as the
repo you're contributing to. Firmware is GPL-3.0, server is AGPL-3.0, hardware
is CERN-OHL-S v2, docs are CC BY-SA 4.0.

## Code of conduct

Be decent. The full thing is in [`CODE_OF_CONDUCT.md`](https://github.com/TheSowcialNetwork/.github/blob/main/CODE_OF_CONDUCT.md).

## Questions

Open an issue. There's no mailing list, no Discord, no forum. An issue is fine
and it leaves a trail for the next person with the same question.
