# Fluxo de Desenvolvimento e Workflow Git - IA Educa Hub

## 1. Objetivo
Definir regras claras para **QUANDO** fazer commits e pushs, garantindo histórico limpo e alinhamento com ciclo SDD.

## 2. Regra 1: QUANDO FAZER COMMIT

### Condições Obrigatórias
- ✅ **Tarefa Atômica Concluída:** Uma funcionalidade, correção ou documentação completa
- ✅ **Código Funcional:** Não quebra funcionalidades existentes
- ✅ **Sem Debug:** Remover `console.log()`, `debugger`, comentários de teste
- ✅ **Mensagem Clara:** Seguir [COMMIT_CONVENTION.md](COMMIT_CONVENTION.md)
- ✅ **Relacionado:** Apenas arquivos relacionados à mesma tarefa

### Exemplos ✅ BOM

```bash
# ✅ Bom: Adiciona feature completa
git commit -m "feat(site): criar página de ferramentas de IA

- Implementa grid 3x responsivo
- Cards com imagem, descrição, preço
- Filtro por categoria (WIP para próxima fase)

Completa TASKS.md #13
Refs: SPECIFICATION.md (RF02)"

# ✅ Bom: Correção isolada
git commit -m "fix(colors): corrigir contraste do azul primário

Aumentado de #164194 para #1a4fa0 para passar em WCAG AA
Validado com WebAIM Contrast Checker

Refs: ARCHITECTURE.md"

# ✅ Bom: Documentação ou refactor
git commit -m "docs(sdd): atualizar diagrama de arquitetura

Adiciona visão de componentes Astro
Mostra fluxo de dados das páginas

Completa revisão técnica"
```

### Exemplos ❌ RUIM

```bash
# ❌ Ruim: Múltiplas funcionalidades não relacionadas
git commit -m "feat: adiciona prompts e arruma cores"

# ❌ Ruim: Código inacabado/debug
git commit -m "wip: testando login, ainda tem console.log"

# ❌ Ruim: Mensagem vaga
git commit -m "fix: bug"

# ❌ Ruim: Sem referência ao SDD
git commit -m "feat(site): nova coisa"
```

---

## 3. Regra 2: QUANDO FAZER PUSH

### Condições Obrigatórias

- ✅ **Feature Completa:** Todos os commits para aquela funcionalidade feitos
- ✅ **Documentação Atualizada:** SPECIFICATION.md, ARCHITECTURE.md, TASKS.md sincronizados
- ✅ **Revisão Pessoal:** 
  ```bash
  git log --oneline -X  # Ver últimos X commits
  git diff origin/main  # Revisar mudanças
  ```
- ✅ **Testes Passando:** Se houver testes, devem passar
- ✅ **Sem Conflitos:** Branch sincronizado com `origin/main`

### Timing Recomendado

| Situação | Ação |
|----------|------|
| **Fim de uma feature** | Push imediatamente |
| **Fim do dia de trabalho** | Push antes de sair |
| **Antes de pausar projeto** | Push para sincronizar |
| **Mudança em código base** | Pull antes de continuar, depois Push |

### Exemplos ✅ BOM

```bash
# ✅ Bom: Feature completa, documentado
git log --oneline -5  # Revisar últimos 5 commits
git diff origin/main  # Revisar mudanças
git push origin main  # Push limpo

# ✅ Bom: Múltiplos commits relacionados juntos
# (4 commits: feat + docs + fix + refactor para mesma feature)
git push origin main

# ✅ Bom: Antes de mudar de branch/feature
git push origin main
git checkout -b feat/nova-feature
```

### Exemplos ❌ RUIM

```bash
# ❌ Ruim: Push de código ainda em desenvolvimento
git commit -m "wip: começando feature"
git push origin main  # Não faça!

# ❌ Ruim: Documentação não atualizada
# (Feature nova mas TASKS.md não marca como concluído)
git push origin main  # Incompleto!

# ❌ Ruim: Sem revisar o que foi feito
git push origin main  # Surpresa?

# ❌ Ruim: Push de branch pessoal sem PR
# (Se tiver setup de PR, use sempre)
git push origin wip-feature
```

---

## 4. Fluxo SDD: Quando Committar e Pushear

O ciclo SDD define **naturalmente** quando fazer commits e pushs:

```
┌─────────────────────────────────────────────────────────┐
│           CICLO SDD - TIMING DE COMMITS                 │
└─────────────────────────────────────────────────────────┘

FASE A: ESPECIFICAÇÃO
  ↓
  Tarefa: Atualizar SPECIFICATION.md, ARCHITECTURE.md
  Commit: docs(sdd): [descrição]
  Push:   ❌ NÃO - Ainda em planejamento
  
FASE B: VALIDAÇÃO
  ↓
  Tarefa: Revisar com usuário/stakeholder
  Commit: docs(sdd): [revisão/ajustes]
  Push:   ❌ NÃO - Pendente aprovação
  
FASE C: IMPLEMENTAÇÃO
  ↓
  Tarefa: Escrever código/criar componentes
  Commit: feat(escopo): [descrição]
        + fix(escopo): [correção]
        + refactor(escopo): [melhorias]
  Push:   ❌ NÃO - Ainda em desenvolvimento
  
FASE FINAL: VALIDAÇÃO + DOCUMENTAÇÃO
  ↓
  Tarefa: Testes passam, docs sincronizadas
  Commit: docs(sdd): atualizar TASKS.md ✅
  Commit: test(escopo): adicionar testes [opcional]
  Push:   ✅ SIM - PRONTO PARA REMOTO
```

