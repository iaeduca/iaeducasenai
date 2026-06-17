# Guia de Contribuição - IA Educa Hub

Obrigado por contribuir para o **IA Educa Hub**! Este guia ajudará você a entender nosso processo de desenvolvimento.

## 🚀 Quick Start

1. **Faça um fork** do repositório
2. **Crie uma branch** para sua feature: `git checkout -b feat/sua-feature`
3. **Siga a Convenção de Commits** (veja [COMMIT_CONVENTION.md](../docs/sdd/COMMIT_CONVENTION.md))
4. **Teste suas mudanças** antes de fazer commit
5. **Abra um Pull Request** descrevendo sua contribuição

## 📋 Tipos de Contribuição

### 🎯 Novas Funcionalidades (feat)
- Adicione a funcionalidade em uma branch isolada
- Atualize a documentação SDD (`docs/sdd/SPECIFICATION.md`)
- Adicione testes se aplicável
- Commit: `feat(escopo): descrição`

### 🐛 Correção de Bugs (fix)
- Descreva o bug no commit
- Referencie issues existentes
- Commit: `fix(escopo): descrição`

### 📚 Documentação (docs)
- Atualize `docs/sdd/` quando necessário
- Mantenha README.md sincronizado
- Commit: `docs(escopo): descrição`

### 🎨 Estilo e Formatação (style)
- Sem alteração de lógica
- Respeite Tailwind CSS e variáveis CSS
- Commit: `style(escopo): descrição`

### ♻️ Refatoração (refactor)
- Melhore código sem alterar funcionalidade
- Mantenha testes passando
- Commit: `refactor(escopo): descrição`

## 🏗️ Estrutura do Projeto

```
ia_educa/
├── .github/
│   ├── CONTRIBUTING.md (este arquivo)
│   └── copilot-instructions.md
├── .devcontainer/
│   └── devcontainer.json
├── docs/
│   ├── sdd/
│   │   ├── SPECIFICATION.md
│   │   ├── ARCHITECTURE.md
│   │   ├── TASKS.md
│   │   └── COMMIT_CONVENTION.md
│   └── colors.json
├── site/
│   ├── src/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── styles/
│   └── package.json
├── dashboard_final_v2.html
└── README.md
```

## 📖 Documentação SDD

Antes de contribuir, leia:
- **[SPECIFICATION.md](../docs/sdd/SPECIFICATION.md)** - O que o projeto faz
- **[ARCHITECTURE.md](../docs/sdd/ARCHITECTURE.md)** - Como é construído
- **[TASKS.md](../docs/sdd/TASKS.md)** - Trabalho planejado
- **[COMMIT_CONVENTION.md](../docs/sdd/COMMIT_CONVENTION.md)** - Como fazer commits

## 🎨 Diretrizes de Design

### Paleta de Cores
Todas as cores estão centralizadas em `/docs/colors.json`:

```css
--color-primary: #164194;      /* Azul Escuro */
--color-secondary: #008BD2;    /* Azul Claro */
--color-accent: #E84910;       /* Vermelho/Laranja */
```

Use `style="color: var(--color-primary);"` em vez de hardcoded.

### Estilos
- Use **Tailwind CSS** para classes
- Use **CSS Variables** para cores
- Mantenha responsividade (mobile-first)

## 🧪 Testes

Antes de submeter:
```bash
cd site
npm run dev
# Teste visualmente em http://localhost:4321
```

## ✅ Checklist antes de PR

- [ ] Segui a Convenção de Commits
- [ ] Atualizei documentação SDD se necessário
- [ ] Testei localmente
- [ ] Não há conflitos com `main`
- [ ] Commits estão limpos e bem documentados

## 🤝 Processo de Review

1. Seu PR será revisado pelos mantenedores
2. Solicitações de mudança podem ser feitas
3. Após aprovação, será feito merge em `main`
4. Parabéns! Você contribuiu! 🎉

## ❓ Dúvidas?

- Abra uma **Issue** para discutir
- Veja exemplos em **[COMMIT_CONVENTION.md](../docs/sdd/COMMIT_CONVENTION.md)**
- Consulte a **[ARCHITECTURE.md](../docs/sdd/ARCHITECTURE.md)**

---

**Obrigado por contribuir para IA Educa Hub!** 🚀

**Última atualização:** 2026-06-17
