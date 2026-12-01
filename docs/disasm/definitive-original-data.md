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

## Verified trade phase: the between-turn world-price rule

This recovers the oldest unknown on `wanted-values.md` §4: how a commodity's world price
moves between turns. The price is not scenario data — it is runtime state the trade phase
recomputes once per turn from a persistent record per commodity.

### Phase driver and the commodity manager

The trade phase is `0x0057F3C0`, state-vtable slot `+0x60` of `PTR_LAB_00662A58` (reached
through thunk island `0x00407D92`; the island appears only as a DATA xref, which is why an
E8 scan finds nothing). Its order: message `0x2134` with `state+0x2E`; every power's vtable
`+0x170`; then on the commodity manager `DAT_006a43CC` (0xAF0 bytes, ctor `0x005B7A20`,
vtable `0x0066D990`, init `0x005B7A90`): vtable `+0x28` (per-turn clear) → `+0x68` (nation
and minor stock updates) → `+0x6C` (minor accumulation) → `+0x74` (great-power
accumulation) → `+0x30` (the price writes) → `+0x2C` (deal settlement) → conditional
`thunk_FUN_0054B5B0` when `state+0x44 != 0` → `+0x58`.

The manager holds **17 price records**, one per tradable commodity, stride `0xA0` bytes at
manager base. Opening prices are the u16 table at `0x0069A910` —
`100,100,100,100,100,300,100,100,300,300,300,300,300,900,900,900,900` — and init copies
each into three record fields. The price getter (vtable `+0x4C`, `0x005B8FE0`) returns the
constant 500 for id 21 and 200 for id 22 (never storage) and `record[id].+0x0A` otherwise;
every consumer reads prices through it. The two constants match the manual's gold $200 and
gems $500, and ids 21/22 are exactly gold and gems in the 23-commodity id space (the four
untradable foods are the never-priced ids 17–20); the 17 records are the fifteen roster
commodities **plus oil and fuel, which are tradable and priced like everything else**.

Record layout (`B = manager + id * 0xA0`):

| Offset | Field |
|---|---|
| `+0x08` | u16 previous-turn price (what the Bid-and-Offers screen displays) |
| `+0x0A` | u16 current world price, plain dollars |
| `+0x0C` | u16 buyer count — countries whose net is negative, counted without magnitude |
| `+0x0E` | u16 seller count — countries whose net is positive |
| `+0x10` | double supply pressure — the summed weighted contributions below |
| `+0x18` | u16 summed surplus units |
| `+0x1A` | u16 opening price — the permanent floor reference |
| `+0x1C` | 7 signed shorts: great-power net for this commodity |
| `+0x2A` | 16 signed shorts: minor net for this commodity |
| `+0x4A` | per-country settled-quantity array written by the `+0x2C` settlement sweep |

The per-turn clear (vtable `+0x28`, `0x005B7FC0`) zeroes `+0x0C`, `+0x0E`, `+0x10`, `+0x18`
and both net arrays every trade phase, and **never touches `+0x08`, `+0x0A`, `+0x1A`**:
the price itself and its floor survive, the per-turn bookkeeping does not. "A market nobody
came to keeps its price" is literal: nothing else writes `+0x0A` for an untouched record.

A country's per-commodity net is read through country vtable `+0x7C` (`0x004DDB20`, signed
u16 at `country + 0x1C6 + 2*commodity`); the setter (`0x004DDB40`) clamps input to
`min(value, country+0xA4)` and takes −10 as "no entry". **Positive net is surplus, negative
is shortage** — confirmed behaviourally by country vtable `+0x188` (`0x004DD4E0`), where a
minor with a negative net for commodities 7–11 asks a great power (vtable `+0x19C`) for
supply of exactly that commodity.

### Pressure accumulation

Great powers (manager vtable `+0x74`, `0x005B98D0`): after running each nation's `+0x188`,
for each of the 17 commodities, for each of the 7 great powers (gated by `thunk_FUN_00581280`):

- net < 0 → buyer count `+0x0C` += 1 (demand is a count of deficit countries, never a magnitude);
- net = 0 → nothing;
- net > 0 → seller count `+0x0E` += 1, surplus `+0x18` += net, and pressure `+0x10` +=
  `factor`, where `factor` = 1.0 if net = 1, else `pow(eraBase, e)` with `e = net − 1`
  capped at 23, **clamped to 2.0**.

