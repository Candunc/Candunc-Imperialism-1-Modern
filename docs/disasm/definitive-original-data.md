# Definitive original-game information

Publication label: `definitive_original_information`

Status: This is the repository's authoritative record of observations directly recovered from the original Imperialism.exe and Data/STR#ENU.GOB. “Definitive” applies to values and resource text directly observed in those original files. Entries marked candidate or described as unresolved labels remain hypotheses, not confirmed semantics.

Source identity: Imperialism.exe SHA-256 `6afab8495db715fd9e719cffa74abe5ede4dd763428ff65d73be4edf16c9e691`; Data/STR#ENU.GOB SHA-256 `d754e503d144086051b70be53a085ae428e151908992530b8463c2e040c2d97f`.

The original binary, resource archive, disassembly listing, and audit database are not committed. The logical source names and hashes above identify the local source used for this extraction.

See [definitive-original-data.json](definitive-original-data.json) for the machine-readable record and full technology descriptions.

## Extracted tables and formulas

## Verified naval table

The executable contains 14 rows × 9 fields at `0x00698108`, with 36-byte rows. Accessors read the low signed 16 bits from each dword slot.

| ID | Ship | Firepower | Range | Armor | Hull scale | Speed | Cargo | Sea zones |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | unused/placeholder | 0.0 | 0 | 100 | 0 | 0 | 0 | 0 |
| 1 | Trader | 0.0 | 0 | 0 | 600 | 0 | 2 | 1 |
| 2 | Indiaman | 0.0 | 0 | 5 | 1000 | 0 | 4 | 1 |
| 3 | Frigate | 3.0 | 5 | 10 | 900 | 4 | 0 | 3 |
| 4 | Ship-of-the-Line | 6.0 | 6 | 20 | 1700 | 3 | 0 | 2 |
| 5 | Paddlewheeler | 0.0 | 0 | 5 | 900 | 0 | 8 | 1 |
| 6 | Clipper | 0.0 | 0 | 0 | 600 | 0 | 4 | 1 |
| 7 | Raider | 3.0 | 7 | 20 | 700 | 7 | 0 | 5 |
| 8 | Ironclad | 5.0 | 8 | 55 | 1200 | 5 | 0 | 3 |
| 9 | Advanced Ironclad | 10.0 | 10 | 60 | 1800 | 6 | 0 | 4 |
| 10 | Freighter | 0.0 | 0 | 25 | 1200 | 0 | 16 | 1 |
| 11 | Armored Cruiser | 6.0 | 9 | 50 | 1000 | 8 | 0 | 6 |
| 12 | Dreadnought | 20.0 | 13 | 70 | 2800 | 7 | 0 | 5 |
| 13 | Battlecruiser | 18.0 | 13 | 55 | 2200 | 9 | 0 | 6 |

Field 2 is stored as an armor complement: `armor = 100 - stored_value`. Field 3 is an internal hull scale used by the battle-report damage normalization path, so it should not be replaced with the manual's H number without preserving that conversion. Field 6 is the internal sorted combat-group key; field 8 is an internal combat-tier threshold used by fleet-strength aggregation, but its user-facing label remains a candidate.

## Verified naval material costs

Six 30-entry uint16 arrays at `0x00695B50`, `0x00695B70`, `0x00695B90`, `0x00695BB0`, `0x00695BD0`, and `0x00695BF0` are consumed by the ship availability, maximum-quantity, deduction, order-cost, and UI cost-list paths. The UI reader maps them to the following commodities:

| Ship | Fabric/Textiles | Lumber | Armaments | Steel | Coal | Fuel |
|---|---:|---:|---:|---:|---:|---:|
| Trader | 2 | 4 | 0 | 0 | 0 | 0 |
| Indiaman | 3 | 7 | 0 | 0 | 0 | 0 |
| Frigate | 2 | 5 | 2 | 0 | 0 | 0 |
| Ship-of-the-Line | 3 | 8 | 5 | 0 | 0 | 0 |
| Paddlewheeler | 0 | 6 | 0 | 2 | 10 | 0 |
| Clipper | 2 | 6 | 0 | 0 | 0 | 0 |
| Raider | 0 | 6 | 3 | 0 | 10 | 0 |
| Ironclad | 0 | 4 | 6 | 4 | 10 | 0 |
| Advanced Ironclad | 0 | 8 | 15 | 10 | 20 | 0 |
| Freighter | 0 | 0 | 0 | 8 | 20 | 0 |
| Armored Cruiser | 0 | 2 | 8 | 6 | 20 | 0 |
| Dreadnought | 0 | 0 | 24 | 30 | 0 | 20 |
| Battlecruiser | 0 | 0 | 18 | 22 | 0 | 20 |

The Frigate row is 2 fabric/textiles + 5 lumber + 2 armaments; the Dreadnought row is 24 armaments + 30 steel + 20 fuel. These match the legacy unit document for the documented warships. Merchant-ship rows are included from the executable even where the old document omits their recipes.

## Verified army purchase costs

The executable contains 30 seven-word records at `0x00695CD0`, with 14-byte strides. The record contains the unit ID, two optional commodity requirements, cash, and worker tier. Commodity IDs are 16 armaments, 5 horses, and 12 fuel; 65535 means no commodity.

| ID | Unit | Worker | Materials | Cash |
|---:|---|---|---|---:|
| 0 | Minutemen | untrained | - | $0 |
| 1 | Skirmishers | untrained | 1 armaments | $200 |
| 2 | Regulars | untrained | 1 armaments | $500 |
| 3 | Grenadiers | trained | 1 armaments | $1,000 |
| 4 | Hussars | untrained | 1 armaments, 1 horses | $100 |
| 5 | Cuirassers | trained | 1 armaments, 1 horses | $500 |
| 6 | Light Artillery | trained | 2 armaments, 1 horses | $1,000 |
| 7 | Artillery | trained | 2 armaments | $1,000 |
| 8 | Militia | untrained | - | $0 |
| 9 | Sharpshooters | untrained | 2 armaments | $3,000 |
| 10 | Rifle Infantry | untrained | 2 armaments | $3,000 |
| 11 | Guards | trained | 2 armaments | $4,000 |
| 12 | Scouts | untrained | 2 armaments, 1 horses | $2,000 |
| 13 | Carbine Cavalry | trained | 2 armaments, 1 horses | $3,500 |
| 14 | Field Artillery | trained | 4 armaments, 1 horses | $5,000 |
| 15 | Siege Artillery | trained | 4 armaments | $5,000 |
| 16 | Conscripts | untrained | - | $0 |
| 17 | Rangers | trained | 4 armaments | $5,000 |
| 18 | Modern Infantry | trained | 4 armaments | $5,000 |
| 19 | Machinegunners | trained | 4 armaments | $7,000 |
| 20 | Mechanized Infantry | trained | 4 armaments, 4 fuel | $5,000 |
| 21 | Armor | trained | 10 armaments, 4 fuel | $9,000 |
| 22 | Mobile Artillery | trained | 6 armaments, 4 fuel | $5,000 |
| 23 | Railroad Gun | trained | 8 armaments | $9,000 |
| 24 | Sappers | expert | 2 armaments | $5,000 |
| 25 | Combat Engineers | expert | 2 armaments | $7,000 |
| 26 | Saboteurs | expert | 3 armaments | $9,000 |
| 27 | General | expert | - | $0 |
| 28 | General | expert | - | $0 |
| 29 | General | expert | - | $0 |

