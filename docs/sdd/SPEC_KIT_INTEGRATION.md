# Integração com GitHub Spec Kit

Objetivo: adaptar a estratégia de Spec-Driven Development (SDD) do projeto para usar o GitHub Spec Kit como guia e convenções, permitindo especificações executáveis, revisão guiada e geração de artefatos de implementação.

Resumo de passos sugeridos:

1. Estruturar specs em `.github/specs/` com arquivos Markdown seguindo o padrão do Spec Kit (título, propósito, contexto, critérios de aceitação, cenários comportamentais, exemplos de API/UX e notas de teste).
2. Mapear requisitos existentes (RF01–RF07 em `docs/sdd/SPECIFICATION.md`) para specs individuais — começar com `catalogo`, `prompts` e `dashboard`.
3. Atualizar `docs/sdd/TASKS.md` para incluir tarefas de migração e checkpoints de validação (revisão, aceite, implementação).
4. Adicionar templates de PR e checklists que instruam revisores a validar specs antes de aceitar implementações.
5. Gradualmente reaplicar as regras de commits/workflow integrando checks automáticos (CI) que garantam que alterações em código tenham uma spec associada ou referência no PR.

Benefícios imediatos:
- Melhor rastreabilidade entre requisitos e código.
- Revisões de PR focadas em comportamento esperado.
- Facilita documentação viva e onboarding de contribuidores.

Próximos passos recomendados (prioridade):
- Criar specs iniciais em `.github/specs/` para `catalogo` e `prompts` (baseline).
- Atualizar `docs/sdd/TASKS.md` com o plano de migração (checkpointed).
- Opcional: adicionar um workflow GitHub Actions que valide o formato das specs e que PRs referenciem uma spec.

Referências:
- GitHub Spec Kit: https://github.com/github/spec-kit
