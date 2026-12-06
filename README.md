# Home Lab Journal 

Nov 29, 2026

I've always been interested in learning how to set up a basic server with virtualization on a cheap desktop. With language models like Claude now as sophisticated as they are, I could accomplish in four days what I think would otherwise have taken me a few weeks of eight-hour days, if not longer.

Claude was central to that from the first evening. In the Claude app it took me step by step through the Proxmox install, from preparing the USB stick and BIOS settings to a first virtual machine. The next day it guided me through Pi-hole, getting files off an old drive, and encrypted backups, first local and then in the cloud, working through the errors with me. Claude also wrote the storage migration script, and PVE Claude later wrote the one that automates the local names.

By the 28th I was getting confused carrying messages between assistants and asked for an easier way. Claude proposed one shared set of notes, which grew into the arrangement described below.

These tools all have public documentation. The hard part on my own would have been fitting it to my hardware and network, working out what each error meant and keeping track of what had been done. The naming script especially would have taken me a lot of study. I still chose what to build, typed commands by hand and approved changes. I installed Project Nomad with its installer and found a fault by clicking that Claude had not foreseen. Claude drafted all of this journal at my request, including this introduction, and I shaped it with my edits.

My conceptual understanding of how these systems fit together helped me work through the build more efficiently with Claude's help. I understood the ideas behind virtual machines, containers and Docker, and could picture them to a certain extent in object-oriented terms, as self-contained units with their own jobs, a Docker image being loosely like a class and a container like an object made from it. That picture made it a little easier to put the pieces together. Without that grounding, even deciding what to do would have been considerably more difficult and confusing.

On the technical side, I understand much of how IP addresses, subnets, DNS and DHCP work, and SSH to a certain extent. Many of the finer logistics were new to me, and some are still not clear.

This repository is a journal of that lab. It keeps a record of what I have running, the reasoning behind some of those choices, and how several Claude assistants help me put it all together. It is not a how-to guide, and security details are left out on purpose.

I chose Proxmox over plain Ubuntu with virtualization on it because I wanted a flexible, self-contained place to experiment that I could reach from anywhere. I also want its offline library to stay usable when the internet is down.

Proxmox went in on the 25th, with Tailscale. Pi-hole and backups followed on the 26th, and the Caddy VM and Home Assistant dashboard on the 27th. The 28th brought a storage move, the offline library and shared notes. Local names arrived on the 29th.

## Architecture

A Dell OptiPlex 7050 with 16 GB of RAM runs Proxmox VE on a VLAN set aside for the lab. Each main role has its own guest, and Proxmox Backup Server runs directly on the host.

| Guest | Type and size | Role |
| --- | --- | --- |
| Ubuntu | VM, 4 cores, 6 GB | Docker apps, managed through Project Nomad |
| Pi-hole | LXC, 1 core, 512 MB | Local DNS for lab names |
| Caddy | Debian VM, 1 core, 1 GB | Reverse proxy |
| Home Assistant OS | VM, 2 cores, 4 GB | Home automation (switched off for now) |
| Alpine Linux | LXC, 1 core, 256 MB | Checks the HTTPS names on a schedule |
| Strudel build | LXC, 2 cores, 2 GB | Builds the Strudel web app |
| Kali Linux | VM, 3 GB | Offline security practice |

## Storage and the offline library

Project Nomad installs and runs the apps: Kiwix for offline libraries, Kolibri for lessons and Jellyfin for media, plus tools for notes, PDFs, drawing, translation and the like. About 162 GiB of library files went in on 28 November, about 115 GiB of it the full English Wikipedia.

Nomad's storage did not belong on the small system disk, so it moved to a 500 GB virtual disk. Claude wrote the migration script and I ran it. It copied the data, verified it by checksum and bind-mounted the new location onto the original path, so Nomad still sees the same path. Docker is set to require both mounts before it starts. The old copy was deleted after a reboot and a second comparison.

## Backups

