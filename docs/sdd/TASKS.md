# Backlog de Execução

## Fase 1: Inicialização (Concluída)
- [x] 1. Criar projeto Astro em `/site` (template minimal).
- [x] 2. Instalar Tailwind CSS.
- [x] 3. Criar `src/layouts/BaseLayout.astro` com Navbar (Home, Ferramentas, Prompts, Dashboard).
- [x] 4. Criar páginas vazias `index.astro`, `ferramentas.astro`, `dashboard-redirect.astro`.

## Fase 2: Padronização de Cores
- [x] 5. Criar `/docs/colors.json` com paleta centralizada SENAI.
- [x] 6. Atualizar `/site/src/styles/global.css` com variáveis CSS da paleta.
- [x] 7. Atualizar `dashboard_final_v2.html` para usar cores padronizadas.
- [x] 8. Validar consistência visual entre site e dashboard.

## Fase 3: Diretrizes de Commits (Concluída)
- [x] 9. Criar `docs/sdd/COMMIT_CONVENTION.md` com padrão Conventional Commits.
- [x] 10. Criar `.github/CONTRIBUTING.md` com guia de contribuição.
- [x] 11. Documentar tipos de commits alinhados com SDD (feat, fix, docs, style, refactor, test, chore, perf).
- [x] 12. Adicionar exemplos práticos para IA Educa Hub.

## Fase 4: Workflow de Commits e Pushs (Concluída)
- [x] 13. Criar `docs/sdd/WORKFLOW.md` com regras de timing.
- [x] 14. Documentar Regra 1: QUANDO fazer commits (tarefa atômica concluída).
- [x] 15. Documentar Regra 2: QUANDO fazer pushs (feature completa + docs).
- [x] 16. Documentar Regra 3: Fluxo SDD define naturalmente o timing.

## Fase 5: Exportação e Documentação (Atualizada)
- [x] 17. Ajustar célula `DASHBOARD HTML` para usar layout Flexbox e responsivo (corrigido)
- [x] 18. Gerar `dashboard_final_v2.html` a partir do notebook e validar inclusão das 14 visualizações (concluído)
- [x] 19. Revisar CSS de impressão e garantir que o dashboard seja print-friendly (ajustes aplicados no notebook)
- [x] 20. Atualizar `README.md` com instruções de exportação e impressão (concluído)

Observações:
- As alterações de exportação foram implementadas no notebook `[final]_IAEduca_Pipeline.ipynb` na célula `DASHBOARD HTML`.
- O HTML gerado para export é `dashboard_final_v2.html` (localmente gerado durante validação).
- Próximo passo: criar PR com as alterações do notebook e documentação.

