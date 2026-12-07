# API Gap Analysis: Army Builder Feature

## Executive Summary

This report analyzes what data and API capabilities are needed to build a Warhammer 40,000 10th Edition army builder (modeled after [New Recruit](https://www.newrecruit.eu/)), compared against what our API currently provides. The goal is to identify every gap that must be closed before a frontend army builder can be built on top of our API.

**Bottom line:** Our API already contains the majority of the raw game data needed (unit stats, wargear profiles, points costs, abilities, stratagems, enhancements, leader attachments). The primary gaps are around **data organization** (detachments as first-class entities, faction alliances, granular unit roles), **structured army composition rules** (wargear options as parseable data, min/max model counts, unit limits), and **army builder-specific endpoints** (detachment listings, battle sizes, validation rules).

---

## 1. What an Army Builder Requires

Based on extensive analysis of New Recruit's Warhammer 40k 10th Edition army builder, the feature requires the following data domains:

### 1.1 List Setup
- **Faction selection** with alliance categories (Imperium, Chaos, Xenos)
- **Battle size** selection (Combat Patrol 500pts, Incursion 1000pts, Strike Force 2000pts, Onslaught 3000pts)
- **Force type** (Army Roster, Crusade Force, Boarding Action)
- **Detachment selection** per faction (e.g., Space Marines have 40 detachments)

### 1.2 Detachment Context
Once a detachment is chosen, the builder must surface:
- The **detachment ability** (passive rule)
- **Stratagems** available (typically 6 per detachment)
- **Enhancements** available (typically 4 per detachment, with points costs)

### 1.3 Unit Browsing & Selection
Units organized by **role category**:
- Epic Hero
- Character
- Battleline
- Infantry
- Mounted
- Vehicle
- Dedicated Transport
- Fortification
- Allied Units

Each unit shows:
- **Points cost** (variable by model count)
- **Unit limits** (e.g., Epic Heroes are 0/1, some units 0/3)
- **Legends** designation (optional show/hide)

### 1.4 Unit Configuration
For each added unit:
- **Model count** selection (min/max from unit composition)
- **Wargear options** — structured choices (what can be swapped for what)
- **Enhancement assignment** (for Character models, from the selected detachment)
- **Leader attachment** — which characters can lead which units

### 1.5 Validation
- Total points vs. limit
- Required selections (battle size, detachment)
- Unit quantity limits enforced
- Minimum character requirements
- Leader attachment legality
- Wargear option legality

### 1.6 List Output
- View/print summary with all unit details
- Export (text, BattleScribe .ros format)
- Share link

---

## 2. Current API Capabilities

### 2.1 Endpoints Available

| Endpoint | Status |
|----------|--------|
| `GET /factions` | ✅ Full list with IDs, names, slugs, custom scores |
| `GET /factions/:slug` | ✅ Faction manifest with datasheet index |
| `GET /factions/:slug/datasheets` | ✅ Datasheet list for a faction |
| `GET /datasheets/:id` | ✅ Full denormalized datasheet |
| `GET /datasheets/search?q=` | ✅ Search by name |
| `GET /stratagems` | ✅ All stratagems (filterable by `factionId`, `detachment`) |
| `GET /enhancements` | ✅ All enhancements (filterable by `factionId`, `detachment`) |
| `GET /detachment-abilities` | ✅ All detachment abilities (filterable) |
| `GET /abilities` | ✅ Core/faction abilities |
| `GET /sources` | ✅ Rule sources |

### 2.2 Data Available per Datasheet

| Data | Status | Notes |
|------|--------|-------|
| Basic info (name, faction, slug) | ✅ | |
| Role | ⚠️ Partial | Only 5 values: `Characters`, `Battleline`, `Other`, `Dedicated Transports`, `Fortifications`, `null`. Missing granular categories (Epic Hero, Infantry, Mounted, Vehicle). |
| Model stat profiles | ✅ | M, T, Sv, InvSv, W, Ld, OC, base size |
| Wargear/weapon profiles | ✅ | Full weapon stats (range, type, A, BS/WS, S, AP, D, abilities) |
| Abilities | ✅ | Faction, Core, and Datasheet abilities with descriptions |
| Keywords | ✅ | Including faction keywords, `Epic Hero`, `Infantry`, `Vehicle`, `Mounted`, etc. |
| Wargear options | ⚠️ Text only | Free-text descriptions, not structured swap rules |
| Unit composition | ⚠️ Text only | Free-text like "4-9 Intercessors", not structured min/max |
| Points costs | ✅ | Per model-count tier (e.g., 5 models = 80pts, 10 models = 160pts) |
| Leader attachments | ✅ | Junction table mapping leader IDs to bodyguard unit IDs |
| Enhancement eligibility | ✅ | Junction table mapping datasheet IDs to enhancement IDs |

### 2.3 Related Data Available

| Data | Status | Notes |
|------|--------|-------|
| Detachment abilities | ✅ | 269 entries across 246 unique detachments |
| Stratagems | ✅ | 1,397 total (1,369 detachment-specific) |
| Enhancements | ✅ | 873 total across 246 detachments |
| Detachment IDs & names | ⚠️ Implicit | Exist as fields on abilities/stratagems/enhancements, not as a first-class entity |

---

## 3. Gap Analysis

### 3.1 Critical Gaps (Must Fix)

#### GAP 1: Detachments as a First-Class Entity

**Current state:** Detachment names and IDs appear as fields on stratagems, enhancements, and detachment abilities. There is no dedicated detachment endpoint or data file.

**Required:** A `/detachments` endpoint that returns:
```json
{
  "id": "000000750",
  "name": "Gladius Task Force",
  "factionId": "SM",
  "ability": { ... },
  "stratagems": [ ... ],
  "enhancements": [ ... ]
}
```

**Impact:** The army builder's detachment selection step needs to list all detachments for a faction and, once selected, surface the associated ability, stratagems, and enhancements as a cohesive package.

**Effort:** Low — all underlying data already exists. This is primarily a data aggregation/reshaping task. We have 247 unique detachments identifiable from existing `detachmentId` fields.

---

#### GAP 2: Granular Unit Role Categories

**Current state:** The `role` field on datasheets only has 5 values: `Characters`, `Battleline`, `Other`, `Dedicated Transports`, `Fortifications`.

**Required:** The army builder needs more granular categories:
- **Epic Hero** — distinguishable from regular Characters (unique, 0/1 limit)
- **Character** — non-epic hero character models
- **Battleline** — ✅ already exists
- **Infantry** — non-character, non-battleline infantry
- **Mounted** — cavalry/bike units
- **Vehicle** — tanks, dreads, etc.
- **Dedicated Transport** — ✅ already exists
- **Fortification** — ✅ already exists
- **Allied Units** — units from allied factions

**Mitigation:** Keywords already contain `Epic Hero`, `Infantry`, `Vehicle`, `Mounted`, `Monster`, `Beast`, `Walker`, `Fly`, `Battleline`, `Character`, `Fortification`, `Transport`. We can derive granular roles from keyword data.

**Effort:** Medium — requires building role derivation logic from keywords and adding a `category` field or similar to the datasheet response.

---

#### GAP 3: Structured Wargear Options

**Current state:** Wargear options are free-text descriptions, e.g.:
> "The Intercessor Sergeant's bolt rifle can be replaced with one of the following: • 1 Astartes chainsword • 1 hand flamer • 1 plasma pistol • 1 power weapon"

**Required:** For the army builder to let users interactively swap wargear, this needs to be structured data:
```json
{
  "model": "Intercessor Sergeant",
  "replaces": "bolt rifle",
  "choices": [
    { "name": "Astartes chainsword", "count": 1 },
    { "name": "hand flamer", "count": 1 },
    { "name": "plasma pistol", "count": 1 },
    { "name": "power weapon", "count": 1 }
  ],
  "constraint": null
}
```

**Impact:** Without structured wargear options, the army builder cannot present interactive wargear selection UI or validate choices.

**Effort:** High — requires parsing ~16,800 option text entries into structured format. These texts follow a mostly-consistent grammar but have edge cases (conditional rules like "For every 5 models..."). Options:
1. Write a parser for the option text grammar
2. Source structured option data from BattleScribe/BSData catalog files
3. Use AI-assisted parsing with human review

---

#### GAP 4: Structured Unit Composition (Min/Max Model Counts)

**Current state:** Unit composition is free-text like "4-9 Intercessors" or "1 Intercessor Sergeant".

**Required:** Structured data for the builder to enforce model count selection:
```json
{
  "models": [
    { "name": "Intercessor Sergeant", "min": 1, "max": 1 },
    { "name": "Intercessor", "min": 4, "max": 9 }
  ],
  "totalMin": 5,
  "totalMax": 10
}
```

**Impact:** The builder needs min/max model counts to let users adjust unit size and calculate variable points costs.

**Effort:** Medium — the text follows a regular pattern ("N ModelName" or "N-M ModelName") that can be reliably parsed. About 10,700 entries. The "EPIC HERO" suffix is also extractable (216 entries contain it).

---

#### GAP 5: Battle Size / Game Format Data

**Current state:** No data about battle sizes or force types.

**Required:**
```json
[
  { "name": "Combat Patrol", "points": 500 },
  { "name": "Incursion", "points": 1000 },
  { "name": "Strike Force", "points": 2000 },
  { "name": "Onslaught", "points": 3000 }
]
```

And force types: Army Roster, Crusade Force, Boarding Action.

**Effort:** Very Low — this is a small static dataset that can be hardcoded or added as a custom data file.

---

#### GAP 6: Faction Alliance Categories

**Current state:** Factions have no alliance/category classification.

**Required:** Each faction needs an alliance category for the faction selection UI and allied unit rules:

| Alliance | Factions |
|----------|----------|
| Imperium | Adepta Sororitas, Adeptus Custodes, Adeptus Mechanicus, Astra Militarum, Grey Knights, Imperial Agents, Imperial Knights, Space Marines |
| Chaos | Chaos Daemons, Chaos Knights, Chaos Space Marines, Death Guard, Emperor's Children, Thousand Sons, World Eaters |
| Xenos | Aeldari, Drukhari, Genestealer Cults, Leagues of Votann, Necrons, Orks, T'au Empire, Tyranids |
| Other | Unaligned Forces, Adeptus Titanicus |

**Effort:** Very Low — static mapping, can be added to `custom/factions.json`.

---

### 3.2 Important Gaps (Should Fix)

#### GAP 7: Unit Limits / Army Composition Constraints

**Current state:** No structured data about how many of each unit can be taken.

**Required:**
- Epic Heroes: max 1 per army (derivable from `Epic Hero` keyword)
- Other units: typically max 3 in Strike Force, max 6 in Onslaught (standard 10th ed rules)
- Some units have specific restrictions noted in their text

**Effort:** Low-Medium — standard limits come from the core rules and can be encoded as game-format rules. Unit-specific overrides would need review.

---

#### GAP 8: Enhancement-to-Unit Eligibility via API

**Current state:** The `datasheet_enhancements.json` junction table exists mapping which datasheets can take which enhancements. However, this data is not exposed through the API (it's a raw pipeline output file).

**Required:** The API should expose which enhancements a given unit (datasheet) is eligible for, or conversely, which units can receive a given enhancement. This could be:
- A field on the datasheet response: `eligibleEnhancementIds: [...]`
- A field on the enhancement response: `eligibleDatasheetIds: [...]`
- A query parameter on `/enhancements?datasheetId=X`

**Effort:** Low — data exists, just needs to be wired into the API response.

---

#### GAP 9: Datasheet-Stratagem Associations via API

**Current state:** The `datasheet_stratagems.json` junction table exists (338,918 entries) but is not exposed through the API.

**Required:** For showing relevant stratagems on unit cards or in play mode, the API should allow querying stratagems associated with a specific datasheet.

**Effort:** Low — data exists, needs API wiring.

---

#### GAP 10: Leader Attachment Data on Datasheet Response

**Current state:** The denormalized datasheet includes `leaderAttachments` but it appears to only show units the datasheet can attach TO (empty for non-leader units). The reverse direction (what leaders can attach to this unit) may not be included.

**Required:** Each datasheet response should include:
- `canLeadUnits: [{ id, name }]` — for character datasheets, which units they can lead
- `eligibleLeaders: [{ id, name }]` — for non-character units, which characters can lead them

**Effort:** Low — the `datasheet_leaders.json` junction table has all 7,600+ entries. Just needs bidirectional inclusion in the API response.

---

### 3.3 Nice-to-Have Gaps (Future Consideration)

#### GAP 11: Sub-Faction / Chapter Relationships

**Current state:** Space Marines sub-factions (Blood Angels, Dark Angels, etc.) are listed as keywords on datasheets but there's no explicit chapter-to-parent-faction mapping.

**Required:** New Recruit shows Space Marines with sub-faction groupings: Black Templars, Blood Angels, Dark Angels, Deathwatch, Imperial Fists, Iron Hands, Raven Guard, Salamanders, Space Wolves, Ultramarines, White Scars. The army builder should know which units/detachments belong to which sub-faction.

**Effort:** Medium — would need a sub-faction data layer with keyword-based unit filtering rules.

---

#### GAP 12: Show/Hide Toggle Categories

**Current state:** No data about which "optional" unit categories exist.

**Required:** New Recruit offers toggles to show/hide: Agents of the Imperium, Imperial Knights, Legends, Titans, Unaligned Forces, Unaligned Fortifications.

**Effort:** Low — can be derived from faction IDs and the `virtual`/legends flags. Some units may need a `legends` boolean added.

---

#### GAP 13: Transport Capacity Rules

**Current state:** The `transport` field on datasheets contains free-text transport capacity rules (e.g., "This model has a transport capacity of 12 Adeptus Astartes Infantry models").

**Required:** For full list validation, transport capacity should be structured (capacity number, keyword restrictions).

**Effort:** Medium — requires parsing transport text into structured data.

---

#### GAP 14: Points History / Seasonal Updates

**Current state:** Only current points values are stored.

**Required (future):** Tracking points changes over time for meta analysis.

**Effort:** Out of scope for MVP.

---

## 4. Summary Matrix

| # | Gap | Priority | Effort | Data Exists? |
|---|-----|----------|--------|-------------|
| 1 | Detachments as first-class entity | **Critical** | Low | ✅ Yes (scattered) |
| 2 | Granular unit role categories | **Critical** | Medium | ⚠️ Derivable from keywords |
| 3 | Structured wargear options | **Critical** | High | ❌ Only free-text |
| 4 | Structured unit composition (min/max) | **Critical** | Medium | ❌ Only free-text |
| 5 | Battle size / game format data | **Critical** | Very Low | ❌ No |
| 6 | Faction alliance categories | **Critical** | Very Low | ❌ No |
| 7 | Unit limits / army composition rules | **Important** | Low-Medium | ❌ No (standard rules) |
| 8 | Enhancement eligibility via API | **Important** | Low | ✅ Yes (not exposed) |
| 9 | Datasheet-stratagem associations via API | **Important** | Low | ✅ Yes (not exposed) |
| 10 | Bidirectional leader attachments | **Important** | Low | ✅ Yes (partially exposed) |
| 11 | Sub-faction / chapter relationships | Nice-to-have | Medium | ⚠️ Partial (keywords) |
| 12 | Show/hide toggle categories | Nice-to-have | Low | ⚠️ Partial |
| 13 | Transport capacity (structured) | Nice-to-have | Medium | ❌ Only free-text |
| 14 | Points history tracking | Nice-to-have | N/A | ❌ No |

---

## 5. Recommended Implementation Order

### Phase 1: Quick Wins (expose existing data)
1. **GAP 5** — Add battle size / game format static data
2. **GAP 6** — Add faction alliance categories to `custom/factions.json`
3. **GAP 1** — Create `/detachments` endpoint aggregating existing data
4. **GAP 8** — Expose enhancement eligibility on datasheets
5. **GAP 9** — Expose stratagem associations on datasheets
6. **GAP 10** — Add bidirectional leader attachment data

### Phase 2: Data Enrichment (parse/derive new fields)
7. **GAP 2** — Derive granular unit roles from keywords
8. **GAP 4** — Parse unit composition text into structured min/max
9. **GAP 7** — Encode army composition constraint rules

### Phase 3: Complex Parsing
10. **GAP 3** — Parse wargear options into structured swap rules

### Phase 4: Polish
11. **GAP 11** — Sub-faction relationships
12. **GAP 12** — Show/hide toggle categories
13. **GAP 13** — Structured transport capacity

---

## 6. New Endpoints Needed

| Endpoint | Purpose |
|----------|---------|
| `GET /detachments` | List all detachments (filterable by `factionId`) |
| `GET /detachments/:id` | Single detachment with ability, stratagems, enhancements |
| `GET /game-formats` | Battle sizes and force types |
| `GET /factions/:slug/detachments` | Detachments available for a faction |

### Modified Endpoints

| Endpoint | Changes Needed |
|----------|---------------|
| `GET /factions` | Add `alliance` field |
| `GET /factions/:slug` | Add `alliance`, list of detachments |
| `GET /datasheets/:id` | Add `category` (granular role), `eligibleEnhancementIds`, `eligibleLeaders`, `canLeadUnits`, structured `composition` and `wargearOptions` |
| `GET /enhancements` | Add `eligibleDatasheetIds` or support `?datasheetId=` filter |
| `GET /stratagems` | Support `?datasheetId=` filter |

---

## 7. New Data Files / Custom Data Needed

| File | Content |
|------|---------|
| `custom/alliances.json` | Faction-to-alliance mapping |
| `custom/game-formats.json` | Battle sizes (points limits) and force types |
| `custom/army-rules.json` | Army composition constraints (max duplicates per battle size, character minimums, etc.) |
| `data/detachments.json` | Aggregated detachment entities (generated by pipeline) |

---

## 8. Pipeline Changes Needed

| Change | Description |
|--------|-------------|
| Parse unit composition | Extract min/max model counts from description text |
| Parse wargear options | Extract structured swap rules from option descriptions |
| Derive unit categories | Map keywords → granular role categories |
| Generate detachments file | Aggregate detachment data from abilities, stratagems, enhancements |
| Extract Epic Hero flag | Add boolean from unit composition "EPIC HERO" suffix |
| Bidirectional leader map | Generate both `canLead` and `eligibleLeaders` on datasheets |

---

## Appendix A: Data We Already Have (Verification)

To confirm our data coverage, here are counts from the current dataset:

| Entity | Count |
|--------|-------|
| Factions | 25 |
| Datasheets (units) | ~2,000+ across all factions |
| Detachments (implicit) | 247 unique |
| Stratagems | 1,397 (1,369 with detachment) |
| Enhancements | 873 across 246 detachments |
| Detachment abilities | 269 |
| Core/faction abilities | varies |
| Leader attachment rules | 7,600+ entries |
| Enhancement eligibility | 41,900+ entries |
| Datasheet-stratagem links | 338,918 entries |
| Unit compositions | 10,700+ entries |
| Wargear options | 16,800+ entries |
| Points cost tiers | 12,600+ entries |
| Keywords | 15,740 entries (1,405 unique) |

## Appendix B: New Recruit Feature Scope Reference

Features observed in New Recruit's army builder for Warhammer 40k 10th Edition:

- **List creation:** Faction picker (categorized), name, points limit, force type
- **Detachment selection:** Required configuration step with validation warning
- **Battle size selection:** Required configuration step with validation warning
- **Unit catalog:** Split-pane UI with categories, points, limits, add/view buttons
- **Unit configuration:** Wargear swaps, model count, enhancement assignment
- **Leader attachment:** "Combine Leaders with Units" toggle, drag-to-attach
- **Validation:** Real-time points tracking, limit enforcement, required selections
- **List options:** Export, share link, play mode, duplicate, delete, custom view
- **Show/hide toggles:** Agents of the Imperium, Imperial Knights, Legends, Titans, Unaligned
- **BattleScribe compatibility:** Import/export .ros/.rosz files
