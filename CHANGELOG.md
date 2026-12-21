# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]
### Fixed
* Do not clear the whole instruction memory of the PIO in audio_i2s_end(), which broke other programs on the same PIO; stop the state machine and drive the I2S pins low there instead
* Do not drive the pins of other state machines on the same PIO low in audio_i2s_setup()

## [0.8.2] - 2026-08-26
### Added
* Support Raspberry Pi Pico 2 board
* Introduce GitHub Actions for build and release
* Add samples/build_docker.sh
### Changed
* Support pico-sdk 2.3.0

## [0.8.1] - 2025-03-03
### Changed
* Support pico-sdk 2.0.0 (previously 1.5.1)

## [0.8.0] - 2024-04-05
* Initial release