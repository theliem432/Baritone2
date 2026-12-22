# Redstone configuration upgrade (Minecraft 1.21.11)

This source update adds schematic-driven interaction for two configurable redstone components:

- Repeaters: right-click until the live `delay` property matches the schematic (1–4 redstone ticks).
- Comparators: right-click until the live `mode` property matches the schematic (compare/subtract).

The builder only performs these interactions when the existing block type already matches the schematic. It does not infer a circuit's intended behavior from live pulses and does not simulate redstone logic.

The existing transient-state comparison is retained and narrowed so live `powered` changes do not make an otherwise correct redstone component appear structurally wrong. Lever `powered` state remains significant because it is a configured input. Repeater delay and comparator mode remain significant and are not ignored.

## Verification status

The source was checked for the expected 1.21.11 Mojang-mapped property names (`BlockStateProperties.DELAY` and `BlockStateProperties.MODE_COMPARATOR`). A Gradle compile was attempted, but could not run because the environment could not resolve `services.gradle.org` to download the Gradle 8.7 wrapper distribution. This ZIP is source-only and is not a tested game-ready JAR.