---

## 5. Checklist Pré-Commit

Antes de fazer `git commit`:

- [ ] Código compila/executa sem erros
- [ ] Sem `console.log()`, `debugger`, `// TODO`
- [ ] Sem arquivos não relacionados na mudança
- [ ] Segue estilo do projeto (Tailwind, variáveis CSS, etc)
- [ ] Mensagem segue Conventional Commits
- [ ] Se feature: SPECIFICATION.md reflete a mudança

**Script de Verificação:**
```bash
# Verificar arquivos modificados
git status

# Ver mudanças antes de commitar
git diff

# Verificar se há console.log
grep -r "console.log" src/
grep -r "debugger" src/
```

---

## 6. Checklist Pré-Push

Antes de fazer `git push origin main`:

- [ ] `git log --oneline` mostra commits bem formados
- [ ] `git diff origin/main` mostra mudanças esperadas
- [ ] SPECIFICATION.md atualizado com RFs
- [ ] ARCHITECTURE.md atualizado com mudanças técnicas
- [ ] TASKS.md marca tarefas como `[x]` (concluídas)
- [ ] Sem conflitos: `git pull origin main` rodou ok
- [ ] Feature está 100% completa (não WIP)

**Script de Verificação:**
```bash
# Ver commits a fazer push
git log origin/main..main --oneline

# Ver mudanças em relação ao remoto
git diff origin/main

# Verificar se há conflitos potenciais
git fetch origin
git diff origin/main

# Garantir sincronização
git pull origin main
```

---

## 7. Frequência Recomendada

### Commits
- **Frequência:** A cada 30-60 minutos de trabalho
- **Máximo:** 1 commit por linha de desenvolvimento concluída
- **Mínimo:** 1 commit por feature completa

### Pushs
- **Frequência:** A cada feature completa (pode ser vários commits)
- **Máximo:** Ao fim de cada dia de trabalho
- **Mínimo:** Ao fim de cada sprint/semana

**Exemplo de Jornada:**
```
09:00 - Começa a trabalhar em RF07 (autenticação)
10:30 - Completa componente de login    → git commit
11:15 - Completa integração de API      → git commit
12:00 - Atualiza documentação SDD       → git commit
12:15 - Testa tudo, sem erros           → git push ✅

Resultado: 3 commits, 1 push
```

---

## 8. Integração com GitHub (Futuro)

Quando implementado:
- **Pull Requests:** Cada push abre/atualiza uma PR
- **Branch Rules:** Require review antes de merge
- **Status Checks:** CI/CD deve passar
- **Merge Strategy:** Squash commits (opcional)

Por enquanto: Push direto para `main`.

---

## 9. Exemplos Práticos para IA Educa Hub

### Scenario 1: Adicionar Nova Página

```bash
# FASE A: Documentação
docs/sdd/SPECIFICATION.md ← Adiciona RF08
docs/sdd/TASKS.md        ← Adiciona tarefa

git commit -m "docs(sdd): adicionar RF08 - Página de contato"

# FASE C: Implementação
site/src/pages/contato.astro    ← Nova página
site/src/layouts/BaseLayout.astro ← Adiciona link menu

git commit -m "feat(site): criar página de contato com formulário"

# Validação
docs/sdd/TASKS.md ← Marca como [x]
docs/sdd/ARCHITECTURE.md ← Atualiza estrutura

git commit -m "docs(sdd): atualizar TASKS.md - contato concluído"

# Push final
git push origin main ✅
```

### Scenario 2: Corrigir Bug de Cores

```bash
# Descobriu que azul primário tem contraste baixo

# Especificação
docs/sdd/SPECIFICATION.md ← Documenta mudança

git commit -m "docs(sdd): atualizar cor primária para WCAG AA"

# Implementação
docs/colors.json          ← Muda #164194 → #1a4fa0
site/src/styles/global.css ← Atualiza var(--color-primary)

git commit -m "fix(colors): aumentar contraste azul primário

Alterado de #164194 para #1a4fa0
Validado com WebAIM Contrast Checker (WCAG AA)

Refs: docs/colors.json, ARCHITECTURE.md"

# Push
git push origin main ✅
```

---

## 10. Resumo Rápido

| Pergunta | Resposta |
|----------|----------|
| **Quando commitar?** | Após concluir 1 tarefa atômica, código funcional |
| **Quando pushear?** | Após feature completa + docs + checklist |
| **Frequência de commits?** | A cada 30-60 min de trabalho |
| **Frequência de pushs?** | A cada feature ou 1x/dia |
| **Faço push direto para main?** | Sim, por enquanto (sem PR setup) |
| **Preciso de branch?** | Não obrigatório, main é suficiente |

---

**Última atualização:** 2026-06-17  
**Mantido por:** Agente SDD  
**Versionado em:** docs/sdd/COMMIT_CONVENTION.md + WORKFLOW.md
