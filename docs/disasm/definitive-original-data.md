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

Field 2 is stored as an armor complement: `armor = 100 - stored_value`. Field 3 is an internal hull scale used by the battle-report damage normalization path, so it should not be replaced with the manual's H number without preserving that conversion. Field 6 is the internal sorted combat-group key. Field 8 is the verified naval combat tier: `0x0055A780` only lets ships with `field 8 >= engagement band` fight, and its maximum sets the battle's opening band (read at `0x0055AD32` as the short at `0x00698128 + type*0x24`; warships carry tiers 1–4, support ships 0). Field 2 is likewise verified in use: the per-shot damage formula multiplies by it, so armour reduces naval damage linearly (see *Verified naval battle resolution*).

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
| behavior_flags | `0x0064C808` | uint8 / `stored_value != 0` | `0x004A38F6` | candidate |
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
owner-byte update and the elimination consequences are recovered in
*Verified post-capture control synchronisation and elimination* below; the
map `+0xB8` `SetProvinceOwner` body itself remains the one unresolved link.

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
this sentinel branch. The sentinel's full lifecycle is now recovered in
*Verified order destination sentinel `+0x0C`* below: `+0x0c` is the destination
province of the regiment's pending move order, and `-1` is "no order issued".

**§9(c): anarchy does not suppress healing.** The healing branch is entered
on exactly one test — the unit's *own* sentinel word, `CMP word [EDI+0xC],-1;
JZ 0x004A2160` at `0x004A1FEB` — and the branch body `0x004A2160-0x004A219B`
reads only unit fields: health `word [+0x34]` `+100` if `<= 400` (`CMP AX,0x190`),
else clamped to `0x1F4` = 500; then an order normalisation `SetOrder(2, -1)`
for healed units of the seven great powers whose country object's `+0xA0`
flag byte is clear — the gate (`0x004A2179-0x004A219B`) reads `CX`, loaded at
`0x004A1FE7` as the unit's **owner country** word `+0x18` (same instruction
pair that loads the sentinel), `< 7`, then
`[[0x006A4370] + owner * 4] + 0xA0 == 0`, where `0x006A4370` is the
runtime-initialised per-country object pointer array (zero at image load,
indexed by country exactly as at `0x004D4439`/`0x005C26A0`, and the same
`+0xA0` byte read by the elimination notification). The destination `-1`
leaves the unit healing-eligible. Nowhere in the pass is a
province owner or anarchy state read. The province index serves only to select
the list head (`[game +0x10 → world] + 0x98 + idx * 0xA8`) and to key the grouped
order record built for *ordered* units (record word `+0x10`). The effective-owner
getter `0x00514290` is called once per province only *after* all 384 provinces
have completed (`0x004A229D-0x004A22B6`), refreshing the manager `+0x1C` mirror
the conflict executor later reads — it gates nothing in this pass. A regiment
standing physically in an ownerless (anarchic) province therefore heals under
the same single condition as anywhere else: no destination stamped at `+0x0C`.
Retreating defenders satisfy it trivially, since `MoveToProvince` clears the
sentinel.

**This is the only heal site.** A whole-image scan for the heal fingerprint
`mov word [reg+0x34], 0x1F4` finds three stores — `0x004A216A` (the clamp
above) and `0x005C2D34`/`0x005C2E5D` inside the derived regiment constructors
`0x005C2CB0` and `0x005C2DF0`, which are spawn-time initial health 500, not
recovery — and there is no `add word [reg+0x34], imm` form anywhere in the
image. The pass's identity as the healing slot is confirmed on the army-manager
vftbl `0x0064C928`: slot `+0x2C` (`.rdata 0x0064C954`) holds thunk
`0x00405006` = `JMP 0x004A1F80`.

## Verified order destination sentinel `+0x0C`

The regiment word at `+0x0C` is the destination province index of the pending
movement order; `-1` means "no order", and that is exactly the healing gate
above. It pairs with the dword at `+0x08`, the order kind. The value space is
a province index or `-1`, not a flag: every reader sign-extends
(`0F BF 4? 0C`, 194 sites) and compares, and there is no compare-immediate
form. Both fields are written together through two unit-vtable slots:

- `+0x28` = `MoveToProvince` at `0x005C3200` (thunk `0x0040574A`);
- `+0x34` = `SetOrder` at `0x005C2630` (thunk `0x004033AA`):
  `mov [ECX+8],EAX; mov [ECX+0xC],DX; mov EAX,1; ret 8` — first argument is the
  kind dword stored at `+0x08`, second is the destination word stored at
  `+0x0C`. A `ret 4` no-op variant sits at `0x005C2610`, and the cancel helper
  at `0x005C2660` zeroes the **kind** only (`mov EAX,[ECX+8]; sub EAX,2;
  je …; mov [ECX+8],0`) — cancelling leaves a stale destination in `+0x0C`, so
  only the paths below clear it back to `-1`.

**Set — stamped at order issuance, not at execution:**

- the land order applier at `0x004C2E9A-0x004C2EAB`:
  `MoveToProvince(dest); SetOrder(7, dest)` — the regiment is relocated first
  (which clears the sentinel) and the destination is then stamped back;
- the stacked-unit applier at `0x004C1E2F-0x004C1E39`: per unloaded regiment
  `MoveToProvince(dest); SetOrder(0x0A, dest)`;
- both applier pairs co-occur as handler entries in five sibling `.rdata`
  tables at `0x00650960`, `0x00650B28`, `0x00650C90`, `0x00650DF0` and
  `0x00650F50` (row pitch `0x1C8`) — one row per order-issuer class;
- the 0x14-byte order record (record vftbl `0x0066A9A8`) mirrors the
  destination in its own `+0x0C`: constructor `0x005AE041` stores kind `0x0A`
  at `+0x4` and the destination at `+0xC`; setter `0x005ADD90` stores kind and
  destination (`+6 = 4`, or `3` when the kind is 5);
- scenario/AI spawns construct units that already hold an order: the derived
  constructors `0x005C2940` and `0x005C2F50` (thunks `0x00404B33` and
  `0x00407A72`) take order arguments and have 12 + 22 static call sites
  (`0x004D992E`, `0x004DA49B`, `0x004DAD64`, `0x004DFE5F`, `0x0054A7B6`,
  `0x005825AA`, `0x00598BEB`, …).

**Clear — back to `-1`:**

- the unit base constructor `0x005C2530` at `0x005C25B8`: every new regiment
  starts order-free; there is no reset method on a live unit (no thunk targets
  the constructor);
- every insertion path inside `MoveToProvince` itself (`0x005C32D0`,
  `0x005C332B`, `0x005C3381`, all `66 C7 4? 0C FF FF`): physically relocating a
  regiment always erases the stamp — which is why both appliers re-stamp
  immediately after moving;
- the conflict executor (army-manager vftbl slot `+0x30`, `0x004A2390`): it
  groups regiments by destination and country, and for every group whose
  destination province's recorded controller (manager `+0x1C` country array) is
  the group's own country it re-enters the province (`+0x28` call at
  `0x004A2458`) and clears with `SetOrder(0, -1)` (`+0x34` call at
  `0x004A2461`). Groups with a foreign destination branch to the attack
  grouping at slot `+0x38` (`0x004A3200`);
- the army-manager pass at `0x004A5080` (thunk `0x00404BFB`) executes a stored
  move and clears: `MoveToProvince(unit+0x0C); SetOrder(0, -1)` at
  `0x004A5513`/`0x004A551C`;
- the healing pass also normalises the order of the units it heals: a regiment
  whose sentinel *is clear* (it just healed), with owner country word `+0x18`
  `< 7` and clear `+0xA0` byte on its country object (pointer array
  `0x006A4370`), gets `SetOrder(2, -1)` inside the heal branch at
  `0x004A2179-0x004A219B` — kind 2 with no destination. It runs on the
  healing path only, after the health update and before the list advance
  `MOV EDI,[EDI+0x14]` at `0x004A219E`.

**Dispatch and intra-pass order.** The healing pass and the executor are slots
`+0x2C` and `+0x30` of one army-manager vftbl at `.rdata 0x0064C928` — the
table whose `+0x28…+0x60` slice the earlier "handler thunk array at
`0x0064C95C`" note describes. Its slot `+0x28` (`0x004A1E40`) is a
self-dispatch wrapper: in the normal branch it calls `+0x2C` (healing and
order grouping), sets manager `+0x10 = 1`, then calls `+0x30` (the executor),
so recovery runs **before** order execution on the same object; when the game
setting word `[*0x006A20F8] + 0x44` equals 2 it instead calls `+0x34` and the
game object's slot `+0x44`. The vftbl is installed only by the factory at
`0x004A1823`/`0x004A1874` (`push 0x3A8` allocation, `word [+0x31C] = -1`) and
returned by the getter at `0x004A182C`; no dword, thunk or call anywhere in
the image references the factory, the getter, or the wrapper thunk
`0x00408D00` (whole-image unaligned scan). The manager is therefore
instantiated and driven dynamically, and the turn-phase call site of slot
`+0x28` is not statically recoverable.

**Excluded lookalikes.** `0x005C29F0` also stores to `+0x0C`
(`66 89 51 0C` at `0x005C2A59`), but its `EDX` is the constant 3 from the
prologue `mov EDX,3` — a template initialiser, not an order stamp. The
`mov word [+0xC], 1` sites in dialog-widget constructors
(`0x004C59E3`, `0x004C6264`, `0x004C630F`, vftbls `0x00650A70`/`0x00650E90`)
are unrelated widgets that happen to share the offset.

The observable who-heals rule the sentinel implements is: a regiment recovers
at conflict processing if and only if no issued order has stamped a
destination on it since the last clear. That keys on order **issuance** (the
applier stamps), whereas the reimplementation heals regiments "not named in an
accepted move or attack" (rule of `docs/formulas/army.md` *Healing*). The two
agree whenever a rejected order is also un-stamped, and diverge otherwise; the
intra-pass order (recovery before execution, above) differs from the chosen
rule-29 timing (healing after the battles).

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
`0x0064C66C`, which is a u16 table and holds no pointers). The array's row
meaning is still open. The point-pool and bonus arguments are attributed by the next
section; the "battle-type index" is the round counter, and the six halved
type ids are the six artillery units.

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
  the tie rule this favours `param_2` twice, which fits `param_2` being the
  defender — but the dispatch array at `0x0064C95C` has not yet confirmed the
  role assignment, so attacker/defender remains candidate.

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

### Verified naval battle resolution (`0x0055A780`)

The fleet-versus-fleet battle itself is one function: `0x0055A780`, reached through
thunk `0x00407C34` from exactly three call sites — `0x0055566F` (in `0x00555420`),
`0x00555D90` (in `0x00555D10`) and `0x0055842C` (inside the task-force pair resolver
`0x00557F10`, i.e. the routine `0x005578A0`'s per-pair pass reached through
`0x00558960`). It takes two fleets, `param_1` and `param_2`, and writes its outcome
into its own frame; nothing is returned in a register. All addresses below were
re-verified against raw bytes (`.text`), not decompiler output alone.

**Records.** A fleet keeps its ships in a singly-linked list at `+0x10` (node: ship
object at `+0x00`, next at `+0x04`). Ship: type word `+0x04` (index into the naval
table), hull word `+0x1C`, experience word `+0x30` (level = value/100). Fleet:
destroyed flag byte `+0x26`, leader pointer chain `+0x14` → record `+0x20`, leader
experience word at that record's `+0x10`, and a per-fleet threshold-class word `+4`
selecting `0.95` (class 1) or `0.8` (class 2) below. The loop nulls the local fleet
pointer when that side's destroyed flag is set, so a destroyed fleet counts as zero
ships afterwards.

**Rounds are bands, not volleys.** Band `B` starts at the maximum field 8
(combat-tier short at `0x00698128 + type*0x24`) over both fleets. Each round, per
side and per wave `w` from 1 to that maximum, strength is summed over ships with
`tier ≥ w`: `(xp/100 + 5 + 10*firepower) / 10` (integer divide, truncating), where
`firepower` is field 0 (`0x00698108 + type*0x24`); the sum is multiplied by the
leader bonus `1.0 + 0.1*(leader_xp/100)`. The side ratio `A/B` is tracked per wave,
keeping each side's best wave and its best-wave ratio.

**Band walk.** The engagement band is nudged by a weighted coin
(`prng() % (pA + pB) < pA`), where each `p` is that side's average band strength
times 10, times `leader_xp + 10`; the winner of the coin shifts `B` by −1 or +1
depending on whether its best wave lies below or above the opening band. `B` is
clamped to ≥ 1, and `B > max tier` ends the battle without an annihilation
(timeout).

**Damage.** Each side fires at the enemy ships whose tier ≥ `B`. Per shot a target
is accepted with `prng() % own_total_ships < band_ship_count` (uniform targeting
that only lands on in-band ships); the number of shots is the `min` of the two
band/own counts (`0x0055AE30`–`0x0055AE5C`). Per accepted hit, with `r1`, `r2` two
independent `prng() % 100` rolls and `R` the shot-concentration ratio computed at
`0x0055AE3A`–`0x0055AE5C` (min-of-counts divided by the defender band figure; the
exact numerator/denominator pairing is still being confirmed):

    damage = round(0.5 + 0.01 * (100 - armor_victim) * ((100 + r1 + r2) * 0.005) * R)
    hull   -= damage                                  ; SUB word [ship+0x1C], AX at 0x0055AEFD

The `(100 - armor)` factor is the naval table's field 2 short at
`0x00698110 + type*0x24` — **armour reduces naval damage linearly**, answering the
`wanted-values.md` §7 question; `round` is the float-to-integer helper `0x005E73D0`
returning in `AX`. With a full concentration ratio a Frigate hit (armor 10) does 1–2
hull points per shot, so battles are several rounds of single-digit hull loss.

**Sinking.** After each damage pass, a ship failing `CMP word [ship+0x1C], DX`
(`0x0055B061`) / `SETLE` (`0x0055B065`) — hull at or below the comparison word,
which is 0 on the destruction path — is destroyed: the ship's deleting destructor runs through
its vtable slot `+0x1C` (helpers `0x004080A3`, `0x00407FD6`), the node is freed and
the list relinked (`0x00404692` → `0x005526E0`), and the fleet is refreshed through
`0x00405803` → `0x00553E30`. An emptied ship list sets fleet flag `+0x26 = 1`
(`0x0055B0A5`). No read or write of a transport's cargo appears in the sinking
block (relevant to troop drowning — see `wanted-values.md` §8: the cargo's fate
is elsewhere, or nowhere).

**Outcome byte** (computed at `0x0055B0FF`–`0x0055B17C`, stored as a signed byte):

- `+1` — `param_1` wins: the normal result when `param_2`'s fleet is destroyed with
  `param_1` intact.
- `0` — `param_2` wins: the result when `param_1` is destroyed first, and one of the
  two timeout outcomes below.
- `-1` — both fleets' destroyed flags are set on the same round check; this is also
  one timeout outcome. Its XP path branches at `0x0055B270` and was not read in
  this pass.
- Timeout (band exhausted, neither fleet destroyed) decides on the pair of
  suppression flags `bVar2 = (A_best_ratio < A_threshold)` and
  `bVar3 = (B_best_ratio < B_threshold)`, thresholds from the fleet class word
  (`0.95`/`0.8`): truth table `(bVar2, bVar3)` → `(1,0): +1`, `(1,1): -1`,
  `(0,1): 0`, `(0,0): -1`. Because the ratios are reciprocals the
  both-suppressed pair is near-degenerate; the flag-to-operand assignment was
  read from the raw `TEST AL/JZ` chain at `0x0055B146`–`0x0055B159` and needs a
  soak test before it is quoted as a rule.

**Prizes.** For outcomes `0` and `+1` (verified block `0x0055B186`–`0x0055B266`),
with `L` = the loser's ships lost and `S` = the loser's surviving ships:
`xp_base = 5*L + S`; the winner's leader record `+0x10` gains `xp_base`, clamped to
499 (`0x1F3`, the same ceiling as the land-battle leader-experience clamp; the
leader write is `ADD word [leader+0x10], CX` guarded by `CMP …, 0x1F4` at
`0x0055B237`–`0x0055B243`); each surviving winner ship gains
`(3*xp_base)/winner_survivors` — the share is computed at `0x0055B21A`–`0x0055B223`
and applied over the ship walk through `0x00550370`. `0x0055B0A5` is the only `+0x26` write seen in the verified range; the `-1`-outcome block at `0x0055B270` was not read and may hold
another.

**Epilogue.** Two battle-report record fills via `0x0054F340` (side 0 = `param_1`,
side 1 = `param_2`, snapshotting each fleet's ship list) and the record commit
`0x004A6E80` — the naval battle produces the same kind of battle-report entry as
the land battle.

The two other callers (`0x00555420`, `0x00555D10`) are attributed in the next
section: `0x00555D10` is the live battle start from the turn processor (four
sites) and `0x00555420` is dead in this build.

## Verified naval interception end: engage marks, the captured/sunk/turned-back split, transport, XP and money fates (`0x00557F10`, `0x00558960`)

All addresses below were re-validated against raw `.text` bytes
(`VA = file offset + 0x400C00`). Two attribution corrections against the
section above: the resolver call site `0x0055842C` lies **inside `0x00557F10`**
(body `0x00557F10`–`0x0055867C`), not inside the turn-pair scan `0x00558960` —
`0x00558960` reaches it via thunk `0x004045D9`; and the resolver's complete
static caller set (E8 rel32 through the jump-thunk island `0x00401000`–
`0x0040B000`) is exactly `0x0055566F` (inside `0x00555420`), `0x00555D90`
(inside `0x00555D10`) and `0x0055842C` (inside `0x00557F10`), all through thunk
`0x00407C34`. Decision `0x00557F10` has exactly one call site, `0x00558A75`
(inside `0x00558960`). `0x00555420` (thunk `0x00402405`) is **dead code**: no
E8/E9 site in `.text` targets it or its thunk, and no absolute dword reference
to either address exists. `0x00555D10` (thunk `0x0040933B`) has four call sites,
`0x00557949`, `0x00557A08`, `0x00557AE5`, `0x00557C37` — all inside
`0x005578A0`, each a battle start reached after the pair passes the two gates
below (`0x00555720` then `0x00555920`); its body requires both fleets non-empty,
suppression when scenario word `[DAT_006a20f8+0x4A]` is nonzero and either
fleet's `TF+0x1C` equals the capital zone (`0x00581260()`), then calls the
resolver at `0x00555D90` and stores 0 through `param_3`.

### Task-force record (fields used by the whole chain)

State `TF+0x08` (1 = convoy transport, 3/4 = patrol pair, 5 = landing-site,
6 = blockade, 7 = mission fleet, 8 = repair queue), destination `TF+0x0C`,
zone object `TF+0x18`, zone id `TF+0x1C`, strength/leader accumulator
`TF+0x14`, ship list head
`TF+0x10` (node: `[0]` ship ptr, `[1]` next, `+0x0C` mark byte), per-type
transport counters words `TF+0x1E + 2·idx` (idx via `[0x00698120+0x24·type]`),
engaged latch `TF+0x26`, list link `TF+0x2C`, mission class `TF+0x04`.
Hostility test: diplomat object `DAT_006a43d0` vftbl `+0x48(a, b)`.
Naval table row base `0x00698108`, stride `0x24`; `+0x0C` (`0x00698114`) =
maximum hull; `+0x1B` = sea-field value (the "range" used by the chance
rolls); `+0x30` = ship XP (`ship+0x30` is the same field in the ship object).

### Battle-start gates in `0x005578A0`

- Engage gate `0x00555720(a, b)`: auto-engage when either side is state 6 or
  `b` is state 5. Otherwise `rng()%100 < (10·mean(sea-field of a's marked
  ships) + 50 − 10·mean(sea-field of b's marked ships))`, plus
  `nA + nB − 10` when `nA + nB > 10` (marked = ship-list node byte `+0x0C`).
- Withdraw gate `0x00555920(a, b)`: sums per-ship strength via `0x00550AA0`.
  With `MoodClass = {200, 100, 50}` (raw initialisers `0x00555937`–
  `0x00555951`) indexed by fleet class `TF+0x04`: if `Σstr(a)·100 <
  MoodClass[a]·Σstr(b)`, side `a` is weak; it then withdraws when
  `rng()%100 < (minSeaField(a marked, 0 if none)+5)·10 − 0x00554AD0()`,
  setting the latch `TF+0x26 = 1` and skipping battle (a weak `b` that is
  itself strong against `a` returns "no battle" directly). The mirror branch
  (when `a` is strong) tests `b`: `rng()%100 < (0x00554A80()+5)·10 −
  0x00554AD0()`, latching `b+0x26 = 1`.
- The five attacking passes: (1) primary state 3/4 vs state 6, same zone,
  hostile on the zone words, from `0x005578E4`; (2) **state-6 blockaders
  attack state-1 convoys** whose zone or destination equals the blockader's
  destination (`0x00557920`–`0x0055796B`) — this answers the §7 row: yes, the
  blockade is the one to start the battle; (3) every state-1 convoy with latch
  0 runs finaliser `0x00556100` (`0x00557A55`); (4) primary state 3/4 vs any
  TF with state ≠ 6 in the same province, hostile (`0x00557AE5`); (5) state-1
  vs state-5 pairs with the engage roll inlined (`0x00557C37`); then state
  5/8 TFs run finaliser `0x00556100` (`0x00557C96`). Each battle start is
  followed by the scan breaking when the TF's latch `TF+0x26` is set.

### Engage marking in `0x00557F10` (navy rule 24)

- Prologue `0x00557F54`–`0x00557F88`: `pct = 100·cargo / (power[c]+0xA4 −
  power[c]+0xA2)` (span via `MOVSX`/`SUB`, ×100 via `LEA×5/LEA×5/SHL 2` at
  `0x00557F7C`–`0x00557F82`, `IDIV` at `0x00557F86`), `pct = 0` when the span
  is zero. `cargo` is the deal quantity from the engagement record.
- Mission fleet `0x00557F8A`–`0x00557FB9`: the first TF with
  `TF+0x1C == carrier country` and `TF+0x08 == 7`.
- Mark loop `0x00557FC2`–`0x00558005`: per ship node,
  `node+0x0C = 1` iff `ship+0x1C (hull) >= [0x00698114 + type·0x24]` (max
  hull, `SETL`-tested negated at `0x00557FD9`) **and** `rng()%100 < pct`
  (`IDIV 0x64` at `0x00557FEB`, compare at `0x00557FF0`); damaged ships are
  marked 0 without a roll. So **damaged ships never engage** — the card-body
  phrasing "damaged ships always fight" is inverted.
- The turn-disposition pass `0x00557560` writes the *same* node byte as a
  damaged flag (`node+0x0C = hull < maxHull`, `0x005575DE`/`0x005575E1`)
  when it queues state 8; the two writers share the field with different
  meanings across the turn.

### Interception chance and the outcome split (navy rules 22, 25)

Candidate interceptors (scan `0x0055801F`–`0x00558247`): state-6 blockaders
targeting the port (`TF+0x0C == port`) or state-3 patrols in the engagement
zone, hostile to the carrier's country or to the zone owner. The chance test
`0x00558076`–`0x005580C1`: interception succeeds when

```
rng()%100 < nInterceptingShips + nMarkedConvoyShips + 40
          − (attacker.state != 6 ? 30 : 0)          (0x005580AD; patrol base 10, blockade base 40)
          + 10·meanSeaField(ships marked to sortie) − 0x004B4290()
          + cargo / meanCargoCapacity()              (0x004B4310 = pool total / pool count)
```

replacing rule 22's flat 25 %/50 %. If a marked convoy ship exists, the two
fleets fight (see the strength veto below); if the convoy fleet is absent,
carries no transports (counters `TF+0x1E..0x24` zero) or has **no** marked
ship, the interception resolves **without combat** (`LAB_005585BF`):

- record word 0 ← interceptor country, flags `+0x04 &= ~3`, record `+0x08` ←
  interceptor fleet (`0x005585F0`–`0x00558606`);
- only when the diplomat vftbl `+0x48` says the convoy country and the
  interceptor country are at war (`0x0055861E`–`0x00558623`):
  `r = rng()%100`; `n = shipCount(interceptor) + 10`;
  `r < n` → flags `|= 2` (captured, `0x00558656`);
  else `r < 2n` → flags `|= 1` (sunk, `0x0055866E`);
  else neither (turned back).
- When both sides are hostile **and** the convoy committed, the resolver
  `0x0055A780` is called at `0x0055842C` **without setting any flag**: losses
  are then decided ship-by-ship inside the resolver (MR !8: hull decrement
  `0x0055AEFD`, sink test `0x0055B061`, destructor vftbl `+0x1C`, relink
  `0x005526E0`, fleet refresh `0x00553E30`, latch at `0x0055B0A5`); before
  that, a strength veto skips battle when `Σstr(attacker)·100 <
  MoodClass[interceptor TF+0x04]·Σstr(convoy)` (`0x00558395`); a non-belligerent
  interceptor instead captures without combat when
  `3·Σstr(convoy) < Σstr(interceptor)` (`0x0055830E`–`0x00558360`, strength
  `(gun + 5 + 10·level)/10` per ship plus `0x00550980` leader bonus).
- So rule 25's uniform `rng mod 3` is wrong: capture and sink each have
  probability `(n+10)/100` with `n` the interceptor's ship count, turned-back
  gets the rest; both rolls happen only between belligerents, and a combat
  outcome writes no flag at all.

### Report tail of `0x00558960`: transports, XP, money (navy rules 26, 27)

Engagement records live on the per-country list `power[c]+0x894`
(`DAT_006a4370` stride 4, c = 0..6), 17 slots (loop bound `slot < 0x11` at
`0x00558AB6`), count via vftbl `+0x1B4`, element read via vftbl `+0x1BC`
yielding {slot index, cargo quantity, other country, price}. The two passes
`0x00558960(1)` / `(2)` (`0x00557A16`/`0x00557A21`) run this tail per
record; the pass/flag gate `bVar14` (`0x0055934A`–`0x00559366`) selects which
side's copy pays.

- **Transport loss**: when the record carries a capture/sunk flag,
  allocation `0x004B4390(cargo, counts)` (the same allocator as the §8
  capacity row, MR !12) draws per-type transport counts from the convoy
  owner's pool `power[owner]+0x894 → +0x5C+2·type` (`0x00559236`–
  `0x00559268`). The pool loses the drawn ships; when captured (flag bit 1)
  the same allocation is **added to the winner's pool**
  (`power[record word 0] → +0x5C+2·type`, `0x005593C5`–`0x0055940F`) and the
  trade ledger `power[c]+0x198+2·slot` is debited (`0x0055926D` gate,
  `0x004DDCF0` call at `0x00559287`) and credited on the winner's ledger
  (gate `[ESP+0x12]`, `0x004DDCF0` at `0x0055957D`). A sunk (not captured)
  allocation is never added back. This replaces rule 27: no specific hull
  "goes to the bottom" — the per-type pool count decrements.
- **XP**: `base = 3·alloc + cargo`; leader record `**(*(interceptorTF+0x14))
  +0x20` gains `+0x10 += base` clamped 499; every interceptor ship gains
  `ship+0x30 += 3·base / shipCount` clamped 499 (`0x00559440`–`0x00559466`).
- **Money** (gate `[ESP+0x13]` at `0x005594CF`): the treasury mutator vftbl
  `+0x38` (`FUN_004D7AE0`, see the dispatch map in MR !14) debits
  `cargo·price` from the convoy-side country and credits `cargo·price` to the
  record-word-0 country (`0x005594D3`–`0x0055950D`); then both
  `power[winner]+0x844` and `power[payer]+0x840` decrement by `cargo·price`
  (guarded country < 7). These are the first located writers of the
  `+0x840/+0x844` pair left open in MR !12. The deal settles at full
  `cargo·price` regardless of the outcome split — a capture transfers cargo
  but does not refund the money (so rule 26's "money stands" holds, by this
  mechanism).
- **Notification tail**: power-object vftbl `+0x1C0` fires codes
  `0xFFFE1DBF`/`0xFFFE1DC0` (loser side) and `0xFFFE1DBD` (winner side),
  `0x00559607`–`0x00559689`.
- **Report/message records** (44-byte blocks committed through `0x004A6E80`):
  header row tag dword `0x72757074` ("tpur" in LE byte order) at record
  `+0x28`; per-type transport rows tag `0x6d657263`, word 0 = type, word
  `+0x02` = captured bit; a per-ship row tag `0x6974656d` ("item", captured
  and second copy only) carries {slot, alloc}; winner-ship rows tag
  `0x6e617679` ("navy"), word 0 = type, `+0x02` = hull, `+0x04..` = name
  (≤ 0x20 bytes, via `0x005E7980`/`0x0040E250`), word `+0x24` = ship XP/100.
  Messages are emitted through the diplomat vftbl `+0x7c`/`+0x84` with **id
  `0x273C` only** from this function, kinds 0 (header, `0x0055805D`),
  `2 − capturedBit` (1 = captured, 2 = sunk, `0x005583B5`), 3 (captured
  extra line, `0x005584C3`). Ids `0x2716`/`0x271A` are emitted by the finaliser
  `0x00556100` body (`0x0055676D`, `0x00556774`), not by `0x00558960`.

### Repairs and disposition (`0x00556100`, `0x00557560`) — the end-of-battle ship fate

- State-8 (repair-queue) has exactly one writer, `0x005575F1`
  (`c7 46 08 08 00 00 00`, `mov dword [TF+0x8], 8`), inside turn-disposition
  `0x00557560` (single caller `0x00557816`), gated by the fleet predicate
  vftbl `+0x38` over the zone object at `TF+0x18`.
- `0x00556100` (finaliser, run for state-1 and state-5/8 TFs with latch 0):
  its state-8 branch repairs **every ship**: `hull += maxHull >> 2`
  clamped to `maxHull` (maxHull = `[LAB_00698114 + type·0x24]`), then sets
  the one-shot latch `TF+0x26 = 1`. **Yes — survivors repair through the
  state-8 path**, a quarter of full hull per pass while in state 8.
  Its state-1 branch stamps `ship+0x08 = TF+0x0C` (destination) onto every
  ship; its state-5 branch sets bit `country` in `[TF+0x0C]+0xA1`
  (landing-site presence) and optionally fires the UI event `0x0054ABF0`.
- After the state-8 mark, `0x00557560` decides the TF's next state by the same
  zone predicate: true → `TF+0x08 = 7` (mission fleet) with recount
  `0x00550670`/`0x00550D10` and relink `0x00557080` (+ `0x005642E0`);
  false → `TF+0x08 = 4`, `TF+0x14 = 0`, and every ship node whose mark byte
  `node+0x0C == 0` (damaged) is **removed from the fleet**: ship destructor
  `0x00551220`, per-type counter decrement `DEC word [TF+0x1E + 2·idx]`, node
  unlink (`0x00407FD6` thunk), then `TF+0x14` recount at `0x005576C6`. So a
  fleet that fails the zone predicate on its way home **discards its damaged
  ships** rather than repairing them; a fleet that passes queues state-8
  repair and keeps them.
- State-6 duration (rule 12 persistence): no per-turn timer field exists on
  the TF; state 6 is left only by this disposition (7 or 4) or by a new
  order; nothing in the naval pass clears a blockade after a battle.

Still open: the semantic of the fleet/zone predicate vftbl `+0x38` (what the
disposition actually asks), and the names of the fleet stat getters
`0x00554AD0` / `0x00554A80`.

## Verified post-capture control synchronisation and elimination

A 2026-11 pass traced what happens **after** the control field is written at
`0x004A5CA0` (tactical completion), `0x004A3830` (auto-resolver) and `0x004A3200`
(undefended capture): none of those writers touches the map owner byte. All
capture consequences — the owner-byte update, the capital, and the elimination
of a captured capital's owner — run in a separate synchronisation pass, and the
destruction of an eliminated power's everything runs in one handler reached only
from that pass.

### The synchroniser `0x004A3BC0` (army-manager vftbl `0x0064C928` slot `+0x48`)

The capture writers only set `mgr+0x1C + 2*province := winner's country code`.
A later manager pass — reached through slot `+0x48` (thunk `0x00405808`, stored
into a `DAT_006A2158`-linked object at `0x0041302A` / `0x0049DE7A`; its exact
turn-loop position was not pinned this pass, `[unverified]`) — reconciles every
province: for each of the 384 province records, read the map owner byte; if it
is neither `-1` nor the control word, apply, in order:

1. **Dependency gate** (`0x004A3C20`): skip this province while
   `country[owner].display(+0x0E) - 200 == control` (`0x004D7D20`). A province
   already attributed to the very country it would move to does not move —
   the colonial-owner block.
2. **Annexed-owner guard**: skip while `control < 7 && owner > 6` and
   `country[owner].display(+0x0E) == -1` and (`country[control]` is not an
   alive player through `0x00581280`, or `country[control].display` lies in
   `100..199`).
3. **Capital loss**: if `country[owner].capitalProvince()` — getter vftbl
   `+0x40`, `0x004D7E10`: `[+0x88]` capital site record, `+0x14` province index
   — equals this province, call country vftbl `+0x4C` (`0x004E21B0`): the
   capital-loss event path (report record via `0x004D7B20`, and when the new
   owner's `+0x8D1` is below 3 a `+0xB8(9, ...)` notification into the new
   owner). No per-country capital *clear* field is written here; the capital
   record's own province is what changes ownership.
4. **Ancestral-capital annexation**: else if `byte+1`'s (the province's second
   owner byte) `capitalProvince()` equals this province, call
   `country[byte+1].+0x50(control)` — **that is the elimination entry point**,
   `0x004DE860`, below. So a power is eliminated exactly when a province
   holding the *ancestral* capital of the recorded owner is captured under the
   other owner byte — the annexed-capital case.
