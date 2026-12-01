# Values wanted from the binary

A shopping list for anyone decompiling `Imperialism.exe`, in priority order. Each entry
says **what is wanted**, **how to recognise it**, and **how we will check the answer** —
the last matters because most of these already have a test that will fire if the value is
wrong.

Read [`ghidra.md`](ghidra.md) first for setup. Nothing here needs the game running.

**Two of the five entries below are struck through**, answered by the extraction recorded
in [`definitive-original-data.md`](definitive-original-data.md). They are kept rather than
deleted, because each was wrong about something instructive:

- **Entry 1 said there was no static ship table.** There is. Every search missed it because
  the fields are encoded, and the fingerprint was built from decoded values.
- **Entry 3 offered a cost fingerprint for the technology table.** Half of it was wrong,
  from a source with a column read one row down. Matching against it would have located a
  table shifted by one and confirmed a mistake.

Both failures have the same shape: **a fingerprint carries the errors of whatever source
it came from, and confirms them.** Where a reader function can be found instead, find it.
That is how every field in the naval table was labelled.

**Read the resource archive before disassembling anything.** `STR#ENU.GOB`'s help strings
state the production recipes, the power conversion and the worker conversion costs
outright. The labour rate this project hunted through 59 MB of listing for — and gave up
on — is printed there in English, and it corrected a shipped rule when it was read.

## How to send results back

Plain text or a table is fine. For anything that is an *array*, **the order is usually the
valuable part** — more so than the values, in two cases below — so please give entries in
the order they appear in memory, and say whether the array looked 0-based or 1-based if
that is visible from the indexing code.

If a value is stored scaled (×10, fixed-point, percent) please say so rather than
normalising, because we cannot tell afterwards.

---

## 1. ~~The ship type array~~ — RECOVERED

**Answered in full**, by
[`definitive-original-data.md`](definitive-original-data.md): the naval table at
`0x00698108`, fourteen 36-byte rows, plus six 30-entry commodity arrays at `0x00695B50`
for the build bills. Order, cargo, sea zones, combat stats and every build cost are in
the importer now.

Kept here for what the failure taught, because the same trap is waiting in the next hunt.

**The searches failed because they were looking for decoded values.** This entry said
"there is no static table — four pattern searches failed" and concluded the values were
assigned individually in a constructor. There *was* a static table, sitting in 36-byte
rows of nine dword slots, and almost every field it holds is encoded:

| What the manual prints | What the table stores |
|---|---|
| Firepower 20 | `2000` — stored ×100 |
| Armour 70 | `30` — stored as `100 - armour` |
| Hull 115 | `2800` — an internal damage-normalisation scale, not the printed number |
| Speed 5 | `5` in field **7**, which is a sea-zone allowance |
| Battle movement 7 | `7` in field **4** |

Of the eight numbers the fingerprint clustered on, only range and sea zones are stored as
printed. **A window of sixty could not have held six of them because six of them are not
in the file.** The lesson: search for what a table would *store*, and when the encoding is
unknown, find the reader rather than the data. Every field above was identified from its
accessor.

**Two specifics it settled.** The Frigate takes **2 arms**, not 3 — the discrepancy this
entry called out because arms later set the force landable at a beachhead. And the
**Freighter carries 16**, which was the last unknown cargo figure.

**The falsification test agreed without being fitted.** The corpus check had already
pinned that types 1–4 must be ungated, because 1816 skirmish powers with no technology
hold them. The recovered array's first four are Trader, Indiaman, Frigate and
Ship-of-the-Line. Ungated, exactly as required.

`ship` records convert now — 142 of them, against `EveryShipInTheCorpusIsAHullItsOwnerCouldHaveBuilt`.

---

## 2. The seven engine defaults

**The highest-value set on this list**, and the reason a decompiler was wanted at all. These
are what a *skirmish* starts a power with. They are constants in the binary and **cannot be
recovered from the corpus**, because the whole evidence is that the records are absent —
`s10` carries none of them and every power still starts equipped.

| Record | What it defaults | Current state |
|---|---|---|
| `ware` | starting warehouse stock | existence attested by the manual, **quantity is a guess** |
| `cash` | starting treasury | same — **quantity is a guess** |
| `tran` | transport capacity pool | **pure guess, and load-bearing**: at 0 an imported skirmish is unplayable |
| `deve` | starting cell development levels | assumed none |
| `rail` | depots built at the start | assumed none |
| `rela` | diplomatic relations | raw records recovered; gameplay meaning remains deferred |

`tech` — the seventh — is already recovered, from the manual: every power starts with High
Pressure Steam Engine and Seed Drill.

**How to recognise it.** Look for the code path that runs when a scenario has *no* record of
a given type. A skirmish load is the case to trace.

**How we will check it.** `tran` must be positive or nothing can leave the land. `ware` must
include lumber and steel, because the manual says a power builds its first mills from
"initial stockpiles of lumber and steel". Beyond that these are unfalsifiable from data we
hold — which is exactly why they are wanted.

---

## 3. ~~The technology table order~~ — RECOVERED, and the prices with it

**The order is the manual's printed order.** `STR#ENU.GOB` blocks #1073–#1075 carry all 28
names in progression order; the fan-wiki reordering we shipped at v19 is retracted.

**The two pinned counts now run only with a visible corpus gate.**
`EveryAuthoredLevelInTheCorpusIsOneItsOwnerCouldHaveBuilt` and
`EveryRailedCellInTheCorpusIsOneItsOwnerCouldHaveBuilt` are discovery-time
`CorpusFact`s: set `IMPERIALISM_SCENARIO_DIR` to a complete legal local corpus or
see an explicit skip. The full local corpus pass confirmed the expected 380/4 and
1,140/0 counts.

