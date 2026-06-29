# Guia Rápido — Adoção do GitHub Spec Kit

Objetivo: fornecer um passo-a-passo prático para criar, revisar e manter specs no repositório, garantindo rastreabilidade entre requisitos e implementação.

1) Onde colocar
- Specs devem residir em `.github/specs/` com sufixo `.spec.md`.

2) Estrutura mínima de uma spec
- Frontmatter YAML (entre `---`):
  - `title`: título curto
  - `status`: `draft` | `review` | `implemented` | `deprecated`
  - `owners`: lista de responsáveis (ex.: ['@iaeduca'])
  - `related_rf`: (opcional) referência ao RF em `docs/sdd/SPECIFICATION.md`

- Corpo da spec deve conter: propósito, contexto, critérios de aceitação, cenários/flujo, modelo de dados (se aplicável), notas de teste.

3) Convenções de nomeação
- Use `kebab-case` descritivo: `catalogo.spec.md`, `prompts.spec.md`.

4) Fluxo de vida da spec
- `draft` → autor cria spec e abre PR.
- `review` → após revisão inicial; revisores validam critérios.
- `implemented` → quando a implementação cobre todos os critérios de aceitação.
- `deprecated` → quando substituída ou removida.

5) Checklist rápido ao criar/editar uma spec (adicionar ao corpo do PR)
- [ ] Frontmatter presente e válido (`title`, `status`, `owners`).
- [ ] Critérios de aceitação claros e testáveis.
- [ ] Cenários básicos escritos (Gherkin-like ou descrição simples).
- [ ] Exemplo de dados/seed quando aplicável (colocar em `site/src/content/...`).

6) Como referenciar uma spec em um PR
- No corpo do PR inclua: `Spec: .github/specs/<nome-da-spec>.md`.

7) Testes e validação automática
- O repositório já inclui `scripts/validate_specs.py` e um workflow (`.github/workflows/validate-specs.yml`) que executa validações básicas em PRs.
- Execute localmente para checar suas specs:
```bash
python3 scripts/validate_specs.py
```

8) Boas práticas
- Mantenha specs pequenas e focadas — uma spec por comportamento/feature principal.
- Atualize o campo `status` conforme o progresso (autor ou mantenedor atualiza para `implemented`).
- Para alterações de dados ou schema, atualize `docs/sdd/ARCHITECTURE.md` e as specs relacionadas.

9) Exemplo de frontmatter
```yaml
---
title: Exemplo de Spec
status: draft
owners: ['@iaeduca']
related_rf: RF02
---
```

Se precisar, gerarei um template de spec adicional com campos extras (impacto, risco, dependências). Deseja que eu crie esse template agora?
