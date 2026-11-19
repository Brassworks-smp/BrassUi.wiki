# Getting started

## 1. Add the dependency

brassui is published to `maven.opnsoc.org`. The mod jar carries Elementa and UniversalCraft inside it, and its POM exposes both to your compile classpath, so you need one repository and one line.

```kotlin
repositories {
    maven("https://maven.opnsoc.org/releases")
    mavenCentral()
}

dependencies {
    implementation(jarJar("net.swzo.brass:brassui:2.17.1-mc1.21.1") {})
}
```

The version carries the Minecraft version:

| Minecraft | NeoForge | Version string |
|---|---|---|
| 1.21.1 | 21.1 | `2.17.1-mc1.21.1` |
| 26.1 | 26.1 | `2.17.1-mc26.1` |

Keep the empty `{}` after `jarJar(...)`. It keeps normal transitive resolution; `isTransitive = false` would leave Elementa off your compile classpath.

brassui is written in Kotlin and needs Kotlin for Forge at runtime. If your mod is Kotlin you already depend on it. A library that only wants the toolkit classes, with no mod around them, can use `net.swzo.brass:brassui-core:2.17.1`.

## 2. Put a screen up

`BrassAppScreen` is the standard screen: a backdrop holding one window. Build into `body`, which is already padded.

```kotlin
class HelloScreen : BrassAppScreen("Hello", subtitle = "brassui", maxWidth = 260f, maxHeight = 140f) {
    init {
        val panel = BrassPanel("WELCOME").add(
            BrassLabel("Your first brassui screen"),
            BrassButton("Click me", BrassAccent.BRASS) { BrassToast.show(background, "Clicked", BrassToast.Type.SUCCESS) }
                .constrain { height = 20.pixels() },
        )
        panel.constrain { width = 100.percent(); height = 100.percent() } childOf body
    }
}

Minecraft.getInstance().setScreen(HelloScreen())
```

Escape closes the screen back to the game. To open it over another screen (a map, say) and come back to that screen on close, use `HelloScreen().over(previousScreen)`.

## 3. The short version of the rules

1. Every full screen is a `BrassAppScreen`, built into `body`.
2. Use brass widgets for everything: `BrassLabel` for text, `BrassPanel` for cards, `BrassScrollArea` for scrolling.
3. Each region has at most one vertical scroll.
4. Tabs, nav rails and state switches are `BrassPages`; sections that grow past four or so are a `BrassSidebar`.
5. Rows that might not fit wrap with `BrassFlow`; text that might not fit ellipsises.
6. Colours come from `Colors` roles and spacing from `BrassSpacing`, so a theme change retints everything.
7. Destructive actions use `BrassAccent.DANGER` and ask first.

The [[Design-Guide]] and [[Layout-Guide]] explain each one. [[Examples]] has three complete screens to copy from, one of them networked, and [[Screens-and-Windows]] covers screens in depth.

## See it running

```sh
./gradlew :mod:1.21.1-neoforge:runClient
```

In game, `/brassui` opens the widget gallery. On the desktop:

```sh
./gradlew :desktop:run
./gradlew :desktop:run -Dui.section=Navigation
./gradlew :desktop:run -Dui.demo=sidebar
./gradlew :desktop:run -Dui.screen=hub
./gradlew :desktop:run -Dui.screen=market
```

More on the desktop app on [[Desktop-App]]. When something doesn't work, check [[Troubleshooting]].
