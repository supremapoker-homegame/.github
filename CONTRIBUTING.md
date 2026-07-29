# Contribuindo — org Suprema Homegame

Regras que valem em **todos** os repos da org. Detalhe e procedimento no repo
[`docs`](https://github.com/supremapoker-homegame/docs).

## Regras rápidas

- **Conventional Commits em pt-BR**, imperativo, 1ª linha ≤72 chars, sem ponto final.
  Tipos: `feat`, `fix`, `docs`, `chore`, `refactor`, `perf`, `test`, `ci`.
- **Nunca commitar credencial.** Nem em exemplo, nem em comentário, nem em mensagem de commit. O CI
  roda `gitleaks`.
- **Nunca pular hook** (`--no-verify`). Se um hook reprova, o problema é o commit.
- **Nunca force-push** em branch compartilhada.
- **Binário pesado fica fora do repo.** Use link externo.

## Branches (repo `homegame`)

| Branch | Papel | Recebe de | Merge |
|---|---|---|---|
| `dev` (default) | integração diária | `feat/*`, `fix/*`, `chore/*`, … | **squash** |
| `staging` | homologação / corte de release | `dev` | **merge commit** |
| `main` | produção — **só release** | `staging` ou `hotfix/*` | **merge commit** + tag + Release |

PR obrigatório em `staging` e `main`. **A `main` só recebe release:** o job `release-guard` do CI
reprova qualquer PR cuja base seja `main` e cujo head não seja `staging` nem `hotfix/*`. Não é
convenção social — é check obrigatório.

`hotfix/*` sai de `main` e **exige backport** `main` → `staging` → `dev`. Sem o backport, a correção
desaparece no próximo release.

O repo `docs` tem só `main` e não exige PR — é o que permite o auto-sync da memória do agente.

## Pull Requests

- Título do PR = conventional commit (vira a mensagem do squash).
- CI verde obrigatório; nenhuma conversation em aberto no merge.
- **Documentação viva:** mudou uso/comportamento → README; mudou o entendimento do produto →
  `knowledge/` no repo `docs`; mudou metadata → label/Issue Type/topics.

## Segurança

- **Vulnerabilidade NUNCA vai em issue pública.** Abra um
  [Security Advisory privado](https://github.com/supremapoker-homegame/homegame/security/advisories/new).
- Segredo vive no 1Password. Nunca em `.env` versionado, log, ou memória versionada.

## Dúvidas

- Processo, convenção, onboarding → repo `docs`.
- Bug ou feature → issue pelo form correto (o board recebe automaticamente).
- Arquitetura, release, rotação de segredo → owner da org.
