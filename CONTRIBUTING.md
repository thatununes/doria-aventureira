# 🤝 CONTRIBUTING - DorIA Aventureira

> Guia para contribuidores - Como ajudar no desenvolvimento

---

## 👋 Bem-vindo Contribuidor!

Obrigado por considerar contribuir para **DorIA Aventureira**! Este documento fornece diretrizes e instruções para colaborar.

### Código de Conduta
Estamos comprometidos com a criação de um ambiente acolhedor. Todos os participantes devem:
- ✅ Ser respeitosos e inclusivos
- ✅ Aceitar críticas construtivas
- ✅ Focar no que é melhor para a comunidade
- ❌ Sem assédio, discriminação ou comportamento tóxico

---

## 🚀 Como Começar

### 1. Fork o Repositório
```bash
# Visite https://github.com/seu-usuario/doria-aventureira
# Clique em "Fork" no canto superior direito
```

### 2. Clone Seu Fork
```bash
git clone https://github.com/SEU_USUARIO/doria-aventureira.git
cd doria-aventureira
```

### 3. Adicione Upstream (Para Stay Synced)
```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/doria-aventureira.git
git fetch upstream
```

### 4. Crie Uma Branch
```bash
# Branch feature
git checkout -b feature/AmazingFeature

# Branch bugfix
git checkout -b bugfix/CriticalIssue

# Branch documentation
git checkout -b docs/BetterDocs
```

### 5. Install & Setup
```bash
npm install
cp .env.example .env
# Configure .env com suas credenciais locais
npm run seed  # (opcional)
npm run dev   # Inicie em modo desenvolvimento
```

---

## 📝 Workflow de Contribuição

### Passo 1: Escolha uma Issue
```
Procure por issues com labels:
├─ good first issue (novatos)
├─ help wanted
├─ enhancement (feature request)
└─ bug (correção de bug)
```

**Se não houver issue:** Abra uma discussão antes de começar!

### Passo 2: Trabalhe na Sua Branch

```bash
# Sempre puxe a versão mais recente
git fetch upstream
git rebase upstream/main

# Faça seus commits
git add .
git commit -m "tipo: descrição clara em inglês"
```

**Tipos de commit:**
```
feat:      Nova funcionalidade
fix:       Correção de bug
docs:      Mudanças de documentação
style:     Formatação, sem mudança lógica
refactor:  Reorganização de código
test:      Adicionar/atualizar testes
chore:     Atualizações de dependências
```

**Exemplos:**
```bash
git commit -m "feat: add weather-aware recommendations to itinerary"
git commit -m "fix: prevent localStorage overflow in miniapp"
git commit -m "docs: update API documentation for adventures endpoint"
```

### Passo 3: Rode Testes Localmente

```bash
# Todos os testes
npm test

# Watch mode
npm run test:watch

# Com cobertura
npm test -- --coverage

# Linting
npm run lint
npm run format
```

**Certifique-se de:**
- ✅ Todos os testes passam
- ✅ Cobertura > 80% no novo código
- ✅ Sem erros de linting
- ✅ Código formatado (Prettier)

### Passo 4: Push e Abra um Pull Request

```bash
git push origin feature/AmazingFeature
```

**No GitHub:**
1. Visite seu fork
2. Clique em "Compare & pull request"
3. Preencha o template de PR (veja abaixo)
4. Submeta o PR

---

## 📋 Template de Pull Request

```markdown
## 📌 Tipo de Mudança
- [ ] 🚀 Funcionalidade nova
- [ ] 🐛 Correção de bug
- [ ] 📚 Documentação
- [ ] 🎨 Refactor
- [ ] ⚙️ Configuração

## 📝 Descrição
Descrição clara do que foi feito e por quê.

## 🎯 Linked Issue
Closes #123 (ou Related to #456)

## ✅ Checklist
- [ ] Meu código segue o style guide do projeto
- [ ] Rodei `npm run lint` e `npm run format`
- [ ] Adicionei testes para as mudanças
- [ ] Testes novos e existentes passam (`npm test`)
- [ ] Cobertura de testes >= 80%
- [ ] Documentação está atualizada
- [ ] Sem breaking changes ou documentei-os

## 📸 Screenshots (se aplicável)
Se mudança visual, inclua screenshots.

## 🚀 Impacto
Descrição do impacto (performance, segurança, UX, etc.)
```

---

## 🧪 Testing Guidelines

### Estrutura de Testes

```
tests/
├── unit/
│   ├── adventureService.test.js
│   ├── miniappGenerator.test.js
│   └── validator.test.js
└── integration/
    ├── api.test.js
    └── workflow.test.js
```

### Escrevendo Testes

```javascript
// Exemplo: Unit Test
describe('AdventureService', () => {
  let service;
  
  beforeEach(() => {
    service = new AdventureService(mockRepository);
  });
  
  describe('createAdventure', () => {
    it('should create adventure with valid input', async () => {
      const input = { destination: 'Porto', groupSize: 4 };
      const result = await service.createAdventure(input);
      
      expect(result).toHaveProperty('id');
      expect(result.destination).toBe('Porto');
    });
    
    it('should throw error with invalid input', async () => {
      const input = { destination: '', groupSize: -1 };
      
      await expect(service.createAdventure(input))
        .rejects
        .toThrow('Invalid input');
    });
  });
});
```

