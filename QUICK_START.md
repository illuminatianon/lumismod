# Quick Start Guide

## First Time Setup (5 minutes)

1. **Install Java 21**
   - Download from: https://adoptium.net/temurin/releases/?version=21
   - Set JAVA_HOME environment variable (see SETUP.md for details)

2. **Open in IntelliJ IDEA**
   - File → Open → Select the `lumismod` folder
   - Wait for Gradle sync (10-30 minutes first time)

3. **Run the mod**
   - Click the green play button next to "runClient"
   - Wait for Minecraft to launch
   - Look for "Lumi's Mod" in the Mods menu!

## Common Commands

```bash
# Run Minecraft with your mod
gradlew runClient

# Build a JAR file
gradlew build

# Clean and rebuild
gradlew clean build

# Fix dependency issues
gradlew --refresh-dependencies
```

## Adding Your First Item

1. Open `src/main/java/com/lumismod/LumisMod.java`

2. Add a new item after the existing items:
```java
public static final DeferredItem<Item> MY_ITEM = ITEMS.registerSimpleItem("my_item");
```

3. Add translation in `src/main/resources/assets/lumismod/lang/en_us.json`:
```json
"item.lumismod.my_item": "My Cool Item"
```

4. Run the game and check the creative inventory!

## Adding Your First Block

1. In `LumisMod.java`, add:
```java
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.registerSimpleBlock(
    "my_block", 
    BlockBehaviour.Properties.of().mapColor(MapColor.WOOD)
);
public static final DeferredItem<BlockItem> MY_BLOCK_ITEM = ITEMS.registerSimpleBlockItem("my_block", MY_BLOCK);
```

2. Add translation:
```json
"block.lumismod.my_block": "My Cool Block"
```

3. Run and test!

## Project Structure Quick Reference

```
src/main/
├── java/com/lumismod/
│   ├── LumisMod.java          ← Main mod code here
│   └── Config.java            ← Configuration options
├── resources/assets/lumismod/
│   ├── lang/
│   │   └── en_us.json         ← Translations
│   ├── textures/              ← Add your textures here
│   │   ├── item/
│   │   └── block/
│   └── models/                ← Add your models here
│       ├── item/
│       └── block/
└── templates/META-INF/
    └── neoforge.mods.toml     ← Mod metadata (auto-generated)
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "JAVA_HOME is not set" | Install Java 21 and set JAVA_HOME |
| Gradle sync fails | Run `gradlew --refresh-dependencies` |
| Missing textures | Add PNG files to `assets/lumismod/textures/` |
| Item not showing | Check creative tab registration |
| Build fails | Run `gradlew clean build` |

## Resources

- 📚 **Documentation**: https://docs.neoforged.net/
- 💬 **Discord**: https://discord.neoforged.net/
- 🎮 **Minecraft Wiki**: https://minecraft.wiki/

## What's Included

Your mod already has:
- ✅ Example block (stone-colored)
- ✅ Example item (food)
- ✅ Custom creative tab
- ✅ Configuration system
- ✅ Proper project structure

Just modify or replace these examples with your own content!

---

**Need more help?** Check out SETUP.md for detailed instructions.

