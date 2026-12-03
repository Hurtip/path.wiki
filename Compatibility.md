# Compatibilidade

**Português** | [English](Compatibility-en)

Esta página descreve os requisitos de compatibilidade e as limitações técnicas da biblioteca Path.

## Requisitos da linguagem

A Path é escrita inteiramente em Hurtip e utiliza recursos disponíveis no interpretador da linguagem.

Principais dependências:

- Funções definidas pelo usuário.
- Manipulação de strings.
- Estruturas condicionais.
- Sistema de módulos.
- Biblioteca nativa `string`.

## Dependências

A Path utiliza as seguintes funções da biblioteca `string`:

| Função | Finalidade |
|---|---|
| `string.length()` | Obter o comprimento de uma string. |
| `string.lastIndexOf()` | Localizar a última ocorrência de um separador. |
| `string.slice()` | Extrair componentes de um caminho. |
| `string.charAt()` | Identificar caracteres em posições específicas. |

Não são necessárias dependências externas adicionais além dos recursos utilizados da Hurtip.

## Sistemas operacionais

| Sistema | Estado |
|---|---|
| Linux | Validado durante o desenvolvimento. |
| Windows | Validação pendente. |
| macOS | Validação pendente. |

A compatibilidade com o sistema operacional depende também da disponibilidade do interpretador Hurtip.

## Formato de caminhos

A implementação atual utiliza caminhos no formato POSIX, com `/` como separador.

Exemplos:

- `/home/user/Documents`
- `/etc/config`
- `Downloads/report.pdf`
- `../Documents`

Caminhos nativos do Windows, incluindo letras de unidades e separadores invertidos, não possuem tratamento específico.

## Compatibilidade de versões

A versão mínima compatível da Hurtip ainda não foi estabelecida formalmente.

Como ambos os projetos estão em desenvolvimento experimental, alterações na linguagem podem exigir adaptações na biblioteca.

## Limitações atuais

- Ausência de normalização de caminhos.
- Ausência de tratamento específico para caminhos do Windows.
- Ausência de acesso direto ao sistema de arquivos.
- Ausência de resolução de links simbólicos.
- Comparação de extensões sensível a maiúsculas e minúsculas.

A biblioteca realiza exclusivamente operações textuais. Seus resultados não garantem que um caminho exista, seja acessível ou seja seguro para operações no sistema de arquivos.

## Navegação

- [Primeiros passos](Getting-Started)
- [Referência da API](API-Reference)
- [Estado de desenvolvimento](Development-Status)
- [Roadmap](Roadmap)
