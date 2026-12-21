# Building and Developing Angels of Death

## Overview

Angels of Death is a content-only module of the GrimWorld 40,000 unofficial continuation.

Unlike GrimWorld Framework and Core Imperialis, it does not require a local C# compilation or assembly distribution process.

Its development workflow consists of:

1. XML and asset investigation.
2. Content implementation.
3. Static validation.
4. Isolated runtime testing.
5. Targeted gameplay testing.
6. Git integration.
7. Collection documentation synchronization.

---

## Development Requirements

### Required

- RimWorld 1.7.
- Git.
- A compatible XML editor.
- Harmony.
- Vanilla Expanded Framework.
- Maintained GrimWorld Framework.
- Maintained Core Imperialis.

### Recommended Development Tools

- Visual Studio Code or another XML-capable editor.
- Git Bash.
- PowerShell.
- GrimWorld XmlAudit.
- GrimWorld CrossModuleXmlAudit.
- RimWorld RuntimeTestRunner.
- ILSpy when investigating shared assembly behavior.

The .NET SDK may be required to execute or maintain the external development utilities.

It is not required to compile Angels of Death itself.

---

## Repository Layout

The local development repositories should be located inside the RimWorld `Mods` directory.

Example:

```text
RimWorld/
└── Mods/
    ├── GrimWorld-Framework/
    ├── Core-Imperialis/
    └── Angels-of-Death/
```

Development utilities are maintained separately from the module repositories.

Example:

```text
grimworld-dev-tools/
├── XmlAudit/
├── CrossModuleXmlAudit/
├── ManagedReferenceAudit/
└── RuntimeTestRunner/
```

Development logs, temporary files, backups, and generated diagnostic evidence should remain outside the distributable module.

---

## Shared Dependencies

Angels of Death requires both foundational GrimWorld modules.

| Module | Responsibility |
| --- | --- |
| GrimWorld Framework | Shared runtime systems |
| Core Imperialis | Shared definitions and resources |
| Angels of Death | Space Marine content |

Do not copy Framework or Core assemblies into Angels of Death.

Do not bundle Harmony, Vanilla Expanded Framework, or other external dependency assemblies.

If a shared runtime defect is discovered, investigate the owning foundational module as a separate development task.

---

## Compilation

No compilation is required for Angels of Death.

There is intentionally no local:

- C# project.
- Solution file.
- Assembly build script.
- Runtime assembly distribution.

The historical ShieldApparel project has been retired because its functionality is maintained by GrimWorld Framework.

The historical implementation remains recoverable through Git history.

Framework and Core have their own documented build systems.

Only rebuild those modules when a relevant source change requires it.

Documentation-only changes do not require rebuilding runtime assemblies.

---

## Development Branches

| Branch | Purpose |
| --- | --- |
| `main` | Protected stable baseline |
| `staging` | Accepted development integration |
| `feature/rimworld-1.7-migration` | Migration development |

Before beginning a new task:

```bash
git status --short --branch
git log -1 --oneline
git branch -vv
```

Verify the intended branch and preserve unrelated working-tree changes.

Do not use destructive cleanup commands to remove unreviewed content.

---

## Active and Historical Content

### Active Development

Modify active RimWorld 1.7 definitions and relevant shared assets only when required by the current task.

### Historical Content

Preserve the following directories:

```text
1.5/
1.6/
```

Historical content must not be rewritten as a side effect of the RimWorld 1.7 migration.

### Common Assets

The Common directory contains shared Angels of Death textures.

Changes to existing shared assets require explicit justification and validation.

### WeaponTweakData

The existing WeaponTweakData directory is retained at the repository root.

Its external ownership and loading behavior must be investigated before reorganizing or removing its contents.

---

## Load Folder Configuration

The active folder configuration is maintained in:

```text
LoadFolders.xml
```

For RimWorld 1.7 (collection standard order, GW-052):

```text
/
Common
1.7
Common/Mods/Vehicles (Vehicle Framework)
1.7/Mods/Vehicles (Vehicle Framework)
1.7/Mods/CombatExtended (Combat Extended)
```

No texture path exists in more than one loaded folder. The earlier turret emplacement art is kept unloaded in `Common/Dormant/OldEmplacementArt`.