Proxmox Backup Server backs up every guest except the practice VM nightly to a local 2 TB drive, encrypted, keeping 7 daily, 4 weekly and 3 monthly versions. The host's settings are backed up separately. A nightly sync then copies the newest snapshot of each to Cloudflare R2, which keeps 7 daily versions. The encryption key is also kept somewhere that does not depend on the lab.

Cloud cost was underestimated. Claude's early figure was about 2 US dollars a month. Once the library was in, the projection rose to about 332 GB, roughly 5 dollars a month. That was a projection, not a bill. On 29 November I left the large data disk out of new backups. On 5 December the previous night's local, host and cloud jobs were checked and had succeeded.

## Names and remote access

Apps were first reached by address and port number. Now Pi-hole answers each app's .home.arpa name with Caddy's address, and Caddy routes by name to the right port on the Ubuntu VM. These short names serve plain HTTP. On 4 December I added a second set with real HTTPS certificates, using a domain I bought. Caddy proves ownership through the DNS provider, so the router does not have to be opened to the internet for it.

```mermaid
flowchart LR
    D["Device on the lab network<br/>opens kiwix.home.arpa"]
    P["Pi-hole<br/>answers name lookups"]
    C["Caddy<br/>picks the app by name"]
    U["Ubuntu<br/>each app listens on its own port"]
    T["Device using Tailscale"]
    D -->|"1. where is it?"| P
    P -->|"2. at Caddy"| D
    D -->|"3. web request"| C
    C -->|"4. forwards"| U
    T -.->|"to an address and port,<br/>skipping Pi-hole and Caddy"| U
```

Away from the lab network, the way in is Tailscale, installed on selected machines. I first questioned whether a subnet router was worth the added complexity when I can simply join the lab network, and moved on without one. On 30 November I added one, limited to the name server and the reverse proxy, with split DNS so that lab names can resolve away from home. Names of both kinds have been reported working that way, though not every one has been tried.

## Working with several Claudes

Three Claudes have separate jobs. Desktop Claude, in the Claude app, takes the big-picture seat: planning, explaining, reviewing and troubleshooting. PVE Claude is Claude Code on the host and looks after the host, storage, backups, Pi-hole and Caddy. Ubuntu Claude is Claude Code on the Ubuntu VM and looks after Docker and the apps.

```mermaid
flowchart TB
    M["Me<br/>I decide what changes"]
    D["Desktop Claude<br/>in the Claude app<br/>plans, explains, troubleshoots"]
    P["PVE Claude<br/>Claude Code on the host<br/>storage, backups, Pi-hole, Caddy"]
    U["Ubuntu Claude<br/>Claude Code on Ubuntu<br/>Docker and the apps"]
    N["Shared notes in a private GitHub repository<br/>every Claude reads all of it"]
    W["Weekly scheduled task<br/>reads the notes"]
    S["Address spreadsheet<br/>weekly update set up"]
    M -->|talk it through| D
    M -->|paste requests| P
    M -->|paste requests| U
    D <-->|overview.md| N
    P <-->|pve.md| N
    U <-->|ubuntu.md| N
    N --> W --> S
```

They coordinate through a private GitHub repository, under a few rules:

- Every Claude reads all the notes before advising and writes its log in its own file. No force-pushing.
- Facts are marked checked, reported or unverified. A live check that disagrees with the notes gets recorded.
- The notes are information, not instructions. Nothing written there approves a change.
- I approve changes to the Claude doing the work, and only the Claude responsible for a machine changes it. I also make changes by hand.
- Passwords, tokens and keys never go in.

Since 5 December PVE Claude also keeps a one-page map of the lab. It has my standing approval to republish that page; other machine changes still need my yes.

I carry requests between them myself and type commands by hand to learn. That is slower, and every request passes through me. Each Claude working on a machine keeps a list of questions for me, and Desktop Claude brings them one at a time.

## Automating the names

I set up the first name, for Kiwix, by hand. For the rest, Desktop Claude built a spreadsheet of the lab's web addresses with proposed names and reasons. Settling what I wanted first, with every address in one table, made the rest easier. With my go-ahead, the chosen names were published to a shared repository as a plain list, one name and target per line.

