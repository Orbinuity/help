# Glass Mod Loader

```markdown
**Glass** is a lightweight Minecraft mod loader built by Orbinuity. Instead of redistributing modified Mojang bytecode, Glass ships clean loader classes (`glass-loader`), a runtime bootstrapper (`glass-wrapper`), and compact W3C GDIFF binary patch bundles (`glass-patches`) applied locally to clean vanilla Minecraft JARs on first launch.

### Key Features

- **Clean Distribution:** Zero Mojang bytecode is bundled in `glass-loader`, `glass-installer.jar`, or your mod JARs.
- **Universal Installer:** A single `glass-installer.jar` installs any Glass version for both Client and Dedicated Server via GUI or headless CLI.
- **Unified Client & Server Mods:** Build a single mod JAR that loads on both clients and dedicated servers.
- **Automatic Resource & Data Mounting:** Mod `assets/` and `data/` directories are mounted automatically at startup.
- **Built-in Glass API:** Includes `glassapi` and `GlassMenus` hooks for title screen and UI customization.

### Official Endpoints

| Purpose | URL |
| --- | --- |
| **Maven Repository** | [maven.orbinuity.nl](https://maven.orbinuity.nl) |
| **Version Metadata** | [data.orbinuity.nl/glass/versions.json](https://data.orbinuity.nl/glass/versions.json) |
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

You can install Glass for the client directly from a terminal without opening a window:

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

You can also override endpoints with JVM properties for local testing:

```bash
java \
  -Dglass.mavenUrl=https://maven.orbinuity.nl \
  -Dglass.versionsUrl=https://data.orbinuity.nl/glass/versions.json \
  -jar glass-installer.jar
```
````

## Installing Mods

```markdown
Glass loads mods automatically from the `mods/` directory inside your game or server folder.

### Adding Mods

1. Download compatible Glass mod `.jar` files matching your Minecraft and Glass version.
2. Place the `.jar` files into the `mods/` folder:
   - **Client:** `<minecraft-dir>/mods/`
   - **Dedicated Server:** `<server-dir>/mods/`
3. Restart the client or server.

### Built-in Mods

- **`glassapi`** is bundled directly inside `glass-loader` and loads automatically—you do not need to install it separately.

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

### Client Crashes or Missing Mod Resources

- Verify the mod targets the same Glass and Minecraft version you installed.
- Check `logs/latest.log` for lines starting with `Starting Glass` and `Found mods:` to confirm your mod was discovered and initialized without errors.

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
    │   └── MyModClient.java
    └── resources/
        ├── assets/mymod/
        └── data/mymod/
```
````

##### Creating Your First Mod

````markdown
Annotate your main mod class with `@GlassMod` so `GlassBootstrap` discovers and initializes it during startup.

```java
package com.example.mymod;

import nl.orbinuity.glass.GlassMod;

@GlassMod(modId = "mymod")
public class MyMod {
    public void onInitialize() {
        System.out.println("MyMod loaded on common/server!");
    }

    public void onInitializeClient() {
        MyModClient.init();
    }
}
```

### Naming Conventions

- Use a lowercase, alphanumeric `modId` (for example, `mymod` or `glassapi`) with no spaces.
- Keep your mod's `assets/<modId>/` and `data/<modId>/` folder names identical to your `modId`.
````

#### Architecture

##### Runtime Patching and Bootstrapping

```markdown
Glass separates Mojang's game files from loader and mod code at every stage of startup:

1. **Launcher Invocation:** The Minecraft Launcher, Prism Launcher, or `glass-server-launch.jar` starts `glass-wrapper` (`nl.orbinuity.glass.wrapper.Main` on client, `nl.orbinuity.glass.wrapper.ServerMain` on dedicated server).
2. **Classpath Discovery:** `glass-wrapper` locates the clean vanilla Minecraft JAR, `glass-loader`, and the side-appropriate `glass-patches` archive (`client` or `server`).
3. **GDIFF Patching & Caching:** On first run, `glass-wrapper` applies the `.gdiff` patches to the clean vanilla JAR and caches the patched JAR in `.glass/cache/`. On subsequent launches, it validates the cache stamp and boots in milliseconds.
4. **Isolated ClassLoader:** `glass-wrapper` creates `GlassGameLoader` with the cached patched JAR, `glass-loader`, and game libraries, then invokes Minecraft's `Main`.
5. **Mod Discovery:** `GlassBootstrap` scans the `mods/` directory, initializes discovered `@GlassMod` classes, and mounts mod resource and data packs.
```

##### Client and Server Separation

````markdown
A single mod JAR runs on both clients and dedicated servers, so referencing client-only Minecraft classes (such as screens, rendering, or LWJGL) inside common code will throw `NoClassDefFoundError` on dedicated servers.

### Isolating Client Code

Delegate all client-only registration to a dedicated helper class invoked only from your client entrypoint:

```java
package com.example.mymod;