The Save Our Ship 2 patch is kept unloaded in `1.7/Dormant/SaveOurShip` until it is reviewed against Odyssey.

The 1.6 load configuration is historical and unchanged.

---

## XML Development Standards

When modifying XML:

- Preserve existing definition identifiers.
- Preserve intended gameplay values.
- Preserve existing inheritance relationships.
- Preserve meaningful comments.
- Preserve conditional dependency attributes.
- Use the correct RimWorld 1.7 field names.
- Avoid global replacements across unrelated XML classes.
- Avoid unrelated formatting changes.
- Keep faction-specific content in Angels.
- Keep shared technical functionality in Framework.
- Keep shared Imperial content in Core.

### Shared Definition Changes

Before removing a duplicate definition:

1. Identify all modules defining the identifier.
2. Compare the complete relevant definitions.
3. Compare associated asset paths and asset files.
4. Confirm the intended shared owner.
5. Preserve any intentional faction-specific differences.
6. Verify all consuming references remain valid.
7. Validate the resulting runtime behavior.

Shared asset ownership alone does not require shared definition ownership.

### Audio Definitions

AudioGrain_Folder uses:

```xml
<li Class="AudioGrain_Folder">
    <clipFolderPath>Weapons/Boltgun</clipFolderPath>
</li>
```

AudioGrain_Clip uses its own clip path field.

Do not replace every occurrence of `clipPath` globally.

The existing audio folder paths and playback settings must be preserved unless an intentional gameplay change has been approved.

### Active XML Consumer Investigation

Use parsed XML when identifying active definition consumers.

Plain-text searches can identify references inside comments and disabled definitions.

During the Angels migration, a plain-text search incorrectly identified a commented-out Volkite weapon as an active sound consumer.

The subsequent XML-aware investigation confirmed that the inspected base definitions contain no direct active Volkite sound consumers.

Do not re-enable disabled content merely to provide a gameplay test.

### Native Diagnostic Types

Runtime diagnostics must use the actual managed definition type names.

The verified native SoundDef type for the accepted RimWorld 1.7 environment is:

```text
Verse.SoundDef
```

Do not infer the namespace from XML element names.

Inspect the installed native assemblies when a managed type name is uncertain.

---

## Static XML Validation

### Environment

The following examples use Git Bash and assume:

```bash
GW_MODS_DIR="/f/SteamLibrary/steamapps/common/RimWorld/Mods"
GW_TOOLS_DIR="$HOME/grimworld-dev-tools"
```

Adjust these paths for the local development environment.

### XmlAudit

Run the existing XML audit utility:

```bash
dotnet run --project "$GW_TOOLS_DIR/XmlAudit" -- \
    "$(cygpath -w "$GW_MODS_DIR/Angels-of-Death")"
```

The utility inventories:

- XML document validity.
- Concrete definitions.
- Named inheritance nodes.
- Potential duplicate definitions.
- Potential duplicate inheritance names.
- XML class references.
- Conditional package requirements.

### Accepted XML Baseline

| Validation | Result |
| --- | ---: |
| XML documents | 76 |
| Invalid XML documents | 0 |
| Concrete definitions | 501 |
| Named inheritance nodes | 60 |
| Potential duplicate definitions | 0 |
| Potential duplicate inheritance names | 0 |

### CrossModuleXmlAudit

Run the collection-wide ownership audit:

```bash
dotnet run --project "$GW_TOOLS_DIR/CrossModuleXmlAudit" -- \
    "$(cygpath -w "$GW_MODS_DIR")"
```

The audit identifies potential cross-module collisions.

Its output requires manual review.

Static scanners do not fully evaluate:

- Runtime XML patch operations.
- All conditional content combinations.
- Native definition type aliases.
- Actual runtime class behavior.
- Asset resolution and rendering.

A successful static audit is necessary evidence but is not a replacement for runtime validation.

---

## Runtime Validation

### RuntimeTestRunner

The maintained RuntimeTestRunner repository is:

https://github.com/HarrowKrodarius/RimWorld-RuntimeTestRunner

The runner provides isolated runtime testing without intentionally modifying the user's normal RimWorld configuration or saves.

