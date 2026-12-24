# Troubleshooting

Help for the [tutorial](README.md#tutorial), with the same numbers. Look for the message that you see, then try the fix.

"On the server" means in a window that is logged in with `ssh`. "On the laptop" means at its own keyboard. If the dashboard is on its screen, press `Ctrl+Alt+F2` to log in there (on some laptops together with `Fn`). `Ctrl+Alt+F1` goes back.

## 1. Install Debian 13

### The laptop starts with a desktop

The installer marks a desktop by itself, and the mark was not removed. There is nothing on the laptop yet, so install Debian again. This time mark only `SSH server` and `standard system utilities`.

### The address is not `192.168.0.10`

The router gives out the addresses. There are two ways:

- In the settings of the router, reserve `192.168.0.10` for this laptop. Then restart the laptop with `sudo reboot`.
- Or reserve the address that it has now, and use that one wherever my READMEs say `192.168.0.10`.

If there is no address at all, the laptop has no network. The installer only sets up the network card that you choose. Install Debian again and choose the Wi-Fi card.

## 2. Log in from the MacBook

### `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` or `Host key verification failed.`

**Only go on if you installed Debian again.** If you did not, another computer may be using the address of the server.

Every installation makes a new host key. It is like the ID card of the server. The MacBook still knows the old one, so it does not trust the new one. Make it forget the old one with the two `ssh-keygen` lines of [step 2](README.md#2-log-in-from-the-macbook), then log in again.

### `Connection refused`

A computer answers, but no SSH server runs on it. Right after a restart, wait a minute and try again. If it stays like this, `SSH server` was not marked in step 1. On the laptop:

```sh
sudo apt install openssh-server
```

### `Operation timed out`, `Host is down` or `No route to host`

Nobody answers at this address. Check in this order:

1. Is the laptop on, and is the lid open? Before step 3 it sleeps when the lid is closed.
2. Is the MacBook on the home Wi-Fi?
3. Is it still the right address? On the laptop, `hostname -I` shows it.
4. Does it work in the Terminal app, but not in another terminal app? Then macOS does not let that app use the home network. Allow it in System Settings → Privacy & Security → Local Network.

### `Permission denied, please try again.` or `Permission denied (publickey,password).`

The name or the password is wrong. The name is the part before the `@`. It is the account from step 1, not `root`.

### `Permission denied (publickey).`

The server only accepts keys, because step 5 was done on it before. Either the name before the `@` is wrong, or the server does not know this MacBook. Then see [A new MacBook](#a-new-macbook).

### `missing or unsuitable terminal: xterm-ghostty`

A new Debian does not know the terminal app Ghostty, so tmux does not start. On the MacBook, send it the description:

```sh
infocmp -x xterm-ghostty | ssh hyunseop@192.168.0.10 -- tic -x -
```

## Steps 3 to 5

These can come in more than one step.

### `sudo: command not found` or `hyunseop is not in the sudoers file`

Root got a password in step 1, so the installer did not set up `sudo`. This does it now, and asks for the password of root:

```sh
su - -c "apt install -y sudo && usermod -aG sudo hyunseop"
```

Then log out with `exit` and log in again.

### `fatal: destination path ... already exists`

The folder is there from an earlier try. Go into it and get the newest files instead, for example:

```sh
cd ~/backups
git pull
```

Then go on with the next step or line. For step 4 the folder is `~/developer/server-dashboard`, for step 5 `~/developer/home-tunnel`.

### `git@github.com: Permission denied (publickey).`

An address with `git@` only works if GitHub knows the SSH key of this computer. A new server has none there. The `https` address works without a key:

```sh
git clone https://github.com/hyunseop827/home-tunnel.git ~/developer/home-tunnel
```

To `git push` from this computer, make a key with `ssh-keygen` and add `~/.ssh/id_ed25519.pub` on GitHub under Settings → SSH and GPG keys.

### `No such file or directory`

The commands of a repository only work in its own folder. Go there and try again, for example:

```sh
cd ~/developer/home-tunnel
```

If `bin/tunnel-client` or `bin/tunnel-server` is still not there, build it with step 2 of [home-tunnel](https://github.com/hyunseop827/home-tunnel#install).

### `command not found: go` or `go: command not found`

On the MacBook, install Go from [go.dev/dl](https://go.dev/dl/) and open a new window. On the server, step 3 installs it.

## 3. Install my packages and settings

### No `welcome!`, or the laptop still sleeps when the lid is closed

The settings are not there yet. Copy them again and restart:

```sh
cd ~/backups
cp -r home/. ~/
sudo cp -r etc/. /etc/
sudo reboot
```

## 4. Show the dashboard

### The dashboard is not on the screen

This shows why:

```sh
systemctl status dashboard
```

- `Unit dashboard.service could not be found.`: do step 3 of [server-dashboard](https://github.com/hyunseop827/server-dashboard#install).
- `status=203/EXEC`: the program is not built. Do the `go build` line of step 2 in `~/developer/server-dashboard`, then `sudo systemctl restart dashboard`.
- Something else: read its messages with `sudo journalctl -u dashboard -n 20`.

## 5. Open the tunnel

### `Unit tunnel-server.service not found`

This is normal before step 6 of [home-tunnel](https://github.com/hyunseop827/home-tunnel#install). That step makes the service, so just go on.

### `ERROR: No identities found`

`ssh-copy-id` found no SSH key on the MacBook. Make one and press `Enter` at every question:

```sh
ssh-keygen
```

Then run `ssh-copy-id hyunseop@192.168.0.10` again.

### `the address of the Worker is not saved yet`

Step 8 of home-tunnel is not done on this computer. If there is a Worker at Cloudflare from before, do not make a new one. The other computer knows its address:

```sh
cat ~/.config/home-tunnel/worker
```

Save it on this computer with the `-w` line of step 8. If both computers are new, look for `home-tunnel` on the Cloudflare website, under Workers & Pages.

### `no answer from the home server` or `the home server is not there`

On the server, check if `tunnel-server` is running and read its messages:

```sh
systemctl status tunnel-server
sudo journalctl -u tunnel-server -n 20
```

If that looks fine, do [Update](https://github.com/hyunseop827/home-tunnel#update) of home-tunnel. Both programs need the same version, and `tunnel-server` only uses a new one after a restart.

If there is still no answer, the server has another key or another Worker than the MacBook. Do steps 3, 4 and 8 of home-tunnel again, then `sudo systemctl restart tunnel-server`.

## A new MacBook

The server only accepts keys that it knows, so a new MacBook gets `Permission denied (publickey).` The password only works at the keyboard of the laptop.

1. **On the laptop**, log in at its keyboard. If you see the dashboard, press `Ctrl+Alt+F2` first. Then allow the password for `ssh` again:

   ```sh
   sudo rm /etc/ssh/sshd_config.d/00-key-only.conf
   sudo systemctl reload ssh
   ```

2. **On the new MacBook**, make a key and send it to the server. Press `Enter` at every question of `ssh-keygen`. If it asks to overwrite a key, answer `n`, the old one is fine:

   ```sh
   ssh-keygen
   ssh-copy-id hyunseop@192.168.0.10
   ```

3. Log in from the new MacBook. It must not ask for the password of `hyunseop` any more. If it does, do 2 again:

   ```sh
   ssh hyunseop@192.168.0.10
   ```

4. **On the server**, so in the same window, turn the password for `ssh` off again:

   ```sh
   cd ~/developer/home-tunnel
   sudo cp etc/ssh/sshd_config.d/00-key-only.conf /etc/ssh/sshd_config.d/
   sudo sshd -t && sudo systemctl reload ssh
   ```

5. The tunnel has its own key. Do [Update](https://github.com/hyunseop827/home-tunnel#update) of home-tunnel on the server, then [Change the key](https://github.com/hyunseop827/home-tunnel#change-the-key). The server knows the address of the Worker: `cat ~/.config/home-tunnel/worker`. It worked if `bin/tunnel-client` on the new MacBook logs in to the server.

If the old MacBook is lost or sold, delete its line in `~/.ssh/authorized_keys` on the server. The end of the line usually says which computer it is.