The table matches the documented army costs, including horse requirements for cavalry/artillery, fuel for mechanized units, and expert-worker requirements for Sappers, Combat Engineers, and Saboteurs. The purchase-cost reader at `0x004EA700` combines these requirements with live commodity and worker prices.

## Verified army fields

The army manager has contiguous 30-entry tables indexed by army type:

| Field | Address | Storage/decode | Reader | Status |
|---|---|---|---|---|
| movement | `0x0064C660` | uint16 / `stored_value / 10` | `0x004A7F4E` | verified |
| firepower | `0x0064C6A0` | float32 / `stored_value / 10` | `0x004A7F28` | verified |
| range | `0x0064C790` | uint32 / `stored_value` | `0x004A7F33` | verified |
| unknown_combat_factor | `0x0064C718` | float32 / `stored_value` | `0x004A818A` | candidate |
| behavior_flags | `0x0064C808` | uint8 / `stored_value != 0` | `0x004A38F6` / `0x004A81C0` | verified |
| score_additive | `0x00695578` | uint32 / `stored_value` | `0x004A7F99` | candidate |
| unit_value_candidate | `0x006955F0` | uint32[30] / `stored_value` | `0x004A5AA0 / 0x004E3111` | candidate |

Movement, firepower, and range match the unit reference table for the 30 army IDs. The executable stores movement in tenths and firepower as a float scale divided by 10; it preserves a 12.5 Grenadier value where the old editor note rounds it to 12. The candidate `0x006955F0` unit-value table is preserved in JSON because army-manager routines sum and condition-weight it for internal scoring.

## Verified internal army/tactical tables

These compact tables are read by the army manager, defense minister, tactical damage, and order-list paths:

| Field | Address | Storage/decode | Reader | Status |
|---|---|---|---|---|
| composition_class | `0x00695380` | uint16[30] / `stored class value (1-3)` | `0x004A2214 / 0x004A7C85 / 0x00515156` | verified_internal_role |
| composition_lookup | `0x006953C0` | int8[4][4] / `lookup[min_class + 4 * max_class]` | `0x004A224B / 0x004A7CBC` | verified_internal_role |
| defense_power_x10 | `0x006953E8` | uint16[30] / `stored_value / 10` | `0x004ED1DF` | verified_internal_role |
| artillery_flag | `0x00695428` | uint8[30] / `stored_value != 0` | `0x004A8173` | verified_internal_role |
| unit_role_slot | `0x00695528` | uint16[30] / `stored role slot (0-9)` | `0x005C3494 / 0x005B0355` | verified_internal_role |

The artillery flag is set exactly for the six artillery records. The role-slot table repeats slots 0-7 for each technology era, then reserves slot 8 for the three engineering units and slot 9 for General records. The defense-minister power table is a related internal combat contribution: most ordinary units mirror the main firepower scale, Armor uses its alternate 60 value, and artillery/special records are zero. The composition matrix is an internal mixed-stack code; its final UI label remains open.

## Verified tactical roster and AI boundary

The original scenario `army` record is `[province, type, count]`, with
`type` zero-based into the 30-row table above, and it does not carry a duplicate
owner. **Correction (27 Nov, observed):** this section first read the third field
as experience ÷ 100, with one regiment per record. Observation in the original
contradicts that: `s1`'s one London militia record carries 2, and the original
game shows **two** Militia in London with no medals. The third field is a regiment
count, as `docs/scenario-semantics.md` ("The generator's `army` block") reads it,
and the importer now places that many regiments at zero experience
(issue https://github.com/PlueRyvius/Imperialism-1-Modern/issues/99). The
addresses below stand; the claim that the writer divides experience by 100 for
this field is retracted. The original battle setup at `0x005A4790` creates
two side controllers in fixed input order: its first side is marked `1` and
its second side `0`. For each side it invokes `0x0059B1B0`, which iterates the
source army list and allocates one 0x58-byte tactical unit object per source
entry through `0x005A5F20`. The surrounding army-manager entry at `0x004A5B10`
creates the parent battle object, calls that setup, then hands control to the
parent's virtual lifecycle entry at `0x0059FC20`.

`0x005A5F20` preserves the source stack's type field and converts its stored
experience by integer division by 100 for the tactical unit. ~~The scenario
writer at `0x004A2900` uses the same conversion when it emits the third `army`
field.~~ **Contradicted by observation** for the third `army` field, which is a
regiment count (see the correction above); what `0x004A2900` writes there is
untraced. A regiment stays one tactical unit object; it is not expanded into one
object per soldier.

`UTacPlayer`'s decision callback at `0x0059C440` consumes those side rosters,
gathers side statistics through `0x0059B5B0`, and sets per-unit orders through
its state-specific helpers. This proves a headless tactical-AI/roster boundary
and attacker-first setup order, but not deployment, legal movement, damage,
victory, or province-capture rules. Those remain deferred.

The army manager initializes its target-indexed 16-bit field from the map at
`0x004A229D`: the map routine `0x00514290` reads the source province's owner
byte and maps it to the manager's effective country/control code. The automatic
battle path writes the selected side's country code to that field, and the
tactical-completion path at `0x004A5CA0` does the same. This proves that battle
resolution updates the army manager's dynamic province-control state. The
source map-owner byte's corresponding update and the complete player-facing
capture consequences remain unrecovered, so this is not yet a complete capture
rule.

## Verified regiment health and recovery

The source regiment's signed word at `+0x34` is its health. The tactical roster
constructor at `0x005A5F20` copies that value into the tactical unit's two
initial combat values, the automatic resolver reduces it and floors it at zero,
and the battle report manual text identifies health as the persistent
per-regiment value shown after a battle. This identifies the source field; it
does **not** collapse the tactical damage and morale subfields into one value.

The turn-processing pass at `0x004A1F80` iterates the original 384 province
slots and their regiment lists. For a regiment whose source `+0x0c` word is
`-1`, it adds exactly 100 to `+0x34`, capped at 500. The manual says that
regiments which are not moving heal during their turn, which is consistent with
this sentinel branch. The writer and full semantic name of `+0x0c` have not yet
been recovered, so the exact executable-backed statement is the sentinel,
amount, cap, and scheduling pass rather than a reconstructed movement-order
model.

## Verified strategic auto-resolution loss loop

The non-tactical branch in `0x004A2900` calls `0x004A8040` once for each side
inside its battle loop. That routine first weights every eligible source stack
by one or two according to its positive `+0x34` field relative to half of its
`+0x3c` field. It then visits each eligible stack, advances the original PRNG,
derives a small integer multiplier from the result modulo seven, and combines
it with the unit's firepower table entry. The artillery flag at `0x00695428`
takes the alternate half-multiplier branch. A flag-controlled round-scale
array is exactly `[70, 80, 90, 90]`; the final integer loss is subtracted from
the `+0x34` field and capped at zero.

This is executable-backed evidence for ordering, PRNG use, artillery handling,
and zero-capped strategic losses. The loop continues only while **both** sides
retain an entry whose `+0x34` is strictly greater than half its `+0x3c` snapshot
and whose `+0x3a` bit 1 is clear. When either side has no such entry, it exits:
if the first checked side still has one it receives the `+35` post-battle
increment, otherwise the second side receives it; the other side receives
`+20`. This is the exact termination and increment-selection control flow, not
a completed player-facing battle outcome. The `+0x34` field is regiment health,
but the `+0x3a` bit 1 semantics and the ownership/capture update are still
unproven. Do not expose this loop as a finished tactical resolver or use it to
infer those rules.

Before the loss loop, `0x004A3800` snapshots each entry's `+0x34` value into
`+0x3c`. After the loop, `0x004A82B0` visits positive `+0x34` entries on both
sides. Its flag argument selects an exact `+20` or `+35` adjustment to the
stored `+0x38` experience, capped at 400. The `+35`/`+20` selection follows the
qualifying-entry branch above. The claim that the scenario writer divides that
experience by 100 when emitting the third `army` field is **contradicted by
observation** (that field is a regiment count; the corpus's small values,
typically 1--4, are counts). The manual's one-medal-per-three-victories/
five-defeats cadence still independently matches the recovered adjustments. This
proves the hundredths representation, termination control flow, experience
adjustment, and the dynamic control-field update, but not a completed capture
outcome.

The unattributed function at `0x005C4C60` is not the tactical resolver: its
strings and caller form randomized battle-report prose. Do not use that range
as evidence for tactical mechanics.

## Verified land-battle loss arithmetic (`0x004A8040`)

A 2026-11 decompilation pass closed the arithmetic of the loss routine sketched
above. The routine is a thiscall of the **victim** army with three further stack
arguments (`ret 0xc`): an integer point pool and an additive bonus — both
computed by the *opposing* army through `0x004A7E70` — and a round counter
clamped to 0..3. (An earlier version of this section called the third argument
a battle-type index; the round attribution is verified below.) It is reached through thunk `0x0040170d`, which is
called from exactly two sites, `0x004A39D2` and `0x004A39E4`, both inside the
battle-round loop `0x004A3830` documented below. (An earlier version of this
section claimed the thunk had no static callers; that was an off-by-one-page
error in the scanning script's virtual-address mapping. Corrected 2026-11-28;
any other "unbound" claim produced by that scan should be treated as suspect
until re-checked.) The arithmetic below is verified from the instruction
stream; the semantics of the pool, the bonus and the round index are recovered
in *Verified per-round volley sequence* below.

Weighting and eligibility are as documented above. The exact arithmetic:

- `S` = sum over eligible stacks of the 1-or-2 weight. If `S == 0` the routine
  returns without inflicting anything.
- Rate `K = min(100, byte[army+0x09] + bonus) * (pool / S) / 100`, signed
  integer division throughout. So each stack's loss base is its *share* of the
  pool: a stack weighted 2 has a base exactly twice a stack weighted 1 before
  the per-type tables.
- Per stack, in order: `r = prng() % 7 + 7` (uniform 7..13; the PRNG is the
  LCG `state = state * 0x343FD + 0x269EC3`, result `(state >> 16) & 0x7FFF`);
  `x = r * K * weight / 10`; if the artillery flag byte at `0x00695428 + type`
  is non-zero then `x /= 2`; then `x = trunc(x * f32[0x0064C718 + 4*type] *
  f32[0x0064C888])` where the global float at `0x0064C888` is exactly `100.0`;
  and finally, only when `+0x3a` **bit 0** is set, `x = scale[round] *
  x / 100` with `scale = [70, 80, 90, 90]` indexed by the clamped round. Bit 0
  is set at battle start only on the second army's non-cavalry units (see the
  flag section below), so this scale reduces losses for one side only. The
  result is subtracted from `+0x34`, capped at zero.
