# GrimWorld 40,000 - Angels of Death

## Development Roadmap

This document describes the migration, validation, maintenance, and future development priorities for the unofficial Angels of Death continuation.

The active development target is RimWorld 1.7.

---

## Development Principles

- Preserve original faction content and intended gameplay.
- Preserve existing package identifiers and definition identifiers.
- Maintain shared technical systems in GrimWorld Framework.
- Maintain shared Imperial definitions and resources in Core Imperialis.
- Avoid redundant runtime assemblies in content modules.
- Resolve demonstrated compatibility defects before introducing features.
- Preserve historical version content.
- Avoid unnecessary gameplay balancing during migration.
- Keep stable main branches protected.
- Document validation evidence and outstanding limitations.
- Preserve original contributor attribution.
- Synchronize Framework collection documentation after module updates.
- Establish distribution permissions before public continuation releases.

---

## Development Workflow

Every development task follows four stages:

1. Investigation.
2. Implementation.
3. Build and validation.
4. Commit and integration.

New tasks use the following naming convention:

```text
Module - Type: Task - Step 01: Action
```

Supported task types include:

- Feature.
- Fix.
- Refactor.
- Migration.
- Compatibility.
- Documentation.
- Investigation.
- Test.
- Release.

Each distinct task starts at Step 01.

Historical migration numbering remains available through the existing project history.

### Collection Documentation

GrimWorld Framework maintains the central collection documentation.

Each module development task must conclude with a review of relevant Framework documentation.

The central documentation must reflect actual acceptance results, shared ownership decisions, compatibility evidence, integrated repository baselines, and deferred requirements.

Documentation-only synchronization does not require recompilation of unchanged runtime assemblies.

---

## Phase 01 - RimWorld 1.7 Collection Restoration

### Angels of Death Migration

Status: Complete; released as version 1.0.0 on 2026-12-22.

The goal is to restore and validate the existing Angels of Death content using the maintained GrimWorld Framework and Core Imperialis distributions.

### Stage 1 - Investigation

Status: Complete.

#### Step 01 - Repository and Dependency Investigation

- [x] Establish the original repository baseline.
- [x] Inspect existing branches and remotes.
- [x] Identify uncommitted generated development changes.
- [x] Review original metadata and dependency declarations.
- [x] Inventory active and historical content directories.
- [x] Inspect the legacy ShieldApparel project.
- [x] Compare the legacy project with Framework ownership.
- [x] Verify that Angels contains no active runtime assemblies.
- [x] Compare the original 1.6 and 1.7 directories.
- [x] Investigate Common and version-specific texture collisions.
- [x] Establish existing load-folder precedence.
- [x] Validate XML document syntax.
- [x] Audit definition and inheritance collisions.
- [x] Review shared sound ownership.
- [x] Inspect conditional Combat Extended references.
- [x] Establish the original isolated runtime baseline.
- [x] Verify preservation of original configuration and saves.

#### Original Runtime Baseline

The unmodified Angels of Death module passed:

- 44 of 44 automated runtime checks.
- 17 of 17 in-game assertions.
- All 12 expected active modules.
- Zero detected runtime error markers.
- Clean process exit.
- Original configuration and save preservation.
- Protected module directory preservation.

Run ID:

`f0818deb4b5a4b139f0344700a723316`

The run used the Core Imperialis diagnostic specification with Angels of Death added to the isolated module profile.

Combat Extended and Vehicle Framework were excluded.

This baseline established original startup compatibility rather than complete Angels-specific gameplay compatibility.

### Stage 2 - Implementation

Status: Complete.

#### Step 02 - Establish Development Branches

- [x] Preserve the original repository baseline.
- [x] Preserve reviewed generated development changes.
- [x] Record historical content checksums.
- [x] Record Common asset checksums.
- [x] Record active content checksums.
- [x] Record WeaponTweakData checksums.
- [x] Create the local staging branch.
- [x] Create the RimWorld 1.7 migration branch.
- [x] Restore only the reviewed generated files.
- [x] Verify stable main remains unchanged.

#### Step 03 - Repository Cleanup

- [x] Preserve the original ShieldApparel source archive.
- [x] Retire the obsolete local ShieldApparel project.
- [x] Remove tracked generated development artifacts.
- [x] Remove nine active XML backup files.
- [x] Remove the original Workshop publication identifier.
- [x] Standardize Git exclusions and attributes.
- [x] Standardize LoadFolders.xml capitalization.
- [x] Preserve existing load-folder contents.
- [x] Preserve historical content.
- [x] Preserve Common assets.
- [x] Preserve WeaponTweakData.
- [x] Verify no active local runtime assemblies are present.

