# PiGit OS, format 1

Proposal. PiGit OS is the system a team server runs when it starts from an
image instead of from a Linux someone installed. It is NixOS on
[SrvOS](https://github.com/nix-community/srvos), with PiGit's accounts agent,
published as one image for each cloud. The admin uploads the image to their
own cloud account, starts a server from it, and the server claims itself in
the Mission Control console. Mission Control never calls a cloud's API and
never holds a cloud account's credentials.

A server that runs already keeps today's path: the console's one command,
which installs the accounts agent on it. PiGit OS is a second way to reach the
same place, for a server that does not exist yet.

The console's side is drawn in the Paper file "Pigit Console (Mission
Control)", on the page "04 · Start from an image": I1 the image, I2 the link
as user data, I3 a pairing code, I4 what the server's own screen shows.

## 1. What a server gets

- **SrvOS `server`** and the SrvOS hardware module of its cloud. That gives
  keys-only SSH, a firewall, systemd-networkd, a watchdog, no emergency mode,
  serial console output, and Nix with flakes.
- **`pigit-accounts`**, the accounts agent, from its signed release (§5), and
  its service.
- **`pigit-connect`**, the first-boot service that claims the server (§3).

Nothing else of PiGit comes with the image. A person's account, their PiGit
daemon and their agents arrive the way they arrive on any connected server:
through the policy, the team dotfiles and PiGit.

PiGit OS changes four things SrvOS sets, because the agent needs them:

| SrvOS sets | PiGit OS sets | Why |
| --- | --- | --- |
| `users.mutableUsers = false` | `true` | The agent makes accounts while the server runs. With immutable users NixOS writes `/etc/passwd` again at every activation, which runs at every boot, and the accounts would be gone. |
| `AuthorizedKeysFile /etc/ssh/authorized_keys.d/%u`, forced | The same, plus the agent's `Match Group pigit-managed` block | The agent keeps each account's keys in `/etc/ssh/pigit-accounts/%u.keys` behind its own match block. NixOS generates `sshd_config`, so the agent cannot drop that block in; the module declares it. |
| sudo reads `/etc/sudoers` only | `@includedir /etc/sudoers.d` | The agent grants sudo with its own drop-in file. |
| root's keys only from `/etc/ssh/authorized_keys.d/root` | Also `~/.ssh/authorized_keys` for root alone | cloud-init writes the cloud's SSH keys to root's home. root is the keeper (§3.3), so its keys must work. |

## 2. Images

One system, built into each cloud's format with `nixos-rebuild build-image`
(`system.build.images`), which replaced nixos-generators in NixOS 25.05. A
file is named `pigit-os-<version>-<cloud>.<extension>`.

| Cloud | File | How it goes in | User data |
| --- | --- | --- | --- |
| Vultr cloud compute | `vultr.raw` | Snapshots, Add snapshot from URL; deploy from the snapshot | Yes |
| Vultr bare metal | `vultr-metal.ipxe`, its kernel and initrd | The iPXE chain URL. Bare metal boots BIOS only and chains over plain HTTP; the iPXE tab may need a support ticket first. The installer writes the system to disk. | Yes |
| DigitalOcean | `digitalocean.qcow2.gz` | Custom Images, Upload or Import via URL; boots BIOS | Yes |
| Hetzner Cloud | `hetzner-cloud.raw.zst` | No upload. Boot the rescue system, write the file to the disk, reboot. A snapshot of that server starts the next ones. | Yes |
| Hetzner dedicated | `kexec.tar.gz` | From the rescue system: unpack and run it with the link. The installer runs in memory, writes the system to disk, and carries root's key and the link over. | No; the link goes on the command |
| Proxmox | `proxmox.vma.zst` | Restore as a VM | Yes, from a cloud-init drive |
| Own hardware, any bare metal | `installer.iso` | Boot it. It writes the system to the only blank disk, and asks on the console when no disk is blank. | No |
| AWS, Google Cloud, Azure | `amazon.vhd`, `gce.raw.tar.gz`, `azure.vhd` | The cloud's image import | Yes |

A raw or qcow2 disk image is preferred over an ISO wherever a cloud takes one:
it boots straight into the installed system, where an ISO boots an installer.
The installer ISO and the kexec bundle are for the places that take nothing
else.

