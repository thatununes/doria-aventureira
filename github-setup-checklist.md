# ✅ GitHub Setup Checklist - DorIA Aventureira

> Tudo que você precisa fazer para publicar este projeto no GitHub de forma profissional

---

## 📋 Pre-Upload Checklist

### Arquivos Obrigatórios
- [x] `.gitignore` ✅
- [x] `.env.example` ✅
- [x] `package.json` ✅
- [x] `README.md` ✅
- [x] `ROADMAP.md` ✅
- [x] `ARCHITECTURE.md` ✅
- [x] `CONTRIBUTING.md` ✅
- [x] `PROJECT_SUMMARY.md` ✅
- [ ] `LICENSE` (adicione MIT license)
- [ ] `.editorconfig`
- [ ] `.eslintrc.json`
- [ ] `jest.config.js`
- [ ] `Dockerfile` (opcional)
- [ ] `docker-compose.yml` (opcional)

### Documentação Técnica
- [x] `docs/MINIAPP_SPECS.md` ✅
- [ ] `docs/API.md`
- [ ] `docs/SETUP.md`
- [ ] `docs/DATABASE_SCHEMA.md`
- [ ] `docs/DEPLOYMENT.md`

### Pastas Vazias (estrutura)
- [ ] `src/` (criar estrutura base)
- [ ] `tests/` (criar pastas)
- [ ] `docs/` (criar docs adicionais)
- [ ] `scripts/` (criar scripts)
- [ ] `public/` (criar assets)

---

## 🔑 Passo-a-Passo: Criando Repositório

### 1. Criar Repositório no GitHub

```bash
# Go to https://github.com/new

# Fill in:
Repository name: doria-aventureira
Description: Immersive, gamified travel itinerary generator that creates personalized interactive HTML mini-apps
Visibility: Public (ou Private agora, mude depois)
Initialize: ☐ (não inicialize, vamos fazer localmente)
```

### 2. Adicionar Arquivos Localmente

```bash
# Crie pasta local
mkdir doria-aventureira
cd doria-aventureira

# Initialize git
git init

# Copie TODOS os arquivos criados acima para esta pasta:
# ├── .gitignore
# ├── .env.example
# ├── package.json
# ├── README.md
# ├── ROADMAP.md
# ├── ARCHITECTURE.md
# ├── CONTRIBUTING.md
# ├── PROJECT_SUMMARY.md
# └── docs/
#     └── MINIAPP_SPECS.md

# Crie arquivos adicionais recomendados (veja abaixo)
```

### 3. Criar Arquivos Adicionais Recomendados

#### `LICENSE` (MIT)

```bash
# Copie MIT license template
# https://opensource.org/licenses/MIT
# Adicione ao arquivo: LICENSE
```

#### `.editorconfig`

```
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.js]
indent_style = space
indent_size = 2

[*.json]
indent_style = space
indent_size = 2

[*.md]
trim_trailing_whitespace = false
```

#### `.eslintrc.json`

```json
{
  "env": {
    "node": true,
    "es2021": true,
    "jest": true
  },
  "extends": ["airbnb-base"],
  "parserOptions": {
    "ecmaVersion": 12,
    "sourceType": "module"
  },
  "rules": {
    "no-console": "warn",
    "no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "no-param-reassign": "warn"
  }
}
```

#### `jest.config.js`

```javascript
export default {
  testEnvironment: 'node',
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/server.js',
    '!src/index.js'
  ],
  coveragePathIgnorePatterns: [
    '/node_modules/',
    '/tests/'
  ],
  testMatch: [
    '**/__tests__/**/*.js',
    '**/tests/**/*.test.js'
  ]
};
```

#### `.prettierrc`

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always"
}
```

#### `Dockerfile` (Opcional)

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY src ./src
COPY .env.example .env

EXPOSE 3000

CMD ["npm", "start"]
```

#### `docker-compose.yml` (Opcional)

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DB_HOST=db
      - REDIS_HOST=redis
    depends_on:
      - db
      - redis

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=doria_aventureira
      - POSTGRES_USER=doria_dev
      - POSTGRES_PASSWORD=dev_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### 4. Fazer Commit Inicial

```bash
git add .
git commit -m "initial: project structure and documentation

- Add comprehensive README with features and quick start
- Add ROADMAP with 3-phase development plan
- Add ARCHITECTURE with design patterns and data flows
- Add CONTRIBUTING guidelines
- Add PROJECT_SUMMARY for quick reference
- Add MINIAPP_SPECS with technical specifications
- Add .gitignore, .env.example, package.json
- Add ESLint, Prettier, Jest configuration
- Add Dockerfile and docker-compose setup"
```

### 5. Conectar com GitHub

```bash
# Adicione remote (copie URL do seu repo criado)
git remote add origin https://github.com/SEU_USUARIO/doria-aventureira.git

# Rename branch (se necessário)
git branch -M main

# Push para GitHub
git push -u origin main
```

---

## 🏷️ GitHub Settings

### Branch Protection (Importante!)

1. Vá para **Settings** → **Branches**
2. Clique em "Add rule"
3. Configure:
   - [x] Require pull request reviews before merging
   - [x] Require status checks to pass before merging
   - [x] Include administrators

### Secrets (para CI/CD depois)

**Settings** → **Secrets and variables** → **Actions**

```
DATABASE_URL = postgresql://...
JWT_SECRET = seu_jwt_secret
OPENAI_API_KEY = sua_openai_key
```

### Topics (para descoberta)

