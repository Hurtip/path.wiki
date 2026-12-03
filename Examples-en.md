# Examples

[Português](Examples) | **English**

This page presents practical examples of using the Path library in programs developed with Hurtip.

## Basic usage

Extracting information from a path:

```hurtip
load "libraries/path.hurtip"

create file = "/home/user/Documents/report.pdf"

view(path.filename(file))
view(path.extension(file))
view(path.stem(file))
view(path.parent(file))
```

Expected output:

```text
report.pdf
pdf
report
/home/user/Documents
```

## Path construction

Combining a directory with a filename:

```hurtip
load "libraries/path.hurtip"

create directory = "/home/user/Downloads"
create file = "image.png"

create result = path.join(directory, file)

view(result)
```

Expected output:

```text
/home/user/Downloads/image.png
```

## File classification

Identifying files by their extensions:

```hurtip
load "libraries/path.hurtip"

create file = "report.pdf"

if (path.hasExtension(file, "pdf"))
{
    view("PDF document")
}
```

Expected output:

```text
PDF document
```

## Absolute path identification

```hurtip
load "libraries/path.hurtip"

view(path.isAbsolute("/home/user"))
view(path.isAbsolute("Documents/report.pdf"))
```

Expected output:

```text
true
false
```

## File organization

This example demonstrates how Path can help construct destination paths for a file organizer.

```hurtip
load "libraries/path.hurtip"

create file = "/home/user/Downloads/photo.png"
create destination = "/home/user/Downloads"

if (path.hasExtension(file, "png"))
{
    destination = "/home/user/Pictures"
}

if (path.hasExtension(file, "pdf"))
{
    destination = "/home/user/Documents"
}

create target = path.join(destination, path.filename(file))

view("Source:", file)
view("Destination:", target)
```

Expected output:

```text
Source: /home/user/Downloads/photo.png
Destination: /home/user/Pictures/photo.png
```

This example only constructs the destination path. No files are moved or modified.

## Source code

Additional examples are available in the [official Path repository](https://github.com/Hurtip/path).

## Navigation

- [Getting Started](Getting-Started-en)
- [API Reference](API-Reference-en)
- [Compatibility](Compatibility-en)
