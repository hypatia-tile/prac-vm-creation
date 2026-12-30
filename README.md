# prac-vm-creation

Guides for building a Debian virtual machine by hand on a NixOS desktop, and
customizing it with ordinary Linux tools.

Nix is used for one thing only: providing QEMU on the host. Everything inside
the VM is set up with `apt`, plain config files and your own commands.

| Step | Guide | At the end you have |
|---|---|---|
| 1 | [Check the host](docs/01-check-the-host.md) | proof that this PC can run a fast VM |
| 2 | [Create the VM](docs/02-create-the-vm.md) | a disk image and a start script |
| 3 | [First boot](docs/03-first-boot.md) | a user account, a full-size disk and a hostname |
| 4 | [Connect with SSH](docs/04-connect-with-ssh.md) | a comfortable way to work in the VM |
| 5 | [C development](docs/05-c-development.md) | a compiler, debugger and memory checkers |
| 6 | [Make it your own](docs/06-make-it-your-own.md) | snapshots, extra VMs and further environments |

Prompts show where a command runs: `host$` is the NixOS desktop, `root@vm#` is
root in the VM, and `dev@vm$` is your user in the VM. Do not type the prompt.

All VM files live in `vm/`, which git ignores.