- The 30 per-type float entries at `0x0064C718`, memory order, raw (each is a
  fraction of the ×100 global, i.e. effective 0.05–0.50 per battle):
  `0.0025, 0.0015, 0.002, 0.002, 0.0015, 0.002, 0.004, 0.005, 0.0025, 0.0015,
  0.0015, 0.0015, 0.0015, 0.002, 0.003, 0.0035, 0.001, 0.0005, 0.0005, 0.0005,
  0.001, 0.0005, 0.0005, 0.0005, 0.003, 0.0025, 0.001, 0.002, 0.0015, 0.0005`.
- The artillery-flag bytes at `0x00695428`, first 30 ids, memory order:
  `0,0,0,0,0,0,1,1,0,0,0,0,0,0,1,1,0,0,0,0,0,0,1,1,0,0,0,0,0,0` — ids 6, 7,
  14, 15, 22, 23 halve (paired, eight apart, consistent with paired base/upgrade
  unit rows): against the purchase-cost id table these are Light Artillery,
  Artillery, Field Artillery, Siege Artillery, Mobile Artillery and Railroad
  Gun — every artillery type, and nothing else.
- **Truncation means a small or low-share stack can take exactly zero loss.**
  There is no minimum-one rule anywhere in this routine.
- **No defence statistic enters this routine.** Losses are a share of the point
  pool modulated by weight, the two per-type tables, and the round scale. The
  current placeholder `loss = shot × 5 / DEF` has no counterpart here.

### Verified battle-round loop (`0x004A3830`)

The two call sites of the loss routine sit in a 570-byte function taking two
army objects (`param_1`, `param_2`; each holds its unit list at `+0x14` and a
walker cursor at `+0x18`). Verified behaviour:

- Before rounds start, for every unit of both armies: `unit+0x3c = unit+0x34`
  (battle-start snapshot), then the flag helper `0x004A3B30(unit, mask, set)`
  (thunk `0x00407522`; sets `+0x3a |= mask` or clears `&= ~mask`) clears
  **both** gate bits on every unit of both armies — mask `1`, then mask `2`,
  with `set = 0`. The one asymmetric write: for the second army only, mask `1`
  is then re-*set* exactly where the per-type byte `byte[0x0064C808 + type]`
  is non-zero — a 30-entry table whose zeros are ids 4, 5, 12, 13 (cavalry),
  21 (Armor) and 27–29 (Generals). (An earlier version of this section called the helper
  a "list reset helper"; the list walkers are `0x004A3B70`/`0x004A3B90`,
  `0x004A3B30` is the flag helper.)
- Each army's `byte +0x09` is written here from the terrain table
  `(&DAT_00695568)[terrain] * 4`, where `terrain` is the **signed char at
  province-record offset `+3`** of the army's province
  (`*(int*)(DAT_006A43D4 + 0x10)` = province array, stride `0xa8`). This
  answers the open question of what writes the loss routine's
  `byte[army+0x09]`: the battle initiator, from province terrain.
- Round predicate: the loop continues fighting while **both** armies have a
  unit with `(short)(unit+0x3c) / 2 < (short)(unit+0x34)` and `+0x3a`
  **bit 1 clear** — more than half of the battle-start snapshot still in the
  stack (the division is `CDQ / SUB EDX / SAR 1`, i.e. floor toward −∞) and the
  unit not flagged. The army-1 scan is at `0x004A3925`, the army-2 scan at
  `0x004A3967`; each scan stops at the **first** passing unit and the pointer
  is used only as a found/not-found test — it never reaches the firing code,
  which walks the whole army itself (see the volley section below).