`eraBase` is a step function of the turn counter: bucket = `(short)(state+0x2C) / 4`
(signed), and the great-power table is `<11→1.10, <21→1.08, <31→1.06, <41→1.04,
<51→1.03, <61→1.02, else→1.01`.

Minors (manager vtable `+0x70`, `0x005B9B30`, reached from `+0x6C` after each minor's
vtable `+0xAC`) accumulate the same record fields for the 16 minors, with three differences:

1. the surplus magnitude entering both `+0x18` and the exponent is `min(net, vtable+0x78(commodity))` —
   a second per-commodity country quantity caps the contribution;
2. the pressure term is gated: the minor contributes 0.0 unless `price getter(commodity) >=
   minor+0x124`, a per-minor reservation price — the counts still increment, only the
   weighted term is withheld;
3. the era table has ten steps — `<11→1.10, <21→1.09, …, <71→1.04, ≤80→1.03, ≤90→1.02,
   else→1.01` — and there is **no 2.0 clamp**.

A third minor block (from `0x005B9DCE`) counts minor shortages (net < 0, commodities 13–16)
into the buyer count. Minors sell raws (loop over commodities 0–7) and buy goods
(13–16), which matches "minors supply raws and consume goods".

The counter feeding both era tables, `state+0x2C`, is zeroed at scenario init
(`0x0057BBF0`) and advanced by a five-byte routine at `0x0057D950` (`INC word [this+0x2C]`,
`RET`) wired as slot `+0x40` of the world-state vftable `0x00662A58` (dispatch row
`0x00662A98`, island `0x00402D1A`). The indirect dispatch is now resolved. The only
`call [+0x40]` in the binary whose object is the world state (`[0x006A20F8]`) is
`0x0057E5B2`, inside the End Turn state machine `0x0057DA70` — itself world-vftable slot
`+0x4C`, pumped by the engine idle handler `0x00413950`, which dispatches **one state per
call** (a 114-byte wrapper that locks, calls `[state +0x4C]`, unlocks). Inside the machine,
`switch (state − 1)` (jump table `0x0057EB4C`, case table `0x0057EBEC`) reaches the tick arm
`0x0057E59F` from exactly one case, `state == 0x10`; the arm writes the next state `0x11`
*before* the call, so the `INC` fires at most once per entry into state `0x10`. The only
writer of `0x10` into the state word is the End Turn confirmation's YES branch
(`0x004FC84F–0x004FC857`, immediately after the dialog at `0x004FC81B`; the only other
binary-wide `mov [reg+4], 0x10`, at `0x005E0BB3`, is a WAV `fmt ` chunk size field and is
unrelated). The same machine pass runs the commodity pipeline (state `0xa` → slot `+0x60` →
`0x0057F3C0`, whose manager calls are the `+0x28/+0x68/+0x6C/+0x74/+0x30/+0x2C/+0x58`
sequence above) and the naval phase (state `0x14` → slot `+0x5C` → `0x0057F280`), and pump
entry decrements the countdown word at `0x006A43C4` once per pass through state `0x10` —
all once-per-End-Turn by construction.

**Verdict: one tick = one End Turn.** A turn advances the calendar by exactly one quarter
(`docs/gui-shell.md`), so one tick is also one calendar quarter. The era bucket
`(short)(state+0x2C) / 4` is therefore whole elapsed **years** since scenario start: the
tables' 10-bucket steps are decades. For a Spring-1820 scenario (the observed fresh-game
start, "The Recovery of France 1820") the ten-step table runs
1.10 through bucket 10 (1820–1830), −0.01 per decade, 1.03 for buckets 71–80 (1891–1900),
1.02 for 81–90 (1901–1910), 1.01 from 1911. The bucket is elapsed years since *scenario
start*, whatever calendar year the scenario begins in. (Calendar mapping is arithmetic on
the verified bucket rule; the tick unit itself is byte-verified as above.)

### The price write: `0x005B8AD0` (vtable `+0x34`)