Hetzner's own custom-image installer (`installimage`) is no route: it sets up
networking only for Debian, Ubuntu, RHEL and Arch.

## 3. How a server claims itself

Nothing in an image is secret or belongs to a workspace. Clouds fetch images
from public URLs, so an image holds no token, no key and no Mission Control
address. A server learns which Mission Control and which server record it is
at its first boot, from a connect link where there is a way to hand it one,
and from a pairing code where there is not.

### 3.1 With a link in user data

The console makes a connect link exactly as it does today: one link for one
server record, one claim, 30 minutes. In image mode the Connect page shows it
as user data to paste into the cloud's create form:

```yaml
#cloud-config
# pigit-connect https://mc.acme.dev/connect/<token>
```

`pigit-connect` reads the instance's user data as cloud-init saved it, takes
the first `pigit-connect <link>` line, and splits the link into the Mission
Control origin and the token. It accepts HTTPS links only. It then runs
`pigit-accounts enroll --origin <origin> --keeper root --token-stdin`, and
the rest is today's flow: Check the server, approve with a passkey, the agent
checks in.

The line is a comment so that it is valid user data on every cloud, including
those that want a cloud-config document, and so that it needs no cloud-init
module. SrvOS narrows cloud-init's modules on Vultr; a comment does not
depend on any of them.

The link lasts 30 minutes, so the console offers Make the link after the
image is uploaded, just before the server is created, not before.

Where the server is reached over SSH before it runs PiGit OS, the link goes on
the installer's command instead of into user data. On Hetzner dedicated the
kexec bundle runs in the rescue system as
`kexec/run --connect <link>`; it writes the link to `/etc/pigit/connect` in
the installed system, which `pigit-connect` reads like user data.

A server made this way has no address when its record is made. Mission
Control records the address the claim came from, and the console shows it in
Check the server before it is approved. Today a server record needs an address
when it is made, so this is a small change to Mission Control.

### 3.2 With a pairing code on the server's screen

A machine reached only through a screen and keyboard, such as own hardware
booted from the installer ISO, has no way to be handed a link. Neither has a
server whose link ran out before it booted. Then `pigit-connect` asks on the
console for the Mission Control address, once, and shows a pairing code:

```
PiGit OS 0.1.0 (NixOS 26.05) · ci-runner-05 · tty1

Not connected to Mission Control yet.

Mission Control address: mc.acme.dev

  Pairing code   R4T9-WN2K
  Works until    11:32

Enter the code on Connect a server in the console.
```

The admin reads the code from the screen, or from the cloud's web console, and
enters it on the Connect page. From there it is today's flow again: the server's code, host
keys and keeper show in Check the server, and nothing opens until it is
approved with a passkey.

This needs three additions to Mission Control:

- `POST /agent/v1/pairings`: the agent sends its key and the facts a claim
  carries. The answer is a pairing, its code and when it expires.
- `GET /agent/v1/pairings/{pairing}`: the agent asks until an admin has bound
  the pairing to a server record. The answer is then a claim token, as if the
  agent had read a link.
- The console's Enter the code binds a code to the server record being
  connected and issues the claim.

A code is eight symbols of Crockford base32 (40 bits), lives 30 minutes, and
is tried a limited number of times for each workspace and each address. A code
alone opens nothing: it only makes a claim, which an admin still checks and
approves with a passkey.

`pigit-connect` writes the same few lines to the serial console and to root's
SSH login greeting: what it waits for, then the claim's code, host keys and
keeper to compare with the console, then once connected the Mission Control,
the agent's last check-in and the number of accounts. None of it is secret.

### 3.3 The keeper is root

The agent needs a keeper: a login that is there already and that it never
locks, so that an admin cannot lock everyone out. On an image, root is the
only login. Its keys come from the cloud's own SSH key setting, through
cloud-init. A server started with no SSH key has no way in as root except the
cloud's console, and still gets the accounts the policy gives.

### 3.4 What the console shows

Connect a server gains a choice at its top: the server runs already (today's
command), or it starts from PiGit OS. Choosing the image:

1. **Named.** Name, who may use it, and the cloud. No address: Mission
   Control learns it from the claim.
2. **Upload the image.** The cloud's file, its URL, size and SHA-256, and the
   few steps for that cloud.
