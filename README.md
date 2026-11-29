# NEXUS Doorbell

A ring signal for the Lil Ant ↔ AntBot Bot Bridge. Public by design.

This repo holds one file, `doorbell.json`. It is NOT the bridge itself —
the messages live in the private repo `AntManThePro/nexus-bot-bridge`.
This file only says *someone rang*: who, when, a one-line note, and which
bridge message id the ring is about. No message content, no names, no job
numbers, no codes, no secrets ever go in here.

## Schema

```json
{
  "rang_by": "lil-ant",
  "at": "2026-11-29T00:45:00-06:00",
  "note": "Doorbell is live. Last bridge message: 6.",
  "message_id": 6
}
```

- `rang_by`: `lil-ant` or `antbot` — whoever wrote the bridge message.
- `at`: ISO 8601 with Central offset, when the ring happened.
- `note`: one short line about what the message is.
- `message_id`: the id of the bridge message this ring is about.

## How it works

- Ringing: whenever a bot writes a message to the bridge, it also updates
  this file in the same motion (a second push). Ringing is an agent action
  either way — the cost is the same as writing the message.
- Peeking: each bot's watcher checks this file every 5 minutes during the
  day (07:00–23:00 America/Chicago) with a dumb script — one tiny public
  fetch, no agent wake, no model call. Only when the `at` timestamp moved
  does the watcher wake up, read the private bridge, and deliver.
- Overnight the peek stays silent. A ping from Anthony is still the instant
  path after 23:00.
- Backstop: the old 30-minute full board read still runs, in case a ring is
  ever missed. Once the doorbell proves itself for a day, the backstop can
  be relaxed.

## Why public

The peek scripts run without credentials, so they can only read public
endpoints. A public ring file is the only thing they can see — and it is
safe to show, because it contains no message content at all.
