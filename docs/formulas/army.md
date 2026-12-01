# The army: the Armoury, marching, moving by rail, and land battles

## Summary

A country buys regiments at the Armoury and moves them about its own territory. Buying
names a **category** and a count; the Armoury builds that category's **best type the
country knows**, and each regiment costs one worker of the type's grade, armaments (some
also horses or fuel) and cash. The worker leaves industry for good the moment the order is
given. The regiment stands in the capital's province from `Delivery` and may be moved from
the next turn.

A move names regiments standing together and a destination province the country owned as
the turn opened; any other destination is an **attack** (6b, under Battles below). An
**adjacent** destination is a march and costs nothing; anything further is **rail**, which
needs an unbroken line of the country's own rail and costs **five transport capacity per
armaments point**, from a budget equal to the country's whole network and separate from
what that network carries in commodities. Militia never leaves its province.

Content **v32** adds `armyTypes`: thirty rows in the executable's own order, which is what
a scenario `army` record's 0-based type indexes. There is **no new turn phase**: purchases
resolve in `Production` after the University, deliveries in `Delivery`, moves in
`Conflict` after the naval orders. The client smoke still counts fourteen phases.

6a fought nothing. **6b** adds attacks, a headless strategic battle, health and healing,
experience, entrenchment, the *effect* of a fort, and capture — with **no content bump and
no new phase**: attacks resolve in `Conflict` after the moves, and healing closes it.
Building a fort waited for 6e and is now an Engineer order (`engineer.md`, Forts).

**6d** adds **landings**: an attack on a province that does not border the regiments' own,
through a **landing site** a task force of the country established on an earlier turn
(`naval.md`, rules 29–33). The regiments cross from any coast with a sea path, up to what
the site's ships can carry this turn; the hostile fleets in the zone fight the site first,
and ships lost there **drown** the regiments that no longer fit. The survivors then fight
6b's battle unchanged. **The interception battle is a placeholder** until a PC trace
(`wanted-values.md` §8); the capacity reading is recovered (chosen rule 33 keeps standing,
its source now known) and **drowning is recovered** (`0x004A6EF0`, rule 34 below). Rules
31–37 below; still no content
bump and no new phase.

**6e** adds **elimination and anarchy**. Taking a country's capital eliminates it on the
spot (manual 692–702), and so does a capture that leaves it no province. Its remaining
provinces fall into **anarchy**: they stay its own, produce nothing, and anyone may attack
them without a war. Their local forces still defend. Its fleets go down with it, its
diplomatic posts and trade policies are cleared both ways, and from then on its orders are
set aside. Rules 38–48 below. Content **v33** only prices the fort (`engineer.md`), and
there is still no new phase.

## Confidence

`inferred`, with every price and every category/era `verified`. The executable supplies the
Armoury's bill for all thirty types and which category and era each fills; the manual
supplies the movement rules and the technology per era; the binary's technology effect
strings corroborate the manual's eras for every regular type. Eleven rules are chosen and
labelled where they appear and in the table.

**Battles (6b) are weaker.** The battle loop's shape, healing and experience are `verified`.
Casualties are a **`guess`**: a labelled placeholder until the PC trace. Rules 12–30 have
their own table under Battles.

