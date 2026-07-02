# Ansible Role: pihole

[![CI](https://github.com/tjg-homelab/ansible-role-pihole/actions/workflows/ci.yml/badge.svg)](https://github.com/tjg-homelab/ansible-role-pihole/actions/workflows/ci.yml)

Installs [Pi-hole](https://pi-hole.net/) (optional) and manages local DNS A
records on Debian and RedHat family systems. Because Pi-hole is not an apt
package, the role can also keep it updated (`pihole -up`) on each run.

## Requirements

- Debian 12/13, Ubuntu 22.04/24.04, or Enterprise Linux 9
- Network access for the unattended installer (when `pihole_install: true`)

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `pihole_install` | `true` | Run the Pi-hole unattended installer. Set false where Pi-hole is already installed |
| `pihole_auto_update` | `true` | Run `pihole -up` each play (keeps Pi-hole patched between system upgrades) |
| `pihole_dns_records` | `[]` | Local DNS A records to publish (see below) |
| `pihole_main_path` | `/etc/pihole` | Pi-hole config directory |
| `pihole_dnsmasq_path` | `/etc/dnsmasq.d` | dnsmasq include directory |

### Local DNS records

Each entry in `pihole_dns_records` is a string `"<ip> <hostname>"`, published
to Pi-hole's `dns.hosts`:

```yaml
pihole_dns_records:
  - "192.0.2.10 nas.example.com"
  - "192.0.2.10 nas"
  - "192.0.2.11 printer.example.com"
```

## Example Playbook

```yaml
- hosts: dns
  roles:
    - role: pihole
      vars:
        pihole_dns_records:
          - "192.0.2.10 nas.example.com"
          - "192.0.2.10 nas"
```

Installing via `requirements.yml`:

```yaml
roles:
  - name: pihole
    src: https://github.com/tjg-homelab/ansible-role-pihole.git
    version: v1.0.0
```

## Testing

Molecule (Docker driver) runs with `pihole_install: false` and stubs the
`pihole` / `pihole-FTL` CLIs (the real installer needs a dedicated host), then
verifies the role invoked them correctly to publish DNS records, restart DNS,
and update Pi-hole. Runs against Debian 12, Debian 13, and Ubuntu 24.04.

```bash
pip install ansible-core molecule molecule-plugins[docker] docker
ansible-galaxy collection install community.docker ansible.posix
molecule test
```

## License

MIT

## Author

Rodney Nissen ([The Jira Guy](https://thejiraguy.com))
