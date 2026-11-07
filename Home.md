# StorageForge documentation

StorageForge maps, plans and changes the storage on a fleet of Linux machines from one place. It indexes every host over SSH with no agent, shows what it found as an editable topology and graph, checks every plan against that index, and turns plans into scripts that report before they change anything. Run those scripts yourself, or deploy them through a signed runner on each host.

![Topology view](images/topology.jpg)

> **No promises.** It will probably work, but it runs root commands on your machines and devices, comes with no warranty of any kind, and nobody who wrote it is liable if it breaks something. Keep tested backups and a way in that doesn't depend on it, and try it on something disposable first. The full version is at the top of the [project README](https://github.com/Cy3brnetics/StorageForge/blob/main/README.md).

The code lives in [`storageforge-indexer/`](https://github.com/Cy3brnetics/StorageForge/blob/main/storageforge-indexer). Its [README](https://github.com/Cy3brnetics/StorageForge/blob/main/storageforge-indexer/README.md) is the short version; these pages are the full one.

## Start here

| Page | What it covers |
| :--- | :--- |
| [Getting started](Getting-started) | Install with Docker or pip, create an account, add a key, scan your first host, run the demo |
| [Concepts](Concepts) | How the parts fit together, and the rules every feature follows |

## Every feature

The [feature guide](Feature-guide) catalogues every feature, with how it works and screenshots from the KVM lab.

## Using it

| Page | What it covers |
| :--- | :--- |
| [Web UI](Web-UI) | Topology, Graph and Tasks views, the side panels, context menus |
| [Planner](Planner) | The design tool at `/planner`: devices, mounts, links, RAID, protection, export |
| [Scanning and search](Scanning-and-search) | What a scan reads, guardrails, incremental sync, read-only access, git and Docker discovery, search patterns |
| [Plans and scripts](Plans-and-scripts) | Staged changes, data moves, NFS/SMB shares and block-built storage tasks, and the scripts they produce |
| [Deployments](Deployments) | Deploy access, the signed runner, deployed jobs, alerts and drift |
| [Remote nodes](Remote-nodes) | Hosts behind NAT that dial in through a locked-down tunnel |
| [Proxmox, TrueNAS and XCP-ng](Proxmox-TrueNAS-and-XCP-ng) | Connecting to these platforms, and what StorageForge can do on each |

## Running it

| Page | What it covers |
| :--- | :--- |
| [Security](Security) | Key vault, audit log, accounts and sessions, host identity, container hardening |
| [Operations](Operations) | Configuration, backups, certificates, retention, logs, upgrades, dependency updates |
| [Disaster recovery](Disaster-recovery) | What to keep elsewhere, and rebuilding on a new machine |
| [Target hosts](Target-hosts) | What a scanned or changed machine needs, and SSH for sending snapshots |
| [Network devices](Network-devices) | Routers, switches and firewalls, the one network language, changes with a rollback on the device, the opt-in scanner, the management planner |
| [Infrastructure map](Infrastructure-map) | Networks, firewalls, listeners, containers and VMs across hosts, who can reach what, and planning from it |
| [KVM lab](KVM-lab) | The disposable test VMs, the test tiers and the distributions they cover |
| [Troubleshooting](Troubleshooting) | Common messages, what causes them and what to do |
| [CLI reference](CLI-reference) | Every `storageforge-index` command |
| [API reference](API-reference) | Every HTTP route |
| [Database](Database) | Schema, migrations, how queries use the indexes |

## Records

| Page | What it covers |
| :--- | :--- |
| [UI audit, 2026-11-04](UI-audit-2026-11-04) | How the screens are organised and behave, the planner against what the platform has learned since it was written, and 41 findings with evidence |
| [Test audit, 2026-11-03](Test-audit-2026-11-03) | What the test suites covered, the lab tier and feature map added, and the bugs they found |
| [Ransomware defense audit, 2026-11-02](Ransomware-defense-audit-2026-11-02) | The first implementation of the roadmap, what was wrong with it, and what was found while replacing it |
| [Feature audit, 2026-11-01](Feature-audit-2026-11-01) | Code compared with the docs and exercised in the lab, and what disagreed |
| [Code audit, 2026-11-01](Code-audit-2026-11-01-bugs) | Bugs found by reading the code, and what was checked and found fine |
| [Consistency audit, 2026-10-29](Consistency-audit-2026-10-29) | Places where the code, the README and the rules in [Concepts](Concepts) disagree, found while writing these pages |
| [Deployments design](https://github.com/Cy3brnetics/StorageForge/blob/main/deployments-design.md) | The original design for deploys (2026-10-27) |
| [Competitive landscape](StorageForge-Competitive-Landscape-Similar-Software) | Similar tools across the industry, historical precedents (EPICSHELTER), and feature matrix |
| [Security audit, 2026-10-28](https://github.com/Cy3brnetics/StorageForge/blob/main/security-audit-2026-10-28.md) | Findings and fixes |
| [Security parameters](https://github.com/Cy3brnetics/StorageForge/blob/main/security-parm.md) | The threat model and hardening checklist, from 2026-10-26 |
| [Roadmap](https://github.com/Cy3brnetics/StorageForge/blob/main/notebook/Roadmap.md) | The order the findings were worked in, up to 2026-11-01. The release plan is the roadmap below |
| [Roadmap](https://github.com/Cy3brnetics/StorageForge/blob/main/roadmap.md) | The final roadmap before release 0.4.0, and what comes after it. Finished and superseded roadmaps are in [the archive](https://github.com/Cy3brnetics/StorageForge/blob/main/archive/roadmaps) |
| [UI and UX roadmap](https://github.com/Cy3brnetics/StorageForge/blob/main/archive/roadmaps/ui-ux-roadmap.md) | The detail behind the roadmap's UI and UX items: how the screens should change, in order, and how the planner grows to match the platform |

These pages are also published as the project wiki, on Forgejo and on GitHub. Edit them here, then build and push each one: each build replaces that wiki, and a link that leads nowhere stops it. Links to files outside `docs/` take the address form of the host given in `--repo-url`.

```bash
python3 docs/build-wiki.py --push                                    # the Forgejo wiki
python3 docs/build-wiki.py --push --remote git@github.com:Cy3brnetics/StorageForge.wiki.git \
    --repo-url https://github.com/Cy3brnetics/StorageForge          # the GitHub wiki
```

GitHub makes a repository's wiki only when its first page is saved in the browser, so open the Wiki tab and save any page once before the first push.

Screenshots were taken from a local instance with one scanned demo host (`nas-demo`, the container from `examples/demo`) and the `atlas` example design.
