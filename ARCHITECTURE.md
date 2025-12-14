# 🏗️ ARCHITECTURE - DorIA Aventureira

> Decisões arquiteturais, padrões de design e estrutura técnica

---

## 📐 Visão Geral da Arquitetura

```
┌──────────────────────────────────────────────────────────────┐
│                     DorIA Aventureira                         │
└──────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    Client Layer                              │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │   Web Browser    │  │   Mobile App     │                 │
│  │ (React/Vue/Vue)  │  │ (React Native)   │                 │
│  └──────────────────┘  └──────────────────┘                 │
│                                                               │
│  Mini-App Generated HTML (Offline-First)                    │
│  ├─ localStorage (state persistence)                        │
│  ├─ IndexedDB (photo storage)                               │
│  └─ PDF generation (client-side)                            │
└─────────────────────────────────────────────────────────────┘
                            ↑
                       REST API (HTTPS)
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   API Gateway Layer                          │
├─────────────────────────────────────────────────────────────┤
│  Express.js Server                                          │
│  ├─ CORS (origin validation)                               │
│  ├─ Rate Limiting                                          │
│  ├─ Helmet (security headers)                              │
│  ├─ JWT Authentication                                      │
│  └─ Request Logging (Winston)                              │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  Business Logic Layer                        │
├─────────────────────────────────────────────────────────────┤
│  Controllers → Services → Data Access                       │
│                                                               │
│  Core Features:                                             │
│  ├─ User Management (auth, profiles)                        │
│  ├─ Adventure Creation & Management                         │
│  ├─ Itinerary Generation (OpenAI)                           │
│  ├─ Mini-App HTML Generation                               │
│  ├─ PDF Export                                             │
│  └─ Weather & Location Services                            │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  Data Layer                                  │
├─────────────────────────────────────────────────────────────┤
│  ┌────────────────┐  ┌────────────┐  ┌────────────────┐    │
│  │  PostgreSQL    │  │   Redis    │  │  File Storage  │    │
│  │  (relational)  │  │  (cache)   │  │  (S3/local)    │    │
│  └────────────────┘  └────────────┘  └────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Padrões de Design Utilizados

### 1. MVC (Model-View-Controller)
```
┌─────────────┐
│  Controller │ (HTTP handlers)
└──────┬──────┘
       │
       ↓
┌─────────────┐
│   Service   │ (business logic)
└──────┬──────┘
       │
       ↓
┌─────────────┐
│    Model    │ (data layer)
└─────────────┘
```

**Implementação:**
```
src/features/adventure/
├── controllers/adventureController.js  (req/res handling)
├── services/adventureService.js        (logic)
├── models/Adventure.js                 (database)
└── routes/adventureRoutes.js           (endpoints)
```

### 2. Dependency Injection
```javascript
// ✅ Good: Dependencies injected
class AdventureService {
  constructor(adventureRepository, openaiService) {
    this.repo = adventureRepository;
    this.ai = openaiService;
  }
}

// ❌ Bad: Hard-coded dependencies
class AdventureService {
  constructor() {
    this.repo = new AdventureRepository();
  }
}
```

### 3. Repository Pattern
```
Service → Repository → Database
  ↓
  Decouples business logic from data access
