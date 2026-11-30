# Roteiro de execução (N3 – Parte 2)

Pré-requisito: environment `production` com revisor obrigatório `raonizfr-ops`.

1. **Q1:** abrir Issue (template "Mudança"), branch `feature/<n>-limitar-action-type`, aplicar o patch da regra, abrir PR `feat(actions): ...` com `Closes #<n>`, aguardar o CI verde. Não fazer merge.
2. **Q2:** com o workflow CD na `main`, criar tag `vX.Y.Z` em commit aprovado (`git tag v1.0.0 && git push origin v1.0.0`), aprovar em Review deployments e usar os links da Release, do commit, do PR, da Issue e do CI.
3. **Q3:** precisa de duas Releases (ex.: v1.0.0 e v1.1.0). Actions → Rollback → Run workflow com a tag anterior, aprovar; conferir o selo Latest; abrir Issue "Incidente"; rodar o Rollback de novo com a tag mais recente.
