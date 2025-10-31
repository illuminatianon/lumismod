# Lumi's Mod

A Minecraft mod for NeoForge 1.21.

## Development Setup

This mod uses the NeoForge ModDevGradle plugin for development.

### Prerequisites

- Java 21 (Minecraft 1.21 ships with Java 21)
- An IDE (IntelliJ IDEA or Eclipse recommended)

### Getting Started

1. Open the project in your IDE
2. Let Gradle sync and download dependencies
3. If you encounter issues, run:
   - `gradlew --refresh-dependencies` to refresh the local cache
   - `gradlew clean` to reset everything (this does not affect your code)

### Running the Mod

Use the Gradle run configurations:
- `runClient` - Launch the Minecraft client with the mod loaded
- `runServer` - Launch a Minecraft server with the mod loaded
- `runData` - Run data generators
- `runGameTestServer` - Run game tests

## Mapping Names

This mod uses the official mapping names from Mojang for methods and fields in the Minecraft codebase.
These names are covered by a specific license. For the latest license text, refer to:
https://github.com/NeoForged/NeoForm/blob/main/Mojang.md

## Resources

- Community Documentation: https://docs.neoforged.net/
- NeoForged Discord: https://discord.neoforged.net/

## License

MIT
