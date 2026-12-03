# Development Status

[Português](Development-Status) | **English**

This page presents the current development status of the Path library.

## Overview

- **Status:** experimental development temporarily paused.
- **First planned version:** v0.1.0-alpha.1.
- **Implemented functions:** 7 out of 8.
- **Functional progress:** 87.5%.
- **Manually verified test cases:** 78 out of 78.
- **License:** MIT.

## Feature status

| Function | Status |
|---|---|
| `filename()` | Implemented |
| `extension()` | Implemented |
| `stem()` | Implemented |
| `parent()` | Implemented |
| `join()` | Implemented |
| `hasExtension()` | Implemented |
| `isAbsolute()` | Implemented |
| `normalize()` | Pending |

## Validation

The implemented features were manually verified in a Linux environment.

The tests cover absolute and relative paths, extensions, hidden files, empty strings, separators, and names containing accented characters.

Automated testing and continuous integration infrastructure are still pending.

## Development pause

Path development has been temporarily paused to prioritize improvements to array manipulation in the Hurtip programming language.

The introduction of operations such as `push()` and `pop()` is expected to simplify the implementation and maintenance of the `normalize()` function.

This decision also contributes to the evolution of Hurtip based on requirements identified during the development of real libraries.

## Pending activities

- [ ] Improve array manipulation in Hurtip.
- [ ] Implement `normalize()`.
- [ ] Add path normalization tests.
- [ ] Implement automated tests.
- [ ] Configure continuous integration.
- [ ] Validate cross-platform compatibility.
- [ ] Review the documentation.
- [ ] Publish the first experimental release.

## Development history

The history of changes can be followed in the [official Path repository](https://github.com/Hurtip/path).

## Navigation

- [API Reference](API-Reference-en)
- [Compatibility](Compatibility-en)
- [Roadmap](Roadmap-en)
- [Contributing](Contributing-en)
