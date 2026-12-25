# APK:lib:MQTT

The MQTT bus and broker configuration, and the MQTT topic-filter grammar, as a Rust library.

| | |
|---|---|
| **Recipe** | none — a library, not a container: it is linked into the binaries that use it |
| **Source** | `SRC/` (this repository — https://github.com/LikeDotAudio/APK.plugin.protocol.MQTT.git) — crate `apkaudio-mqtt` (no features; the dormant `python` feature was retired 2026-10-30) |
| **Used by** | PLUGIN.SQL (`topic_matches`) and the orchestrator (`BrokerConfig::from_ini`), by tag `mqtt-v2.5.0`. Its `config.ini` is read by the orchestrator and, off the bus, by the shell; a member of the plugin workspace |
| **Workspace** | none of its own — builds standalone (`cargo test` in `SRC/`, SDK by tag `sdk-v2.5`); the DISCOVERY.Engine workspace reaches it through the link `SRC/members/LIB.MQTT` |
| **Family / Category** | LIBRARY — bus library; links no MQTT client, opens no socket, binds no port |

Was `APK:BareMetal/PLUGINS/PLUGIN:protocol:MQTT`. The brokers themselves are `PODS/POD.databus/DATABUS.Broker.MQTT`.


**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture and delivery.

## What it does

| File | What is in it |
|---|---|
| `SRC/src/filter.rs` | the MQTT 3.1.1 §4.7 filter grammar (`#` includes its parent level, `+` is one level and may be empty, everything else literal) — public: `topic_matches(filter, topic)`, `TopicFilter::new` (validated), `validate_filter`, `compile_filter`, `is_valid_topic_name`. No connection, no payload decoding |
| `SRC/src/broker_config.rs` | `BrokerConfig::from_ini` / `bundled()` / `from_payload` — the `[mqtt]` section typed, with the "public address under `host` is refused" rule (`refused_host`) and `is_local_host`; `CONFIG_PAYLOAD_VERSION` + `SRC/vectors/mqtt_config_payload.json` pin the retained payload's shape |
| `SRC/src/self_test.rs` | the self test, module name `mqtt` |
| `SRC/config.ini` | `[mqtt]` — the broker keys below, and `topic` |

## The config is the broker decision

`SRC/config.ini` is where the bench's two brokers and the order between them are written down; its comments carry the history (PLAN-35.03, PLAN-35.04) and should be read before changing a key.

| Key | Read by | Meaning |
|---|---|---|
| `host`, `tcp_port` | `BrokerConfig::from_ini`, called by the orchestrator (`ORCHESTRATOR.hunter.VISA/src/broker/select.rs`) | the broker this bench owns; a public address here is refused out loud |
| `public_host`, `public_tcp_port` | the same | the broker to publish to first — **withdrawn** (commented out) since 2026-08-29, so the orchestrator stays local unless `--public-host` is typed |
| `ws_port`, `public_ws_port`, `public_wss_port` | the shell, `POD.THIN/OS/DataBus/config/bus-config.js`, from the retained payload | the websocket ports the browser connects to |
| `topic` | orchestrator, `ORCHESTRATOR.hunter.VISA/src/mqtt.rs` | where this file is published |
| `enabled` | nothing found | rides along in the payload |

The orchestrator publishes it retained at `APK.audio/System/Protocols/mqtt/config` (with `/status` = `online` and, on a broker the bench owns, `/host`).

## Build and test

```sh
cd PODS/POD.THICK/DISCOVERY.Engine/SRC
cargo test -p apkaudio-mqtt                     # 18 tests (9 grammar, 5 broker config + payload contract, 4 self test) + 1 doc test
```

Checked 2026-10-30: `cargo test -p apkaudio-mqtt` — 18 passed + 1 doc test.

## Philosophy

- **Owns the grammar and the broker config, nothing else.** No connection, no payload decoding beyond its own config (`SRC/src/filter.rs`, `SRC/src/broker_config.rs`).
- **The spec, not the obvious regex.** `#` matching its parent and an empty `+` level are written as tests, and regex metacharacters in a filter are literals (`SRC/src/filter.rs`, `mod tests`).
- **A public broker is a decision with a name on it.** Nothing local may quietly become public: `public_host` is a separate key, withdrawn by default, and the orchestrator says which broker it chose on every boot (`SRC/config.ini`; enforced in the orchestrator's `broker/select.rs` and `broker/choice.rs`).
- **Write the reader first.** No `topic_listen` / `topic_ignore` / `topic_publish` keys, because the crate subscribes to nothing (`SRC/config.ini`, closing comment).
- **One public copy of each rule.** Consumers call `topic_matches` / `BrokerConfig::from_ini` rather than re-implementing them (`SRC/src/lib.rs`).
- **Bake in, don't look up.** The self test reads `config.ini` through `include_str!` and checks the section still names the module (`SRC/src/self_test.rs`).

---

*© 2026 — Written & Maintained by Anthony P. Kuzub. MIT Licence.*

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## Documentation

- [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) (Simplified Technical English, with screenshot)
- [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md)
- [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