The local development installation is maintained separately from Angels of Death.

Example:

```bash
cd "$GW_TOOLS_DIR/RuntimeTestRunner"

bash run.sh --list
```

Use a compatible runner revision containing the accepted Angels diagnostic profile and specification.

### Required Test Environment

The accepted Angels runtime environment includes:

- Harmony.
- RimWorld.
- Royalty.
- Ideology.
- Biotech.
- Anomaly.
- Odyssey.
- Vanilla Expanded Framework.
- GrimWorld Framework.
- Core Imperialis.
- Angels of Death.
- Development-only runtime diagnostics.

Optional integrations should be tested separately.

### Angels Runtime Profile

The reusable profile is:

```text
Profiles/framework-core-angels.txt
```

Its configured modules are:

```text
brrainz.harmony
ludeon.rimworld
ludeon.rimworld.royalty
ludeon.rimworld.ideology
ludeon.rimworld.biotech
ludeon.rimworld.anomaly
ludeon.rimworld.odyssey
oskarpotocki.vanillafactionsexpanded.core
grimworld.framework
grimworld.core
happypurging.ageofdarkness
```

RuntimeTestRunner adds its development-only diagnostic module to the isolated automated profile.

### Angels Diagnostic Specification

The reusable check specification is:

```text
Checks/angels-of-death.json
```

It contains:

| Assertion type | Count |
| --- | ---: |
| Assembly assertions | 7 |
| Definition assertions | 76 |
| Harmony assertions | 8 |
| Total specification assertions | 91 |

The definition assertions include three negative checks for inactive vehicle-specific content.

The runner adds foundational initialization and active-module assertions, bringing the accepted in-game assertion count to 93.

### Original Baseline

The original runtime baseline used:

```bash
bash run.sh \
    --profile framework-core-angels \
    --check core-imperialis \
    --timeout 600
```

The original temporary profile was available during that test and was removed after restoring the local configuration.

Result:

- 44 of 44 automated checks passed.
- 17 of 17 in-game assertions passed.
- Zero detected error markers.
- All protected directories remained unchanged.

Run ID:

`f0818deb4b5a4b139f0344700a723316`

### Protected Environment

Runtime testing must protect:

- Original RimWorld configuration.
- Original saves.
- Framework distribution.
- Core distribution.
- Angels active content.
- Angels Common assets.
- Angels historical content.
- Angels metadata.
- Angels WeaponTweakData.
- Runtime diagnostic installation.

The runner's local configuration must match the installed repository layout.

Do not require the retired Angels Source directory in future protection configurations.

Angels-specific expected module locations must be applied only to profiles where Angels is intended to be active.

### Angels Protection Configuration

The accepted automated test used eight protected module directories.

The existing Framework and Core distribution protections were retained.

The following Angels directory entries were temporarily added:

| Protection ID | Relative path |
| --- | --- |
| `angels-active` | `Mods/Angels-of-Death/1.7` |
| `angels-common` | `Mods/Angels-of-Death/Common` |
| `angels-historical-15` | `Mods/Angels-of-Death/1.5` |
| `angels-historical-16` | `Mods/Angels-of-Death/1.6` |
| `angels-about` | `Mods/Angels-of-Death/About` |
| `angels-weapon-data` | `Mods/Angels-of-Death/WeaponTweakData` |

The Angels expected module location was:

```text
Package ID: happypurging.ageofdarkness
Relative path: Mods/Angels-of-Death
```

Before modifying local settings:

1. Verify the existing configuration.
2. Preserve an exact backup.
3. Add only the required profile-specific protection entries.
4. Verify all configured paths.
5. Restore the original settings after testing, including failure paths.

The local settings file is not part of the Angels distribution.

### Automated Runtime Acceptance

After configuring the required protections and expected module locations, execute:

```bash
cd "$GW_TOOLS_DIR/RuntimeTestRunner"

bash run.sh \
    --profile framework-core-angels \
    --check angels-of-death \
    --timeout 600
```

The runtime acceptance verifies:

