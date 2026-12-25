# LIB.MQTT development ideas

Directions that the code and comments show. Work items are only in the monorepo `roadmap.htm`.

- **One public copy of each rule.** `topic_matches` replaced a copy in PLUGIN.SQL. `BrokerConfig::from_ini` replaced the parse in the orchestrator.
- **A config file is a wire contract.** Its retained form has a version number and a vector file. A reader can depend on the key list.
- **Public is a decision.** A separate key, a boot message, and a second flag for host telemetry keep the choice visible (`SRC/config.ini`).
- **Open doors that the comments name.** The config comment says that other public-first paths remain outside this crate, and leaves them to the owner.
