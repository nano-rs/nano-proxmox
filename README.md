# nano SIEM: Proxmox VE installer (deprecated)

> **This repository is deprecated and archived.** It is kept read-only so existing
> links keep working. It is no longer maintained and receives no fixes.

This was a standalone one-command installer that stood up a ClickHouse-based nano
SIEM in a Proxmox VE LXC container. nano's storage engine has since moved to the
built-in nano/spool engine (ClickHouse is still supported), and the standard
installer now handles the full lifecycle, so a separate Proxmox script is no longer
needed.

## Install nano instead

Use the standard installer from [`nano-rs/nano`](https://github.com/nano-rs/nano).
Run it inside any Debian/Ubuntu host, including a Proxmox VE LXC container or VM you
have created:

```bash
curl -fsSL https://raw.githubusercontent.com/nano-rs/nano/main/install.sh | bash
```

See the [nano README](https://github.com/nano-rs/nano) for requirements, tunables,
and upgrade steps. For a full lab (Active Directory, Windows, Sysmon, Vector agents)
use [nano-ludus](https://github.com/nano-rs/nano-ludus).

## License

Apache-2.0 (see [LICENSE](LICENSE)). The nano application it installed is AGPL-3.0.
