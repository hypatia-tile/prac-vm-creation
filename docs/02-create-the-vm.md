# 2. Create the VM

A VM is a disk image plus a command that starts QEMU with it. You make both
here. Run everything from the root of this repository, inside
`nix shell nixpkgs#qemu`.

## Download Debian

We use Debian because it is stable, well documented, and has a large choice of
ordinary packages through `apt`. Any x86-64 distribution would work.

Debian publishes disk images with the system already installed, so we can skip
the installer. Most of them are configured from outside at first boot by a tool
called cloud-init. The `nocloud` image has no cloud-init: you log in at the
console and set it up by hand, so you see every step.

The address below comes from Debian's [download page](https://www.debian.org/distrib/):
under "Use a Debian cloud image", it is the 64-bit AMD/Intel qcow2 link for "a
local QEMU virtual machine". The
[image index](https://cloud.debian.org/images/cloud/) describes each kind of
image, and the [`trixie/latest` directory](https://cloud.debian.org/images/cloud/trixie/latest/)
holds the files, including the checksums. `trixie` is the name of Debian 13.

```console
host$ mkdir -p vm/base
host$ cd vm/base
host$ curl -fLO https://cloud.debian.org/images/cloud/trixie/latest/debian-13-nocloud-amd64.qcow2
host$ curl -fLO https://cloud.debian.org/images/cloud/trixie/latest/SHA512SUMS
host$ sha512sum --ignore-missing -c SHA512SUMS
host$ cd ../..
```

The check must end in `OK`. If not, delete the image and download it again.

The checksum shows that the download is complete and undamaged. It does not
prove who made the image, because both files come from the same server. For that
we rely on HTTPS and on Debian's server.

## Create your disk

```console
host$ qemu-img create -f qcow2 -F qcow2 -b base/debian-13-nocloud-amd64.qcow2 vm/lab.qcow2 20G
host$ qemu-img info vm/lab.qcow2
```

The output shows a `virtual size` of 20 GiB, which the VM will see, and a `disk
size` of about 200 KiB, which it uses on your PC.

It is so small because `lab.qcow2` is an *overlay*: it stores only what differs
from the downloaded image, its *backing file*. When the VM reads something it
has never changed, QEMU takes it from the backing file. When the VM writes, the
new data goes into the overlay.

We could copy the image instead, which is simpler. With an overlay, though, the
original stays untouched, so you can start over in a second, and several VMs can
share one download. `qcow2` is the QEMU disk format that supports this, and
snapshots too. A `raw` image supports neither.

**Never change, move or delete the file in `vm/base` while a VM uses it.** Your
disk is unreadable without it.

## Write the start script

Create `vm/start.sh` in your editor:

```sh
#!/bin/sh
# Start the VM. With no argument the console is this terminal;
# with "-b" the VM runs in the background and you reach it over SSH.
set -eu
cd "$(dirname "$0")"

if [ "${1:-}" = "-b" ]; then
    display="-display none -daemonize"
else
    display="-nographic"
fi

# $display is unquoted on purpose: it holds several arguments.
exec qemu-system-x86_64 \
    -name lab \
    -enable-kvm -cpu host -smp 4 -m 4G \
    -drive file=lab.qcow2,if=virtio,format=qcow2 \
    -nic user,model=virtio-net-pci,hostfwd=tcp:127.0.0.1:2222-:22 \
    -pidfile lab.pid \
    $display
```

```console
host$ chmod +x vm/start.sh
```

QEMU has no settings file of its own: this command *is* the definition of your
VM. What the options mean:

| Option | Meaning |
|---|---|
| `-enable-kvm -cpu host` | run on the real CPU, with all its features |
| `-smp 4 -m 4G` | 4 CPUs and 4 GB of memory |
| `-drive …,if=virtio` | your disk, through the fast `virtio` driver |
| `-nic user,…` | internet access through the host, with no host network setup |
| `hostfwd=tcp:127.0.0.1:2222-:22` | port 2222 on the host leads to SSH in the VM; `127.0.0.1` keeps other machines out |

### How the network works

With `-nic user`, QEMU acts as a small private router for the VM. The VM gets
the address `10.0.2.15`, and when it opens a connection, QEMU opens it on the
host on its behalf, like any ordinary program. That is why it needs neither
administrator rights nor changes to NixOS.

The price is that nothing can reach the VM from outside unless you forward a
port, which is what `hostfwd` does for SSH. `ping` to the internet may not work
either, even when everything else does. The alternative, a *bridge*, gives the
VM its own address on your network, but needs a system configuration change. We
do not need that here.

Next: [First boot](03-first-boot.md)