#### Step 04 - Shared XML Definition Consolidation

- [x] Compare Volkite SoundDefs across Angels, Core, and Scattered Sons.
- [x] Confirm equivalent playback settings.
- [x] Confirm shared Core audio ownership.
- [x] Remove the three duplicate Angels Volkite SoundDefs.
- [x] Preserve existing definition identifiers through Core.
- [x] Preserve existing weapon references.
- [x] Correct six legacy AudioGrain_Folder fields.
- [x] Preserve AudioGrain_Clip fields.
- [x] Preserve all audio paths and playback settings.
- [x] Repeat XML syntax and definition validation.
- [x] Verify unrelated content integrity.

#### Step 05 - Continuation Metadata and Documentation

- [x] Apply unofficial continuation branding.
- [x] Standardize author metadata.
- [x] Preserve the existing package identifier.
- [x] Preserve historical supported-version declarations.
- [x] Preserve historical dependency metadata.
- [x] Update active Framework dependency information.
- [x] Update active Core dependency information.
- [x] Preserve the original module description.
- [x] Preserve existing load-order metadata.
- [x] Prepare README.md.
- [x] Prepare ROADMAP.md.
- [x] Prepare BUILDING.md.
- [x] Prepare NOTICE.md.
- [x] Complete initial documentation and metadata acceptance.

### Stage 3 - Build and Validation

Status: Complete within the documented acceptance scope.

Angels of Death is a content-only module.

No local C# compilation is required.

#### Step 06 - Automated Runtime Acceptance

- [x] Prepare a reusable Angels runtime profile.
- [x] Prepare an Angels-specific diagnostic specification.
- [x] Verify native SoundDef type.
- [x] Verify expected Framework and Core runtime assemblies.
- [x] Verify representative Space Marine apparel definitions.
- [x] Verify representative shield definitions.
- [x] Verify representative weapon definitions.
- [x] Verify representative building definitions.
- [x] Verify representative faction and pawn-kind definitions.
- [x] Verify all eleven Angels research definitions.
- [x] Verify shared SoundDef availability.
- [x] Verify representative inactive vehicle content exclusion.
- [x] Verify expected shield and apparel Harmony registrations.
- [x] Establish final standardized startup acceptance.
- [x] Verify protected environment integrity.
- [x] Preserve runtime evidence.

#### Standardized Runtime Results

| Validation | Result |
| --- | --- |
| Automated runtime checks | 119/119 |
| In-game diagnostic assertions | 93/93 |
| Assembly assertions | 7/7 |
| Definition assertions | 76/76 |
| Harmony assertions | 8/8 |
| Conditional negative definition assertions | 3/3 |
| Active modules | 12/12 |
| Detected error markers | 0 |
| Protected module directories | 8/8 unchanged |
| Process exit code | 0 |

Run ID:

`10ba5dc491404116acce2bb3947610e0`

Reusable runtime diagnostics:

```text
Profiles/framework-core-angels.txt
Checks/angels-of-death.json
```

The conditional negative assertions are included in the definition assertion count.

#### Step 07 - Targeted Gameplay Validation

- [x] Identify representative gameplay test equipment.
- [x] Investigate Grav Damage assembly ownership.
- [x] Inspect the existing Grav Damage implementation.
- [x] Identify direct active sound consumers using parsed XML.
- [x] Confirm disabled Volkite content.
- [x] Prepare an isolated gameplay environment.
- [x] Preserve original environment checksums.
- [x] Remove automated diagnostics from the copied gameplay configuration.
- [x] Launch the isolated gameplay session.
- [x] Complete the scheduled gameplay test matrix.
- [x] Close RimWorld normally.
- [x] Verify original configuration and save integrity.
- [x] Verify migration candidate integrity.
- [x] Verify shared distribution integrity.
- [x] Record gameplay evidence limitations.
- [x] Preserve gameplay results and evidence checksums.

##### Gameplay Test Matrix

