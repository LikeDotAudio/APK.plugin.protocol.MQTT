# LIB.MQTT manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

LIB.MQTT (crate `apkaudio-mqtt`) holds two shared rules of the message bus:

- the MQTT topic-filter rule, which tells if a subscription takes a topic;
- the broker settings in the `[mqtt]` section of `SRC/config.ini`.

The library has no MQTT client, no socket, and no screen. The orchestrator and PLUGIN.SQL use it.

## Before you start

- You must have a Rust tool chain that supports edition 2024.
- For a build outside the monorepo, Cargo must be able to get the SDK tag `sdk-v2.5`.

## Set the broker

1. Open `SRC/config.ini`.
2. Put the address of your own broker in `host`.
3. Set `tcp_port` and `ws_port`.
4. Build the programs that compile this file again.

WARNING: Do not fill in `public_host` unless you want the bench data on a public server. Anyone can read a public broker, and it keeps retained messages.

CAUTION: If `host` is a public address, the library refuses it and uses `127.0.0.1`.

## Use the library

1. Call `BrokerConfig::from_ini(text)` to read a settings file.
2. If `refused_host` has a value, tell the operator.
3. Call `TopicFilter::new(filter)` one time for each subscription.
4. Call `matches(topic)` for each message.

## Payload picture

The library has no screen. This picture shows the contract for the retained settings message.

![The versioned contract of the retained mqtt config payload](../%F0%9F%93%B8Shots/payload-contract.png)

*Output of `cat SRC/vectors/mqtt_config_payload.json`.*

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The program connects to `127.0.0.1`. | `host` is missing, or it is a public address. | Put a local address in `host`. |
| A port is the default value. | The port is not a number, or it is `0`. | Write a number from 1 to 65535. |
| `TopicFilter::new` returns an error. | `#` is not last, or `+` shares a level. | Correct the filter. |
| `a/+` does not take `a`. | `+` needs one level. | Use `a/#` to include the parent. |
| The test of the payload vector fails. | A key was renamed. | Change the vector and `CONFIG_PAYLOAD_VERSION` together. |

## Limits

- The library does not treat topics that start with `$` as special.
- The library does not connect to a broker.
- The public broker is not in use while `public_host` is a comment.