5. **Owner byte**: `map.*DAT_006A43D4 vtbl +0xB8(province, control)` at
   `0x004A3CEC` — the `SetProvinceOwner` dispatch — and set `mgr+0x39A = 1`
   (a dirty/pass byte; `0x00591A80` clears it). **The body behind `+0xB8` is
   still unresolved**: every reach is through the map-object vtable and no
   constructor storing that vftbl was found statically. The arguments
   (province index, new control code) and the call site are verified.

Provinces whose owner byte is `-1` are **skipped** — the synchroniser never
creates or clears anarchy. Combined with the effective-owner routine `0x00514290`
(verified below), the binary's anarchy model is: anarchy is simply
`owner == -1`, and no capture pass ever writes `-1`.

### The effective-owner model (`0x00514290`)

`0x00514290(province)` maps a province to the country that *controls* it for
game logic, and it is the routine the army manager seeds its control field
from (`0x004A229D`). Country `+0x0C` is the country's own display code,
country `+0x0E` is its **display/ownership attribution code**:

* `display < 100` — the country is itself;
* `display == 100 + X` — the country displays and scores as **annexed into** X;
* `display == 200 + X` — the country is a **dependency/colony** of X
  (`0x005814A0` returns `X - 200` for a code ≥ 200).

`0x00514290` therefore returns `display - 200` when `display > 199`,
`display - 100` when `display ≥ 100`, else the owner's `+0x0C`. This is the
binary's answer to "owner byte vs. who owns it": the owner byte never changes
on annexation — only the *display code* of the recorded country changes.

