# LaidedylCore

**A lightweight Blueprint framework for Deadside mod developers.**

LaidedylCore provides reusable utility functions designed to simplify mod development, reduce duplicated logic and standardize common operations.

## Features

- Automatic JSON configuration creation and loading.
- Automatic restoration of missing configuration fields.
- Preservation of existing configuration values.
- Unique configuration identification using permanent GUIDs.
- Configuration name and GUID validation.
- Standardized development logging.
- Framework version retrieval.

## Requirements

- Deadside ModKit for mod development.
- VaRest, included in the Deadside ModKit.
- LaidedylCore installed alongside dependent mods at runtime.

## Installation

### For Server Administrators

Install the official version of LaidedylCore from the Steam Workshop alongside any mod that requires it.

LaidedylCore does not modify gameplay, add items, change server settings or alter game balance by itself.

Configuration files are stored in:

`Saved/ModConfigs/`

Each dependent mod is responsible for documenting its own configuration settings.

### For Mod Developers

1. Close the Deadside ModKit.
2. Download the source package from the GitHub Releases section.
3. Extract the `LaidedylCore` folder into your ModKit's `Deadside/Mods/` directory.
4. Launch the Deadside ModKit.
5. Enable LaidedylCore in the PIE Mods list when testing.
6. Call the public functions from `BFL_LaidedylCore` within your own Blueprints.

Do not rename the LaidedylCore folder or its assets.

Do not include or redistribute LaidedylCore's source assets inside your own mod. Instead, declare the official Steam Workshop version as a required dependency.

## Public API

| Function | Description |
|---|---|
| `LoadOrCreateConfig` | Creates, loads and updates JSON configuration files. |
| `LogMessage` | Provides standardized development logging with configurable severity levels. |
| `GetCoreVersion` | Returns the current framework version. |

## Documentation

- [Quick Start Guide](Docs/QUICKSTART.md)
- [API Reference](Docs/API.md)
- [Changelog](CHANGELOG.md)

## Known Limitations

- Configuration merging only restores missing top-level fields.
- Gameplay-specific configuration validation and replication must be handled by the dependent mod.
- Logging relies on Unreal Engine's development-only Print String function.
- Inter-mod content references are discouraged by the Deadside ModKit rules. Compatibility is not guaranteed across future game or ModKit updates.

## Support and Contributions

Bug reports, feature requests and contributions are welcome through GitHub Issues and Pull Requests.

When reporting an issue, please include the LaidedylCore version, the affected function and relevant reproduction steps.

## License

LaidedylCore is distributed under a custom Source Available License.

The source files are provided to allow mod developers to use and integrate the framework.

See [LICENSE](LICENSE) for the full terms and conditions.

---

**Current version:** 0.3.0

**Developed by Laidedyl.**