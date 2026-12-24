# home-server-project

**This is the front door of my home server project.** There is no code here, only the big picture. Each part has its own repository, see [Links](#links).

## What is this project?

An old laptop at home is now my server. I want to use it from anywhere like a small cloud of my own: move files, write code and run AI agents on it.

To reach it from outside, I am building my own SSH tunnel over UDP. It should work without opening a port in the router.

## Architecture

![ssh on the MacBook goes through tunnel-client, over UDP to tunnel-server on the home server, and on to sshd](architecture.svg)

Only my Mac can connect, and all packets are encrypted. For now the tunnel only works on the home Wi-Fi. Next, a small Cloudflare Worker will help both sides find each other from outside. More about it: [architecture of home-tunnel](https://github.com/hyunseop827/home-tunnel/blob/main/docs/01-architecture.md).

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

## Links

To set up a new server, follow them in this order.

1. [server-dotfiles](https://github.com/hyunseop827/server-dotfiles): packages and settings of the server (Debian)
2. [server-dashboard](https://github.com/hyunseop827/server-dashboard): shows the state of the server on its own screen (Go)
3. [home-tunnel](https://github.com/hyunseop827/home-tunnel): the SSH tunnel over UDP (Go). **Not finished yet**
