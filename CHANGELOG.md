# Changelog

## [0.1.6](https://github.com/Gamers-ElitE/ha-energiemanager/compare/v0.1.5...v0.1.6) (2026-12-13)


### Bug Fixes

* **ev:** prevent telemetry polling from waking idle vehicle or running when disabled ([288584d](https://github.com/Gamers-ElitE/ha-energiemanager/commit/288584dd5653e72eb3ce84bbefd43fe147b0dd8e))

## [0.1.5](https://github.com/Gamers-ElitE/ha-energiemanager/compare/v0.1.4...v0.1.5) (2026-12-04)


### Features

* add integration brand icons ([ed1dcee](https://github.com/Gamers-ElitE/ha-energiemanager/commit/ed1dceebe342da884b7c24039808c41c32ca1f0e))
* retain traces per category and expose battery anti-flapping lock in ui ([add30a2](https://github.com/Gamers-ElitE/ha-energiemanager/commit/add30a23cd511d75b186ef271589fbb6e70be977))


### Bug Fixes

* stabilize battery regulation with hysteresis and anti-flapping lock ([dd53040](https://github.com/Gamers-ElitE/ha-energiemanager/commit/dd5304042e5f4ed1e3e04d6a6f81c4517488938e))

## [0.1.4](https://github.com/Gamers-ElitE/ha-energiemanager/compare/v0.1.3...v0.1.4) (2026-11-15)


### Bug Fixes

* allow manual ev charging in off mode with ble telemetry polling ([c7516cd](https://github.com/Gamers-ElitE/ha-energiemanager/commit/c7516cd3c10d16125b783d86fc1764ac5e234683))
* **ci:** use default-days cooldown for devcontainers in dependabot.yml ([04604b7](https://github.com/Gamers-ElitE/ha-energiemanager/commit/04604b75b491cea7bca1571a4404d76926a28140))
* ignore stale ev power when vehicle is unplugged or asleep ([a541619](https://github.com/Gamers-ElitE/ha-energiemanager/commit/a54161993009775bb76f5876db1bc8a5d2ce00d9))
* **skills:** remove blueprint-only link from skills README ([1988611](https://github.com/Gamers-ElitE/ha-energiemanager/commit/198861101cd1836ee23f4859a4b72ec11264ad1f))

## [0.1.3](https://github.com/Gamers-ElitE/ha-energiemanager/compare/v0.1.2...v0.1.3) (2026-11-01)


### Features

* **coordinator:** add active battery regulation and master control ([6c9d3a0](https://github.com/Gamers-ElitE/ha-energiemanager/commit/6c9d3a0ccef52027dd327a0bea644c55887b8aa8))


### Bug Fixes

* **panel:** accurately reflect battery power flow and direction in svg animation ([72ac9db](https://github.com/Gamers-ElitE/ha-energiemanager/commit/72ac9db0a8f92a62f01d875317128dbd0058cfbf))
* **panel:** prevent mobile tab scroll reset and preserve DOM on updates ([2168742](https://github.com/Gamers-ElitE/ha-energiemanager/commit/2168742d7558690c81618b734a0171d8d1457860))

## [0.1.2](https://github.com/Gamers-ElitE/ha-energiemanager/compare/v0.1.1...v0.1.2) (2026-10-31)


### Features

* allow manual EV current adjustment during fast charging session ([5045651](https://github.com/Gamers-ElitE/ha-energiemanager/commit/50456517bc6b5afee3685ae45a026fe3b28b56f3))
* auto-refresh Tesla BLE telemetry during charging and preserve deep sleep ([c73a6ac](https://github.com/Gamers-ElitE/ha-energiemanager/commit/c73a6ac4804e247a3ab154eea8a371c7ba5ed4d9))


### Bug Fixes

* resolve EV fast charging priority lock and improve mobile panel UX ([269c3b7](https://github.com/Gamers-ElitE/ha-energiemanager/commit/269c3b71093f452d9dd3d301018718c339e9a325))
* use force_update_env button for Tesla BLE telemetry refresh ([e790370](https://github.com/Gamers-ElitE/ha-energiemanager/commit/e790370c9a8cff83ea5d09229ebc874e379c48c4))

## [0.1.1](https://github.com/Gamers-ElitE/ha-energiemanager/compare/v0.1.0...v0.1.1) (2026-10-30)


### Features

* add action tracing and interactive debug trace log ([67edb0d](https://github.com/Gamers-ElitE/ha-energiemanager/commit/67edb0dfb64c66aaa440bb42cd66dee314ddca38))
* add active climate setpoint shift and restore with BLE deduplication ([458c4d1](https://github.com/Gamers-ElitE/ha-energiemanager/commit/458c4d1e8d24d33036fa64c39252181dfe0c3b17))
* add configurable consumer priority cascade and DHW heat pump ([29ddeb8](https://github.com/Gamers-ElitE/ha-energiemanager/commit/29ddeb83c0dfb8d24578b089a952eab1a96efc99))
* add EV wake-up delay and awake state check before charging ([9a168f8](https://github.com/Gamers-ElitE/ha-energiemanager/commit/9a168f8b088425a994ba9989e8dcfa968503accd))
* add live energy flow panel and synchronized home power sensor ([cfa14e7](https://github.com/Gamers-ElitE/ha-energiemanager/commit/cfa14e7e5bcd84d217f70b678b6115fbaaf7678e))
* add local simulation testbed and support kW sensors and select locks ([4e8e7b5](https://github.com/Gamers-ElitE/ha-energiemanager/commit/4e8e7b57c07e07f7550a94c1f3a6559607803986))
* implement energy manager cascade, EV charging control and WashData tracking ([4c9a864](https://github.com/Gamers-ElitE/ha-energiemanager/commit/4c9a864b013fbefbd26c8ddad36c1150c1949a21))
