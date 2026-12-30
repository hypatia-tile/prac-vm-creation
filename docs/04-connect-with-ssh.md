# 4. Connect with SSH

The console is awkward for daily work: it does not follow your window size, and
there is only one. SSH gives you as many terminals as you like. With the VM
running, open a **second terminal** on the host at the root of this repository.

## Make a key for this VM

```console
host$ ssh-keygen -t ed25519 -C lab-vm -f vm/id_lab
host$ ssh-copy-id -i vm/id_lab.pub -p 2222 -o UserKnownHostsFile=vm/known_hosts dev@127.0.0.1
```

A passphrase is optional. The second command asks you to confirm the VM's
identity (`yes`), then asks for `dev`'s password. It is the last time SSH does.

## Give the connection a name

The settings go in `vm/` rather than `~/.ssh/config`, so your host stays as it
is. This command fills in the full paths for you:

```console
host$ cat > vm/ssh_config <<EOF
Host lab
    HostName 127.0.0.1
    Port 2222
    User dev
    IdentityFile "$PWD/vm/id_lab"
    IdentitiesOnly yes
    UserKnownHostsFile "$PWD/vm/known_hosts"
EOF
host$ ssh -F vm/ssh_config lab
```

You should see `dev@lab:~$`. Check that administrator access works too:

```console
dev@vm$ sudo whoami
```

It should print `root`.

## Copy files

```console
host$ scp -F vm/ssh_config notes.txt lab:
host$ scp -F vm/ssh_config lab:notes.txt .
```

## Stop and start

Always shut down from inside, so that nothing is lost:

```console
dev@vm$ sudo systemctl poweroff
```

From now on you can run the VM in the background. Give it a few seconds to boot
before connecting:

```console
host$ ./vm/start.sh -b
host$ ssh -F vm/ssh_config lab
```

## If it does not connect

- `Connection refused`: the VM is not running.
- The connection hangs or is reset: it is still booting, or the SSH server is
  not running. Start the VM without `-b` and check `systemctl status ssh`.
- `Failed to get "write" lock` from `start.sh`: the VM is already running.

Next: [C development](05-c-development.md)