**The costs came with it**, from a 28-entry cash table at `0x0066AAE8`, and **twelve of the
twenty-six were wrong.** The fingerprint above was built from the fan-wiki list, and that
list's price column is off by one from Streamlined Hulls onwards: every entry carried the
*next* one's price. Had the search fingerprinted on it, it would have matched a table
shifted one row and been believed.

**A fingerprint is only as good as the source it comes from.** The costs were the one
column here described as something "we have plausible values for already". They were the
column that was wrong.

**Arrival years are derived, not stored.** The executable generates each non-starting
technology an inclusive pseudo-random turn-offset window (26 two-word entries at
`0x0066ABA4`). Reading offset *n* as year `1815 + n` puts 25 of the wiki's 26 observed
years inside their window and 19 exactly on the minimum, which is what pins the reading.

### ~~The prerequisite graph~~ — RECOVERED

The technology-store reader at `0x005B0A90` reads two raw little-endian signed
16-bit IDs per 1-based technology row from the 29-row table at `0x0066AC10`; row
0 is the all-zero sentinel, and a zero field means no prerequisite. This is direct
executable data and control flow, not a fingerprint. The full table and the material
corrections to the former fan-wiki graph are in `definitive-original-data.md`.

### Port connectivity: recovered predicate and task-force state

The executable registers distinct `TControlSeaZoneMission` and
`TBlockadePortMission` classes. The control mission's vtable begins at
`0x0065A740`; its unique paths include `0x005387F0` and `0x00538FE0`, which
initialise and compare a computed sea-zone strength/result. The blockade mission's
vtable begins at `0x0065AC60`; its target-validation path at `0x0053ADF0` indexes
the country table, so its name alone does not prove that it disconnects every port
belonging to that country.

The decisive consumer is `UMap`'s `0x00513CA0`, called by the town/connection
path at `0x005B7830`. It checks each of the six neighbouring cells. For adjacent
ocean it calls `0x00561510`, which builds a country bit mask from qualifying
task-force ships at that target and returns blocked only when an opposing eligible
country is present **and the port owner's bit is absent**. It calls the country
manager at `0x006A43D0` through vtable slot `+0x48` for each present foreign
country and the port owner; a nonzero answer blocks the port. The raw scenario
`rela` loader (`0x004EFCB0`) stores its 23 by 23 symmetric, signed-16-bit table
at country manager `+0x79C`; values above 255 are clamped and values below 50
take an additional eligibility path. The port virtual call resolves exactly to
`0x004EF590`; it first invokes another pair predicate at `+0x44`, then compares
a **separate** 23 by 23
signed-16-bit effective-token table at `+0xFE0` with the value from global
object vtable slot `+0x3C` (`0x0057D8B0` returns its `+0x2C` field).

The prerequisite pair predicate is now recovered: vtable `+0x44` resolves to
`0x004EF540`, which requires both countries to be active and their relation-mode
matrix entry at `+0xBBE` to equal `6`. The mode matrix is initialized to `4` and
the effective-token matrix to `-1`. Its symmetric setter, `0x004F1B70`, writes
the chosen mode to both directions and stamps both effective tokens with the
current global sequence. Its case-`6` branch applies the original hostile
300-point effects. Consequently the sea-port rule is exact: block only when a
foreign qualifying state-3/4 fleet is present, no qualifying fleet of the port
owner is present, the pair is in mode `6`, and that pair's effective token is
different from the current sequence. A newly set mode-`6` relationship is
therefore not effective until the sequence subsequently advances.

Shipped `rela` records are the 253 unordered pairs among 23 countries and carry
raw values such as 80 through 150 and 255. A controlled live run of the
recovered original executable (MD5 `7dc20de2f44b9425be072f360e614157`) observed
the global comparison field at zero before scenario load, then 269 on reaching
the map. It advanced independently through 270 to 277 as map actions and
blockade-resolution turns occurred, while the raw `+0x79C` entries changed on
their own timeline (for example, 100 to 49 and 129 to 134). That rules out
treating the global field as a `rela` threshold. The same live session found
`+0xFE0` samples of 271 and -1 while the comparison field was 281, confirming
that it is a separate, initialized table; its non-constructor writer remains
to be recovered. This is the executable form of
undisputed enemy control: it is not a simple hostile-ship-presence rule. More
precisely, the routine scans
the global `TShip` list at `0x006A3EDC`; a ship qualifies only when its `UOcean`
at `+0x08` is the target, its `TTaskForce*` at `+0x0C` is non-null and active
(`TTaskForce+0x26 == 0`), and that task force's state at `+0x08` is 3 or 4. It
then sets the bit for `TShip+0x14` (owner), so a qualifying friendly force
prevents a hostile force from blocking the port.

Modern world-content version 23 represents this active state separately from
the imported raw `rela` list: an optional `relationSequence` plus ordered
`relationStates` entries preserve the signed 16-bit mode and token values.
Older packages migrate to sequence 0 with no entries, which reconstructs the
EXE defaults (mode 4, token -1) without assigning a meaning to historical raw
relation scores.

For river access, the same predicate calls `0x00563B70`. That routine follows the
original river-code transition tables for up to 100 cells and flags a change in
the raw land `NationZoneA` value before it reaches ocean. The caller accepts the
river continuation only when that trace reports no change. This proves that the
connection test is downstream/path sensitive. The modern core now materialises
that source-to-mouth geometry, including the original horizontal map seam and
100-cell guard.

