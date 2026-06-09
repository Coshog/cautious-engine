# Water Through Doors Mod

A Fabric mod for Minecraft 1.21.1 that allows water to flow freely through open doors. Close doors to block water, open them to let it flow through.

## Features

- **Water Flows Through Open Doors**: Open any door and water will flow right through it
- **Water Blocked by Closed Doors**: Closed doors still block water as normal
- **All Door Types**: Works with all vanilla door types (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, bamboo, warped, crimson)
- **Simple & Lightweight**: No config files, just drop and play

## Use Cases

- Create water channels that can be controlled with doors
- Build more realistic flooding mechanisms
- Design water-based traps and puzzles
- Create water locks and gates

## Installation

### Prerequisites

- Java 21 or higher
- Minecraft 1.21.1 with Fabric Loader
- Fabric API mod

### Building from Source

1. Download or clone this mod folder
2. Open a terminal in the mod directory
3. Run:

```bash
# On Windows
gradlew build

# On Linux/Mac
./gradlew build
```

The compiled JAR will be at: `build/libs/water_doors-1.0.0.jar`

### Installing the Mod

1. Locate your Minecraft mods folder:
   - Windows: `%APPDATA%\.minecraft\mods`
   - Mac: `~/Library/Application Support/minecraft/mods`
   - Linux: `~/.minecraft/mods`

2. Copy `water_doors-1.0.0.jar` into the mods folder

3. Launch Minecraft with the Fabric profile

## How It Works

The mod uses Fabric Mixins to intercept the collision shape calculations of door blocks. When a door is **open**, its collision shape becomes empty, allowing water to flow through it just like it would through air or any non-solid block.

When a door is **closed**, the collision shape remains normal, blocking water as it does in vanilla Minecraft.

### Technical Details

The mod patches two methods in `DoorBlock`:
- `getCollisionShape()` - Returns empty VoxelShape when door is open
- `getOutlineShape()` - Returns empty VoxelShape when door is open

This causes water flow physics to treat open doors as passable blocks.

## Behavior

| Condition | Water Flows? | Notes |
|-----------|--------------|-------|
| Door Open | ✅ Yes | Water flows freely through |
| Door Closed | ❌ No | Water blocked as normal |
| Door Open (upper half) | ✅ Yes | Double doors also work |
| Door Open (lower half) | ✅ Yes | Double doors also work |

## Examples

### Water Gate
Create a water channel with a door. Open the door to release water, close it to stop the flow.

```
[Water] [Door] [Empty]
```

Open the door → water flows

### Flood Trap
Surround a room with water behind open doors. Close doors to flood the room.

### Slime/Bubble Column Control
Works great for controlling water streams used in farm designs.

## Troubleshooting

**Water still doesn't flow through doors**
- Make sure the door is in the OPEN state (use redstone if needed)
- Check that you're using Fabric 1.21.1
- Clear cache and restart: Delete `.minecraft/launcher_cache` and relaunch

**Doors are invisible or look strange**
- This mod only affects collision, not rendering
- Open doors still look like open doors, water just flows through

**Mod doesn't load**
- Verify Fabric Loader is installed
- Check that Fabric API is in your mods folder
- Ensure Java 21 is installed

## Customization

The mod has no configuration options by design - it applies to all doors uniformly. If you want to:

1. **Exclude specific door types**: Edit `DoorBlockMixin.java` to add a condition checking the door type
2. **Partially block water**: Modify the VoxelShape to return a small barrier instead of empty
3. **Affect other blocks**: Create additional mixins for other blocks

## Building for Development

If you want to modify the mod:

```bash
# Generate sources for IDE
./gradlew genSources

# Build after changes
./gradlew build

# Run in development
./gradlew runClient
```

Open the folder in IntelliJ IDEA or Eclipse as a Gradle project.

## License

MIT License - Free to use, modify, and distribute

## Credits

Made for Fabric 1.21.1

## Support

For issues:
1. Make sure you have the latest version of Fabric API
2. Try removing the mod to confirm it's the culprit
3. Check that your Minecraft instance is using Java 21

Enjoy your water-controlled doors!
