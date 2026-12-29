# AGENTS.md — Fabric Modding Rules (Minecraft 1.21.11)

> This file and `.clinerules` carry the same rules. Follow them for every Fabric mod task in this workspace.

## 0. Source of Truth & Conflict Resolution
- **The repo wins.** If this file disagrees with `gradle.properties`, `build.gradle`, or the actual source code, the repo wins — follow the repo and say so in your reply.
- **Read `gradle.properties` and `build.gradle` first**, before writing any code or config. Use the Minecraft, Yarn, Fabric Loader, Fabric API, and Loom versions pinned there — never assume a version from memory.
- Verified pinned versions: MC `1.21.11`, Yarn `1.21.11+build.6` (`:v2`), Loader `0.19.3`, Fabric API `0.141.3+1.21.11`, Loom `1.17-SNAPSHOT`, Gradle wrapper `9.5.0`, Java `21`.

## 1. Anti-Loop Rules (Mandatory)
- **NEVER** run `javap`, `jar tf`, `Expand-Archive`, or create `_probe` / `sigs*.txt` / `decomp*` files.
- **NEVER** read or decompile Minecraft/Fabric jars to verify signatures. Write Java and JSON edits directly, and rely on `.\gradlew.bat build` compiler errors to verify types and method signatures. If the build fails, fix the error and rebuild — do not go jar-probing.
- Do not debate architectural options. Pick the cleanest standard implementation and write it.

## 2. Toolchain Rules (Gradle 9 / Loom)
- Yarn mappings use the `:v2` classifier: `net.fabricmc:yarn:<mc_version>+build.N:v2`.
- Always include `modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"` in `build.gradle`.
- Fabric Loom 1.17+ requires **Gradle 9.x** — use the wrapper in this repo (9.5.0).
- Java **21**: `JavaVersion.VERSION_21` in `build.gradle` and `"compatibilityLevel": "JAVA_21"` in `fabric.mod.json`.
- Gradle 9 syntax: use `base { archivesName = project.archives_base_name }`. In `jar { from("LICENSE") { ... } }`, use `project.base.archivesName.get()`.
- Never use `build.gradle.kts`, `mods.toml`, or Forge Capabilities — use Groovy `build.gradle` and `fabric.mod.json`.
- **REQUIRED mixin refmap block** (Loom 1.17 on Gradle 9 does NOT run the mixin annotation processor by default; without it every `@Inject`/`@At` fails silently at runtime):
  ```groovy
  loom {
      mixin {
          defaultRefmapName = "<modid>.refmap.json"
          useLegacyMixinAp = true
      }
  }
  ```
  and `"refmap": "<modid>.refmap.json"` in EVERY mixin config JSON.

## 3. Project Structure & Mixin Isolation
- Split mixins: server/common mixins go in `<modid>.mixins.json` (`"mixins": [...]`); client-only mixins (`Screen`, `InGameHud`, `RenderPipelines`, `ItemRenderer`) go strictly in `<modid>.client.mixins.json` registered with `"environment": "client"` in `fabric.mod.json`, so dedicated servers never crash.
- **Standard Sponge Mixin only:** `@Mixin`, `@Inject`, `@At`, `@Shadow`, `@Final`, `@Unique`, `CallbackInfo`, `CallbackInfoReturnable`. Avoid MixinExtras annotations unless explicitly requested.
- **Static targets need static handlers** with the target's full parameter list plus `CallbackInfo` (e.g. `ItemRenderer#renderItem` in 1.21.11).
- **Constructor targets:** prefer plain `@Inject(method = "<init>", at = @At("RETURN"))` when the class has a single constructor — the legacy mixin annotation processor can reject explicit JVM constructor descriptors at build time.

## 4. Pinned API Signatures (verify against the pinned MC/Yarn version)
- **Custom Item Registration (1.21.4+):** build `RegistryKey<Item>` FIRST → `.registryKey(key)` on `Item.Settings` → construct → `Registry.register(Registries.ITEM, key, item)`. The `Item` ctor eagerly resolves the translation key/model id. Every custom item needs `assets/<modid>/items/<item_id>.json` AND `assets/<modid>/models/item/<item_id>.json`. Never call `Registries.ITEM.get(...)` in a static initializer.
- **PlayerInventory:** `0–8` hotbar, `9–35` main (size 36), `36–39` armor, `40` offhand, `41` body, `42` saddle; custom player slots start at `43+`. `void removeOne(ItemStack)` / `boolean contains(ItemStack)` (ItemStack, not int/Item). Persistence via `WriteView`/`ReadView` + `StackWithSlot`.
- **GUI & HUD Rendering (client-only):** `HandledScreen` uses `this.x`/`this.y`; `drawBackground(DrawContext, float deltaTicks, int mouseX, int mouseY)`; safest HUD target is `InGameHud.renderMainHud(DrawContext, RenderTickCounter)` at `@At("TAIL")`; blit via `RenderPipelines.GUI_TEXTURED`. Keep `backgroundHeight = 166` and override `isClickOutsideBounds` when extending InventoryScreen downward.
- **First-person item animation:** gate on `ItemDisplayContext` params inside a `ItemRenderer#renderItem` mixin; push matrices at `@At("HEAD")`, pop at `@At("TAIL")` (the 1.21.11 hand-draw render queue is deferred). Full recipe: `FABRIC_1.21.11_VERIFIED_TEMPLATE.md` §3.1.
- **Server particles:** `ServerWorld.spawnParticles(ParticleEffect, double x, double y, double z, int count, double dx, double dy, double dz, double speed)`.
- **Generic container screens (chests, barrels, shulker boxes, hoppers, dispensers):** use `GenericContainerScreenHandler`/`GenericContainerScreen`, NOT `PlayerScreenHandler`/`InventoryScreen`. Append extra slots at the handler `<init>` RETURN (`x = 8 + col*18`, `y = 18 + rows*18 + 13 + 58 + 24 + row*18`); grow `backgroundHeight` in the screen `<init>` RETURN — click bounds extend automatically (no `isClickOutsideBounds` override). Furnaces use `Generic3x3Container*` (not covered). Full recipe: `FABRIC_1.21.11_VERIFIED_TEMPLATE.md` §3.7.

## 5. Verify & Finish
- After writing or changing code, run `.\gradlew.bat build` and report the result. Fix errors and rebuild until it compiles, then stop and summarize.
- Do not create extra files (docs, notes, scratch scripts) unless asked. Do not add dependencies without asking.