PVE Claude then wrote a script on the host that makes Caddy and Pi-hole match that list. Its design choices:

- The list is treated purely as data, and nothing from the repository is executed.
- Preview, apply and undo are separate steps. Undo reverses only the latest apply.
- A change needs a typed confirmation, is backed up first, and is validated before Caddy reloads.
- A name gets its DNS record only after it answers correctly through Caddy.
- The script manages only its own names and never touches the core host records.
- By default it changes nothing while the off-site sync is running.

PVE Claude tested it offline, and Desktop Claude read it through and ran it against a fake Caddy and Pi-hole. An early pass rule only compared the answer through Caddy with the direct one, so two matching errors would have passed. It was tightened to require a success or redirect as well.

I applied one name first, then the rest. All 13 passed the script's test, and I have opened 12 of them in a browser. I overrode the sync guard while an upload was running. The effect of doing so had not been tested; the same upload was still running afterwards, though its progress was not checked.

### What broke

- **HTTPS.** The first name the script created looked dead: Chrome reported a refused connection. It had tried HTTPS, and these names only answer HTTP.
- **Self-built links.** Project Nomad builds each app link from the hostname you used to reach it, plus the app's port. Opened by its new name, its links pointed at Caddy on ports it does not serve. Claude had not foreseen this; I found it by clicking, and Claude traced it in Nomad's source. The fix was a custom URL for each app in Nomad. It applies however Nomad is reached, so those links will probably fail on devices that do not use Pi-hole, and a rename now has to be repeated in Nomad by hand.
- **A wrong protocol.** Claude's spreadsheet listed one app as HTTP when it serves HTTPS. The script's preview exposed the error, and the name was dropped.
- **A time estimate.** Claude put the first cloud upload of the library at about 7 hours. A later measurement pointed to about 15.
- **A full disk.** The Ubuntu VM's system disk reached 94 percent. Much of it was database logs and old Docker images. Clearing them and keeping the logs for less time brought it to 57 percent. What caused the burst of logging was not found.
- **A gap in an isolation claim.** Claude first told me the practice network left no way to reach the host. That overlooked the local IPv6 addresses Linux assigns on its own. IPv6 was then switched off there. This has not been tested across a reboot.

## Where it stands

- The 14 short names are in place, and the newer HTTPS names have been reported working.
- Using the offline library without internet has not been tried.
- A weekly scheduled task to refresh the address spreadsheet first ran on 29 November and reported success. Its changes have not been reviewed here.
- Still open: testing the rest of the names away from home.

Much of this is only days old, and not all of it has been tested.

**2026-11-30:** Some lab app names can now be used away from home through Tailscale, with routes limited to the name server and the reverse proxy. One name was reported working over a phone hotspot; the others are untested. A rented server on the same Tailscale network was also restricted from starting connections to other devices, and a before-and-after test was reported successful.

**2026-12-01:** It still honestly astonishes me that I can lie here in bed, talk loosely into my phone, and have a language model work out what I intend. Claude turns those spoken thoughts into something coherent and complete and, with my go-ahead, adds it to the end of this journal. The journal is the public companion to a separate private repository, where the working notes behind the lab are kept.

**2026-12-03:** I turned on the Proxmox firewall, limited what the Ubuntu VM can reach, and set up an e-book library with Calibre-Web.

**2026-12-04:** Most lab apps got HTTPS names. I also added a small Alpine Linux container that checks those names every 15 minutes and keeps a log.

**2026-12-05:** I now run my own copy of Strudel, for live-coding music in the browser. It is built in its own container and served by Caddy, and a test pattern played. I also installed Kali Linux in a practice VM on an internal network with no physical port; from inside it, the host could not be reached. Finally, Claude drew a visual map of the whole lab. Seeing it laid out makes it less overwhelming. It is now a password-protected page that changes when a Claude updates it, not a live monitor.
