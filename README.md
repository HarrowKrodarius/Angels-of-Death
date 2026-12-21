# GrimWorld 40,000 - Angels of Death [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## Unofficial Continuation

Maintained by **Harrow Krodarius**, based on the work of the **Original GrimWorld Team**.

Angels of Death is the Space Marine content module of the GrimWorld 40,000 collection for RimWorld.

This unofficial continuation focuses on restoring compatibility with modern RimWorld versions, maintaining original content, consolidating shared functionality, and establishing a sustainable development workflow for the GrimWorld collection.

This project is not an official continuation endorsed by the original development team or Games Workshop.

---

## Table of Contents

- [Development Status](#development-status)
- [Module Overview](#module-overview)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Compatibility](#compatibility)
- [Module Architecture](#module-architecture)
- [Repository Structure](#repository-structure)
- [RimWorld 1.7 Migration](#rimworld-17-migration)
- [Validation](#validation)
- [Development Workflow](#development-workflow)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributors and Credits](#contributors-and-credits)
- [Licensing and Distribution](#licensing-and-distribution)

---

## Development Status

| Property | Status |
| --- | --- |
| Active development target | RimWorld 1.7 |
| Historical content | RimWorld 1.5 and 1.6 preserved |
| Module type | Content-only module |
| Local C# compilation | Not required |
| Repository standardization | Complete |
| Static XML validation | Passed |
| Original runtime baseline | Passed |
| Standardized runtime acceptance | 119/119 passed |
| In-game diagnostic assertions | 93/93 passed |
| Manual gameplay acceptance | 23/23 passed |
| Environment integrity | Passed |
| Technical migration acceptance | Complete within documented scope |
| Development integration | Accepted migration integrated and published on staging |
| Public release | Pending collection release readiness |

The standardized Angels of Death module has successfully completed its RimWorld 1.7 technical migration validation using the maintained GrimWorld Framework and Core Imperialis distributions.

The accepted test profile excludes Combat Extended and Vehicle Framework.

Technical acceptance does not establish complete optional integration compatibility, historical save compatibility, or public distribution readiness.

---

## Module Overview

Angels of Death provides Space Marine themed content for the GrimWorld 40,000 collection.

The existing module includes:

- Space Marine factions and pawn kinds.
- Space Marine armor and helmets.
- Shoulder pads, backpacks, capes, and other apparel.
- Chapter-specific equipment and appearance variations.
- Melee and ranged weapons.
- Combat shields and storm shields.
- Research projects and fabrication requirements.
- Defensive structures and weapon emplacements.
- Scenarios and associated faction definitions.
- Conditional Vehicle Framework content.

The module relies on GrimWorld Framework for shared technical functionality and Core Imperialis for shared gameplay definitions and Imperial resources.

The RimWorld 1.7 migration does not introduce new factions, equipment, balance changes, or gameplay expansions.

Previously disabled content remains disabled.

---

## Dependencies

### Required Dependencies

| Dependency | Package ID |
| --- | --- |
| Harmony | `brrainz.harmony` |
| Vanilla Expanded Framework | `OskarPotocki.VanillaFactionsExpanded.Core` |
| GrimWorld Framework | `Grimworld.Framework` |
| Core Imperialis | `Grimworld.Core` |

Harmony is required through the shared GrimWorld Framework architecture.

Both GrimWorld Framework and Core Imperialis are mandatory dependencies of Angels of Death.

### Maintained GrimWorld Dependencies

- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)

Use compatible development or release versions of both modules.

Do not load the original and unofficial continuation versions of the same GrimWorld module simultaneously.

Package identifiers are intentionally preserved.

### Optional Integrations

The existing module retains conditional integration content and external compatibility references.

These include Combat Extended and Vehicle Framework.

The existing Save Our Ship 2 load-folder activation remains disabled.

The presence of integration content does not establish that the corresponding integration has passed RimWorld 1.7 validation.

External compatibility must be assessed separately using the appropriate dependency versions.

---

## Installation

### Development Installation

Install the maintained GrimWorld repositories inside the RimWorld `Mods` directory.

Example:

```text
RimWorld/
└── Mods/
    ├── GrimWorld-Framework/
    ├── Core-Imperialis/
    └── Angels-of-Death/
```

Use accepted staging branches or compatible development snapshots when testing the collection.

Angels of Death does not require a separate assembly compilation or distribution step.

### Recommended Load Order

The following represents the required relationship between the shared GrimWorld modules:

```text
Harmony
RimWorld and applicable official expansions
Vanilla Expanded Framework
GrimWorld Framework
Core Imperialis
Angels of Death
```

Optional dependencies must follow their own requirements and the applicable GrimWorld load-order metadata.

### Steam Workshop

The original Workshop publication identifier has been removed from the continuation repository.

A new Workshop release will only be prepared when the collection is ready for publication and the necessary distribution permissions have been established.

---

## Compatibility

### RimWorld 1.7

RimWorld 1.7 is the active development and validation target.

The original 1.7 content was identical to the existing 1.6 directory before migration work began.

The standardized module has passed:

- Static XML validation.
- Isolated automated runtime acceptance.
- Representative manual gameplay validation.
- Post-test environment integrity verification.

The accepted configuration includes Harmony, the official expansions used by the development profile, Vanilla Expanded Framework, GrimWorld Framework, Core Imperialis, and Angels of Death.

### RimWorld 1.6

The original 1.6 directory and historical dependency metadata are preserved.

The existing supported-version declaration is retained, but this continuation does not currently provide renewed RimWorld 1.6 runtime acceptance.

### RimWorld 1.5

Historical RimWorld 1.5 content is preserved.

RimWorld 1.5 is not an active development or validation target.

### Combat Extended

Angels of Death retains its existing conditional Combat Extended extensions.

The inspected Combat Extended class references are guarded by `MayRequire` attributes.

Both the original and standardized non-Combat Extended runtime profiles passed successfully.

Full Combat Extended gameplay compatibility for Angels of Death remains unvalidated.

### Vehicle Framework

Vehicle content is loaded conditionally when the required Vehicle Framework package is active.

The existing vehicle content and load-folder configuration are preserved.

The standardized runtime acceptance confirmed that representative vehicle-specific definitions remain absent when Vehicle Framework is inactive.

Vehicle Framework startup and gameplay acceptance with the integration enabled remain separate validation requirements.

### Existing Saves

Package identifiers and existing content definition identifiers are preserved wherever possible.

Historical save compatibility is not guaranteed.

Use backups when testing the continuation with existing colonies.

No original colony was loaded during the accepted manual gameplay session.

---

## Module Architecture

The GrimWorld collection follows a shared dependency architecture.

```text
GrimWorld Framework
        |
        v
Core Imperialis
        |
        v
Angels of Death
```

Angels of Death explicitly depends on both foundational modules.

### GrimWorld Framework Responsibilities

Shared technical systems include:

- Shield apparel visibility.
- Apparel graphics and armor coloring.
- ItemPainter integration.
- Equipment restrictions.
- Parry shield functionality.
- Grav Damage functionality.
- Shared research and prerequisite functionality.
- Shared crafting restrictions.
- Other reusable GrimWorld runtime systems.

### Core Imperialis Responsibilities

Shared content includes:

- Imperial resources.
- Shared gameplay definitions.
- Shared equipment categories and inheritance definitions.
- Shared sounds and audio resources.
- Shared research and fabrication content.

### Angels of Death Responsibilities

Angels of Death owns its faction-specific content, including Space Marine equipment, factions, pawn kinds, structures, research, and optional vehicle definitions.

It consumes shared functionality rather than maintaining redundant copies of the foundational systems.

### ShieldApparel Ownership

The historical Angels of Death repository contained a standalone ShieldApparel source project targeting .NET Framework 4.8 and RimWorld 1.4 references.

No corresponding runtime assembly was present in the active Angels of Death distribution.

The legacy implementation has been superseded by the maintained ShieldApparel functionality in GrimWorld Framework.

The obsolete source project and its generated development artifacts have therefore been retired from the active repository.

The original implementation remains available through repository history.

The maintained Framework distribution contains:

```text
1.7/Assemblies/ShieldApparelFix.dll
```

Its managed assembly name is:

```text
ShieldApparel
```

The standardized Angels runtime acceptance verified:

- Exactly one loaded ShieldApparel assembly.
- Expected draft-state Harmony registrations.
- Expected apparel graphic visibility registration.
- Absence of the retired ShieldApparel TickRare registrations.
- Coexistence with the GW4KArmor apparel graphics postfix.

Representative manual gameplay testing confirmed correct shield visibility during drafting and undrafting.

### Apparel Graphics and ItemPainter

The maintained Framework implementations of GW4KArmor and ColorPicker are used by Angels.

Automated acceptance verified the expected assemblies and relevant Harmony registrations.

Manual gameplay testing confirmed:

- Space Marine armor rendering.
- Helmet rendering.
- Backpack rendering.
- Shoulder pad rendering.
- Multi-apparel recoloring.
- Chapter palette application.
- Shield visibility and equipment restrictions.

No changes to the accepted Framework painter implementation were required.

### Grav Damage Ownership

GrimWorld Framework provides the maintained assembly:

```text
1.7/Assemblies/GravDamege.dll
```

The historical spelling of the assembly and namespace is intentionally retained.

Angels consumes the following extension:

```text
GravDamege.ModExtension_MassToDamage
```

The existing extension fields are:

| Field | Type |
| --- | --- |
| `weightThreshold` | `float` |
| `damagePerBonus` | `float` |
| `showBonusDamageText` | `bool` |

The existing Angels configuration is preserved:

| Weapon | Weight threshold | Damage per bonus |
| --- | ---: | ---: |
| Graviton cannon | 1.5 | 1 |
| Graviton rifle | 2 | 1 |
| Graviton pistol | 3 | 1 |

The existing implementation calculates additional damage using the target pawn's definition base mass and the sum of inventory item definition base masses.

Representative manual gameplay validation confirmed the expected mass-based bonus behavior.

Potential modernization improvements have been identified but are outside the current migration scope.

No Grav Damage gameplay values or Framework assemblies were modified.

### Shared Sound Ownership

Core Imperialis owns the following shared Volkite SoundDefs:

- `GW_SS_VokiteLight`
- `GW_SS_VokiteMedium`
- `GW_SS_VokiteHeavy`

The original identifier spelling is intentionally preserved.

The duplicate Angels definitions have been removed after confirming equivalent playback settings and shared audio folder paths.

Core also owns the corresponding shared audio assets.

Angels-specific SoundDefs remain in Angels of Death, even when they reference audio assets supplied by Core.

The shared Volkite SoundDefs passed automated availability checks.

The inspected Angels base definitions contain no direct active Volkite sound consumers.

Historical commented-out Volkite weapons remain disabled.

Actual Volkite weapon gameplay should be validated when testing a module that contains an active consumer.

---

## Repository Structure

```text
Angels-of-Death/
├── 1.5/
│   └── Historical RimWorld 1.5 content
├── 1.6/
│   └── Historical RimWorld 1.6 content
├── 1.7/
│   ├── Defs/          # by definition type, e.g. ThingDefs_Weapons/Ranged
│   ├── Dormant/       # retained, not loaded (Deathwatch quest, Save Our Ship 2 patch)
│   ├── Mods/
│   │   ├── CombatExtended/
│   │   └── Vehicles/
│   └── Patches/
├── About/
│   └── Module metadata and artwork
├── Common/
│   ├── Dormant/       # earlier emplacement art, not loaded
│   ├── Mods/
│   │   └── Vehicles/  # vehicle textures and sounds
│   └── Textures/      # shared module textures
├── WeaponTweakData/
├── .gitattributes
├── .gitignore
├── LoadFolders.xml
├── BUILDING.md
├── LICENSE
├── NOTICE.md
├── README.md
└── ROADMAP.md
```

Angels of Death does not maintain a local C# source project or runtime assembly distribution.

### Load Folder Precedence

RimWorld 1.7 loads, in this order:

```text
/
Common
1.7
Common/Mods/Vehicles (Vehicle Framework)
1.7/Mods/Vehicles (Vehicle Framework)
1.7/Mods/CombatExtended (Combat Extended)
```

This is the collection standard order (GW-052). Angels of Death previously loaded `Common` after `1.7`, so five older turret emplacement textures in Common overrode the newer art. The newer emplacement art now lives in `Common/Textures`; the earlier art is kept unloaded in `Common/Dormant/OldEmplacementArt`. No texture path exists in more than one loaded folder.

---

## RimWorld 1.7 Migration

### Repository Standardization

The following changes have been implemented:

- Established development and staging branches.
- Retired the obsolete ShieldApparel project.
- Removed tracked generated source artifacts.
- Removed nine active XML backup files.
- Removed the original Workshop publication identifier.
- Standardized Git exclusions and attributes.
- Standardized the capitalization of `LoadFolders.xml`.
- Preserved the original load-folder contents.
- Updated continuation metadata.
- Preserved original contributor attribution.
- Established reusable runtime diagnostics.
- Recorded automated and manual acceptance evidence.

### XML and Audio Compatibility

The following changes have been implemented:

- Removed three duplicate Volkite SoundDefs.
- Preserved the corresponding definitions in Core Imperialis.
- Verified that Core owns the required Volkite audio assets.
- Corrected six legacy AudioGrain_Folder fields.
- Preserved all AudioGrain_Clip fields.
- Preserved all audio paths and playback settings.
- Preserved existing weapon references.
- Preserved disabled Volkite content.

The corrected folder field uses:

```xml
<clipFolderPath>Weapons/Boltgun</clipFolderPath>
```

The six corrected definitions are:

- `HP_Executor_Bolt_Gun_Sound`
- `HP_Incinerator_Gun_Sound`
- `GW_SM_Flamer_Sound`
- `GW_SM_Grav_Sound`
- `GW_SM_Lascannon`
- `GW_SM_LascannonB`

No audio recordings were modified.

### Active Sound Consumers

The following counts represent direct, uncommented `soundCast` references in the inspected Angels 1.7 base definition directory.

| SoundDef | Direct consumers | Acceptance |
| --- | ---: | --- |
| `HP_Executor_Bolt_Gun_Sound` | 1 | Representative playback passed |
| `HP_Incinerator_Gun_Sound` | 1 | Representative playback passed |
| `GW_SM_Flamer_Sound` | 3 | Representative playback passed |
| `GW_SM_Grav_Sound` | 3 | Representative playback passed |
| `GW_SM_Lascannon` | 1 | Representative playback passed |
| `GW_SM_LascannonB` | 0 | Definition availability passed |
| `GW_SS_VokiteLight` | 0 | Definition availability passed |
| `GW_SS_VokiteMedium` | 0 | Definition availability passed |
| `GW_SS_VokiteHeavy` | 0 | Definition availability passed |

These counts do not represent every possible inherited or external reference across the complete collection.

Unused definitions and disabled weapons were not artificially activated for gameplay testing.

---

## Validation

### Static XML Validation

The original and standardized content have been inspected using the GrimWorld development audit utilities.

| Validation | Original | Standardized |
| --- | ---: | ---: |
| XML documents | 76 | 76 |
| Invalid XML documents | 0 | 0 |
| Concrete definitions | 504 | 501 |
| Named inheritance nodes | 60 | 60 |
| Internal duplicate definitions | 0 | 0 |
| Internal duplicate inheritance names | 0 | 0 |
| Duplicate Angels Volkite SoundDefs | 3 | 0 |
| Legacy audio folder fields in reviewed sound definitions | 9 | 0 |

Static audits do not execute RimWorld XML patch operations or establish complete gameplay compatibility.

### Original Runtime Baseline

The unmodified Angels of Death module was tested with the accepted Framework and Core Imperialis distributions.

| Validation | Result |
| --- | --- |
| Runtime checks | 44 of 44 passed |
| In-game assertions | 17 of 17 passed |
| Active modules | 12 |
| Detected error markers | 0 |
| Process exit code | 0 |
| Forced termination | Not required |
| Original configuration | Unchanged |
| Original saves | Unchanged |
| Protected module directories | Unchanged |

Acceptance run ID:

`f0818deb4b5a4b139f0344700a723316`

The baseline used the existing Core Imperialis diagnostic specification.

Combat Extended and Vehicle Framework were not active.

This establishes original startup compatibility and foundational integration.

### Standardized Runtime Acceptance

The standardized module passed its dedicated Angels runtime specification.

| Validation | Result |
| --- | --- |
| Total runtime checks | 119 of 119 passed |
| In-game diagnostic assertions | 93 of 93 passed |
| Assembly assertions | 7 of 7 passed |
| Definition assertions | 76 of 76 passed |
| Harmony assertions | 8 of 8 passed |
| Conditional negative definition assertions | 3 of 3 passed |
| Active modules | 12 |
| Expected module locations | 3 of 3 verified |
| Protected module directories | 8 of 8 unchanged |
| Detected error markers | 0 |
| Process exit code | 0 |
| Forced termination | Not required |
| Original configuration | Unchanged |
| Original saves | Unchanged |
| Diagnostic installation | Unchanged |
| Migration candidate | Unchanged |

The conditional negative assertions are included in the 76 definition assertions.

The 93 in-game assertions include the 91 specification assertions and two foundational initialization and module-list assertions.

Acceptance run ID:

`10ba5dc491404116acce2bb3947610e0`

Reusable runtime configuration:

```text
Profile: framework-core-angels
Check: angels-of-death
```

The correct native SoundDef type used by the diagnostics is:

```text
Verse.SoundDef
```

### Validated Shared Assemblies

| Managed assembly | Result |
| --- | --- |
| Core_Imperialis | Loaded exactly once |
| Mine-Extensions | Loaded exactly once |
| GrimWorld_Framework | Loaded exactly once |
| ShieldApparel | Loaded exactly once |
| GW4KArmor | Loaded exactly once |
| ColorPicker | Loaded exactly once |
| GravDamege | Loaded exactly once |

### Manual Gameplay Acceptance

A dedicated isolated gameplay session was prepared using the accepted runtime configuration.

The automated diagnostic module was removed from the copied configuration, leaving eleven active gameplay modules.

A disposable test colony was generated.

The tester reported the following results:

| ID | Gameplay check | Result |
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

Summary:

- Passed: 23.
- Failed: 0.
- Deferred within the scheduled matrix: 0.
- Pending within the scheduled matrix: 0.

The gameplay results are tester-reported.

### Gameplay Evidence Limitations

The manual gameplay session did not produce a retained gameplay log at the expected location.

No alternative manual gameplay log was located during the subsequent investigation.

No dedicated gameplay save was retained.

Consequently:

- Manual gameplay observations are recorded as tester-reported evidence.
- Manual gameplay log error classification is unavailable.
- The automated runtime log evidence remains available and passed with zero detected error markers.
- Save serialization and existing-colony compatibility were not established by the manual session.

The missing manual gameplay log is recorded as an evidence collection limitation rather than a demonstrated module defect.

### Content Preservation

The migration preserves:

- All 470 historical version files.
- All 4,458 Common asset files.
- All 25 WeaponTweakData files.
- All 242 remaining active files outside the modified sound definition file.

The active 1.7 directory contains 243 files after removing nine obsolete XML backups.

Post-gameplay verification confirmed:

- All 187 original configuration and save files remained unchanged.
- The complete migration candidate remained unchanged.
- The accepted Framework distribution remained unchanged.
- The accepted Core Imperialis distribution remained unchanged.
- Previous automated acceptance evidence remained unchanged.
- Manual gameplay evidence checksums were verified.

### Accepted Foundational Baselines

| Repository | Tested baseline |
| --- | --- |
| GrimWorld Framework | `4aaeb29` |
| Core Imperialis | `ecf6ac7` |
| RuntimeTestRunner | `55e955e`, with the Angels profile and check specification |

The RuntimeTestRunner baseline identifies the existing runner implementation used with the newly prepared Angels diagnostic files.

Later documentation-only commits do not invalidate the accepted binary distributions.

### Final Migration Acceptance

Technical acceptance is complete within the documented RimWorld 1.7 migration scope.

No blocking compatibility defect was identified in the accepted profile.

No Framework or Core Imperialis runtime changes were required during the Angels migration.

Optional integrations and historical compatibility remain separate acceptance requirements.

---

## Development Workflow

The GrimWorld collection uses a four-stage development workflow.

1. Investigation.
2. Implementation.
3. Build and validation.
4. Commit and integration.

For content-only modules, the third stage focuses on XML, assets, runtime loading, and gameplay behavior instead of local C# compilation.

Development tasks use the following naming convention:

```text
Module - Type: Task - Step 01: Action
```

Each distinct task has its own step counter.

Historical migration checkpoints remain part of the repository history but are not used for new task numbering.

### Branches

| Branch | Purpose |
| --- | --- |
| `main` | Protected stable baseline |
| `staging` | Accepted development integration |
| `feature/rimworld-1.7-migration` | Migration development |

Changes are integrated into staging only after the relevant acceptance requirements have been met.

Stable main promotion is a separate release decision.

### Collection Documentation Synchronization

GrimWorld Framework serves as the central documentation hub for the collection.

Whenever a module is updated, the applicable Framework documentation must be reviewed and synchronized.

Relevant information includes:

- Module acceptance status.
- Accepted repository baselines.
- Shared functionality and definition ownership.
- Consumer compatibility evidence.
- Deferred limitations.
- Collection-wide development progress.

Documentation-only changes do not require recompiling or retesting unchanged Framework runtime assemblies.

See [BUILDING.md](BUILDING.md) for development and validation instructions.

---

## Known Limitations

The following areas remain outside the completed acceptance scope:

- Combat Extended integration.
- Vehicle Framework integration with vehicles enabled.
- Other optional external integrations.
- Historical RimWorld 1.5 and 1.6 runtime compatibility.
- Existing colony save compatibility.
- Dedicated gameplay save serialization validation.
- Manual gameplay log classification.
- Playback validation for unused SoundDefs.
- Gameplay validation for disabled Volkite weapons.

### Future Framework Investigation

The existing Grav Damage implementation contains legacy behavior that may warrant a dedicated modernization task.

Potential investigation areas include inventory stack counts, actual item mass, equipment mass, defensive null handling, threshold validation, and native damage-processing interaction.

These observations are not confirmed gameplay regressions.

Representative Grav Damage gameplay passed during the Angels acceptance session.

The existing Framework painter implementation is retained without speculative refactoring.

Known limitations are not treated as confirmed defects unless supported by reproducible evidence.

---

## Roadmap

The current priority is restoring the existing GrimWorld modules under RimWorld 1.7.

New features, large-scale content reorganizations, and gameplay expansions are deferred until the initial collection restoration and release preparation are complete.

The collection development workflow also includes improved runtime artifact retention and reusable isolated gameplay testing.

See [ROADMAP.md](ROADMAP.md) for the module roadmap and collection development phases.

---

## Contributors and Credits

### Unofficial Continuation

- Harrow Krodarius

### Original GrimWorld Contributors

The original Angels of Death metadata credits the following contributors:

- Clashgore
- Odzmang
- BlackMarket420
- Tittymcswaggy
- Alite
- Abomination
- Epsilon
- Maxim
- Samael
- Con
- Eridanus
- atxmatt2510

These names are retained from the original module metadata.

Additional contributors and individual contributions remain documented through the original repository history.

Original repository:

https://github.com/GrimWorld-40-000/Angels-of-Death

The continuation does not claim ownership of original third-party code, artwork, audio, or intellectual property.

---

## Licensing and Distribution

The Original GrimWorld Team publishes its modules under Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms. Continuation adaptations of that material use the same license to the extent that the maintainer holds the necessary rights.

This does not establish blanket permission for third-party assets, historical assemblies or underlying intellectual property. Original copyright and ownership remain with the applicable rights holders.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

---

GrimWorld 40,000 - Angels of Death [Unofficial Continuation]

Maintained by Harrow Krodarius, based on the work of the Original GrimWorld Team.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.