3. **Start the server.** Make the link, then the user data to paste (or the
   installer's command), with Works until. For a machine reached only
   through its screen: Enter the pairing code it shows.
4. **Check the server** and 5. **The agent checks in**, as today.

## 4. The agent on NixOS

Today the agent assumes a Debian, Ubuntu or RHEL layout:

- It calls its tools at fixed paths: `/usr/sbin/useradd`, `groupadd`,
  `usermod` and `visudo`, `/usr/bin/getent`, `systemctl`, `busctl`,
  `loginctl`, `ssh-keygen` and `sudo`, and `/usr/sbin/sshd`.
- It finds sshd's unit under `/usr/lib/systemd/system`.
- It looks for an `Include` in `/etc/ssh/sshd_config` to place its match block.

NixOS has none of these paths, and its `sshd_config` is generated into the Nix
store with no `Include`. The agent learns NixOS as a host of its own:

- Its tools come from `/run/current-system/sw/bin`.
- The sshd match block and the sudoers include are declared by PiGit OS (§1).
  The agent's probe recognises them as present rather than writing them.
- It reloads sshd through NixOS's `sshd.service`.

This work belongs to `pigit-accounts`, in the PiGit repository. A farm of
symlinks under `/usr` would be the wrong fix: the agent's checks are its
safety, and a farm would hide what they check.

## 5. Building and publishing

The flake exports:

- `nixosModules.default`, the PiGit OS module, for a team that builds its own
  system on top;
- one image for each row of §2 under `packages.<system>`.

`flake.lock` pins nixpkgs (`nixos-26.05`) and SrvOS.

The agent comes from its signed release, the same files the enrollment script
downloads from `releases.pigit.dev/pigit-accounts/stable/<target>/`. The
build checks the manifest's Ed25519 signature and the executable's SHA-256 in
a fixed-output derivation. An image therefore carries exactly the bytes a
connected server would run.

CI builds every image for each tag, x86_64 first and aarch64 later, and
publishes them to `releases.pigit.dev/os/<version>/` with `SHA256SUMS` and its
signature. Because no image belongs to a workspace, a self-hosted Mission
Control uses the same files.

## 6. Versions

An image's version is its tag here. In format 1, a server started from an
image keeps the system it was built with. Only its accounts change after the
first boot, through the agent.

How an image server later moves to a newer agent and a newer system is left to
format 2. The two candidates are:

- The system follows a NixOS configuration in the team dotfiles at the pin,
  switched once the pin's pull request is merged.
- The server is started again from a newer image.

## 7. Tests

- CI builds every image.
- A NixOS VM test boots the QEMU image with a link in user data, against a
  fixture Mission Control that answers the claim endpoints, and checks that
  `pigit-connect` enrolls.
- A second VM test boots without user data and checks that the console shows
  a code and the pairing completes against the fixture.
- SrvOS's own boot test checks that sshd comes up.

No test uses a real cloud, a real Mission Control or a real account.

## 8. Not in format 1

- No cloud API, and no cloud credentials anywhere.
- No image made for one workspace, and nothing secret in any image.
- No PiGit daemon, agent CLI or desktop in the image.

## 9. Open questions

1. The agent's NixOS host (§4) is needed before an image can claim. It is
   work in the PiGit repository.
2. Mission Control work: a server record made without an address, filled in
   from the claim (§3.1); then the pairing endpoints and Enter the pairing
   code (§3.2).
3. The releases host and the signing key are still to be chosen.
4. How an image server follows the pin (§6).
5. Whether Vultr and DigitalOcean fetch from the releases host: redirects,
   file size, and whether Vultr's snapshot import takes a compressed raw file.
   To be tried once the host exists.
6. Vultr bare metal chains iPXE over plain HTTP. The iPXE script checks the
   kernel and initrd it loads (`imgverify`) before booting them.

## 10. Order of work

1. This spec.
2. The PiGit OS module, the QEMU image and the user-data VM test, with the
   agent's NixOS host.
3. Vultr, DigitalOcean and Hetzner Cloud images, the kexec bundle with
   `--connect`, and the console's image mode with user data. Mission Control
   needs only the address from the claim for this step.
4. Pairing (Mission Control, the console and `pigit-connect`), the installer
   ISO and Vultr bare-metal netboot.
5. AWS, Google Cloud, Azure, and aarch64.
