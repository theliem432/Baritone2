# Building schematics one layer at a time (Minecraft 1.21.11)

This source enables Baritone's existing layer-by-layer schematic builder by default.

## Default behavior

- `buildInLayers = true`: finish the current layer before considering the next.
- `layerHeight = 1`: each layer is exactly one block high.
- `layerOrder = false`: build from the bottom upward.
- `skipFailedLayers = false`: do not skip a layer that cannot currently be built; pause and wait for the issue to be resolved.

## In-game settings

If an existing Baritone configuration overrides source defaults, run these commands in chat:

```text
#set buildInLayers true
#set layerHeight 1
#set layerOrder false
#set skipFailedLayers false
```

Then start the schematic build normally, for example:

```text
#build <schematic name>
```

To return to the usual unrestricted build order:

```text
#set buildInLayers false
```

The layer filter is implemented in `src/main/java/baritone/process/BuilderProcess.java`; the settings are declared in `src/api/java/baritone/api/Settings.java`.
