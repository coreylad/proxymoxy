# proxymoxy

`proxymoxy-osiso` is a command-line helper for downloading common operating system installer ISOs into the Proxmox ISO directory.

By default it writes to:

```text
/var/lib/vz/template/iso
```

You can override that with `--iso-dir` or `PROXMOXY_ISO_DIR`.

## One-command install

Run this on your Proxmox host:

```bash
sudo sh -c 'apt-get update && apt-get install -y ca-certificates curl bzip2 && curl -fsSL https://raw.githubusercontent.com/coreylad/proxymoxy/main/proxymoxy-osiso -o /usr/local/bin/proxymoxy-osiso && chmod 0755 /usr/local/bin/proxymoxy-osiso'
```

Then use it:

```bash
proxymoxy-osiso list
proxymoxy-osiso install debian-stable-netinst
proxymoxy-osiso install windows-server-2025-eval
```

## Local usage

```bash
chmod +x ./proxymoxy-osiso

./proxymoxy-osiso list
./proxymoxy-osiso url debian-stable-netinst
sudo ./proxymoxy-osiso install ubuntu-2404-server
sudo ./proxymoxy-osiso install all
```

Use `--dry-run` to see the resolved download target without writing anything:

```bash
./proxymoxy-osiso install fedora-server --dry-run
```

Use `--force` to re-download an ISO that already exists:

```bash
sudo ./proxymoxy-osiso install debian-stable-netinst --force
```

## Included ISO choices

```text
ubuntu-2404-server       Ubuntu Server 24.04 LTS amd64
ubuntu-2204-server       Ubuntu Server 22.04 LTS amd64
debian-stable-netinst    Debian stable netinst amd64
debian-testing-netinst   Debian testing daily netinst amd64
debian-sid-netinst       Debian Sid/unstable daily netinst amd64
fedora-server            Fedora Server latest x86_64 DVD
rocky-10-dvd             Rocky Linux 10 x86_64 DVD
rocky-9-dvd              Rocky Linux 9 x86_64 DVD
alma-10-dvd              AlmaLinux 10 x86_64 DVD
alma-9-dvd               AlmaLinux 9 x86_64 DVD
archlinux                Arch Linux latest x86_64 ISO
alpine-standard          Alpine Linux standard latest x86_64 ISO
freebsd-bootonly         FreeBSD latest amd64 bootonly ISO
freebsd-disc1            FreeBSD latest amd64 disc1 ISO
freebsd-dvd1             FreeBSD latest amd64 dvd1 ISO
openbsd-install          OpenBSD latest amd64 install ISO
openbsd-cd               OpenBSD latest amd64 cd ISO
netbsd-amd64             NetBSD latest amd64 boot ISO
dragonflybsd             DragonFly BSD latest x86_64 ISO
opnsense-dvd             OPNsense latest amd64 DVD ISO
openmediavault           OpenMediaVault latest install ISO
truenas-scale            TrueNAS SCALE Electric Eel latest ISO
systemrescue             SystemRescue latest x86_64 ISO
clonezilla-stable        Clonezilla Live stable amd64 ISO
windows-server-2025-eval Windows Server 2025 Evaluation x64 ISO (English US)
windows-server-2022-eval Windows Server 2022 Evaluation x64 ISO (English US)
windows-server-2019-eval Windows Server 2019 Evaluation x64 ISO (English US)
windows-server-2016-eval Windows Server 2016 Evaluation x64 ISO (English US)
windows-11-enterprise-eval Windows 11 Enterprise Evaluation x64 ISO (English US)
windows-11-enterprise-ltsc-eval Windows 11 Enterprise LTSC Evaluation x64 ISO (English US)
```

The tool resolves current filenames from official project download indexes at runtime, then downloads the selected ISO with `curl`. Downloads are written to a `.partial` file first and moved into place only after `curl` finishes.

If a matching ISO already exists in the destination directory, `proxymoxy-osiso install <id>` skips it without contacting the upstream mirror. Use `--force` when you explicitly want to re-download.

Debian Sid does not publish a regular named release ISO. The `debian-sid-netinst` entry uses Debian's daily installer media and saves it as `debian-sid-daily-amd64-netinst.iso`; after install, configure APT to track `unstable`/`sid`.

Some BSD/appliance projects publish compressed installer images. The tool automatically decompresses `.iso.bz2` downloads, such as OPNsense, before placing the final `.iso` in Proxmox storage.

Microsoft evaluation downloads use official Microsoft Evaluation Center redirect links and are saved with stable local filenames. Windows Server evaluation editions are 180-day trials; Windows 11 Enterprise evaluation media is a 90-day trial. These ISOs are large, so `install all` can consume significant bandwidth and storage.

## Proxmox notes

Run install commands on the Proxmox host, usually with `sudo`, because `/var/lib/vz/template/iso` is normally root-owned.

If your Proxmox storage uses a different ISO path, pass it explicitly:

```bash
sudo proxymoxy-osiso install debian-stable-netinst --iso-dir /mnt/pve/local/template/iso
```
