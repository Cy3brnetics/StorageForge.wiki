# Feature guide

Every feature StorageForge has, what it does, how it works and where to find it. These pages give the working picture with screenshots from a real lab. The [reference pages](Home) hold the full detail, and each section links to them.

![The topology of a seven-host lab](images/features/topology-fleet.jpg)

| Page | Covers |
| :--- | :--- |
| [Discovery](Feature-Discovery) | Scans, read-only access, search, Docker, Git, cleanup, capacity, host configurations |
| [Views](Feature-Views) | Topology, Graph (Files and Structure), Details, context menus, canvas export |
| [Planning](Feature-Planning) | Planner, change plans, move plans, shares, storage tasks, the scheduler |
| [Deploying](Feature-Deploying) | Deploy access, the signed runner, jobs, the sync engine, existing snapshot jobs, alerts, drift, remote nodes |
| [Administration](Feature-Administration) | Vault and keys, accounts, roles, invites, audit log, backups, sites, retiring hosts |

## Catalogue

**Lab** says how each feature was checked for these pages, on 2026-11-01:

- **Used:** run for real against the lab VMs, or for an account feature, against the local server.
- **Shown:** the screen was opened and captured, but the action was not carried out.
- **Tiers:** not run for these pages. The [lab test tiers](KVM-lab#test-tiers) cover it, and their last results are in that page.
- **Not run:** neither of the above.

| Feature | Web UI | CLI | Lab |
| :--- | :--- | :--- | :--- |
| [Scan a host](Feature-Discovery#scans) | **Scans**, host menu | `scan` | Used |
| [Scan schedule and quiet hours](Feature-Discovery#scans) | Host menu | | Not run |
| [Read-only scan access](Feature-Discovery#read-only-scan-access) | **Access** | `access` | Shown, Tiers |
| [File search](Feature-Discovery#search) | Header, **Search**, `/search` | `search` | Used |
| [File changes between scans](Feature-Discovery#capacity-and-changes) | **Cleanup** | `changes` | Shown |
| [Capacity trend](Feature-Discovery#capacity-and-changes) | **Cleanup** | | Shown |
| [Duplicates and cold data](Feature-Discovery#cleanup) | **Cleanup**, Graph > Files | `dupes`, `folders` | Shown |
| [Docker and Podman inventory](Feature-Discovery#docker-and-podman) | **Docker** | `docker` | Shown |
| [Git inventory and inspector](Feature-Discovery#git) | **Git**, Git Inspector | `git` | Shown |
| [Host configurations and reinstall script](Feature-Discovery#host-configurations) | **Rebuild** | `config` | Shown |
| [Topology editor](Feature-Views#topology) | **Topology** | | Used |
| [Shares manager](Feature-Views#topology) | Topology toolbar | `shares` | Used |
| [File map](Feature-Views#files) | **Graph > Files** | | Shown |
| [Structure graph](Feature-Views#structure) | **Graph > Structure** | `graph` | Shown |
| [Canvas export](Feature-Views#canvas-export) | **Export .canvas** | `graph canvas` | Not run |
| [Markdown report](Feature-Views#reports) | | `export-markdown`, `report` | Not run |
| [Planner](Feature-Planning#planner) | `/planner` | | Shown |
| [Management planner](Network-devices#the-management-planner) | `/manage` | | Tier 12 |
| [Network devices](Network-devices#adding-a-device) | `/manage` | | Tier 12 |
| [pfSense and Cisco devices](Network-devices#what-has-been-tested-on-what) | `/manage` | | Not in the lab |
| [Network language](Network-devices#the-network-language) | `/manage` | | Tier 12 |
| [Device changes with a rollback](Network-devices#changing-a-device) | `/manage` | | Tier 12 |
| [Paths through routers](Network-devices#paths-and-exposure) | **Map**, `/manage` | | Tier 12 |
| [Network scanner](Network-devices#the-network-scanner) | **Scan** | | Tier 12 |
| [Traffic monitoring](Network-devices#traffic-monitoring) | `/manage` | | Tier 12 |
| [Change plans](Feature-Planning#change-plans) | **Changes** | `plan` | Used (check only), Tiers |
| [Move plans](Feature-Planning#move-plans) | **Moves** | `moves` | Used |
| [NFS and SMB shares](Feature-Planning#shares) | Topology, **Deploy** | `shares` | Used |
| [Storage tasks](Feature-Planning#storage-tasks) | **Tasks** | `tasks` | Used |
| [Scheduler](Feature-Planning#scheduler) | **Schedule** | `schedule` | Used (created, not run), Tiers |
| [Deploy access](Feature-Deploying#deploy-access) | **Deploy** | `deploy setup-script` | Used |
| [Signed deploys](Feature-Deploying#signed-deploys) | **Deploy**, every plan | `deploy` | Used |
| [Deployed jobs](Feature-Deploying#deployed-jobs) | **Deploy** | `deploy status` | Used |
| [Sync engine](Feature-Deploying#sync-engine) | Move step options | | Tiers |
| [Existing snapshot jobs](Feature-Deploying#existing-snapshot-jobs) | **Deploy** | | Used (found, not imported), Tiers |
| [Alerts](Feature-Deploying#alerts) | **Deploy** | `deploy alerts` | Used, with ntfy |
| [Drift](Feature-Deploying#drift) | **Deploy** | `deploy status` | Shown, Tiers |
| [Remote nodes](Feature-Deploying#remote-nodes) | **Deploy** | `remote` | Shown (tunnel off), Tiers |
| [Key vault and bindings](Feature-Administration#key-vault-and-bindings) | **Keys** | `vault` | Used |
| [Host identity](Feature-Administration#host-identity) | Prompts, **Deploy** | `hosts` | Used |
| [Keys added by hand](Feature-Administration#keys-added-by-hand) | | `hosts keys` | Not run |
| [Accounts and sign-in](Feature-Administration#accounts-and-sign-in) | **Audit** tab, header | `user` | Used |
| [Roles](Feature-Administration#roles) | **Audit** tab | `role` | Used |
| [Invite and reset links](Feature-Administration#invite-and-reset-links) | **Audit** tab, `/enroll` | `site init` | Used (link made and opened) |
| [Audit log](Feature-Administration#audit-log) | **Audit** | `audit` | Used |
| [Activity log](Feature-Administration#activity-log) | none | `log` | Not run |
| [Backups and restore](Feature-Administration#backups-and-restore) | **Audit** tab | `backup`, `restore` | Used (automatic nightly run only) |
| [Sites and reset](Feature-Administration#sites-and-reset) | Site name in header | `site`, `reset`, `docker/sf-site` | Not run |
| [Retire a host](Feature-Administration#retire-a-host) | Host menu | `hosts remove` | Not run |
| [PostgreSQL](Feature-Administration#databases) | | | Not run: the lab uses SQLite |

That column records how these pages were made. For how each feature is verified now, including everything marked **Shown** or **Not run** above, see [`tests/feature_map.py`](https://github.com/Cy3brnetics/StorageForge/blob/main/storageforge-indexer/tests/feature_map.py) and [lab tier 13](KVM-lab#test-tiers).

The panels and routes this guide was checked against, and what disagreed, are in the [feature audit](Feature-audit-2026-11-01).

## How these screenshots were made

They come from StorageForge at the code of commit `b7364bd`, served on `127.0.0.1` with a throwaway database. It scanned and deployed to a seven-VM [KVM lab](KVM-lab), seed `437553544`: `sf-ctl`, `sf-ubuntu`, `sf-fedora`, `sf-alpine`, `sf-leap15`, `sf-jammy` and `sf-rocky10`. The lab's own `demo.py` filled it, then a change plan, a move plan, a schedule, a role, a viewer account and an invite were added through the API.

Hosts in the lab are small, and many folders show as unreadable because read-only access was left off so that panel has something to show.
