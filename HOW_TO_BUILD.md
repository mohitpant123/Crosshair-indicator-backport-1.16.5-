# Crosshair Indicator — Forge 1.16.5 Build Instructions

## Requirements
- Java 8 JDK (NOT Java 11 or 17 — must be Java 8)
- Internet connection (Gradle downloads Forge MDK automatically)

## Steps

1. **Download the Forge 1.16.5 MDK** from:
   https://files.minecraftforge.net/net/minecraftforge/forge/index_1.16.5.html
   - Download version **36.2.39** → `forge-1.16.5-36.2.39-mdk.zip`

2. **Extract the MDK** into a folder, then **replace these files** with the ones from this project:
   - `build.gradle` → replace
   - `gradle.properties` → replace
   - `settings.gradle` → replace
   - Copy `src/` folder → replace the MDK's `src/`

3. **Open a terminal in that folder** and run:
   ```
   gradlew genEclipseRuns   (for Eclipse)
   gradlew genIntellijRuns  (for IntelliJ)
   gradlew build
   ```

4. The compiled JAR will be at:
   ```
   build/libs/crosshair-indicator-1.0.0.jar
   ```

5. Drop that JAR into your `.minecraft/mods/` folder.

## What the mod does
- After the normal crosshair renders, checks if `crosshairPickEntity` is not null
  (i.e. your crosshair is on top of an entity / player hitbox)
- If YES: draws the custom `crosshair.png` texture on top using the same
  inverted blend mode as vanilla (ONE_MINUS_DST_COLOR / ONE_MINUS_SRC_COLOR)
- Result: crosshair visually changes when you're on someone's hitbox
- No config, no keybinds, client-side only, safe with all other mods
