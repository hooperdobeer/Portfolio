## Self-Hosted Home Server 
tags: #linux #proxmox #docker #networking

## Problem

I wanted to learn server administration hands-on and run my own services (DNS, monitoring, home automation) instead of depending on cloud subscriptions.

## What I did

- Installed **Proxmox** on a mini PC and split services into separate VMs and containers
- Set up **Pi-hole** as network-wide DNS with ad blocking, handed out to every device through DHCP
- Ran a **Debian Docker VM** for application stacks, with config folders organized under one directory
- Added **Nginx Proxy Manager** so services have readable local names instead of IP addresses
- Used **Uptime Kuma** for service monitoring
- Configured **Tailscale** as a subnet router so I can reach the network securely from outside
- Troubleshot a DNS loop caused by router settings overriding Pi-hole's own upstream queries

## Tools

Proxmox · Debian · Docker · Pi-hole · Nginx Proxy Manager · Tailscale · Uptime Kuma

## Result

A stable home server running [N] services 24/7. Skills I practiced here — virtualization, DNS, networking, troubleshooting — transfer directly to IT support and systems administration work.

<!-- Add a screenshot of your Proxmox or Uptime Kuma dashboard. Blur IP addresses first. -->