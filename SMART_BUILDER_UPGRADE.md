# Smart Builder upgrade notes

Target: Baritone source for Minecraft 1.21.11 / Java 21.

## Applied change

- Fluid safety checks now inspect both the live world and the desired schematic state for redstone-sensitive blocks. This closes a sequencing gap where a water/lava source could be placed before a not-yet-built redstone component existed in the world.
- Expanded the protected redstone set to include pressure plates, daylight detectors, sculk sensors, calibrated sculk sensors, and tripwire hooks.
- The existing conservative fluid-flow veto remains in place: unsafe fluid placement is still blocked rather than risking a spill.
- Builder state comparison now ignores transient signal properties (`powered`, `power`, `lit`) for supported redstone components. This prevents an activated Observer, repeater, comparator, wire, torch, lamp, lever, piston, button, pressure plate, tripwire, sensor, or powered rail from being classified as incorrectly built solely because its live signal differs from the schematic snapshot.
- Structural/configuration properties such as Observer facing, repeater delay, comparator mode, and component block identity are still compared. A genuinely wrong orientation or configuration can therefore remain eligible for correction.

## Existing systems retained

The source already contains schematic building, temporary scaffold tracking, explicitly registered chest supply, source-fluid placement, waterlogged-block completion, and conservative fluid spill checks. These systems were retained.

## Verification status

A Gradle compile was attempted with `./gradlew :fabric:compileJava --no-daemon --offline`, but the wrapper still needed to download the configured Gradle 8.7 distribution and the environment could not reach `services.gradle.org` (`UnknownHostException`). Therefore this archive is a source-level patch and has not been compiler- or in-game-tested here.

## Important limitation

Fluid prediction is intentionally conservative and is not a full Minecraft fluid-physics simulation. Test in a copied world before using it on valuable builds, especially for lava, redstone, and large schematics.
