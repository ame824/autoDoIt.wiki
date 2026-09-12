# Configuration

Safe defaults are stored in `core/config.js`. Restart autoDoIt after editing
that file. A later GitHub update may overwrite local changes, so keep a copy of
custom values.

## Central manager switches

Every scheduler-managed module has its own switch under `CONFIG.managers`.
Setting it to `false` removes that manager from launch planning, dashboard
counts, and the dynamic Home RAM target. Example for Hacknet:

```js
managers: Object.freeze({
  // ...
  hacknet: false,
  // ...
}),
```

Restart `autoDoIt.js` after editing. Available keys:

```text
ramCheck, jobAdvisor, crimeAdvisor, casino, autoUpdater, exploits,
networkRoot, workerDeployment, contracts, starterHacking, hacking,
programs, homeRam, homeCores, backdoors, factions, crime, jobs,
augmentations, progression, purchasedServers, hacknet, gang, darknet,
stanek, sleeves, bladeburner, corporation, stocks, ipvgo
```

`starterHacking` and `hacking` are deliberately separate, allowing only the
4-GiB bootstrap manager or only the regular Hacking manager to be disabled.
When both are `false`, Hack/Grow/Weaken/Share are also excluded from the RAM
target. The existing `casinoEnabled`, `autoUpdateEnabled`, `darknetEnabled`,
`ipvGoEnabled`, and `exploitsEnabled` specialist switches remain valid as
additional gates. If either related switch is `false`, the manager does not
run. `run tools/self-test.js` lists all disabled managers.

## Scheduler and interface

| Setting | Default | Purpose |
| --- | ---: | --- |
| `schedulerTickMs` | `500` | Scheduler base tick |
| `failedTaskRetryMs` | `3000` | Delay after a failed launch |
| `managerSpeedMultiplier` | `4` | divides normal manager intervals by four |
| `minimumManagerIntervalMs` | `500` | prevents CPU-intensive busy loops |
| `maxTasksPerTick` | `6` | full-operation launch limit |
| `mediumMaxTasksPerTick` | `3` | mid-stage launch limit |
| `lightweightModeHomeRam` | `32` | Lightweight-phase lower bound |
| `fullModeHomeRam` | `128` | Minimum full-operation baseline |
| `fullModeHomeRamUpgradeThreshold` | `0.80` | expands Home above 80% full-operation utilization |
| `dashboardMinimumHomeRam` | `32` | Automatic dashboard RAM threshold |
| `overviewStatsEnabled` | `true` | Efficiency block in Bitburner's Overview |

The real full-operation target is also calculated dynamically from all
enabled modules.

The default profile runs in **Turbo mode ×4**. Game actions with their own
duration—such as `hack()`, faction work, or Bladeburner actions—are not
interrupted artificially. Detection, planning, purchases, phase changes, and
reaction to completed actions are accelerated. Set `managerSpeedMultiplier`
to `1` for a quieter profile.

## Automatic updates

| Setting | Default |
| --- | --- |
| `autoUpdateEnabled` | `true` |
| `autoUpdateIntervalMs` | `15 * 60_000` |
| `autoUpdateRepository` | `"ame824/autoDoIt"` |
| `autoUpdateBranch` | `"main"` |

## Hacking

| Setting | Default | Purpose |
| --- | ---: | --- |
| `hackMoneyFraction` | `0.10` | Target fraction per hack batch |
| `growMoneyThreshold` | `0.75` | Money is rebuilt below this level |
| `securityTolerance` | `5` | Allowed distance above minimum security |

A small beginner save may intentionally use only `foodnstuff` or another early
server. The manager evaluates profit, chance, time, security, and thread cost;
more rooted servers mainly provide worker RAM and are not automatically better
money targets.

## Infrastructure and budgets

Important defaults:

- Cloud servers begin at `2` GiB.
- During normal operation, cloud servers may use up to 15% of current money.
- During RAM focus, cloud servers and Hacknet each retain 1% per pass.
- Unused infrastructure budget is banked up to 15%.
- Home RAM can use up to 25% while expanding and protects a reserve.
- Hacknet normally uses 5%.
- Stocks use 10%; gang equipment, sleeve augs, and other smaller systems have
  their own restricted budgets.