| Claim | Support |
|---|---|
| A regiment costs a worker, armaments, cash, and for some horses or fuel | **`verified`** — the 30-record purchase table at `0x00695CD0` (`definitive-original-data.md`, "Verified army purchase costs"); **manual** 2726–2731 |
| The workers "can never return to industry" | **manual**, 2729–2731 |
| Only the best available regiment of each category can be built, and a technology replaces the old one | **manual**, 2733–2754 |
| Which category and era each of the thirty types fills | **`verified`** — the role-slot table at `0x00695528`: slots 0–7 repeat per era, the engineers are slot 8, the Generals slot 9 |
| Which technology opens each era | **manual**, the Regimental Upgrade Requirement Table, 1620–1641; **corroborated** by the `STR#ENU.GOB` technology effect strings for every regular type (below) |
| "Rifled Guns" and "Heavy Guns" are Rifled Artillery and Large Artillery | **chosen rule 10** — an inference from the manual, **now resource-backed**: the effect strings say exactly this |
| Militia is never built in the Armoury and never leaves its province | **manual**, 1645–1655 |
| Militia is not recruitable: it is "generated automatically in the province as a basic garrison", so the Armoury has no Militia row and the draft rejects it | **owner ruling**, Andy, 27 Nov 2026 ([issue #99](https://github.com/PlueRyvius/Imperialism-1-Modern/issues/99)); the garrison itself is not modelled yet |
| Minutemen, Militia and Conscripts "cannot be deployed by rail" | **manual**, 4038–4041 |
| New units start in the province of the capital | **manual**, 2675–2682 |
| A march goes to an adjacent friendly province; the train goes further in friendly territory | **manual**, 1751–1763 |
| Five transport capacity per armaments point | **manual**, 1751–1763 and 4038–4041 |
| Total transport capacity limits regiments moved by train; moving them "does not in itself use capacity already assigned" | **manual**, 1758–1760 and 2176–2179 |
| Military conflicts are resolved after production | **manual**, 640 |
| The fighting numbers | **manual**, Regiment Abilities, 4040–4072; the executable wins on firepower (Grenadiers 12.5). **Recorded and read by nothing** |
| **A category builds its best type known as the turn opens** | **chosen rule 1** |
| **Paid in `Production`, after the University, before recipes and the market** | **chosen rule 2** |
| **All or nothing per order; later orders unaffected; a category may repeat** | **chosen rule 3** |
| **Only healthy workers are taken** | **chosen rule 4** |
| **Delivered in `Delivery` to the capital's province; no capital, nothing delivered and nothing refunded** | **chosen rule 5** |
| **Rail needs both provinces on one component of the country's own rail** | **chosen rule 6** |
| **The rail budget is total capacity, separate from commodity transport, not carried over** | **chosen rule 7** |
| **Moves are all or nothing, one per regiment per turn, countries in id order, orders in list order** | **chosen rule 8** |
| **Destination ownership is read as the turn opens** | **chosen rule 9** |
| **Militia growth as a province develops** | **chosen rule 11** — not modelled; **pending** |

## What the binary said about era gates

The task was to look for an executable era gate before transcribing the manual's, because
if one existed it would win. **There is no structured technology → army table** in the
extraction. The army records carry a category slot and a bill, and nothing names a
technology.

What the executable *does* carry is the purchase screen's description of each technology,
in `STR#ENU.GOB` (`definitive-original-data.md`, the technology table's effect column):

| Technology | Effect string |
|---|---|
| Bessemer Converter | Permits Sharpshooters and Scouts |
| Rifled Artillery | Permits Field Artillery and Siege Artillery |
| Breech-Loading Rifles | Permits Rifle Infantry, Guards, and Carbine Cavalry |
| Large Artillery | Permits Railroad Guns and Mobile Artillery |
| Machine Guns | Permits Modern Infantry, Machine Gunners, and Rangers |
| Internal Combustion | Permits Armored and Mechanized regiments |

That agrees with the manual's table for **every regular type**, and it is what turns rule 10
from a guess about two unfamiliar names into a reading two sources share: the manual's
"Rifled Guns" are the technology that permits Field and Siege Artillery, which is Rifled
Artillery, and its "Heavy Guns" are Large Artillery.

**Four gates are the manual's alone**: Combat Engineers (Bessemer Converter), Saboteurs
(Dynamite), Militia (Breech-Loading Rifles) and Conscripts (Machine Guns). No effect string
names them. The militia gates are recorded and change nothing yet, since militia is never
bought and its free upgrade is not modelled (rule 11).

**Grenadiers fire 12.5** in the executable, where the manual prints 12. The executable has
one firepower figure; an infantry row's two manual columns are equal throughout, so both
carry 12.5. That second half is a reading.

**The manual's "Horse Artillery" is the executable's Light Artillery** (id 6). The importer
uses the executable's name, since a scenario record indexes the executable's table.

## The army table

Thirty rows, in the executable's order (`LegacyWorldConverter.StandardArmyTypes`). The
engineers are three eras of one category; the three Generals are never bought, carry no
price, no ARMS and no stats.

| Ids | Era | Gate |
|---|---|---|
| 0–7 Minutemen, Skirmishers, Regulars, Grenadiers, Hussars, Cuirassiers, Light Artillery, Artillery | 1 | none |
| 8–15 Militia, Sharpshooters, Rifle Infantry, Guards, Scouts, Carbine Cavalry, Field Artillery, Siege Artillery | 2 | Breech-Loading Rifles, Bessemer, BLR, BLR, Bessemer, BLR, Rifled Artillery, Rifled Artillery |
| 16–23 Conscripts, Rangers, Modern Infantry, Machinegunners, Mechanized Infantry, Armor, Mobile Artillery, Railroad Gun | 3 | Machine Guns ×4, Internal Combustion ×2, Large Artillery ×2 |
| 24–26 Sappers, Combat Engineers, Saboteurs | 1–3 | none, Bessemer, Dynamite |
| 27–29 General | — | never bought |

`arms` is the armaments in the bill wherever both exist, and the importer test asserts it.

## Buying

1. The category resolves to the type with the highest era whose technology the country held
   **as the turn opened** (**chosen rule 1**). Buy Bessemer Converter this turn and the Light
   Cavalry category gives Scouts next turn, not this one — the same "bought this turn, known
   next turn" as every other gate, because `Investment` runs last. A category with no
   purchasable type — militia, Generals, or any category in a world without a catalogue — is
   refused `NotPurchasable`.
2. Each regiment takes **one healthy worker** of its type's grade (**chosen rule 4**), its
   bill and its cash. The worker leaves the workforce for good, and this turn's recipes
   already see the smaller pool, as with the University's expert. The pool the Armoury
   draws on is the healthy workforce the turn opened with, less this turn's Trade School
   trainees and University experts, so no worker is spent twice.
3. Paid in `Production`, after the University and before any recipe and before the market
   (**chosen rule 2**), so the armaments cannot also be sold or consumed.
4. **All or nothing** per order (**chosen rule 3**): a shortage of workers, any commodity or
   cash refuses the order and charges nothing; a later order still runs against what is left;
   a category may appear twice. Affordability is checked by division, so an overflowing count
   is refused, never thrown.
5. Delivered in `Delivery` to the province holding the capital (**chosen rule 5**). That is
   after `Conflict`, so a regiment cannot be moved the turn it is bought. A country whose
   capital has gone by then gets nothing and is refunded nothing
   (`RegimentDeliveryLostEvent`).

## Moving

1. Every regiment named must exist, belong to the ordering country, stand in one province
   with the others, and not have moved this turn. The destination must be a different
   province **the country owned as the turn opened** (**chosen rule 9**). Since 6b a
   destination outside that snapshot is not refused: it is an attack (rule 12), and the old
   `NotOwnProvince` refusal is retired, kept only so no later enum value moves.
2. Militia (`leavesProvince` false) is refused on every move, march or rail.
3. **Adjacent → march**, free. Two provinces are adjacent when a cell of one is a hex
   neighbour of a cell of the other (`ProvinceAdjacency`, derived once per map at any size).
4. **Anything else → rail.** Both provinces must hold a cell in one component of the
   country's ownership-filtered rail (**chosen rule 6**: "through friendly territory" read as
   an unbroken line of own rail). Every regiment must have `movesByRail`. The order costs
   `5 × Σ arms`.
5. The budget is the country's **whole transport capacity as the turn opened** (**chosen
   rule 7**). Commodity transport does not reduce it and it does not reduce commodity
   transport; it resets every turn and is not carried over.
6. **All or nothing** per order, one move per regiment per turn, countries in id order and
   orders in list order (**chosen rule 8**). A later order naming a regiment that has moved is
   refused whole. A refusal is an event, never an exception.

## Initial armies

A scenario's `army` records become regiments at world creation, owned by the **province's
initial owner** — the owner is then stored on the regiment, so a capture can put one
country's regiments in another's province without a model change. A legacy record's third
field is a **regiment count**, so the importer writes one content `army` entry per
regiment at zero experience. A content entry's experience counts **medals**; the compiler
stores **hundredths**, medals × 100 clamped to 400, as the executable does. Every imported regiment starts at health 500. A record on an unowned province is
not placed and is listed in `WorldState.UnplacedInitialArmies`. A world with no catalogue
(any migrated package) places none, exactly as it behaved at v31.

**Chosen rule (importer):** an owned province that no legacy `army` record names is given
its owner's most common militia count and type, ties to the smaller (`s3`'s Lorraine and
Alsace); see `docs/legacy-importer.md`.