| ID | Check | Result |
| --- | --- | --- |
| AOD-01 | Main menu initialization | PASS |
| AOD-02 | New colony generation | PASS |
| AOD-03 | Space Marine armor rendering | PASS |
| AOD-04 | Helmet rendering | PASS |
| AOD-05 | Backpack rendering | PASS |
| AOD-06 | Shoulder pad rendering | PASS |
| AOD-07 | Multi-apparel painter | PASS |
| AOD-08 | Chapter palettes | PASS |
| AOD-09 | Shield draft-state visibility | PASS |
| AOD-10 | Shield and weapon restrictions | PASS |
| AOD-11 | Executor bolt rifle and audio | PASS |
| AOD-12 | Plasma incinerator and audio | PASS |
| AOD-13 | Heavy flamer and audio | PASS |
| AOD-14 | Graviton weapon and audio | PASS |
| AOD-15 | Grav Damage mass-based bonus | PASS |
| AOD-16 | Representative melee weapon | PASS |
| AOD-17 | Heavy Bolter turret | PASS |
| AOD-18 | Lascannon turret and audio | PASS |
| AOD-19 | Astartes armor workbench | PASS |
| AOD-20 | Astartes weapon workbench | PASS |
| AOD-21 | Research and fabrication requirements | PASS |
| AOD-22 | Representative Astartes pawn generation | PASS |
| AOD-23 | Adeptus Astartes faction generation | PASS |

Manual gameplay results:

- Passed: 23.
- Failed: 0.
- Deferred within the scheduled matrix: 0.
- Pending within the scheduled matrix: 0.

These results are tester-reported.

##### Gameplay Evidence Limitations

- Manual gameplay log unavailable.
- No dedicated gameplay save retained.
- Manual gameplay error-marker classification unavailable.
- Automated acceptance logs retained and verified.
- Manual acceptance results recorded and checksummed.
- All 187 original configuration and save files unchanged.

##### Deferred Compatibility Requirements

The following requirements remain outside the accepted Phase 01 Angels profile:

- [ ] Vehicle Framework startup validation with the integration enabled.
- [ ] Representative vehicle functionality.
- [ ] Combat Extended startup and gameplay compatibility.
- [ ] Other optional integration validation.
- [ ] Historical RimWorld 1.5 and 1.6 runtime acceptance.
- [ ] Existing colony save compatibility.
- [ ] Dedicated gameplay save serialization validation.

Disabled Volkite weapons do not require activation during this migration.

The shared Volkite SoundDefs have passed availability checks.

Playback validation should take place when testing a module with an active consumer.

Previously accepted Framework functionality does not require full independent regression testing unless Angels exposes a new defect or relevant code changes are introduced.

### Stage 4 - Commit and Integration

#### Step 08 - Commit and Integrate

- [x] Review final automated acceptance evidence.
- [x] Review final manual gameplay evidence.
- [x] Review the complete migration change inventory.
- [x] Confirm historical and shared asset preservation.
- [x] Record deferred validation requirements.
- [x] Review configured repository remotes.
- [x] Verify and stage final acceptance documentation.
- [x] Confirm no unintended local assemblies are present.
- [x] Commit accepted repository and XML changes.
- [x] Verify the intended publication remote.
- [x] Publish the accepted migration through staging.
- [x] Integrate the accepted migration into staging.
- [x] Commit reusable runtime diagnostics.
- [x] Integrate reusable runtime diagnostics into staging.
- [x] Synchronize Framework central documentation.
- [ ] Verify final local and remote branch baselines.
- [x] Confirm stable main remains unchanged.
- [ ] Begin the agreed development tooling improvement tasks.

The accepted migration has been integrated and published.
The historical migration feature branch remains available locally.

| Repository | Accepted baseline |
| --- | --- |
| Angels technical migration | `a56ff4f` |
| Core Imperialis | `ecf6ac7` |
| Framework runtime baseline | `4aaeb29` |
| Framework documentation synchronization | `2363d19` |
| RuntimeTestRunner diagnostics | `e30c227` |

The accepted technical migration remains the reference for
runtime evidence. Subsequent documentation-only commits do
not replace that technical acceptance baseline.

Final collection verification remains a separate closing
requirement. Optional compatibility, historical saves and
public release requirements remain outstanding.

---

## Migration Baseline

### Original Angels of Death

| Property | Value |
| --- | --- |
| Original commit | `feda181` |
| Original branch | `main` |
| Package ID | `HappyPurging.AgeofDarkness` |
| Original Workshop ID | `3119816857` |
| Historical files | 470 |
| Common files | 4458 |
| Original active files | 252 |
| WeaponTweakData files | 25 |

### Standardized Angels of Death