These limits prevent one module from consuming all augmentation or progression
funds.

## Augmentations

```js
minimumAugsBeforeInstall: 5
augmentationMoneyReserve: 1_000_000
augmentationQuickInstallWindowMs: 20 * 60_000
augmentationQuickInstallThreshold: 4
augmentationThresholdDecayMs: 90 * 60_000
augmentationMinimumAdaptiveThreshold: 2
augmentationPatientNodeWindowMs: 2 * 60 * 60_000
```

Normal augmentations are collected and installed in batches. Each queued
NeuroFlux level counts separately toward the threshold even though the game UI
combines all levels into one row. Darknet labyrinth
rewards are installed immediately because their progression requires it. BN8
and the first BN9 reset raise the threshold to seven during a two-hour patience
window. Long runs reduce it every 90 minutes down to two.

## Casino

```js
casinoEnabled: true
casinoMinimumMoney: 1_000_000
casinoMaximumBet: 100_000_000
casinoTargetEarnings: 10_000_000_000
casinoReloadDrawdownBets: 6
casinoReloadBankrollRatio: 0.35
```

Set `casinoEnabled: false` to disable visible blackjack automation and its
save/reload opening phase. `casinoReloadDrawdownBets` bounds the unsaved
drawdown in units of the maximum wager. The additional
`casinoReloadBankrollRatio` protects small bankrolls: falling below 35% of the
cash held at the latest checkpoint also triggers a reload. Wins are saved only
when they establish a new casino high.

## IPvGO and Darknet

```js
ipvGoEnabled: true
ipvGoBoardSize: 9
darknetEnabled: true
darknetAutoStormSeed: true
darknetWorkerScanMs: 1_000
darknetWorkerReseedMs: 7_500
bn15LabyrinthCharismaTargets: [300, 600, 1_500, 2_500, 3_000]
```

These five values are the exact Charisma gates of the consecutive labyrinth
rewards. autoDoIt trains only to the current gate because the immediate
augmentation installation resets the character anyway. Volhaven's ZB
Institute is preferred for maximum speed; an available local Leadership
course remains active when travel cannot yet be afforded.

Opponent order, worker limits, scan intervals, labyrinth step cap, and the
STORM_SEED safety delay are configurable in the same block. To play Darknet
exclusively by hand, set `darknetEnabled` to `false`.

## Source-File -1

```js
exploitsEnabled: false
```

Exploit automation is completely disabled by default. Players who want
automatic Source-File -1 handling must deliberately change this value to
`true`. While it is `false`, the scheduler neither plans the module nor includes
it in the Home RAM target. This still does **not** permit the risky save edit; every scheduler
launch additionally requires an explicit `--agree-exploit-risk`.

## Factions, companies, and BitNodes

- `preferredCityFactions` determines which incompatible city faction is
  preferred.
- `companyTargets` and `jobFields` control applications and company work.
- `bitNodeMilestones` defines BitNode/target-level pairs. Automation still
  forces BN4 first until SF4.3 is reached.
- `nodeRushXpSprintRatio` defaults to `0.75`; after that point the final
  Daedalus/World-Demon Hacking gap switches to pure Hacking-XP mode.
- The Daedalus money reserve is detected from the v3 invitation requirements,
  not a fixed setting, and expires after 30 seconds without a fresh state.

## Language

```text
run autoDoIt.js --lang de
run autoDoIt.js --lang en
```

You can also click `DE`/`EN` in the Control Center. The selection is stored in
a data file and applies to notices and toasts as well.
## Optional Darknet console

```text
run autoDoIt.js --darknet-console
```

The switch is stored in `/data/autoDoIt-darknet-console.txt`, so it remains
active after augmentation resets and automatic updates. The console opens only
on the Darknet page. Disable it with:

```text
run autoDoIt.js --no-darknet-console
```

Install and start it directly with:

```text
run git-pull.js --start --darknet-console
```
