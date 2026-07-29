# Política de segurança — Suprema Homegame

## Reportar uma vulnerabilidade

**Não abra issue pública.** Issue é visível para todo mundo com acesso ao repo, e um relato público
transforma a vulnerabilidade em instrução de exploração antes de existir correção.

Use o canal privado:
**[Security Advisory](https://github.com/supremapoker-homegame/homegame/security/advisories/new)**
(aba *Security* → *Report a vulnerability*).

Inclua, se possível:

- o que dá para fazer explorando a falha (impacto), não só onde ela está;
- passos para reproduzir;
- versão / branch / ambiente;
- `arquivo:linha` se você já localizou.

**Não inclua credencial real** no relato. Se você encontrou um segredo exposto, diga **onde** está e o
**tipo** — não cole o valor. Segredo exposto é incidente: ele precisa ser **rotacionado**, não só
removido do código (o histórico do git guarda).

## Escopo

Os repos da org: `homegame` (código) e `docs` (hub de documentação e config).

## O que fazemos ao receber

1. Confirmamos o recebimento.
2. Reproduzimos e classificamos a severidade (P0–P3).
3. Corrigimos — `hotfix/*` a partir de `main` quando for P0, com backport obrigatório para `staging` e
   `dev`.
4. Registramos o achado em `knowledge/10-gaps-auditoria/` no repo `docs`, com veredito.

## Práticas do projeto

- Segredo no 1Password, nunca hardcoded, nunca versionado.
- `gitleaks` obrigatório no CI, além dos hooks locais de scan em Write/Edit e Bash.
- `main` protegida: sem force-push, sem delete, e só recebe release.
- Auditoria orientada aos gaps já mapeados (skill `security-audit-homegame`), com **verificação
  adversarial obrigatória** — achado sem veredito não entra no registro.