- Native initialization.
- Expected active modules and load order.
- Expected module locations.
- Required foundational assemblies.
- Representative Angels definitions.
- Shared definition availability.
- All eleven Angels research definitions.
- Representative inactive vehicle content exclusion.
- Expected shield and apparel Harmony registrations.
- Runtime error markers.
- Clean process termination.
- Original environment integrity.

### Accepted Standardized Runtime Baseline

| Validation | Result |
| --- | --- |
| Runtime checks | 119/119 |
| In-game assertions | 93/93 |
| Active modules | 12 |
| Shared assemblies | 7/7 |
| Definition assertions | 76/76 |
| Harmony assertions | 8/8 |
| Detected error markers | 0 |
| Process exit code | 0 |
| Protected module directories | 8/8 unchanged |

Run ID:

`10ba5dc491404116acce2bb3947610e0`

### Assembly Identity Considerations

The Framework shield distribution file is:

```text
ShieldApparelFix.dll
```

The managed assembly name is:

```text
ShieldApparel
```

Diagnostics must use managed assembly identity rather than assuming it matches the distribution filename.

The accepted Angels specification does not pin the historical ShieldApparel SHA256 hash.

Distribution integrity is verified separately.

This allows reuse of the consumer diagnostics after future accepted Framework changes.

---

## Targeted Gameplay Validation

Automated startup acceptance does not prove complete gameplay functionality.

Representative consumer-level gameplay must be tested separately when required by the development task.

### Isolated Gameplay Sessions

At the time of Angels acceptance, RuntimeTestRunner does not provide a reusable persistent interactive gameplay mode.

A dedicated manual gameplay session was prepared using a copy of the accepted automated configuration.

The procedure was:

1. Verify RimWorld is closed.
2. Verify accepted development baselines.
3. Create a dedicated isolated save-data directory.
4. Preserve original configuration and save checksums.
5. Preserve the migration candidate and shared distribution checksums.
6. Copy the accepted isolated ModsConfig.xml.
7. Remove only the automated RuntimeDiagnostics module.
8. Verify the remaining eleven gameplay modules and load order.
9. Launch RimWorld using the isolated save-data directory.
10. Generate a disposable test colony.
11. Execute the targeted gameplay matrix.
12. Close RimWorld normally.
13. Verify all original environment and candidate checksums.
14. Preserve tester-reported results and available logs.

The isolated gameplay profile must not load the automated diagnostic module because that module performs automatic shutdown.

Do not load original colonies during an isolated acceptance session.

### Gameplay Log Collection Limitation

The Angels manual session attempted to use a dedicated gameplay log destination.

No gameplay log was captured at the expected location, and no alternative manual gameplay log was located.

Therefore, the manual launch procedure must not be treated as a verified log-capture implementation.

Future reusable isolated gameplay functionality must establish reliable log collection before relying on manual runtime log classification.

The automated runtime acceptance logs remain available.

### Representative Test Equipment

| Equipment | Definition identifier |
| --- | --- |
| Tacticus armor | `GW_SM_TacticusArmor` |
| Tacticus helmet | `GW_SM_TacticusHelmet_Laurels` |
| Tacticus backpack | `GW_SM_TacticusBackpack` |
| Tacticus shoulder pads | `GW_SM_TacticusShoulderPads_TypeA` |
| Combat shield | `GW_SM_CombatShieldB` |
| Storm shield | `GW_SM_StormShieldB` |
| Primaris shield | `GW_SM_PrimarisShield` |
| Executor bolt rifle | `GW_AOD_Executor_Bolt_Rifle` |
| Plasma incinerator | `GW_AOD_Plasma_Incinerator` |
| Heavy flamer | `GW_AOD_Gun_HeavyFlamer` |
| Graviton rifle | `GW_SM_Gun_GravRifle` |
| Chainsword | `GW_AOD_Chainsword` |
| Heavy Bolter turret | `GW_SM_Building_HeavyBolter` |
| Lascannon turret | `GW_SM_Building_Lascannon` |
| Armor workbench | `GW_SM_ArmorBench` |
| Weapon workbench | `HP_ImperialFabricationBench` |
| Astartes pawn kind | `GW_SM_AR_RangedTier3` |

These identifiers were verified during definition inventory and automated runtime acceptance.

### Gameplay Acceptance Areas

Relevant gameplay checks include:

