# API Reference

[Português](API-Reference) | **English**

This page documents the functions available in the Path library, their parameters, return values, and special behaviors.

## Loading

```hurtip
load "libraries/path.hurtip"
```

All functions are available through the `path` namespace.

## filename()

Returns the last component of a path.

### Syntax

```hurtip
path.filename(value)
```

### Parameters

- `value` — string containing the path.

### Return value

A string containing the filename or the last component of the path.

### Example

```hurtip
view(path.filename("/home/user/report.pdf"))
```

Output:

```text
report.pdf
```

### Special behaviors

| Input | Return value |
|---|---|
| `"report.pdf"` | `"report.pdf"` |
| `"/home/user/"` | `""` |
| `"/"` | `""` |
| `""` | `""` |

## extension()

Returns the last extension of a filename, without the leading dot.

### Syntax

```hurtip
path.extension(value)
```

### Parameters

- `value` — string containing the path.

### Return value

A string containing the extension or an empty string.

### Example

```hurtip
view(path.extension("report.pdf"))
```

Output:

```text
pdf
```

### Special behaviors

| Input | Return value |
|---|---|
| `"backup.tar.gz"` | `"gz"` |
| `"README"` | `""` |
| `".gitignore"` | `""` |
| `"arquivo."` | `""` |
| `"FOTO.PNG"` | `"PNG"` |

## stem()

Returns the filename without its last extension.

### Syntax

```hurtip
path.stem(value)
```

### Parameters

- `value` — string containing the path.

### Return value

A string containing the filename without its last extension.

### Example

```hurtip
view(path.stem("report.pdf"))
```

Output:

```text
report
```

### Special behaviors

| Input | Return value |
|---|---|
| `"backup.tar.gz"` | `"backup.tar"` |
| `".gitignore"` | `".gitignore"` |
| `".config.json"` | `".config"` |
| `"arquivo."` | `"arquivo"` |
| `"."` | `"."` |
| `".."` | `".."` |

## parent()

Returns the parent component of a path.

### Syntax

```hurtip
path.parent(value)
```

### Parameters

- `value` — string containing the path.

### Return value

A string containing the parent path or an empty string.

### Example

```hurtip
view(path.parent("/home/user/report.pdf"))
```

Output:

```text
/home/user
```

### Special behaviors

| Input | Return value |
|---|---|
| `"report.pdf"` | `""` |
| `"/report.pdf"` | `"/"` |
| `"/"` | `"/"` |
| `"/home/user/"` | `"/home/user"` |
| `"./report.pdf"` | `"."` |

## join()

Combines two paths using the `/` separator.

### Syntax

```hurtip
path.join(base, value)
```

### Parameters

- `base` — string containing the base path.
- `value` — string containing the path to be combined.

### Return value

A string containing the resulting path.

### Example

```hurtip
view(path.join("/home/user", "report.pdf"))
```

Output:

```text
/home/user/report.pdf
```

### Special behaviors

| Base | Value | Return value |
|---|---|---|
| `"/home/"` | `"user"` | `"/home/user"` |
| `"/home"` | `"/etc"` | `"/etc"` |
| `""` | `"report.pdf"` | `"report.pdf"` |
| `"/home"` | `""` | `"/home"` |
| `"/home//"` | `"user"` | `"/home//user"` |

If the second path is absolute, it replaces the base path.

This function does not normalize path components.

## hasExtension()

Checks whether a path has a specified extension.

### Syntax

```hurtip
path.hasExtension(value, expected)
```

### Parameters

- `value` — string containing the path.
- `expected` — string containing the expected extension, without the leading dot.

### Return value

Boolean: `true` or `false`.

### Example

```hurtip
view(path.hasExtension("report.pdf", "pdf"))
```

Output:

```text
true
```

### Special behaviors

| Path | Expected extension | Return value |
|---|---|---|
| `"report.pdf"` | `"pdf"` | `true` |
| `"report.pdf"` | `".pdf"` | `false` |
| `"FOTO.PNG"` | `"png"` | `false` |
| `"FOTO.PNG"` | `"PNG"` | `true` |
| `"README"` | `""` | `false` |

The comparison is case-sensitive.

## isAbsolute()

Checks whether a path is absolute according to the POSIX path format adopted by the library.

### Syntax

```hurtip
path.isAbsolute(value)
```

### Parameters

- `value` — string containing the path.

### Return value

Boolean: `true` or `false`.

### Example

```hurtip
view(path.isAbsolute("/home/user"))
```

Output:

```text
true
```

### Special behaviors

| Input | Return value |
|---|---|
| `"/"` | `true` |
| `"/home/user"` | `true` |
| `"Documents/report.pdf"` | `false` |
| `"../Downloads"` | `false` |
| `"C:/Windows"` | `false` |
| `""` | `false` |

## normalize()

**Status: planned — not yet implemented.**

This function will provide textual normalization of path components, including repeated separators and the `.` and `..` components.

## General limitations

- The library uses POSIX-style paths.
- All operations are exclusively textual.
- The library does not check whether files or directories exist.
- Symbolic links are not resolved.
- Native Windows paths are not interpreted as absolute paths.
- Path normalization is not yet available.

## Navigation

- [Getting Started](Getting-Started-en)
- [Examples](Examples-en)
- [Compatibility](Compatibility-en)
- [Development Status](Development-Status-en)