- Rounds fire as long as both scans pass. When a scan fails the battle ends:
  if army 2 is out while army 1 still has a battle-capable unit, every army-1
  unit with `+0x34 > 0` gains `+0x38 += 35` (clamped to `400`), army 2's
  survivors gain `+20` via the award helper `0x004A82B0(army, flag)` —
  `xp += 20 + (flag ? 15 : 0)` over every unit with `+0x34 > 0`, clamped to
  `400` — and the function returns `1`. Otherwise (army 1 out first, or both
  out) the helper runs `(army_1, 0)` then `(army_2, 1)`: army 1 `+20`, army 2
  `+35`, return `0`. Ties therefore go to army 2; `return == 1` is exactly
  "army 1 wins", not "army 1 survived". The same `+35`/`+20` award shape is
  the land counterpart of the naval `xp * 3 / ship_count` with a `499` clamp.

`0x004A3830` itself is reached through thunk `0x00406744`, which appears as a
data pointer at `.rdata 0x0064C96C` — the fifth entry of a handler-thunk dword
array based at `0x0064C95C` and reading `0x00408C4C, 0x00406212, 0x00403274,
0x00403D82, 0x00406744, 0x00405808, 0x004043E0, 0x00401429`; a whole-file dword
scan finds `0x00406744` exactly once in the image, at file offset `0x24BD6C` =
VA `0x0064C96C` (verified against live `read_memory`, 2026-11-29; an
intermediate revision of this section misprinted the array base as
`0x0064C66C`, which is a u16 table and holds no pointers). The array is now
fully attributed: `0x0064C95C` is not a standalone handler table but slots
`+0x34`–`+0x50` of the **army-manager vftable based at `0x0064C928`**, whose
single instance is the global `DAT_006A3338`. The object is `0x3A8` bytes:
startup init at `0x0057C5BD` calls `operator new(0x3A8)` (`0x00606F73`),
constructs through thunk `0x00408116` → `0x004A1870` (`mov EAX,ECX;
mov [EAX],0x64c928` at `0x004A1872`; then `word [EAX+0x31C] = 0xFFFF`,
`[EAX+4] = 0`) and stores the result to
`DAT_006A3338` at `0x0057C5F8`; the allocating factory `0x004A1810` repeats
the same new + vftable store (`0x004A1823`) — those stores are the only two
places in the image that hold the vftable address. The class is Ambit's
`CArmyMgr`: the slot `+0x34` handler asserts with `D:\Ambit\Cross\UArmyMgr.cpp`
(string `0x0069573C`, line `0x39B`) at `0x004A2546`. Every slot entry is an
`E9` thunk island in the `0x0040xxxx` island range; resolved from raw bytes:

| slot | thunk | target | attribution |
|---|---|---|---|
| `+0x00` | `0x00408DFF` | `0x004A1850` | destructor (deleting) |
| `+0x04` | `0x0040866B` | `0x004A18A0` | destructor (vector) |
| `+0x08` | — | `0x00485E90` | shared base stub |
| `+0x0C`/`+0x10` | — | `0x00412BF0`/`0x00412C10` | shared base stubs |
| `+0x14` | — | `0x004A1DD0` | manager method |
| `+0x18` | — | `0x004A1B80` | manager method (dispatches `[v+0x2C]`) |
| `+0x1C` | — | `0x004A1A00` | save-side cleanup (reads `DAT_006A3338`) |
| `+0x20`/`+0x24` | — | `0x004798D0`/`0x00415CE0` | shared base stubs |
| `+0x28` | — | `0x004A1E40` | turn-boundary wrapper: if `DAT_006A20F8->+0x44 == 2` calls `[+0x34]` then the game-state `[v+0x44]` (`0x004A1E65`); else `[+0x2C]`, sets `mgr+0x10 = 1`, `[+0x30]` |
| `+0x2C` | — | `0x004A1F80` | post-battle heal/aftermath |
| `+0x30` | — | `0x004A2390` | battle-record releaser (frees `mgr+0x39C/+0x3A0/+0x3A4` through slot `+0x1C` of each) |
| `+0x34` | `0x00408C4C` | `0x004A2500` | per-country dead/orphan unit sweep: walks the country array `0x6A4310..0x6A436C`, iterates each country's unit list (data field `+0x44`), frees units via unit-vtable `+0x2C/+0x30/+0x1C` |
| `+0x38` | `0x00406212` | `0x004A3200` | **unit-arrival handler**: builds the arriving-army list (units with `unit+0xC == province`) and the province garrison list (`DAT_006A43D4->0x10 + prov*0xA8 + 0x98` chain), gates on diplomacy (`DAT_006A43D0` vtable `+0x48`), and on real conflict calls the battle kickoff |
| `+0x3C` | `0x00403274` | `0x004A35E0` | manager method |
| `+0x40` | `0x00403D82` | `0x004A37B0` | places an army list's units into a province |
| `+0x44` | `0x00406744` | `0x004A3830` | **land-battle round loop** (this section) |
| `+0x48` | `0x00405808` | `0x004A3BC0` | post-battle handler (dispatched right after `+0x34` by `0x004A1EB0`) |
| `+0x4C` | `0x004043E0` | `0x004A3D90` | manager method |
| `+0x50` | `0x00401429` | `0x004A3E50` | manager method |

Who reads the array: no code takes a pointer into `0x0064C928..0x0064C97C`
(a dword scan over all of `.text` finds no immediate in that range), so every
dispatch is `mov reg,[obj]; call [reg+slot]` against the singleton instance.
Verified dispatches: slot `+0x28` is called by the end-turn pipeline at
`0x0057E041` (`mov ecx, [0x006A3338]; mov edx, [ECX]; call [EDX+0x28]`);
slots `+0x34` and `+0x48` are called by the end-of-battle helper `0x004A1EB0`
at `0x004A1EFA`/`0x004A1EFF`, which first frees the three battle fields
`mgr+0x39C`/`+0x3A0`/`+0x3A4` — but that helper's own thunk `0x004073DD` is
referenced nowhere in the image and the helper has no `E8` caller either. For
slots `+0x38` and `+0x44` no dispatch site exists in this image: each of the
eight thunks occurs exactly once (its vftable slot), and `0x004A3200`/
`0x004A3830`/`0x004A5B10` have zero direct references. The negative result was
established by enumerating every `call [reg+0x44]` encoding (disp8 and disp32,
all seven base registers — ~170 sites, each receiver-resolvable one excluded:
the game-state singleton `DAT_006A20F8` vtable, diplomacy `DAT_006A43D0`, the
per-country objects of the `0x6A4310` array, whose vftable is a different,
larger class with slots up to `+0x288`, and the battle-side-record class
`0x006695F0`), every `call [base+idx*4+disp]` SIB form with disp `0x34`/`0x44`
(none exist), and hoisted `mov reg,[reg+0x44]; call reg` pairs inside all 51
functions that reference `DAT_006A3338` (none). The battle chain is static
through its last link: end-turn pipeline → `+0x28` wrapper → `+0x38`
unit-arrival → kickoff `0x004A5B10` (thunk `0x00402C89`, sole call site
`0x004A3464`), which stores the attacker list to `mgr+0x39C` (`0x004A5BB6`),
the defender list to `mgr+0x3A0` (`0x004A5BBC`) and the battle record to
`mgr+0x3A4` (`0x004A5BC2`). The point-pool and bonus arguments are attributed
by the next section; the "battle-type index" is the round counter, and the
six halved type ids are the six artillery units.