The dispatcher (vtable `+0x30`, `0x005B8AA0`) calls the writer once per record for ids
0–16. The writer first copies `+0x0A → +0x08` (so `+0x08` is always last turn's price),
then branches on the commodity id through a jump table at `0x005B8C94`.

**Six commodities are pegged, not cleared.** For ids 8, 9, 10, 11, 12 and 16 the price is
recomputed as an integer formula over *other records' prices* (truncating `/2` and `/3`,
`Pk` = world price of record k):

```text
p8  = ( p13/3 + 3*((p0 + p1)/2) ) / 2      p10 = 3 * p2
p9  = ( p14/3 + 3*p2 ) / 2                 p11 = ( p15/3 + 3*((p3 + p4)/2) ) / 2
p12 = 3 * p6                               p16 = ( p15 + 3*p11 ) / 2
```

ids 13, 14 and 15 take the generic path despite sitting in the jump table. The peg shape is
always `3 × input-side cost` optionally averaged with `derived-good / 3`: a material or
good is kept on its recipe ladder relative to its inputs, and supply/demand cannot move a
pegged record at all. With the roster names now pinned (see the next subsection) the pegs
read: `p8 fabric = (clothing/3 + 3*((cotton+wool)/2))/2`, `p9 lumber = (furniture/3 +
3*timber)/2`, `p10 paper = 3 × timber`, `p11 steel = (hardware/3 + 3*((coal+iron)/2))/2`,
`p12 fuel = 3 × oil`, `p16 arms = (hardware + 3*steel)/2`, with `p16` chaining off the
*freshly written* `p11` of the same turn.

### The record-index → commodity-name mapping (pinned)

The record index *is* the commodity id, `0`-based, and the name roster is a 23-entry
fixed-stride table in the executable's `.data` at `0x0069A050`: 23 NUL-padded ANSI
strings, stride `0x1E` (index `i` at `0x69A050 + 30·i`). In memory order (index 0 first):

| id | name | | id | name | | id | name |
|---|---|---|---|---|---|---|---|
| 0 | Cotton | | 8 | Fabric | | 16 | Arms |
| 1 | Wool | | 9 | Lumber | | 17 | grain |
| 2 | Timber | | 10 | Paper | | 18 | produce (UI: Fruit) |
| 3 | Coal | | 11 | Steel | | 19 | fish |
| 4 | Iron | | 12 | Fuel | | 20 | livestock |
| 5 | Horses | | 13 | Clothing | | 21 | gems |
| 6 | Oil | | 14 | Furniture | | 22 | gold |
| 7 | Food | | 15 | Hardware | | | |

The ids the manager never stores records for land exactly where §4 predicted: 17–20 are
the four untradable foods, and 21/22 are gems/gold — the getter's hardcoded `21 → 500`,
`22 → 200` are the manual's gems $500 and gold $200, so the constants *and* the names now
agree on the same two slots. The 17 stored records are ids 0–16: the fifteen roster
commodities plus oil (6) and fuel (12). The table itself has no address-taken xref (it
lives in the same `.data` string run as the RTTI class names); the mapping is nevertheless
**verified**, because three independent checks all close on it and nothing else:

1. **The UI text pack repeats it.** `Data/STR#ENU.GOB` (a resource-only PE) carries the
   same 23-item list as one run of length-prefixed UTF-16 strings at `.rsrc` file offset
   `0xE152`: `Cotton Wool Timber Coal Iron Horses Oil Food Fabric Lumber Paper Steel Fuel
   Clothing Furniture Hardware Arms Grain Fruit Fish Livestock Gems Gold` — same slots,
   same order; only slot 18 differs (`Fruit` in the UI list, `produce` in the `.data`
   copy). The manual's food-resource sentence ("grain, livestock, fruit, fish") matches
   slots 17–20 under this alignment.