### Elimination: `0x004DE860(loser, conqueror)` (country vftbl `0x0065BA80` slot `+0x50`)

Reached from the synchroniser's ancestral-capital branch **and** directly from
a unit-registry sweep at `0x00557594` (a country object with empty subentries
eliminates itself — the no-provinces-left case). Its full effect list, in
execution order, all static-verified:

1. `0x0055C9F0(0x1D, loser, 7, 0)` — scenario/event hook 29 (event dispatch
   core `0x0055C1C0`; event 29's UI meaning not traced, `[unverified]`).
2. `0x004F24A0(loser)` — rebuild the loser's rows/columns of the attitude
   matrix in the diplomacy manager (computed values for in-play countries:
   `0x5A/4`, `0x6E` or `0x96`, or a copy of another row).
3. **`loser.display(+0x0E) := conqueror + 100`** — the eliminated power's
   provinces are **annexed into the conqueror in display**: every province
   whose owner byte is the loser now resolves to the conqueror through
   `0x00514290`. The conqueror keeps it this way: no `+0x64` reset pair exists
   (`0x004E0230` sets `display := self+0x0C + 200` **only** for the
   declare-colony action). There is no per-province owner-byte rewrite and no
   anarchy anywhere in the elimination path.
4. For every other in-play country: `+0x68(loser, 100)` — attitude reset,
   subsidy-toward-self vector zeroed (`0x004DE8E0`).
5. `0x004EEF50(loser)` — clear the loser's row **and column** of the 23×23
   relation matrix (diplomacy manager `+0x1402`); if the loser was a
   dependency (`display ≥ 200`), its relation to its effective owner becomes 2.
   **All treaties die both ways.**
6. **Treasury: `loser+0x10 := 0`.** The treasury word the subsidy pay-gate
   reads is zeroed outright. Subobjects `+0x94/+0x98/+0x9C` are deleted.
7. Words `+0xA2, +0xA4, +0xA6, +0xA8, +0xAC (subsidy total), +0xB2` zeroed.
8. **Subsidies: all 23 words `+0xE0 + 2*country := 0xFFFF` ("none", the raw
   14-bit value, per the subsidy notes)**; war/attitude flags `+0x8A0 + i := 0`;
   attitude words `+0xDA` array `:= 100`.
9. **Trade: the goods-policy matrix is cleared** — 16×23 pair rows zeroed both
   directions (all export/import/boycott policies die both ways).
10. `+0x840/+0x844` zeroed; subobjects `+0x848/+0x84C` deleted.
11. Vftbl `+0x170` (`0x004DD310`): delete-and-null **17 sub-managers** at
    `+0x850 … +0x890`.
12. `+0x894` deleted; vftbl `+0x294` (`0x004DE810`) drains the item container
    `+0x89C` (each item `+0x30` then destructor).
13. For each other in-play country j: diplomacy `+0x74(loser, j, 6)` and
    `+0x28(loser, j, 0x31)` (relation reset + treaty-closed record), a
    `+0x94(loser, 0x131)` notification to j when j's `+0xA0 == 0`, loser
    attitude `+0x48(j, 100)`, and **`loser.+0x1D4(j, 0xFFFF)` — the subsidy
    setter clearing every subsidy the loser paid**.
14. The same reset pass over the 17 recorded country slots at `0x006A429C`
    (treaty-closed records `0x6E`/`4` for slots resolving to the loser,
    `0x31`/`6` otherwise; attitude 100 and subsidy `0xFFFF` each).
15. **`0x00557210(loser)` — every unit-registry record whose owner is the
    loser is destructed** across the two global registries `0x006A3EBC` /
    `0x006A3EDC` (destructor vftbl `+0x1C`) plus the third per-object list.
    **Fleets sink: task forces and their ships are destroyed, they do not pass
    to the conqueror and do not stay in limbo.** Land rosters and civilians are
    **not** touched by the elimination handler itself (see caveat below).
16. **`0x00518470(loser)` — every site record whose type byte lies in
    `7 … 0x16` and whose owner (`site + 0x18`) is the loser is set to `-1`:
    cities, colonies and landing sites become ownerless**, each with an
    `0x004E7F40` update. This is the only place the elimination path writes an
    ownerless record — sites, not provinces.
17. When the game flag `*0x006A4498 + 0x44` (multiplayer) is set,
    `0x0054A340("name", loser, -3)` — the player-list removal notification.

**Caveat (the one unresolved link).** The province *owner byte*, civilians and
fort levels are owned by the map object behind vtable slot `+0xB8`; its
constructor was not found statically (all reaches are vtable dispatches), so
"previous owner's civilians die on capture" is **neither confirmed nor denied**
by this pass — no civilian or fort write exists anywhere in the capture
synchroniser or the elimination handler that is visible statically. Rule 27's
manual-sourced civilian kill remains manual-only.

### Retreat, surrender, and the winner moving in (capture aftermath, `0x004A5CA0` branches)

The tactical-completion path applies, after writing the control field:

* **Loser**: `0x004A35E0` — build a pool of **at most 12** adjacent provinces
  whose control word still equals the loser's code (`0x004A42D0` adjacency scan),
  then for each surviving regiment: if the type-table byte
  `LAB_00695527_1[type]` is nonzero it is **removed** (surrender); otherwise it
  moves to a **uniform random pick** `prng() % count` from the pool. With an
  empty pool, every unit with `+0x1A != 0` is destroyed instead. So the retreat
  destination is **random among own neighbours**, not lowest-id, and
  surrender-vs-retreat is a **per-type table flag** (`+0x1A == 0` types —
  the native/irregular class — are removed outright with no pool at all).
* **Winner**: `0x004A37B0` — every winner regiment with `+0x1A == 0` moves its
  `+0x04` location to the captured province and resets its `+0x08/+0x0C` order
  pair to `0/-1`.
* The undefended-capture path `0x004A3200` additionally refuses the attack when
  the defender resolves to a dependency of the attacker (`country[def].display
  >= 200` and the effective owner equals the attacker's own code, or
  `display - 200 == attacker`), sets `mgr+0x39A = 1`, and writes the control
  word directly at `0x004A3385`.

### Corrections this forces on the chosen rules

* `EliminationPlanner.Eliminate` (rules 40–42, 46): the binary **destroys**
  fleets (rule 40's guess direction is right), **zeroes the treasury** (rule 41
  says treasury stays — **contradicted**), clears every treaty/subsidy/trade
  policy (rule 42's direction is right), and **annexes the loser's provinces
  into the conqueror via the display code** — the remake's "the rest stays
  theirs, in anarchy" (rule 43) has no counterpart: anarchy is only
  `owner == -1`, which no capture path ever writes.
* Rule 26 (retreat to lowest-id neighbour, else surrender): destination is a
  **random** own neighbour (pool capped at 12); surrender-vs-retreat is decided
  by the type table, and units with no own neighbour are **destroyed**, not
  surrendered.
* The capital is not "cleared": the capital site record's province changes
  owner with the capture, and the ancestral-capital branch is precisely what
  triggers elimination (rule 38's trigger is narrower in the binary: capital
  capture eliminates through the display-annexation model; a power can only
  have its capital in a province it owns ancestrally).

## Verified transport capacity: the naval table Cargo field, per-country pool

**Where capacity comes from.** Transport capacity is the naval table's own Cargo field — row offset `+0x14`, absolute `0x0069811C` — and nothing else. A whole-`.text` unaligned dword scan (positive control: the verified tier read at `0x0055AD32`) and Ghidra DATA xrefs agree that `0x0069811C` has **exactly one** reader in the executable: the 22-byte accessor at `0x00550E70` (`MOVSX EAX,[ESP+4]; LEA EAX,[EAX+EAX*8]; MOV AX,[EAX*4+0x69811C]; RET` — `type*9` dwords = `type*0x24` rows). A sibling helper at `0x00550E60` (`type*9` with no table read) is dead: zero references. So the original never sums armaments from build bills and never consults the armaments commodity for transport capacity; army rule 33's model was a placeholder.

**Who reads it.** All eight consumers go through the accessor's thunk `0x00404D36` (call sites `0x4B4324`, `0x4B4411`, `0x4B4421`, `0x4B444F`, `0x4C95CF`, `0x4DD150`, `0x4E2C7D`, `0x4E7820`):

| Function | Role |
|---|---|
| `0x004B4310` | Average `Cargo × 10` over a fleet's 14-type count array at `+0x5C` (returns 1 for an empty fleet); feeds the "does an undamaged ship fight" percentage in `0x00557F10` |
| `0x004B4390` | The transport allocator — see below |
| `0x004C9150` | UI-side per-type cargo display path |
| `0x004DD140`, `0x004E7810` | Bake the country capacity scalars — see below |
| `0x004E2B70` | Naval report pass: sums `Cargo × count` and emits message ids `0x2749`/`0x2716`/`0x271A`/`0x2718`/`0x2748` |

**Per country, not per site or task force.** `0x004DD140` computes `Σ_t cargo(t) × count(t)` over the 14 ship-type counts at `*(TCountry+0x894) + 0x5C + 2t` and stores it into the shorts `TCountry+0xA4` **and** `+0xA2`. `0x004E7810` does the same and additionally clears `+0xB0`, the dwords `+0x844` and `+0x840`, 23 shorts at `+0x1C6`, and a 23×16 dword grid at `+0x280`. They are vftbl slots `+0x164` (11 call sites — on roster changes) and `+0x168` (31 call sites — full per-country refreshes; entries at `0x653A9C`, `0x6541EC`/`0x6541F0`, `0x65B1DC`, `0x65B534`, `0x65B88C`, `0x65BBE4`). The `*(TCountry+0x894)` record is the country's ship-count-by-type container (written once at `0x4DEA05`: `MOV [ESI+0x894],EDI`).

**How the landing path spends it.** Inside the engagement scan `0x00558960` (MR !4's two-pass naval turn pass), each engagement record is fetched through the country's engagement-list vftbl slots `+0x1B4` (count) and `+0x1BC` (element getter at `0x004DDEB0`, which reads the list at `TCountry+0x850+slot*4`, dereferences the element through its own vftbl `+0x2C`, and writes the element's words `[0]`/`[+2]`/`[+4]` plus its **dword at `+0x8`** — the transport demand — into four out params). When the engagement flag `dword [ESP+0x38] & 3` is non-zero and `[ESP+0x338] == 1`, the scan zeroes 14 allocation words at `[ESP+0xA4]` and calls the allocator `FUN_004B4390(this = *(TCountry+0x894), demand, alloc)` — its **only call site in the binary** (`0x558DEC`). The allocator loops while transports remain and `load < demand`: it picks a type uniformly at random among firepower-0 types (`0x00550D80` reads naval field 0), breaks on the partial-hull branch (`demand < cargo(t) && cargo(t)-1 < rand()%demand`), then `alloc[t] += 1`, **decrements the country's own count** at `+0x5C+2t`, and `load += cargo(t)`; it returns `min(load, demand)`.

**Spend, tally, and trial rollback.** After the allocation: the report record count word `[ESP+0x30C] = allocated + 1` (plus 1 more when flag bit 1 is set); `0x00558E39` calls `FUN_004DDCF0(idx, −allocated)` which does `TCountry + 0x198 + idx*2 += delta` (verbatim at `0x4DDCF0`, guarded `idx < 7`), so the per-engagement tally is spent cumulatively; the report array is sized `demand + 6 × allocated` (`[ESP+0x88]`). When flag bit 1 is set the loop `0x55922D–0x55926B` adds `alloc[t]` back into `*(TCountry+0x894)+0x5C+2t` — the hull draw is **a trial in that mode** — followed by the opposite tally `FUN_004DDCF0(idx, +allocated)` at `0x559287`. The `TCountry+0x840`/`+0x844` dwords are decremented by `demand × [ESP+0x40]` at `0x55954B`/`0x55952F` under the same `idx < 7` guards.

**Still open around this path.** The producer that writes the demand into engagement-record dword `+0x8` was not traced, so its unit (regiment count vs capacity points) is unconfirmed; the semantics of engagement flag bits 0/1 in `dword [ESP+0x38]` (which pass allocates for real vs trials) and the lifetime of `+0x840`/`+0x844` across the turn remain unresolved. What *is* settled: capacity is the naval-table Cargo field aggregated per country — never per site, never per task force, never from build bills.

## Verified drowning when a beaten landing loses its capacity

**What the manual claims and what rule 34 guessed.** "If any of your ships are sunk, some of your land forces may
be drowned" (manual 1780–1781). Army rule 34 guessed roster-end order and an all-drown branch when the site is
beaten or sunk. Both guesses are wrong in detail; the binary's rule is a random proportional draw against surviving
capacity.

**Trigger.** The battle-report post-pass `0x0054F340(report, side, side's record)` is called four times: the land
pass at `0x00558372`/`0x00558382` and the naval resolver epilogue at `0x0055B286`/`0x0055B296` (all four through
thunk `0x00409719`), once per side with the side's own fleet/task-force record. The post-pass first completes the
per-side loss array (count word `report + side*2 + 0x24A`, 44-byte records at `report + side*4 + 0x250`, the
array `0x0054F206` filled the ship entries and stamped ship-pointer tags), then, at `0x0054F3E5`, **if that side's
record is non-null and its task-force state byte `+0x08` is 5 (landing site)**, converts the province pointer at
`[record+0x0C]` into a province index via `0x0050E2C0` and calls `0x004076DF` → the drowning handler
`0x004A6EF0(country, site province index, report)` — the handler's **only call site in the binary**. `country` is
read from the side's own byte `report + side` (`+0x00`/`+0x01`), so the drowning pass always works on the fleet's
own country's units. A battle where neither side holds a state-5 record never drowns anything.

**Candidate set.** The handler walks the country's unit container `TCountry(country)+0x44` (`0x006A4370[]`) and
admits a regiment when **both** hold: its movement-order destination sentinel `unit+0x0C` equals the site's
province index, and `0x00515E50(unit+0x06, site)` returns 0 — i.e. the unit's current province `unit+0x06` does
**not** list the site in its province adjacency list (count byte at province-record `+0x08`, word list at `+0x0A`,
168-byte records via `*(0x006A43D4+0x10)`, at most `0x20` entries). A regiment that can reach the site over land
is never a candidate: only the overwater journey binds it to the fleet. Admitted units go into a local set
(vftbl `0x00648F78`) and their weights accumulate.

**Demand unit.** `0x005C3400(unit)` (type-argument variant `0x005C3450`): the regiment's type word `unit+0x04`
indexes its army purchase record at `0x00695CD0 + type*0x0E`; weight = `word[record+0x04]` when `word[record+0x02]`
is commodity **16 (armaments)**, else 0; General types 27–29 short-circuit to 1. That is exactly the armaments
column of *Verified army purchase costs*: Minutemen/Militia/Conscripts 0, Skirmishers 1, Light Artillery 2, …,
Armor 10. Demand = Σ weights over the candidate set.

**Capacity.** `0x00557170(site index, site province record, 0)` (thunk `0x00403EF9`) — a second reader
sits in the army-manager pass `0x004A5080` at `0x004A534E`: it sums the same `0x005C3400` weights over
units holding order kind 1 to the site from a non-adjacent province (`CALL 0x00401695` at `0x004A52FF`,
the same `0x00403D78` adjacency guard as the drowning handler, with the destination-sentinel test at
`0x004A52E2`), compares `Σ demand` against this capacity at `0x004A535A`, and on shortfall enters a
message-building block (`"%d"` format at `0x0069430C`) whose downstream effect on the order was not
traced. The capacity computation itself: walk the naval manager `0x006A43E4`'s task-force registry (`+0x04` head, chain `+0x2C`) and for each record with word
`+0x1C` equal to the site index, state `+0x08 == 5` and `[+0x0C]` equal to the site's province record (the
third-argument `+0x18` filter is 0 here), sums `word[0x00695B90 + ship type*2]` over every entry of the record's
`+0x10` ship list whose hull word `+0x1C > 0`. `0x00695B90` is the **armaments column of *Verified naval material
costs*** (Frigate 2, Ship-of-the-Line 5, Raider 3, Ironclad 6, Advanced Ironclad 15, Armored Cruiser 8, Dreadnought
24, Battlecruiser 18 — and **0 for every transport type**). Ships lost earlier in the same resolution are excluded
by the hull test (the resolver's own epilogue also splices dead head nodes at `0x0055B052`), so the value is the
**post-battle surviving capacity**. The walk is not filtered by country: every state-5 fleet sitting at the site
contributes.

**The draw.** If `demand − capacity > 0`, the handler loops while the shortfall is positive and the candidate set
is non-empty (`vftbl+0x48` count): roll `0x005E83F0()` (the global PRNG), take `pick = rand % count + 1`, fetch
the pick-th unit through `vftbl+0x4C` — a **uniform random pick**, not roster order — erase it from the set
(`0x006021D6` find + `0x0060217D` erase), subtract that unit's own armaments weight from the shortfall, increment
the drown count, and set the regiment's health word `unit+0x34` to `0xFFAA` (signed −86, a sentinel no living
regiment carries). Because each pick removes exactly its own weight, the original drowns **just enough randomly
chosen regiments, measured in armaments, to make the remainder fit**. If the set empties before the shortfall
closes, nothing further drowns.

**Report and destruction.** When the drown count is non-zero the side's loss array grows: `report + side*2 + 0x24A`
is raised by the count and `report + side*4 + 0x250` is reallocated to `count*0x2C` bytes, zeroed past the old
records and the old records copied. The handler then rescans the country's units; each `unit+0x34 == 0xFFAA` unit
has the sentinel cleared to 0 and is written into the array as a 44-byte record: `word+0x00` = unit type
(`unit+0x04`), `word+0x02` = `0xFFAA` (status, the slot the ship rows carry their hull in), `+0x04…` = the unit's
name copied from the std::string at `unit+0x24` (`0x00605797`/`0x00605A29`, ≤ `0x20` bytes), `word+0x24` = strength
`unit+0x38` divided by 100, `dword+0x28` = `0x61726D79` — the same four-character tag convention that writes
`0x6E617679` over the ship rows in the post-pass (`0x0054F3C9`) and the `0x72757074` rows recorded in MR !4. The
regiment is then discarded from the game through its vftbl: `CALL [unit.vftbl+0x30]` followed by the deleting
destructor `[+0x1C]`. There is no return-home path.

**What this settles.** Drowning is per-loss and proportional, not all-or-nothing and not roster-tail order: zero
regiments die while the surviving fleets' armaments cost still covers the overwater demand; when it does not,
randomly chosen regiments die, armaments-wise, until it does. The all-drown case falls out of the same rule —
capacity is measured in warship armaments and transports contribute 0, so a landing whose escort is wiped out
drowns every admitted candidate (up to the set, which is the whole country's overwater-bound regiments for this
site, not merely the ones "aboard"). **Scope correction to *Verified transport capacity*:** that section's
sentence "never from build bills" holds for the per-country hull pool and the engagement allocator, but the
per-site refusal/drowning test above *is* a build-bill sum (naval armaments column `0x00695B90`), which is the
quantity `naval.md` row "capped by the armaments cost of the ships performing it" guessed and army rule 33's
per-site model assumed. Both metrics coexist in the binary.

## Additional cost-table leads

The `UCity.cpp` constructor creates these records as generic cost objects. Methods at `0x004B7080`, `0x004B7210`, and `0x004B7320` calculate availability, deduct commodities/cash, and produce order costs.
- `0x00695C50`: **RESOLVED — the University price table.** The constructor's loop `0x004B2A27…0x004B2A5F` walks these 9 records while `record[+0x02] != -1` and builds them at `TCity+0x16C+4*index` (**0-based** civilian ids 0…8, matching the scenario `civi` numbering; the armory block below is 1-based by contrast). The taskbar updater `0x004BCAF0` (`UCityDialogs.cpp`) prints their pending sum beside the literal `"University: "`; completion `0x004B73B0` (per-turn pass `0x004B3B40`, a nine-record loop over `+0x16C`) raises `TCity+0x4A + 2*key` and creates the civilian, with a type-specific branch at `key == 4` (Engineer). Each record is 2 paper (commodity 10 × 2) + 1 expert (worker tier 4), with per-type cash values $1,500, $500, $1,000, $1,000, $2,000, $1,000, $1,000, $2,000, and $5,000. See *The price is recovered* in `docs/formulas/university.md`.
- `0x00695CDE`: 7 records with stored IDs 1-7; all fields duplicate authoritative army records 1-7. This is the **Armory** array `TCity+0x148…` (label `"Armory: "` in the same taskbar function).

## Still candidate

The cash-table leads at `0x0065046A`, `0x00650650`, and `0x00650660` are preserved in JSON, but their exact city-action labels remain unresolved. The verified unit purchase tables are now separate from these general cash-action leads.

## Source

- Executable: `Imperialism.exe`
- SHA-256: `6afab8495db715fd9e719cffa74abe5ede4dd763428ff65d73be4edf16c9e691`
- W32Dasm audit: `local disassembly audit database (not committed)`

## Verified embarkation gate: where the original lets an army load for a beachhead

**The question (army rule 32, §8 row 6).** Must troops embark on a coast touching the site's
zone, or any coast with a sea path? Is there a distance limit? The binary's answer: **neither
coast-matching nor distance is ever computed.** The embark point is the province the stack is
standing in; a friendly-beachhead landing order there checks **no coast at all** — only a
per-country transport-weight budget — and the coast/blockade gates exist solely on the
enemy-beachhead assault order, where they read only the ordering province's own coast list and
never the site's zone.

**Command pipeline.** The beachhead click runs army-manager vftbl `0x0064C928` slot `+0x60`
(thunk `0x00404CE6` → `0x004A4AD0`), which classifies the click through `0x004A4C80` and switches
on `category − 2`. The classifier reads the site slot record `*(0x006A43D4 + 0x0C) + slot*0x24`
(byte `+0x0F` construction turn-stamp, `> 0` ⇒ category 6 = withdraw path `0x004A5760`; short
`+0x14` site province, `-1` ⇒ no site; flag byte `+0x1C` bit 5 branches the established-site
cases), the selected province from army-manager `+0x31C`, and whether that province lists an
idle (`+0x08 == 0`) fit regiment (`FUN_005C3490` non-zero). Adjacency everywhere is
`0x00515E50(province, province)` — province record count byte `+0x08`, word list `+0x0A` — the
same predicate the drowning candidate set uses.
Cooperative categories 3/4 (`siteOwner == selOwner` or the site owner's country vftbl `+0x5C`
relation to the selected province's effective owner `0x00514290`) dispatch by adjacency to army
vftbl `+0x50` (`0x004A3E50`, adjacent) or `+0x54` (`0x004A3F30`, non-adjacent = the overwater
order). Hostile category 5 (at war via `0x006A43D0` vftbl `+0x44`, and adjacent **or** the site
province's `+0xA1` bit `1 << (own country & 0x1F)` is set) dispatches to `0x004A5080`.

**Adjacent issue (`0x004A3E50`) has no gate.** Walk the selected province's unit list (province
record `+0x98` head, chain `+0x14`), for each unit with `+0x08 == 0` and `FUN_005C3490 != 0` call
unit vftbl `+0x34` = `SetOrder(kind 1, dest = site province)`, then notify (`+0xB8` report id
`0x3AA7`, `0x004079AF` visibility update). No coast, zone, capacity or distance test.

**Overwater issue (`0x004A3F30`) gates on a country weight budget only.** `demand = Σ FUN_005C3400`
(armaments weight) over the selected province's idle fit regiments (thunks `0x00407E64`/`0x00401695`,
list getter `0x00408D69` → `0x004A4190`); refuse when `demand > TCountry[current country]+0x900`
(country via `0x00403B16` → `0x00581260`, array `0x006A4370[]`) with message `0x2745` line 0
(`"%d"`-formatted `+0x900` and `demand` through `0x005FF15E`, format string `0x0069430C`);
else issue through slot `+0x50` and `TCountry+0x900 -= demand` (`0x004A3FCD`). The full static
disp-`+0x900` access census (unaligned dword scan of `.text`, SIB forms included — zero SIB hits):
init `15` at TCountry ctor `0x004D8CC0`, the read+decrement pair in `0x004A3F30`, the save
serialization swap at `0x004D998C`, and one country-to-country copy at `0x0054C162` inside the
scenario-load country copier (`0x0054C0E3`–`0x0054C17D`, which bulk-copies `+0x894…+0x904` and
installs the record into `0x006A4370[]`/`0x006A4310[]`). There is **no increment site**: `+0x900`
is a lifetime weight allowance starting at 15, spent by every non-adjacent landing order and
recovered only through save data — the friendly overwater path is not per-turn capacity bookkeeping.

**Enemy-beachhead assault (`0x004A5080`) is the only path with coast gates, and they are
province-local and one-hop.** Order of checks: (1) `demand = Σ FUN_005C3400` over the province's
idle fit regiments; zero ⇒ refuse. (2) If `0x00515E50(sel, site)` is non-zero (adjacent) **all
remaining gates are skipped** — a land-adjacent assault needs no port and no capacity. (3) Gate A
`0x00518A20(sel)` — else message `0x2745` lines 4/5. (4) Gate B `0x00518AA0(sel)` — else message
`0x2745` lines 6/7. (5) `inFlight = Σ FUN_005C3400` over the engagement list (iterator thunks
`0x00487EF0`/`0x00487F20`/`0x00487F40`) of units already holding `order +0x08 == 1` with
destination sentinel `+0x0C == site province` whose province is **not** adjacent to the site.
(6) Capacity `0x00557170` (arg1 = country id via thunk `0x00403B16`, arg2 = site province record; thunk
`0x00403EF9`); refuse when `capacity < demand + inFlight` — message `0x2745` lines 0/1/2 with the
three numbers formatted through `0x005FF15E`. (7) Stamp `SetOrder(1, site)` over the idle fit
regiments, notify through `0x00518BD0` and the `+0xB8`/`0x3AA7` report.

**What the two gates actually read.** Both are ECX = map object `0x006A43D4`, arg = province
index. Province record (`*(map+0x10)`, stride `0xA8`): coast-list **count** is the *signed* byte
`+0x3A`, coast-list **sea-zone ids** are the shorts at `+0x42`. For each listed zone id they read
the zone-node record `*(map+0x0C) + zone*0x24` flag byte `+0x1C`, bit 2 (`SHR 2 / AND 1`).
`0x00518A20` returns 1 iff **any** listed zone has the flag. `0x00518AA0` requires one flagged
zone that **also** passes `0x00513CA0(zone)` (thunk `0x00403B52`) — the documented six-neighbour
map/transport (blockade) predicate that already gates depot routes and town trade. Neither guard
takes the site as input, walks a path, or counts hops: they are one-level lookups over the
ordering province's own coast list. The zone-node array is the same `0x24`-stride runtime records
the task-force/state-5 machinery uses (`+0x08` state, `+0x0C` site province record, `+0x1C` also
carries the id bytes that drive the `+0xA1` owner bits), which is why the click classifier and
these gates index it identically.

**No other coast predicate exists.** `0x00518A20` (thunk `0x00403DAA`, one E9 thunk per guard,
censused by full-image `E9` scan) has exactly two static callers: the gate above (`0x4A5149`)
and the AI province valuation `0x0053E6E0` (at `0x53E850`, scoring a province by
"has a usable coast" alongside seven `0x00557170` capacity reads — the AI likewise treats coastal
access as a province-local property). `0x00518AA0` (thunk `0x004063C0`) has exactly one caller,
`0x4A5200`. The guards' caller sets are therefore exhausted by the refusal path and the AI
valuation: no order **executor** consults them — the stamped order kind 1 is applied by the
movement/transport pipeline of MR !4's naval turn, which the capacity section above already
maps. So the original never asks "does this coast touch the site's zone" — for friendly sites it
never asks about coasts at order time at all.

**Settled for rule 32.** Embarkation is keyed to the army's own province; "same coast" and "same
zone" are both false; there is no distance limit anywhere on the path (no hop counter, no range
term, no path walk in any of the four order functions `0x004A3E50`/`0x004A3F30`/`0x004A5080`/
`0x004A5760`). The order-time gates are: friendly site — non-adjacency (classifier) plus the
`TCountry+0x900` weight allowance; enemy beachhead — the province's own coast must include a
flagged (`+0x1C` bit 2) zone that passes `0x00513CA0`, plus live site capacity ≥ new + in-flight
demand; both only in the non-adjacent case. **Still open:** the static meaning of zone-node flag
bit 2 as authored (only its use sites are traced); message `0x2745`'s text (its block/index is
not in `STR#ENU.GOB`; the refusal semantics come from the argument slots); whether the `+0x1C`
bit-5 flag the classifier branches on is the "site established" stamp of MR !4's state machine
(consistent with, but not proven identical to, `0x00556100`'s writes).
## Verified: there is no site-age gate on landings

**The question (wanted-values §8 row 1, remainder of MR !4).** MR !4 settled *what* naval action
16 targets: the selected cell's own province record (`0x00563360` — a five-instruction lookup of
the short at cell-record `+0x14`, scaled by `0xA8` onto `*(map+0x10)`, sentinel `-1`). Left open
was whether that getter's four callers (`0x00559CCE`, `0x00559F04`, `0x0055A203`, `0x0055A385`)
or any other part of the landing path gates on the **age** of the site — manual 1943's "you
cannot move land forces on the turn the landing site is established". **Answer: no. The original
stores no establishment time on anything, and nothing compares anything against time on the
landing path.**

**The `+0xA1` census is closed.** The stamp byte of the province record (stride `0xA8`, base
`*(0x006A43D4)+0x10`) is referenced at exactly eight sites, which enumerate its whole life:

| Site | Direction | What it does |
|---|---|---|
| `0x005561A3`/`0x005561AB` | set | `0x00556100` state-5 branch: ORs `1 << (taskforce+0x1C & 0x1F)` into the landing target's record; guarded by the one-shot latch byte task-force `+0x26` |
| `0x005577CE`/`0x005577D6` | clear | `0x005577B0` opening sweep: `0` to `0xFC00` stride `0xA8` — **all 384 province records** — zeroing `+0xA1` (with a `0x0054ABF0` notification per set record when the mode word at game `+0x44` is 1) |
| `0x004A4E80` | read | army beachhead click classifier: tests `1 << (own_country & 0x1F)` at the destination at order-issue time (*Verified embarkation gate*) |
| `0x0053F780` | read | AI/order-object probe: province indexed by the object's word `+0x30`, bit `1 << [obj+4]`; if set, calls thunk `0x004028C9` |
| `0x00548295`, `0x0054AF69` | copy | save/load codec: copied to/from the record stream with `+0xA0`/`+0xA2`/`+0xA3` (load variant from source offset `+0xC1`) — persisted in saves, runtime-transient in play (MR !14's scratch-in-saves observation) |

The wipe sweep `0x005577B0` runs exactly once per game turn: its single call site is
`0x0057F365` in the naval phase routine `0x0057F280` (`ecx = 0x006A43E4`, argument 1), reached
unless the mode word at game `+0x44` is 2. So a country's stamp bit exists only **between** the
naval resolution that set it and the next naval pass that wipes it; a task force staying in
state 5 re-ORs it every turn (guarded by the latch byte, which the same pass clears at
`0x00557829` before dispatching resolution through `0x00557870`). Naval rule 29's "restamp" is
simply this branch re-running — no separate mechanism, no timestamp.

**Nothing on the site could hold an age.** The province-record tail after the coast fields is
`+0x98`/`+0x9C` (embedded lists constructed at `0x0055DFBE`/`0x0055DFC9`), `+0xA0` (0/1 landing
byte: zeroed at `0x0055DFE5`, set by the `0x00560BA0` chain setter, copied in by the load
codec), `+0xA1` (the stamp above), `+0xA2`/`+0xA3` (save codec only). The task-force record has
no turn field either: `+0x08` state, `+0x0C`/`+0x18` target, `+0x10` ship chain, `+0x14`/`+0x20`
target indices, `+0x1C` country, `+0x1E`–`+0x24` demand words, `+0x26` latch,
`+0x28`/`+0x2C`/`+0x30` target vectors.

**And there is no time read to gate with.** All four `0x00563360` callers — `0x00559CCE` and
`0x00559F04` sit in the two click-validity checkers (entries `0x00559BD0`/`0x00559E00`, which
return a message id through table `0x0065C2F0`, 0 = accept, 1008–1016 = refusal strings),
`0x0055A203` and `0x0055A385` in the issue dispatcher `0x0055A160` — were scanned in full, as
were their direct callees. The only time-shaped accessor in the graph is thunk `0x00403B16` →
`0x00581260`, whose body is `movw 0x2e(%ecx),%ax; retl`: the **current player country** at game
`+0x2E`, not a turn counter. It fires only from `0x00554300`, `0x005642E0` and `0x0054ABF0`,
and its value is only ever used as a country: `0x005642E0` compares it against the task force's
`+0x1C`; `0x00554300` forwards it to target vtable `+0x40`/`+0x44`, whose base path
(`0x0048E710`) switches on pseudo-country ids 31/32/33. The land-conflict resolver `0x00558960`
(943 instructions) never calls it.

**The fresh-landing gates, complete and age-free.** The dispatcher's non-civi branch
(`0x0055A203`) is: province = `0x00563360(cell)` (null ⇒ refuse); then `0x00554590(province)` —
false when demand (Σ of `+0x1E`/`+0x20`/`+0x22`/`+0x24`) is 0 or when **any** hull in the
task force's `+0x10` chain has its member flag `+0x0C` set (that flag is the refresh
`0x00557560`'s `unit+0x1C <` naval-table-word test) — else it returns `byte[province+0xA0]`,
the landing permission; then `0x00554460(province)` = the diplomacy manager query
`0x006A43D0` vftbl `+0x48` on (task-force `+0x1C`, owner byte `province+0x00`): true ⇒ code 1 ⇒
class 7 ⇒ silent return, false ⇒ code 16 ⇒ class 6 ⇒ the state-5 issue case at `0x0055A37E`.
Code 1 also covers the `0x00554590` failure. No age term appears at any step.

**What this means for the remake.** "Site ready" in the original is the **presence of the
per-turn stamp bit** read at order-issue time. Since the bit is only ever written inside naval
resolution and wiped at the start of each naval pass, a site established during turn N's naval
pass cannot produce a friendly-beachhead dispatch until turn N+1's order phase — manual 1943's
earlier-turn rule is emergent stamp timing, not a stored age. Modern's `LandingSince`
(naval rule 29) therefore has no counterpart: `Landing` readiness is expressible as "an own task
force is in state 5 at that site this turn", and re-ordering a landing at the same province does
**not** reset any age, because no age exists to reset. The stamp is per country, so several
countries' landings coexist on one site.

**Limits of the claim.** The within-turn phase order (order phase vs army vs naval resolution,
phase table `0x005421E0`) is not traced here; the emergent-1943 argument assumes order issuance
happens before the naval pass of the same turn, which matches click-time issuance but is not
proven from the table. The authored meaning of `province+0xA0` is known only from its use sites
(read at `0x005545E9`, `0x00559D19`, `0x00559F4F`). The `0x0065C2F0` message ids 1008–1016 have
not yet been looked up in `STR#ENU.GOB`. Which of the two codec sites (`0x00548295` from source
`+0xC1` vs `0x0054AF60` from `−0x4`) is save and which is load was not separated.
