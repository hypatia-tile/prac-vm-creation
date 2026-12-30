# 1. Check the host

These commands only read information. They change nothing.

## CPU virtualization

```console
host$ lscpu | grep Virtualization
host$ ls -l /dev/kvm
```

The first should say `VT-x` (Intel) or `AMD-V` (AMD). The second should show a
device that you can read and write: here it is `crw-rw-rw-`, so every user can,
and no group membership is needed.

KVM is the kernel feature that runs the guest directly on the CPU. If
`/dev/kvm` is missing, virtualization is usually turned off in the BIOS/UEFI.

## Memory and disk

```console
host$ nproc
host$ free -h
host$ df -h .
```

The guides give the VM 4 CPUs, 4 GB of memory and a disk of up to 20 GB. Look
at the `available` memory column, not `free`: Linux uses spare memory as cache
and gives it back when needed.

## The SSH port

The VM will use port 2222 on the host. No output means it is free:

```console
host$ ss -ltn | grep ':2222 '
```

## Get QEMU

QEMU is the program that acts as the virtual PC. On NixOS, it has to come from
Nix, but it does not have to be installed:

```console
host$ nix shell nixpkgs#qemu
host$ qemu-system-x86_64 --version
```

`nix shell` opens a new shell that has QEMU, and changes nothing in your system
configuration. **Run it again in every new terminal where you use a `qemu`
command.** `exit` leaves it.

Next: [Create the VM](02-create-the-vm.md)