2. **The opening prices reproduce every peg.** Feeding the 17 baselines from `0x0069A910`
   (`100×5, 300, 100, 100, 300×5, 900×4`) through the six peg formulas at zero rounding
   error yields each pegged record's own baseline exactly: fabric `300 = (900/3 +
   3·(100+100)/2)/2`, lumber `300`, paper `300 = 3·100`, steel `300`, fuel `300 = 3·100`,
   arms `900 = (900 + 3·300)/2` with steel read freshly. The 100/300/900 tiering of
   `formulas/trade.md` holds contiguously over exactly the ids this table names
   raw(0–6,7), material(8–12), goods(13–16), with horses (5) the documented exception.
3. **The peg endpoints are the recipe table's own commodities.** All six pegged slots are
   recipe outputs (fabric, lumber, paper, steel, fuel, arms) and every operand slot is
   that recipe's input or consumer; no permutation of the names outside this alignment
   makes all six formulas read as recipe ladders at once.

Note the id space here is the *engine's record id*, which is not the merchant-marine
"commodity order" (`Clothing` first) that `docs/formulas/trade.md` documents for deal
settlement priority — two different orderings over the same set, no contradiction.

**All other commodities use the generic rule**, which is neither a fixed percentage nor a
clearing function but the larger of the two, in the direction of imbalance. With `d` =
`(double)buyerCount − pressure` (a double), the two candidates are the absolute step and
the 1% proportional step, each rounded by CRT `__ftol` (`0x005E73D0`); the float constants
`0.0, −0.01, 1.0, 0.1` live at `0x0066D8D0`:

```text
a     = ftol(price + d)                    ; absolute step
b     = ftol(price * (1 + 0.01 * d))       ; one percent per unit of d
new   = max(a, b)   if d >= 0              ; the move that goes FURTHER wins
new   = min(a, b)   if d < 0
floor = ftol(0.1 * opening(+0x1A))         ; ten percent of the OPENING price
new   = max(new, floor);  if new > 31999 then new = 32000
record+0x0A = new
```

The min/max direction was read from the raw x87 (`0x005B8BBF`–`0x005B8C88`), not just the
decompiler: `d ≥ 0` picks the candidate `≥` the other, `d < 0` the candidate `≤` the other.
Since both candidates share the sign of `d`, this is `price += sign(d) · max(|d|,
price·|d|/100)` — above price 100 the proportional term dominates, below 100 the absolute
step takes over.

Direct answers to §4's checklist: it is **not** a percentage step alone and **not** a
proportional supply/demand function — it is `max`/`min` of an absolute and a 1%
proportional step sized by `(deficit-country count − Σ weighted surpluses)`; there is **no
dead band** (`d = 0` simply writes the price back unchanged, so a matched or untended
market holds — the manual's third direction is a consequence, not a threshold); bounds are
**floor = 10% of the opening price, cap = 32000**; and prices are **plain unscaled integer
dollars** — no ×10 or fixed-point anywhere, only the `+0x10` accumulator is floating point.

Demand enters as headcount and supply as a decaying exponential of magnitude — this
asymmetry is why a world of desperate small buyers can outbid a single huge seller on
price direction, and why the era tables matter: as `eraBase` sags toward 1.01, weighted
surplus shrinks and the same physical oversupply pushes prices down less over time.

## Verified diplomacy phase: subsidies, the attitude matrix, and the bidder order

Recovered statically on 2026-11-28 and re-verified against this exact binary on 2026-12-01
(each function below re-decompiled, each thunk and vtable slot re-read from the raw file);
the setter was additionally round-tripped live in-game (`poke → save` and `tamper → load`)
on 2026-11-28. This settles the bidder/subsidy wants of
[wanted-values.md](wanted-values.md) §4.

### The country manager and its pair matrices

The **country manager** is a `0x18DC`-byte object at `DAT_006a43d0` (ctor `FUN_004ee6c0`,
vptr `0x00654D90`, 40 slots; init `FUN_004ee7a0`). It owns a family of 23×23 signed-word
pair grids indexed `[y*0x17 + x]`, kept symmetric by the writer:

| Offset | Content | Default |
|---|---|---|
| `+0x79C` | **attitude** toward each partner power | 0 |
| `+0xBBE` | last diplomatic event code per pair | 0 |
| `+0xFE0` | turn stamp of last pair change | `0xFFFF` |
| `+0x1402` | pair war/peace state (0 = war, 2 = peace) | 0 |

The attitude writer is manager vtable `+0x28` = `FUN_004efcb0(a, b, value)`: clamp the value
to `0…0xFF`; force it to **at least 50 when the two countries are not adjacent**; after
writing, mirror the cell through slot `+0x2c`. Display code normalizes with
`value * 100 / 0xFF` (`FUN_004f0e20`) — the matrix is a 0–255 scale, not a percent.

The attitude matrix is **recomputed, not incrementally updated**: two refresh loops
(`0x005B2DA0`, `0x005B3400`) iterate all power pairs `x, y < 7` over the power array
`DAT_006a4310`, call `partnerPower->vtable+0x1e8(x)` for each pair, and store the result
through `manager->vtable+0x28` (verified at `0x005B2E5F`/`0x005B2E76`).

### The subsidy: a treaty word with two vtable gates

A subsidy is stored on the **grantor's** power object as a per-pair treaty word,
`word[power + 0xE0 + 2*country]`: `0xFFFF` means no subsidy, otherwise the **low 14 bits
(`& 0x3FFF`) are the percent itself** — the percent flows in verbatim, with no scaling
anywhere in the chain. The running sum of every percent commitment the power is paying
lives at `power + 0xAC`.

Both power vtables, `0x00654088` and `0x00653938`, share the whole chain, and every entry
is a thunk island; the three subsidy thunks have **zero direct `E8` callers** (verified by
a full `.text` scan — there is no non-vtable path to any of them):

| Slot | Thunk | Target | Role |
|---|---|---|---|
| `+0x38` | `0x00403995` | `FUN_004d7ae0` | treasury adjustment, fired once per committed-sum change |
| `+0x1D4` | `0x004042FF` | `FUN_004de340` | **subsidy setter** |
| `+0x1DC` | `0x00404160` | `FUN_004de700` | **affordability gate** |
| `+0x1E8` | `0x0040658C` | `FUN_004de790` | **attitude provider** |

Setter `FUN_004de340(country c, newVal)`, verbatim shape:

```c
old = word[power+0xE0 + c*2];
if (newVal != old) {
    if (newVal != 0xFFFF && !vtable+0x1DC(c, newVal)) return false;   /* the gate, below */
    if (old    != 0xFFFF) { power->committed(+0xAC) -= (short)(old    & 0x3FFF); vtable+0x38(); }
    if (newVal != 0xFFFF) { power->committed(+0xAC) += (short)(newVal & 0x3FFF); vtable+0x38(); }
    word[power+0xE0 + c*2] = newVal;
}
/* side effect when the grantor has a human player, newVal is a real subsidy, and any
   third power t has manager->attitude(+0x79C)[t][c] > 0xF9: raise event string 0x2753
   (a "treaty upset" notification) through the settings object vtable +0x84. */
