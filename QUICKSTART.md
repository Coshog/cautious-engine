# Water Through Doors - Quick Start

## 30-Second Install

1. **Build the mod:**
   ```bash
   ./gradlew build
   ```

2. **Copy the JAR:**
   - Find: `build/libs/water_doors-1.0.0.jar`
   - Copy to: `.minecraft/mods/`

3. **Play:**
   - Launch Minecraft with Fabric profile
   - Open a door
   - Watch water flow through! 💧

## What It Does

When you **open** a door, water will flow through it. When you **close** the door, water gets blocked.

Perfect for:
- Water gates and locks
- Flood traps
- Farm controls
- Water puzzles

## Requirements

- Minecraft 1.21.1
- Fabric Loader installed
- Fabric API installed as a mod
- Java 21+

## Build Troubleshooting

**Error: "Could not find com.mojang:minecraft"**
- Delete `.gradle` folder
- Run `./gradlew build` again

**Build succeeds but no JAR created**
- Check `build/libs/` folder - it should be there
- If not, run `./gradlew clean build`

## Using the Mod

Just place the JAR in your mods folder and play! No config needed.

To test:
1. Create a water source block
2. Place a door in front of it
3. Open the door → water flows through
4. Close the door → water stops

That's it! 🚪💧
