# homelab

Notes on my home lab. I'm learning IT and wanted somewhere to practice and keep track of what I set up.

## Setup

- Old M1 MacBook Pro running Fedora Server (named `human`)
- Old 2018 Intel MacBook Pro, going to be a Windows server eventually
- My main Mac, which I use to SSH into everything

## Linux server

Installed Fedora Server on the M1 using the Asahi Linux installer. It dual boots with macOS. No desktop, just the command line.

Things I set up:
- user account, Wi-Fi with nmcli, updates with dnf
- hostname set to `human`
- SSH so I can log in from my main Mac with `ssh human`
- set it to stay on with the lid closed so it runs 24/7

First install I skipped creating a user by accident and couldn't log in, so I wiped it and reinstalled.

## AdGuard Home

Installed AdGuard Home on the server. It's a DNS server that blocks ad and tracking domains. Right now just my Mac uses it.

Things I did:
- opened ports 53, 80 and 3000 in the firewall
- reserved the server's IP in my router so it doesn't change
- tested it with `dig` (normal sites resolve, ad domains come back 0.0.0.0)

Issues I ran into:
- port 53 was already being used by systemd-resolved, so I set AdGuard to only listen on the server's network interface
- the setup wizard didn't finish the first time, found that out from the logs (`journalctl`)
- the Wi-Fi card was using a randomized MAC address, so I set it to keep the same one for the IP reservation

It doesn't block ads on stuff like Prime Video since those come from the same servers as the video.

## Commands I use a lot

- `ssh human` - connect to the server
- `systemctl status` - check if a service is running
- `journalctl -u` - check a service's logs
- `ss -tulpn` - see what's using which ports
- `ip a` - see IP addresses
- `dig` - test DNS

## To do

- SSH keys
- Tailscale
- Windows Server + Active Directory on the Intel Mac
- CompTIA A+

