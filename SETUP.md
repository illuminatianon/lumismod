# Setup Guide for Lumi's Mod

This guide will help you set up your development environment for Lumi's Mod.

## Prerequisites

### 1. Install Java 21

Minecraft 1.21 requires Java 21. You can download it from:
- **Adoptium (Recommended)**: https://adoptium.net/temurin/releases/?version=21
- **Oracle JDK**: https://www.oracle.com/java/technologies/downloads/#java21

After installation, verify Java is installed:
```bash
java -version
```

You should see output indicating Java 21.

### 2. Set JAVA_HOME Environment Variable (Windows)

1. Open System Properties (Win + Pause/Break or search "Environment Variables")
2. Click "Environment Variables"
3. Under "System Variables", click "New"
4. Variable name: `JAVA_HOME`
5. Variable value: Path to your Java installation (e.g., `C:\Program Files\Eclipse Adoptium\jdk-21.0.x.x-hotspot`)
6. Click OK
7. Find the `Path` variable, click "Edit"
8. Add a new entry: `%JAVA_HOME%\bin`
9. Click OK on all windows
10. Restart your terminal/IDE

### 3. Install an IDE

Choose one of the following:

#### IntelliJ IDEA (Recommended)
- Download: https://www.jetbrains.com/idea/download/
- Community Edition is free and works great for mod development

#### Eclipse
- Download: https://www.eclipse.org/downloads/
- Install the "Eclipse IDE for Java Developers" package

## Setting Up the Project

### Option 1: Using IntelliJ IDEA

1. Open IntelliJ IDEA
2. Click "Open" and select the `lumismod` folder
3. IntelliJ will automatically detect the Gradle project
4. Wait for Gradle to sync (this may take several minutes on first run)
5. Once synced, you'll see run configurations appear in the top-right

### Option 2: Using Eclipse

1. Open Eclipse
2. File → Import → Gradle → Existing Gradle Project
3. Select the `lumismod` folder
4. Click Finish
5. Wait for Gradle to sync

### Option 3: Command Line

If you prefer to work from the command line:

1. Open a terminal in the `lumismod` folder
2. Run: `gradlew build` (Windows) or `./gradlew build` (Mac/Linux)
3. This will download all dependencies and build the mod

## Running the Mod

### From IntelliJ IDEA

After Gradle sync completes, you'll see run configurations:
- **runClient** - Launches Minecraft with your mod
- **runServer** - Launches a Minecraft server with your mod
- **runData** - Runs data generators
- **runGameTestServer** - Runs automated tests

Click the green play button next to any configuration to run it.

### From Command Line

```bash
# Run the Minecraft client
gradlew runClient

# Run the Minecraft server
gradlew runServer

# Generate data
gradlew runData

# Run tests
gradlew runGameTestServer
```

## Building the Mod

To build a distributable JAR file:

```bash
gradlew build
```

The built JAR will be in `build/libs/lumismod-1.0.0.jar`

## Project Structure

```
lumismod/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── lumismod/
│       │           ├── LumisMod.java      # Main mod class
│       │           └── Config.java        # Configuration
│       ├── resources/
│       │   └── assets/
│       │       └── lumismod/
│       │           └── lang/
│       │               └── en_us.json     # English translations
│       └── templates/
│           └── META-INF/
│               └── neoforge.mods.toml     # Mod metadata
├── build.gradle                            # Gradle build script
├── gradle.properties                       # Mod properties and versions
└── settings.gradle                         # Gradle settings
```

## Troubleshooting

### "JAVA_HOME is not set"
- Make sure you've installed Java 21 and set the JAVA_HOME environment variable
- Restart your terminal/IDE after setting environment variables

### "Missing libraries" or "Cannot resolve symbol"
Run these commands:
```bash
gradlew --refresh-dependencies
gradlew clean
```
Then restart your IDE.

### Gradle sync fails
- Check your internet connection (Gradle needs to download dependencies)
- Try running `gradlew --refresh-dependencies`
- Delete the `.gradle` folder and try again

### First run takes a long time
This is normal! The first time you run the mod, Gradle needs to:
- Download Minecraft
- Download NeoForge
- Download all dependencies
- Decompile and process Minecraft's code

This can take 10-30 minutes depending on your internet speed and computer.

## Next Steps

Now that your environment is set up, you can start modding! Check out:
- NeoForge Documentation: https://docs.neoforged.net/
- NeoForge Discord: https://discord.neoforged.net/

Happy modding! 🎮

