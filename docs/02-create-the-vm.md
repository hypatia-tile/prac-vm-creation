# 2. Create the VM

A VM is a disk image plus a command that starts QEMU with it. You make both
here. Run everything from the root of this repository, inside
`nix shell nixpkgs#qemu`.

## Download Debian

Debian publishes ready-made disk images. The `nocloud` one is meant to be set
up by hand at the console, which is what we want.

```console
host$ mkdir -p vm/base
host$ cd vm/base
host$ curl -fLO https://cloud.debian.org/images/cloud/trixie/latest/debian-13-nocloud-amd64.qcow2
host$ curl -fLO https://cloud.debian.org/images/cloud/trixie/latest/SHA512SUMS
host$ sha512sum --ignore-missing -c SHA512SUMS
host$ cd ../..
```

The check must end in `OK`. If not, delete the image and download it again.

## Create your disk

```console
host$ qemu-img create -f qcow2 -F qcow2 -b base/debian-13-nocloud-amd64.qcow2 vm/lab.qcow2 20G
host$ qemu-img info vm/lab.qcow2
```

`lab.qcow2` stores only what differs from the downloaded image, its *backing
file*. It starts tiny and grows as you write, up to 20 GB.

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

What the options mean:

| Option | Meaning |
|---|---|
| `-enable-kvm -cpu host` | run on the real CPU, with all its features |
| `-smp 4 -m 4G` | 4 CPUs and 4 GB of memory |
| `-drive …,if=virtio` | your disk, through the fast `virtio` driver |
| `-nic user,…` | internet access through the host, with no host network setup |
| `hostfwd=tcp:127.0.0.1:2222-:22` | port 2222 on the host leads to SSH in the VM; `127.0.0.1` keeps other machines out |

Next: [First boot](03-first-boot.md)