| Property | Value |
| --- | --- |
| Active version | RimWorld 1.7 |
| Active files after cleanup | 243 |
| Unmodified remaining active files | 242 |
| Modified active sound definition files | 1 |
| XML documents | 76 |
| Invalid XML documents | 0 |
| Concrete definitions | 501 |
| Named inheritance nodes | 60 |
| Internal duplicate definitions | 0 |
| Internal duplicate inheritance names | 0 |
| Active local runtime assemblies | 0 |

### Accepted Foundational Baselines

| Repository | Tested baseline |
| --- | --- |
| GrimWorld Framework | `4aaeb29` |
| Core Imperialis | `ecf6ac7` |
| RuntimeTestRunner | `55e955e` with Angels diagnostic files |

These are the foundational runtime baselines used during Angels acceptance.

### Evidence Summary

| Evidence | Result |
| --- | --- |
| Original automated runtime baseline | 44/44 |
| Original in-game assertions | 17/17 |
| Standardized automated runtime acceptance | 119/119 |
| Standardized in-game assertions | 93/93 |
| Manual gameplay acceptance | 23/23 |
| Original environment integrity | 187/187 files unchanged |
| Framework distribution integrity | Passed |
| Core distribution integrity | Passed |
| Migration candidate integrity | Passed |

---

## Shared Ownership Decisions

### ShieldApparel

GrimWorld Framework owns the maintained shield apparel implementation.

The legacy Angels ShieldApparel project has been retired.

The maintained implementation is distributed as:

```text
ShieldApparelFix.dll
```

Its managed assembly name remains `ShieldApparel`.

Both automated registration checks and representative manual shield visibility checks passed.

### Apparel Graphics and ItemPainter

The existing Framework GW4KArmor and ColorPicker implementations are retained.

Representative Angels apparel rendering, recoloring, chapter palettes, and shared equipment behavior passed gameplay validation.

No speculative painter refactoring is required.

### Volkite Sounds

Core Imperialis owns:

- `GW_SS_VokiteLight`
- `GW_SS_VokiteMedium`
- `GW_SS_VokiteHeavy`

Angels-specific sound definitions remain in Angels when they have distinct definition identifiers or playback requirements.

The three shared Volkite SoundDefs passed automated availability checks.

The inspected Angels base definitions contain no direct active Volkite sound consumers.

Disabled Volkite weapons remain disabled.

### Turret Textures

Five overlapping turret texture paths contain different assets in Common and the version-specific directory.

Both variants are preserved.

Load-folder precedence remains unchanged.

Representative Heavy Bolter and Lascannon turret graphics and firing behavior passed gameplay validation.

The migration does not attempt to redesign or normalize the historical texture variants.

### Grav Damage

The Angels XML references:

```text
GravDamege.ModExtension_MassToDamage
```

The implementation is provided by:

```text
GrimWorld-Framework/1.7/Assemblies/GravDamege.dll
```

Assembly loading, extension availability, and representative gameplay behavior have been established.

The original configured thresholds and damage multipliers are preserved.

Potential implementation modernization belongs to a separate Framework investigation.

No blocking Grav Damage regression was demonstrated during Angels acceptance.

---

## Development Tooling Improvements

The following tooling work is scheduled after Angels integration and before beginning the next content module migration.

These are separate development tasks with independent step counters.

### RuntimeTestRunner - Feature: Automatic Artifact Cleanup

Status: Planned.

Objectives:

- Inventory existing runtime artifacts.
- Establish a configurable retention policy.
- Preserve permanent acceptance reports and checksums.
- Preserve failed runs until their investigation is complete.
- Preserve explicitly retained runs.
- Provide a cleanup preview.
- Report recoverable disk space.
- Remove eligible temporary artifacts safely.
- Protect original configurations and saves.
- Protect accepted and historical distributions.
- Prevent cleanup from following unsafe junctions or symbolic links.
- Validate cleanup behavior before enabling automatic retention.

No existing acceptance evidence should be deleted until the retention mechanism has been validated.

### Development Tools - Feature: Temporary Build Artifact Retention

Status: Planned.

Objectives:

- Inventory generated compilation and investigation artifacts.
- Distinguish reproducible temporary outputs from recovery backups.
- Preserve accepted distribution evidence.
- Identify superseded temporary build candidates.
- Establish safe artifact ownership and retention rules.
- Provide preview and verification before deletion.

### RuntimeTestRunner - Feature: Reusable Isolated Gameplay Sessions

