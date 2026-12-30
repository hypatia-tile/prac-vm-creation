# 3. First boot

```console
host$ ./vm/start.sh
```

This terminal is now the VM's console. **To force the VM off, press `Ctrl-a`,
then `x`.** That is like pulling the power plug, so use it only when the VM is
stuck. (If you are inside tmux or screen with `Ctrl-a` as its prefix, press
`Ctrl-a` twice, then `x`.)

## Answer the setup wizard

The boot messages stop at `Press any key to proceed`. Other messages may be
printed over it, so if the screen seems stuck, press Enter.

1. **Timezone:** type yours, such as `Asia/Tokyo`.
2. **Root password:** choose one, then type it again.

At `localhost login:`, enter `root` and that password.

## Update the system

```console
root@vm# apt update
root@vm# apt upgrade
```

## Use the whole disk

The disk is 20 GB, but Debian's partition still has the size of the downloaded
image. Compare `vda` with `vda1`:

```console
root@vm# lsblk
```

Grow the partition first, then the filesystem inside it:

```console
root@vm# apt install cloud-guest-utils
root@vm# growpart /dev/vda 1
root@vm# resize2fs /dev/vda1
root@vm# df -h /
```

`/` should now be about 20 GB.

## Name the VM

```console
root@vm# hostnamectl set-hostname lab
root@vm# echo '127.0.1.1 lab' >> /etc/hosts
```

The second line lets the VM find itself by name. Note the `>>`: a single `>`
would erase the file.

## Create your user

The guides use the name `dev`. If you pick another, use it everywhere below.

```console
root@vm# adduser dev
root@vm# usermod -aG sudo dev
root@vm# id dev
```

`adduser` asks for a password, then for details you can skip with Enter. The
`sudo` group lets `dev` run administrator commands.

## Install the SSH server

```console
root@vm# apt install openssh-server
root@vm# systemctl is-active ssh
```

It should print `active`. Leave the VM running for the next guide.

Next: [Connect with SSH](04-connect-with-ssh.md)
