# ansible-role-node_exporter

Ansible role to install and configure [Prometheus Node Exporter](https://github.com/prometheus/node_exporter)
as a systemd service. Supports Debian/Ubuntu and RHEL/Rocky/CentOS families.

## Features

- Downloads pre-compiled binary from official GitHub releases
- Creates dedicated system user and group
- Installs as systemd service with auto-restart
- Fully parameterized (port, address, collectors, version)
- Idempotent — re-running does not re-download or restart unnecessarily
- Multi-architecture (amd64, arm64)

## Requirements

- Ansible 2.10 or higher
- Target host: systemd-based Linux (Ubuntu 20.04+, Debian 11+, RHEL/Rocky 8+)
- Internet access on target host (binary downloaded from github.com)

## Role Variables

All variables are defined in `defaults/main.yml` and can be overridden:

| Variable | Default | Description |
|---|---|---|
| `node_exporter_version` | `1.8.2` | Release version to install |
| `node_exporter_arch` | auto-detected | `amd64` or `arm64` |
| `node_exporter_listen_port` | `9100` | TCP port to listen on |
| `node_exporter_listen_address` | `0.0.0.0` | Bind address |
| `node_exporter_user` | `node_exporter` | System user owning the binary and process |
| `node_exporter_group` | `node_exporter` | System group |
| `node_exporter_binary_path` | `/usr/local/bin/node_exporter` | Where the binary is installed |
| `node_exporter_enabled_collectors` | `[]` | List of `--collector.<name>` flags to enable |
| `node_exporter_disabled_collectors` | `[]` | List of `--no-collector.<name>` flags |
| `node_exporter_extra_options` | `[]` | Arbitrary extra CLI flags |
| `node_exporter_service_state` | `started` | Service state: `started`, `stopped` |
| `node_exporter_service_enabled` | `true` | Enable service on boot |

## Dependencies

None. The role is self-contained.

## Example Playbook

Minimal — install with all defaults:

```yaml
- hosts: monitoring_targets
  roles:
    - role: artamonovandrei.node_exporter
```

Customized — change port, enable systemd collector:

```yaml
- hosts: monitoring_targets
  roles:
    - role: artamonovandrei.node_exporter
      vars:
        node_exporter_version: "1.8.2"
        node_exporter_listen_port: 19100
        node_exporter_enabled_collectors:
          - systemd
          - processes
        node_exporter_disabled_collectors:
          - mdadm
```

## Installation from Galaxy

```bash
ansible-galaxy role install artamonovandrei.node_exporter
```

## Testing

Local quick test (on Ubuntu/Debian host):

```bash
ansible-playbook -i tests/inventory tests/test.yml
```

Full CI test (requires Molecule + Docker):

```bash
molecule test
```

## License

MIT — see [LICENSE](LICENSE)

## Author

Andrei — created as part of DevOps course Lesson 19 homework.
# ansible-role-node_exporter