The scenario fleet record and its map bridge are now recovered. The `.scn`
loader at `0x00581E60` dispatches big-endian four-character tags through the
table at `0x00698B50`: `ship` reaches `0x00582720`, while `zone` reaches
`0x00582FA0`. The four-field `ship` reader consumes `(country, type, zone,
count)`: it uses field 0 to update the seven-power country table, resolves
field 2 through `0x0055F100`, and creates one `TShip` per field 3 through
`0x0054F8E0`. The `zone` reader consumes its zone id and resolves that same id
through `0x0055F100`. `TShip+0x08` is the resulting `UOcean` record and
`TShip+0x14` is the owning country id. `UOcean`'s map resolver at `0x00563300`
selects the 0x48-byte ocean record for raw map region `r` as
`records[r - 0x17]`. Thus a scenario `zone`/`ship` id `z` denotes raw map-ocean
region `z + 0x17`.

The loader is called from setup state 2 at `0x0057DA70`, after the pre-load
map/zone preparation in state 3 (`0x0057CAD0`), and before the per-power
post-load virtual calls at `+0x168` and `+0x184`. This clears the placement and
setup-order gates, but not the command, range, or strategic-resolution rules.

The first command-side trace distinguishes queued mission objects from the
fleet state used by the predicate. `UCountryAuto` at `0x004E8540` creates an object through the mission
factory at `0x005350D0` and appends it through a virtual `+0x30` call on the
country's queued-mission collection. Factory case 4 builds the object whose
vtable is `TBlockadePortMission` (`0x0065AC60`); the control-sea-zone vtable is
installed by cases 0 and 2. Its handler at `0x005387F0` reads a target at
object offset `+0x14` and iterates `TPortZone` entries through
`0x00561C80`/`0x00561D40`; those iterators are not the active fleet records.

`TTaskForce` has vtable `0x0065C468` and owns a list of ships. Attaching a ship
at `0x00553BC0` writes the task-force pointer to `TShip+0x0C`; detachment clears
that field. The command dispatcher at `0x0055A160` sets state 3 for action 12,
state 6 for action 14, and state 5 for action 16. The status renderer identifies
state 3 as `patrolling` and state 6 as `blockading`; notably, the port predicate
accepts states 3 and 4, not state 6. State 4 is produced by the manager refresh
at `0x00557560`, but it is not a player-facing mission. The refresh first
rebuilds a per-country task force and prunes unsuitable members, then evaluates
the target's virtual `+0x38` predicate. The base `UOcean` implementation at
`0x0055E840` returns false, so an ordinary sea-zone target becomes state 4;
the `TPortZone` override at `0x00561680` returns true, so a port-zone target
becomes state 7. State 4 is therefore an automatic target-type resolution
outcome, not a recovered player command, and must not become an invented Modern
command.

Actions 14 and 16 are now separated more sharply than their UI names alone
suggest. Action 14 resolves the selected target through `0x005633B0`, which
returns either a `TPortZone` for eligible port geometry or an ocean node for a
sea-region cell, then assigns state 6. Action 16 instead resolves the selected
land target through `0x00563360` and assigns state 5. During navy resolution,
`0x005578A0` sends every state-5 task force through `0x00556100`, which marks
one owner bit at the selected target's `+0xA1`, and then immediately invokes
`0x00558960` twice. That is a separate, large land-conflict resolver; no direct
ownership write occurs in the naval state-5 handler. The `+0xA1` mark is single-turn:
`0x005577B0` zeroes it for all 384 province records at the start of each naval pass, and the
state-5 branch re-ORs it each turn the task force stays in state 5; nothing stores or compares
an establishment time (*Verified: there is no site-age gate on landings*). State 6 is likewise not a
simple port switch: `0x005578A0` feeds blockaders into the randomized naval
interaction helpers `0x00555720`, `0x00555920`, and `0x00555D10`. Therefore
landing outcomes and blockade effects remain deferred with naval combat, while
the state assignments themselves are recovered.

The same phase routine at `0x0057F280` performs its per-power updates, then calls
the `TNavyMgr` refresh at `0x005577B0` (which calls `0x00557560`), followed by
`0x005578A0`. The latter resolves interactions among task forces, includes a
randomized check, and then clears/rebuilds manager state. This proves a naval
resolution pass and its local order; it does not yet place a particular
production/extraction call relative to that pass or a modern equivalence for
original naval combat.

The global phase-name table at `0x005421E0` independently identifies the
original high-level turn phases: `kPhEverybodyDoDiplomacy`,
`kPhEverybodyDoTrade`, `kPhEverybodyDoCity`, `kPhEverybodyDoCivilians`,
`kPhEverybodyDoMilitary`, `kPhMoneyLenders`, `kPhDealBook`, and
`kPhStratBatReport`, followed by start-turn/technology/map states. Its enum
ordering confirms that city, civilian, and military work are separate named
phases; `kOptPhTransport` is instead an optional UI phase. The table is a
name formatter, however, not the state-transition loop, so it does not prove
the interleaving of the individual city collection operation with naval
resolution. The modern pipeline therefore remains unchanged.

### Fleet movement: shortest path, slowest hull, one resolved leg

Strategic movement is now recovered. A task force stores its current zone at
`+0x18` when constructed and receives a requested destination in `+0x0C`. The
planner at `0x005533F0` runs the `TPortZone`/ocean graph search at `0x00560F80`,
roots it at the requested destination, resets `+0x0C` to the current zone, and
walks adjacent nodes with decreasing shortest-path distance. It performs at most
the minimum `sea zones` value across the selected ships (`0x00554A80`, reading
`0x00698124 + 0x24 * shipType`), then leaves the reachable leg in `+0x0C` and
sets state 1.

