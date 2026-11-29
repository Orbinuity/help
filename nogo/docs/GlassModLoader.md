# Glass Mod Loader

```markdown
**Glass** is a lightweight Minecraft mod loader built by Orbinuity. Instead of redistributing modified Mojang bytecode, Glass ships clean loader classes (`glass-loader`), a runtime bootstrapper (`glass-wrapper`), and compact W3C GDIFF binary patch bundles (`glass-patches`) applied locally to clean vanilla Minecraft JARs on first launch.

### Key Features

- **Clean Distribution:** Zero Mojang bytecode is bundled in `glass-loader`, `glass-installer.jar`, or your mod JARs.
- **Universal Installer:** A single `glass-installer.jar` installs any Glass version for both Client and Dedicated Server via GUI or headless CLI.
- **Unified Client & Server Mods:** Build a single mod JAR with dedicated common, client, and server initialization hooks (`GlassModInitializer`).
- **Complete Modding API:** Includes built-in registries (`GlassRegister`), creative tab populators (`GlassCreativeTabs`), client & server event buses (`GlassEvent`), custom packet networking (`GlassNetworking`), key mappings (`GlassKeyMappings`), and a visual Menu Editor (`GlassMenus`).
- **Automatic Resource & Data Mounting:** Mod `assets/` and `data/` directories are mounted automatically above vanilla packs at startup.
- **In-Game Mod Manager (`glassapi`):** Bundled directly in `glass-loader` with mod search, enable/disable toggles, hot-reloading, and a drag-and-drop Menu Editor.

### Official Endpoints

| Purpose | URL |
| --- | --- |
| **Maven Repository** | [maven.orbinuity.nl](https://maven.orbinuity.nl) |
| **Version Metadata** | [data.orbinuity.nl/glass/versions.json](https://data.orbinuity.nl/glass/versions.json) |

### Version Format

**x.y.z**

- **x:** Minecraft Version (see `Minecraft Versions`)
- **y:** New Features
- **z:** Bug Fixes

### Minecraft Versions

Each main Minecraft version is mapped to a numeric major version:

- **26.3:** `104` (`104.x.x`)
- **26.2:** `103` (`103.x.x`)
- **26.1.2:** `102` (`102.x.x`)
- **26.1.1:** `101` (`101.x.x`)
- **26.1:** `100` (`100.x.x`)
```

## Installation

### Requirements

```markdown
Before installing Glass, verify you have the required Java runtime:

- **Installer & Wrapper (`glass-installer.jar`, `glass-wrapper`):** Requires **Java 17 or newer**.
- **Minecraft Runtime:** Matches the Java version required by the Minecraft version you install (for example, **Java 25** for Minecraft `26.3`).
- **Client Installs:** Requires the Official Minecraft Launcher (or a compatible launcher) and a valid Minecraft account.
- **Internet Connection:** Required during installation to fetch `versions.json`, Glass artifacts from [maven.orbinuity.nl](https://maven.orbinuity.nl), and clean vanilla Minecraft files from Mojang.
```

### Client Installation

