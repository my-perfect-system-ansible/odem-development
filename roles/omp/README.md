---
namespace: odem
collection: development
role: omp
---

# `odem.development.omp`

Install omp (oh-my-pi) coding agent per user (installer script → `~/.local/bin/omp`)

## Default variables

| Variable | Default | Description |
|---|---|---|
| `omp_installer_url` | `https://omp.sh/install` | URL of the omp installer script (curl \| sh entry point) |
| `omp_installer_path` | `/tmp/omp-install.sh` | Where the installer script is staged |
| `omp_cli_bin` | `.local/bin/omp` | Home-relative path where the omp binary lands after install |

## Dependencies

- `odem.os.user` (resolved lazily via the identity guard — see the
  collection conventions)

## Example usage

```yaml
- hosts: all
  roles:
    - odem.development.omp
```

## Role metadata

- **Min Ansible version**: `2.16.0`
- **License**: GPL-3.0-or-later
- **Platforms**: Debian (trixie), Fedora (45)

## Related files

- [`meta/main.yml`](meta/main.yml) — galaxy_info + role dependencies
- [`meta/argument_specs.yml`](meta/argument_specs.yml) — variable spec (the source of the variable table above)
- [`defaults/main.yml`](defaults/main.yml) — variable defaults (the source of the default values above)
