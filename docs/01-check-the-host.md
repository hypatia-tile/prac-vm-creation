# 1. Check the host

These commands only read information. They change nothing.

## How it works

QEMU can run a guest in two ways. As an **emulator**, it translates the guest's
instructions into ones the host can run (this part is called TCG). That works
even for a different kind of CPU, such as ARM on an Intel PC, but it is slow. As
a **virtualizer**, it lets the real CPU run the guest's instructions directly.
That is fast, but the guest must be built for the same kind of CPU.

We use it as a virtualizer: the PC and the Debian guest are both x86-64, so
there is nothing to translate. Three parts share the work:

| Part | Its job |
|---|---|
| CPU (VT-x or AMD-V) | runs guest code directly, and stops when the guest does something the host must handle |
| KVM, in the Linux kernel | controls that CPU feature, and offers it to programs as `/dev/kvm` |
| QEMU, an ordinary program | provides the rest of the PC: memory, disk, network card, console |

So QEMU still plays the *devices* in software. For the disk and network we use
`virtio` devices, which were designed for VMs and are cheaper to imitate than
real hardware.

**Why QEMU directly?** libvirt and virt-manager are convenient, but they run
QEMU for you and hide the command, and on NixOS they need a system
configuration change. VirtualBox needs its own kernel module, while KVM is
already part of Linux. A container would be lighter, but it shares the host's
kernel, so it is not a separate machine that you can boot and reconfigure
freely.

The checks below look at these parts one by one.

## CPU virtualization

```console
host$ lscpu | grep Virtualization
host$ ls -l /dev/kvm
```

The first should say `VT-x` (Intel) or `AMD-V` (AMD). The second should show a
device that you can read and write: here it is `crw-rw-rw-`, so every user can,
and no group membership is needed.

If `/dev/kvm` is missing, virtualization is usually turned off in the BIOS/UEFI.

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

## See the two modes

```console
host$ qemu-system-x86_64 -accel help
```

The list includes `tcg`, the emulator, and `kvm`. QEMU uses `tcg` unless told
otherwise, which is why our start script says `-enable-kvm`. On the PC where
this guide was tested, the finished VM reached its login prompt in 11 seconds
with KVM and in 26 with TCG, in one run of each.

Next: [Create the VM](02-create-the-vm.md)