### Verified per-round volley sequence (`0x004A7E70`): there is no target selection

Per round, at `0x004A39A1`–`0x004A39E9`, four calls run in order: the volley
builder `0x004A7E70` (thunk `0x00401c80`) once per army writing two fresh stack
slots each (`0x004A39AE`, `0x004A39C0`), then the loss routine once per victim
(`0x004A39D2`, `0x004A39E4`). The slot addressing was verified with the
push-shifted `LEA` offsets: **army 1 is damaged by army 2's pool and bonus,
army 2 by army 1's**, values passed by value, the round counter `EBX` the third
argument of all four calls (`INC EBX` at `0x004A39E9` closes the round). Both
armies fire in full in every round; there is no alternating fire.

`0x004A7E70` is a thiscall of the **firing** army, `(int* pool_out, int*
bonus_out, int round)`. It walks the army's whole unit list and for each unit
passing the round predicate adds to the two outputs:

- `pool += ((T1[type]*A[r])/100 + (T2[type]*B[r])/1000) * (int)T3[type] *
  strength / 500` — with the current strength `+0x34`, and all divisions signed
  integer via magic multiplies read off the instruction stream
  (`0x51EB851F` + `SAR 5` → /100; `0x10624DD3` + `SAR 6` → /1000; `0x10624DD3` +
  `SAR 5` → /500),
- `bonus += T4[type]`,

where `r = min(round, 3)` and the stack tables are `A = [100, 75, 50, 25]` and
`B = [0, 25, 50, 75]` (`0x004A7F14`–`0x004A7F4C`). The per-type tables, 30
entries in the memory order of the purchase-cost id table above:

- `T1`, early-round firepower, ints at `0x0064C790`:
  `5,5,5,5,3,3,9,11,8,8,8,8,5,5,12,14,10,10,10,10,10,12,15,17,5,8,10,0,0,0`
- `T2`, late-round firepower, shorts at `0x0064C660`:
  `40,60,40,40,110,90,50,30,40,60,40,40,110,90,60,30,50,70,50,40,110,90,80,30,40,40,50,90,90,90` —
  the `110,90` pairs sit on Hussars/Cuirassers (4, 5), Scouts/Carbine Cavalry
  (12, 13) and Mechanized Infantry/Armor (20, 21); the mounted and armoured
  classes are exactly the ones whose fire **grows** as `A` decays and `B` rises
  across rounds.
- `T3`, float multiplier at `0x0064C6A0`:
  `50,50,100,125,75,150,100,160,75,100,150,175,100,200,175,300,100,150,225,250,225,450,250,500,0,0,0,0,0,0` —
  zero for Sappers, Combat Engineers, Saboteurs and all three Generals: they
  contribute no firepower, yet they still count in the victim side's weight `S`
  and still take losses.
- `T4`, bonus ints at `0x00695578`: `2` at ids 6, 7, 14, 15 (the four early
  artillery types — the same ids whose own losses are halved by `0x00695428`)
  and `5` at ids 24, 25, 26 (Sappers, Combat Engineers, Saboteurs), `0`
  elsewhere.

Consequences, all structural:

- **No target selection exists at any granularity.** No unit pointer is ever
  passed from the firing side's code to the loss code — the builder and the
  loss routine take only armies. Each victim unit's loss depends on its own
  weight (2 above half snapshot, 1 below), its own `prng()%7+7` roll, and the
  shared `K = min(100, victim terrain byte + attacker bonus) * (pool / S) /
  100`, where `pool`/`bonus` come from the attacker's builder. Fire is an
  army-wide volley with a per-stack proportional share; "uniformly / weakest /
  roster order" is a question with no referent, so rule 22 is replaced by
  *area volley* the same way rule 23's constant 5 was replaced by the share
  formula.
- The first-round volley uses `T1` almost entirely; by round 3 the `T2`
  contribution peaks (`B[3]=75`) — the "attrition shifts to heavier calibres"
  shape in one formula.
- The bonus enters `K` **after** the same `min(100, …)` clamp as terrain, so a
  stack of heavy artillery adds attack strength only up to the 100 cap.

`0x004A8330` is a standalone form of the battle-capability predicate (thiscall
of an army, `+0x3a` bit-1 test and the above-half test inverted, thunk
`0x00402554`) with **no callers**: no `E8`/`E9` site and no data pointer to
either address anywhere in the file (checked against the whole 3.1 MB image
with the validated mapping). Dead code — presumably the inlined scans'
original home.

### Verified `+0x3a` flag bits

The 16-bit regiment field `+0x3a` carries the two bits the battle reads, and
neither behaves as its read sites suggest:

