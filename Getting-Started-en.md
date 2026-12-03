# Getting Started

[Português](Getting-Started) | **English**

This guide introduces the first steps for using the Path library in projects developed with Hurtip.

## Requirements

- Hurtip interpreter.
- Path library source code.
- Basic knowledge of the Hurtip programming language.

## Obtaining the library

Clone the official repository:

```bash
git clone https://github.com/Hurtip/path.git
```

## Integrating into your project

Copy the `src/path.hurtip` file into your project's library directory.

Example project structure:

```text
my-project/
├── libraries/
│   └── path.hurtip
└── main.hurtip
```

## Loading the library

Use the `load` statement to load Path:

```hurtip
load "libraries/path.hurtip"
```

The functions will be available through the `path` namespace.

## First program

```hurtip
load "libraries/path.hurtip"

create file = "/home/user/Documents/report.pdf"

view(path.filename(file))
view(path.extension(file))
view(path.parent(file))
```

Expected output:

```text
report.pdf
pdf
/home/user/Documents
```

## Running the program

```bash
hurtip main.hurtip
```

This command assumes that the Hurtip executable is available in the system PATH.

## Next steps

- [API Reference](API-Reference-en)
- [Usage Examples](Examples-en)
- [Compatibility and Limitations](Compatibility-en)

## Notes

Path is currently in experimental development.

The library is manually integrated using the `load` statement. It does not perform operations directly on the filesystem.
