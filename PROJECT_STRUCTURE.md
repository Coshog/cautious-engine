# Water Through Doors - Project Structure

## Overview

This mod consists of a simple Java mixin that modifies door collision behavior to allow water flow.

## File Structure

```
water_doors_mod/
├── build.gradle                          # Build configuration
├── gradle.properties                     # Version settings
├── settings.gradle                       # Gradle settings
├── .gitignore                           # Git ignore
├── README.md                            # Full documentation
├── QUICKSTART.md                        # Quick setup
├── PROJECT_STRUCTURE.md                 # This file
│
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties    # Gradle wrapper config
│
└── src/
    └── main/
        ├── java/
        │   └── com/example/water_doors/
        │       ├── WaterDoorsMod.java           # Main mod class
        │       └── mixin/
        │           └── DoorBlockMixin.java      # Water flow mixin
        │
        └── resources/
            ├── fabric.mod.json                  # Mod metadata
            └── water_doors.mixins.json          # Mixin configuration
```

## Key Files

### `src/main/java/com/example/water_doors/mixin/DoorBlockMixin.java`

**This is the core of the mod!**

The mixin intercepts two methods on `DoorBlock`:

1. **`getCollisionShape()`** - When a door is open, returns `VoxelShapes.empty()` instead of the normal collision box. This allows water to flow through.

2. **`getOutlineShape()`** - Also returns empty shape when door is open for consistency.

How it works:
- Checks if the door is in the OPEN state using `state.get(DoorBlock.OPEN)`
- If open: Returns an empty VoxelShape (no collision)
- If closed: Lets vanilla code handle it (normal collision)

### `src/main/java/com/example/water_doors/WaterDoorsMod.java`

Simple entry point class that initializes the mod when the game starts. Implements `ModInitializer` from Fabric API.

### `src/main/resources/fabric.mod.json`

Declares:
- Mod ID: `water_doors`
- Mod name: `Water Through Doors`
- Main class: `WaterDoorsMod`
- Mixins file: `water_doors.mixins.json`

### `src/main/resources/water_doors.mixins.json`

Specifies:
- Java compatibility: 21
- Package: `com.example.water_doors.mixin`
- Common mixins: `DoorBlockMixin` (applies to server and client)

## Build System

### `build.gradle`
- Uses Fabric Loom plugin for building
- Defines dependencies (Fabric API, Minecraft)
- Configures compilation for Java 21

### `gradle.properties`
- `minecraft_version=1.21.1`
- `fabric_version=0.100.5+1.21.1`
- `mod_version=1.0.0`

### `gradle/wrapper/`
- Contains Gradle wrapper for platform-independent builds
- No need to install Gradle globally

## Building

```bash
# Clean build
./gradlew clean build

# Incremental build (faster)
./gradlew build

# Generate decompiled sources for IDE
./gradlew genSources
```

Output JAR: `build/libs/water_doors-1.0.0.jar`

## How Water Flow Works (Technical)

1. Water block spreads to adjacent blocks
2. Checks collision shape of the target block
3. If collision shape is empty → water spreads through
4. If collision shape is solid → water doesn't spread

**Our mod makes open doors have empty collision shapes**, so water flows through them.

## Modifying the Mod

### To add support for other blocks:
1. Create a new mixin class in `src/main/java/com/example/water_doors/mixin/`
2. Register it in `src/main/resources/water_doors.mixins.json`
3. Rebuild

### To change door behavior:
Edit `DoorBlockMixin.java`:
```java
if (state.get(DoorBlock.OPEN)) {
    // Modify this part - return different VoxelShape if desired
    cir.setReturnValue(VoxelShapes.empty());
}
```

### To partially block water:
Instead of `VoxelShapes.empty()`, return a partial shape:
```java
VoxelShapes.cuboid(0.3, 0, 0, 0.7, 1, 1)  // 40% width barrier
```

## Dependencies

- **Fabric Loader** - Loads the mod
- **Fabric API** - Provides Fabric-specific utilities
- **Minecraft 1.21.1** - The game itself

All are downloaded automatically by Gradle.

## License

MIT - Completely free to use and modify

---

Questions? Check README.md for more details!