- Main menu and new colony initialization.
- Space Marine apparel rendering.
- Armor coloring and ItemPainter behavior.
- Chapter palettes.
- Shield visibility during drafting and undrafting.
- Equipment restrictions.
- Representative weapon behavior.
- Actual audio playback.
- Grav Damage behavior.
- Research and fabrication integration.
- Faction and pawn generation.
- Turret graphics and firing behavior.

The completed Angels gameplay matrix contains 23 tester-reported checks.

All 23 passed.

The complete matrix is documented in README.md and ROADMAP.md.

### Grav Damage Investigation

The shared implementation is provided by:

```text
GravDamege.dll
```

Relevant types include:

```text
GravDamege.ModExtension_MassToDamage
GravDamege.Pawn_PreApplyDamage_GravDamage
GravDamege.StarPatch
```

When investigating the current implementation, use ILSpy against the maintained Framework assembly.

Example:

```bash
ilspycmd -t GravDamege.ModExtension_MassToDamage \
    "$(cygpath -w "$GW_MODS_DIR/GrimWorld-Framework/1.7/Assemblies/GravDamege.dll")"
```

The existing implementation calculates the bonus as:

```text
(target definition base mass + counted inventory base masses)
    / weightThreshold
    * damagePerBonus
```

Preserve existing configuration values unless a separate gameplay change is approved.

Potential legacy implementation improvements belong to Framework.

Do not treat decompiler reference warnings alone as proof of broken runtime behavior.

### Gameplay Acceptance Boundaries

The accepted manual gameplay session excludes:

- Combat Extended.
- Vehicle Framework.
- Historical RimWorld versions.
- Existing colony save compatibility.
- Disabled Volkite weapon gameplay.

No dedicated gameplay save was retained.

Manual gameplay observations are tester-reported.

Reuse accepted shared-system validation where appropriate.

Do not repeat unrelated foundational tests without a relevant change or demonstrated regression.

Any discovered shared-system defect should be assigned to the owning module.

---

## Integrity Verification

Before modifying content, preserve the relevant original checksums outside the repository.

Example:

```bash
mkdir -p "$GW_TOOLS_DIR/IntegrityEvidence"

cd "$GW_MODS_DIR/Angels-of-Death"

find 1.5 1.6 -type f -print0 |
    sort -z |
    xargs -0 sha256sum \
    > "$GW_TOOLS_DIR/IntegrityEvidence/angels-historical.sha256"
```

Verify existing manifests with:

```bash
cd "$GW_MODS_DIR/Angels-of-Death"

sha256sum --quiet -c \
    "$GW_TOOLS_DIR/IntegrityEvidence/angels-historical.sha256"
```

Store manifests outside the distributable repository.

The Angels migration maintains separate evidence for:

- Historical content.
- Common assets.
- Active content.
- WeaponTweakData.
- Original metadata.
- Legacy source.
- Original runtime acceptance.
- Standardized runtime acceptance.
- Manual gameplay acceptance.
- Original configuration and save integrity.
- Shared distribution integrity.

### Accepted Content Inventory

| Content group | Preserved files |
| --- | ---: |
| Historical version content | 470 |
| Common assets | 4458 |
| WeaponTweakData | 25 |
| Unmodified remaining active content | 242 |

The active version contains 243 files after cleanup.

The only intentionally modified remaining active content file is:

```text
1.7/Defs/SoundDefs/HP_Weapons_Ranged_Sound.xml
```

### Post-Gameplay Integrity

The manual gameplay verification confirmed that all 187 recorded original configuration and save files remained unchanged.

The Framework and Core distributions, Angels migration candidate, and original automated acceptance evidence also remained unchanged.

The final manual evidence records were checksummed and verified.

---

## Development Artifact Retention

Development artifacts must remain outside the distributable module.

Do not delete acceptance evidence solely because a test run is no longer active.

Preserve:

- Acceptance reports.
- Relevant runtime logs.
- Integrity manifests.
- Diagnostic requests and reports.
- Failed-run investigation evidence.
- Explicitly retained gameplay artifacts.
- Required recovery backups.

Temporary build outputs and isolated runtime caches may become eligible for removal after their ownership and retention requirements have been established.