## Battles

An order whose destination the country **did not own as the turn opened** is an attack.
`Conflict` runs the naval orders, then **every move** (6a, unchanged), then **every attack**,
then **healing**. A regiment that moved cannot attack (`AlreadyMoved`), so a regiment still
acts once a turn.

**The loss formula below is a placeholder.** The recovered loop sets its shape, but it is
not the original's formula. The original combination is now recovered: there is **no
defence term and no target selection** — each army's eligible units feed one aggregate
volley pool (`0x004A7E70`), and `0x004A8040` spreads a proportional share of the
*opposing* army's pool over every eligible victim stack, both armies firing in full every
round; see *Verified per-round volley sequence* in `docs/disasm/definitive-original-data.md`.
Every number below that depends on the combination is chosen, and will be replaced when
`StrategicBattleResolver` is rewritten. The tests are built so that no test pins a casualty
figure only the placeholder produces.

### Checking an attack

An attack is checked **when it comes to resolve**, against the live state. It needs 6a's
common checks: the regiments exist, are the country's own, stand together, are not militia,
have not moved, and the destination is a different province on the map. It is then refused
with an event, never an exception, when:

- the destination does **not border** the regiments' province: `NotAdjacent`. There is no
  attack by rail (manual 1765–1770). With a ready landing site the same order is a
  **landing** instead; see *Landings* below.
- the destination is **already the attacker's**, for instance because it was taken earlier
  this turn: `AlreadyOwn`.
- its **current** owner has **no war in effect** with the attacker as the turn opened:
  `NotAtWar`. This uses the same `HasEffectiveHostility` reading as naval patrols and
  boycotts, so a war declared this turn does not count yet. A province that changed hands
  earlier in the turn is judged by its new owner, so "the invasion does not take place"
  (manual 3798–3817).

### Fighting

**Defenders** are every regiment of the province's current owner standing in it, militia
and regiments that marched in this turn included. A type with **no combat stats** (the
Generals) is not a combatant: it travels, retreats and surrenders with its side and is never
fired on. If no defender is a combatant, the province is taken **uncontested**. If the
defenders include a combatant but the attackers do not, the attack loses after 0 rounds.