Vá para **About** (repositório page) e adicione:
```
travel, itinerary, gamification, adventure, generator, tourism, html, nodejs
```

---

## 🔧 GitHub Actions (CI/CD - Opcional Agora)

Crie `.github/workflows/tests.yml`:

```yaml
name: Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: doria_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
    - uses: actions/checkout@v3
    
    - name: Use Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - run: npm ci
    - run: npm run lint
    - run: npm test -- --coverage
    
    - uses: codecov/codecov-action@v3
      if: always()
```

---

## 📌 README Badges (Adicione ao topo do README.md)

```markdown
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Issues](https://img.shields.io/github/issues/seu-usuario/doria-aventureira)](https://github.com/seu-usuario/doria-aventureira/issues)
[![GitHub Stars](https://img.shields.io/github/stars/seu-usuario/doria-aventureira)](https://github.com/seu-usuario/doria-aventureira)
[![npm package](https://img.shields.io/npm/v/doria-aventureira)](https://www.npmjs.com/package/doria-aventureira)
```

---

## 📝 Criar Issues Template

Crie `.github/ISSUE_TEMPLATE/bug_report.md`:

```markdown
---
name: Bug report
about: Create a report to help us improve
title: '[BUG] '
labels: 'bug'
assignees: ''
---

## Describe the bug
A clear and concise description of what the bug is.

## To Reproduce
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '...'
3. See error

## Expected behavior
A clear and concise description of what you expected to happen.

## Screenshots
If applicable, add screenshots to help explain your problem.

## Environment
- OS: [e.g. macOS, Ubuntu]
- Node version: [e.g. 18.0.0]
- npm version: [e.g. 9.0.0]

## Additional context
Add any other context about the problem here.
```

---

## 🎯 Publicação Final Checklist

### Antes de fazer push:
- [ ] Todos os arquivos criados (✅ acima)
- [ ] `.env.example` configured corretamente
- [ ] `package.json` atualizado com versão `0.1.0`
- [ ] README.md com Getting Started funcional
- [ ] ROADMAP.md bem definido
- [ ] Nenhum arquivo com `.env` (apenas `.env.example`)
- [ ] Nenhuma chave de API em código
- [ ] `.gitignore` completo
- [ ] LICENSE adicionada (MIT recomendado)

### Configuração GitHub:
- [ ] Repositório criado (público)
- [ ] Settings atualizadas
- [ ] Branches protection ativada
- [ ] Topics adicionados
- [ ] About seção preenchida
- [ ] GitHub Actions workflow pronto

### Documentação:
- [ ] README.md completo
- [ ] ROADMAP.md claro
- [ ] ARCHITECTURE.md explicado
- [ ] CONTRIBUTING.md detalhado
- [ ] API.md (básico ao menos)
- [ ] Links internos funcionam

---

## 🚀 Dia 1: Publicação

```bash
# Final check
git status
git log --oneline

# Push final
git push -u origin main

# Visite seu repo em:
# https://github.com/seu-usuario/doria-aventureira
```

---

## 📢 Depois da Publicação

### 1. Divulgar Projeto
- [ ] Postar no LinkedIn
- [ ] Compartilhar no Dev.to
- [ ] Adicionar ao GitHub Showcase (se desejar)
- [ ] Compartilhar em comunidades relevantes

### 2. Monitorar
- [ ] Responder issues
- [ ] Revisar PRs
- [ ] Manter documentação atualizada

### 3. Continuar Desenvolvendo
- [ ] Seguir ROADMAP.md
- [ ] Abrir issues para features
- [ ] Mergear PRs regularmente
- [ ] Manter changelog atualizado

---

## 📊 GitHub Stats to Track

```
- Stars ⭐
- Forks 🍴
- Issues 📝
- Pull Requests 🔄
- Discussions 💬
- Contributors 👥
```

---

## 🎓 Good First Issues para Contributors

Template para criar issues para novatos:

```markdown
# [good first issue] Setup basic authentication

## Description
Implement JWT-based authentication for the DorIA Aventureira API.

## Tasks
- [ ] Create auth models
- [ ] Implement registration endpoint
- [ ] Implement login endpoint
- [ ] Add JWT validation middleware
- [ ] Write tests

## Resources
- JWT Documentation: https://jwt.io
- Express Middleware: https://expressjs.com/en/guide/using-middleware.html

## Estimated time
3-5 hours

## Expected skill level
Intermediate Node.js/JavaScript
```

---

## 🔗 Checklist Rápido Antes do Push

```bash
# 1. Verificar todos os arquivos estão lá
ls -la | grep -E "^-.*\.(md|json|js)$"

# 2. Verificar .gitignore
cat .gitignore | head -20

# 3. Verificar package.json
cat package.json | grep -E "name|version|description"

# 4. Verificar README
head -20 README.md

# 5. Fazer commit
git add .
git commit -m "initial: complete project structure"

# 6. Push
git push -u origin main
```

---

## 💡 Pro Tips

1. **Commits significativos:** Cada commit deve ser um change lógico
2. **PRs bem documentadas:** Sempre descrever o que foi feito e por quê
3. **Responder rapidamente:** Engajar com contributors
4. **Manter documentação:** Atualizar README/ROADMAP com progresso
5. **Release notes:** Criar tags/releases para milestones
6. **Community:** Responder issues mesmo pequenas

---

<div align="center">

✅ **Ready to Push to GitHub!**

Você tem tudo que precisa para publicar um projeto profissional.

Boa sorte! 🚀

</div>