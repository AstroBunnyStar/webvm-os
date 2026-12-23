# x86 machines, in a browser tab

a shelf of real 32-bit x86 pcs that boot right inside the page, on the [v86](https://github.com/copy/v86) emulator. pick one and press Start: the disk streams from its own mirror a chunk at a time, so nothing is downloaded whole and nothing is stored here.

live page: <https://astrobunnystar.github.io/webvm-os/>

it's static files only. no backend and no build step, so it runs from github pages. the only server-side piece is a small range proxy in `edge/`, deployed separately.

## the machines

v86 emulates a 32-bit x86 pc with a legacy BIOS. no 64-bit mode, no UEFI, only partial PAE. that decides the list. a distro is here only if it still puts out an i386/i686 image that boots from a plain BIOS, and for Raspberry Pi Desktop, if its kernel can be made to boot here.

| machine | release | image | how it goes |
| --- | --- | --- | --- |
| Raspberry Pi Desktop | 2022-07-01, i386 | 3.4 GB live iso | session starts (autologin); desktop paints black |
| Alpine Linux | 3.24.4, x86 | 277 MB live iso | boots, console (root, no password) |
| Alpine Linux extended | 3.24.4, x86 | 1.2 GB live iso | boots, console + full package tree |
| Tiny Core Linux | 15.0, x86 | 24 MB live iso | boots to a Fluxbox desktop |
| Tiny Core Plus | 15.0, x86 | 249 MB live iso | boots |
| Void Linux | 2025-02-02, i686 | 974 MB base iso | experimental |
| Void Linux Xfce | 2025-02-02, i686 | 1.3 GB live iso | experimental |
| Debian | 12.11, i386 | 647 MB netinst | installer media; stops at "No disk drive was detected" |
| antiX | 26.1, 386 | 2.1 GB live iso | experimental (newest desktop here) |
| Arch Linux 32 | 2024.07.10, i686 | 796 MB live iso | boots to a root shell; archinstall stops with an import error |
| Slackware | 15.0, 32-bit DVD | 3.6 GB install DVD | installer media; setup stops at "NO LINUX PARTITIONS DETECTED" |

"experimental" means the image streams and starts, but nobody here has sat through a full boot to userspace on it. those tiles stay because they're current 32-bit releases, not because they were verified.

### why so few?

most "modern linux" picks can't be here at all. Ubuntu's last i386 desktop was 18.04, Linux Mint's was 19.3, Fedora stopped i686 after 32, openSUSE, Manjaro, Pop!_OS, elementary and the rest ship only x86-64 now, and Debian 13 dropped i386 installer media. 64-bit kernels don't run on this cpu.

## windows

there's a hard ceiling here, and it's the emulator, not hosting or bandwidth:

| windows | here? |
| --- | --- |
| 1.01, 2.03, 3.0, 3.1 | work (16-bit, floppy/hd) |
| 95 OSR2, 98 SE, ME | work well enough to be usable |
| NT 4.0, 2000, XP | work, but set the pc type to Standard PC during setup |
| Vista, 7, 8 | can't run. they need PAE/NX and SSE2 in a form v86 doesn't provide |
| 8.1, 10, 11 | can't run. no 64-bit mode, and they need UEFI |

so the newest windows here is the NT 5.x era. microsoft's images aren't free to share and none of them lives on a mirror this page may stream, so the windows tiles are **bring your own**: click one and pick a raw disk that's already installed, or an install iso to watch setup boot. a machine only has the image it booted from and nothing gets written back, so an installer has no target disk and can't finish. the media boots, the install doesn't. for 2000/XP, set the computer type to Standard PC if it expects that, and expect a long wait. an emulated pentium is slow.

for a free NT-compatible option, ReactOS 0.4.16 also runs: unzip its release, pick the `.iso`, and it boots like the rest.

## using it

open the page and pick a machine. nothing boots on page load, so a visit costs the image proxy nothing. a boot only spends request budget while it's running.

- **Start** opens a small Confirm box. **OK** boots the machine you used last. **Machines** stops the guest and brings the picker back.
- **Choose image** (or dropping a file on the page) boots your own `.iso`, `.img` or `.bin`. files up to 2.8 MB count as floppies, `.iso` as a cd, everything else as a hard disk. the image is read in place, so nothing the guest writes goes back to your file.
- **Restart**, **Pause**, **Paste** and **Fullscreen** act on the running guest. **Ctrl+Alt+F** also toggles fullscreen.
- **Scanlines** puts CRT lines over the screen. it's off by default.
- clicking a machine tile opens the same Confirm box, so nothing streams until **OK**. a short text-mode POST screen shows the memory the machine really got while the image loads, then the guest display takes over.
- the footer is a status bar: boot state, machine, that no disk is writable, and the fullscreen key.

### settings

- **Memory**: 256 to 2048 MB. a machine raises this to its own minimum (antiX wants 1536).
- **Read size**: how much of the image each range request fetches. 8 MB is about 430 requests for a 3.4 GB boot and about 4 for Tiny Core. bigger reads use more memory per request.
- **Network relay**: the websocket relay the guest's NE2000 card talks to, for real tcp inside the guest.

settings live in `localStorage` and apply on the next start.

### serial console

**Serial** shows the guest's first serial port, captured byte for byte as it arrives (the last 128 KB, oldest dropped first). it stays empty for images that don't set up a serial console. the Raspberry Pi iso does, so its kernel log and every service's output can be read there even when X, or a greeter that never paints, holds the screen.

## how the images get in

a multi-gigabyte iso never gets loaded into the tab:

- **the image is never stored here.** github rejects blobs over 100 MB and caps a pages site at 1 GB, so each image stays on its own mirror and is read through `edge/worker.js`. it answers `GET /img?u=<encoded url>` with the bytes, CORS headers and byte ranges, plus `GET /iso` for the Raspberry Pi image (kept for old links). it stores nothing and never downloads a whole file.
- **only allowlisted hosts get fetched.** an open `?u=` would be an open proxy. redirects are followed (Debian and Slackware both bounce to a mirror), but the url the page asks for must be on the list.
- **the upstream must honour `Range`.** some mirrors send the whole file when a request has no User-Agent, so the proxy always sends one, and retries with Cloudflare's cache bypassed if a 200 still comes back. a 200 never reaches v86, because its body would start at byte 0 instead of the offset v86 asked for.
- **v86 reads fixed-size chunks on demand** (`fixed_chunk_size`), so RAM stays at the memory given to the guest and only the blocks the guest asks for get transferred.
- **Raspberry Pi Desktop's boot line and kernel get rewritten on the way through.** v86 boots that iso through El Torito, which starts `isolinux.bin`. `archdetect` sees a 32-bit cpu with PAE, so the i386 menu (`isolinux/x86.cfg`) loads its default entry (`isolinux/x86run.cfg`, sector 110737) and starts `/live/vmlinuz1`, Debian's 686-pae kernel. that kernel boots but faults in the block layer under v86, so the sector also gets moved to the non-PAE pair (`/live/vmlinuz0`, `/live/initrd0.img`) that `isolinux/nopaerun.cfg` keeps for cpus without PAE. both replacement names are as long as the originals. the same sector and `isolinux/nopaerun.cfg` (110684) swap `quiet splash plymouth.ignore-serial-consoles persistence` for `console=tty1 console=ttyS0 xforcevesa nomodeset systemd.journald.forward_to_console=1 systemd.default_timeout_start_sec=600 systemd.mask=regenerate_ssh_host_keys.service` on both entries, since each menu lists two. the timeout raise helps because the 90 second default is shorter than this image's units need on an emulated cpu. the mask turns off a `live-config` first-boot unit that stalls PID 1. kernel messages then go to COM1 as well as the screen, and journald sends every service's output there too. the iso's other menu, `boot/grub/grub.cfg` (3709), is left alone: UEFI reads it and v86 doesn't boot that way. the new command line is longer than the old one, so it uses room from the 1.6 KiB of zero padding at the end of each 2 KiB sector. the sector stays 2 KiB and the ISO9660 directory stays valid. a local copy of that iso gets the same patch in the page (`js/vm.js`).

### the edge proxy

`edge/worker.js` deploys as its own Worker (`edge/deploy.json` is the manifest). the hosting tier used for it allows **10,000 requests a day**, shared by every machine. a Tiny Core boot costs about 4, Alpine about 40, Raspberry Pi Desktop about 430, Slackware about 490. raise **Read size** to trade memory for fewer requests, or lower it if one read is too big for the connection.

### the relay (experimental)

`js/wisp.js` carries WispScope's verified independent relay list and a scanner, and can route image reads through a relay with libcurl.js (TLS ends in the tab, so the relay only sees ciphertext). it's **not the default**: the preflight works and the shim mounts, but image reads through a relay stalled in testing. the machine reads straight from the proxy unless you pick a relay in the **Relay** dialog. treat that panel as the experiment it is.

networking inside the guest uses v86's NE2000 card and the public websocket relay `wss://relay.widgetry.org/`, which is what gives the guest a DHCP lease and real tcp.

## status, honestly

- verified here: the picker renders every entry, every image url answers a ranged request through the proxy (206, correct total size, CORS), and Tiny Core Linux streams and reaches its own boot menu in v86.
- Raspberry Pi Desktop boots to a live graphical session, and its serial console shows every step. read through the deployed proxy and the page's own serial capture: isolinux, live squashfs, systemd, DHCP, `live-config` (6 to 9 minutes), LightDM, which brings up X at 1280x720. the first console line is `Linux version 5.10.0-15-686`, so the retargeted entry really starts the non-PAE kernel. under the PAE kernel the same boot faults in `blk_mq_dispatch_rq_list` and stalls RCU.
- the boot command line now raises systemd's start timeout to 600 s and masks `regenerate_ssh_host_keys.service`. a headless boot with those runs no `ssh-keygen` at all, shows `Started Light Display Manager` at 462 s, `Reached target Graphical Interface` at 818 s, and finishes in "13min 39.537s", with no `Connection terminated` or lightdm SIGTERM timeout through 920 s of kernel time. the image autologins `rpi-first-boot-wizard`, so the session that starts is LXDE.
- what the page then shows is the X cursor on a black root window. neither the desktop nor `piwiz` paints on this emulated VESA card in the time observed, so the machine reaches a session but not a usable desktop.
- not verified: a full boot to userspace of Alpine, Void or antiX. that's why they're marked experimental.
- the guest is slow. expect minutes, not seconds, on any full desktop.
- no writable disk, anywhere. a machine gets the image it booted from and nothing else, so live sessions lose changes on restart, a dropped `.img` never gets written back, and an install disc has nowhere to install to.
- Debian's installer was followed to the **Detect disks** step, which reports "No disk drive was detected". partitioning is never reached.
- Arch Linux 32 reaches the live disc's root shell in about five minutes of kernel time. the disc only has `archinstall`, and it exits before its first menu with `ModuleNotFoundError: No module named 'archinstall.lib'`. `lsblk` lists the disc and its loop-mounted root and nothing else, and `curl` can't resolve hosts. so you get a shell, not an install.
- Slackware's installer asks for a keyboard map, then gives a `slackware login:` prompt. `root` has no password and gives a shell. `setup` scans for partitions and answers **NO LINUX PARTITIONS DETECTED**.
- streaming needs the edge proxy up. without it, a machine falls back to a local image file.

## layout

```
index.html        the page: toolbar, screen, machine picker
css/style.css     styles for the window and the picker
edge/worker.js    range proxy: CORS, byte ranges, host allowlist, boot-sector patch
edge/deploy.json  manifest for deploying that Worker
js/distros.js     the machine catalog: names, mirrors, exact sizes
js/main.js        wiring: catalog, boot, fit, fullscreen, paste, restart, relay panel
js/vm.js          v86 controller, lazy image plumbing, boot-sector patch, serial capture
js/wisp.js        Wisp relay list, scanner, libcurl.js transport
vm/libv86.js      v86 runtime (BSD-2-Clause)
vm/v86.wasm       v86 JIT
vm/seabios.bin    BIOS
vm/vgabios.bin    VGA BIOS
vm/libcurl.js     libcurl.js 0.7.5 (LGPL-3.0) for the relay transport
```

## credits

made by Lunamix_ (AstroBunnyStar).

- [v86](https://github.com/copy/v86): x86 emulator and x86-to-wasm JIT, BSD-2-Clause (`vm/LICENSE-v86.txt`)
- [libcurl.js](https://github.com/ading2210/libcurl.js): libcurl in WebAssembly, LGPL-3.0 (`vm/LICENSE-libcurl.txt`), used only by the experimental relay transport
- [WispScope](https://github.com/AstroBunnyStar/wispscope): the relay list and scanning approach

every distribution and its trademarks belong to its own project. windows is (c) Microsoft. nothing here redistributes an image. each one streams from the publisher's own mirror.
