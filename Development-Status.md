# Estado de desenvolvimento

**Português** | [English](Development-Status-en)

Esta página apresenta o estado atual do desenvolvimento da biblioteca Path.

## Visão geral

- **Estado:** desenvolvimento experimental temporariamente pausado.
- **Primeira versão planejada:** v0.1.0-alpha.1.
- **Funções implementadas:** 7 de 8.
- **Progresso funcional:** 87,5%.
- **Casos de teste verificados manualmente:** 78 de 78.
- **Licença:** MIT.

## Estado das funcionalidades

| Função | Estado |
|---|---|
| `filename()` | Implementada |
| `extension()` | Implementada |
| `stem()` | Implementada |
| `parent()` | Implementada |
| `join()` | Implementada |
| `hasExtension()` | Implementada |
| `isAbsolute()` | Implementada |
| `normalize()` | Pendente |

## Validação

As funcionalidades implementadas foram verificadas manualmente em ambiente Linux.

Os testes contemplam caminhos absolutos e relativos, extensões, arquivos ocultos, strings vazias, separadores e nomes contendo caracteres acentuados.

A infraestrutura de testes automatizados e integração contínua ainda está pendente.

## Pausa no desenvolvimento

O desenvolvimento da Path foi temporariamente pausado para priorizar melhorias na manipulação de arrays da linguagem Hurtip.

A introdução de operações como `push()` e `pop()` deverá facilitar a implementação e a manutenção da função `normalize()`.

Essa decisão também contribui para a evolução da Hurtip a partir de necessidades identificadas durante o desenvolvimento de bibliotecas reais.

## Atividades pendentes

- [ ] Aprimorar a manipulação de arrays na Hurtip.
- [ ] Implementar `normalize()`.
- [ ] Adicionar testes para normalização de caminhos.
- [ ] Implementar testes automatizados.
- [ ] Configurar integração contínua.
- [ ] Validar a compatibilidade entre plataformas.
- [ ] Revisar a documentação.
- [ ] Publicar a primeira versão experimental.

## Histórico de desenvolvimento

O histórico de alterações pode ser acompanhado no [repositório oficial da Path](https://github.com/Hurtip/path).

## Navegação

- [Referência da API](API-Reference)
- [Compatibilidade](Compatibility)
- [Roadmap](Roadmap)
- [Como contribuir](Contributing)
