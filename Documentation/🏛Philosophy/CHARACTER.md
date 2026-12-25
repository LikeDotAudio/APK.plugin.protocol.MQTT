# LIB.MQTT character

## What it cares about

That the bench never publishes to the world by accident. The settings file is mostly comment, and the comment is the history of one mistake.

## Its voice

- "`host` is the broker THIS BENCH OWNS. It said `test.mosquitto.org` until 2026-08-29" (`SRC/config.ini`).
- "that one line put the agent heartbeat and 21 protocol configs up there RETAINED, persisting with no process keeping them alive, readable by anyone" (`SRC/config.ini`).
- "it happens because this key is filled in, the orchestrator says so on every boot" (`SRC/config.ini`).
- "a broker nobody here can vouch for" (`SRC/src/broker_config.rs`, `is_local_host`).
- "the grammar ... is NOT the obvious regex" (`SRC/src/filter.rs`).

## Odd choices and their scars

| Choice | Scar |
|---|---|
| The library owns the parse of its own file. | The reader was in another repository and owned the most important rule (`broker_config.rs`, header). |
| Level-by-level compare, no regex. | The regex version cost a dependency and a compile step for each filter (`filter.rs`). |
| `public_host` ships commented out. | A read-only inventory of the public server found 1,277 retained topics of this project; cleared once, they came back (`SRC/config.ini`, 2026-08-29 comment). |
| A dormant Python router was removed, not kept. | Its last source is named by commit: `26e1266` (`SRC/src/lib.rs`). |