### Cobertura Mínima
- ✅ Unit tests: 80%+
- ✅ Integration tests: 70%+
- ✅ Critical paths: 100%

---

## 🎨 Code Style Guidelines

### JavaScript (ES6+)

```javascript
// ✅ Good
const getUserAdventures = async (userId) => {
  const adventures = await adventureRepository.findByUserId(userId);
  return adventures.filter(a => a.status === 'active');
};

// ❌ Bad
function getUserAdventures(userId) {
  var adventures = adventureRepository.findByUserId(userId);
  var result = [];
  for (var i = 0; i < adventures.length; i++) {
    if (adventures[i].status === 'active') result.push(adventures[i]);
  }
  return result;
}
```

### Naming Conventions
```javascript
// Variables: camelCase
const adventureData = {};

// Constants: UPPER_SNAKE_CASE
const MAX_GROUP_SIZE = 50;
const API_TIMEOUT = 30000;

// Classes: PascalCase
class AdventureService {}

// Private methods: leading underscore
_validateInput() {}

// Booleans: is*, has*, should*, can*
const isActive = true;
const hasPhotos = false;
```

### Error Handling

```javascript
// ✅ Good: Custom errors with context
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.field = field;
    this.name = 'ValidationError';
  }
}

// Usage
try {
  validateInput(data);
} catch (error) {
  if (error instanceof ValidationError) {
    return res.status(400).json({ error: error.message, field: error.field });
  }
  logger.error('Unexpected error:', error);
  return res.status(500).json({ error: 'Internal server error' });
}
```

### Async/Await

```javascript
// ✅ Good: Async/await pattern
async function generateItinerary(adventureId) {
  try {
    const adventure = await adventureRepository.findById(adventureId);
    const itinerary = await openaiService.generate(adventure);
    return itinerary;
  } catch (error) {
    logger.error('Itinerary generation failed:', error);
    throw new Error('Failed to generate itinerary');
  }
}

// ❌ Avoid: Nested promises
function generateItinerary(adventureId) {
  return adventureRepository.findById(adventureId)
    .then(adventure => openaiService.generate(adventure))
    .then(itinerary => itinerary)
    .catch(error => { throw error; });
}
```

---

## 📚 Documentation Standards

### JSDoc Comments

```javascript
/**
 * Generate an interactive mini-app HTML for an adventure
 * @async
 * @param {Object} params
 * @param {string} params.adventureId - The adventure ID
 * @param {Array} params.participants - List of participants
 * @returns {Promise<string>} HTML mini-app content
 * @throws {Error} If adventure not found or generation fails
 * 
 * @example
 * const html = await miniappGenerator.generate({
 *   adventureId: 'abc-123',
 *   participants: [{ id: 1, name: 'João' }]
 * });
 */
async function generate(params) {
  // implementation
}
```

### README Updates

Atualize documentação quando:
- ✅ Adicionar nova funcionalidade
- ✅ Mudar API endpoint
- ✅ Adicionar dependência nova
- ✅ Introduzir novo arquivo/estrutura

---

## 🔍 Code Review Process

### Para Revisor

```
1. Verificar:
   ✓ Código segue style guide
   ✓ Lógica é clara e correta
   ✓ Testes cobrem casos importantes
   ✓ Documentação está completa
   ✓ Sem breaking changes

2. Comentar construtivamente:
   ✓ Elogie o bom código
   ✓ Sugira melhorias
   ✓ Explique o porquê

3. Aprovar:
   ✓ "Approved" = pode fazer merge
   ✓ "Changes Requested" = volta ao autor
   ✓ "Comment" = comentário, não bloqueia
```

### Para Autor do PR

- ✅ Responda a todos os comentários
- ✅ Faça as mudanças solicitadas
- ✅ Push novos commits (não force-push)
- ✅ Marque como "Ready for re-review"
- ✅ Agradeça ao revisor

---

## 🚨 Problemas Comuns e Soluções

### Issue: "Meu branch está desatualizado"
```bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease origin feature/MeuFeature
```

### Issue: "Entrei em conflito de merge"
```bash
# Edite os arquivos com conflitos manualmente
# Marque como resolvido
git add .
git rebase --continue
```

### Issue: "Meu commit foi muito grande"
```bash
# Desmanche o último commit
git reset --soft HEAD~1

# Crie commits menores
git add feature-part-1
git commit -m "feat: part 1"

git add feature-part-2
git commit -m "feat: part 2"
```

---

## ✨ Áreas Onde Ajuda é Bem-Vinda

### Desenvolvimento
- ✅ Novas features (veja ROADMAP.md)
- ✅ Bug fixes
- ✅ Performance optimization
- ✅ Tests

### Documentação
- ✅ Melhorar README
- ✅ Exemplos de uso
- ✅ Guias de API
- ✅ Comentários em código

### Community
- ✅ Revisar PRs
- ✅ Responder issues
- ✅ Reportar bugs
- ✅ Compartilhar ideias

---

## 📞 Perguntas?

- 📧 Email: dev@doria-aventureira.com
- 💬 Discussions: GitHub Discussions
- 🐛 Bugs: GitHub Issues
- 💡 Features: GitHub Discussions > Ideas

---

<div align="center">

**Obrigado por contribuir! 🎉**

[Código de Conduta](./CODE_OF_CONDUCT.md) | [README](./README.md)

</div>