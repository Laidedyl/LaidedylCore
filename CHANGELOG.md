# Changelog

All notable changes to LaidedylCore will be documented in this file.

## [0.3.0]

### Added

- Public `LogMessage` function for standardized development logging.
- `E_LaidedylLogLevel` enumeration with four severity levels:
  - Info
  - Success
  - Warning
  - Error
- Automatic message formatting and severity-based screen colors.
- Logging integration within `LoadOrCreateConfig`.
- Mod name validation.
- Source Available License.
- Developer documentation.

### Improved

- Configuration error reporting.
- Configuration file path safety.
- Framework usability and maintainability.

### Known Limitations

- Logging relies on Unreal Engine's development-only Print String function.
- Persistent log files are not currently supported.
- Dedicated server compatibility testing for this version is pending.

## [0.2.0]

### Added

- Permanent GUID-based configuration identification.
- Mod GUID validation.

### Changed

- Added the required `ModGuid` parameter to `LoadOrCreateConfig`.
- Configuration files now use the following naming convention:

  `ModName_GUID.json`

### Breaking Changes

- Mods using previous versions must provide a valid, permanent GUID when calling `LoadOrCreateConfig`.
- Existing configuration files created with version 0.1.0 must be manually renamed to match the new naming convention if their settings need to be preserved.

## [0.1.0]

### Added

- Initial release of LaidedylCore.
- Public `LoadOrCreateConfig` function.
- Public `GetCoreVersion` function.
- Automatic JSON configuration creation.
- Existing JSON configuration loading.
- Automatic restoration of missing top-level configuration fields.
- Preservation of existing configuration values and unknown fields.
- Centralized configuration directory: `Saved/ModConfigs/`.

### Validation

- Successfully tested on a dedicated Deadside server.