import nl.orbinuity.glass.gui.GlassMenus;

public final class MyModClient {
    private MyModClient() {}

    public static void init() {
        // Safe to reference client screens and GlassMenus here
    }
}
```

### How `@GlassMod` Resolution Works

API helpers such as `GlassMenus` automatically resolve the calling mod's `@GlassMod` annotation in three steps:

1. Direct annotation on the immediate caller class.
2. Walking up the call stack via `StackWalker` (for example, from `MyModClient.init()` back to `MyMod.onInitializeClient()`).
3. Matching the caller's package against registered `@GlassMod` packages in `GlassBootstrap.glassMods`.

This lets you keep client classes cleanly separated in the same package (or a sub-package) without annotating helper classes with `@GlassMod`.
````

##### Repositories and Artifacts

```markdown
All official Glass `104.0.0` artifacts include `.pom`, `.sha1`, and `.sha256` checksum files alongside `maven-metadata.xml` on [maven.orbinuity.nl](https://maven.orbinuity.nl).

### Maven Coordinates (`104.0.0`)

| Artifact | Maven Coordinate | Purpose |
| --- | --- | --- |
| **Loader** | `nl.orbinuity.glass:glass-loader:104.0.0` | Mod loader, `GlassBootstrap`, `GlassMenus`, and built-in `glassapi` |
| **Wrapper** | `nl.orbinuity.glass:glass-wrapper:104.0.0` | Runtime GDIFF patcher and `Main` / `ServerMain` entrypoints (Java 17+) |
| **Client Patches** | `nl.orbinuity.glass:glass-patches:104.0.0:client` | W3C GDIFF patch bundle + `manifest.tsv` for vanilla client |
| **Server Patches** | `nl.orbinuity.glass:glass-patches:104.0.0:server` | W3C GDIFF patch bundle + `manifest.tsv` for vanilla server |
```

#### Mod Features

##### Assets and Data Packs

````markdown
Glass automatically detects and mounts standard Minecraft resource and data directories inside your mod JAR.

### Pack Structure

```text
src/main/resources/
├── assets/
│   └── mymod/
│       ├── lang/en_us.json
│       └── textures/
└── data/
    └── mymod/
        ├── advancement/
        ├── loot_table/
        └── recipe/
```

### Automatic Pack Registration

- **Client Resources:** Mounted automatically as `glass_client_resources_<modId>` (`CLIENT_RESOURCES`) during client resource reloads.
- **Server Data Packs:** Mounted automatically as `glass_server_data_<modId>` (`SERVER_DATA`) and enabled when the server loads world data.
````

##### Menus and Layout Hooks

````markdown
Glass includes `nl.orbinuity.glass.gui.GlassMenus` for customizing client screens and hooking into menu layouts without writing raw bytecode patches.

### Registering Menu Hooks

Register layout hooks inside your client-only initialization class:

```java
package com.example.mymod;

import nl.orbinuity.glass.gui.GlassMenus;

public final class MyModClient {
    public static void init() {
        // Call GlassMenus.registerLayoutHook(...) from client initialization
    }
}
```

### Best Practices

- Never import or reference `GlassMenus` inside common or server-only classes.
- Keep your client helper class inside your mod's base package (or a sub-package) so `@GlassMod` ownership resolves reliably even from lambdas or deferred callbacks.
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

- **No Mojang Classes:** Ensure `net/minecraft/**` and `com/mojang/**` are never packaged inside your mod JAR (`compileOnly` dependencies keep them out automatically).
- **Server Smoke Test:** Boot a clean Glass dedicated server with your mod in `mods/` to confirm no client-only classes are loaded on the server.
- **Client Smoke Test:** Verify your `glass_client_resources_<modId>` pack mounts and renders cleanly in-game.
- **Version Compatibility:** Document the target Glass version (`104.0.0`) and Minecraft version (`26.3`) alongside your release downloads.
```