```

Affordability gate `FUN_004de700(c, newVal)`: the new percent is payable when

```c
current = ((short)word[power+0xE0 + c*2] > 0) ? word & 0x3FFF : 0;   /* signed guard */
funds   = max(0, power->[0x10] + power->[0x8F0] / 100);              /* treasury + economy pool */
return current - (newVal & 0x3FFF) + funds >= 0;                     /* headroom covers the delta */
```

`+0x8F0` is a per-period economy pool — initialized `0x653498[difficulty]*225` at
`0x004D8A98`, updated from the per-difficulty tables at `0x653498/0x6534B0/0x6534C8/
0x6534E0/0x6534F8/0x653510` at `0x004DB3C0`, restored by the save-record handler at
`0x00547327` — **not** a subsidy field.

### How subsidies reach trade: headroom into attitude into acceptance

The attitude provider `FUN_004de790(c)` returns, for the grantor toward partner `c`:

```c
v = max(0, treasury(+0x10) + economyPool(+0x8F0)/100) - committed(+0xAC) - c;
```

— the grantor's money headroom minus all percents it is already paying, minus the partner
index. The partner-index term is what orders equal-money partners deterministically. Port
caution: the function's last instruction is `SETNS AL`, so the provider's raw return carries
the sign of `v` in bit 0 and `v >> 8` above it; the clamps that actually shape the matrix
are the writer's (`0…0xFF`, at least 50 when non-adjacent). The 2026-11-28 report's shorthand
"clamped 0–255 in the provider" describes the matrix outcome, not the provider's encoding.

The consumer is the AI **buy-acceptance test** `FUN_004E8040` (power vtable `+0x274` of the
variant built at `0x4E6AB9`/`0x4E6B64`). Structure, verified 2026-12-01: bail out when
manager `+0x60` says the commodity is already being traded; sum own and trade-partners'
desire floats (power vtable `+0x23c`/`+0x240`; partners via manager `+0x8c` count and
`+0x90` indexed partner — partners being the `== 2` entries in the `+0xBBE` event grid);
take `maxDesire` over all live powers (`DAT_006a4370…0x6A438C`, the seven-power array);
read `attitude[buyer][seller]` at `manager+0x79C + (buyer*23 + seller)*2`; then

```c
score  = 0.5 * ( maxDesire/demandSum
               + (attitude[buyer][seller] + minPrice) / (adjacencyIndex + demandSum + 100) );
