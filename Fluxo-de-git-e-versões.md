# Fluxo de git e versões

## Branches

| Branch | Papel |
|---|---|
| `master` | Produção. Cada push publica na Vercel. Só recebe `develop`, por PR aprovado. |
| `develop` | Homologação. Recebe os PRs das tarefas. |
| `feature/NUM-nome`, `fix/NUM-nome` | Uma por issue, saindo de `develop`. |

**Proteção:** `master` e `develop` só mudam por PR, com os 3 checks do CI verdes, sem force push nem exclusão.

## Do pedido ao ar

1. **Issue.** Toda mudança nasce de uma [issue](https://github.com/fraissatt/metas-app/issues) (modelos de bug e de funcionalidade, etiquetas de tipo e prioridade). Ela entra sozinha no quadro **Metas** do [GitHub Projects](https://github.com/users/fraissatt/projects).
2. **Desenho.** Funcionalidades maiores passam por perguntas, um protótipo/prévia aprovado, uma **spec** (`docs/superpowers/specs`) e um **plano** (`docs/superpowers/plans`) antes do código. Ajustes visuais pequenos dispensam spec.
3. **Branch** `feature/NUM-nome` a partir de `develop`.
4. **PR para `develop`** com `Closes #N`, seguindo o modelo do repositório (Antes, Depois, Como foi feito, Como foi testado). Commits e PRs descrevem o que mudou, as áreas afetadas e o estado de testes, lint e build.
5. **Merge na `develop`** (feito pelo dono do repositório no GitHub); a automação fecha a issue.
6. **Release:** quando o dono pede, sai um PR subindo a versão no `package.json` e depois o PR `develop → master`. No merge, a Vercel publica e a automação cria a tag e a Release.

## Versionamento

[Versionamento semântico](https://semver.org/lang/pt-BR/):

- **MAJOR** para mudanças que quebram o uso;
- **MINOR** para funcionalidade nova (a maioria das releases);
- **PATCH** para correções e ajustes.

Cada release ganha tag `vX.Y.Z` e uma [GitHub Release](https://github.com/fraissatt/metas-app/releases) com as novidades. Uma release que não muda a versão (por exemplo, só README) não cria tag.

Veja o [[Histórico de versões]].
