# Compatibility

[Português](Compatibility) | **English**

This page describes the compatibility requirements and technical limitations of the Path library.

## Language requirements

Path is written entirely in Hurtip and uses features available in the language interpreter.

Main dependencies:

- User-defined functions.
- String manipulation.
- Conditional structures.
- Module system.
- Native `string` library.

## Dependencies

Path uses the following functions from the `string` library:

| Function | Purpose |
|---|---|
| `string.length()` | Obtain the length of a string. |
| `string.lastIndexOf()` | Locate the last occurrence of a separator. |
| `string.slice()` | Extract path components. |
| `string.charAt()` | Identify characters at specific positions. |

No additional external dependencies are required beyond the Hurtip features used by the library.

## Operating systems

| System | Status |
|---|---|
| Linux | Validated during development. |
| Windows | Validation pending. |
| macOS | Validation pending. |

Operating system compatibility also depends on the availability of the Hurtip interpreter.

## Path format

The current implementation uses POSIX-style paths, with `/` as the separator.

Examples:

- `/home/user/Documents`
- `/etc/config`
- `Downloads/report.pdf`
- `../Documents`

Native Windows paths, including drive letters and backslash separators, do not receive specific handling.

## Version compatibility

The minimum compatible version of Hurtip has not yet been formally established.

As both projects are under experimental development, changes to the language may require adjustments to the library.

## Current limitations

- No path normalization.
- No specific handling of Windows paths.
- No direct filesystem access.
- No symbolic link resolution.
- Case-sensitive extension comparison.

The library performs exclusively textual operations. Its results do not guarantee that a path exists, is accessible, or is safe for filesystem operations.

## Navigation

- [Getting Started](Getting-Started-en)
- [API Reference](API-Reference-en)
- [Development Status](Development-Status-en)
- [Roadmap](Roadmap-en)