The state-1 resolver at `0x00556100` writes that leg to every member's
`TShip+0x08` and marks the task force complete. Therefore fleets move by a
shortest-path leg of up to the slowest hull's allowance per resolution, rather
than teleporting to a distant selected zone. `0x005610B0` memoizes the graph
distance matrix used by command validation and path planning. The movement
adjacency list is runtime data at node `+0x28`/`+0x30`, but its builder is now
recovered: UMapper allocates one base `UOcean` for each raw sea region beginning
at map region `0x17`, and UOcean setup (`0x00562340`) finishes with
`0x00563F50`. That pass scans all `108 × 60` map cells, resolves each to its
base-ocean or `TPortZone` node, examines all six neighbours through
`0x0055E360`, rejects duplicate/self links, and inserts reciprocal movement
edges. The neighbour helper uses row-dependent hex geometry; north/south never
wrap, while east/west wrapping depends on the map seam flag at map `+0x20`.
`0x005635E0` supplies `TPortZone` nodes from the original's eligible port
geometry and attaches them to the adjacent ocean graph. The exact lifecycle for
ports created or removed after setup remains a separate trace, but static sea
topology is map-derived rather than scenario-serialized.

The traversal order is now also pinned: `0x0055E360` maps neighbour indices
`0..5` to north-east, east, south-east, south-west, west, north-west. The
builder inserts a reciprocal edge the first time that its ascending cell scan
encounters it; it does not sort node ids. This encounter order is material to
shortest-path ties and is preserved by the modern imported topology. The
original's 108 by 60 limits are confined to this legacy helper, not imported
modern map dimensions.

The direct task-force path overwrites its requested destination with the resolved
leg. A queued AI mission may reissue a later order, but the present trace does not
prove player-facing automatic continuation, so the modern core must not invent it.
Landing (state 5), blockade (state 6), and combat remain separate command paths.

---

## 4. The trade clearing price

The oldest unknown in the project. We have the **direction** from the manual (demand up,
supply down, matched flat) and no magnitude at all.

**Wanted:** how a commodity's world price moves between turns. Specifically whether it is a
percentage step, a proportional function of the supply/demand ratio, or a table; whether
there is a dead band; and whether prices are bounded.

**How we will check it.** It slots straight into `ITradeMarket`, which exists to be replaced
— no other code changes. Sanity: the soak currently sells 1,534 units for about 1.2 million
over a century, so a curve that changes that by orders of magnitude is worth a second look.

Also wanted, same area: **whether the bidder ranking is what we think.** The manual says
relations plus subsidies; since v31 we rank by subsidy alone, ties in id order, and label it a
chosen rule pending relations; a Great Power seller ranks by nothing, per the release-notes
rule (`game-systems.md:204-206`), which README.TXT / README11.TXT should confirm. Also wanted: **the subsidy buttons' percentages** — we ship the
tutorial's 5 and 10, and nothing in the extraction names a level or a third button.

---

## 5. Prices we hold on weak evidence

None of these blocks anything. All live in content, so correcting one is an edit.

| Value | Currently | Standing |
|---|---|---|
| Depot cash cost | 1,500 | owner's recollection |
| Port cash cost | 2,000 | owner's recollection; manual only says port > depot |
| Improvement, Level III | 3,000 | owner's recollection. **Levels I and II are corroborated at 100 and 1,000; III is not** |
| Rail across mountains | 300 | **the one ground the price list does not price**; we reuse swamp's figure |
| Civilian work turns | 3 | observed play, applied to every civilian type |
| Civilian price at the University | ~~1 expert + 2 paper + $1,000, every type~~ **per-type cash** | **RECOVERED** — the `0x00695C50` block **is** the University's table; its selector is traced (`TCity` ctor `0x004B2570` loop `0x004B2A27…0x004B2A5F` → records at `TCity+0x16C+i`, i **0-based** `civi` ids, labelled `"University: "` by `0x004BCAF0`). Every type: 1 expert (tier word 4) + 2 paper (commodity 10 × 2); cash 1,500 / 500 / 1,000 / 1,000 / 2,000 / 1,000 / 1,000 / 2,000 / 5,000 in memory order. See *The price is recovered* in [university](../formulas/university.md). **Pending: the importer edit** — `CreateUniversityPrice` still charges the flat $1,000 |
| ~~Migration cost per worker~~ | 1 each of canned food, clothing, furniture | **RECOVERED** — the help resources state the conversion outright, and the guess was right |

**Resolved: the `0x00695C50` block is the University's, not the depot's.** It holds nine
cost records, each 2 paper plus an expert worker, with cash values 1,500 / 500 / 1,000 /
1,000 / 2,000 / 1,000 / 1,000 / 2,000 / 5,000. The selector is now traced: the `TCity`
constructor `0x004B2570` bakes the records into `TCity+0x16C…+0x18C` at load, and the
taskbar updater `0x004BCAF0` (`UCityDialogs.cpp`) prints their pending total beside the
literal `"University: "`. The depot/port reading is dead: the armory sibling at
`TCity+0x148…` carries the `"Armory: "` label in the same function, and no construction
path reads this block. The depot/port cash figures stay owner's recollection — see §9(a)
for what the construction path turned out to be.

Also useful if it falls out: **whether oil and fuel are tradable.** They appear on neither
the trade roster nor the manual's untradable list, and we currently treat both as untradable.

## 6. Land battles: how the strategic loop deals damage

Row 6b ships a strategic auto-resolver that follows the recovered loop. The snapshot, the
half-health test, the 1-or-2 weight, mod 7, the artillery half branch, the
[70, 80, 90, 90] scale, +35/+20, and +100 healing to 500 are all the binary's, and
so is now **how those pieces combine into a loss** — an area volley with a
per-stack proportional share, no target selection and no defence term, in the
*Verified* sections of `definitive-original-data.md`. `StrategicBattleResolver`
still runs the old placeholder `loss = max(1, shot × 5 / DEF)` (chosen rules
17–25 in `docs/formulas/army.md`) until the resolver is rewritten. Note the
"attacker first" is retired: both armies fire in full every round; the loop's
only ordering is the winner check, and ties go to the second army.