````markdown
Use the universal **`glass-installer.jar`** from the `GlassInstaller` GitHub Releases page. It automatically loads all available Glass versions from [data.orbinuity.nl/glass/versions.json](https://data.orbinuity.nl/glass/versions.json).

### Graphical Installer (Recommended)

1. Download **`glass-installer.jar`**.
2. Double-click `glass-installer.jar`, or run it from a terminal:
   ```bash
   java -jar glass-installer.jar
   ```
3. Select **Client (Minecraft Launcher)**.
4. Choose your desired **Glass Version** from the dropdown.
5. Verify your Minecraft directory (auto-detected by default):
   - **Windows:** `%APPDATA%\.minecraft`
   - **macOS:** `~/Library/Application Support/minecraft`
   - **Linux:** `~/.minecraft`
6. Leave **Create profile in Official Minecraft Launcher** checked.
7. Click **Install Glass**.
8. Open the Minecraft Launcher, select the new **Glass** profile, and click **Play**.

### Headless / CLI Client Install

Install Glass for the client directly from a terminal without opening a window:

```bash
java -jar glass-installer.jar --client --version latest
```

To target a custom directory or skip modifying `launcher_profiles.json`:

```bash
java -jar glass-installer.jar --client --dir ~/.minecraft --version 104.0.0 --no-profile
```
````

### Dedicated Server Installation

````markdown
`glass-installer.jar` downloads the official vanilla `server.jar` alongside Glass's server libraries and generates ready-to-run startup scripts and `glass-server-launch.jar`.

### Graphical Server Install

1. Open **`glass-installer.jar`** (`java -jar glass-installer.jar`).
2. Select **Dedicated Server**.
3. Pick your **Glass Version** and choose an empty folder for your server (default: `./glass-server`).
4. Click **Install Glass**.

### Headless / CLI Server Install (Linux, VPS, SSH)

Run the installer directly over SSH—no display server is required:

```bash
java -jar glass-installer.jar --server --dir ./glass-server --version latest
```

### Generated Server Files

| File / Folder | Purpose |
| --- | --- |
| `glass-server-launch.jar` | Executable launcher JAR with `MANIFEST.MF` classpath (ideal for Pterodactyl and hosting panels) |
| `run.sh` | Startup script for Linux and macOS (auto-detects Java 25+ if available) |
| `run.bat` | Startup script for Windows |
| `user_jvm_args.txt` | Custom JVM arguments such as RAM limits (defaults to `-Xmx4G`) |
| `libraries/` | Vanilla `server.jar` and Glass Maven artifacts |
| `mods/` | Folder where you place Glass mod `.jar` files |

### First-Time Server Startup

1. Open `user_jvm_args.txt` and adjust `-Xmx4G` to your preferred memory allocation.
2. Start the server once to generate `eula.txt` and `server.properties`:
   - **Linux / macOS:** `./run.sh`
   - **Windows:** `run.bat`
3. Open `eula.txt` and change `eula=false` to `eula=true`.
4. Run `./run.sh` (or `run.bat`) again to boot your Glass server.

### Hosting Panels (Pterodactyl / Custom Startup)

Point your panel's server JAR setting to **`glass-server-launch.jar`** using Java 25 and include `--enable-native-access=ALL-UNNAMED`:

```bash
java -Xmx4G --enable-native-access=ALL-UNNAMED -jar glass-server-launch.jar nogui
```
````

### Installer CLI Reference

````markdown
All flags supported by `glass-installer.jar`:

| Flag | Description |
| --- | --- |
| `--client` | Run headless client installation |
| `--server` | Run headless dedicated server installation |
| `--dir <path>` | Target `.minecraft` or server directory |
| `--version <ver>` | Specific Glass version (e.g., `104.0.0`) or `latest` (default) |
| `--no-profile` | Skip adding/updating the profile in `launcher_profiles.json` (client only) |
| `--maven-url <url>` | Override artifact repository base URL (supports HTTPS and local file URLs) |
| `--versions-url <url>` | Override `versions.json` URL (supports HTTPS and local file URLs) |
| `--help`, `-h` | Print CLI usage help and exit |

### System Property Overrides

Override endpoints with JVM properties for local testing:

```bash
java \
  -Dglass.mavenUrl=https://maven.orbinuity.nl \
  -Dglass.versionsUrl=https://data.orbinuity.nl/glass/versions.json \
  -jar glass-installer.jar
```
````

## Installing Mods

```markdown
Glass loads mods automatically from the `mods/` directory inside your game or server folder (or a custom directory passed via `--modsDir <path>`).

### Adding Mods

1. Download compatible Glass mod `.jar` files matching your Minecraft and Glass version.
2. Place the `.jar` files into the `mods/` folder:
   - **Client:** `<minecraft-dir>/mods/`
   - **Dedicated Server:** `<server-dir>/mods/`
3. Restart the client or server.

### Built-in Mod Manager (`glassapi`)

- **`glassapi`** is bundled directly inside `glass-loader` and is always enabled—you do not need to install it separately.
- Open the **Glass** button on the Title Screen or Pause Screen to browse installed mods, view descriptions/websites/errors, toggle mods on or off, hot-reload mods, or toggle the **Edit** button used by the visual Menu Editor.
- Toggling mods that register blocks, items, or other game registry entries requires a full game restart to take effect.

### Configuration Files

| File Path | Purpose |
| --- | --- |
| `config/glass/disabled_mods.json` | List of disabled `modId`s managed by `GlassModConfig` |
| `config/glass/menus/<screenId>.json` | Saved custom layouts from the visual Menu Editor |
| `config/glassapi/settings.json` | Glass API settings (such as `editButtonEnabled`) |

### First-Launch Patch Cache (`.glass/cache/`)

On the first launch after installing or updating Glass, `glass-wrapper` applies the GDIFF patches to the clean vanilla Minecraft JAR and stores the result in `.glass/cache/`. Every launch after that reuses the verified cache automatically. If you ever suspect a corrupted cache, stop the game/server, delete `.glass/cache/`, and relaunch to regenerate it cleanly.
```

## Troubleshooting

````markdown
### `UnsupportedClassVersionError` on Startup

If you see an error like:

```text
java.lang.UnsupportedClassVersionError: net/minecraft/server/Main has been compiled by a more recent version of the Java Runtime (class file version 69.0), this version of the Java Runtime only recognizes class file versions up to 61.0
```

Your default `java` command is older than the version required by Minecraft (class file `69.0` = Java 25, `65.0` = Java 21, `61.0` = Java 17). Install **Java 25** (OpenJDK / Temurin) and ensure your launcher, `PATH`, or `run.sh` points to the Java 25 binary.

### Installer Cannot Fetch Versions

- Confirm you have internet access and can open [data.orbinuity.nl/glass/versions.json](https://data.orbinuity.nl/glass/versions.json) in your browser.
- Click **Refresh** in the GUI or check that no firewall or proxy is blocking [data.orbinuity.nl](https://data.orbinuity.nl) or [maven.orbinuity.nl](https://maven.orbinuity.nl).

### Mod Not Loading or Missing Resources

- **Missing `GlassModInitializer`:** Your `@GlassMod` class must implement `GlassModInitializer` (or `Runnable`) for Glass to invoke its initialization methods.
- **Missing `pack.mcmeta`:** Mod JARs **must** contain a valid `pack.mcmeta` at the JAR root (`src/main/resources/pack.mcmeta`), otherwise Glass skips mounting `assets/` and `data/` packs and logs `Skipped Glass ... pack (missing or invalid pack.mcmeta)`.
- **Duplicate `modId` or Missing Dependency:** Check `logs/latest.log` for `Found mods:` and any `(Error: ...)` status entries, or open the in-game **Glass** mods screen to see the exact error message.

### Client Crashes on Dedicated Server (`NoClassDefFoundError`)

If a mod crashes a dedicated server with `NoClassDefFoundError` referencing `net.minecraft.client.*` or `nl.orbinuity.glass.gui.*`, client-only classes were referenced from common code. Move all client references into a separate class invoked exclusively from `onInitializeClient()`.

### Dedicated Server Stops Immediately on First Run

Minecraft requires accepting the EULA before a dedicated server will start. Open `eula.txt` in your server folder, set `eula=true`, save, and run `./run.sh` or `run.bat` again.
````

## 104.x.x

### 104.0.x

```markdown
Mod developer documentation for the **Glass `104.0.x`** release line targeting Minecraft `26.3`.

### Current Release

| Property | Value |
| --- | --- |
| **Glass Version** | `104.0.0` |
| **Minecraft Version** | `26.3` |
| **Java Runtime** | Java 25 (mods & game), Java 17+ (wrapper & installer) |
| **Maven Repository** | [maven.orbinuity.nl](https://maven.orbinuity.nl) |
| **Version Metadata** | [data.orbinuity.nl/glass/versions.json](https://data.orbinuity.nl/glass/versions.json) |
```

#### Getting Started

##### Requirements

```markdown
Before setting up a Glass `104.0.x` mod workspace, install the following tools:

- **Java 25 JDK:** Required to compile and run Minecraft `26.3` and Glass mods.
- **Gradle 9+:** Recommended via the Gradle Wrapper (`./gradlew`).
- **IDE:** IntelliJ IDEA or any Java IDE with Gradle support.
- **Glass Universal Installer (`glass-installer.jar`):** Useful for testing your compiled mod in a standard client or dedicated server environment.
```

##### Project Setup

````markdown
Configure your `build.gradle` to pull Glass artifacts from [maven.orbinuity.nl](https://maven.orbinuity.nl) and clean Minecraft dependencies from [piston-maven.moongarden.dev](https://piston-maven.moongarden.dev).

```groovy
plugins {
    id 'java'
}

group = 'com.example'
version = '1.0.0'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

repositories {
    mavenCentral()
    maven {
        name = 'Orbinuity'
        url = 'https://maven.orbinuity.nl'
    }
    maven {
        name = 'Mojang Mirror'
        url = 'https://piston-maven.moongarden.dev'
    }
}

dependencies {
    compileOnly 'nl.orbinuity.glass:glass-loader:104.0.0'
    compileOnly 'net.minecraft:client:26.3'
}

tasks.withType(JavaCompile).configureEach {
    options.encoding = 'UTF-8'
    options.release = 25
}
```

### Recommended Directory Layout

```text
my-glass-mod/
├── build.gradle
├── settings.gradle
└── src/main/
    ├── java/com/example/mymod/
    │   ├── MyMod.java
    │   ├── MyModClient.java
    │   ├── MyModServer.java
    │   └── registry/
    │       ├── ModBlocks.java
    │       └── ModItems.java
    └── resources/
        ├── glass.mod.json        (optional: fast entrypoint discovery)
        ├── pack.mcmeta           (required if shipping assets/ or data/)
        ├── pack.png              (mod icon referenced by modIconPath)
        ├── assets/mymod/
        │   ├── lang/en_us.json
        │   └── textures/
        └── data/mymod/
            ├── advancement/
            ├── loot_table/
            └── recipe/
```
````

##### Creating Your First Mod

````markdown
Annotate your main mod class with `@GlassMod` and implement `GlassModInitializer`. `GlassBootstrap` discovers the class, instantiates it via its public no-arg constructor, and calls the appropriate lifecycle methods.

```java
package com.example.mymod;

import nl.orbinuity.glass.GlassMod;
import nl.orbinuity.glass.GlassModInitializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@GlassMod(
        modId = MyMod.MODID,
        modName = "My Mod",
        modVersion = "1.0.0",
        modIconPath = "pack.png",
        modDescription = "An example Glass mod.",
        modWebsite = "https://example.com/mymod",
        depends = {},
        loadAfter = {}
)
public class MyMod implements GlassModInitializer {
    public static final String MODID = "mymod";
    public static final Logger LOGGER = LoggerFactory.getLogger("My Mod");

    @Override
    public void onInitialize() {
        LOGGER.info("MyMod common initialization!");
    }

    @Override
    public void onInitializeClient() {
        MyModClient.init();
    }

    @Override
    public void onInitializeServer() {
        MyModServer.init();
    }
}
```

### `@GlassMod` Annotation Fields

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `modId` | Yes | — | Unique lowercase alphanumeric identifier (no spaces). Must match `assets/<modId>/` and `data/<modId>/`. |
| `modName` | Yes | — | Human-readable display name shown in the Mods screen and Menu Editor. |
| `modVersion` | Yes | — | Mod version string (e.g., `"1.0.0"`). |
| `modIconPath` | Yes | — | Path to a PNG icon inside your JAR (e.g., `"pack.png"` or `"assets/mymod/icon.png"`). |
| `modDescription` | Yes | — | Description shown in the in-game Mods screen (supports `\n` line breaks). |
| `modWebsite` | No | `""` | Optional URL shown as a clickable button in the Mods screen. |
| `depends` | No | `{}` | Hard dependencies (`modId`s). If any dependency is missing or disabled, your mod will not load and an error is recorded. |
| `loadAfter` | No | `{}` | Soft ordering hints (`modId`s). If present and enabled, those mods initialize before yours. |

### `GlassModInitializer` Lifecycle

| Method | When It Runs |
| --- | --- |
| `onInitialize()` | Always called first on **both** Client and Dedicated Server. Register blocks, items, events, and networking here. |
| `onInitializeClient()` | Called immediately after `onInitialize()` on the **Client** only (`GlassEnvironment.isClient()`). |
| `onInitializeServer()` | Called immediately after `onInitialize()` on a **Dedicated Server** only (`GlassEnvironment.isServer()`). |

*(Note: A `@GlassMod` class that implements `Runnable` instead of `GlassModInitializer` will have `run()` invoked.)*

### Fast Discovery with `glass.mod.json` (Optional)

By default, Glass scans all classes in your mod JAR for `@GlassMod`. To speed up startup—especially for large mods—add a `glass.mod.json` file to `src/main/resources/`:

```json
{
  "entrypoint": "com.example.mymod.MyMod"
}
```

For multiple entrypoints in one JAR, use an array:

```json
{
  "entrypoints": [
    "com.example.mymod.MyMod",
    "com.example.mymod.MyAddon"
  ]
}
```
````

#### Architecture

##### Runtime Patching and Bootstrapping

```markdown
Glass separates Mojang's game files from loader and mod code at every stage of startup:

1. **Launcher Invocation:** The Minecraft Launcher, Prism Launcher, or `glass-server-launch.jar` starts `glass-wrapper` (`nl.orbinuity.glass.wrapper.Main` on client, `nl.orbinuity.glass.wrapper.ServerMain` on dedicated server).
2. **Classpath Discovery:** `glass-wrapper` locates the clean vanilla Minecraft JAR, `glass-loader`, and the side-appropriate `glass-patches` archive (`client` or `server`).
3. **GDIFF Patching & Caching:** On first run, `glass-wrapper` applies the `.gdiff` patches to the clean vanilla JAR and caches the patched JAR in `.glass/cache/`. On subsequent launches, it validates the cache stamp and boots in milliseconds.
4. **Isolated ClassLoader:** `glass-wrapper` creates `GlassGameLoader` with the cached patched JAR, `glass-loader`, and game libraries, then invokes Minecraft's `Main`.
5. **Mod Discovery & Dependency Sorting:** During `Bootstrap.bootStrap()`, `GlassBootstrap.bootstrap()` loads `disabled_mods.json`, clears previous event/menu/tab/network registrations, discovers `@GlassMod` classes from `nl.orbinuity.glassapi` and `mods/*.jar` (using `glass.mod.json` if present), validates `depends`, and topologically sorts enabled mods by `depends` and `loadAfter`.
6. **Registry Unfreeze & Mod Init:** `Glass.loadMods()` unfreezes every `BuiltInRegistries.REGISTRY`, instantiates each enabled mod, runs `onInitialize()` followed by `onInitializeClient()` or `onInitializeServer()`, and re-freezes all registries in a `finally` block.
7. **Pack Mounting:** On client, `Glass.loadModClientResources()` attaches mod JARs to the `PackRepository` and orders Glass packs above vanilla. On server, data packs are attached and ordered above vanilla during server startup/reload.
```

##### Client and Server Separation

````markdown
A single mod JAR runs on both clients and dedicated servers, so referencing client-only Minecraft classes (such as `Minecraft`, `Screen`, `KeyMapping`, or `GlassMenus`) inside common code will throw `NoClassDefFoundError` on dedicated servers.

### Checking the Runtime Side

Use `nl.orbinuity.glass.GlassEnvironment` anywhere in common code:

```java
import nl.orbinuity.glass.GlassEnvironment;

if (GlassEnvironment.isClient()) {
    // Client-side logic (integrated server + client)
}
if (GlassEnvironment.isServer()) {
    // Dedicated server only
}
GlassEnvironment.Side side = GlassEnvironment.getSide(); // CLIENT or SERVER
```

### Isolating Client Code

Delegate all client-only registration (menus, keybinds, render events) to a dedicated helper class invoked only from `onInitializeClient()`:

```java
package com.example.mymod;

import nl.orbinuity.glass.gui.GlassMenus;

public final class MyModClient {
    private MyModClient() {}

    public static void init() {
        // Safe to reference client screens, GlassKeyMappings, Client*Events, and GlassMenus here
    }
}
```

### How `@GlassMod` Resolution Works

API helpers such as `GlassMenus` automatically resolve the calling mod's `@GlassMod` annotation in three steps:

1. Direct `@GlassMod` annotation on the immediate caller class.
2. Walking up the call stack via `StackWalker` (for example, from `MyModClient.init()` back to `MyMod.onInitializeClient()`).
3. Matching the caller's package against registered `@GlassMod` packages in `GlassBootstrap.glassMods`.

Keep your client helper class inside your mod's base package (or a sub-package) so ownership resolves reliably even from lambdas or deferred callbacks.
````

##### Repositories and Artifacts

```markdown
All official Glass `104.0.0` artifacts include `.pom`, `.sha1`, and `.sha256` checksum files alongside `maven-metadata.xml` on [maven.orbinuity.nl](https://maven.orbinuity.nl).

### Maven Coordinates (`104.0.0`)

| Artifact | Maven Coordinate | Purpose |
| --- | --- | --- |
| **Loader** | `nl.orbinuity.glass:glass-loader:104.0.0` | Mod loader, `GlassBootstrap`, `GlassRegister`, `GlassEvent`, `GlassNetworking`, `GlassMenus`, `GlassKeyMappings`, `GlassCreativeTabs`, and built-in `glassapi` |
| **Wrapper** | `nl.orbinuity.glass:glass-wrapper:104.0.0` | Runtime GDIFF patcher and `Main` / `ServerMain` entrypoints (Java 17+) |
| **Client Patches** | `nl.orbinuity.glass:glass-patches:104.0.0:client` | W3C GDIFF patch bundle + `manifest.tsv` for vanilla client |
| **Server Patches** | `nl.orbinuity.glass:glass-patches:104.0.0:server` | W3C GDIFF patch bundle + `manifest.tsv` for vanilla server |
```

#### Mod Features

##### Registries and Content

````markdown
Glass automatically unfreezes all `BuiltInRegistries` during `Glass.loadMods()` and re-freezes them immediately afterward. Register all blocks, items, entities, and other registry objects during `onInitialize()`.

### Method 1: `@GlassModRegister` Annotation (Recommended)

Annotate a holder class with `@GlassModRegister(modId = ..., registryType = ...)` and use `GlassRegister.register` or `GlassRegister.registerWithKey`:

```java
package com.example.mymod.registry;

import com.example.mymod.MyMod;
import net.minecraft.world.item.BlockItem;
import net.minecraft.world.item.Item;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.state.BlockBehaviour;
import nl.orbinuity.glass.GlassModRegister;
import nl.orbinuity.glass.GlassRegister;

@GlassModRegister(modId = MyMod.MODID, registryType = GlassModRegister.RegistryType.BLOCK)
public final class ModBlocks {
    // Passing BlockBehaviour.Properties automatically sets the ResourceKey ID and constructs a Block
    public static final Block RUBY_BLOCK = GlassRegister.register(
            "ruby_block",
            () -> BlockBehaviour.Properties.of().strength(5.0F, 6.0F)
    );

    // Use registerWithKey for custom Block subclasses
    public static final Block CUSTOM_BLOCK = GlassRegister.registerWithKey(
            "custom_block",
            key -> new MyCustomBlock(BlockBehaviour.Properties.of().setId(key))
    );

    public static void init() {}
}
```

```java
package com.example.mymod.registry;

import com.example.mymod.MyMod;
import net.minecraft.world.item.BlockItem;
import net.minecraft.world.item.Item;
import nl.orbinuity.glass.GlassModRegister;
import nl.orbinuity.glass.GlassRegister;

@GlassModRegister(modId = MyMod.MODID, registryType = GlassModRegister.RegistryType.ITEM)
public final class ModItems {
    // Passing Item.Properties automatically sets the ResourceKey ID and constructs an Item
    public static final Item RUBY = GlassRegister.register(
            "ruby",
            () -> new Item.Properties().stacksTo(64)
    );

    // Use registerWithKey for BlockItems or custom Item subclasses
    public static final Item RUBY_BLOCK_ITEM = GlassRegister.registerWithKey(
            "ruby_block",
            key -> new BlockItem(ModBlocks.RUBY_BLOCK, new Item.Properties().setId(key).useBlockDescriptionPrefix())
    );

    public static void init() {}
}
```

Call `ModBlocks.init();` and `ModItems.init();` from `MyMod.onInitialize()` so the static fields initialize while registries are unfrozen.

### Auto-Wrapping Behavior in `GlassRegister.register(...)`

| Supplier Return Type | Automatic Conversion |
| --- | --- |
| `Item.Properties` | `new Item(properties.setId(key))` |
| `BlockBehaviour.Properties` | `new Block(properties.setId(key))` |
| `EntityType.Builder<?>` | `builder.build(key)` |
| Any other object | Registered as-is |

*(If an ID is already registered, `GlassRegister` returns the existing entry instead of throwing.)*

### Method 2: Explicit Registry Overloads

You can also register without `@GlassModRegister` by passing the `Registry<T>` and `modId` explicitly:

```java
Item ruby = GlassRegister.register(BuiltInRegistries.ITEM, MyMod.MODID, "ruby", () -> new Item.Properties());
Block custom = GlassRegister.registerWithKey(BuiltInRegistries.BLOCK, MyMod.MODID, "custom", key -> new MyCustomBlock(BlockBehaviour.Properties.of().setId(key)));
```

### Supported `GlassModRegister.RegistryType` Values

| `RegistryType` | `BuiltInRegistries` Target |
| --- | --- |
| `GAME_EVENT` | `BuiltInRegistries.GAME_EVENT` |
| `SOUND_EVENT` | `BuiltInRegistries.SOUND_EVENT` |
| `FLUID` | `BuiltInRegistries.FLUID` |
| `MOB_EFFECT` | `BuiltInRegistries.MOB_EFFECT` |
| `BLOCK` | `BuiltInRegistries.BLOCK` |
| `ENTITY_TYPE` | `BuiltInRegistries.ENTITY_TYPE` |
| `ITEM` | `BuiltInRegistries.ITEM` |
| `POTION` | `BuiltInRegistries.POTION` |
| `PARTICLE_TYPE` | `BuiltInRegistries.PARTICLE_TYPE` |
| `BLOCK_ENTITY_TYPE` | `BuiltInRegistries.BLOCK_ENTITY_TYPE` |
| `CHUNK_STATUS` | `BuiltInRegistries.CHUNK_STATUS` |
| `MENU` | `BuiltInRegistries.MENU` |
| `RECIPE_TYPE` | `BuiltInRegistries.RECIPE_TYPE` |
| `RECIPE_SERIALIZER` | `BuiltInRegistries.RECIPE_SERIALIZER` |
| `ATTRIBUTE` | `BuiltInRegistries.ATTRIBUTE` |
| `CREATIVE_MODE_TAB` | `BuiltInRegistries.CREATIVE_MODE_TAB` |
| `DATA_COMPONENT_TYPE` | `BuiltInRegistries.DATA_COMPONENT_TYPE` |
| `COMMAND_ARGUMENT_TYPE` | `BuiltInRegistries.COMMAND_ARGUMENT_TYPE` |
| `STAT_TYPE` | `BuiltInRegistries.STAT_TYPE` |
| `VILLAGER_TYPE` | `BuiltInRegistries.VILLAGER_TYPE` |
| `VILLAGER_PROFESSION` | `BuiltInRegistries.VILLAGER_PROFESSION` |
| `MEMORY_MODULE_TYPE` | `BuiltInRegistries.MEMORY_MODULE_TYPE` |
| `SENSOR_TYPE` | `BuiltInRegistries.SENSOR_TYPE` |
````

##### Creative Mode Tabs

````markdown
Use `nl.orbinuity.glass.registry.GlassCreativeTabs` during `onInitialize()` to append items or custom `ItemStack`s to vanilla or modded creative mode tabs.

```java
import com.example.mymod.registry.ModItems;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraft.world.item.ItemStack;
import nl.orbinuity.glass.registry.GlassCreativeTabs;

// Add one or more ItemLike entries (Items or Blocks)
GlassCreativeTabs.addItems(CreativeModeTabs.INGREDIENTS, ModItems.RUBY);
GlassCreativeTabs.addItems(CreativeModeTabs.BUILDING_BLOCKS, ModItems.RUBY_BLOCK_ITEM);

// Add pre-configured ItemStacks (copied automatically)
ItemStack specialStack = new ItemStack(ModItems.RUBY, 16);
GlassCreativeTabs.addStacks(CreativeModeTabs.COMBAT, specialStack);

// Dynamic populator callback
GlassCreativeTabs.addPopulator(CreativeModeTabs.TOOLS_AND_UTILITIES, output -> {
    output.accept(ModItems.RUBY);
    output.accept(new ItemStack(ModItems.RUBY_BLOCK_ITEM));
});
```
````

##### Events

````markdown
Glass provides a typed, priority-ordered event bus (`nl.orbinuity.glass.event.GlassEvent`) covering server lifecycle, worlds, players, blocks, entities, client lifecycle, input, and rendering.

### Registering Listeners

```java
import nl.orbinuity.glass.event.EventPriority;
import nl.orbinuity.glass.event.ServerPlayerEvents;

// Standard registration (EventPriority.NORMAL, skips cancelled events)
Runnable unsubscribe = ServerPlayerEvents.JOIN.register(event -> {
    event.player().sendSystemMessage(Component.literal("Welcome!"));
});

// With priority (HIGHEST -> HIGH -> NORMAL -> LOW -> LOWEST)
ServerPlayerEvents.CHAT.register(EventPriority.HIGH, event -> {
    if (event.rawMessage().contains("forbidden")) {
        event.cancel();
    }
});

// Receive even if an earlier listener cancelled the event
ServerPlayerEvents.CHAT.register(EventPriority.LOWEST, true, event -> {
    if (event.isCancelled()) {
        // Observe cancelled chat
    }
});

// Unregister later using the returned handle
unsubscribe.run();
```

### Priorities & Cancellation

- **`EventPriority`:** `HIGHEST`, `HIGH`, `NORMAL`, `LOW`, `LOWEST` (executed in that order).
- **`CancellableEvent`:** Cancellable event classes extend `CancellableEvent` and expose `cancel()`, `setCancelled(boolean)`, and `isCancelled()`.
- **Custom Mod Events:** Create your own event bus with `public static final GlassEvent<MyEvent> MY_EVENT = GlassEvent.create();` and fire it via `MY_EVENT.post(event)` or `MY_EVENT.postCancelled(() -> new MyEvent(...))`.
````

###### Server Lifecycle Events

````markdown
`nl.orbinuity.glass.event.ServerLifecycleEvents` fires for server startup/shutdown, ticks, world saves, datapack reloads, and Brigadier commands.

| Event Field | Payload Type | Cancellable | Payload Accessors |
| --- | --- | --- | --- |
| `STARTING` | `ServerState` | No | `server()` |
| `STARTED` | `ServerState` | No | `server()` |
| `STOPPING` | `ServerState` | No | `server()` |
| `STOPPED` | `ServerState` | No | `server()` |
| `TICK_START` | `Tick` | No | `server()` |
| `TICK_END` | `Tick` | No | `server()` |
| `SAVE_START` | `Save` | No | `server()`, `suppressLog()`, `flush()`, `force()` |
| `SAVE_END` | `Save` | No | `server()`, `suppressLog()`, `flush()`, `force()` |
| `DATAPACK_RELOAD_START` | `DatapackReload` | No | `server()` |
| `DATAPACK_RELOAD_END` | `DatapackReload` | No | `server()` |
| `REGISTER_COMMANDS` | `RegisterCommands` | No | `dispatcher()`, `buildContext()`, `environment()` |
| `COMMAND_EXECUTE` | `CommandExecute` | Yes | `parseResults()`, `source()`, `command()` |

### Example: Registering a Custom Command

```java
import net.minecraft.commands.Commands;
import net.minecraft.network.chat.Component;
import nl.orbinuity.glass.event.ServerLifecycleEvents;

ServerLifecycleEvents.REGISTER_COMMANDS.register(event -> {
    event.dispatcher().register(
        Commands.literal("hello")
            .executes(ctx -> {
                ctx.getSource().sendSuccess(() -> Component.literal("Hello from Glass!"), false);
                return 1;
            })
    );
});
```
````

###### Server World Events

```markdown
`nl.orbinuity.glass.event.ServerWorldEvents` fires for level/chunk lifecycle, explosions, weather changes, and loot table loading.

| Event Field | Payload Type | Cancellable | Payload Accessors & Mutators |
| --- | --- | --- | --- |
| `LEVEL_LOAD` | `LevelState` | No | `server()`, `level()` |
| `LEVEL_UNLOAD` | `LevelState` | No | `server()`, `level()` |
| `LEVEL_TICK_START` | `LevelTick` | No | `level()` |
| `LEVEL_TICK_END` | `LevelTick` | No | `level()` |
| `CHUNK_LOAD` | `Chunk` | No | `level()`, `chunk()` |
| `CHUNK_UNLOAD` | `Chunk` | No | `level()`, `chunk()` |
| `CHUNK_SAVE` | `Chunk` | No | `level()`, `chunk()` |
| `EXPLOSION_START` | `ExplosionStart` | Yes | `level()`, `explosion()` |
| `EXPLOSION_DETONATE` | `ExplosionDetonate` | No | `level()`, `explosion()`, `affectedBlocks()`, `affectedEntities()` |
| `WEATHER_CHANGE` | `WeatherChange` | Yes | `level()`, `isRaining()`, `setRaining(boolean)`, `isThundering()`, `setThundering(boolean)` |
| `LOOT_TABLE_LOAD` | `LootTableLoad` | No | `id()`, `table()`, `setTable(LootTable)` |
```

###### Server Player Events

```markdown
`nl.orbinuity.glass.event.ServerPlayerEvents` fires for player connections, ticks, chat, interactions, inventory, XP, menus, anvils, trades, and advancements.

| Event Field | Payload Type | Cancellable | Payload Accessors & Mutators |
| --- | --- | --- | --- |
| `JOIN` | `Connection` | No | `player()` |
| `LEAVE` | `Connection` | No | `player()` |
| `RESPAWN` | `Respawn` | No | `oldPlayer()`, `newPlayer()`, `alive()` |
| `DATAPACK_SYNC` | `DatapackSync` | No | `player()`, `joined()` |
| `TICK_START` | `Tick` | No | `player()` |
| `TICK_END` | `Tick` | No | `player()` |
| `CHAT` | `Chat` | Yes | `player()`, `rawMessage()`, `message()`, `setMessage(Component)` |
| `GAME_MODE_CHANGE` | `GameModeChange` | Yes | `player()`, `oldGameMode()`, `newGameMode()` |
| `GAME_MODE_CHANGED` | `GameModeChanged` | No | `player()`, `oldGameMode()`, `newGameMode()` |
| `CHANGE_LEVEL` | `ChangeLevel` | No | `player()`, `oldLevel()`, `newLevel()` |
| `ATTACK_ENTITY` | `AttackEntity` | Yes | `player()`, `target()` |
| `INTERACT_ENTITY` | `InteractEntity` | Yes | `player()`, `target()`, `hand()`, `location()` |
| `USE_ITEM` | `UseItem` | Yes | `level()`, `player()`, `hand()`, `itemStack()` |
| `USED_ITEM` | `UsedItem` | No | `level()`, `player()`, `hand()`, `resultStack()`, `result()` |
| `ITEM_USE_FINISH` | `ItemUseFinish` | No | `player()`, `originalStack()`, `resultStack()`, `setResultStack(ItemStack)` |
| `DROP_ITEM` | `DropItem` | Yes | `player()`, `itemStack()`, `dropAll()` |
| `ITEM_PICKUP` | `ItemPickup` | Yes | `player()`, `itemEntity()`, `itemStack()` |
| `ITEM_PICKED_UP` | `ItemPickedUp` | No | `player()`, `itemEntity()`, `itemStack()` |
| `CRAFT_ITEM` | `CraftItem` | No | `player()`, `craftedStack()` |
| `BREAK_SPEED` | `BreakSpeed` | No | `player()`, `state()`, `originalSpeed()`, `newSpeed()`, `setNewSpeed(float)` |
| `XP_CHANGE` | `XpChange` | Yes | `player()`, `amount()`, `setAmount(int)` |
| `SLEEP` | `Sleep` | Yes | `player()`, `bedPos()` |
| `WAKE` | `Wake` | No | `player()`, `resetSleepTimer()`, `updateLevelList()` |
| `OPEN_MENU` | `OpenMenu` | Yes | `player()`, `provider()` |
| `CLOSE_MENU` | `CloseMenu` | No | `player()`, `menu()` |
| `ANVIL_UPDATE` | `AnvilUpdate` | Yes | `player()`, `left()`, `right()`, `itemName()`, `output()`, `setOutput(ItemStack)`, `cost()`, `setCost(int)`, `materialCost()`, `setMaterialCost(int)` |
| `VILLAGER_TRADE` | `VillagerTrade` | No | `player()`, `merchant()`, `offer()` |
| `ADVANCEMENT_EARNED` | `AdvancementEarned` | No | `player()`, `advancement()` |
```

###### Server Block Events

```markdown
`nl.orbinuity.glass.event.ServerBlockEvents` fires for block breaking, placing, interaction, farmland trampling, crop growth, and bonemeal.

| Event Field | Payload Type | Cancellable | Payload Accessors & Mutators |
| --- | --- | --- | --- |
| `START_DESTROY` | `StartDestroy` | Yes | `level()`, `player()`, `pos()`, `state()`, `direction()` |
| `DESTROY_PROGRESS` | `DestroyProgress` | No | `level()`, `player()`, `pos()`, `state()`, `stage()`, `progress()` |
| `STOP_DESTROY` | `StopDestroy` | No | `level()`, `player()`, `pos()`, `state()`, `progress()` |
| `ABORT_DESTROY` | `AbortDestroy` | No | `level()`, `player()`, `pos()`, `state()` |
| `BREAK` | `Break` | Yes | `level()`, `player()`, `pos()`, `state()` |
| `BROKEN` | `Broken` | No | `level()`, `player()`, `pos()`, `state()` |
| `PLACE` | `Place` | Yes | `level()`, `player()`, `pos()`, `placedState()`, `setPlacedState(BlockState)`, `replacedState()`, `context()` |
| `PLACED` | `Placed` | No | `level()`, `player()`, `pos()`, `placedState()`, `itemStack()` |
| `USE` | `Use` | Yes | `level()`, `player()`, `hand()`, `hitResult()`, `state()`, `itemStack()` |
| `USE_ITEM_ON` | `UseItemOn` | Yes | `level()`, `player()`, `hand()`, `hitResult()`, `state()`, `itemStack()` |
| `USED` | `Used` | No | `level()`, `player()`, `hand()`, `hitResult()`, `state()`, `itemStack()`, `result()` |
| `FARMLAND_TRAMPLE` | `FarmlandTrample` | Yes | `level()`, `pos()`, `state()`, `fallDistance()`, `entity()` |
| `CROP_GROW` | `CropGrow` | Yes | `level()`, `pos()`, `oldState()`, `newState()`, `setNewState(BlockState)` |
| `BONEMEAL_USE` | `BonemealUse` | Yes | `level()`, `player()`, `pos()`, `state()`, `stack()` |
```

###### Server Entity Events

```markdown
`nl.orbinuity.glass.event.ServerEntityEvents` fires for entity spawning, combat, healing, status effects, equipment, movement, projectiles, and item expiration.

| Event Field | Payload Type | Cancellable | Payload Accessors & Mutators |
| --- | --- | --- | --- |
| `SPAWN` | `Spawn` | Yes | `level()`, `entity()` |
| `LOAD` | `EntityState` | No | `level()`, `entity()` |
| `UNLOAD` | `EntityState` | No | `level()`, `entity()` |
| `DAMAGE` | `Damage` | Yes | `level()`, `entity()`, `source()`, `originalAmount()`, `amount()`, `setAmount(float)` |
| `DAMAGED` | `Damaged` | No | `level()`, `entity()`, `source()`, `amount()` |
| `ALLOW_DEATH` | `AllowDeath` | Yes | `entity()`, `source()` |
| `DEATH` | `Death` | No | `entity()`, `source()` |
| `HEAL` | `Heal` | Yes | `entity()`, `originalAmount()`, `amount()`, `setAmount(float)` |
| `EFFECT_ADD` | `EffectAdd` | Yes | `entity()`, `effect()`, `source()` |
| `EFFECT_REMOVE` | `EffectRemove` | Yes | `entity()`, `effect()` |
| `EQUIPMENT_CHANGE` | `EquipmentChange` | No | `entity()`, `slot()`, `from()`, `to()` |
| `JUMP` | `Jump` | No | `entity()` |
| `FALL` | `Fall` | Yes | `entity()`, `distance()`, `setDistance(double)`, `damageMultiplier()`, `setDamageMultiplier(float)` |
| `MOB_SET_TARGET` | `MobSetTarget` | Yes | `mob()`, `oldTarget()`, `newTarget()`, `setNewTarget(LivingEntity)` |
| `PROJECTILE_IMPACT` | `ProjectileImpact` | Yes | `projectile()`, `hitResult()` |
| `ITEM_EXPIRE` | `ItemExpire` | Yes | `itemEntity()`, `extraLifeTicks()`, `setExtraLifeTicks(int)` |
```

###### Client Events

````markdown
All `Client*Events` classes reference client-only Minecraft classes and **must** only be registered from `onInitializeClient()` (via a dedicated client helper class).

### `ClientLifecycleEvents`

| Event Field | Payload Type | Cancellable | Accessors |
| --- | --- | --- | --- |
| `STARTED` | `Client` | No | `client()` |
| `STOPPING` | `Client` | No | `client()` |
| `TICK_START` | `Client` | No | `client()` |
| `TICK_END` | `Client` | No | `client()` |
| `RESOURCES_RELOADED` | `Client` | No | `client()` |
| `PAUSE_CHANGE` | `PauseChange` | No | `client()`, `paused()` |

### `ClientWorldEvents`

| Event Field | Payload Type | Cancellable | Accessors |
| --- | --- | --- | --- |
| `LOAD` | `Level` | No | `level()` |
| `UNLOAD` | `Level` | No | `level()` |
| `TICK_START` | `Level` | No | `level()` |
| `TICK_END` | `Level` | No | `level()` |
| `CHUNK_LOAD` | `Chunk` | No | `level()`, `chunk()` |
| `CHUNK_UNLOAD` | `Chunk` | No | `level()`, `chunk()` |
| `ENTITY_ADD` | `EntityAdd` | No | `level()`, `entity()` |
| `ENTITY_REMOVE` | `EntityRemove` | No | `level()`, `entity()`, `reason()` |

### `ClientPlayerEvents`

| Event Field | Payload Type | Cancellable | Accessors & Mutators |
| --- | --- | --- | --- |
| `JOIN` / `LEAVE` | `Connection` | No | `player()` (nullable) |
| `RESPAWN` | `Respawn` | No | `oldPlayer()`, `newPlayer()` |
| `TICK_START` / `TICK_END` | `Tick` | No | `player()` |
| `CHAT_SEND` | `ChatSend` | Yes | `player()`, `message()`, `setMessage(String)` |
| `CHAT_RECEIVE` | `ChatReceive` | Yes | `message()`, `setMessage(Component)`, `overlay()` |
| `ATTACK_ENTITY` | `AttackEntity` | Yes | `player()`, `target()` |
| `INTERACT_ENTITY` | `InteractEntity` | Yes | `player()`, `target()`, `hand()`, `location()` |
| `ATTACK_BLOCK` | `AttackBlock` | Yes | `level()`, `player()`, `pos()`, `direction()`, `state()` |
| `USE_BLOCK` | `UseBlock` | Yes | `level()`, `player()`, `hand()`, `hitResult()`, `state()`, `itemStack()` |
| `USE_ITEM` | `UseItem` | Yes | `level()`, `player()`, `hand()`, `itemStack()` |
| `ITEM_TOOLTIP` | `ItemTooltip` | No | `itemStack()`, `context()`, `player()`, `flag()`, `lines()` (mutable `List<Component>`) |

### `ClientInputEvents`

| Event Field | Payload Type | Cancellable | Accessors & Mutators |
| --- | --- | --- | --- |
| `KEY` | `Key` | Yes | `window()`, `key()`, `scancode()`, `action()`, `modifiers()` |
| `CHAR_TYPED` | `CharTyped` | Yes | `window()`, `codePoint()`, `modifiers()` |
| `MOUSE_BUTTON` | `MouseButton` | Yes | `window()`, `button()`, `action()`, `modifiers()` |
| `MOUSE_SCROLL` | `MouseScroll` | Yes | `window()`, `deltaX()`, `deltaY()` |
| `MOUSE_MOVE` | `MouseMove` | No | `window()`, `x()`, `y()`, `deltaX()`, `deltaY()` |
| `CLICK_INPUT` | `ClickInput` | Yes | `type()` (`ATTACK`, `USE`, `PICK_BLOCK`), `hand()`, `shouldSwingHand()`, `setSwingHand(boolean)` |
| `MOVEMENT_INPUT_UPDATE` | `MovementInputUpdate` | No | `player()` |

### `ClientRenderEvents`

| Event Field | Payload Type | Cancellable | Accessors & Mutators |
| --- | --- | --- | --- |
| `HUD_PRE` | `HudPre` | Yes | `graphics()`, `deltaTracker()` |
| `HUD_POST` | `HudPost` | No | `graphics()`, `deltaTracker()` |
| `HUD_LAYER_PRE` | `HudLayerPre` | Yes | `layer()` (`HudLayer`), `graphics()`, `deltaTracker()` |
| `HUD_LAYER_POST` | `HudLayerPost` | No | `layer()` (`HudLayer`), `graphics()`, `deltaTracker()` |
| `SCREEN_OPEN` | `ScreenOpen` | Yes | `oldScreen()`, `newScreen()`, `setNewScreen(Screen)` |
| `SCREEN_INIT_PRE` / `SCREEN_INIT_POST` | `ScreenInit` | No | `screen()`, `width()`, `height()` |
| `SCREEN_RENDER_PRE` | `ScreenRenderPre` | Yes | `screen()`, `graphics()`, `mouseX()`, `mouseY()`, `partialTick()` |
| `SCREEN_RENDER_POST` | `ScreenRenderPost` | No | `screen()`, `graphics()`, `mouseX()`, `mouseY()`, `partialTick()` |
| `SCREEN_CLOSE` | `ScreenClose` | No | `screen()` |
| `LEVEL_RENDER_START` / `LEVEL_RENDER_END` | `LevelRender` | No | `levelRenderer()`, `camera()`, `deltaTracker()` |
| `BLOCK_OUTLINE` | `BlockOutline` | Yes | `levelRenderer()`, `camera()`, `hitResult()`, `pos()`, `state()` |
| `COMPUTE_FOV` | `ComputeFov` | No | `camera()`, `partialTick()`, `fov()`, `setFov(float)` |
| `COMPUTE_CAMERA` | `ComputeCamera` | No | `camera()`, `partialTick()`, `yaw()`, `setYaw(float)`, `pitch()`, `setPitch(float)`, `roll()`, `setRoll(float)` |
| `PLAY_SOUND` | `PlaySound` | Yes | `sound()`, `setSound(SoundInstance)` |

**`ClientRenderEvents.HudLayer` values:** `CAMERA_OVERLAYS`, `CROSSHAIR`, `HOTBAR`, `ARMOR`, `HEALTH`, `FOOD`, `AIR`, `VEHICLE_HEALTH`, `EFFECTS`, `BOSS_OVERLAY`, `SLEEP_OVERLAY`, `DEMO_OVERLAY`, `SCOREBOARD`, `OVERLAY_MESSAGE`, `TITLE`, `CHAT`, `TAB_LIST`, `SUBTITLES`, `DEBUG_OVERLAY`.

### Example: Appending an Item Tooltip

```java
import net.minecraft.ChatFormatting;
import net.minecraft.network.chat.Component;
import nl.orbinuity.glass.event.ClientPlayerEvents;

ClientPlayerEvents.ITEM_TOOLTIP.register(event -> {
    if (event.itemStack().is(ModItems.RUBY)) {
        event.lines().add(Component.literal("Sparkles faintly").withStyle(ChatFormatting.RED));
    }
});
```
````

##### Networking

````markdown
`nl.orbinuity.glass.network.GlassNetworking` wraps Minecraft's `CustomPacketPayload` and `StreamCodec<RegistryFriendlyByteBuf, T>` for client-to-server (C2S) and server-to-client (S2C) packets.

### 1. Define a Payload Record

```java
package com.example.mymod.network;

import com.example.mymod.MyMod;
import net.minecraft.network.RegistryFriendlyByteBuf;
import net.minecraft.network.codec.ByteBufCodecs;
import net.minecraft.network.codec.StreamCodec;
import net.minecraft.network.protocol.common.custom.CustomPacketPayload;
import net.minecraft.resources.Identifier;

public record PingPayload(String message) implements CustomPacketPayload {
    public static final Type<PingPayload> TYPE =
            new Type<>(Identifier.fromNamespaceAndPath(MyMod.MODID, "ping"));

    public static final StreamCodec<RegistryFriendlyByteBuf, PingPayload> CODEC =
            StreamCodec.composite(
                    ByteBufCodecs.STRING_UTF8, PingPayload::message,
                    PingPayload::new
            );

    @Override
    public Type<? extends CustomPacketPayload> type() {
        return TYPE;
    }
}
```

### 2. Register Handlers

Register codecs on **both** client and server (for example, in `onInitialize()`), so both sides know how to encode and decode packets:

```java
import nl.orbinuity.glass.network.GlassNetworking;

// Client -> Server
GlassNetworking.registerC2S(PingPayload.TYPE, PingPayload.CODEC, (payload, ctx) -> {
    // ctx.server() is MinecraftServer, ctx.player() is ServerPlayer
    ctx.server().execute(() -> {
        MyMod.LOGGER.info("{} sent: {}", ctx.player().getName().getString(), payload.message());
    });
});

// Server -> Client
GlassNetworking.registerS2C(PingPayload.TYPE, PingPayload.CODEC, payload -> {
    // Runs on the client when received; delegate to a client helper if touching Minecraft.getInstance()
    MyMod.LOGGER.info("Server replied: {}", payload.message());
});
```

### 3. Send Packets

| Method | Direction | Description |
| --- | --- | --- |
| `GlassNetworking.sendToServer(payload)` | Client → Server | Sends a `ServerboundCustomPayloadPacket` if connected on the client. |
| `GlassNetworking.sendToPlayer(serverPlayer, payload)` | Server → Client | Sends a `ClientboundCustomPayloadPacket` to a single player. |
| `GlassNetworking.sendToAll(server, payload)` | Server → Client | Broadcasts a packet to all connected players on the server. |
| `GlassNetworking.sendToDimension(serverLevel, payload)` | Server → Client | Broadcasts a packet to all players in the given `ServerLevel`. |
````

##### Key Mappings

````markdown
Use `nl.orbinuity.glass.client.GlassKeyMappings` inside `onInitializeClient()` to register custom keybindings. Registered mappings are automatically merged into Minecraft's Controls settings screen.

```java
package com.example.mymod;

import com.mojang.blaze3d.platform.InputConstants;
import net.minecraft.client.KeyMapping;
import nl.orbinuity.glass.client.GlassKeyMappings;
import nl.orbinuity.glass.event.ClientLifecycleEvents;
import org.lwjgl.glfw.GLFW;

public final class MyModClient {
    public static KeyMapping OPEN_ABILITY_KEY;

    private MyModClient() {}

    public static void init() {
        OPEN_ABILITY_KEY = GlassKeyMappings.register(new KeyMapping(
                "key.mymod.open_ability",
                InputConstants.Type.KEYSYM,
                GLFW.GLFW_KEY_K,
                KeyMapping.Category.MISC
        ));

        ClientLifecycleEvents.TICK_END.register(event -> {
            while (OPEN_ABILITY_KEY.consumeClick()) {
                // Handle key press
            }
        });
    }
}
```
````

##### Assets and Data Packs

````markdown
Glass automatically detects and mounts standard Minecraft resource and data directories inside your mod JAR, ordered directly above `vanilla` so mod assets/data override vanilla while user resource packs can still override mods.

### Required `pack.mcmeta`

Your mod JAR **must** include a valid `src/main/resources/pack.mcmeta` file. If `pack.mcmeta` is missing or invalid, `GlassBootstrap` skips mounting your mod's resources and data.

```json
{
  "pack": {
    "description": "My Mod Resources & Data",
    "min_format": [1, 0],
    "max_format": [999, 0]
  }
}
```

### Pack Structure

```text
src/main/resources/
├── pack.mcmeta
├── pack.png
├── assets/
│   └── mymod/
│       ├── lang/en_us.json
│       ├── models/
│       └── textures/
└── data/
    └── mymod/
        ├── advancement/
        ├── loot_table/
        └── recipe/
```

### Automatic Pack Registration

- **Client Resources:** Mounted automatically as `glass_client_resources_<jarFileName>` (`PackType.CLIENT_RESOURCES`).
- **Server Data Packs:** Mounted automatically as `glass_server_data_<jarFileName>` (`PackType.SERVER_DATA`).
- **Disabled Mods:** If a mod JAR is disabled in `GlassModConfig`, its resource and data packs are excluded from mounting.

### Triggering Reloads Programmatically

- `Glass.reloadMinecraft()` — reloads singleplayer server (or sends `/reload` if operator) and reloads client resource packs.
- `Glass.reloadClientOnly()` — reloads client resource packs and rebuilds creative tabs.
- `Glass.reloadServer(server, onComplete)` — reloads server data packs on the server thread.
````

##### Menus and Layout Hooks

````markdown
Glass includes a built-in visual **Menu Editor** (`MenuEditorScreen`) and layout API (`nl.orbinuity.glass.gui.GlassMenus` + `MenuLayout`) that lets both mod developers and players customize menus without bytecode patches. Player customizations are saved to `config/glass/menus/<screenId>.json`.

### Adding a Button to a Screen (`registerLayoutHook`)

Register layout hooks inside your client-only initialization class:

```java
package com.example.mymod;

import net.minecraft.client.gui.components.Button;
import net.minecraft.client.gui.screens.TitleScreen;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.Identifier;
import nl.orbinuity.glass.gui.GlassMenus;

public final class MyModClient {
    private MyModClient() {}

    public static void init() {
        GlassMenus.registerLayoutHook(TitleScreen.class, layout -> {
            Button myButton = Button.builder(
                            Component.literal("My Mod"),
                            btn -> { /* open your screen */ }
                    )
                    .bounds(0, 0, 200, 20)
                    .build();

            layout.addMainRow(myButton);
            layout.registerModPaletteWidget("my_button", myButton);
            layout.setWidgetIcon("my_button", Identifier.fromNamespaceAndPath(MyMod.MODID, "icon/my_button"));
        });
    }
}
```

### `GlassMenus` Static API

| Method | Description |
| --- | --- |
| `registerLayoutHook(screenClass, consumer)` | Modifies a screen's `MenuLayout` during init. Returns a `Runnable` to unregister. |
| `registerModButton(screenClass, widgetId, factory)` | Registers a button into the screen's Menu Editor tray/palette without placing it on the screen by default. Returns a `Runnable` to unregister. |
| `registerInitHook(screenClass, consumer)` | Runs a raw callback on the `Screen` instance right after init. |
| `setEditable(screenClass, boolean)` | Force-enables or disables the visual Menu Editor **Edit** button for a specific screen class (container screens, chat, sign, book, and command block screens are excluded by default). |
| `setWidgetIcon(widgetId, sprite)` / `(screenClass, widgetId, sprite, w, h)` | Sets the icon sprite used when a button is moved into a square icon or side slot in the Menu Editor. |
| `setWidgetText(widgetId, component)` / `(screenClass, widgetId, component)` | Overrides the label used when an icon button is moved into a wide text slot. |
| `isEditButtonEnabled()` / `setEditButtonEnabled(boolean)` | Globally checks or toggles the top-right **Edit** button across all screens. |
| `refreshScreens(screenClass)` / `refreshScreen(screen)` | Rebuilds active matching screens on the client thread. |

### `MenuLayout<S>` Key Methods

- **Rows:** `addMainRow(widgets...)`, `insertMainRow(index, rowId, widgets...)`, `addBottomRow(widgets...)`, `getRow(rowId)`, `removeRow(rowId)`
- **Row Slots (`MenuRow`):** `addCenter(w)`, `addLeft(w)`, `addLeftSquare(w)`, `addRight(w)`, `addRightSquare(w)`
- **Special Regions:** `addIcon(widgetId, w)`, `addPinnedWidget(widgetId, w)` (keeps exact coordinates, e.g., corner text), `addFreeWidget(w)`
- **Widget Manipulation:** `registerWidget(id, w)`, `registerModPaletteWidget(id, w)`, `getWidget(id)`, `editWidget(id, consumer)`, `replaceWidget(id, w)`, `removeWidget(id)`
- **Presentation:** `setWidgetIcon(id, sprite, w, h)`, `setWidgetText(id, component)`, `startY(y)`, `rowWidth(w)`, `editable(screenId)`, `nonEditable()`

### Best Practices

- Never import or reference `GlassMenus` or `MenuLayout` inside common or server-only classes.
- Keep your client helper class inside your mod's base package (or a sub-package) so `@GlassMod` ownership resolves reliably.
````

##### Configuration and Mod Control

````markdown
Glass exposes utility classes for locating directories, inspecting loaded mods, and checking mod enable/disable state.

### Directories (`DataUpload`)

```java
import java.io.File;
import nl.orbinuity.glass.DataUpload;

