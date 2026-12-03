# Referência da API

**Português** | [English](API-Reference-en)

Esta página documenta as funções disponíveis na biblioteca Path, seus parâmetros, valores de retorno e comportamentos especiais.

## Carregamento

```hurtip
load "libraries/path.hurtip"
```

Todas as funções são disponibilizadas por meio do namespace `path`.

## filename()

Retorna o último componente de um caminho.

### Sintaxe

```hurtip
path.filename(value)
```

### Parâmetros

- `value` — string contendo o caminho.

### Retorno

String contendo o nome do arquivo ou o último componente do caminho.

### Exemplo

```hurtip
view(path.filename("/home/user/report.pdf"))
```

Resultado:

```text
report.pdf
```

### Comportamentos especiais

| Entrada | Retorno |
|---|---|
| `"report.pdf"` | `"report.pdf"` |
| `"/home/user/"` | `""` |
| `"/"` | `""` |
| `""` | `""` |

## extension()

Retorna a última extensão do nome de um arquivo, sem o ponto inicial.

### Sintaxe

```hurtip
path.extension(value)
```

### Parâmetros

- `value` — string contendo o caminho.

### Retorno

String contendo a extensão ou uma string vazia.

### Exemplo

```hurtip
view(path.extension("report.pdf"))
```

Resultado:

```text
pdf
```

### Comportamentos especiais

| Entrada | Retorno |
|---|---|
| `"backup.tar.gz"` | `"gz"` |
| `"README"` | `""` |
| `".gitignore"` | `""` |
| `"arquivo."` | `""` |
| `"FOTO.PNG"` | `"PNG"` |

## stem()

Retorna o nome do arquivo sem sua última extensão.

### Sintaxe

```hurtip
path.stem(value)
```

### Parâmetros

- `value` — string contendo o caminho.

### Retorno

String contendo o nome sem a última extensão.

### Exemplo

```hurtip
view(path.stem("report.pdf"))
```

Resultado:

```text
report
```

### Comportamentos especiais

| Entrada | Retorno |
|---|---|
| `"backup.tar.gz"` | `"backup.tar"` |
| `".gitignore"` | `".gitignore"` |
| `".config.json"` | `".config"` |
| `"arquivo."` | `"arquivo"` |
| `"."` | `"."` |
| `".."` | `".."` |

## parent()

Retorna o componente pai de um caminho.

### Sintaxe

```hurtip
path.parent(value)
```

### Parâmetros

- `value` — string contendo o caminho.

### Retorno

String contendo o caminho pai ou uma string vazia.

### Exemplo

```hurtip
view(path.parent("/home/user/report.pdf"))
```

Resultado:

```text
/home/user
```

### Comportamentos especiais

| Entrada | Retorno |
|---|---|
| `"report.pdf"` | `""` |
| `"/report.pdf"` | `"/"` |
| `"/"` | `"/"` |
| `"/home/user/"` | `"/home/user"` |
| `"./report.pdf"` | `"."` |

## join()

Combina dois caminhos utilizando o separador `/`.

### Sintaxe

```hurtip
path.join(base, value)
```

### Parâmetros

- `base` — string contendo o caminho base.
- `value` — string contendo o caminho a ser combinado.

### Retorno

String contendo o caminho resultante.

### Exemplo

```hurtip
view(path.join("/home/user", "report.pdf"))
```

Resultado:

```text
/home/user/report.pdf
```

### Comportamentos especiais

| Base | Valor | Retorno |
|---|---|---|
| `"/home/"` | `"user"` | `"/home/user"` |
| `"/home"` | `"/etc"` | `"/etc"` |
| `""` | `"report.pdf"` | `"report.pdf"` |
| `"/home"` | `""` | `"/home"` |
| `"/home//"` | `"user"` | `"/home//user"` |

Se o segundo caminho for absoluto, ele substituirá o caminho base.

A função não normaliza os componentes do caminho.

## hasExtension()

Verifica se um caminho possui determinada extensão.

### Sintaxe

```hurtip
path.hasExtension(value, expected)
```

### Parâmetros

- `value` — string contendo o caminho.
- `expected` — string contendo a extensão esperada, sem o ponto inicial.

### Retorno

Booleano: `true` ou `false`.

### Exemplo

```hurtip
view(path.hasExtension("report.pdf", "pdf"))
```

Resultado:

```text
true
```
### Comportamentos especiais

| Caminho | Extensão esperada | Retorno |
|---|---|---|
| `"report.pdf"` | `"pdf"` | `true` |
| `"report.pdf"` | `".pdf"` | `false` |
| `"FOTO.PNG"` | `"png"` | `false` |
| `"FOTO.PNG"` | `"PNG"` | `true` |
| `"README"` | `""` | `false` |

A comparação diferencia letras maiúsculas de minúsculas.

## isAbsolute()


Verifica se um caminho é absoluto segundo o formato POSIX adotado pela biblioteca.

### Sintaxe

```hurtip
path.isAbsolute(value)
```

### Parâmetros

- `value` — string contendo o caminho.

### Retorno

Booleano: `true` ou `false`.

### Exemplo

```hurtip
view(path.isAbsolute("/home/user"))
```

Resultado:

```text
true
```

### Comportamentos especiais

| Entrada | Retorno |
|---|---|
| `"/"` | `true` |
| `"/home/user"` | `true` |
| `"Documents/report.pdf"` | `false` |
| `"../Downloads"` | `false` |
| `"C:/Windows"` | `false` |
| `""` | `false` |

## normalize()

**Estado: planejada — ainda não implementada.**

A função será responsável pela normalização textual dos componentes de um caminho, incluindo separadores repetidos e componentes `.` e `..`.

## Limitações gerais

- A biblioteca utiliza caminhos no formato POSIX.
- As operações são exclusivamente textuais.
- A biblioteca não verifica a existência de arquivos ou diretórios.
- Links simbólicos não são resolvidos.
- Caminhos nativos do Windows não são interpretados como caminhos absolutos.
- A normalização de caminhos ainda não está disponível.

## Navegação

- [Primeiros passos](Getting-Started)
- [Exemplos](Examples)
- [Compatibilidade](Compatibility)
- [Estado de desenvolvimento](Development-Status)