accept = (offerValue <= score)                     /* offerValue = power vtable +0x228 */
```

with `minPrice` the max of own and partners' `+0x240`, and `adjacencyIndex` the settings
scalar `(*DAT_006a20f8)[+0x2c]` rounded `(x + x/4)/4` and capped at 60. (Correction to the
2026-11-28 draft: the second denominator also carries `demandSum`, and acceptance is
`≤`, not `<`.) Note what the provider formula does **not** do: it subtracts the grantor's
*own* committed sum and the partner index — the recipient's percent is never read back as a
number. The subsidy acts on trade through this headroom-derived matrix entering the
acceptance threshold linearly; there is no percent-ranked bidder list in this path at all.

### The bidder ordering itself

The list an offer passes down is produced by manager vtable `+0x40` = `FUN_004f1630`:

```c
score[i] = Σ manager->[+0x1824][i][0..3]     /* four dwords summed per power, 7 rows */
/* selection sort over live powers (power array DAT_006a4310[i] != 0); a tie is broken by
   FUN_005e83f0() & 1 — a coin-flip re-rolled on every call, non-deterministic. */
```

The `+0x1824` score grid is persisted — copied by the save and load handlers with `rep
movsd` at `0x005483F6` and `0x0054C50E` — but **no gameplay writer was found** for it; what
accumulates into those score rows is the one residual gap in this section. What is settled:
the order is by accumulated per-pair score with random tie-breaks — not by current subsidy
percent (which is the remake's v31 chosen rule), and not id order.

### The subsidy buttons' percents — exhaustive negative, plus a named lead

The percent ladder **is not stored as data anywhere**: word/dword/byte scans of
`Imperialism.exe`, of every file under `game/`, and of all 43 `TABLE` resources in
`tabsenu.gob` return zero hits for `5,10,25,50,75,100` in any width. The six buttons exist
statically only as six consecutive `STR#ENU.GOB` ordinals **1702–1707** (the dialog title is
ordinal 1661, "Subsidy", `push 0x67D`). The six `push imm32` sites at `0x466938 / 0x466BE7 /
0x467549 / 0x468418 / 0x4692EA / 0x46A1BB` that an earlier read took for the percentages are
dialog-builder layout arguments — a column index, object sizes `0x94`/`0x98`, geometry
constants, `"picture"/"pict"/"tool"` template names. The six button command handlers were
never enumerated statically; the dialog regions around those pushes reject
`create_function` and must be read with `disassemble_bytes`.

Because the setter applies the percent verbatim, a port needs only "button N ⇒
`vtable+0x1D4(country, percent)`". And the value space is not 5/10 alone: `README11.TXT`
documents a hidden feature ("Metterclicking") — holding **Ctrl** and clicking a Minor
Nation with a subsidy selected makes the Foreign Minister compute and place *the* subsidy
that makes you that nation's favorite trade partner, or a **100% subsidy** if no percent
can achieve it. So 100 is a placeable percent, a deterministic favorite test exists that
`vtable+0x1D4` flows into, and the ctrl-click handler is the recommended next trace target:
it *is* the favorite test in executable form, and its arithmetic pins the ladder the
buttons offer. `README.TXT` §VIII.C independently confirms the Great-Power rule recorded
from the release notes (`game-systems.md` "Release-notes correction"): between Great
Powers a subsidy governs only the grantor's own commodities.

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
