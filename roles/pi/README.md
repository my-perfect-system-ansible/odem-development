---
namespace: odem
collection: development
role: pi
---

# `odem.development.pi`

Install pi coding agent per user (installer script → `~/.local/bin/pi`)

## Default variables

| Variable | Default | Description |
|---|---|---|
| `pi_cli_bin` | `.local/bin/pi` | Home-relative path where the pi binary lands after install |
| `pi_installer_path` | `/tmp/pi-install.sh` | Where the installer script is staged |
| `pi_installer_url` | `https://pi.dev/install.sh` | URL of the pi installer script |

## Dependencies

- `odem.os.user`

## Example usage

```yaml
- hosts: all
  roles:
    - odem.development.pi
```

## Role metadata

- **Min Ansible version**: `2.16.0`
- **License**: GPL-3.0-or-later
- **Platforms**: Debian (trixie), Fedora (45)

## Related files

- [`meta/main.yml`](meta/main.yml) — galaxy_info + role dependencies
- [`meta/argument_specs.yml`](meta/argument_specs.yml) — variable spec (the source of the variable table above)
- [`defaults/main.yml`](defaults/main.yml) — variable defaults (the source of the default values above)
