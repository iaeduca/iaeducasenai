# Convenção de Commits - IA Educa Hub

## 1. Objetivo
Estabelecer um padrão claro e consistente para mensagens de commit, facilitando rastreabilidade, automação e compreensão do histórico de desenvolvimento.

## 2. Formato Padrão (Conventional Commits)

```
<tipo>(<escopo>): <mensagem breve>

<descrição detalhada (opcional)>

<footer (opcional)>
```

### Estrutura Detalhada

- **tipo**: Categoria da mudança (obrigatório)
- **escopo**: Área afetada entre parênteses (opcional)
- **mensagem**: Descrição breve em imperativo, até 50 caracteres
- **descrição**: Explicação detalhada do porquê (máx. 72 caracteres por linha)
- **footer**: Referências a issues/PRs e breaking changes

## 3. Tipos de Commit

| Tipo | Uso | Exemplo |
|------|-----|---------|
| **feat** | Nova funcionalidade | `feat(site): adicionar página de prompts` |
| **fix** | Correção de bug | `fix(colors): corrigir tom de azul primário` |
| **docs** | Apenas documentação | `docs(sdd): atualizar arquitetura` |
| **style** | Formatação, sem lógica | `style(site): remover espaços em branco` |
| **refactor** | Reorganização de código | `refactor(dashboard): extrair função de cores` |
| **test** | Testes (add/modify/remove) | `test(site): adicionar testes de navbar` |
| **chore** | Build, deps, config | `chore(deps): atualizar tailwind para v4.3` |
| **perf** | Otimização de performance | `perf(site): minificar CSS global` |

## 4. Escopos do Projeto

Escopos recomendados para IA Educa Hub:

- **site**: Projeto Astro em `/site`
- **dashboard**: Dashboard HTML em `/dashboard_final_v2.html`
- **colors**: Sistema de cores centralizado
- **sdd**: Documentação SDD (docs/sdd/)
- **config**: Configuração geral (.devcontainer, astro.config.js, etc)
- **ci**: Integração contínua e automação

## 5. Exemplos Práticos

### ✅ Bons Exemplos

```
feat(site): criar layout base com navbar SENAI

- Implementa BaseLayout.astro com navegação
- Aplica paleta de cores centralizada (#164194, #E84910, etc)
- Inclui footer com copyright

Refs: TASKS.md #5
```

```
fix(colors): atualizar azul primário em global.css

O tom anterior (#111e3f) não correspondia à paleta SENAI.
Alterado para #164194 (azul escuro oficial).

Closes: #42
```

```
docs(sdd): documentar convenção de commits

Adiciona COMMIT_CONVENTION.md com padrão Conventional Commits
e exemplos alinhados com o projeto IA Educa.

Refs: TASKS.md #9
```

```
chore(deps): adicionar tailwind css ao site

Executa: npx astro add tailwind --yes
Versão: tailwindcss@^4.3.1

Refs: TASKS.md #3
```

### ❌ Exemplos Ruins

```
update stuff              # Vago, sem tipo
feat: nova coisa          # Sem escopo, mensagem vaga
FIX(SITE): FIX BUG        # Maiúsculas, não imperativo
feat(site,dashboard):...  # Múltiplos escopos
```

## 6. Regras Obrigatórias

1. **Tipo obrigatório** em minúsculas
2. **Mensagem breve** em português (imperativo: "adicionar", não "adicionado")
3. **Sem ponto final** na mensagem breve
4. **Máx. 50 caracteres** na primeira linha
5. **Escopo entre parênteses**, sem espaço após tipo
6. **Descrição detalhada** separada por linha em branco
7. **Referenciar issues** com `Closes:` ou `Refs:` no footer

## 7. Breaking Changes

Se a mudança quebra compatibilidade, adicionar no footer:

```
BREAKING CHANGE: descrição da mudança incompatível
```

Exemplo:
```
refactor(colors): renomear variável CSS

BREAKING CHANGE: --color-primary renomeada para --senai-primary
Atualize seus imports em todos os arquivos.
```

## 8. Ciclo SDD e Commits

Alinhe commits com o ciclo SDD:

| Fase SDD | Tipo Commit | Exemplo |
|----------|-------------|---------|
| **Especificação** | docs | `docs(sdd): atualizar SPECIFICATION.md` |
| **Implementação** | feat/fix/refactor | `feat(site): implementar catálogo` |
| **Validação** | test | `test(site): validar navbar` |

## 9. Validação Automática (Futuro)

Quando implementado `.commitlintrc.json`, commits serão validados automaticamente.

Até lá, revise manualmente antes de fazer push.

## 10. Workflow: Timing de Commits e Pushs

Ver [WORKFLOW.md](WORKFLOW.md) para:
- Regra 1: QUANDO fazer commits
- Regra 2: QUANDO fazer pushs
- Regra 3: Fluxo SDD alinhado com timing
- Checklists pré-commit e pré-push
- Exemplos práticos

## 11. Recursos Adicionais

- **Conventional Commits:** https://www.conventionalcommits.org/
- **SemVer:** https://semver.org/lang/pt_BR/
- **Commitizen:** Ferramenta interativa para commits (opcional)
- **WORKFLOW.md:** Guia de timing para commits e pushs

---

**Última atualização:** 2026-06-17  
**Mantido por:** Agente SDD  
**Status:** Ativo desde Fase 3 do TASKS.md  
**Complementado por:** docs/sdd/WORKFLOW.md (Fase 4)