Status: Planned investigation.

Objectives:

- Reuse accepted runtime profiles for manual gameplay.
- Exclude automatic diagnostic shutdown when appropriate.
- Preserve the original game environment.
- Verify isolated save-data configuration.
- Reliably capture gameplay logs.
- Record manual acceptance results.
- Retain dedicated gameplay saves when required.
- Verify post-session integrity.
- Integrate gameplay artifacts with the retention policy.

The Angels manual gameplay session established the need for improved log collection.

---

## Phase 02 - Initial Collection Release

Status: Complete. Version 1.0.0 was released on 2026-12-22: [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3860695689), part of the [GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).

The order of new work across the collection is in the [central roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md#current-order-of-work).

Objectives were:

- Establish compatible release baselines.
- Complete release documentation.
- Verify dependency relationships.
- Establish publication and redistribution permissions.
- Prepare continuation Workshop metadata.
- Prepare collection installation instructions.
- Promote accepted staging branches through the release process.

---

## Phase 03 - Legacy Modernization and Quality Improvements

Status: Planned.

Potential work includes:

- Modernizing remaining legacy content structures.
- Improving maintainability of shared XML.
- Improving collection-wide content organization.
- Resolving demonstrated compatibility and usability issues.

### Planned Feature - GrimWorld Content Categorization

A collection-wide hierarchical categorization system is planned.

Potential apparel organization:

```text
Apparel
└── GrimWorld
    └── Astartes
        ├── Armor
        ├── Helmets
        ├── Backpacks
        ├── Shoulder Pads
        └── Attachments
```

Shared category ownership should be maintained in Core Imperialis.

Faction-specific categories and content assignments should remain in their corresponding content modules.

The future feature must investigate:

- Existing stockpile filter compatibility.
- Existing save compatibility.
- Shared and faction-specific category ownership.
- External mod compatibility.
- Weapon and ammunition categorization.
- Resource categorization.

This feature is outside the initial RimWorld 1.7 migration scope.

### Planned Framework Investigation - Grav Damage

Potential investigation areas:

- Pawn base mass versus actual pawn mass.
- Inventory stack-count handling.
- Definition base mass versus actual item mass.
- Equipment and apparel mass contribution.
- Inventory tracker null handling.
- Invalid threshold protection.
- Absorbed-hit behavior.
- Native damage-processing interaction.

These are potential improvements identified during implementation review.

They are not confirmed migration defects.

Existing representative Grav Damage gameplay passed.

Any intentional behavioral or balance changes require separate investigation and approval.

---

## Phase 04 - Genetics and Constructs Framework

Status: Planned; the first version is built together with the Necrons (Phase 05).

Collection-wide genetic systems go into a dedicated shared framework.

Any Angels integration must preserve existing Space Marine functionality and compatibility requirements.

---

## Phase 05 - Necrons, Built From Scratch

Status: Planned.

Build a new Necron faction from scratch, with its own faction core (Core-Necrodermis). The earlier plan to restore the original Undying Legions module was dropped on 2026-12-23, and none of its content is used. See the [Necron roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/NECRONS.md).

---

## Phase 06 - Advanced Genetic Systems

Status: Planned.

Future genetic improvements will be investigated after the shared genetics architecture has been established.

---

## Phase 07 - Optional Psychic Framework

Status: Planned.

Potential shared psychic functionality will be evaluated as an optional collection framework.

---

## Phase 08 - Quests and Deathwatch

Status: Planned.

Future faction-specific quests and Deathwatch content may be considered after the initial collection release.

No such expansion is included in the current Angels migration.

---

## Phase 09 - Future Expansions

Status: Planned.

Additional factions, equipment, gameplay systems, and content expansions will be considered after the earlier development phases.

---

## Acceptance Policy

A module is considered technically accepted for the current development phase when:

- The intended migration scope has been implemented.
- Required static validation has passed.
- Required runtime validation has passed.
- Relevant gameplay checks have been completed.
- Evidence limitations are documented.
- Deferred compatibility paths are explicitly documented.
- Historical and protected content remains preserved.

Development integration additionally requires:

- Accepted changes committed to the appropriate development branch.
- Accepted changes integrated into staging.
- Relevant reusable diagnostic changes integrated.
- Framework collection documentation synchronized.
- Final repository baselines verified.
- Stable release branches protected.

Acceptance of a development phase does not automatically establish complete external-mod compatibility, historical save compatibility, or permission to redistribute original content.
