# Fabric 1.21.11 — Verified Toolchain & API/Mixin Template

> **Status:** Verified against the working `Additional Inventory` mod (compiled with Gradle 9.5.0 + Java 21, tested in Minecraft 1.21.11), plus the `Aetheric Flux` wand-cast animation mod (first-person item animation, item registration, and mixin refmap pitfalls — see §2.4, §3.1, §3.2).
> Use this file as the ground-truth starting template for all new Fabric 1.21.11 mods. Do NOT run `javap` or guess older 1.20/1.21.1 signatures.
> "STRICT RULE: NEVER run javap, jar tf, Expand-Archive, or create probe files. Write all files directly and verify via .\gradlew.bat build (compiler errors first; the genSources last-resort hatch in Section 4 applies)."
---

## 1. Verified Toolchain & Versions

| Component | Version | Notes |
|---|---|---|
| Minecraft | `1.21.11` | |
| Yarn mappings | `1.21.11+build.6` | Must use `:v2` (`net.fabricmc:yarn:1.21.11+build.6:v2`) |
| Fabric Loader | `0.19.3` | Required for Sponge Mixin & `@Environment` compilation |
| Fabric API | `0.141.3+1.21.11` | (`0.141.6+1.21.11` also works) |
| fabric-loom plugin | `1.17-SNAPSHOT` | Requires Gradle `9.5.0` |
| Gradle Wrapper | `9.5.0` | `distributionUrl=https\://services.gradle.org/distributions/gradle-9.5.0-bin.zip` |
| Java | `21` | `JavaVersion.VERSION_21` / `"compatibilityLevel": "JAVA_21"` |

> **CRITICAL — Mixin annotation processor is OFF by default:** Loom 1.17-SNAPSHOT on Gradle 9 does NOT run the mixin AP out of the box. Without the `loom { mixin { useLegacyMixinAp = true } }` block (§2.4) no refmap is generated, and every `@Inject`/`@At` target fails **silently at runtime** — the mod loads, compiles clean, but mixins never apply. This cost hours to diagnose; always include the block.

---

## 2. Project Layout & Boilerplate Files

### 2.1 Directory Structure
```text
<project-root>/
├── build.gradle
├── gradle.properties
├── gradle/wrapper/gradle-wrapper.properties
└── src/main/
    ├── java/net/yournamespace/<modid>/
    │   ├── <ModClass>.java
    │   └── mixin/
    │       ├── <CommonMixin>.java
    │       └── <ClientMixin>.java
    └── resources/
        ├── fabric.mod.json
        ├── <modid>.mixins.json
        └── <modid>.client.mixins.json
```

### 2.2 `gradle/wrapper/gradle-wrapper.properties`
```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-9.5.0-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

### 2.3 `gradle.properties`
```properties
org.gradle.jvmargs=-Xmx2G
org.gradle.parallel=true

minecraft_version=1.21.11
yarn_mappings=1.21.11+build.6
loader_version=0.19.3
loom_version=1.17-SNAPSHOT
fabric_api_version=0.141.3+1.21.11

mod_version=1.0.0
maven_group=net.yournamespace
archives_base_name=<modid>
```

### 2.4 `build.gradle` (Gradle 9 Compatible)
```groovy
plugins {
    id 'fabric-loom' version '1.17-SNAPSHOT'
    id 'maven-publish'
}

// REQUIRED on Loom 1.17-SNAPSHOT / Gradle 9: enables the legacy mixin
// annotation processor and fixes the refmap name. Without this, mixins
// compile but are silently never applied at runtime (no refmap generated).
loom {
    mixin {
        defaultRefmapName = "<modid>.refmap.json"
        useLegacyMixinAp = true
    }
}

version = project.mod_version
group = project.maven_group

base {
    archivesName = project.archives_base_name
}

repositories {
    mavenCentral()
}

dependencies {
    minecraft "com.mojang:minecraft:${project.minecraft_version}"
    mappings "net.fabricmc:yarn:${project.yarn_mappings}:v2"
    modImplementation "net.fabricmc:fabric-loader:${project.loader_version}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${project.fabric_api_version}"
}

