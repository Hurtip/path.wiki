# Primeiros passos

**Português** | [English](Getting-Started-en)

Este guia apresenta os primeiros passos para utilizar a biblioteca Path em projetos desenvolvidos com Hurtip.

## Requisitos

- Interpretador Hurtip.
- Código-fonte da biblioteca Path.
- Conhecimentos básicos da linguagem Hurtip.

## Obtendo a biblioteca

Clone o repositório oficial:

```bash
git clone https://github.com/Hurtip/path.git
```

## Integrando ao seu projeto

Copie o arquivo `src/path.hurtip` para o diretório de bibliotecas do seu projeto.

Exemplo de estrutura:

```text
my-project/
├── libraries/
│   └── path.hurtip
└── main.hurtip
```

## Carregando a biblioteca

Utilize a instrução `load` para carregar a Path:

```hurtip
load "libraries/path.hurtip"
```

As funções estarão disponíveis por meio do namespace `path`.

## Primeiro programa

```hurtip
load "libraries/path.hurtip"

create file = "/home/user/Documents/report.pdf"

view(path.filename(file))
view(path.extension(file))
view(path.parent(file))
```

Resultado esperado:

```text
report.pdf
pdf
/home/user/Documents
```

## Executando o programa

```bash
hurtip main.hurtip
```

O comando pressupõe que o executável da Hurtip esteja disponível no PATH do sistema.

## Próximos passos

- [Referência da API](API-Reference)
- [Exemplos de utilização](Examples)
- [Compatibilidade e limitações](Compatibility)

## Observações

A Path encontra-se em desenvolvimento experimental.

A integração da biblioteca é realizada manualmente por meio da instrução `load`. A biblioteca não realiza operações diretamente no sistema de arquivos.
