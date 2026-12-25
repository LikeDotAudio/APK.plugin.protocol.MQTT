# LIB.MQTT contracts

## Rust API

| Item | Kept at |
|---|---|
| `topic_matches(filter, topic)`, `validate_filter`, `is_valid_topic_name`, `TopicFilter::{new, matches, is_wildcard, as_str}`, `compile_filter`, `FilterError::{Empty, MisplacedHash, MisplacedPlus, Nul}` | `SRC/src/filter.rs` |
| `BrokerConfig::{from_ini, bundled, from_payload}` and its fields | `SRC/src/broker_config.rs` |
| `is_local_host`, `CONFIG_TOPIC`, `CONFIG_PAYLOAD_VERSION = 1`, `PAYLOAD_KEYS`, `BUNDLED_INI`, `LOOPBACK`, default ports 1883, 9001, 8080, 8081 | `SRC/src/broker_config.rs` |
| `self_test::{MODULE = "mqtt", self_test, self_test_json}` | `SRC/src/self_test.rs` |

## Config keys, `[mqtt]` in `SRC/config.ini`

| Key | Default | Reader |
|---|---|---|
| `enabled` | true | shown by the protocol census; nothing switches on it |
| `host` | `127.0.0.1` | `BrokerConfig::from_ini`; a public address is refused into `refused_host` |
| `tcp_port`, `ws_port` | 1883, 9001 | the orchestrator and the shell |
| `public_host` | commented out | the broker to publish to first, if set |
| `public_tcp_port`, `public_ws_port`, `public_wss_port` | 1883, 8080, 8081 | the orchestrator and the shell |
| `topic` | `APK.audio/System/Protocols/mqtt` | the orchestrator's config publisher |

Comments start with `#` or `;`. Section names ignore case. A key that appears twice takes the last value.

A local host is loopback, private, link-local or IPv6 ULA, `localhost`, `localhost.localdomain`, `broker`, or a name that ends in `.local` or `.localhost` (`is_local_host`).

## Retained bus payload

The orchestrator publishes, retained, at `APK.audio/System/Protocols/mqtt/config`:

`{"value":{"mqtt":{<key>:"<string>", ...}},"path":"...","source":"backend"}`

`from_payload` also accepts the section at `value` or at the top level, and numbers in place of strings. The shape is version 1 in `SRC/vectors/mqtt_config_payload.json`. The shell reads the websocket ports from it (`POD.THIN/OS/DataBus/config/bus-config.js`). `/status` and `/host` sit beside it.

## Who uses the crate

`PLUGIN.SQL` uses `topic_matches` and `TopicFilter`. The orchestrator uses `BrokerConfig::from_ini` and `is_local_host`. Both take the Git tag `mqtt-v2.5.0`.

## Standards

MQTT 3.1.1 section 4.7 (topic names and filters).

## Self test

`apkaudio_contracts::self_test`. Checks: `landing_spots_build`, `config_section_still_names_this_module`, `a_wildcard_filter_matches_one_level_and_not_two`.

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/q/x` | `SRC/src/filter.rs:236` | test value: a made-up topic for the wildcard filter unit test |

## Rust API, line numbers

| Item | Kept at |
|---|---|
| `FilterError` and its messages | `SRC/src/filter.rs:36-56` |
| `validate_filter`, `is_valid_topic_name`, `topic_matches` | `filter.rs:61`, `:82`, `:92` |
| `TopicFilter` (`new`, `matches`, `is_wildcard`, `as_str`, `Display`, `FromStr`), `compile_filter` | `filter.rs:115-156` |
| `CONFIG_PAYLOAD_VERSION`, `CONFIG_TOPIC`, `PAYLOAD_KEYS` (9 keys), `BUNDLED_INI`, `LOOPBACK`, default ports | `SRC/src/broker_config.rs:25-50` |
| `BrokerConfig` fields, `refused_host` included; `Default` | `broker_config.rs:54-87` |
| `bundled`, `from_ini`, `from_payload`, `is_local_host` | `broker_config.rs:91`, `:99`, `:105`, `:165` |

## Parse rules

- Keys ignore case. An empty value counts as absent (`broker_config.rs:125-132`).
- `enabled` is false only for `false`, `0`, `no` or `off` (`:137`).
- A port that does not parse, or is 0, gets the default (`:133-135`).
- A comment must be on its own line. Text after a value on the same line stays in the value (`:188-206`).
- The local-address rule applies to `host` only. `public_host` is taken as written (`:139-148`).
- `is_valid_topic_name`: not empty, no `+`, `#` or U+0000 (`filter.rs:82-84`).

## Config key lines

`enabled` `SRC/config.ini:34`, `host` `:35`, `ws_port` `:36`, `tcp_port` `:37`, `public_tcp_port` `:66`, `public_ws_port` `:67`, `public_wss_port` `:68`, `topic` `:73`.

Crate `apkaudio-mqtt` 2.0.0; `serde_json` 1; `apkaudio-contracts` from SDK tag `sdk-v2.5` (`SRC/Cargo.toml`).

## Audit coverage

Read completely: `SRC/Cargo.toml`, `SRC/config.ini`, `SRC/src/lib.rs`, `broker_config.rs`, `filter.rs`, `self_test.rs`, `SRC/vectors/mqtt_config_payload.json`, `.gitignore`.
Not read: `README.md` and the other pages in `Documentation/`. The "Who uses the crate" section names other repositories; this audit did not check it.
