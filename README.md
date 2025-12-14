# 🗺️ DorIA Aventureira

> Immersive, gamified travel itinerary generator that creates personalized interactive HTML mini-apps

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![Status: Active Development](https://img.shields.io/badge/Status-Active%20Development-blue)]()

---

## 📌 O que é DorIA Aventureira?

**DorIA Aventureira** é uma plataforma inteligente que combina:

- 🧭 **Itinerários Imersivos**: Experiências estruturadas por dia com checkpoints e desafios gamificados
- 🎯 **Geração de Mini-Apps HTML**: Cada usuário recebe um arquivo HTML interativo, offline-first, totalmente personalizado
- 📊 **Pontuação e Badges**: Sistema de gamificação com épicos temáticos (Navigator, Archer, Brave, Mage)
- 🚨 **SOS Integration**: Botão de ajuda integrado com ID de aventura e localização do checkpoint
- 📸 **Fotos e Notas**: Upload local de fotos com geração de PDF final
- ☀️ **Weather-Aware**: Recomendações de roupa, proteção solar e hidratação baseadas no clima
- 🌐 **Offline-First**: Mini-apps funcionam completamente offline usando localStorage

---

## 🎯 Funcionalidades Principais

### 1. Coleta Inteligente de Informações
- Destino, datas, tamanho do grupo
- Restrições (físicas, alimentares, acessibilidade)
- Orçamento e estilo de aventura
- Idioma e preferências culturais

### 2. Geração de Itinerários com IA
- Integração com OpenAI (GPT-4)
- Estrutura diária com checkpoints progressivos
- Dificuldade adaptada ao grupo
- Curiosidades e fatos verificados

### 3. Mini-App Interativo (HTML)
```
Single-file HTML com:
├── Interface responsiva
├── Checklist por parada
├── Upload de fotos (data URLs)
├── Notas por participante
├── Pontuação automática
├── Épicos dinâmicos
├── Funcionamento offline (localStorage)
└── Botão de SOS integrado
```

### 4. Exportação PDF Estático
- Capa personalizada
- Resumo do itinerário
- Fotos e notas incluídas
- Scores e badges finais
- Pronto para compartilhar

---

## 🚀 Quick Start

### Pré-requisitos
- Node.js >= 18.0.0
- npm >= 9.0.0
- PostgreSQL >= 12
- Redis (opcional, para cache)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/doria-aventureira.git
cd doria-aventureira

# Instale dependências
npm install

# Configure o ambiente
cp .env.example .env
# Edite .env com suas credenciais

# Execute migrações do banco
npm run migrate

# (Opcional) Popule dados de teste
npm run seed

# Inicie o servidor
npm run dev
```

A aplicação estará disponível em `http://localhost:3000`

---

## 📖 Documentação

| Documento | Descrição |
|-----------|-----------|
| [ARCHITECTURE.md](./docs/ARCHITECTURE.md) | Arquitetura do sistema, padrões e decisões |
| [ROADMAP.md](./ROADMAP.md) | Roteiro de desenvolvimento (MVP → v1.0 → v2.0) |
| [API.md](./docs/API.md) | Documentação completa das endpoints |
| [SETUP.md](./docs/SETUP.md) | Guia de configuração e deployment |
| [DATABASE_SCHEMA.md](./docs/DATABASE_SCHEMA.md) | Schema do banco de dados |
| [MINIAPP_SPECS.md](./docs/MINIAPP_SPECS.md) | Especificações técnicas do mini-app HTML |

---

## 🏗️ Arquitetura

### Stack Técnico

**Backend:**
- Express.js (Node.js framework)
- PostgreSQL (banco de dados relacional)
- Redis (cache)
- OpenAI API (IA para geração de itinerários)
- JWT (autenticação)

**Frontend (Mini-App):**
- HTML5 puro + CSS3
- JavaScript vanilla (sem frameworks)
- localStorage/IndexedDB (persistência offline)
- PDFKit/html2pdf (exportação)

**DevOps:**
- Docker & Docker Compose
- GitHub Actions (CI/CD)
- Vercel/Heroku (deployment)

---

## 🔧 Estrutura do Projeto

```
doria-aventureira/
├── src/
│   ├── features/
│   │   ├── itinerary/      (geração de roteiros)
│   │   ├── adventure/       (gerenciamento de aventuras)
│   │   ├── user/           (autenticação e perfis)
│   │   └── ai/             (integração OpenAI)
│   ├── middleware/
│   ├── utils/
│   └── templates/          (HTML e PDF templates)
├── tests/
├── docs/
└── scripts/
```

Ver [ARCHITECTURE.md](./docs/ARCHITECTURE.md) para detalhes completos.

---

## 📝 API Endpoints (Resumo)

### Autenticação
```
POST   /api/auth/register          Registrar novo usuário
POST   /api/auth/login             Login
POST   /api/auth/refresh            Renovar token
GET    /api/auth/profile            Perfil do usuário autenticado
```

### Aventuras
```
POST   /api/adventures              Criar nova aventura
GET    /api/adventures              Listar aventuras do usuário
GET    /api/adventures/:id          Detalhes de uma aventura
GET    /api/adventures/:id/miniapp  Download do mini-app HTML
GET    /api/adventures/:id/pdf      Download do PDF
PATCH  /api/adventures/:id          Atualizar aventura
DELETE /api/adventures/:id          Deletar aventura
```

### Itinerários
```
POST   /api/itineraries             Gerar itinerário com IA
GET    /api/itineraries/:id         Detalhes do itinerário
```

Veja [docs/API.md](./docs/API.md) para documentação completa.

---

## 🎮 Exemplo de Uso (Client)

```bash
# 1. Registre-se
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "secure_password",
    "name": "João"
  }'

# 2. Faça login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "secure_password"
  }'

# 3. Crie uma aventura
curl -X POST http://localhost:3000/api/adventures \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "destination": "Porto, Portugal",
    "startDate": "2025-06-01",
    "endDate": "2025-06-05",
    "groupSize": 4,
    "budget": "medium",
    "adventureStyle": "cultural"
  }'

# 4. Baixe o mini-app HTML
curl -X GET http://localhost:3000/api/adventures/ADVENTURE_ID/miniapp \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  > minha-aventura.html

# 5. Abra no navegador e divirta-se offline!
open minha-aventura.html
```

---

## 🧪 Testes

```bash
# Rodar todos os testes
npm test

# Modo watch
npm run test:watch

# Apenas testes unitários
npm run test:unit

# Apenas testes de integração
npm run test:integration

# Com cobertura detalhada
npm test -- --coverage
```

---

## 🐳 Docker

```bash
# Build da imagem
npm run docker:build

# Rodar container
npm run docker:run

# Ou usando docker-compose
docker-compose up -d
```

---

## 📊 Roadmap

### ✅ MVP (v0.1 - Dec 2025)
- [x] Estrutura base do projeto
- [ ] Autenticação com JWT
- [ ] Geração de itinerários com OpenAI
- [ ] Mini-app HTML offline-first
- [ ] Sistema de pontuação básico

### 🚧 v1.0 (Q1 2026)
- [ ] Integração com API de clima
- [ ] Upload de fotos e notas
- [ ] Geração de PDF avançada
- [ ] Sistema de badges épicos
- [ ] Botão SOS integrado

### 🔮 v2.0 (Q2-Q3 2026)
- [ ] App mobile (React Native)
- [ ] Mapa interativo com checkpoints
- [ ] Notificações em tempo real
- [ ] Compartilhamento de aventuras
- [ ] Comunidade de viajantes

Ver [ROADMAP.md](./ROADMAP.md) para detalhes completos.

---

## 🔐 Segurança

- ✅ JWT tokens com expiração configurável
- ✅ Senhas com bcrypt (salt rounds: 12)
- ✅ CORS configurável por origem
- ✅ Rate limiting em endpoints críticos
- ✅ Validação Joi em todas as inputs
- ✅ Helmet.js para headers de segurança
- ✅ Dados sensíveis nunca em logs
- ✅ Mini-apps gerados com sandbox de segurança

---

## 🌍 Deployment

### Opção 1: Vercel (Recomendado para Frontend)
```bash
vercel deploy
```

### Opção 2: Heroku
```bash
heroku create doria-aventureira
heroku addons:create heroku-postgresql:standard-0
git push heroku main
```

### Opção 3: DigitalOcean / AWS
Veja [docs/DEPLOYMENT.md](./docs/DEPLOYMENT.md)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

Veja [CONTRIBUTING.md](./CONTRIBUTING.md) para diretrizes detalhadas.

---

## 📝 Licença

Este projeto está licenciado sob a MIT License - veja [LICENSE](./LICENSE) para detalhes.

---

## 💬 Suporte

- 📧 Email: support@doria-aventureira.com
- 💬 Discord: [Link da comunidade]
- 🐛 Issues: [GitHub Issues](https://github.com/seu-usuario/doria-aventureira/issues)

---

## 🙏 Agradecimentos

Construído com ❤️ para viajantes aventureiros que buscam experiências imersivas e personalizadas.

---

<div align="center">

**[⬆ Voltar ao topo](#-doria-aventureira)**

Made with 🗺️ by [Your Team]

</div>