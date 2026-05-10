# Changelog

All notable changes to this role will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] - 2026-05-10

### Added
- Initial release
- Installs Prometheus Node Exporter from official binary
- Systemd service with auto-restart
- Support for Ubuntu 20.04/22.04/24.04, Debian 11/12, RHEL/Rocky 8/9
- Parameterized collectors (enable/disable lists)
- Idempotent — version check before re-download
