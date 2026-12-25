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
