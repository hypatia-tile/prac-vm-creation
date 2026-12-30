# 6. Make it your own

## Save a snapshot before experimenting

A snapshot lets you try anything and go back. **Shut the VM down first**, then,
inside `nix shell nixpkgs#qemu`:

```console
host$ qemu-img snapshot -c c-ready vm/lab.qcow2
host$ qemu-img snapshot -l vm/lab.qcow2
```

To return to it, also with the VM off:

```console
host$ qemu-img snapshot -a c-ready vm/lab.qcow2
```

**This discards everything done in the VM since the snapshot**, your files
included. Push or copy out your work first. `-d c-ready` deletes the snapshot
itself. Snapshots live inside `lab.qcow2`, so they are not a backup: for that,
copy `vm/lab.qcow2` and `vm/base/` elsewhere while the VM is off.

## Change the hardware

CPUs and memory are `-smp` and `-m` in `vm/start.sh`; edit and restart. For a
bigger disk, do this with the VM off:

```console
host$ qemu-img resize vm/lab.qcow2 +20G
```

Then repeat `growpart` and `resize2fs` from
[guide 3](03-first-boot.md#use-the-whole-disk), with `sudo`.

To open a port, for example for a web server on port 8000 in the VM, add
`,hostfwd=tcp:127.0.0.1:8000-:8000` to the end of the `-nic` line.

## Add another environment

| For | In the VM |
|---|---|
| Python | `sudo apt install python3 python3-venv`, then a `python3 -m venv .venv` per project |
| More C and C++ | `sudo apt install clang cmake ninja-build` |
| Assembly | `sudo apt install nasm` |
| Shell comfort | `sudo apt install tmux zsh ripgrep` |
| Your own settings | edit `~/.bashrc`, `~/.vimrc`, `~/.gitconfig` directly |

To find a package, use `apt search <word>` and `apt show <package>`.

Keep a list of what you install and change. It becomes the recipe for the next
VM, and later a setup script.

## Start a second VM

To keep environments apart, make another disk from the same Debian image:

```console
host$ qemu-img create -f qcow2 -F qcow2 -b base/debian-13-nocloud-amd64.qcow2 vm/web.qcow2 20G
```

Copy `start.sh` to `start-web.sh` and change four things in it: the name, the
disk file, the pid file, and the host port (2223, for example). Then follow
guides 3 and 4 with the new port, and add a second `Host` block to
`vm/ssh_config`.

## Start over

With the VM off, delete `vm/lab.qcow2` and its snapshots go with it. Then create
the disk again as in [guide 2](02-create-the-vm.md#create-your-disk). Delete
`vm/known_hosts` as well, because the new VM has a new identity.
