# API Reference

**LaidedylCore v0.3.0**

This document describes the public Blueprint API provided by LaidedylCore.

All public functions are available through `BFL_LaidedylCore`.

## Table of Contents

- [LoadOrCreateConfig](#loadorcreateconfig)
- [LogMessage](#logmessage)
- [GetCoreVersion](#getcoreversion)
- [E_LaidedylLogLevel](#e_laidedylloglevel)
- [Compatibility and Best Practices](#compatibility-and-best-practices)

---

## LoadOrCreateConfig

**Category:** LaidedylCore/Configuration

**Type:** Impure Blueprint Function

Creates a new JSON configuration file or loads an existing configuration.

Missing top-level fields are automatically restored using the provided default configuration.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| ModName | String | Permanent configuration name. |
| ModGuid | Guid | Unique and permanent configuration identifier. |
| DefaultConfig | VaRest Json Object Reference | JSON object containing all default configuration fields and values. |

### Outputs

| Parameter | Type | Description |
|---|---|---|
| Config | VaRest Json Object Reference | Resulting configuration object. |
| Success | Boolean | Whether the operation completed successfully. |
| WasCreated | Boolean | Whether a new configuration file was successfully created. |

### Mod Name Requirements

The name must contain between 1 and 64 characters.

Allowed characters:

- Uppercase letters: A-Z
- Lowercase letters: a-z
- Numbers: 0-9
- Underscores: _
- Hyphens: -

Invalid names are rejected.

### GUID Requirements

The GUID must be valid and permanent.

Generate it once during development and reuse it for every subsequent execution.

An invalid or zero GUID is rejected.

Changing the GUID or ModName will cause LaidedylCore to use a different configuration filename.

### Configuration Location

Configuration files are stored in the project's Saved directory:

`Saved/ModConfigs/`

Filename format:

`ModName_GUID.json`

The absolute directory depends on the game or server installation.

### Return Values

| Scenario | Config | Success | WasCreated |
|---|---|---|---|
| New configuration created | Valid object | True | True |
| Existing configuration loaded | Valid object | True | False |
| Missing fields restored and saved | Valid object | True | False |
| Invalid mod name | None | False | False |
| Invalid GUID | None | False | False |
| Configuration loading failure detected | None | False | False |
| Invalid default object detected | None | False | False |
| Configuration writing failure | None | False | False |

Always provide a valid DefaultConfig object and check Success before accessing Config.

### Merge Behavior

When an existing configuration is loaded:

- Missing top-level fields are restored.
- Existing field values are preserved.
- Unknown fields are preserved.
- Existing fields are not replaced with new default values.
- The configuration is saved when missing fields are added.
- An unchanged configuration is not rewritten.

Nested JSON objects are not recursively merged.

### Example

![LoadOrCreateConfig Blueprint example](Images/InitializeConfig.png)

See the [Quick Start Guide](QUICKSTART.md) for a complete configuration example.

### Limitations

- No automatic runtime configuration reload.
- No automatic persistence of changes made to the returned JSON object.
- No automatic configuration backups.
- No automatic migration between different names or GUIDs.
- No recursive JSON merging.
- No gameplay-specific value or type validation.
- No automatic replication.
- JSON parsing behavior depends on VaRest. Not every malformed JSON file is necessarily detected as an error.

---

## LogMessage

**Category:** LaidedylCore/Logging

**Type:** Impure Blueprint Function

Provides standardized development messages with configurable severity levels and automatic screen colors.

### Inputs

| Parameter | Type | Default | Description |
|---|---|---|---|
| ModName | String | Empty | Name of the message source. |
| Message | String | Empty | Message content. |
| LogLevel | E_LaidedylLogLevel | Info | Message severity level. |
| PrintToScreen | Boolean | False | Whether to display the message on screen. |
| Duration | Float | 5.0 | Screen display duration in seconds. |

### Outputs

None.

### Message Format

`[ModName][LEVEL] Message`

Examples:

- `[ExampleMod][INFO] Initializing mod...`
- `[ExampleMod][SUCCESS] Mod initialized successfully.`
- `[ExampleMod][WARNING] Invalid value detected.`
- `[ExampleMod][ERROR] Configuration loading failed.`

### Behavior

- Messages are automatically formatted.
- Screen colors are selected according to LogLevel.
- Print to Log is always enabled.
- Screen output is optional.
- Duration controls screen display only.

### Example

![LogMessage Blueprint example](Images/LogMessage.png)

### Limitations

LogMessage currently uses Unreal Engine's development-only `Print String` function.

- Messages are not guaranteed to appear in packaged production builds.
- Shipping and Test builds may disable this functionality.
- Severity levels are LaidedylCore message classifications, not native Unreal Engine log verbosity levels.
- Colors apply to screen messages, not standard log files.
- Persistent custom log files are not currently supported.
- Messages are not automatically replicated between the server and clients.

Do not rely on LogMessage for critical production logic or error handling.

---

## GetCoreVersion

Returns the version of the installed LaidedylCore framework.

### Inputs

None required for normal use.

### Returned Value

The current framework version.

Expected value for this release:

`0.3.0`

### Usage

GetCoreVersion can be used to:

- Display the installed framework version.
- Implement compatibility checks.
- Include framework version information in debugging messages.
- Identify unsupported framework versions.

### Limitations

GetCoreVersion does not automatically enforce version compatibility.

Version requirements must be handled by the dependent mod.

This function cannot detect a missing LaidedylCore installation when the calling Blueprint directly references its function library.

---

## E_LaidedylLogLevel

**Type:** Blueprint Enumeration

Defines the available severity levels used by LogMessage.

| Value | Prefix | Screen Color | Purpose |
|---|---|---|---|
| Info | INFO | Blue | General information. |
| Success | SUCCESS | Green | Successful operations. |
| Warning | WARNING | Yellow / Amber | Potential issues. |
| Error | ERROR | Red | Failed operations or invalid input. |

---

## Compatibility and Best Practices

### Configuration Identity

- Use a unique and permanent GUID.
- Keep the configuration name unchanged after release.
- Never generate a new configuration GUID during runtime.
- Never reuse another mod's configuration identity.

### Configuration Management

- Initialize server-authoritative gameplay configurations on the server.
- Avoid repeatedly loading configuration files on Tick.
- Always check Success before using Config.
- Validate configuration values before applying gameplay changes.
- Replicate relevant settings to clients when necessary.
- Handle configuration failures within your own mod.

### Blueprint World Context

Unreal Engine may expose a World Context pin depending on the calling Blueprint.

Provide an appropriate world context object when required.

### Framework Integration

- Use the public API from BFL_LaidedylCore.
- Do not depend on private implementation details.
- Keep the development and runtime versions of LaidedylCore compatible.
- Do not rename or redistribute LaidedylCore's assets inside another mod.
- Declare the official Steam Workshop version as a required dependency.
- Ensure LaidedylCore is installed alongside dependent mods at runtime.

Inter-mod content references are discouraged by the Deadside ModKit rules. Compatibility must be verified after game or ModKit updates.

### Migration from Version 0.1.0

Version 0.2.0 introduced GUID-based configuration filenames.

Previous format:

`ModName.json`

Current format:

`ModName_GUID.json`

Existing files are not automatically migrated.

To preserve existing settings, stop the server, back up the original configuration and copy or rename it to the new expected filename before restarting.

---

## Further Documentation

- [Quick Start Guide](QUICKSTART.md)
- [Changelog](../CHANGELOG.md)
- [License](../LICENSE)
- [Back to README](../README.md)

**Developed by Laidedyl.**