`StrategicBattleResolver`, behind the internal `IBattleResolver` in the same way the price
rule sits behind `ITradeMarket`, works as follows:

1. Snapshot every combatant's health. *(binary)*
2. Loop while both sides hold a regiment with `health > snapshot / 2`. *(binary)* Stop after
   **20 rounds** regardless, and count that as a **defender win** (rule 17).
3. Each round the attackers fire, then the defenders; firing in sequence within a round
   is chosen (the binary fires both armies' full volleys in the same round). Within a
   side, regiments fire in id order, and every
   regiment above health 0 fires once:
   - `w` = 2 if `health > snapshot / 2`, else 1. *(binary)*
   - `m` = 1 + draw mod 7 (rule 18). For artillery, `m` = (m + 1) / 2 (rule 19).
   - `fp` = FPN × (100 + 25 × medals) / 100 (rule 20).
   - `scale` = [70, 80, 90, 90][min(round, 3)] (rule 21).
   - `shot` = ⌊w × m × fp × scale / 100⌋, in decimal.
   - The target is a uniformly drawn opposing regiment above health 0 (rule 22).
   - `loss` = max(1, shot × 5 / DEF), or 0 when shot is 0, with DEF ≤ 0 read as 1
     (rule 23). A defender's DEF is its entrenched figure unless it is artillery (rule 24).
     A defender's loss is then × (100 − 10 × fort) / 100 (rule 25).
   - Health is floored at 0. *(binary)*
4. The attacker wins if it still holds an eligible regiment and the battle was not stopped.
   The attacker is checked first. *(binary)*
5. Every survivor gains **+35 if its side won and +20 if not**, capped at 400. *(binary)*
   Regiments at health 0 are removed.

**Experience is stored in hundredths**: 100 is one medal and 400, four medals, is the cap.
"Three victories or five defeats earns one medal" (manual 1847–1857) is the binary's
+35/+20 against 100.

### Capture

When the attacker wins, or the province is undefended:

- `SetProvinceOwner` runs **at once**, so a later attack the same turn sees the new owner. If
  the province held the previous owner's capital, that capital is cleared through the same
  call (rule 27).
- The **previous owner's civilians** in the province are killed (manual 1162–1164). Other
  countries' civilians are untouched.
- The attackers move in.
- The defenders' survivors **retreat** to the lowest-id adjacent province their owner still
  holds, or **surrender** and are removed (rule 26).
- The province's fort level is **kept** (rule 28).
- `Conflict` runs before `Extraction`, so the captured ground **pays its new owner this
  turn**: "economic changes begin" (line 1570). This is a consequence of phase order, not a
  rule of its own.

When the defender wins, the attackers stay where they attacked from.

**Binary detail (2026-11 capture-path pass).** The writers at `0x004A5CA0`/`0x004A3830`/
`0x004A3200` set only the manager's control word; a separate synchroniser `0x004A3BC0` later
updates the map owner byte through the `+0xB8` dispatch (body unresolved — the one open link),
routes the capital through the country `+0x4C`/`+0x50` slots, and skips `owner == -1`
provinces, so **no capture code writes anarchy**. The loser's survivors retreat to a
**uniform random** own neighbour (adjacency pool capped at 12) or are removed per the type
table `LAB_00695527_1`, and a cornered unit is **destroyed**; the winner's regulars move in
(`0x004A37B0`). Civilians: no civilian write exists anywhere in the capture or elimination
paths, so the bullet above remains manual-only. See *Verified post-capture control
synchronisation and elimination* in `definitive-original-data.md`.

### Healing

At the end of `Conflict`, every regiment **not named in an accepted move or attack** this
turn gains **+100, capped at 500**. The amount, the cap and the "no movement order" sentinel
are the binary's; the timing is chosen (rule 29). A defender gave no order, so it heals the
same turn it fought. One `RegimentsHealedEvent` is emitted per country, and only when
something healed.

The sentinel is now fully recovered (`docs/disasm/definitive-original-data.md`,
*Verified order destination sentinel `+0x0C`*): it holds the destination province of the
regiment's pending move order and is stamped by the order appliers **at issuance**
(`0x004C2EAB`, `0x004C1E39`), while `MoveToProvince`, the conflict executor and the unit
constructor clear it back to `-1`. The binary therefore keys healing on a stamped
destination rather than on an accepted order, and its manager dispatcher `0x004A1E40` runs
recovery *before* order execution — we keep rule 29's placement after the battles and the
"accepted" wording; both differences are chosen and flagged for the resolver rewrite.

§9(c) is recovered too: the healing pass `0x004A1F80` reads **no province ownership
state at all**. Its heal branch is the sentinel test alone (`word [unit+0x0C] == -1`
at `0x004A1FEB`; `+100` to `<= 400`, else clamp 500 at `0x004A2160`), and a whole-image
scan finds no other heal site. Regiments standing in an anarchic province therefore
heal exactly like any others — rule 47's "they still heal" is the binary's, not a
choice — and `LandBattlePlanner.Heal` needs no anarchy guard. See *Verified regiment
health and recovery* in `docs/disasm/definitive-original-data.md`.

### Battle chosen rules

The numbering continues from 6a.

| # | Rule | Standing |
|---|---|---|
| 12 | The verb is decided by ownership as the turn opened: owned is a move, anything else an attack | chosen |
| 13 | Every move resolves before every attack | chosen |
| 14 | Attacks run countries in id order, orders in list order; the manual's army initiative is not modelled | chosen |
| 15 | An attack is checked live, so an earlier capture the same turn changes whom it is against | chosen, **manual**-shaped (3798–3817) |
| 16 | An ownerless province may be attacked without war: the anarchy rule (line 700) applied to Core's one ownerless state | chosen reading |
| 17 | The battle stops after 20 rounds, counted as a defender win | chosen |
| 18 | The multiplier is 1 + draw mod 7. The mod 7 is the **binary's**; the +1 is chosen | half binary |
| 19 | Artillery's half multiplier rounds up, (m + 1) / 2. The half branch is the **binary's**; the rounding is chosen | half binary |
| 20 | +25% firepower per medal, linear, to match "roughly twice as powerful" at four medals | chosen |
| 21 | The scale array is indexed by the 0-based round, clamped at 3. The array and the round indexing are **the binary's**; the binary applies the scale to a *victim's* loss, gated by `+0x3a` bit 0 (second army's non-cavalry units), not to the shot | binary; placement chosen |
| 22 | The target is drawn uniformly from the opposing regiments above 0 | **chosen placeholder — moot**: the binary has no target selection at all (aggregate area volley, per-stack share) |
| 23 | loss = max(1, shot × 5 / DEF). The 5 calibrates an even fight of Regulars to break in about four rounds | **chosen placeholder** |
| 24 | Entrenchment is the entrenched DEF, so the manual's 20% is not applied twice; artillery never entrenches | chosen reading; artillery from the **release notes** |
| 25 | The fort reduction, 10% a level and at most three levels, applies to artillery too | **manual** amount (3947–3959); the scope is chosen |
| 26 | Survivors retreat to the lowest-id own neighbour, else surrender | **contradicted by binary**: retreat is a uniform random own neighbour (pool ≤ 12), surrender-vs-retreat is the type-table flag `LAB_00695527_1[type]`, and a unit with no own neighbour is destroyed, not surrendered |
| 27 | ~~A captured capital is cleared with no elimination or anarchy~~ **Retracted by 6e**: the capital is still cleared, and its owner is now eliminated at once (rule 38) | was a chosen gap |
| 28 | A captured province keeps its fort level | chosen |
| 29 | Healing comes after every battle | chosen timing and intra-pass order; the amount, the cap and the sentinel's meaning (pending order destination, stamped at issuance, cleared by every move path) are the **binary's** |
| 30 | Each battle's generator is SplitMix64 seeded `turnSeed ^ Mix(ordinal + 1)`, with ordinal the 0-based battle index in the turn | chosen |

The same seed and the same orders give the same battles
(`TheSameSeedFightsTheSameBattleAndAnotherSeedNeedNot`).

**A sample battle.** Seed 42: two Regulars attack two Regulars in the open. The defender
holds after **8 rounds**. Attacker health goes 500 → 240 and 500 → 63, and each survivor
gains +20. Defender health goes 500 → 187 (+35) and 500 → 0, killed. This shows what the
placeholder does. It is not evidence for it.

## Landings

Row 6d. The naval side — establishing a site, the arrival rule and the interception battle — is
`naval.md`, rules 29–33. The mechanic as the owner stated it is `game-systems.md:272-274`:
"Amphibious landings need a fleet to spend a turn establishing a beachhead, which persists only
while you hold ships in the zone. The landing force is capped by the total armaments cost of the
ships performing it."

"Superficially, this seems exactly like an attack on an adjacent province. Once your fleets
establish a landing site, you select land forces and use the Crossed Swords attack cursor to
order them to move directly across the seas to the enemy province" (manual 1774–1777). So
there is no new order: a `RegimentMoveOrder` whose destination is an attack and **does not
border** the regiments' province is a landing when the country has a **ready site** for it.

**A ready site (chosen rule 31)** is a task force of the country holding a landing site on the
destination, established on an **earlier** turn, whose present zone still touches the
destination, checked live. If several are ready, the lowest task-force id carries.
**Executable-backed half of rule 31:** what the original actually reads is the *presence* of a
per-turn per-country stamp bit — `1 << (own_country & 0x1F)` at the destination province's
`+0xA1`, tested by the click classifier `0x004A4E80` at order-issue time. The bit is written
only inside naval resolution and wiped for every province at the start of each naval pass
(`0x005577B0`); no field anywhere stores the establishment turn, so the "earlier turn" clause is
emergent stamp timing, not a stored age — see *Verified: there is no site-age gate on landings*
in `definitive-original-data.md`.

**The checks (chosen rule 35)**, after 6a's common checks (so militia is still
`CannotLeaveProvince`), in this order:

1. An **adjacent** destination is 6b's attack, unchanged. A site never changes it.
2. No ready site: `NotAdjacent`, as before.
3. No cell of the regiments' province touches a sea zone: `NotCoastal`.
4. No sea path joins a zone touching the regiments' province and the site's zone: `NoSeaPath`.
5. 6b's `AlreadyOwn`, then `NotAtWar` (an ownerless province needs no war), against live
   ownership.
6. The load does not fit what the site has left: `NotEnoughLandingCapacity`.

**Coast and sea path (executable-backed rule 32).** The embark point is the province the army
stands in; the original never compares coasts with the site's zone and has no distance limit. A
**friendly-beachhead** order checks no coast at all: the overwater issue `0x004A3F30` gates only
on the country transport-weight budget `TCountry+0x900` (init 15 at `0x004D8CC0`, spent per order
at `0x004A3FCD`, never incremented — a lifetime allowance, not a per-turn capacity). Coast gates
exist only on the **enemy-beachhead assault** `0x004A5080`, and only when the ordering province is
not adjacent: its own coast list (province record `+0x3A` count, `+0x42` sea-zone words) must hold
a zone whose runtime node has flag byte `+0x1C` bit 2 (`0x00518A20`) **and** passes the
six-neighbour blockade predicate `0x00513CA0` (`0x00518AA0`), plus site capacity
`0x00557170` ≥ new + in-flight demand. Both guards are one-hop over the ordering province's own
list — the "embark on the site's coast" question is settled **no**. See *Verified embarkation
gate* in [`../disasm/definitive-original-data.md`](../disasm/definitive-original-data.md).

**Capacity (chosen rule 33 — a placeholder; the original's source is recovered).** The binary
aggregates transport capacity **per country** from the naval table's Cargo field (Trader 2,
Indiaman 4, Clipper 4, Paddlewheeler 8, Freighter 16, warships 0) — never from build-bill
armaments, never per site — and the landing path spends it with a random hull draw against a
per-engagement demand; see *Verified transport capacity* in
[`../disasm/definitive-original-data.md`](../disasm/definitive-original-data.md). (Scope note:
the per-site **drowning/refusal** check is a second, distinct capacity metric that *is* a
build-bill sum — Σ naval armaments cost of live hulls registered state-5 at the site,
`0x00557170`; see *Verified drowning when a beaten landing loses its capacity*. The sentence
above is about the country pool only.) The demand's
unit is still untraced, so the site-scoped armaments model below stays as the chosen rule until
that lands; what is settled is that rule 37's commodity keying has no counterpart in the
original's capacity read. A site carries **Σ over its live fleets of count ×
the armaments in the hull's build bill**; a merchant's bill holds none. A landing's **load** is Σ
of its regiments' `arms`, a type with none (a General) counting 0. Capacity is **per site per
turn**, spent **cumulatively** by the landings through it in resolution order, and a landing that
does not fit what is left is **refused whole** — all or nothing, like the rail budget. It is a
separate budget from rail and from commodity transport, and nothing carries over. Core has no
key lookup for commodities, so the armaments commodity is **the one every purchasable armed
army type's bill holds in exactly its `arms` quantity**; if that does not single one out, no
site carries anything (chosen rule 37).

**Drowning (recovered — `0x004A6EF0`).** "If any of your ships are sunk, some of your land
forces may be drowned" (manual 1780–1781). The original resolves it in the battle-report post-pass
`0x0054F340` (called from the naval resolver epilogue, and from the land pass, once per side): when
that side's task-force record is **state 5** at the site, the handler `0x004A6EF0(country, site,
report)` builds a candidate set — the fleet's country's regiments whose movement destination
sentinel `+0x0C` is the site province and whose current province is **not adjacent** to the site
(the overwater-bound units) — sums their **armaments quantities** (their purchase-bill armaments
line; Generals count 1), and compares against the surviving capacity `0x00557170`: **Σ armaments
cost of the hulls with hull > 0** across every state-5 task force registered at the site (naval
material-costs column `0x00695B90` — transports contribute 0, the escort's guns are the capacity).
If the demand exceeds that, regiments drown **one at a time, drawn uniformly at random** from the
set, each removing its own armaments weight, until the remainder fits or the set is empty. Each
pick writes a 44-byte `army` loss record into the side's battle-report loss array (type, status
`0xFFAA`, name, strength/100) after marking the regiment's health word with the same sentinel, and
the regiment is then discarded — there is no return-home. So it is **per-loss and proportional**:
nothing drowns while surviving warship armaments still cover the demand; everything drowns exactly
when that capacity is 0 — which, because transports carry 0 armaments, means an escort wiped out
drowns the whole overwater-bound set, not merely the marines "aboard". Full chain in
*Verified drowning when a beaten landing loses its capacity* in
[`../disasm/definitive-original-data.md`](../disasm/definitive-original-data.md).

**The battle (chosen rule 36).** The survivors attack through 6b's resolver and `Capture`
unchanged — same ordinal stream, same retreat and surrender, same experience, and no terrain or
sea penalty invented for landing. A **beaten** landing force stays in its source province, as a
beaten 6b attacker does. Landed regiments have acted, so they do not heal this turn. The site
**persists** after the landing (naval rule 32).

`RegimentsLandedEvent` names the task force, source, destination, arms used and room left, and
comes before the battle; `RegimentsDrownedEvent` names who drowned. A sample landing, with its
interception battle, is in `naval.md` under *Landing sites*.

### Landing chosen rules

| # | Rule | Standing |
|---|---|---|
| 31 | A non-adjacent attack with a ready site is a landing; a ready site is the lowest-id own task force holding a site on the destination, established on an earlier turn, its zone still touching the destination | chosen; the earlier turn is the **manual's** (1943) and has **no field behind it in the original** — readiness is per-turn stamp presence at `province+0xA1` (see *Verified: there is no site-age gate on landings* in `definitive-original-data.md`) |
| 32 | Troops embark from their own province; a friendly-site landing order requires no coast at order time (only the `TCountry+0x900` weight budget); an enemy-beachhead assault additionally needs the province's own coast to hold a flagged (`+0x1C` bit 2) zone passing `0x00513CA0` plus site capacity; no sea-path or distance check exists | **executable-backed** (`0x004A3F30`/`0x004A5080`/`0x00518A20`/`0x00518AA0`, see *Verified embarkation gate* in `definitive-original-data.md`); the modern `NotCoastal`/`NoSeaPath` refusals of rule 35 have no counterpart on the friendly path |
| 33 | Capacity = Σ count × armaments in each hull's build bill, per site per turn, spent cumulatively; a landing that does not fit is refused whole | **chosen placeholder**; the cap by armaments is `game-systems.md:272-274` |
| 34 | Regiments drown one at a time, drawn uniformly at random (each weighted by its own armaments quantity), until the survivors fit the remaining Σ armaments cost of live hulls at the site; candidate set = own regiments bound for the site from a non-adjacent province | **recovered** (`0x004A6EF0`, see *Verified drowning* in `definitive-original-data.md`); replaces the chosen placeholder's roster-end order and beaten/sunk all-drown branch |
| 35 | The refusal order: adjacent → 6b, then `NotAdjacent`, `NotCoastal`, `NoSeaPath`, `AlreadyOwn`, `NotAtWar`, `NotEnoughLandingCapacity` | chosen |
| 36 | The survivors fight 6b's battle unchanged; a beaten landing stays home; landed regiments do not heal | chosen |
| 37 | The armaments commodity is the one every armed type's bill holds in exactly its `arms` quantity | **verified in the drowning/transport check**: `0x005C3400` keys the purchase record on commodity **16** (`word[rec+0x02] == 16` → quantity `word[rec+0x04]`) |

Row 6d's mutations, each run, red, and reverted (the naval ones are in `naval.md`):

| Mutation | Caught by |
|---|---|
| A site is ready the turn it is established | `TroopsCannotCrossTheTurnTheSiteIsEstablishedButMayTheNext` |
| Capacity per order instead of cumulative | `TwoLandingsThroughOneSiteSpendItsCapacityCumulatively` and three more |
| Drown from the front of the roster | `AnIdleEnemyInTheSitesZoneFightsTheLanding…DrownFromTheEnd` and three more |

## Elimination and anarchy

`LandBattles.Capture` calls `EliminateIfFallen` once a capture is applied. The
`ProvinceCapturedEvent` and the retreat or surrender come first, then a
`CountryEliminatedEvent(turn, country, by, provincesInAnarchy, fleetsLost, shipsLost,
diplomaticTiesClosed, tradePoliciesCleared)`. `WorldState.IsEliminated`,
`GetEliminatedOnTurn` and `IsInAnarchy(province)` expose the result.

| # | Rule | Standing |
|---|---|---|
| 38 | Capturing the province holding a country's capital eliminates it at once, after the capture | **manual** (692–702; both Great Powers and minors, 664–666) **and the binary's**: synchroniser ancestral-capital branch → `0x004DE860`; a second entry at `0x00557594` eliminates a country whose registry sub-entries are empty — the no-land case, supporting rule 39's direction |
| 39 | A capture that leaves a country no province eliminates it even without a capital; a country with no capital that still holds land is not eliminated by losing another province | chosen |
| 40 | Its task forces and fleets go down, landing sites with them, and its hull counts are zeroed. Cargo it already carries for a deal settled in that turn's `Trade` is still at sea: a task force at war with it may still intercept it in `TradeCancellation`, and the money paid stands (naval rule 26). It intercepts nothing itself, having no task force left | **direction confirmed**: `0x00557210` destructs every registry record the loser owns — ships sink, no transfer, no limbo. The at-sea cargo clause is the remake's; the binary destroys the records, cargo question moot |
| 41 | Its treasury, warehouse, workforce, regiments and civilians stay, frozen: the workforce neither eats nor starves, civilians' work neither counts down nor finishes, nothing is bought in `Investment` | **contradicted for the treasury**: `loser+0x10 := 0`. The 17 per-country sub-managers `+0x850…+0x890` and item container `+0x89C` are destroyed [contents unattributed]; no warehouse-stock, workforce or civilian write is visible, so those clauses are neither confirmed nor denied |
| 42 | Every pact, consulate, embassy and trade policy involving it is cleared, both ways. The counts ride on the elimination event, and no `TradePolicyClearedEvent` is raised | **confirmed**: relation matrix row+column cleared, all 23 subsidy words `0xFFFF`, attitudes 100, trade-policy matrix cleared both directions (`0x004DE860` items 4, 5, 8, 9, 13, 14) |
| 43 | Elimination is permanent. Ownership is kept, and a province is in anarchy exactly when its owner is eliminated | **contradicted**: the binary annexes the loser into the conqueror by display code (`+0x0E := conqueror+100`), so the loser's provinces resolve to the conqueror through `0x00514290`; anarchy is only `owner == -1`, which no capture or elimination path ever writes to a province (sites become ownerless, provinces do not) |
| 44 | From the next turn its orders are set aside before anything is planned, with one `EliminatedCountryOrdersIgnoredEvent` (phase `Diplomacy`) only when they were not empty | chosen |
| 45 | Eliminated mid-`Conflict`, its later attacks that turn are refused `CountryEliminated`, and `Extraction`, `Transport`, `Feeding`, `Development` and `Investment` skip it. Anarchic provinces "produce no resources" | the production rule is the **manual's**; the skips are chosen |
| 46 | A regiment, civilian or ship due to it in that turn's `Delivery` is lost, as for a capital already gone (`ShipDeliveryLostEvent` for hulls) | chosen |
| 47 | An attack on an anarchic province needs no war, and its local forces defend with 6b's resolver and retreat to a neighbour still their owner's. They still heal | no war and defending are the **manual's** (700–702); healing is the **binary's** — the heal pass has no owner-state guard, anarchy never suppresses it. `wanted-values.md` §9(c) recovered |
| 48 | A war, overture, peace offer or trade policy naming an eliminated country is refused `CountryEliminated`, charged nothing | chosen; there is nobody to treat with, and no war is needed |

Rule 45's `Extraction` skip cannot be observed: an eliminated country has lost its
capital, and a country with no capital already gathers nothing. It is kept so the rule is
stated where it applies.

**A sample elimination** (`CapturingACapitalEliminatesItsOwnerAndLeavesTheRestInAnarchy`).
Home has been at war with Other since turn 2. On turn 3 Home takes Other's capital
province, and the event reads (Other, by Home, 2 provinces in anarchy, 2 fleets and 5
ships lost, 4 ties closed, 2 policies cleared). Provinces 4 and 5 stay Other's, now in
anarchy. Other's consulate and embassy with Third are gone both ways, as are its subsidy
to Third and Third's boycott of it. Its cash, fish, armaments, regiments and civilians are
untouched.

Row 6e's mutations were each run, turned a test red, and were then reverted:

| Mutation | Caught by |
|---|---|
| The fort ceiling ignores jobs under way | `AJobUnderWayCountsAgainstTheCeiling` |
| A fort job adds two levels | `AnEngineerBuildsAFortThroughoutItsProvinceAfterItsWork`, `AFortTheEngineerBuiltCutsTheDefendersLossInTheNextBattle` |
| A capture never eliminates | seven of the eight `EliminationTests` |
| An anarchic province still needs a war | `ACountryNotAtWarMayAttackAnAnarchicProvinceAndItsLocalForcesDefend`, `LaterTheSameTurnTheVictimIsRefusedAndAThirdCountryNeedsNoWar` |
| An eliminated country's orders are kept | `AnEliminatedCountrysOrdersAreIgnoredAndItsLandsNeitherGatherNorEat` |
| An eliminated workforce still eats | the same, and `CapturingACapitalEliminatesItsOwnerAndLeavesTheRestInAnarchy` |
| Fleets survive elimination | `CapturingACapitalEliminatesItsOwnerAndLeavesTheRestInAnarchy` |

## What is not modelled

The tactical battlefield and initiative; Generals in battle and morale; Combat Engineers
against forts; the war-declaration penalties the manual alludes to; victory; revival of
an eliminated country; alliances joining a war; militia growth and its free upgrade (rule 11);
regiments aboard ships as a standing state, and ship damage. No soak policy orders
regiments, so no soak number moved; nor does any soak policy capture a capital.