| Target | Question | What it replaces |
|---|---|---|
| ~~`0x004A8040`~~ | ~~How the mod-7 multiplier, the firepower entry, the 1-or-2 weight, the artillery branch and the round scale combine into damage, and **whether defence enters at all**~~ — **RECOVERED**, see *Verified land-battle loss arithmetic* in `definitive-original-data.md` | rules 18–21 and 23: the +1, the artillery rounding, 25% a medal, the round indexing, and the constant 5 |
| ~~The target selection inside that loop~~ | ~~How a firing regiment picks its target: uniformly, the weakest, roster order?~~ — **RECOVERED: there is no target selection.** Both armies fire in full every round; the builder `0x004A7E70` makes one aggregate point pool per army and the loss routine spreads it over all eligible victim stacks by proportional share. The scan that finds the "first eligible unit" is a viability test only | rule 22 — moot; see *Verified per-round volley sequence* in `definitive-original-data.md` |
| ~~The `+0x3a` bit 1 on a regiment~~ | ~~What the flag means. It sits beside the fields the loop reads~~ — **RECOVERED: a reserved marker that is never set.** Every battle predicate tests it and no instruction in the shipped `.text` sets it. Bit 0 of the same word is live: battle start sets it on the second army's non-cavalry, non-Armor, non-General units and it gates the `[70,80,90,90][round]` loss scale | — |
| ~~The writer of the `+0x0c` movement sentinel read by `0x004A1F80`~~ | ~~When "no movement order" is set and cleared, which decides who heals and when~~ — **RECOVERED**: `+0x0c` is the destination province of the pending move order (`-1` = none), written as a pair with the order kind at `+0x08`. Appliers stamp it at issuance (`MoveToProvince; SetOrder(7,dest)` at `0x004C2EAB`, `(0x0A,dest)` at `0x004C1E39`); `MoveToProvince` itself (`0x005C3200`), the conflict executor `0x004A2390` (`SetOrder(0,-1)` at `0x004A2461`), the manager pass `0x004A5080` and the unit constructor (`0x005C25B8`) clear it back. See *Verified order destination sentinel `+0x0C`* in `definitive-original-data.md` | — the *intra-pass order* stays chosen: manager slot `+0x28` `0x004A1E40` runs the healing slot before the executor slot, while rule 29 heals after the battles |
| ~~The capture path after `0x004A5CA0`~~ | ~~After the winner is written to the control field: what happens to the owner byte, civilians in the province, the capital, and anarchy~~ — **RECOVERED except one link**: the capture writers touch only the control field; a synchroniser pass (`0x004A3BC0`, manager slot `+0x48`) then compares each province's owner byte with the control word, handles the capital (getter `+0x40`; capital-province capture fires the `+0x4C` loss path, ancestral-capital capture under the second owner byte calls the **elimination** entry `0x004DE860`), and updates the owner byte only through the map `+0xB8` `SetProvinceOwner` dispatch at `0x004A3CEC` whose **body is the one unresolved link** (pure vtable, no found constructor) — so the civilians question stays manual-only. Anarchy is only `owner == -1`; no capture path ever writes it. Retreat is a **random** own neighbour (pool ≤ 12), surrender-vs-retreat is a type-table flag, unit with no own neighbour is destroyed; the winner's `+0x1A == 0` regiments move in. See *Verified post-capture control synchronisation and elimination* in `definitive-original-data.md` | rules 26–28: rule 26's lowest-id retreat is **contradicted** (random pick; destroyed, not surrendered, when cornered); rule 27's capital clear is reworded (the capital record's province changes owner); rule 28 untested by this pass; the civilians rule remains the manual's |

**Answered (2026-11 pass, land-loss arithmetic):** the combination is
`loss = trunc( ((prng%7+7) * K * weight / 10) [halved by the 0x00695428 flag] *
firepowerEntry * 100.0f )`, optionally scaled by `[70, 80, 90, 90][min(round,3)]`
only when the regiment's `+0x3a` bit 0 is set (battle start gives that bit to the
second army's non-cavalry, non-Armor, non-General units only), where `K` divides
an integer point pool across the side's total weight: `K = min(100,
byte[army+0x09] + bonus) * (pool / totalWeight) / 100`. Defence enters nowhere,
and truncation means a low-share stack can lose zero — neither matches the
current placeholder. Raw tables and the PRNG form are in *Verified land-battle
loss arithmetic*; the pool and bonus are the **opposing** army's volley builder
`0x004A7E70` outputs and the third argument is the round counter, per *Verified
per-round volley sequence*, both in `definitive-original-data.md`.

**Wanted once traced:** replace `StrategicBattleResolver`'s body behind `IBattleResolver`.
`LandBattleTests` pins no casualty figure that only the placeholder produces, so it should
survive the replacement unchanged.

## 7. Naval war: what `0x005578A0` decides

Row 6c ships naval battles, the blockade mission, interception and escorts. The naval table
(firepower, range, armour, hull scale), the patrol-only port predicate and blockade as
task-force state 6 are the binary's. **The fleet-versus-fleet battle is now recovered**: the
pair-scan chain `0x005578A0` → `0x00558960` → `0x00557F10` ends in the battle resolver
`0x0055A780` (called at `0x0055842C`), documented in *Verified naval battle resolution* in
`definitive-original-data.md`. **The interception path is now recovered** —
rules 22, 24–27 in `docs/formulas/naval.md` (chance, engage marks, the
turned-back/captured/sunk split, transport/XP/money fates) — see *Verified naval
interception end* in `definitive-original-data.md`. Structural rules 14–21
and 23 remain stand-ins for `0x005578A0`'s control flow.

| Target | Question | What it replaces |
|---|---|---|
| `0x005578A0`, the interaction checks | **RECOVERED**: a state-6 blockader is a battle starter (pass at `0x00557920`, blockader vs state-1 convoy with matching zone/destination); `0x00555D10` is the live battle start (four sites in `0x005578A0`, capital-zone suppression gate `[DAT_006a20f8+0x4A]`), `0x00555420` is dead code; gates `0x00555720`/`0x00555920` and the `MoodClass {200,100,50}[TF+0x04]` table recorded. The resolver call at `0x0055842C` is inside `0x00557F10`, not `0x00558960` | rules 16, 18, 19 |
| ~~Interception odds inside it~~ | **RECOVERED**: `rng()%100 < nInterceptors + nMarkedConvoy + 40 − (patrol?30:0) + 10·meanSeaField(markeds) − 0x004B4290() + cargo/meanPool()` (`0x00558076`–`0x005580C1`); depends on ship count and sea-field (range), not a flat percentage | rule 22: 25% and 50% — replaced |
| ~~The outcome split~~ | **RECOVERED**: only on a non-combat interception (no sortied convoy ship): `r=rng()%100`, `n=interceptorShips+10`; `r<n` captured, `r<2n` sunk, else turned back, belligerency required (`0x00558625`–`0x00558671`); a sortied convoy fights the resolver instead and writes no flag | rule 25: uniform `rng mod 3` — replaced |
| ~~What an interception does to the money~~ | **RECOVERED**: no refund — the interception itself settles `cargo·price` debit/credit (treasury mutator vftbl `+0x38`, plus `power[winner]+0x844`/`power[payer]+0x840` decrements, `0x005594CF`–`0x00559551`); a captured cargo joins the captor's **merchant pool** (`+0x5C+2·type` counts), not a warehouse | rule 26: money stands — confirmed |
| ~~The naval loss combination~~ | ~~How firepower, range, armour and hull scale combine into a sunk ship; whether the 6b loop shape is shared with ships at all; whether armour reduces damage and how~~ — **RECOVERED**: ships fight in tier bands (`field 8 >= band`, band walked by a weighted coin), strength `(xp/100 + 5 + 10*firepower)/10` per ship with a leader bonus, per shot `damage = round(0.5 + 0.01*(100-armor)*(100+r1+r2)*0.005*ratio)` subtracted from the hull word `+0x1C`, `hull <= 0` destroys the ship. The shape is **not** shared with 6b's land loop. See *Verified naval battle resolution* | rules 13–15 — replacement unblocked |
| ~~Escort selection~~ | **RECOVERED**: participants are the carrier's state-7 mission-fleet ships marked via `pct=100·cargo/(power[c]+0xA4−power[c]+0xA2)` requiring full hull (`0x00557F54`–`0x00558005`); damaged ships never engage; one battle per fleet per turn via latch `TF+0x26` | rule 24 — replaced |
| ~~State 6 duration~~ | **RECOVERED**: no per-turn timer on the task force; state 6 ends only via the disposition pass `0x00557560` (state 7/4 by the zone predicate vftbl `+0x38`) or a new order | rule 12's persistence — confirmed |
| ~~Which merchant is lost~~ | **RECOVERED**: no per-hull pick — `0x004B4390(cargo, counts)` decrements per-type counts in the convoy owner's pool `power[c]+0x894 → +0x5C+2·type`; captured allocations are added to the captor's pool (`0x00559236`–`0x0055940F`) | rule 27 — replaced |

**Wanted once traced:** replace `StrategicNavalBattleResolver` behind `INavalBattleResolver`
and the constants and draws in `NavalWarPlanner`. `NavalWarTests` drives outcomes by
searching turn seeds and asserts directions (a blockade beats a patrol) rather than exact
rates, so most of it should survive a change of numbers; the range test pins the opening
volley and will need the traced rule.

## 8. Landings: what the landing path decides

Row 6d ships the landing site (task-force state 5, which the port predicate does not count —
that much is the binary's), the arrival rule and the landing attack. **One part remains a
placeholder**: the interception battle (naval rule 31). Drowning (army rule 34) is recovered —
see row 5 below and *Verified drowning when a beaten landing loses its capacity* in
`definitive-original-data.md`. Army rule 32 is recovered — see row 6 below and *Verified
embarkation gate* in `definitive-original-data.md`. The capacity reading (army rule 33) is
recovered — see row 4 below and *Verified transport capacity* in `definitive-original-data.md`.
The site-age half of row 1 is recovered — see row 1 and row 2 below and *Verified: there is no
site-age gate on landings* in `definitive-original-data.md`.

| Target | Question | What it replaces |
|---|---|---|
| ~~Action 16 / `0x00563360`~~ | ~~What the land target is: a province, a cell, the site's own province? And does it check the site's age, so troops cannot cross the turn it is established?~~ **RECOVERED**: the target is the site's own province (MR !4), and there is **no site-age gate** — the original stores no establishment time on the province record or the task force, the four callers of `0x00563360` and their callees read no turn-like value (the only time-shaped accessor `0x00581260` is `movw 0x2E(game),%ax` — the current player country), and the fresh-landing gate is exactly `demand ∧ all members fit ∧ byte[province+0xA0] ∧ ¬diplomacy(0x006A43D0 vftbl+0x48)`. Manual 1943's earlier-turn rule is emergent stamp timing — see *Verified: there is no site-age gate on landings* | army rules 31 and 35; naval rule 29's restamp (mechanism settled: the state-5 branch re-ORs the stamp every naval pass; no age exists to reset) |
| ~~`0x00556100`, the `+0xA1` owner bit~~ | ~~What the bit marks — the site's owner, a "landing ready" flag, or a per-turn used flag — and when it is set and cleared~~ **RECOVERED**: a **per-turn per-country presence stamp**, `1 << (country & 0x1F)`. Set by `0x00556100`'s state-5 branch (latch byte TF `+0x26`, cleared by the same pass at `0x00557829`); wiped for **all 384 province records** at the start of every naval pass by `0x005577B0` (single call site `0x0057F365`, naval phase routine `0x0057F280`, skipped when mode `game+0x44 == 2`); read at order-issue time by the army classifier `0x004A4E80` and by the AI probe `0x0053F780`; copied by the save codec though runtime-transient. Full eight-site census in *Verified: there is no site-age gate on landings* | army rule 31's readiness (stamp presence, not stored age); naval rule 32's persistence (a TF leaving state 5 loses the site at the next pass) |
| `0x00558960`, called twice | What the two calls are: the interception battle and the landing, two interceptions, or a check then an action | naval rule 31: one battle per site a turn, every hostile in the zone |
| ~~Where the landing capacity is computed~~ | ~~Is it the sum of the armaments in the ships' build bills, the naval table's own armaments field, or something else? Per site, per task force or per country? Spent cumulatively across landings in a turn?~~ — **RECOVERED**: it is the naval table's **Cargo field** (row `+0x14`, `0x0069811C`), read at exactly one site (`0x00550E70`), aggregated **per country** into `TCountry+0xA2/+0xA4` by the vftbl-slot `+0x164`/`+0x168` refreshers; the landing path draws hulls from the country's count pool with a random allocator (`0x004B4390`, single caller `0x00558DEC`) against the engagement record's demand dword `+0x8`, spending it and tallying `TCountry+0x198+idx*2` — with a rollback that hands the hulls back when the engagement flag's bit 1 marks a trial pass. See *Verified transport capacity* | army rule 33 — source settled; the demand unit, the flag bits and the `+0x840/+0x844` lifetime remain open, so `Capacity` is not swappable from this row alone |
| Drowning | ~~Which regiments drown when ships are lost~~ **RECOVERED**: the overwater-bound regiments (destination sentinel `+0x0C` = site, current province not adjacent to it) are drawn **uniformly at random** one at a time, each weighted by its own armaments quantity, until the survivors fit the surviving Σ armaments cost of live hulls registered state-5 at the site (transports contribute 0); the all-drown case is just capacity hitting 0 — see *Verified drowning when a beaten landing loses its capacity* in `definitive-original-data.md` | army rule 34 (roster-end order and the beaten/sunk all-drown branch are replaced) |
| Embarkation | ~~Must troops embark on a coast touching the site's zone, or any coast with a sea path? Is there a distance limit?~~ **RECOVERED**: neither coast-matching nor distance is ever computed — the embark point is the army's own province. A friendly-beachhead order checks **no coast at all**: the gate is the country weight budget `TCountry+0x900` (init 15, `0x004D8CC0`; spent at `0x004A3FCD` by Σ armaments weight, never incremented). Coast gates exist only on the enemy-beachhead assault (`0x004A5080`, non-adjacent case only): the ordering province's own coast list (record `+0x3A`/`+0x42`) must hold a zone whose runtime node (`*(map+0x0C)+zone*0x24`) has flag byte `+0x1C` bit 2 (`0x00518A20`) and passes the six-neighbour blockade predicate `0x00513CA0` (`0x00518AA0`), plus site capacity `0x00557170` ≥ new + in-flight demand; adjacent assaults skip every gate. No hop count, no range term, no path walk in any of the four order functions — see *Verified embarkation gate* | army rule 32 (any-coast wording kept; the same-coast question is settled as "no") |

**Wanted once traced:** replace `LandingPlanner`'s `Capacity`, `Land` and `Intercept`.
`LandingTests` finds its battle outcomes by searching seeds and asserts the rules on what it
finds (drowned from the end, capacity after the battle), so the capacity and drowning tests
will need the traced rules while the refusal and readiness tests should survive.

---

## 9. Forts and elimination: what row 6e guessed

Row 6e builds forts and eliminates countries. **Three parts are guesses or chosen rules**
waiting on the binary.

| Target | Question | What it replaces |
|---|---|---|
| (a) The Engineer construction dialog's price lookup | What a fort level costs, and whether the price rises per level. **Still open, but four dead-ends are closed.** The nine-record block at `0x00695C50` is **ruled out** — §5 proved it the University's table (`"University: "` label at `0x004BCAF0`). Ruled out too: (i) the six commodity-requirement tables — they are the **ship build costs at `0x00695B50…0x00695BF0`** already published in *Verified naval material costs* above (readers `0x004B86D0`/`0x004B8800`/`0x004B8B80`, billing city warehouse words `+0xBC…+0xD6`, never the treasury); (ii) the price-shaped dwords `2,500 / 2,500 / 2,500 / 5,000` at `0x00695C2C…0x00695C3E` — a whole-image dword scan finds **zero** references to any address in `0x00695C00…0x00695C50` (a `.text` scan over the wider `0x00695B00…0x00695C50` finds nothing but the six ship-table bases); (iii) `TEngineerDialog` (RTTI `0x00651350`, size `0x6C`, ctor `0x004D04B0`) — a thin shell of three sub-controls owning **no price array**, created dynamically through its RTTI create thunk `0x004016B3`, which has no static caller. Leading remaining lead: the two order objects at `TCity+0x100`/`+0x104` (vftbls `0x0064F7F0`/`0x0064F848`, built in the same ctor) and the dialog's dynamic vftbl chain | `fortCashCost` = $2,000, engineer rule F5 — **still a guess**; the binary offers no support either way *yet* (a fort-level cash term has been searched for and not found in any traced cost path) |
| ~~(b) The elimination path after the capture writer~~ | ~~What happens to an eliminated power's fleets, treaties, warehouse, treasury and units. Do its ships sink, pass to the conqueror, or stay in limbo?~~ — **RECOVERED** as `0x004DE860(loser, conqueror)` (country vftbl `+0x50`): **ships sink** — `0x00557210` destructs every registry record owned by the loser (task forces, ships; no transfer, no limbo); **treaties die both ways** — 23×23 relation matrix row+column cleared, every subsidy word `0xFFFF`, attitudes 100, trade-policy matrix cleared; **treasury `+0x10` is zeroed** — rule 41 contradicted; sites/cities of the loser become ownerless (`0x00518470`, type 7..0x16 → `site+0x18 = -1`); and the loser's remaining provinces are **annexed into the conqueror by display code** (`+0x0E := conqueror+100`, effective-owner `0x00514290`), not left anarchic. No warehouse-stock write is visible; the 17 per-country sub-managers `+0x850…+0x890` and item container `+0x89C` are destroyed [contents unattributed]. Land rosters and civilians are not touched by the handler. See *Verified post-capture control synchronisation and elimination* | rules 40–42 and 46: 40's ship-sinking **confirmed**, 41 **contradicted** for the treasury, 42 **confirmed**, 43's per-province anarchy **contradicted** (display-annexation model instead), 46 untested |
| ~~(c) The healing pass~~ | ~~Whether regiments in an anarchic province heal~~ — **RECOVERED**: the healing pass `0x004A1F80` (army-manager vftbl slot `+0x2C`, thunk `0x00405006`) has **no owner-state guard at all**. The heal branch `0x004A2160` is entered on the single test `word [unit+0x0C] == -1` (`0x004A1FEB`) and reads only unit fields (`<= 400 → +100`, else clamp 500; healed-unit order normalisation `SetOrder(2,-1)`, keyed on owner country `word [unit+0x18] < 7` and clear `+0xA0` on the country object at `[[0x006A4370]+0x18*4]`); the province index only selects the regiment list and keys the ordered-unit group record, and the one effective-owner call `0x00514290` runs *after* all 384 provinces to refresh the executor's `manager+0x1C` mirror, gating nothing. **Regiments in anarchic provinces heal.** A whole-image fingerprint scan (`mov word [+0x34], 0x1F4`) finds no other heal site (the two other stores, `0x005C2D34` and `0x005C2E5D`, are spawn-time initial health in constructors `0x005C2CB0`/`0x005C2DF0`). See *Verified regiment health and recovery* | army rule 47's "They still heal": **confirmed** — no guard to replace |

**Wanted once traced:** (a) is still open: the question has **narrowed** — the block once
hoped for is the University's, the ship-material tables are published, and the engineer
dialog is a shell, so a `fortCashCost` must live in the dialog's dynamically-created
control chain or in an as-yet-unlocated table; `LegacyWorldConverter.CreateStandardConstruction`
stays gated on that.
(b) is now traced — the replacement of `EliminationPlanner.Eliminate` is unblocked and the
corrections it must apply are in the row above and in *Verified post-capture control
synchronisation and elimination*; (c) is now traced — `LandBattlePlanner.Heal`'s `!acted`
gate is the binary's sentinel gate and needs **no** anarchy guard; only the chosen rule-29
timing (heal after the battles) remains a flagged divergence.

## 10. The newspaper: what row 7b chose

Row 7b composes a paper from each turn's events. **All four selection rules are chosen**
(`docs/formulas/newspaper.md` N1–N4); nothing of the original's is recovered beyond the
manual's prose. Done on the PC.

| Target | Question | What it replaces |
|---|---|---|
| (a) `UNewspaper.cpp`, `0x0055BA30`–`0x0055BB8F` | What selects the stories, in what order, and is there a cap on how many a paper prints? | N2's priorities, N3's filter, N4's cap of 12 |
| (b) The newspaper story strings in `STR#ENU.GOB` | How many story templates there are, by kind — **counts only**, no text copied | `NewspaperText`'s story kinds, which are ours |
| (c) The same path | Does the original report a rival's technology purchase? | The `TechnologyPurchasedEvent` item, chosen in N2 |

