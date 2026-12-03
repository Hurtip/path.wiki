# Exemplos

**Português** | [English](Examples-en)

Esta página apresenta exemplos práticos de utilização da biblioteca Path em programas desenvolvidos com Hurtip.

## Utilização básica

Extraindo informações de um caminho:

```hurtip
load "libraries/path.hurtip"

create file = "/home/user/Documents/report.pdf"

view(path.filename(file))
view(path.extension(file))
view(path.stem(file))
view(path.parent(file))
```

Resultado esperado:

```text
report.pdf
pdf
report
/home/user/Documents
```

## Construção de caminhos

Combinando um diretório com o nome de um arquivo:

```hurtip
load "libraries/path.hurtip"

create directory = "/home/user/Downloads"
create file = "image.png"

create result = path.join(directory, file)

view(result)
```

Resultado esperado:

```text
/home/user/Downloads/image.png
```

## Classificação de arquivos

Identificando arquivos por suas extensões:

```hurtip
load "libraries/path.hurtip"

create file = "report.pdf"

if (path.hasExtension(file, "pdf"))
{
    view("Documento PDF")
}
```

Resultado esperado:

```text
Documento PDF
```

## Identificação de caminhos absolutos

```hurtip
load "libraries/path.hurtip"

view(path.isAbsolute("/home/user"))
view(path.isAbsolute("Documents/report.pdf"))
```

Resultado esperado:

```text
true
false
```

## Organização de arquivos

Este exemplo demonstra como a Path pode auxiliar na construção de caminhos de destino para um organizador de arquivos.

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

view("Origem:", file)
view("Destino:", target)
```

Resultado esperado:

```text
Origem: /home/user/Downloads/photo.png
Destino: /home/user/Pictures/photo.png
```

Este exemplo apenas constrói o caminho de destino. Nenhum arquivo é movido ou modificado.

## Código-fonte

Outros exemplos estão disponíveis no [repositório oficial da Path](https://github.com/Hurtip/path).

## Navegação

- [Primeiros passos](Getting-Started)
- [Referência da API](API-Reference)
- [Compatibilidade](Compatibility)
