\# Homelab



I have spare PC parts that I've collected throughout the years while helping family and friends upgrade their PCs. PC components are brutally expensive right now, so I'd like to use what I have to learn networking, servers, and AI hands-on. I intend to do this by building and breaking things myself instead of only reading about them.



\*\*Status:\*\* Phase 1, build and test



\## Goals



\- \*\*VLANs, networking, and security:\*\* Split my home network into separate segments (management, servers, trusted devices, IoT, guests, game servers), route and firewall between them with OPNsense, and prove the rules work. Enforce security policies while exposing as little as possible online, learn why each open port is open, and analyze network traffic.

\- \*\*Self-hosting:\*\* Learn the operations side of hosting through game servers, and replace some cloud services with my own files, photos, and other media.

\- \*\*My own cloud and local AI:\*\* Run local language models on the RX 6800 XT and train my own models, to learn the importance of clean data and keeping my own data private and secure.

\- \*\*Virtualization:\*\* Run everything as VMs and containers on Proxmox, with backups I've actually restored from.

\- \*\*Documentation:\*\* The most pivotal skill for me, and especially my future self. I will explain every decision and the situation I made it in, so I can learn from myself and teach others in similar scenarios.



\## What it should run



\- Secure remote access from anywhere: VPN, remote desktop to my PC, and Wake-on-LAN

\- Game servers for friends: Minecraft, Project Zomboid, and 7 Days to Die

\- Self-hosted services: Nextcloud, Immich, Jellyfin, Vaultwarden, and more (this will likely change as I progress)

\- A local AI assistant and a place to train AI models, while keeping my data local



\## Constraints



\- \*\*One PC,\*\* built mostly from parts I already have.

\- \*\*Spend money only when necessary.\*\* It has to make the project function or unblock something, such as a second network card for the router VM, or a managed switch and access point for VLANs.

\- \*\*Learning comes first.\*\* If a step is hard but teaches something valuable, then that's what I'm looking for.



\## The build



I chose the best components in my inventory for this project, and bought only the NVMe and power supply.



| Part | Choice |

| --- | --- |

| CPU | Intel i7-10700F (8 cores / 16 threads, 65W) |

| Motherboard | Gigabyte B560 DS3H AC (ATX) |

| RAM | Corsair 2x16GB DDR4-3200 (32GB) |

| GPU | PowerColor Red Dragon RX 6800 XT 16GB, for local AI and media (GTX 1080 Ti as backup) |

| Storage | Inland 512GB NVMe (Proxmox and VMs), Seagate 3TB HDD (ZFS data pool) |

| Backup disk | Toshiba 500GB HDD, if it passes testing |

| PSU | Corsair RM750e |

| Cooler | Thermaltake Riing Silent 12 |

| Case | Rosewill mid tower (reused) |

| Hypervisor | Proxmox VE |



\## Phases



I don't move on until the current phase passes its test. Details are in the \[roadmap](ROADMAP.md).



| Phase | Focus | Done when | Completed |

| --- | --- | --- | --- |

| 0 | Planning | Parts, budget, and decisions are written down | 12/26/2026 |

| 1 | Build and test | Every part passes its stress test | In progress |

| 2 | Proxmox, storage, and VMs | I can create, break, and roll back a VM | |

| 3 | Backups and core services | I've restored a VM from backup | |

| 4 | Local AI | I can chat with a model running at home | |

| 5 | Router and VLANs | Tests prove the firewall rules work | |

| 6 | Game servers | A friend joins from outside | |

| 7 | Remote access | I can reach my lab from cellular | |

| 8 | Cloud, photos, and media | My phone backs up to my own server | |

| 9 | Monitoring and automation | I can rebuild a service from code | |