Automatic artifact cleanup is a planned RuntimeTestRunner development task.

Temporary development build retention is a separate planned tooling task.

No automatic cleanup command is currently established by the Angels acceptance workflow.

Do not run an assumed cleanup option or remove entire historical run directories without a reviewed retention policy.

---

## Git Validation

Before committing:

```bash
git status --short --branch
git diff --stat
git diff --cached --stat
git diff --check
git diff --cached --check
```

Review the complete change inventory.

Confirm that:

- Only intended files changed.
- Historical content remains unchanged.
- Unrelated shared assets remain unchanged.
- No external assemblies were introduced.
- No generated development files were committed.
- No original Workshop publication identifier remains in active publication metadata.
- Acceptance documentation reflects actual completed validation.
- Deferred compatibility requirements remain explicit.
- Original contributor attribution remains preserved.

LF and CRLF conversion warnings may occur under the configured Windows Git environment.

Distinguish these warnings from actual whitespace validation errors.

---

## Integration

Accepted changes should be committed to the active development branch.

The integration process must:

1. Verify the intended remote repository.
2. Verify that remote publication is authorized.
3. Publish the accepted development branch where appropriate.
4. Review branch ancestry.
5. Integrate the accepted development branch into staging.
6. Integrate any reusable runtime diagnostic changes.
7. Synchronize Framework collection documentation.
8. Verify the final local and remote baselines.
9. Preserve stable main.

Do not promote stable main as part of ordinary migration integration.

Release promotion is a separate task.

### Collection Documentation Synchronization

GrimWorld Framework maintains the central collection documentation.

Review applicable files after completing a module task, including:

```text
README.md
MODULES.md
COMPATIBILITY.md
ASSEMBLIES.md
ROADMAP.md
BUILDING.md
NOTICE.md
```

Not every document requires modification for every module update.

Update only the relevant shared ownership information, consumer compatibility, accepted baselines, collection progress, and outstanding limitations.

Use separate documentation-only commits when no shared runtime change is required.

Do not rebuild Framework solely because its documentation changed.

---

## Troubleshooting

### Missing Shared Definitions

Verify that both GrimWorld Framework and Core Imperialis are active.

Confirm their expected package identifiers and accepted development versions.

### Duplicate Definition Errors

Run the cross-module XML audit.

Compare definitions and ownership before removing content.

### Missing Armor Graphics

Verify the expected texture paths, active load folders, and maintained Framework armor implementation.

Do not change existing texture precedence without investigating overlapping assets.

### Missing Sound Playback

Verify:

- SoundDef ownership.
- The referenced audio grain class.
- The appropriate audio field.
- Audio folder availability.
- Actual runtime audio resolution.
- Whether the consuming definition is active.

Use parsed XML to distinguish active references from commented-out content.

### Missing External Classes

Identify whether the class belongs to:

- RimWorld.
- GrimWorld Framework.
- Core Imperialis.
- Vanilla Expanded Framework.
- An optional external integration.

Inspect managed assembly contents where source searches are insufficient.

Do not remove functional XML extensions simply because their source is not immediately located.

### Diagnostic Type Resolution Failure

Verify the actual fully qualified managed type name.

Distinguish an incorrect diagnostic expectation from a genuine module defect.

Do not modify working XML solely to satisfy an incorrectly configured diagnostic test.

### Runtime Test Failure

Preserve the run directory and complete logs.

Determine whether the failure concerns the module, dependency configuration, diagnostic environment, or external integration.

Do not repeatedly rebuild or relaunch without addressing the demonstrated cause.

### Missing Manual Gameplay Logs

Verify the expected log destination, isolated data directory, and any alternative engine log locations.

Preserve available gameplay configuration and integrity evidence.

Do not claim zero manual runtime errors when no manual gameplay log is available.

Record the evidence limitation explicitly.

Repeat gameplay only when required by the agreed acceptance criteria or when evidence identifies a relevant defect.

---

## Publication

Angels of Death is maintained as part of an unofficial continuation.

The original Workshop publication identifier has been removed.

Development acceptance does not authorize redistribution or establish publication rights.

See NOTICE.md and the collection release roadmap before preparing a public release.