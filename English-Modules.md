# Modules

autoDoIt loads tasks modularly. The scheduler stays small; expensive APIs live
only in the file that actually needs them.

## Individual pages

- **Control:** [[Scheduler|Modul-Scheduler]], [[Control Center|Modul-Dashboard]], [[Darknet Console|Modul-Darknet-Konsole]], [[Auto-Updater|Modul-Auto-Updater]], [[Self-Test|Modul-Selbsttest]]
- **Start and infrastructure:** [[RAM check|Modul-RAM-Pruefung]], [[Job advisor|Modul-Berufsberatung]], [[Network root|Modul-Netzwerk-Root]], [[Worker deployment|Modul-Worker-Verteilung]], [[Starter hacking|Modul-Hacking-Leicht]], [[Hacking|Modul-Hacking]], [[Programs/TOR|Modul-Programme]], [[Home RAM|Modul-Home-RAM]], [[Home cores|Modul-Home-Kerne]], [[Cloud servers|Modul-Cloudserver]], [[Hacknet|Modul-Hacknet]]
- **Progression:** [[Backdoors|Modul-Backdoors]], [[Crime manager|Modul-Crime-Manager]], [[Jobs|Modul-Jobs]], [[Factions|Modul-Fraktionen]], [[Augmentations|Modul-Augmentierungen]], [[BitNode progression|Modul-BitNode-Progression]]
- **Special systems:** [[Casino|Modul-Casino]], [[Coding Contracts|Modul-Coding-Contracts]], [[Source-File -1|Modul-Source-File--1]], [[Darknet|Modul-Darknet]], [[Gang|Modul-Gang]], [[Stanek|Modul-Stanek]], [[IPvGO|Modul-IPvGO]], [[Sleeves|Modul-Sleeves]], [[Bladeburner|Modul-Bladeburner]], [[Corporation|Modul-Corporation]], [[Stocks|Modul-Aktien]]

Each individual page contains both German and English guidance. The tables
below remain as a fast complete overview.

## Network, hacking, and infrastructure

| Area | File | Behaviour |
| --- | --- | --- |
| Network/root | `tasks/root-network.js` | Opens available ports, roots servers, and names the missing port program or Hacking level |
| Worker deployment | `tasks/deploy-workers.js` | Copies minimal Hack/Grow/Weaken/Share workers to suitable servers |
| Hacking | `tasks/manage-hacking.js` | Selects a useful income/progression target and distributes HGW work |
| Starter hacking | `tasks/manage-hacking-lite.js` | Very small manager for starts below 32 GiB |
| Cloud servers | `tasks/manage-purchased-servers.js` | Buys small servers, banks budget, then replaces/upgrades the weakest |
| Hacknet | `tasks/manage-hacknet.js` | Repeatedly buys the cheapest useful improvement |
| Programs | `tasks/manage-programs.js` | Purchases TOR and dark-web programs through Singularity |
| Home RAM | `tasks/manage-home-ram.js` | Saves toward the dynamic full target and purchases RAM in batches |
| Home cores | `tasks/manage-home.js` | Purchases cores only after the RAM goal is reached |

## Player, companies, factions, and progression

| Area | File | Behaviour |
| --- | --- | --- |
| Job recommendation | `tasks/check-job.js` | Before SF4, recommends the best safely reachable job using stable v3 salaries and player stats |
| Crime advisor | `tasks/check-crime.js` | Before SF4, recommends the most efficient manual crime for the active goal |
| Crime manager | `tasks/manage-crime.js` | Optimizes live money, karma, or combat XP per second while respecting higher-value work |
| Jobs | `tasks/manage-jobs.js` | Applies, accepts promotions, and starts company work |
| Factions | `tasks/manage-factions.js` + three workers | Invitations, shared planning, and work run as separate RAM-saving phases |
| Augmentations | `tasks/manage-augmentations.js` + two workers | Purchase and installation are separate; specific augs first and NeuroFlux last |
| Backdoors | `tasks/manage-backdoors.js` | Connects through discovered paths and installs important progression/faction backdoors |
| BitNode progress | `tasks/manage-progression.js` | Rushes the current BitNode objective and selects the next Source-File-oriented node |

There is no separate Netscript faction-quest API. Invitations, requirements,
work, reputation, augmentations, and important backdoors are covered by the
related modules.

## Special systems

| Area | File | Behaviour |
| --- | --- | --- |
| Gang | `special/manage-gang.js` + four workers | RAM-saving phases; prioritizes recruitment and specific Gang augmentations, then money |
| Casino | `special/manage-casino.js` | Exclusively plays dealer-aware blackjack with buffered save/reload checkpoints |
| Coding Contracts | `special/manage-contracts.js` | Finds network-wide `.cct` files and locally solves all 30 v3.0.1 types |
| Source-File -1 | `special/manage-exploits.js` | Attempts eight safe exploits, explains the final three, and retires permanently at 11/11 |
| Darknet | `special/manage-darknet.js` | Deploys light seeders, opens discovered `.cache` stashes, solves passwords/labyrinths, and delegates expensive support actions |
| Stanek | `special/manage-stanek.js` | Accepts Stanek's Gift early enough in BN13 |
| IPvGO | `special/manage-ipvgo.js` + move worker | The small coordinator loads the Go API only for one move at a time |
| Sleeves | `special/manage-sleeves.js` + two workers | Tasks and augmentation purchases run as separate phases |
| Bladeburner | `special/manage-bladeburner.js` + three workers | Joining, skills, and action selection run as separate phases |
| Corporation | `special/manage-corporation.js` | Manages Agriculture, products, investments, and growth in RAM-saving phases |
| Stocks | `special/manage-stocks.js` + two workers | Market access and 4S trading run as separate phases |

For these mutually exclusive phase groups, the dynamic Home RAM target counts
only the largest worker that can run at once rather than summing every worker.

## Interface and maintenance

| Area | File | Behaviour |
| --- | --- | --- |
| Scheduler | `autoDoIt.js` | Detects phase, RAM, and BitNode; starts only due and applicable tasks |
| Dashboard | `ui/dashboard.js` | Displays status, guidance, and efficiency in a separate window |
| Darknet console | `ui/darknet-console.js` | Optional click interface for authenticated Darknet terminal routes |
| Auto-updater | `tools/auto-updater.js` | Checks versions and starts validated updates |
| Full updater | `git-pull.js` | Downloads, validates, tests, and optionally starts |
| Lite updater | `git-pull-lite.js` | Downloads the same system with minimal RAM |
| Self-test | `tools/self-test.js` | Checks structure, APIs, network, and RAM without purchases or resets |

## Workers

`workers/hack.js`, `grow.js`, `weaken.js`, and `share.js` are deliberately
minimal so network and cloud servers can run as many threads as possible.
Darknet and SF‑1 use their own specialized workers.

### Corporation phases

The Corporation coordinator deliberately does not contain the complete,
expensive API logic. Every five seconds it launches at most one short phase for
bootstrap, cities/warehouses, offices, employee care, capital, upgrades, boost
materials, research, product development, or sales. This prevents the 10–20
GiB costs of individual Corporation API calls from accumulating in one
permanent manager.

The strategy accepts suitable private investment rounds, later establishes a
Tobacco product division, replaces weak products, enables Market-TA.II after it
is researched, and pays a conservative profit share as dividends after going
public.
