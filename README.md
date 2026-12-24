# home-server-project

**This is the front door of my home server project.** There is no code here, only the big picture and a [tutorial](#tutorial) for the whole server. Each part has its own repository, and its README is the tutorial for that part.

## What is this project?

An old laptop at home is now my server. I want to use it from anywhere like a small cloud of my own: move files, write code and run AI agents on it.

To reach it from outside, I am building my own SSH tunnel over UDP. It should work without opening a port in the router.

## Architecture

![The home server from the bottom up: Debian 13, then server-dotfiles, then server-dashboard and home-tunnel. The MacBook reaches it with ssh at home, and from outside with home-tunnel, which is not finished yet](server.svg)

The numbers are the steps of the [tutorial](#tutorial), from the bottom up. The colored boxes are my own repositories. This is the tunnel (5) in detail:

![ssh on the MacBook goes through tunnel-client, over UDP to tunnel-server on the home server, and on to sshd](architecture.svg)

Only my MacBook can connect, and all packets are encrypted. Both sides meet at a small Cloudflare Worker and then look for a direct way. If there is none, the Worker passes on the data. At home it works, from outside it is not finished yet. More about it: [architecture of home-tunnel](https://github.com/hyunseop827/home-tunnel/blob/main/docs/01-architecture.md).

## Why?

I was bored, and I thought that with Claude, or any sort of AI, I could make my idea real. Without AI it would have taken a lot of time and energy.

## Environment

| Part | What I use |
|---|---|
| Server | TFX245S laptop, Intel i5-10210U, 16 GB memory, 477 GB SSD |
| System | Debian 13 (trixie), no desktop |
| Network | Home Wi-Fi |
| Client | MacBook |
| Language | Go |

## Tutorial

These steps turn an empty laptop into the server. Do them in this order. If a step does not work, look for its number in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

If the server already runs and only the MacBook is new, follow [A new MacBook](TROUBLESHOOTING.md#a-new-macbook) instead.

### 1. Install Debian 13

**On the MacBook.** Download the `amd64` netinst image from the [Debian website](https://www.debian.org/releases/trixie/debian-installer/) and write it to a USB stick, for example with [balenaEtcher](https://balena.io/etcher). This deletes everything on the stick.

**On the laptop.** Plug in the stick, turn the laptop on and press the key for the boot menu (often `F12`, `F11` or `F8`). Choose the stick and give these answers:

| Question | Answer |
|---|---|
| Language | English |
| Country | The country where the server is. It sets the clock. If the country is not in the list, choose `other` |
| Network | The Wi-Fi card (its name starts with `wl`), then the name and the password of the home Wi-Fi |
| Host name | `debianserver` |
| Root password | Leave it empty, so that `sudo` works |
| User name | `hyunseop`, because the other repositories use this name. Then choose a password for it |
| Disk | `Guided - use entire disk`, the SSD, `All files in one partition`, and at the end `Yes`. **This deletes everything on the laptop** |
| Software | Mark only `SSH server` and `standard system utilities`. The space bar removes the other marks |

For the rest, the suggested answers are fine. After the restart, log in at the laptop and look up its address:

```sh
hostname -I
```

It has to show `192.168.0.10`, because all my READMEs use this address. If it does not, see [The address is not 192.168.0.10](TROUBLESHOOTING.md#the-address-is-not-192168010). Reserve it for the laptop in the settings of the router, so that it stays the same.

**Keep the lid open until step 3 is done.** Before that, the laptop goes to sleep when you close it.

### 2. Log in from the MacBook

**On the MacBook**, on the home Wi-Fi.

Only if you installed Debian **again**: the MacBook still knows the old server and refuses the new one. Make it forget the old one first. `home-server` is its name in the tunnel, and `not found` is fine:

```sh
ssh-keygen -R 192.168.0.10
ssh-keygen -R home-server
```

Then log in. Answer `yes` and type the password of `hyunseop`:

```sh
ssh hyunseop@192.168.0.10
```

It worked if the line starts with `hyunseop@debianserver`. From now on, "on the server" means in a window that is logged in like this.

### 3. Install my packages and settings

**On the server.** Follow [server-dotfiles](https://github.com/hyunseop827/server-dotfiles#on-a-new-server). It installs Git, Go, tmux and more, and it keeps the server awake when the lid is closed. Claude Code is not in it, [this is how to install it](https://code.claude.com/docs/en/setup).

At the end, restart with `sudo reboot`. This ends the login, so wait a minute and log in again. It worked if you see `welcome!`.

### 4. Show the dashboard

**On the server.** Follow [server-dashboard](https://github.com/hyunseop827/server-dashboard#install). It shows the state of the server.

It worked if you see it on the screen of the laptop.

### 5. Open the tunnel

**On both computers**, so open a second window on the MacBook. Follow [home-tunnel](https://github.com/hyunseop827/home-tunnel#install). There, "the client" is the MacBook. **From outside it is not finished yet.**

If there is a Worker at Cloudflare from before, do not make a new one in step 8 there. Only [save its address](TROUBLESHOOTING.md#the-address-of-the-worker-is-not-saved-yet).

It worked if `bin/tunnel-client` on the MacBook logs in to the server.