processResources {
    inputs.property "version", project.version
    inputs.property "minecraft_version", project.minecraft_version
    inputs.property "loader_version", project.loader_version
    filteringCharset "UTF-8"

    filesMatching("fabric.mod.json") {
        expand "version": project.version,
                "minecraft_version": project.minecraft_version,
                "loader_version": project.loader_version
    }
}

tasks.withType(JavaCompile).configureEach {
    it.options.encoding = "UTF-8"
    it.options.release.set(21)
}

java {
    withSourcesJar()
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

jar {
    from("LICENSE") {
        rename { "${it}_${project.base.archivesName.get()}" }
    }
}
```

### 2.5 `src/main/resources/fabric.mod.json`
```json
{
  "schemaVersion": 1,
  "id": "<modid>",
  "version": "${version}",
  "name": "<Mod Name>",
  "description": "<Short description>",
  "authors": ["yourname"],
  "license": "MIT",
  "environment": "*",
  "entrypoints": {
    "main": [
      "net.yournamespace.<modid>.<ModClass>"
    ],
    "client": [
      "net.yournamespace.<modid>.<ModClass>Client"
    ]
  },
  "mixins": [
    "<modid>.mixins.json",
    {
      "config": "<modid>.client.mixins.json",
      "environment": "client"
    }
  ],
  "depends": {
    "fabricloader": ">=0.19.3",
    "minecraft": "~1.21.11",
    "java": ">=21",
    "fabric-api": "*"
  }
}
```

> **Note:** The `"client"` entrypoint class implements `ClientModInitializer` and is where client-only wiring goes (e.g. `ClientTickEvents.END_CLIENT_TICK` — see the animation recipe in §3.1). Omit it entirely for server-side-only mods.

### 2.6 Mixin JSONs (Split Common vs. Client-Only)

> **REQUIRED:** Any mixin config that contains at least one mixin must declare `"refmap": "<modid>.refmap.json"`, matching `defaultRefmapName` in `build.gradle` (§2.4). Without it, injections compile but silently do nothing at runtime.
**`src/main/resources/<modid>.mixins.json`** (Common — server & client):
```json
{
  "required": true,
  "minVersion": "0.8",
  "package": "net.yournamespace.<modid>.mixin",
  "compatibilityLevel": "JAVA_21",
  "refmap": "<modid>.refmap.json",
  "mixins": [],
  "injectors": {
    "defaultRequire": 1
  }
}
```

**`src/main/resources/<modid>.client.mixins.json`** (Client-only — prevents dedicated server crashes):
```json
{
  "required": true,
  "minVersion": "0.8",
  "package": "net.yournamespace.<modid>.mixin",
  "compatibilityLevel": "JAVA_21",
  "refmap": "<modid>.refmap.json",
  "client": [],
  "injectors": {
    "defaultRequire": 1
  }
}
```

---

## 3. Verified Minecraft 1.21.11 API & Mixin Rules

- **PlayerInventory Slot Layout (`PlayerInventory`):**
  - `0–8`: Hotbar
  - `9–35`: Main inventory (`main` list size is `36`)
  - `36–39`: Armor (`EQUIPMENT_SLOTS`)
  - `40`: Offhand
  - `41`: Body (animal/entity equipment)
  - `42`: Saddle
  - Safe custom player slots start at index `43+`.
- **PlayerInventory Method Signatures (Yarn `1.21.11+build.6`):**
  - `void removeOne(ItemStack stack)` (takes `ItemStack`, NOT `int`)
  - `boolean contains(ItemStack stack)` (takes `ItemStack`, NOT `Item`)
  - `void writeData(WriteView.ListAppender<StackWithSlot> list)` (uses `net.minecraft.storage.WriteView` and `net.minecraft.inventory.StackWithSlot(int slot, ItemStack stack)`)
  - `void readData(ReadView.TypedListReadView<StackWithSlot> list)` (uses `net.minecraft.storage.ReadView`)
- **Screen & GUI Rendering (Yarn `1.21.11+build.6`):**
  - `HandledScreen` uses `this.x` and `this.y` (NOT `leftPos`/`topPos`).
  - `HandledScreen.drawBackground(DrawContext context, float deltaTicks, int mouseX, int mouseY)` (`deltaTicks` comes before `mouseX, mouseY`).
  - Texture blitting uses `net.minecraft.client.gl.RenderPipelines`:
    ```java
    context.drawTexture(RenderPipelines.GUI_TEXTURED, textureId, x, y, u, v, width, height, textureWidth, textureHeight);
    ```
  - When extending `InventoryScreen` below `y + 166`, keep `this.backgroundHeight = 166` so third-party mods (like Inventory Profiles Next) keep their buttons anchored properly, and override `HandledScreen.isClickOutsideBounds(double mouseX, double mouseY, int left, int top)` to return `false` inside the extended region.
- **Sponge Mixin Annotations:**
  - Stick to standard SpongePowered annotations (`@Mixin`, `@Inject`, `@At`, `@Shadow`, `@Final`, `@Unique`, `CallbackInfo`, `CallbackInfoReturnable`).
  - **Static targets need static handlers:** if the target method is `static` (e.g. `ItemRenderer#renderItem` in 1.21.11), the `@Inject` handler MUST be `static` and MUST declare the target's **full** parameter list plus `CallbackInfo`. A non-static or short-parameter handler fails at runtime even when the build succeeds.

### 3.1 First-Person Held-Item Animation (Verified In-Game)

Verified recipe for animating a held item (e.g. a wand "swish + jab" cast animation) from a right-click. Verified visually in Minecraft 1.21.11.

**1.21.11 gotchas (each caused a real failure):**
1. **Deferred render-command queue** — the first-person hand draw can flush *after* `renderFirstPersonItem` returns, so transforms applied there are lost or leak into other passes. Fix: wrap `ItemRenderer#renderItem` itself — `matrices.push()` at `@At("HEAD")`, `matrices.pop()` at `@At("TAIL")`.
2. **Gate on the `ItemDisplayContext` parameter**, not on the caller — `FIRST_PERSON_RIGHT_HAND` / `FIRST_PERSON_LEFT_HAND` only. Because the gate lives inside `renderItem`, it is immune to the deferred queue, and GUI / ground / item-frame / third-person / fixed renders keep the vanilla transform.
3. **`renderItem` is static** — handlers must be static with the full parameter list (Yarn `1.21.11+build.6`):
   `renderItem(ItemDisplayContext, MatrixStack, VertexConsumerProvider, int light, int overlay, int[] tintColors, List<?> modelData, RenderLayer, ItemRenderState.Glint)`.

**Step 1 — Client-side state class** (plain Java, no client classes referenced, so it's safe from common code; `volatile` because it's written on the client thread and read from render code):
```java
public class WandAnimationState {
    public static final int TOTAL_TICKS = 38; // ~1.9 s at 20 t/s
    private static volatile int elapsed = -1; // -1 = inactive

    public static void start() { elapsed = 0; } // idempotent

    public static void tick() {
        if (elapsed >= 0) {
            if (++elapsed >= TOTAL_TICKS) elapsed = -1;
        }
    }

    public static boolean isActive() { return elapsed >= 0; }
    public static int getElapsed() { return elapsed; }
}
```

**Step 2 — Trigger wiring** (three hooks; `start()` is idempotent so overlap is harmless):
```java
// ModInitializer (common): primary trigger — fires on both sides, act on the client branch
UseItemCallback.EVENT.register((player, world, hand) -> {
    if (world.isClient() && hand == Hand.MAIN_HAND && player.getMainHandStack().isOf(getWand())) {
        WandAnimationState.start();
    }
    return ActionResult.PASS;
});

// Item subclass: belt-and-suspenders trigger
@Override
public ActionResult use(World world, PlayerEntity user, Hand hand) {
    if (world.isClient() && hand == Hand.MAIN_HAND) {
        WandAnimationState.start();
    }
    return super.use(world, user, hand);
}

// ClientModInitializer: advance the timer once per client tick
ClientTickEvents.END_CLIENT_TICK.register(client -> WandAnimationState.tick());
```

**Step 3 — Renderer mixin** (register it in `<modid>.client.mixins.json`, never the common config):
```java
@Mixin(ItemRenderer.class)
public class ItemRendererMixin {
    // Collect ALL tuning constants here (degrees, tick breakpoints, translation)
    // so the feel can be tweaked without touching logic.

    @Inject(method = "renderItem", at = @At("HEAD"))
    private static void modid$beginAnim(ItemDisplayContext context, MatrixStack matrices,
            VertexConsumerProvider vertexConsumers, int light, int overlay, int[] tintColors,
            List<?> modelData, RenderLayer renderLayer, ItemRenderState.Glint glint, CallbackInfo ci) {
        if ((context == ItemDisplayContext.FIRST_PERSON_RIGHT_HAND
                || context == ItemDisplayContext.FIRST_PERSON_LEFT_HAND)
                && WandAnimationState.isActive()) {
            matrices.push();
            applyTransform(matrices, WandAnimationState.getElapsed()); // rotations via Quaternionf.fromAxisAngleDeg
        }
    }

    @Inject(method = "renderItem", at = @At("TAIL"))
    private static void modid$endAnim(ItemDisplayContext context, MatrixStack matrices,
            VertexConsumerProvider vertexConsumers, int light, int overlay, int[] tintColors,
            List<?> modelData, RenderLayer renderLayer, ItemRenderState.Glint glint, CallbackInfo ci) {
        if ((context == ItemDisplayContext.FIRST_PERSON_RIGHT_HAND
                || context == ItemDisplayContext.FIRST_PERSON_LEFT_HAND)
                && WandAnimationState.isActive()) {
            matrices.pop();
        }
    }
}
```

**Feel tips:** ease with sine curves (`sin(p * Math.PI)` for thrust, decaying `sin(p * 2π)` for a swish) so the item returns exactly to its rest pose — no snap at the end. Reuse one static `Quaternionf` instead of allocating per frame.

### 3.2 Item Registration (Verified In-Game, 1.21.11)

- **The `Item` constructor eagerly resolves its translation key and model id** from the settings' registry key. Build the key FIRST, put it on `Settings` via `.registryKey(key)`, then construct, then register:
  ```java
  RegistryKey<Item> key = RegistryKey.of(Registries.ITEM.getKey(), Identifier.of(MOD_ID, "wand"));
  wand = new WandItem(new Item.Settings().registryKey(key).maxCount(1).rarity(Rarity.EPIC));
  Registry.register(Registries.ITEM, key, wand);
  ```
- **Every custom item needs BOTH** `assets/<modid>/items/<item_id>.json` (`{"model": {"type": "minecraft:model", "model": "<modid>:item/<item_id>"}}`) and `assets/<modid>/models/item/<item_id>.json`. Missing the `items/` variant = invisible/missing item in 1.21.4+.
- **Never call `Registries.ITEM.get(...)` in a static initializer** — registries aren't bootstrapped at class-load time and it can resolve to `AIR`. Vanilla constants like `Items.BLAZE_ROD` are safe to hold statically.

---

## 4. Signature Verification Workflow & Anti-Loop Rules

When you need to confirm a Minecraft/Fabric API signature in 1.21.11, follow
this order strictly. Do not probe repeatedly or create scratch artifacts.

**Check 1 (always first): compiler errors.**
Run `.\gradlew.bat build` and read the javac errors. They are the primary and
usually sufficient source for required signatures. Fix what they point at, then rebuild.

**Check 2 (last resort only): Yarn sources jar.**
Only if compiler errors do NOT reveal the signature you need, run
`.\gradlew.bat genSources` once, then read the Yarn-mapped classes from:
`.gradle/loom-cache/minecraftMaven/net/minecraft/minecraft-merged-*/1.21.11-*-v2/*-sources.jar`

**Still banned, no exceptions:**
- `javap`
- `jar tf`
- `Expand-Archive`
- Creating `_probe` / `sigs*.txt` / `decomp*` files anywhere in the project.

Verify at most once per signature (Check 1, then at most one Check 2). If it
still fails, state your assumption explicitly in code comments and move on —
do not enter a probe-and-retry loop.
