# Como contribuir

**Português** | [English](Contributing-en)

A Path é um projeto de código aberto que faz parte do ecossistema de bibliotecas da Hurtip.

Contribuições são bem-vindas e ajudam a aprimorar a biblioteca e a própria linguagem.

## Formas de contribuir

- Reportar problemas.
- Sugerir novas funcionalidades.
- Aprimorar funcionalidades existentes.
- Adicionar casos de teste.
- Melhorar a documentação.
- Desenvolver exemplos de utilização.
- Identificar limitações da linguagem Hurtip.

## Preparando o ambiente

É necessário possuir o Git e o interpretador Hurtip.

Faça um fork do repositório oficial e clone sua cópia localmente.

Repositório oficial:

https://github.com/Hurtip/path

## Organização do projeto

| Diretório | Finalidade |
|---|---|
| `src/` | Código-fonte da biblioteca. |
| `tests/` | Testes da biblioteca. |
| `examples/` | Exemplos de utilização. |
| `docs/` | Documentação complementar. |

## Organização de branches

Crie uma branch específica para cada contribuição.

Exemplos:

- `feature/path-normalization`
- `fix/extension-handling`
- `test/path-normalization`
- `docs/api-reference`
- `refactor/path-utilities`

Evite incluir alterações não relacionadas na mesma branch.

## Padrões de desenvolvimento

- Preserve a implementação em Hurtip puro.
- Priorize simplicidade e legibilidade.
- Evite duplicação desnecessária de código.
- Preserve a consistência da API.
- Considere comportamentos especiais.
- Evite dependências desnecessárias.
- Documente alterações relevantes.

Mudanças significativas na API devem ser discutidas antes da implementação.

## Padrões de commits

Recomenda-se utilizar Conventional Commits, com mensagens objetivas em inglês.

Exemplos:

```text
feat(path): implement normalize
fix(path): correct extension handling
test(path): cover empty paths
refactor(path): simplify path composition
docs(path): update API documentation
```

Sempre que possível, mantenha implementação, testes e documentação em commits separados.

## Testes

Antes de enviar uma contribuição, execute os testes existentes:

```bash
hurtip tests/path_test.hurtip
```

Verifique os resultados e adicione casos de teste para as funcionalidades modificadas.

A infraestrutura de testes automatizados ainda está em desenvolvimento.

## Pull Requests

Antes de abrir um Pull Request:

- [ ] Verifique as alterações realizadas.
- [ ] Execute os testes existentes.
- [ ] Adicione novos testes quando necessário.
- [ ] Atualize a documentação correspondente.
- [ ] Utilize mensagens de commit claras.
- [ ] Descreva o objetivo e o impacto da contribuição.

As contribuições poderão passar por revisão técnica antes da integração ao projeto.

## Reportando problemas

Utilize a seção de Issues do repositório oficial.

https://github.com/Hurtip/path/issues

Sempre que possível, informe:

- Versão da Hurtip utilizada.
- Sistema operacional.
- Código necessário para reproduzir o problema.
- Comportamento esperado.
- Comportamento observado.

## Documentação

A documentação da Path é disponibilizada em português e inglês.

Alterações relevantes devem ser refletidas nas duas versões sempre que possível.

## Licença

Ao contribuir com a Path, você concorda em disponibilizar suas contribuições sob a licença MIT do projeto.

## Navegação

- [Início](Home)
- [Referência da API](API-Reference)
- [Estado de desenvolvimento](Development-Status)
- [Roadmap](Roadmap)
