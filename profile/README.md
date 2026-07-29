# Suprema Homegame

Org do projeto **Homegame** — enterprise Suprema Gaming.

| Repo | O que é |
|---|---|
| **`docs`** | hub: config do Claude Code, memória IA-first, knowledge base, guias de processo, workflow de git |
| **`homegame`** | código do produto |

Acompanhamento: [Project #1](https://github.com/orgs/supremapoker-homegame/projects/1).

## Como trabalhamos

- **Fluxo de 3 branches** no `homegame`: `dev` (default) → `staging` → `main`.
  **A `main` recebe somente release** — e isso é verificado pelo CI, não só combinado.
- **Conventional Commits em pt-BR**, primeira linha ≤72 chars.
- **Verificar antes de declarar vitória.** Sem "should work".
- **Nenhum segredo versionado.** 1Password via `op inject`.
- **Documentação viva:** mudou o entendimento do produto → o `knowledge/` do repo `docs` é atualizado
  no mesmo ciclo.

Convenções completas: [`CONTRIBUTING.md`](../CONTRIBUTING.md) e o repo
[`docs`](https://github.com/supremapoker-homegame/docs).
