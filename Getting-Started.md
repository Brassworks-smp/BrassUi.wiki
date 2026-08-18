# Getting started

## 1. Depend on the toolkit

brassui ships as a self-contained NeoForge mod jar with Elementa and UniversalCraft bundled. One repository, one line.

```kotlin
repositories {
    maven("https://maven.opnsoc.org/releases")
    mavenCentral()
}

dependencies {
    implementation(jarJar("net.swzo.brass:brassui:<version>") {})
}
```

The mod jar is also on [Modrinth](https://modrinth.com/) and CurseForge if you prefer.

## 2. Put a screen on the display

Extend `BrassScreen` and parent widgets to `background`.

```kotlin
class HelloScreen : BrassScreen() {
    init {
        BrassPanel("HELLO").add(
            BrassLabel("Welcome to brassui"),
            BrassButton("Click me", BrassAccent.BRASS) { println("clicked") },
        ).constrain {
            x = CenterConstraint(); y = CenterConstraint()
            width = 220.pixels()
        } childOf background
    }
}

Minecraft.getInstance().setScreen(HelloScreen())
```

## 3. The four rules

1. Everything is a `BrassPanel`.
2. A screen is a header over a scrolling `BrassScrollArea`.
3. Rows `BrassFlow` before they overflow.
4. Colours come from `Colors` roles, so a theme swap retints everything.

That is the whole contract. The [[Design-Guide]] and [[Layout-Guide]] go deeper.

## See it running

```sh
./gradlew :mod:runClient
```

Then `/brassui` opens the in-game gallery. On desktop: `./gradlew :desktop:run`.
