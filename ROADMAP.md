\# Roadmap



Each phase lists what I'll do, what I expect to learn, and the test that proves it's finished.



\## Phase 0: Planning



\- \*\*Do:\*\* List every part I own, choose the build, and buy only what's missing. Record why I chose each part.

\- \*\*Learn:\*\* Compatibility, power budgets, and making decisions under constraints.

\- \*\*Done when:\*\* The parts list is final, and every purchase has a reason.

\- \*\*Completed:\*\* 12/26/2026



\### What I started with



On December 2, 2026, I listed the spare parts I could build from:



| Part | Options |

| --- | --- |

| CPU | i5-8400, i7-6700K, i7-6700 |

| Motherboard | ASRock Z370M Pro4, ASUS Z170-P, ASRock H270M Pro4 |

| RAM | 2x16GB DDR4-3200, 1x8GB DDR4-2666, 4x2GB at 1600MHz |

| GPU | EVGA GTX 1080 Ti FTW3 (11GB), the only card I had for this build |

| Hard drives | Seagate 3TB, Toshiba 500GB |



\### Why I first chose the i5



I expected an i7 to beat an i5, so I questioned this pick. But "i5" and "i7" only rank chips within the same generation, and the i5-8400 is two generations newer than both i7s.



| | i5-8400 | i7-6700K | i7-6700 |

| --- | --- | --- | --- |

| Generation | 8th (2017) | 6th (2015) | 6th (2015) |

| Cores / threads | 6 / 6 | 4 / 8 | 4 / 8 |

| Rated power | 65W | 91W | 65W |

| PassMark multi-thread (approx.) | 9,200 | 8,950 | 8,000 |

| PassMark single-thread (approx.) | 2,370 | 2,570 | 2,330 |



It was close. The 6700K was about 8% faster per core, which helps game servers. The i5 won because it had six real cores to divide between VMs, a lower power rating than the 6700K for a PC that runs 24/7, and newer built-in graphics. It went with the Z370M Pro4, the only one of the three boards that supports it.



The 1080 Ti would handle local AI. Its limits were 11GB of memory and aging NVIDIA driver support.



\### What I had to buy



Two parts came from Micro Center:



\- \*\*Inland 512GB NVMe:\*\* NVMe prices were high, so I chose Inland to keep the cost down. It holds Proxmox and the VMs. Price: \~$90

\- \*\*Corsair RM750e power supply:\*\* I didn't have a spare I trusted to run 24/7, and Corsair has never failed me. Price: $70



\### The upgrade that changed the plan



In mid-December, I helped a friend upgrade their PC. They had a DDR4 system with an RX 9070, a Gigabyte B560 DS3H AC motherboard, and a 10th-gen i7-10700F. We moved them to a Ryzen 7 9800X3D with DDR5 on an ASUS TUF mobo, and they kept the 9070.



I came away with their old motherboard, CPU, and OLOy 2x8GB DDR4-3200 RAM, plus an RX 6800 XT. Super happy with the CPU upgrade.



\### Why the new parts are better



| | First plan | Final build | What it changes |

| --- | --- | --- | --- |

| CPU | i5-8400, 6 cores / 6 threads | i7-10700F, 8 cores / 16 threads | More VMs and game servers at once |

| Multi-thread (approx.) | 9,200 | 17,000 | About 85% more total CPU power |

| Single-thread (approx.) | 2,370 | 2,900 | About 20% faster per core, which helps game servers |

| Max RAM | 64GB | 128GB | More room to grow |

| Free slots beside the GPU | About 1 | 2 | Room for the router's network cards |

| GPU | GTX 1080 Ti, 11GB | RX 6800 XT, 16GB | Larger AI models and faster training |



\*\*What I gave up:\*\*



\- \*\*Built-in graphics.\*\* The "F" in 10700F means it has none. Once the GPU belongs to the AI VM, I'll manage Proxmox from a browser.

\- \*\*Intel networking.\*\* The onboard port is Realtek, so the router will need Intel network cards.

\- \*\*NVIDIA's CUDA.\*\* Most AI guides assume it. AMD's version, ROCm, will take more troubleshooting.



The i5 and 1080 Ti are now my backups.



\### Issues and changes along the way



| Issue | What I changed |

| --- | --- |

| The first plan used a second PC as the router | Cut it to one PC, with the router as a VM |

| I considered moving my main PC's parts here and upgrading that PC | Dropped it, because it came to about $1,000 with RAM prices this high |

| The 4x2GB RAM kit turned out to be DDR3 | Left it out, because it fits none of my boards |

| Adding the 8GB stick would give 40GB, but mixed RAM can be unstable | Stayed with the matched 32GB kit |

| My friend's 16GB OLOy kit could bring me to 48GB, but the two kits were never tested together | Starting with the Corsair 32GB kit. I'll only add the OLOy if both pass MemTest86 together |

| I wanted a smaller, nicer case | Reused my Rosewill for $0 |

| The manual says the top M.2 slot needs an 11th-gen CPU, but my friend ran a drive there with this one | Still open. I'll check it in the BIOS in Phase 1 |



\### What I learned



\- This is taking longer than I originally thought.

\- A newer i5 can match an older i7, so compare generations and not just names.

\- A plan can be right for the parts I have and still change when better parts show up.

\- Helping a friend upgrade got me better parts than shopping would have at today's prices.

