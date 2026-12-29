# Fabric 1.21.11 — Verified Toolchain & API/Mixin Template

> **Status:** Verified against the working `Additional Inventory` mod (compiled with Gradle 9.5.0 + Java 21, tested in Minecraft 1.21.11 — including extending generic container screens for chests/barrels/shulker boxes, see §3.7), plus the `Aetheric Flux` wand-cast animation mod (first-person item animation, item registration, and mixin refmap pitfalls — see §2.4, §3.1, §3.2), plus the `Arcane Leylines – Resonant Flux` spell-projectile mod (custom projectile physics, spawn-grace collision gating, magic XP drops, log-reading methodology — see §3.3, §3.4, §5; tested on Fabric Loader 0.20.1 / Fabric API 0.141.3+1.21.11), plus the `Currency & Trades` coin mod (creative-tab registration via `FabricItemGroup`, recipe JSON ingredient limits, stale-jar debugging — see §3.2, §3.5, §5; tested in-game on Fabric Loader 0.20.1 / Fabric API 0.141.3+1.21.11), plus the `VibeBuilder` in-game builder mod (keybind-opened tabbed `Screen`, client+server slash commands, C2S/S2C custom payloads, shared build-queue/undo architecture — see §3.6; tested in-game on Minecraft 1.21.11).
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
  - **Constructor targets:** the legacy mixin annotation processor can **reject an explicit JVM constructor descriptor** (`@Inject(method = "<init>(Lnet/minecraft/...;)V")`) at build time. When the target class has a single constructor, use the plain `@Inject(method = "<init>", at = @At("RETURN"))` form — this is the verified-safe pattern (hit while building the §3.7 chest-screen mixins).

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
- **Items appear in NO creative tab unless given an item group (1.21.11).** Registering items with only `Item.Settings` makes them fully functional (crafting, commands, loot) but invisible in every creative tab — easily misdiagnosed as a loot-table or model problem. Create a dedicated group (verified in-game with Currency & Trades):
  ```java
  RegistryKey<ItemGroup> GROUP_KEY = RegistryKey.of(Registries.ITEM_GROUP.getKey(),
          Identifier.of(MOD_ID, "my_group"));
  ItemGroup group = FabricItemGroup.builder()
          .displayName(Text.translatable("itemgroup." + MOD_ID))
          .icon(() -> new ItemStack(MY_ITEM))
          .entries((context, entries) -> {
              entries.add(MY_ITEM);
          })
          .build();
  Registry.register(Registries.ITEM_GROUP, GROUP_KEY, group);
  ```
  The current API is `FabricItemGroup.builder()` (the older `FabricItemGroupBuilder.create(Identifier)` form is stale). Add a matching `"itemgroup.<modid>"` key to `en_us.json`.

### 3.3 Custom Projectile Entities (1.21.11 Projectile Physics Rework — Verified via Arcane Leylines Debugging)

**The big gotcha: in 1.21.11 the vanilla projectile tick does NOT integrate position the way pre-1.21 code did.** A `ProjectileEntity` subclass that only sets velocity will hang in the air unless you move it yourself. Manual server-side integration is required: apply gravity to the velocity and write the new position directly each tick (`setVelocity` / `teleport`); the client smoothly interpolates the synced positions, so no client-side physics is needed.

