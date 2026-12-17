# Setting up a worker host

This guide covers what to check and set up when preparing a machine that runs automated work: the tools it needs, where they live, how to cap memory so a runaway step cannot take the host down, and what to hand over to a person. It is plain setup documentation, not a runbook for any one product.

Replace `<id>` below with the identifier of your own service unit.

## 1. Before you start

- Run the work as a normal user account, not as root. Install everything at user level: no `sudo`, tools under `~/.local`, user services under `~/.config/systemd/user`.
- Check the host's size first with `free -g`, `nproc` and `swapon --show`. The memory caps in section 4 depend on these numbers.
- Turn on lingering so user services keep running without a login session: `loginctl enable-linger <user>`, then confirm with `loginctl show-user <user> -p Linger` (it should print `Linger=yes`).
- Never copy secrets, keys or sign-in state from one host to another. List every tool that needs a sign-in or key and have the owner set those up on the new host.
- Match tool versions to a reference host you already trust. Read them from package metadata or `--version`. Do not install "latest".

## 2. Where tools live

| Place | Holds |
|---|---|
| `~/.local/bin` | standalone binaries and symlinks |
| `~/.local/node-bin` | a symlink to the active Node `bin` folder, so `npm install -g` tools land here |
| `~/.local/share/<repo>` | git checkouts of tools that run from source, with `~/.local/bin` linking to their entry script |

The user's `PATH` must include both `~/.local/bin` and `~/.local/node-bin`.

## 3. Tools and versions

Record the tool list and exact versions from the reference host in your own notes, then match them. For each kind:

- **Binaries:** copy the file from the reference host, `chmod +x`, then run `--version`.
- **npm global tools:** `npm i -g --allow-scripts=<packages that need install scripts> name@version`. npm 11 blocks install scripts by default, and some tools (for example `esbuild`, `node-pty` and `msgpackr-extract`) need them.
- **Source checkouts:** `git clone`, then `git checkout <commit>` to match the reference host.

Verify every tool with `--version`. For a tool without one, run it with no arguments and read the usage text.

Tools that need their own sign-in or API key are not covered here. List them as blockers and have the owner provide them separately.

## 4. Limiting resources so things neither die nor starve

Why: one runaway step can exhaust memory and terminate every in-flight run on the host. Per-service caps contain that. The unit setting `OOMPolicy=continue` stops the kernel from killing the whole service when one step is killed.

Settings for a long-running service unit, in the `[Service]` section:

```
OOMPolicy=continue
MemoryHigh=<soft cap>
MemoryMax=<hard cap>
MemorySwapMax=0
Restart=always
RestartSec=2
```

- `MemoryHigh`: above this the service is throttled and memory is reclaimed. It is a warning, not a kill.
- `MemoryMax`: the hard ceiling. Going over it triggers an OOM kill inside the service.
- `MemorySwapMax=0`: no swapping, so a runaway slows down predictably instead of thrashing the disk.

How to pick the numbers:

- Leave 10 to 15 GiB for the operating system and everything else on the host. Set `MemoryHigh` at about two thirds of RAM and `MemoryMax` at about three quarters.
- Example, a 32 GiB host: `MemoryHigh=20G`, `MemoryMax=24G`.
- Example, a 62 GiB host with 32 CPUs and no swap: `MemoryHigh=40G`, `MemoryMax=48G`.
- Leave CPU uncapped unless the host is shared. CPU contention only slows work; memory contention kills it.
- Do not set caps below what a normal run needs. If runs hit `MemoryHigh` often, raise it rather than letting them throttle.

Apply and check:

```
systemctl --user daemon-reload
systemctl --user enable --now <service>.service
systemctl --user restart <service>.service   # after any edit
systemctl --user show <service>.service -p ActiveState -p MemoryHigh -p MemoryMax -p MemorySwapMax
```

Run heavy one-off commands, such as installs and large test runs, through a load-reservation wrapper if the host has one, so the host reserves capacity for them.

## 5. Services that are tied to one host

Some user services hold host-specific addresses, TLS certificates or configuration. Do not copy those to a new host. Set each one up on the new host with that host's own address and certificate, and only when a task needs it.

## 6. Checklist

1. Read host size, linger and `PATH`.
2. Install binaries and npm tools at the reference versions.
3. Install the long-running service with memory caps sized to this host's RAM.
4. Run `--version` on every tool and check the service status.
5. List the sign-ins and keys still needed, and hand them to their owner.
