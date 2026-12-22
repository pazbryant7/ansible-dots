# Agent Guide

## Environment and Checks

- Ansible comes from the system package manager (`setup` installs it with xbps
  or pacman when missing). Run checks directly, e.g. `ansible-lint` or
  `ansible-playbook --syntax-check local.yml`, with `shellcheck`, `shfmt`,
  `oxfmt`, and `typos` from the system or Mason. GitHub Actions runs the same
  static checks; no privileged integration test runner is configured.
- Oxfmt uses `.oxfmtrc.json` (80-column width).
- Keep installs minimal and in the role that needs them: X11-only tools (st,
  dwm, slstatus and their build toolchain) belong to the `xorg` display role;
  display-agnostic user tools belong to `cli`. Software missing from the distro
  repositories uses the upstream's own documented installer, not a third-party
  package manager.

## Playbook Model

- `local.yml` is a localhost-only playbook. `./setup` is the provisioning
  entrypoint: it manages local vault/become password files, installs Galaxy
  collections, then runs the playbook.
- Bootstrap roles (`common`, `ssh`, `gpg`) always run. Passing Ansible tags
  replaces `default_roles`; the selected display role is still included.
- `host_os` is the lowercased Ansible distribution with spaces removed. Keep
  OS-specific role tasks in `tasks/void.yml` and `tasks/archlinux.yml`; role
  `tasks/main.yml` includes the matching file after the playbook validates the
  host OS.
- The only implemented display role is `xorg`.

## Secrets

- `.secrets/` holds credentials and encrypted material. Never inspect, print, or
  commit its contents. The passphrase and become-password files are
  intentionally gitignored.

## Containers

- `docker/void/docker-compose.yml` and `docker/archlinux/docker-compose.yml`
  mount the working tree read-write and hide `.secrets/` behind an empty tmpfs.
  They support static/package testing only; the Arch fixture does not boot
  systemd.
