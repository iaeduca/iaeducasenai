# PR Checklist — Integração com Spec Kit

Objetivo: garantir que todo Pull Request que implemente funcionalidades siga o fluxo Spec-Driven Development e referencie uma spec quando aplicável.

1. Referência à Spec
- Todo PR que altera comportamento funcional deve referenciar uma spec existente em `.github/specs/` ou criar uma nova spec como parte do PR.
- Exemplo no corpo do PR: `Spec: .github/specs/catalogo.spec.md`.

2. Conteúdo mínimo do PR
- Resumo conciso do que foi feito.
- Link para a spec (se houver).
- Tipo de alteração (feat/fix/docs/etc.).
- Checklist de submissão preenchido.

3. Revisão — itens para o revisor
- Verificar se os critérios de aceitação da spec estão cobertos.
- Executar passos manuais descritos em "Como testar manualmente".
- Confirmar se as mudanças de UI/UX coincidem com a spec (quando aplicável).
- Checar se o PR inclui testes ou notas de teste suficientes.

4. Pós-aceitação
- Se o PR altera o modelo de dados, atualize `docs/sdd/ARCHITECTURE.md` e as specs relacionadas.
- Marcar a spec como `status: implemented` se a implementação cobrir totalmente os critérios de aceitação.

5. Exemplo de corpo de PR (use como template)

---
Resumo: Implementa listagem do catálogo com filtros.

Spec: .github/specs/catalogo.spec.md

Tipo: feat

Checklist:
- [x] Spec referenciada
- [x] Commit conforme Conventional Commits
- [x] Build e lint locais OK
- [ ] Testes automatizados (não aplicável)

Como testar:
1. Abrir `/ferramentas`
2. Verificar que os 3 exemplos aparecem
3. Filtrar por `NLP` e validar resultados
---
