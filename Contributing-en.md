# Contributing

[Português](Contributing) | **English**

Path is an open-source project that is part of the Hurtip library ecosystem.

Contributions are welcome and help improve both the library and the programming language itself.

## Ways to contribute

- Report issues.
- Suggest new features.
- Improve existing features.
- Add test cases.
- Improve documentation.
- Develop usage examples.
- Identify limitations in the Hurtip programming language.

## Preparing the environment

Git and the Hurtip interpreter are required.

Fork the official repository and clone your copy locally.

Official repository:

https://github.com/Hurtip/path

## Project organization

| Directory | Purpose |
|---|---|
| `src/` | Library source code. |
| `tests/` | Library tests. |
| `examples/` | Usage examples. |
| `docs/` | Additional documentation. |

## Branch organization

Create a dedicated branch for each contribution.

Examples:

- `feature/path-normalization`
- `fix/extension-handling`
- `test/path-normalization`
- `docs/api-reference`
- `refactor/path-utilities`

Avoid including unrelated changes in the same branch.

## Development standards

- Preserve the pure Hurtip implementation.
- Prioritize simplicity and readability.
- Avoid unnecessary code duplication.
- Preserve API consistency.
- Consider special behaviors.
- Avoid unnecessary dependencies.
- Document relevant changes.

Significant API changes should be discussed before implementation.

## Commit standards

Conventional Commits are recommended, with clear commit messages in English.

Examples:

```text
feat(path): implement normalize
fix(path): correct extension handling
test(path): cover empty paths
refactor(path): simplify path composition
docs(path): update API documentation
```

Whenever possible, keep implementation, tests, and documentation in separate commits.

## Testing

Before submitting a contribution, run the existing tests:

```bash
hurtip tests/path_test.hurtip
```

Verify the results and add test cases for modified features.

Automated testing infrastructure is still under development.

## Pull Requests

Before opening a Pull Request:

- [ ] Review the changes.
- [ ] Run the existing tests.
- [ ] Add new tests when necessary.
- [ ] Update the corresponding documentation.
- [ ] Use clear commit messages.
- [ ] Describe the purpose and impact of the contribution.

Contributions may undergo technical review before being integrated into the project.

## Reporting issues

Use the Issues section of the official repository.

https://github.com/Hurtip/path/issues

Whenever possible, provide:

- Hurtip version used.
- Operating system.
- Code required to reproduce the issue.
- Expected behavior.
- Observed behavior.

## Documentation

Path documentation is available in Portuguese and English.

Relevant changes should be reflected in both versions whenever possible.

## License

By contributing to Path, you agree to make your contributions available under the project's MIT License.

## Navigation

- [Home](Home-en)
- [API Reference](API-Reference-en)
- [Development Status](Development-Status-en)
- [Roadmap](Roadmap-en)