File gameDir = DataUpload.getGameDir(); // Game or server root directory
File modsDir = DataUpload.getModsDir(); // Defaults to <gameDir>/mods, or --modsDir <path>
```

Store your own mod configuration files under `new File(DataUpload.getGameDir(), "config/" + MyMod.MODID + "/")`.

### Mod Enable/Disable State (`GlassModConfig`)

`GlassModConfig` persists disabled mods in `config/glass/disabled_mods.json`:

| Method | Description |
| --- | --- |
| `GlassModConfig.isEnabled(modId)` | Returns `true` if the mod is enabled (or always-enabled). |
| `GlassModConfig.isDisabled(modId)` | Returns `true` if the mod is disabled. |
| `GlassModConfig.setEnabled(modId, boolean)` | Enables or disables a mod and saves `disabled_mods.json`. |
| `GlassModConfig.toggle(modId)` | Toggles a mod's enabled state and returns the new state. |
| `GlassModConfig.registerAlwaysEnabled(modId)` | Marks a mod as always enabled (cannot be disabled in the UI). |
| `GlassModConfig.getDisabledMods()` | Returns an unmodifiable set of disabled `modId`s. |

### Inspecting Discovered Mods (`GlassBootstrap`)

- `GlassBootstrap.glassMods` — all discovered `@GlassMod` classes and metadata.
- `GlassBootstrap.enabledGlassMods` — enabled mods in dependency-resolved load order.
- `GlassBootstrap.getModError(modId)` — returns the error message if a mod failed to load (e.g., missing dependency, duplicate ID, or init exception), or `null`.
````

#### Testing and Packaging

##### Running Client and Server

````markdown
Build your mod JAR with `./gradlew jar` and copy the resulting JAR from `build/libs/` into the `mods/` directory of a Glass client or server installation.

### Required JVM Arguments

Minecraft `26.3` on Java 25 requires native access enabled for unnamed modules:

```bash
--enable-native-access=ALL-UNNAMED
```

### Custom Mods Directory Argument

You can point Minecraft at an alternate mods folder when launching from an IDE or script:

```bash
--modsDir /path/to/test-mods
```

### Wrapper System Property Overrides

When launching directly from an IDE or custom script, `glass-wrapper` automatically scans the classpath, or you can override paths explicitly:

| Property | Purpose |
| --- | --- |
| `-Dglass.side=client\|server` | Force client or server launch mode |
| `-Dglass.cleanJar=<path>` | Explicit path to clean vanilla Minecraft JAR |
| `-Dglass.patchJar=<path>` | Explicit path to `glass-patches` JAR |
| `-Dglass.loaderJar=<path>` | Explicit path to `glass-loader` JAR |
| `-Dglass.cacheDir=<path>` | Override base directory for `.glass/cache/` |
````

##### Packaging and Publishing

```markdown
Before releasing your mod to players, verify the following checklist:

- **Implements `GlassModInitializer`:** Confirm your `@GlassMod` class implements `GlassModInitializer` and has a public no-argument constructor.
- **Valid `pack.mcmeta`:** Include `pack.mcmeta` at the root of your JAR if your mod ships `assets/` or `data/`.
- **No Mojang Classes:** Ensure `net/minecraft/**` and `com/mojang/**` are never packaged inside your mod JAR (`compileOnly` dependencies keep them out automatically).
- **Server Smoke Test:** Boot a clean Glass dedicated server with your mod in `mods/` to confirm no client-only classes (`GlassMenus`, `GlassKeyMappings`, `Client*Events`, `net.minecraft.client.*`) are loaded on the server.
- **Client Smoke Test:** Verify your `glass_client_resources_<jar>` pack mounts, your mod icon/metadata displays in the **Glass** settings screen, and any menu buttons work in the Menu Editor.
- **Version Compatibility:** Document the target Glass version (`104.0.0`) and Minecraft version (`26.3`) alongside your release downloads.
```