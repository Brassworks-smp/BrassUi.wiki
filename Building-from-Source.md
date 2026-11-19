# Building from source

For working on brassui itself. To use brassui in a mod, see [[Getting-Started]].

## Layout

```
core/      the toolkit and the networking module (no Minecraft imports)
bson/      MongoDB's BSON library, relocated to net.swzo.brass.vendor.bson
demo/      the gallery, reference screens and examples, shared by both hosts
mod/       the NeoForge mod, one build per Minecraft version (Stonecutter)
desktop/   the standalone desktop app
launcher/  the Rust JRE bootstrap launcher
scripts/   helper scripts (Essential mirroring, wiki API generation, Ultralight natives)
```

All shared versions are in the root `gradle.properties`: Minecraft, NeoForge, Kotlin (2.0.21), Elementa, UniversalCraft, Kotlin for Forge, BSON, Gson, LWJGL, and the brassui `version`.

## Common tasks

```sh
./gradlew :core:test                           # the pure-JVM tests, fast
./gradlew build                                # everything, for every Minecraft version
./gradlew :mod:chiseledBuild                   # the mod jar for every Minecraft version
./gradlew :mod:1.21.1-neoforge:runClient       # the game on 1.21.1, gallery at /brassui
./gradlew :mod:26.1-neoforge:runClient         # the game on 26.1
./gradlew :mod:1.21.1-neoforge:runServer       # a dedicated server, to check server-side loading
./gradlew :desktop:run                         # the desktop app
./gradlew :desktop:shadowJar                   # the desktop app as one jar
```

`-Pbrassui.openDemo=true` on a client run opens the gallery at the title screen.

## Several Minecraft versions

`mod/` uses Stonecutter. There is one source tree; version differences are written as comments that Stonecutter switches:

```kotlin
//? if >=26.1 {
/*import net.minecraft.resources.Identifier as ResourceLocation*/
//?} else {
import net.minecraft.resources.ResourceLocation
//?}
```

Each version is a node (`1.21.1-neoforge`, `26.1-neoforge`) with its own NeoForge, Elementa, UniversalCraft, Kotlin for Forge, Java version and pack format, set in one table in `mod/build.neoforge.gradle`. Each builds `brassui-<version>-mc<minecraft>.jar`. `core` and `demo` are built once against 1.21.1 and run unchanged on both, because Elementa's API stays binary compatible.

## Tests

Tests are plain JVM, with no Elementa, GL or Minecraft: layout maths, the audit rules, models, codecs and parsers. They live in `core/src/test/kotlin/net/swzo/brass/ui/`. Keep logic that needs testing in Elementa-free objects (`BrassRowLayout`, `BrassLayoutRules`, `BrassScrollbarModel`, `BrassQuestTreeLayout`, `NodeAutoLayout`) so it can be tested.

UI is checked on the desktop with the reference harness (`-Dui.reference=all`), which runs scripted steps and the layout audit and fails on an audit error. See [[Dev-Tools]].

## Publishing

Maven credentials go in a root `.env` file (`BRASSWORKS_MAVEN_USER`, `BRASSWORKS_MAVEN_KEY`), which is gitignored.

```sh
./gradlew publish                      # brassui (per Minecraft version), brassui-core and bson to maven.opnsoc.org
./gradlew :mod:1.21.1-neoforge:publishMods   # Modrinth, CurseForge and GitHub releases
```

`publishMods` reads `MODRINTH_TOKEN`, `CURSEFORGE_TOKEN` and `GITHUB_TOKEN` and does a dry run for any that are missing. The publishing setup lives in `gradle/brassworks-maven.gradle`, shared with other Brassworks projects.

What gets published:

| Artifact | Contents |
|---|---|
| `net.swzo.brass:brassui:<version>-mc<minecraft>` | the mod jar: core and demo classes, with Elementa, UniversalCraft and BSON inside; its POM exposes Elementa and UniversalCraft to compile against |
| `net.swzo.brass:brassui-core:<version>` | the toolkit classes alone, for libraries |
| `net.swzo.brass:bson` | the relocated BSON library |

Elementa and UniversalCraft are mirrored to the same Maven by `scripts/mirror-essential.sh`, so consumers need only one repository. Run it again after bumping their versions.

## Why BSON is relocated

NeoForge puts every bundled library into its own Java module, and two modules exporting the same package stop the game at startup. Cobblemon also bundles `org.mongodb:bson`, so brassui ships its copy as `net.swzo.brass.vendor.bson` (the `bson/` project rewrites the original jar at build time). The bytes on the wire and in saved graphs are unchanged.

## Documentation

The wiki is a separate repository: `https://github.com/Brassworks-smp/BrassUi.wiki.git`. Every change to brassui should update it in the same piece of work:

1. Regenerate the API pages: `scripts/wiki/regen-api.sh /path/to/BrassUi.wiki`.
2. Update the guide page for the area you changed.
3. Re-capture changed widgets with `-Dui.wiki=<id> -Dbrassui.shots.dir=<wiki>/images`, and re-record screens with `-Dui.reference=... -Dui.record=true -Dui.recordFull=true`.
4. On a version bump, add a [[Changelog]] entry and update the version on [[Getting-Started]].
