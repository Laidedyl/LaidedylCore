# Quick Start Guide

This guide explains how to integrate LaidedylCore into your Deadside mod and create your first JSON configuration.

The examples below are based on RessourceProduction, a real Deadside mod using LaidedylCore.

## 1. Install LaidedylCore

Follow the developer installation instructions in the [README](../README.md).

Make sure LaidedylCore is available in your Deadside ModKit and enabled when testing in PIE.

## 2. Choose a Mod Name

Choose a unique and permanent name for your configuration.

In this example, we use:

`RessourceProduction`

The name must contain between 1 and 64 characters.

Allowed characters:

- Uppercase letters: A-Z
- Lowercase letters: a-z
- Numbers: 0-9
- Underscores: _
- Hyphens: -

**Do not change this name after release**, as it is part of the configuration filename.

## 3. Generate a Permanent GUID

Each mod configuration requires a valid and permanent GUID.

Open Windows PowerShell and execute:

`[guid]::NewGuid().ToString()`

Copy the generated GUID and store it in your Blueprint using the `Parse String to Guid` node.

Connect the `Out Guid` output to the `ModGuid` input of `LoadOrCreateConfig`.

**Important:**

- Generate your GUID only once.
- Make sure the GUID is valid.
- Do not use the `New Guid` node during runtime.
- Do not reuse the GUID shown in the screenshots.

Changing the GUID will cause LaidedylCore to use a different configuration file.

## 4. Create Your Default Configuration

Create a function named `CreateDefaultConfig` in your own Blueprint.

This function will construct and return a VaRest JSON Object containing your default configuration values.

In this example, we define two configuration fields:

| Field | Type | Default Value |
|---|---|---|
| Sawmill_ProductionTimeSeconds | Number | 3600 |
| Sawmill_OutputAmount | Number | 1000 |

Follow these steps:

1. Get the VaRest Subsystem.
2. Call `Construct Json Object`.
3. Store the returned object in a local variable named `LocalDefaultConfig`.
4. Use `Set Number Field` to define each configuration field.
5. Return the resulting JSON Object through an output named `DefaultConfig`.

![Creating a default JSON configuration using VaRest](Images/CreateDefaultConfig.png)

You can add any other configuration fields required by your mod using the appropriate VaRest functions, such as:

- `Set Number Field`
- `Set String Field`
- `Set Bool Field`
- `Set Object Field`
- `Set Array Field`

Your mod is responsible for defining its own configuration structure and default values.

## 5. Load or Create the Configuration

Create an initialization function in your own Blueprint.

In this example, the function is named `InitializeConfig`.

Call your `CreateDefaultConfig` function, then call `LoadOrCreateConfig` from `BFL_LaidedylCore`.

Connect the following inputs:

| Input | Value |
|---|---|
| ModName | RessourceProduction |
| ModGuid | Your permanent GUID |
| DefaultConfig | The object returned by CreateDefaultConfig |

![Initializing a configuration using LaidedylCore](Images/InitializeConfig.png)

The function returns:

| Output | Description |
|---|---|
| Config | The resulting JSON configuration object. |
| Success | Indicates whether the operation completed successfully. |
| WasCreated | Indicates whether a new configuration file was created. |

Connect the execution output to a `Branch` and use `Success` as its condition.

- **True:** Read and apply your configuration values.
- **False:** Handle the configuration failure within your mod.

Always check `Success` before accessing the returned configuration object.

Use the appropriate VaRest getter functions to retrieve your configuration values.

For example, use `Get Number Field` to retrieve `Sawmill_ProductionTimeSeconds` and `Sawmill_OutputAmount`.

## 6. Generated Configuration

On the first successful execution, LaidedylCore creates a JSON configuration file in the game's Saved directory:

`Saved/ModConfigs/`

Filename format:

`ModName_GUID.json`

Example configuration content:

    {
        "Sawmill_ProductionTimeSeconds": 3600,
        "Sawmill_OutputAmount": 1000
    }

Server administrators can modify these values and restart the server to apply them, provided your mod loads its configuration during initialization.

LaidedylCore does not automatically reload configuration files while the game is running.

## 7. Updating Your Configuration

If you introduce new configuration fields in a future version of your mod, simply add them to your `CreateDefaultConfig` function.

LaidedylCore automatically:

- Loads existing configuration values.
- Adds missing top-level fields using their default values.
- Preserves existing values.
- Preserves unknown fields.
- Saves the configuration when missing fields are restored successfully.

Existing values are never automatically replaced with new default values.

**Nested JSON objects are not recursively merged.**

This allows you to introduce new configuration settings without requiring server administrators to recreate their configuration files.

## 8. Development Logging

LaidedylCore provides a public `LogMessage` function to standardize development messages across mods.

Available severity levels:

| Level | Purpose | Screen Color |
|---|---|---|
| Info | General information | Blue |
| Success | Successful operations | Green |
| Warning | Potential issues | Yellow |
| Error | Failed operations | Red |

The following screenshot shows an example of error logging followed by a function return.

![Example of error logging using LogMessage](Images/LogMessage.png)

This example comes from LaidedylCore's internal configuration validation. You can use the same public logging function within your own mod.

For example, to log a successful initialization:

| Input | Value |
|---|---|
| ModName | RessourceProduction |
| Message | Mod initialized successfully. |
| LogLevel | Success |
| PrintToScreen | true |
| Duration | 5.0 |

Expected message:

`[RessourceProduction][SUCCESS] Mod initialized successfully.`

Screen colors are automatically selected according to the severity level.

**Important:** Logging currently relies on Unreal Engine's development-only `Print String` function.

It is intended for development and debugging, not production server logging. Persistent log files are not currently supported.

## 9. Check the Framework Version

Use `GetCoreVersion` to retrieve the installed LaidedylCore version.

This function can be used to implement compatibility checks within your mod when LaidedylCore is installed and accessible.

It cannot be used to detect a missing LaidedylCore installation when your mod directly references its Blueprint Function Library.

## 10. Server-Side Considerations

For server-authoritative gameplay configurations:

- Initialize your configuration on the server.
- Validate configuration values before applying them.
- Replicate the required settings to clients when necessary.
- Handle configuration failures within your own mod.

LaidedylCore manages configuration files.

It does not automatically:

- Validate gameplay-specific values.
- Apply gameplay changes.
- Replicate configuration values.
- Reload configuration files at runtime.

These responsibilities remain with the dependent mod.

## 11. Publishing Your Mod

Before publishing your mod, make sure to:

- Test configuration creation.
- Test loading an existing configuration.
- Test preservation of customized values.
- Test missing field restoration.
- Test invalid mod names and GUIDs.
- Test configuration failure handling.
- Test your mod on a dedicated server.

Do not redistribute LaidedylCore's source assets inside your own mod.

Add the official LaidedylCore Steam Workshop item as a required dependency.

Inter-mod content references are discouraged by the Deadside ModKit rules. Always verify compatibility after game or ModKit updates.

## What's Next?

See the [API Reference](API.md) for detailed information about every public function.

Return to the [README](../README.md).