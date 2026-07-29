<!--
Titulo do PR = Conventional Commit (ex.: "feat(mesa): adiciona limite de jogadores").
No squash para dev ele vira a mensagem do commit e alimenta as notas de release.
-->

## O que este PR faz

<!-- Uma frase. O que muda para quem usa. -->

## Por que

<!-- Motivacao. Vincule a issue: Closes #NN  /  Ref: EPIC-NN -->

Closes #

## Como foi testado

<!-- O comando que voce rodou e a saida. "Deve funcionar" nao conta. -->

- [ ] Rodei localmente e conferi a saida
- [ ] Validado em staging (obrigatorio para PR de promocao)

## Tipo de mudanca

- [ ] `feat` — funcionalidade nova
- [ ] `fix` — correcao de bug
- [ ] `refactor` — muda a forma, nao o comportamento
- [ ] `chore` / `ci` — manutencao, pipeline
- [ ] `docs` — so documentacao
- [ ] `perf` / `test`

## Checklist

- [ ] Titulo do PR em Conventional Commit, 1a linha <= 72 chars
- [ ] **Base correta**: `dev` para feature/fix · `staging` para promocao · `main` **somente** via
      `/release` a partir de `staging` (ou `hotfix/*`) — o job `release-guard` reprova o resto
- [ ] **Metodo de merge correto**: squash para `dev` · merge commit para `staging`/`main`
- [ ] Nenhum secret no diff (nem em exemplo, nem em comentario)
- [ ] Nenhum hook pulado (`--no-verify`)
- [ ] CI verde

### Documentacao viva

- [ ] Atualizei o **README** do repo se mudou uso, comportamento ou setup
- [ ] Atualizei o repo **`docs`** (`knowledge/<NN-tema>/`) se mudou o entendimento do produto
- [ ] Atualizei a **metadata do GitHub**: label, Issue Type, e description/topics se aplicavel

## Risco

- [ ] Baixo · [ ] Medio · [ ] Alto — <justifique se Medio/Alto>

## Notas adicionais