**Wanted once traced:** (a) replaces `NewspaperView`'s `Editor` and the cap; (b) tells us
which kinds of story the original has and we lack; (c) is one arm of the `Editor` switch.

## What is *not* wanted

Please do not spend time on these — they are settled well enough that a binary value would
not change anything:

- **The Resource Development Table** (yield per deposit per level). Transcribed from the
  manual and independently corroborated.
- **The technology gates on improvement levels**, and the four rail terrain gates. The rail
  gates in particular are the best-corroborated reading in the project: 1,140 corpus rail
  ends permitted, none not.
- **Gold at $200 and gems at $500 a unit.** The manual states both outright.
- **Commodity trade prices.** Transcribed from the game's own Bid and Offers screen, in three
  tiers, and the tiers agree with the recipe structure.
- **The scenario `year` epoch.** Settled: a `year` field is an offset from 1815, confirmed
  against two scenarios' own briefing text.
- **The production recipes and the labour rate.** Stated outright in `STR#ENU.GOB` and
  transcribed: nine recipes, all costing two labour a cycle.
- **The raw-resource yield curves.** The executable's table at `0x00696D98` agrees with the
  manual's Resource Development Table row for row. Its one apparent exception, fish at
  1/2/3/4 where the manual says fish is not improvable, is a source quantity rather than a
  development level — see `definitive-original-data.md`.
- **The legacy grid's six neighbour offsets.** `0x00696E70` gives NE, E, SE, SW, W, NW in
  that order, which is exactly the clockwise-from-NE reading Forge measured from the maps.
