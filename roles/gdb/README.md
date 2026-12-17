---
copyright: 'CC-BY-4.0'
copyright_year: '2026'
role: gdb
maintainer: foo <bar@baz.com>
license: GPL-3.0-or-later
description: Install the mps-development-gdb heap-debugging & RE kit per user
---

# `odem.development.gdb`

Installs the [mps-development-gdb](https://github.com/my-perfect-system/mps-development-gdb)
kit: peda + Pwngdb(angelheap) + gef + pwndbg for heap debugging &
reverse engineering, auto-refresh heap-/stack-view panes, and heap test
binaries.

Clones the kit + plugin repos into the **common repo location**
(`/srv/repo/github`, shared per host), builds the shared pwndbg `.venv`
itself (pwndbg's `setup.sh` would `dnf update` a playbook host), then runs
the kit's `install.sh` per opted-in user — which wires the `~/.gdbinit`
multiplexer (`init-peda`, `init-pwngdb`, `init-pwndbg`, `init-gef`,
`init-heapview`, `init-stackview`, `pwn`, `hook-run`), applies the peda six
fix and the angelheap glibc ≥ 2.41 tracemalloc patch into the shared
clones, and self-verifies everything in `gdb -batch`. With
`gdb_enable_gdbrpc` the gdbrpc installer runs per user and the
multiplexer's `# >>> gdbrpc >>>` block sources
`~/.config/gdbrpc/bootstrap.py`.

| Variable | Default | Notes |
|---|---|---|
| `gdb_enable_packages` | `true` | role installs gdb/git/python3/gcc/six/tmux + libc debug symbols (per family); the kit's own package step is always skipped by the role |
| `gdb_enable_plugins` | `true` | clone peda/Pwngdb/gef/pwndbg into `gdb_repo_base`, build the shared pwndbg venv, run the kit's gdb-plugins installer per user (six fix + angelheap patch + `~/.gdbinit` multiplexer) |
| `gdb_enable_heapview` | `true` | kit heapview feature (auto-refresh heap views, one tmux pane per view) |
| `gdb_enable_stackview` | `true` | kit stackview feature (raw stack + frame views) |
| `gdb_enable_testprograms` | `true` | build heaptest/dblfree/gods into the kit checkout's gitignored `out/` |
| `gdb_enable_gdbrpc` | `true` | clone some-random-tools/gdbrpc + run its install.sh per user, so the multiplexer's gdbrpc block sources `~/.config/gdbrpc/bootstrap.py` |
| `gdb_repo_url` / `gdb_repo_dest` / `gdb_repo_version` | see defaults | our kit repo (clone under `user_default_repo_dir_mps`) |
| `gdb_repo_base` | `/srv/repo/github` | plugin clone base — the common repo location, passed to the kit as `MPS_GDB_REPO_BASE` |
| `gdb_gdbrpc_venv_python` | `python3` | interpreter building the shared gdbrpc `.venv` (as root, in install.yml — the per-user `install.sh` skips its editable install once `.venv/bin/gdbrpc` exists) |
| `gdb_plugin_repos` | `{peda, Pwngdb, gef, pwndbg}` | plugin repos (name -> url + org), landed under `gdb_repo_base/<org>/<name>` |
| `gdb_packages_debian` / `gdb_packages_fedora` | see defaults | per-family package lists |
| `gdb_pwndbg_venv_python` | `python3` | interpreter building the shared pwndbg `.venv` |

## Dependencies

- `odem.os.user` (resolved lazily via the identity guard — see the
  collection conventions). Opt in per user with
  `user_roles.development_gdb: true`.

## Example usage

```yaml
- hosts: all
  roles:
    - odem.development.gdb
```

In gdb: `pwn` (default combo: pwndbg + pwngdb + heapview/stackview),
`heapinfo`, `parseheap`, `tracemalloc on`. Views: one tmux pane per view —
`bash ~/heapview/heapview-pane.sh heapinfo`.
