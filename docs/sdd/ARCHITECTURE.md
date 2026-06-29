# Arquitetura Técnica

## Stack
- **Framework:** Astro (SSG) + HTML/CSS (Dashboard).
- **Estilo:** Tailwind CSS com arquivo centralizado de constantes de cores.

## Paleta de Cores Unificada (SENAI)
| Uso | Cor | Código | Classe Tailwind |
|-----|-----|--------|------------------|
| Primária | Azul Escuro | `#164194` | `bg-blue-950` / `text-blue-950` |
| Secundária | Azul Claro | `#008BD2` | `bg-blue-500` / `text-blue-500` |
| Destaque | Vermelho/Laranja | `#E84910` | `bg-orange-600` / `text-orange-600` |
| Suporte Verde | Verde | `#52AE32` | `bg-green-500` / `text-green-500` |
| Suporte Turquesa | Turquesa | `#6CC2BA` | `bg-teal-500` / `text-teal-500` |
| Neutro | Cinza Claro | `#f9fafb` | `bg-gray-50` / `text-gray-50` |

## Estrutura
- **Site:** Projeto em `/site` com Astro + Tailwind.
- **Dashboard:** HTML puro em `/dashboard_final_v2.html`.
- **Constantes de Cores:** Arquivo centralizado `/docs/colors.json` para ambos os projetos.
- **Conteúdo:** `/site/src/content` para Markdown, `/site/src/pages` para rotas, `/site/src/layouts` para layout base.

## Diretrizes de Desenvolvimento

### Commits (Conventional Commits)
- **Documento:** `docs/sdd/COMMIT_CONVENTION.md`
- **Padrão:** `<tipo>(<escopo>): <mensagem>`
- **Tipos:** feat, fix, docs, style, refactor, test, chore, perf
- **Exemplos:** 
  - `feat(site): criar catálogo de ferramentas`
  - `fix(colors): corrigir azul primário`
  - `docs(sdd): documentar convenção`

### Contribuição
- **Documento:** `.github/CONTRIBUTING.md`
- **Fluxo:** Fork → Branch → Commit → PR
- **Revisor:** Mantenedores do projeto

### Workflow (Commit/Push Timing)
- **Documento:** `docs/sdd/WORKFLOW.md`
- **Regra 1:** Commit após tarefa atômica concluída (código funcional)
- **Regra 2:** Push após feature completa + docs sincronizadas
- **Regra 3:** Fluxo SDD (Spec → Impl → Commit → Push) define timing
- **Checklist:** Pré-commit e pré-push obrigatórios

## Spec-Driven Development (GitHub Spec Kit)

Este projeto adotará gradualmente o GitHub Spec Kit para estruturar specs avaliáveis que sirvam de contrato entre product e implementação.

- Local das specs: `.github/specs/` (Markdown).
- Cada spec deve conter: título, contexto, critérios de aceitação, cenários, modelo de dados e notas de teste.
- Fluxo recomendado: criar spec → revisão (PR) → implementar com referência à spec → testes e CI que validem conformidade básica.

Referência de execução: `docs/sdd/SPEC_KIT_INTEGRATION.md` contém o plano detalhado.