**Correct `tick()` ordering for a server-authoritative projectile** (each step's placement matters):

1. **Client early-return** — `if (world.isClient()) return;` before any physics/collision code.
2. **Aging** — `ageTicks++`; despawn at max range/lifetime.
3. **Position integration — ALWAYS runs** (gravity + velocity → new position write). This must never be skipped or gated.
4. **Entity collision sweep** (see ordering rule below).
5. **Block raycast collision** — *this* is the only step the spawn-grace window may gate.

**Spawn-grace pitfall (caused the "bolt freezes mid-air / never hits" bug):** a short grace window after spawn is needed so the projectile doesn't immediately collide with its own caster. If the grace check `return`s from the entire `tick()` **before** the position update, the projectile sits frozen at the spawn point until the grace expires — it looks completely broken even though nothing throws. **The grace gate must wrap only the collision-detection step (the block raycast), never the movement integration.**

**Collision approach that works:**
- **Blocks:** exact slab segment-vs-AABB test (clip the previous→new position segment against each axis slab; hit if the entry `t ≤ 1`), raycast from the old position to the new position each tick.
- **Order: sweep entities BEFORE blocks.** A point-blank mob must take the hit before the wall behind it; block-checking first steals the hit.

### 3.4 XP Drops on Magic Kills (No Custom Code Needed — Verify Before Writing One)

- Damage dealt with `DamageSource.indirectMagic(caster, ...)` already credits XP to the caster: vanilla `Entity#getXpToDrop(ServerWorld, Entity)` resolves the credited killer and mobs drop normal XP orbs on death.
- **"No XP orbs on spell kills" is usually a symptom, not a second bug:** if the projectile never actually hits (e.g. the §3.3 freeze bug), the mob never dies *from the spell*, so no orbs drop. Fix travel/collision first, then re-test XP — do not add a custom `getXpToDrop` override for an unconfirmed problem.

### 3.5 Recipe & Datapack JSON (Verified In-Game — Currency & Trades)

- **Crafting ingredient lists are hard-limited to `[1-9]` entries.** A shaped or shapeless recipe with 10+ ingredients does NOT crash the game — it is dropped at datapack load, with the only trace being an ERROR line in `latest.log`:
  `Couldn't parse data file '<modid>:<recipe_id>' from '<modid>:recipe/<recipe_id>.json': DataResult.Error['List is too long: 10, expected range [1-9]']`
  This produces the classic "some recipes work but others don't" symptom: recipes with ≤9 ingredients load fine and appear in the recipe book, while the oversized ones silently never exist. Count the ingredient entries explicitly — do not trust that a previous edit was applied.
- **Recipe parse errors are datapack-side only.** They are unrelated to item registration or loot tables: a correctly registered item is craftable even with no model, and loot tables never control crafting availability or creative-tab visibility (see §3.2 item group).
- **Verify a recipe fix actually shipped:** compare the deployed jar's timestamp/SHA-256 against `build/libs` before re-debugging in-game. A persistent parse error after a "fix" almost always means the jar under test predates the resource edit — the error text names the exact file and reason, so trust it over assumptions about what was built.

### 3.6 Client GUI, Keybinds, Commands & Custom Payloads (Verified In-Game — VibeBuilder)

Verified in-game on Minecraft 1.21.11 by the `VibeBuilder` builder mod: a 5-tab `Screen` opened via keybind **and** a client-side slash command, slider/text-field/button widgets, C2S action payloads + S2C status snapshots, a server command shell, and a shared per-player build queue with undo. Replace `<modid>` / package names as usual.

**Keybind registration:**
```java
KeyBinding key = KeyBindingHelper.registerKeyBinding(new KeyBinding(
        "key.<modid>.open_gui",
        InputUtil.Type.KEYSYM,
        GLFW.GLFW_KEY_B,
        KeyBinding.Category.create(Identifier.of("<modid>", "main"))));
```
- `KeyBinding.Category` is created via `KeyBinding.Category.create(Identifier)` — there is no enum/string category.
- Poll with `while (key.wasPressed())` inside `ClientTickEvents.END_CLIENT_TICK` — never act inside the registration callback.
- **Never call `client.setScreen(...)` directly from a command executor or keybind handler** — both can run off the render thread. Set a `volatile boolean openRequested` flag and consume it on the client tick (`if (client.currentScreen == null) client.setScreen(new MyScreen());`).
- Vanilla does not route keybinds while a screen is open (`MinecraftClient#tick` gates input handling on `currentScreen == null`), so a "press the key again to close" toggle must live in the screen's `keyPressed` override.

**Screen widgets & lifecycle (1.21.11):**
- `SliderWidget extends ClickableWidget.InactivityIndicatingWidget`: constructor `(int x, int y, int w, int h, Text message, double value)`; the position is the `protected double value` field (0.0–1.0); override the two abstract methods `protected void updateMessage()` (rebuild the label via `setMessage(...)`) and `protected void applyValue()` (read `this.value`). Anonymous-subclass pattern for mapped ranges:
  ```java
  new SliderWidget(x, y, w, h, Text.literal("Width: " + v), (v - MIN) / (MAX - MIN)) {
      @Override protected void updateMessage() { setMessage(Text.literal("Width: " + currentValue)); }
      @Override protected void applyValue() { currentValue = MIN + (int) Math.round(this.value * (MAX - MIN)); }
  }
  ```
- `TextFieldWidget`: `new TextFieldWidget(textRenderer, x, y, w, h, Text.literal(""))` + `setMaxLength(int)` + `getText()`.
- `TextWidget`: `new TextWidget(x, y, w, h, Text, textRenderer)`; live updates via `setMessage(Text)`.
- `ButtonWidget.builder(Text, onPress).dimensions(x, y, w, h).build()`; swap labels with `b.setMessage(Text)`.
- `Screen.keyPressed` takes `net.minecraft.client.input.KeyInput` (NOT the old `int keyCode / int action / int modifiers`); `input.key()` is the GLFW code. Guard against stealing keys from focused inputs: `!(getFocused() instanceof TextFieldWidget)`.
- `init()` re-runs on every resize — clear per-tab widget collections at its top, or widgets accumulate and double-fire.
- 1.21.11 replaced the close hook: **`removed()` replaces `onClose()`** — invoked by `MinecraftClient.setScreen` when the screen is replaced or closed. Clear any static "currently open screen" reference there.
- S2C receivers can run off the render thread: before touching widgets, bail with `if (MinecraftClient.getInstance().currentScreen != screen) return;`.
- `shouldPause()` → `return false` keeps the singleplayer world running while a custom GUI is open.

**Commands — two different registration callbacks:**
- Server (common entrypoint): `CommandRegistrationCallback.EVENT.register((dispatcher, registryAccess, environment) -> ...)` — 3 args, `ServerCommandSource`.
- Client: `ClientCommandRegistrationCallback.EVENT.register((dispatcher, registryAccess) -> ...)` — **2 args (no `environment`)**, source type `FabricClientCommandSource`.
- **Brigadier builder factories require both type arguments** (build-verified — javac fails without them): `LiteralArgumentBuilder.<FabricClientCommandSource>literal("vb")`, `RequiredArgumentBuilder.<ServerCommandSource, Integer>argument("blocks", IntegerArgumentType.integer(1, 64))`.
- ⚠️ **Never register the same command root on both dispatchers** (in-game verified failure): Fabric parses every slash command against the *client* dispatcher first (`ClientCommandInternals.executeCommand`). If the client tree has the root (e.g. `mycmd gui`) but not the typed subcommand (`mycmd pos1`), the resulting syntax exception is **not** in Fabric's ignore list (`dispatcherUnknownCommand`/`dispatcherParseException`), so Fabric shows the red parse error and **cancels the packet — the command never reaches the server**, breaking every sibling subcommand. Fix: keep the whole tree on the server dispatcher and round-trip client-only actions via an S2C payload (e.g. `/mycmd gui` → `ServerPlayNetworking.send` → client receiver raises a deferred-open flag).

**Custom payloads (C2S + S2C):**
- Payload = record implementing `CustomPayload` with an `Id` + `PacketCodec`:
  ```java
  public record MyPayload(String text) implements CustomPayload {
      public static final CustomPayload.Id<MyPayload> ID =
              new CustomPayload.Id<>(Identifier.of("<modid>", "my_payload"));
      public static final PacketCodec<RegistryByteBuf, MyPayload> CODEC =
              CustomPayload.codecOf(MyPayload::write, MyPayload::read);
      public static void write(MyPayload p, RegistryByteBuf buf) { buf.writeString(p.text()); }
      public static MyPayload read(RegistryByteBuf buf) { return new MyPayload(buf.readString()); }
      @Override public CustomPayload.Id<? extends CustomPayload> getId() { return ID; }
  }
  ```
- Register types from the **common** entrypoint: `PayloadTypeRegistry.playC2S().register(ID, CODEC)` / `PayloadTypeRegistry.playS2C().register(ID, CODEC)`.
- Server receiver: `ServerPlayNetworking.registerGlobalReceiver(ID, (payload, context) -> context.server().execute(() -> handle(context.player(), payload)))` — **receivers may run off the server thread; always marshal with `context.server().execute(...)`** before touching world/player state.
- Client receiver (from `ClientModInitializer`): `ClientPlayNetworking.registerGlobalReceiver(ID, (payload, context) -> ...)`.
- Send: client → server `ClientPlayNetworking.send(payload)`; server → client `ServerPlayNetworking.send(player, payload)`.

**Server-side player/world access (1.21.11):**
- Players have no `getServerWorld()`/`getServer()`: use `(ServerWorld) player.getEntityWorld()` and `world.getServer()` (the same cast vanilla `Goal` uses).
- `player.getRotationVector()` returns a `Vec3d` look vector — round to block units for beam-style targeting.
- Surface routing: `world.getTopY(Heightmap.Type.MOTION_BLOCKING_NO_LEAVES)` follows terrain *under* tree canopies (`MOTION_BLOCKING` stops at leaves) — build-verified.

**Architecture pattern (survived in-game testing):** a shared per-player build queue driven by `ServerTickEvents.END_SERVER_TICK` — modules return `CompletableFuture<List<BuildEdit>>` (plan off-thread), the queue applies N `BlockPos → BlockState` edits per tick on the server thread and keeps a per-player undo stack. This keeps large generated structures lag-free and reversible. Dedup edits through a last-write-wins `LinkedHashMap<BlockPos, BlockState>` before submitting, so undo restores exact prior state.

### 3.7 Extending Generic Container Screens — Chests, Barrels, Shulker Boxes (Verified In-Game, Additional Inventory)

Chest-like containers (chests, barrels, shulker boxes, ender chests, hoppers, dispensers, droppers) render through `GenericContainerScreenHandler` + `GenericContainerScreen`, **NOT** `PlayerScreenHandler` + `InventoryScreen`. Mixins on the player screens do not reach them: the generic handler constructor registers only the container slots + the player's 27 main + 9 hotbar, and `GenericContainerScreen` draws a fixed background of `114 + rows * 18` px. Covering `GenericContainerScreenHandler` covers all of the above containers in one mixin.

**Handler side (common mixin)** — append the extra slots at `RETURN` of the 4-arg constructor. The geometry mirrors the inventory screen's extended rows (container slots start at `y=18`; player section at `18 + rows*18 + 13`; hotbar at `+58`):

```java
@Mixin(GenericContainerScreenHandler.class)
public abstract class GenericContainerScreenHandlerMixin extends ScreenHandler {
    protected GenericContainerScreenHandlerMixin(ScreenHandlerType<?> type, int syncId) {
        super(type, syncId);
    }

    @Inject(method = "<init>(Lnet/minecraft/screen/ScreenHandlerType;ILnet/minecraft/entity/player/PlayerInventory;Lnet/minecraft/inventory/Inventory;I)V",
            at = @At("RETURN"))
    private void modid$addExtraSlots(ScreenHandlerType<?> type, int syncId, PlayerInventory playerInventory,
            Inventory inventory, int rows, CallbackInfo ci) {
        int hotbarY = 18 + rows * 18 + 13 + 58;
        for (int row = 0; row < 2; row++) {
            for (int col = 0; col < 9; col++) {
                this.addSlot(new Slot(playerInventory, 43 + row * 9 + col, 8 + col * 18, hotbarY + 24 + row * 18));
            }
        }
    }
}
```

**Screen side (client mixin)** — grow `backgroundHeight` and paint the same `inventory.png` extension slices used for the player inventory screen:

```java
@Mixin(GenericContainerScreen.class)
public abstract class GenericContainerScreenMixin extends HandledScreen<GenericContainerScreenHandler> {
    private static final int EXTRA_HEIGHT = 40; // separator 4 + row 18 + row 18 + cap 7, minus 7px vanilla overlap

    protected GenericContainerScreenMixin(GenericContainerScreenHandler handler, PlayerInventory inventory, Text title) {
        super(handler, inventory, title);
    }

    // GenericContainerScreen has exactly one constructor — plain "<init>" is the safe form (see §3 constructor rule)
    @Inject(method = "<init>", at = @At("RETURN"))
    private void modid$extendBackground(GenericContainerScreenHandler handler, PlayerInventory inventory, Text title, CallbackInfo ci) {
        this.backgroundHeight += EXTRA_HEIGHT;
    }

    @Inject(method = "drawBackground", at = @At("TAIL"))
    private void modid$drawExtension(DrawContext context, float deltaTicks, int mouseX, int mouseY, CallbackInfo ci) {
        int startY = this.y + this.backgroundHeight - EXTRA_HEIGHT - 7;
        var tex = Identifier.ofVanilla("textures/gui/container/inventory.png");
        // separator bar + first row (v=79, h=22), second row (v=83, h=18), 7px bottom cap (v=159, h=7)
        context.drawTexture(RenderPipelines.GUI_TEXTURED, tex, this.x, startY,      0.0F, 79.0F, 176, 22, 256, 256);
        context.drawTexture(RenderPipelines.GUI_TEXTURED, tex, this.x, startY + 22, 0.0F, 83.0F, 176, 18, 256, 256);
        context.drawTexture(RenderPipelines.GUI_TEXTURED, tex, this.x, startY + 40, 0.0F, 159.0F, 176, 7, 256, 256);
    }
}
```

**Rules & caveats (all verified):**
- Growing `backgroundHeight` **automatically extends the click bounds** — `HandledScreen.isClickOutsideBounds` checks against it, so no override is needed (unlike the `InventoryScreen` rule in §3, which pins the height at 166 for third-party button anchoring).
- **Slot-order side effect:** vanilla `insertItem` scans the slot list from the end, so shift-clicking FROM the container now fills the appended extra rows first. If that is unwanted, or you want main-inventory/hotbar stacks to spill into the extra rows when the container is full, add a cancellable `quickMove` HEAD injection (parameters `(PlayerEntity player, int slotIndex)` + `CallbackInfoReturnable<ItemStack>`): probe whether any container slot fits the stack; if not, `insertItem(stack, firstExtra, lastExtra, false)`, update the source slot (`setStack(EMPTY)` / `markDirty()` + `onTakeItem`), and `cir.setReturnValue(originalStack)`.
- **Not covered by this recipe:** furnaces / blast furnaces / smokers use `Generic3x3ContainerScreenHandler` + `Generic3x3ContainerScreen` — the same handler+screen mixin pattern applies, but the slot geometry and background slices differ.
- Register the handler mixin in `<modid>.mixins.json` (common) and the screen mixin in `<modid>.client.mixins.json` (client-only), per §2.6.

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

---

## 5. Runtime Debugging & Verification Rules (Lessons from Arcane Leylines)

- **A clean log ≠ a working fix.** Projectile travel, collision, damage, and XP orb drops are silent server-side operations that produce no INFO log output. A clean `latest.log` only rules out load-time and tick-time exceptions (`Mixin apply failed`, stack traces). The only decisive test is **in-game behavior**: cast at a mob a few blocks away (not point-blank) and at a wall; confirm the arc, the block stop, the damage numbers, and the XP orbs.
- **Check the top of the log.** A log excerpt starting mid-session cannot show the mod's own load line or mixin results — always look at the mod-load section for load errors before concluding anything.
- **Vanilla noise to ignore in 1.21.11 logs:** texture atlas warnings, recipe/advancement load chatter, "Dynamic Transforms UBO" capacity resizing, and view/simulation distance changes are all normal — **except** `Couldn't parse data file` ERROR lines, which are real datapack/recipe failures and name the offending file (see §3.5). Missing-model/texture warnings from *other* mods' resources (e.g. VanillaTweaks, CreativeCore pack-metadata errors) are third-party noise, not your bug.
- **Stale-jar check before deeper debugging:** if a runtime error survives a source fix, first confirm the deployed jar is newer than the fix (timestamp or SHA-256 vs `build/libs`). Currency & Trades spent a full test cycle on a "fixed" recipe purely because the loaded jar still contained the pre-fix resource.
- **Extra jars in a mods folder are harmless:** Fabric Loader ignores any jar without `fabric.mod.json` (e.g. a stale `-sources.jar` copy). Clean up eventually, but it never affects testing.
- **Non-fatal build warnings (safe to ship):** deprecation notices from the Minecraft jar, Loom 1.17.x notes about the mixin annotation processor, and Gradle deprecation warnings (Gradle 10 incompatibility). Only a warning that corresponds to actually misbehaving runtime behavior is blocking.
- **Debug order for a "silent" server-side bug:** 1) reproduce the exact in-game symptom (what freezes / what doesn't drop), 2) check the log's mod-load section for errors, 3) re-read the suspect method in small windows (~100 lines), 4) find and fix the single root cause — both the "frozen bolt" and the "missing XP orbs" in Arcane Leylines were one bug (early-return during spawn grace skipping movement). Do not add logging scaffolding for deterministic server-side logic unless the bug is timing-dependent.
---

Once a stable change or new 1.21.11 fix has been verified in-game by the user, update this file
(without mod-specific code), mirror the rule changes into `AGENTS.md` AND `.clinerules` (they must stay
identical to each other), then commit and push:

PowerShell:
git -C 'd:\MinecraftMods\Fabric_1.21.11_Template' add .
git -C 'd:\MinecraftMods\Fabric_1.21.11_Template' commit -m "Update template rules"
git -C 'd:\MinecraftMods\Fabric_1.21.11_Template' push