- **Bit 1, the "out of battle" gate, is dead in the shipped binary.** Every
  read tests it (`0x004A394E`, `0x004A398C`, `0x004A3A0D` in the round scans;
  `0x004A7F05` in the volley builder; `0x004A8080` and the damage walk in the
  loss routine; `0x004A8357` in the dead `0x004A8330`) and **no instruction in
  the whole 2.25 MB `.text` sets it**: a regex sweep of the section for every
  form that can write the byte or word (RMW immediates `80/81`, `F6/F7`,
  `0F BA`, byte/word/dword moves, `C6/C7`, shift forms `C0–D3`, both disp8 and
  disp32, SIB excluded) found the field written only by the battle-start clear
  through `0x004A3B30`, the fresh-unit initialiser (`+0x38 = +0x3a = +0x3c = 0`
  with `+0x34 = 500`, `0x005C2D1B`/`0x005C2E49`), and two record
  copy/swizzle loops that only move existing bytes (`0x0051889B`, `0x0054AEF3`).
  No `OR`, `AND` or bit-set targets the field. Apparent extra hits were each
  checked to be misaligned data (`CALL` operands, `PUSH EDI`, `INT3` padding,
  16-bit writes landing on other records' `+0x38`). So bit 1 is a reserved
  marker: a port may treat every regiment as in-battle; a save with the bit
  set would silently withdraw that stack from combat.
- **Bit 0 is the second army's round scale.** Battle start sets it on second
  army units except cavalry, Armor and Generals (table `0x0064C808` above),
  and inside the loss routine it is the sole gate for
  `[70, 80, 90, 90][round]` scaling of losses. The second army's infantry,
  guns, engineers and saboteurs take 70 % of their computed losses in round 0,
  80 % in round 1 and 90 % from round 2 on; the first army and all cavalry,
  armoured and general units take full losses in every round. Together with
  the tie rule this favours `param_2` twice, which now resolves in favour of a
  verified role assignment: **`param_1` is the attacker (the arriving army),
  `param_2` the defender (the province garrison)**. Raw evidence: the
  unit-arrival handler (army-manager vftable slot `+0x38`) ends at `0x004A345F`
  with `push EBP` (province id), `push ESI` (the garrison list, walked from the
  province record's garrison chain), `push EDI` (the arriving-army list, built
  from units whose `unit+0xC` equals the province), `mov ECX,EBX` (manager),
  `call 0x00402C89` → battle kickoff `0x004A5B10(param_attacker, param_defender,
  param_prov)`; the register→argument mapping is confirmed twice more by the
  sibling merge/unopposed calls at `0x004A3419` and `0x004A3477`, which pass the
  same `(EDI, ESI)` pair to `FUN_004A2900`. The kickoff stores attacker →
  `mgr+0x39C`, defender → `mgr+0x3A0` (in that order) and hands the pair to
  battle-record init `0x005A4790` in the same order: at `0x005A4866–0x005A4868`
  the pushes are `push EDI` (defender side record), `push EBP` (attacker side
  record), `mov ECX,ESI` (battle record), i.e. `0x0059F890(battle, attackerRec,
  defenderRec)`; the attacker side record is constructed with side byte 1 and
  the defender's with 0, and `0x0059F890` stores attacker → `battle+0x14`,
  defender → `battle+0x18`. Army 1 is therefore the arriving army. The dispatch
  site that finally invokes slot `+0x44` is absent from this image (see the
  vftable section above), so the pairing rests on the kickoff storage order —
  which is attacker-first at every one of the five verified write points.

## Verified original map geometry

The `UMap.cpp` coordinate routines establish a 108 Ã— 60 legacy cell grid. Internally, horizontal positions use a doubled coordinate, so the row-major cell index is `floor(horizontal_subcoordinate / 2) + 108 * y`; the vertical coordinate is bounded to 0 through 59. The six signed neighbor offsets are read from `0x00696E70` and `0x00696E80`.

| Direction | Horizontal subcoordinate delta | Vertical delta |
|---:|---:|---:|
| 0 | 1 | -1 |
| 1 | 2 | 0 |
| 2 | 1 | 1 |
| 3 | -1 | 1 |
| 4 | -2 | 0 |
| 5 | -1 | -1 |

The seam-normalization routine at `0x00512D13` applies the original horizontal wrap behavior, while `0x00512850` performs the row-major index calculation. This is geometry evidence only; it does not imply that the Modern engine must retain the original fixed dimensions.

## Resource-backed production formulas

The original `STR#ENU.GOB` help resources directly state the following:

- Textile Mill: 2 labor, 2 cotton_or_wool → 1 fabric
- Clothing Factory: 2 labor, 2 fabric → 1 clothing
- Steel Mill: 2 labor, 1 coal, 1 iron → 1 steel
- Metalworks: 2 labor, 2 steel → 1 armaments_or_hardware
- Lumber Mill: 2 labor, 2 timber → 1 lumber_or_paper
- Furniture Factory: 2 labor, 2 lumber → 1 furniture
- Oil Refinery: 2 labor, 2 oil → 1 fuel
- Food processing: 2 labor, 2 grain, 1 produce, 1 meat → 2 canned_food
- Transport capacity: 2 labor, 1 steel, 1 lumber → 1 transport_capacity
- Power: 1 fuel → 6 power, with up to 100 fuel per turn.
- Worker conversion: 1 food + 1 furniture + 1 clothing → 1 untrained worker; untrained worker + 1 paper + $100 → trained worker; trained worker + 2 paper + $1,000 → expert worker.

## Verified technology purchase metadata and resource-backed catalog

The executable's `STR#ENU.GOB` resources contain all 28 technology names in progression order. The technology-store code also reads a zero-based 28-entry cash-cost table at `0x0066AAE8` through the purchase paths at `0x005B0B30` and `0x005B0BB0`; the purchase record's `+0x64` field supplies that internal selector. The report displays those entries as the resource/scenario progression IDs (1-based), so the displayed ID is internal index + 1. The first two entries are starting technologies and have zero purchase cost.

| ID | Technology | Cash cost | Availability offset window | Name resource | Resource-backed effect summary |
|---:|---|---:|---|---|---|
| 1 | High Pressure Steam Engine | $0 | starting technology | `#1073[10]` | Engineers may build railroads through farms, plains, deserts, and forests. |
| 2 | Seed Drill | $0 | starting technology | `#1073[11]` | Farmers improve Grain and Produce to Level I, producing 2 per turn. |
| 3 | Cotton Gin | $1,000 | 1–5 (inclusive) | `#1073[12]` | Cotton plantations improve to Level I, producing 2 Cotton per turn. |
| 4 | Streamlined Hulls | $1,000 | 6–10 (inclusive) | `#1073[13]` | Permits construction of Clippers. |
| 5 | Square-Set Timbering | $1,500 | 6–10 (inclusive) | `#1073[14]` | All mines improve to Level II; Coal/Iron produce 4 and Gold/Gems produce 2 per turn. |
| 6 | Iron Railroad Bridge | $1,500 | 6–10 (inclusive) | `#1073[15]` | Engineers may rail swamps; Foresters improve Timber to Level I, producing 2 per turn. |
| 7 | Feed Grasses | $1,500 | 6–10 (inclusive) | `#1074[0]` | Ranchers improve Wool and Livestock to Level I, producing 2 per turn. |
| 8 | Spinning Jenny | $1,500 | 11–15 (inclusive) | `#1074[1]` | Cotton and Wool improve to Level II, producing 3 per turn. |
| 9 | Paddlewheels | $3,000 | 11–15 (inclusive) | `#1074[2]` | Permits construction of Large Merchant Ships and Raiders. |
| 10 | Steel Plows | $3,000 | 16–20 (inclusive) | `#1074[3]` | Grain and Produce improve to Level II, producing 3 per turn. |
| 11 | Bessemer Converter | $3,000 | 21–25 (inclusive) | `#1074[4]` | Permits Sharpshooters and Scouts, and upgrades Light Infantry and Hussars. |
| 12 | Compound Steam Engine | $6,000 | 21–25 (inclusive) | `#1074[5]` | Engineers may rail hills; Foresters improve Timber to Level II, producing 3 per turn. |
| 13 | Rifled Artillery | $7,000 | 26–30 (inclusive) | `#1074[6]` | Permits Field Artillery and Siege Artillery, and upgrades older artillery. |
| 14 | Breech-Loading Rifles | $10,000 | 26–30 (inclusive) | `#1074[7]` | Permits Rifle Infantry, Guards, and Carbine Cavalry, and upgrades older regiments. |
| 15 | Advanced Iron Working | $12,000 | 31–35 (inclusive) | `#1074[8]` | Permits construction of Ironclads. |
| 16 | Power Loom | $12,000 | 31–35 (inclusive) | `#1074[9]` | Cotton and Wool improve to Level III, producing 4 per turn. |
| 17 | Mechanical Reaper | $12,000 | 36–40 (inclusive) | `#1074[10]` | Grain improves to Level III, producing 4 per turn. |
| 18 | Commercial Fertilizer | $12,000 | 41–45 (inclusive) | `#1074[11]` | Produce improves to Level III, producing 4 per turn. |
| 19 | Oil Drilling | $12,000 | 41–45 (inclusive) | `#1074[12]` | Permits Drillers, Oil Level I, oil prospecting in Desert/Tundra/Swamp, Refineries, and Power Plants. |
| 20 | Barbed Wire | $25,000 | 46–50 (inclusive) | `#1074[13]` | Livestock improves to Level II, producing 3 per turn. |
| 21 | Steel Armor Plate | $20,000 | 51–55 (inclusive) | `#1074[14]` | Permits warships with larger guns and heavier armor. |
| 22 | Large Artillery | $40,000 | 56–60 (inclusive) | `#1074[15]` | Permits Railroad Guns and Mobile Artillery, and upgrades older artillery. |
| 23 | Dynamite | $40,000 | 56–60 (inclusive) | `#1075[0]` | Engineers may rail mountains; Foresters improve Timber to Level III (4); all mines reach Level III (Coal/Iron 6, Gold/Gems 3). |
| 24 | Marine Engineering | $40,000 | 56–60 (inclusive) | `#1075[1]` | Permits construction of Armored Cruisers. |
| 25 | Machine Guns | $40,000 | 61–65 (inclusive) | `#1075[2]` | Permits Modern Infantry, Machine Gunners, and Rangers, and upgrades older regiments. |
| 26 | Chemistry | $100,000 | 61–65 (inclusive) | `#1075[3]` | Drillers improve Oil to Level II (4); Ranchers improve Livestock to Level III (4). |
| 27 | Improved Range-Finding | $120,000 | 66–70 (inclusive) | `#1075[4]` | Dreadnoughts and Battle Cruisers may use Oil rather than Coal. |
| 28 | Internal Combustion | $150,000 | 66–70 (inclusive) | `#1075[5]` | Permits Armored and Mechanized regiments and upgrades older units; Drillers improve Oil to Level III, producing 6 per turn. |

The 26 non-starting technologies receive an inclusive pseudo-random availability offset from the 26 two-word windows at `0x0066ABA4`, initialized by `0x005AF330`; the two starting technologies have no generated window. These are executable turn-offset ranges, not a claim that the earliest boundary is the only arrival date. The effect summaries and structured `effects` arrays are direct normalizations of the corresponding description strings, not guesses about numeric data. The same archive provides `Purchased in [1:year]`, one- and two-prerequisite templates, and the purchase-screen labels for cost, benefits, details, and purchase/cancel actions. The final conversion from these offsets to the displayed calendar year remains a model simplification.

### Verified technology prerequisite graph

The technology-store reader at `0x005B0A90` reads the prerequisite pair for the
requested 1-based technology ID from `0x0066AC10 + 4 * id`; its two field reads
are at `0x005B0AA1` and `0x005B0AB9`/`0x005B0AE0`. The table is 29 rows of two
little-endian signed 16-bit IDs: row 0 is the all-zero sentinel, rows 1–28 use the
same one-based namespace as scenario `tech` records, and zero in either field means
no prerequisite. The store UI calls this reader at `0x005B1768`.

| ID | Prerequisite IDs, in stored order |
|---:|---|
| 1–4 | — |
| 5 | 1 High Pressure Steam Engine |
| 6 | 1 High Pressure Steam Engine |
| 7 | — |
| 8 | 7 Feed Grasses; 3 Cotton Gin |
| 9 | — |
| 10 | 2 Seed Drill |
| 11 | — |
| 12 | 6 Iron Railroad Bridge |
| 13 | — |
| 14 | 11 Bessemer Converter |
| 15 | — |
| 16 | 8 Spinning Jenny |
| 17 | 10 Steel and Iron Plows |
| 18 | 10 Steel and Iron Plows |
| 19 | — |
| 20 | 7 Feed Grasses |
| 21 | 15 Advanced Iron Working |
| 22 | 13 Rifled Artillery |
| 23 | 5 Square-Set Timbering; 12 Compound Steam Engine |
| 24 | 9 Paddlewheels; 10 Steel and Iron Plows |
| 25 | 14 Breech-Loading Rifles |
| 26 | 19 Oil Drilling |
| 27 | 24 Marine Engineering |
| 28 | 26 Chemistry |

## Verified executable raw-resource output curves

The executable contains a 23-row × 4-byte raw-resource production table at `0x00696D98`. It uses the same slot namespace as town/warehouse output, but only the map-deposit rows are nonzero:

| Resource ID | Resource | Level 0 | Level 1 | Level 2 | Level 3 |
|---:|---|---:|---:|---:|---:|
| 0 | cotton | 1 | 2 | 3 | 4 |
| 1 | wool | 1 | 2 | 3 | 4 |
| 2 | timber | 1 | 2 | 3 | 4 |
| 3 | coal | 0 | 2 | 4 | 6 |
| 4 | iron | 0 | 2 | 4 | 6 |
| 5 | horses | 1 | 1 | 1 | 1 |
| 6 | oil | 0 | 2 | 4 | 6 |
| 17 | grain | 1 | 2 | 3 | 4 |
| 18 | fruit | 1 | 2 | 3 | 4 |
| 19 | fish | 1 | 2 | 3 | 4 |
| 20 | livestock | 1 | 2 | 3 | 4 |
| 21 | gems | 0 | 1 | 2 | 3 |
| 22 | gold | 0 | 1 | 2 | 3 |

The companion selector at `0x00696DF8` tells the reader at `0x00513610` whether to use the low or high nibble of `resource_record+0x0C`; high-nibble resources are coal, iron, oil, gems, and gold. Fish uses the low nibble, so its 1/2/3/4 row is a stored source quantity rather than a confirmed civilian development level; the exact adjacency calculation remains unresolved.

Most rows directly confirm the manual's Resource Development Table: cultivated resources use 1/2/3/4, coal/iron/oil use 0/2/4/6, horses use flat 1, and gold/gems use 0/1/2/3. Fish is an important exception: the executable row is 1/2/3/4, while the manual describes fish as one per adjacent water source and not civilian-improvable. That tells us this table's fish input is a production-count/adjacency quantity, not a confirmed fish development level. The zero rows 7–16 are not missing data; they are processed-commodity slots that cannot be map deposits. The town output reader at `0x005B73E0` consumes this table. The adjacent class-gate bytes at `0x0066D770` are also verified as a production filter, but their remaining internal labels are still open.

## Town industrial development: executable rules

The original executable contains a `TTown` record (`0x0066D780`, 0x50 bytes) and a per-update method at `0x005B7570`. A town must first be eligible (`+0x4D`) and pass the six-neighbor map/transport query at `0x00513CA0`, which is the executable form of the manual's connected depot/port requirement.

The update method uses `age = current_turn - creation_turn`:
- Material progress is considered only when `age > 4` and age is even. Each eligible material channel rises by exactly 1, capped by both half of its town raw-output bucket and one quarter of the matching capital-city capacity (rounded up).
- The first three material channels use internal capital-capacity IDs 1, 5, and 3. The fourth channel uses a province-record condition and has no direct capital-capacity lookup in this method. The factory-name mapping for those numeric IDs remains deliberately open.
- Consumer-good progress is considered only when `age > 9` and age is odd. It is capped at half of the corresponding material progress and by the central consumer-capacity sum. This is the exact executable form of the manual's “materials first” and “goods capped at half material output” description.

The traced update changes production counters, not a direct hamlet/village/town map-sprite field. The two growth messages are present in `STR#ENU.GOB` block #99 (strings 12 and 13), but the separate visual/message threshold consumer remains pending; no fixed threshold is being invented here.

### Port connection: executable predicate

`0x005B7830` calls the `UMap` predicate at `0x00513CA0` before treating an
eligible town/port as connected. The predicate inspects the six original hex
neighbours. Its ocean branch calls `0x00561510`, which builds a bit mask of
eligible task forces at the target. It scans the global `TShip` list at
`0x006A3EDC`, requiring the target `UOcean` at `TShip+0x08`, an active
`TTaskForce*` at `+0x0C`, and task-force state 3 or 4 at `TTaskForce+0x08`; the
country bit comes from `TShip+0x14`. It returns blocked only when a hostile
eligible country's bit is present and the port owner's bit is absent; this is
executable evidence for the manual's *undisputed* enemy-control rule, rather than
a presence-only fleet rule.

The river branch calls `0x00563B70`, which follows the original river-code
transition tables at `0x0065C632`/`0x0065C668` (with a 100-cell safety bound).
It reports a different raw land `NationZoneA` before its route reaches ocean, and
`0x00513CA0` accepts the route only when that report is clear. Thus a river port's
connection is path-sensitive and ownership-sensitive in the original. The modern
core now reifies the map transition geometry and its 100-cell guard.

The scenario fleet representation and map bridge are recovered. The `.scn`
loader at `0x00581E60` dispatches `ship` records to the four-field big-endian
reader at `0x00582720` and `zone` records to `0x00582FA0`; both handlers resolve
their zone id through `0x0055F100`. The `ship` fields are `(country, type,
zone, count)` and create one `TShip` at `0x0054F8E0` per `count`. The created
record has the resolved `UOcean` object at `+0x08` and its owner country id at
`+0x14`. `UOcean` maps raw ocean region `r` to a 0x48-byte runtime entry at
`r - 0x17` through `0x00563300`; therefore a scenario zone id `z` maps to raw
ocean region `z + 0x17`. The loader runs in setup state 2 at `0x0057DA70`,
after state 3's map/zone preparation and before the per-power post-load calls.
Fleet placement is now executable-backed, while mission eligibility, range,
and movement remain open.

### Strategic mission construction: partial behavioral trace

The original AI submits strategic work through `UCountryAuto` at `0x004E8540`.
It calls the mission factory at `0x005350D0`, appends the resulting object to a
queued-mission collection by virtual method `+0x30`, and marks the relevant
country-side work flags pending. Factory case 4 instantiates the
`TBlockadePortMission` vtable at `0x0065AC60`; cases 0 and 2 install the
`TControlSeaZoneMission` vtable at `0x0065A740`. The control mission handler
at `0x005387F0` reads its target from object `+0x14`, enumerates `TPortZone`
entries through `0x00561C80`/`0x00561D40`, and adjusts a zone-local result when
an entry matches that target. Those iterators are not active fleet records. The
fleet record is `TTaskForce` (vtable `0x0065C468`):
`0x00553BC0` attaches its ships by writing `TShip+0x0C`, and the port predicate
uses task-force state 3 or 4. The command dispatcher `0x0055A160` maps action 12
to state 3 (`patrolling` in the status renderer), action 14 to state 6
(`blockading`), and action 16 to state 5 (invasion). State 6 does not qualify for
the port predicate. State 4 is not a player-facing mission: the navy refresh at
`0x00557560` rebuilds a per-country task force, prunes members, and invokes the
target's virtual `+0x38` predicate. The base `UOcean` implementation at
`0x0055E840` returns false and selects state 4 for ordinary sea zones, whereas
the `TPortZone` override at `0x00561680` returns true and selects state 7.
Thus state 4 is an automatic target-type resolution outcome, not a recovered
Modern command.

The phase routine at `0x0057F280` performs per-power updates, calls the navy
manager refresh `0x005577B0`/`0x00557560`, then calls `0x005578A0`. That follow-on
resolves task-force interactions with randomized checks and clears/rebuilds
manager state. This establishes the local naval-resolution order, but not the
relative order of a specific production/extraction query or a modern equivalence
for original naval combat.

The global phase-name table at `0x005421E0` names the surrounding high-level
turn phases as diplomacy, trade, city, civilians, military, money lenders,
deal book, and strategic battle report. It establishes that city/civilian and
military work are distinct original phases, while `kOptPhTransport` is an
optional UI phase. Since the table formats enum values rather than advancing
the phase state, it does not establish the exact extraction-versus-navy
interleaving; that ordering remains deferred.

### Fleet movement and range

The strategic movement record is `TTaskForce`: construction records the current
ocean/port-zone object at `+0x18`, while a requested destination is staged at
`+0x0C`. `0x005533F0` runs the graph search at `0x00560F80` from that requested
destination, begins from the current object, and repeatedly selects an adjacent
node with lower shortest-path distance. The number of selections is capped by
`0x00554A80`'s minimum `sea zones` value across the selected ship types. It then
writes the resulting reachable leg back to `+0x0C` and selects task-force state
1. `0x00556100` resolves state 1 by assigning that object to every member's
`TShip+0x08` and marking the task force complete.

`0x005610B0` caches shortest-path distances between the runtime ocean/port-zone
objects. Its pathfinder walks each node's runtime movement adjacency list
(`+0x28` with count at `+0x30`). The graph is generated from the map rather than
serialized by a scenario: UMapper allocates a base `UOcean` for each raw sea
region beginning at `0x17`, then UOcean setup (`0x00562340`) invokes
`0x00563F50`. That builder scans every `108 × 60` map cell, resolves its
base-ocean or eligible-port `TPortZone` node, and checks its six
`0x0055E360` hex neighbours. Distinct valid nodes are duplicate-checked and
linked reciprocally. The helper has row-dependent hex geometry, does not wrap
north/south, and wraps east/west only when the map seam flag at `+0x20` permits
it. `0x005635E0` creates the port-zone nodes from original eligible port
geometry and attaches them to this graph. Thus the original moves a fleet up to
its slowest member's strategic allowance along a shortest path in one
resolution; it does not move a fleet directly to a remote selected destination.
Whether a queued player order automatically reissues after a partial leg, and
the lifecycle for ports created or removed after setup, remain open. State 5
landing and state 6 blockade are not being conflated with this state-1 sailing
rule.

## Additional cost-table leads

The `UCity.cpp` constructor creates these records as generic cost objects. Methods at `0x004B7080`, `0x004B7210`, and `0x004B7320` calculate availability, deduct commodities/cash, and produce order costs. Their owning action/list labels remain unresolved:
- `0x00695C50`: 9 records; each is 2 paper + expert worker, with cash values $1,500, $500, $1,000, $1,000, $2,000, $1,000, $1,000, $2,000, and $5,000.
- `0x00695CDE`: 7 records with stored IDs 1-7; all fields duplicate authoritative army records 1-7.

## Still candidate

The cash-table leads at `0x0065046A`, `0x00650650`, and `0x00650660` are preserved in JSON, but their exact city-action labels remain unresolved. The verified unit purchase tables are now separate from these general cash-action leads.

## Source

- Executable: `Imperialism.exe`
- SHA-256: `6afab8495db715fd9e719cffa74abe5ede4dd763428ff65d73be4edf16c9e691`
- W32Dasm audit: `local disassembly audit database (not committed)`
