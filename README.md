# Fabric 1.21.11 — Verified Mod Template

A complete, in-game-verified starting point for new **Fabric / Minecraft 1.21.11** mods.
Every file here was verified against working mods (`Additional Inventory`, `Aetheric Flux`):
compiled with **Gradle 9.5.0 + Java 21 + fabric-loom 1.17-SNAPSHOT**, tested in Minecraft 1.21.11.

## Contents

| File | Purpose |
|---|---|
| `FABRIC_1.21.11_VERIFIED_TEMPLATE.md` | **The ground truth.** Toolchain versions, boilerplate, verified 1.21.11 API/mixin rules, first-person item animation recipe, item registration recipe, anti-loop verification workflow. |
| `AGENTS.md` / `.clinerules` | AI-agent rules for Fabric modding in this workspace (anti-loop rules, pinned API signatures, verify-and-finish workflow). |
| `How to use TEMPLATE.txt` | Quick instruction line for AI assistants. |
| `build.gradle` | Verified Gradle 9 build script **including the REQUIRED `loom { mixin { ... } }` refmap block** (without it, mixins fail silently at runtime). |
| `settings.gradle` | Plugin management (Fabric maven) + `rootProject.name`. |
| `gradle.properties` | Pinned verified versions (MC 1.21.11, Yarn `1.21.11+build.6`, Loader 0.19.3, Loom 1.17-SNAPSHOT, Fabric API 0.141.3+1.21.11). |
| `gradlew` / `gradlew.bat` / `gradle/wrapper/` | Gradle **9.5.0** wrapper (jar included). |
| `src/main/resources/fabric.mod.json` | Both `main` + `client` entrypoints, split mixin configs. |
| `src/main/resources/modid.mixins.json` | Common mixin config (with REQUIRED `"refmap"` key). |
| `src/main/resources/modid.client.mixins.json` | Client-only mixin config (`"environment": "client"` in fabric.mod.json keeps dedicated servers safe). |

## Setup (first 5 minutes)

1. Copy this whole folder to `<your workspace>\Minecraft_Mods\<YourModName>` (any location works).
2. Find-and-replace `modid` / `<modid>` with your mod id everywhere:
   - Rename `src/main/resources/modid.mixins.json` → `<modid>.mixins.json` and
     `modid.client.mixins.json` → `<modid>.client.mixins.json` (and their names inside `fabric.mod.json`).
     *(Windows forbids `<` `>` in filenames, hence the plain `modid.` prefix here.)*
   - `build.gradle`: `defaultRefmapName` → `"<modid>.refmap.json"`.
   - `gradle.properties`: `archives_base_name=<modid>`, set `maven_group` to your namespace (e.g. `net.yourname`), adjust `mod_version`.
   - `settings.gradle`: `rootProject.name`.
   - `fabric.mod.json`: `id`, `name`, `description`, entrypoint class names.
   - Mixin JSONs: `"package"` and `"refmap"` values.
3. Create the Java sources under `src/main/java/net/yournamespace/<modid>/` per the layout in §2.1 of the template MD.
4. Run `.\gradlew.bat build` — compiler errors are your signature verifier (never run `javap`; see §4 of the template MD).

## Critical reminders (verified the hard way)

- **Never skip the `loom { mixin { defaultRefmapName / useLegacyMixinAp } }` block** — Loom 1.17 on Gradle 9 does not run the mixin AP by default; without a refmap every `@Inject`/`@At` fails *silently* at runtime.
- The `"refmap"` key in both mixin JSONs **must** match `defaultRefmapName`.
- Static mixin targets (e.g. `ItemRenderer#renderItem`) need **static** handlers with the target's full parameter list + `CallbackInfo`.
- Custom items need BOTH `assets/<modid>/items/<id>.json` and `assets/<modid>/models/item/<id>.json` (1.21.4+).
- Full details, code recipes, and the verification workflow live in `FABRIC_1.21.11_VERIFIED_TEMPLATE.md`.