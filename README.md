# Piglin Free Portals

A separate Fabric build for Minecraft 26.4 is available in the `26.4` source line.

This repository contains four maintained version lines of `Piglin Free Portals`.

- `1.21.11/` is the legacy line for Minecraft `1.21.11`.
- `26.1.2/` remains available as the previous modern line for Minecraft `26.1.2`.
- `26.2/` remains available for Minecraft `26.2`.
- `26.3/` is the current line for Minecraft `26.3`.

The mod prevents piglins from spawning from Nether portals, keeping portal areas cleaner and reducing wasted mobcap pressure.

## Downloads

Release assets are published with clear Minecraft version names:

- `piglin-free-portals-<version>-mc1.21.11.jar`
- `piglin-free-portals-<version>-mc26.1.2.jar`
- `piglin-free-portals-<version>-mc26.2.jar`
- `piglin-free-portals-<version>-mc26.3.jar`

## Development

Each version folder builds on its own. Keep version-specific code inside its own folder because mappings, Java targets, and Fabric APIs differ between lines.

For Minecraft 26.3, use Java 25 and run from `26.3/`:

```powershell
.\gradlew.bat clean build
.\gradlew.bat runClient
```