```

### 4. Builder Pattern (for Mini-App)
```javascript
class MiniAppBuilder {
  setItinerary(itinerary) { /* ... */ }
  setParticipants(participants) { /* ... */ }
  setScores(scores) { /* ... */ }
  build() { /* generates HTML */ }
}
```

### 5. Observer Pattern (for Real-Time Updates)
```javascript
// WebSocket events for live progress tracking
adventureEmitter.on('checkpointCompleted', (data) => {
  notifyAllParticipants(data);
});
```

---

## 📦 Estrutura de Camadas

### Layer 1: Presentation Layer
**Responsabilidade:** User interface e HTTP communication

```
Public API
├── /api/auth/*           (login, register, refresh)
├── /api/users/*          (profiles)
├── /api/adventures/*     (CRUD)
└── /api/itineraries/*    (generation)
```

### Layer 2: Application Layer
**Responsabilidade:** Business logic orchestration

```
Controllers
├── authController.js
├── userController.js
├── adventureController.js
└── itineraryController.js
```

### Layer 3: Domain Layer
**Responsabilidade:** Core business rules

```
Services
├── authService.js
├── adventureService.js
├── miniappGenerator.js
├── pdfGenerator.js
└── openaiService.js
```

### Layer 4: Infrastructure Layer
**Responsabilidade:** Database, external APIs, file storage

```
Repositories
├── userRepository.js
├── adventureRepository.js
└── itineraryRepository.js

External Services
├── OpenAI API
├── Weather API
└── File Storage (S3/local)
```

---

## 🔐 Security Architecture

### Authentication Flow
```
1. User registers/logs in
   ↓
2. Password hashed with bcrypt (12 rounds)
   ↓
3. JWT token generated (short-lived: 7 days)
   ↓
4. Refresh token stored in secure HTTP-only cookie
   ↓
5. Every request validated via JWT middleware
```

### Authorization Levels
```
┌────────────┬──────────────────────────────┐
│   Role     │   Permissions                │
├────────────┼──────────────────────────────┤
│ Guest      │ Read public adventures       │
│ User       │ CRUD own adventures          │
│ Premium    │ All + advanced features      │
│ Admin      │ All + user management        │
└────────────┴──────────────────────────────┘
```

### Data Protection
```
Sensitive Data Handling:
├─ Passwords: bcrypt hashed (never logged)
├─ API Keys: encrypted at rest, masked in logs
├─ User data: encrypted in transit (HTTPS)
├─ Photos: stored server-side or client-side only
└─ Mini-apps: generated with content security policy
```

---

## 🔄 Data Flow Examples

### Flow 1: Creating an Adventure
```
User Input (form)
    ↓
POST /api/adventures
    ↓
[CORS] → [Auth JWT] → [Validation Joi]
    ↓
AdventureController.create()
    ↓
AdventureService.create()
    ├─ Validate input
    ├─ Save to PostgreSQL
    └─ Emit event: 'adventureCreated'
    ↓
Response: { adventureId, status, message }
```

### Flow 2: Generating Mini-App HTML
```
GET /api/adventures/:id/miniapp
    ↓
[Auth JWT] → [Validation]
    ↓
AdventureController.getMiniApp()
    ↓
AdventureService.getMiniApp()
    ↓
MiniAppGenerator.generate()
├─ Load itinerary from DB
├─ Load participants & scores
├─ Render HTML template
├─ Inject CSS & JS
└─ Return file for download
    ↓
res.download('adventure-[id].html')
```

### Flow 3: Exporting PDF
```
GET /api/adventures/:id/pdf
    ↓
[Auth JWT]
    ↓
AdventureController.getPDF()
    ↓
PDFGenerator.generate()
├─ Fetch adventure data
├─ Fetch mini-app state (notes, photos, scores)
├─ Render PDF template
├─ Include images from IndexedDB
└─ Stream to client
    ↓
res.setHeader('Content-Type', 'application/pdf')
res.download('adventure-[id].pdf')
```

---

## 💾 Database Schema (Resumo)

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR UNIQUE NOT NULL,
  password_hash VARCHAR NOT NULL,
  name VARCHAR NOT NULL,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- Adventures
CREATE TABLE adventures (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  destination VARCHAR NOT NULL,
  start_date DATE,
  end_date DATE,
  group_size INT,
  budget VARCHAR,
  adventure_style VARCHAR,
  status VARCHAR DEFAULT 'draft',
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- Itineraries
CREATE TABLE itineraries (
  id UUID PRIMARY KEY,
  adventure_id UUID REFERENCES adventures(id),
  content JSONB, -- full itinerary structure
  ai_model VARCHAR,
  tokens_used INT,
  generated_at TIMESTAMP
);

-- Mini-App State (stored as JSON for flexibility)
CREATE TABLE miniapp_states (
  id UUID PRIMARY KEY,
  adventure_id UUID REFERENCES adventures(id),
  participants JSONB, -- array of participant objects
  checkpoints_completed JSONB, -- progress tracking
  scores JSONB, -- scoring data
  notes JSONB, -- notes by participant
  photos JSONB, -- photo references
  last_updated TIMESTAMP
);
```

---

## 🎯 Mini-App Architecture

### Mini-App File Structure
```
Single HTML File (~ 500KB max)
├── HTML (semantic markup)
├── CSS (mobile-first, responsive)
├── JavaScript (vanilla, no framework)
├── localStorage
│   ├── adventure metadata
│   ├── participant scores
│   ├── completed checkpoints
│   └── notes text
├── IndexedDB (for photos)
│   ├── photos (blobs as data URLs)
│   └── metadata
└── Functions
    ├── localStorage sync
    ├── UI updates
    ├── Scoring logic
    ├── Photo upload
    ├── PDF generation (client-side)
    └── SOS alert
```

### Key Components
```javascript
// Global state management (no Redux needed for offline-first)
const miniAppState = {
  adventureId: 'abc-123',
  teamName: 'Team Explorer',
  participants: [
    { id: 1, name: 'João', points: 150, epic: 'Navigator' }
  ],
  checkpoints: [
    { id: 1, name: 'Tower of Clérigos', completed: true, notes: '...' }
  ],
  startDate: '2025-06-01'
};

// Sync to localStorage on every change
function updateState(path, value) {
  set(miniAppState, path, value);
  localStorage.setItem('miniAppState', JSON.stringify(miniAppState));
}

// Load from localStorage on init
function initializeState() {
  const saved = localStorage.getItem('miniAppState');
  if (saved) Object.assign(miniAppState, JSON.parse(saved));
}
```

---

## 📊 Performance Targets

### Backend
```
Metric                      Target
────────────────────────────────────
API Response Time           < 200ms
Itinerary Generation        < 30s
Database Query              < 100ms
JWT Validation              < 5ms
File Download (Mini-app)    < 500ms
```

### Mini-App
```
Metric                      Target
────────────────────────────────────
Page Load Time              < 2s
localStorage save           < 100ms
UI Responsiveness           < 60ms
Photo Upload (local)        < 1s
PDF Export                  < 5s
```

---

## 🔌 External Integrations

### OpenAI API
```javascript
// Prompt building pattern
class PromptBuilder {
  build(destination, dates, group, style) {
    return `
      Create an immersive ${days}-day itinerary for ${destination}
      for a group of ${groupSize} travelers interested in ${style}.
      
      Include:
      - Daily checkpoints with cultural insights
      - Difficulty level adaptation
      - Weather-aware recommendations
      - Verified facts and curiosities
    `;
  }
}

// Rate limiting + fallback
async function generateItinerary(prompt) {
  try {
    const response = await openaiClient.chat.completions.create({
      model: 'gpt-4-turbo',
      messages: [{ role: 'user', content: prompt }],
      max_tokens: 2000,
      temperature: 0.7
    });
    return response.choices[0].message.content;
  } catch (error) {
    logger.error('OpenAI API error:', error);
    return useMockItinerary(); // fallback
  }
}
```

### Weather API
```javascript
async function getWeatherRecommendations(latitude, longitude, dates) {
  const forecast = await weatherAPI.get({
    lat: latitude,
    lon: longitude,
    appid: process.env.WEATHER_API_KEY
  });
  
  return formatRecommendations(forecast, dates);
}
```

---

## 🚀 Deployment Architecture

### Development
```
Local Dev Machine
├─ Node.js server (port 3000)
├─ PostgreSQL (local)
└─ Redis (optional)
```

### Staging
```
Heroku/DigitalOcean
├─ Node.js dyno
├─ PostgreSQL Heroku addon
├─ Redis cache
└─ CDN for static assets
```

### Production
```
AWS/GCP
├─ ECS/CloudRun (containerized)
├─ RDS PostgreSQL (multi-AZ)
├─ ElastiCache Redis
├─ S3 (mini-apps + PDFs)
├─ CloudFront (CDN)
└─ Route53 (DNS)
```

---

## 📈 Scalability Roadmap

### Current (MVP)
```
Single Server
├─ 100 concurrent users
└─ 1,000 adventures/month
```

### Phase 2
```
Horizontal Scaling
├─ Load Balancer (nginx)
├─ 3x Node.js servers
├─ RDS (read replicas)
└─ 10,000 concurrent users
```

### Phase 3
```
Full Microservices (Optional)
├─ API Gateway
├─ Auth Service
├─ Adventure Service
├─ AI Service (separate scaling)
├─ PDF Service (heavy lifting)
└─ Message Queue (Kafka/RabbitMQ)
```

---

<div align="center">

**Last Updated:** December 14, 2025

[Back to README](./README.md) | [ROADMAP](./ROADMAP.md)

</div>