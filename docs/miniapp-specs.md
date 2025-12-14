# 📱 Mini-App Specifications - DorIA Aventureira

> Especificações técnicas completas do arquivo HTML interativo gerado

---

## 📋 Visão Geral

O **Mini-App** é um arquivo HTML single-file que funciona completamente offline, contendo:

- 🎨 Interface responsiva (mobile-first)
- 📊 Sistema de pontuação em tempo real
- 📸 Upload e armazenamento de fotos (IndexedDB)
- 📝 Notas por participante
- 🎭 Épicos dinâmicos (Navigator, Archer, Brave, Mage)
- 🚨 Botão SOS integrado
- 📋 Checklist por checkpoint
- 💾 Sincronização automática com localStorage
- 📄 Exportação para PDF (client-side)

---

## 🏗️ Arquitetura do Arquivo

```html
<!DOCTYPE html>
<html lang="pt-PT">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Adventure: [Adventure Name]</title>
  
  <style>
    /* CSS inline - responsive design, mobile-first */
    /* ~2000 linhas */
  </style>
</head>
<body>
  <!-- HTML Semantic Structure (~1000 linhas) -->
  <!-- Header, Navigation, Main Content, Footer -->
  
  <script>
    // JavaScript vanilla - no dependencies (~3000 linhas)
    // - State management (localStorage)
    // - UI interactions
    // - Scoring logic
    // - Photo handling (IndexedDB)
    // - PDF generation
  </script>
</body>
</html>
```

**Tamanho total:** 500KB - 1MB (gzip: 150-300KB)

---

## 🎨 UI Layout Structure

### Header Section
```
┌─────────────────────────────────────────┐
│  Adventure ID: ADV-2025-001             │
│  Team: Team Explorer                    │
│  📍 Porto, Portugal | 🗓️ Jun 1-5       │
│  👥 4 participants                      │
└─────────────────────────────────────────┘
```

### Main Navigation
```
├─ 📋 Overview (team scores, progress)
├─ 🗺️ Checkpoints (itinerary + checklist)
├─ 📸 Photos (gallery of uploads)
├─ 👤 Participants (scores, épicos)
├─ 📝 Notes (by participant)
└─ ⚙️ Settings & Export
```

### Checkpoint Card
```
┌─────────────────────────────────────┐
│ ✅ Checkpoint 1: Torre dos Clérigos │
│                                     │
│ 📍 Location                         │
│ ⏱️ Recommended time: 1h              │
│ 📊 Difficulty: Medium               │
│ 🎯 Points: 50                       │
│                                     │
│ 📝 Description of checkpoint...    │
│ 💡 Curiosity: Fun fact here...     │
│                                     │
│ [📸 Upload Photo] [Add Note]       │
│                                     │
│ ☐ Checkpoint completed?            │
│ [Mark as Complete] [Delete]        │
└─────────────────────────────────────┘
```

---

## 💾 Data Model

### State Structure (localStorage)

```javascript
{
  // Adventure Metadata
  adventureId: "adv-2025-001",
  teamName: "Team Explorer",
  destination: "Porto, Portugal",
  startDate: "2025-06-01",
  endDate: "2025-06-05",
  groupSize: 4,
  adventureStyle: "cultural",
  
  // Participants
  participants: [
    {
      id: 1,
      name: "João",
      epic: "Navigator",
      totalPoints: 250,
      checkpointsCompleted: [1, 2, 3],
      photosUploaded: 5,
      notesCount: 8
    },
    {
      id: 2,
      name: "Maria",
      epic: "Archer",
      totalPoints: 220,
      checkpointsCompleted: [1, 2, 3],
      photosUploaded: 7,
      notesCount: 6
    }
    // ... more participants
  ],
  
  // Checkpoints
  checkpoints: [
    {
      id: 1,
      day: 1,
      name: "Torre dos Clérigos",
      location: { lat: 41.1585, lng: -8.6291 },
      description: "Beautiful tower with panoramic views...",
      curiosity: "Built in 1754, it's the second highest tower in Portugal...",
      pointsAvailable: 50,
      recommendedTime: 60, // minutes
      difficulty: "medium", // easy, medium, hard
      weatherAlert: null, // or { temp: 28, condition: "sunny", recommendation: "..." }
      completed: true,
      completedBy: [1, 2], // participant IDs
      completedAt: "2025-06-01T14:30:00Z"
    }
    // ... more checkpoints
  ],
  
  // Photo Metadata (actual photos in IndexedDB)
  photos: [
    {
      id: "photo-001",
      checkpointId: 1,
      participantId: 1,
      timestamp: "2025-06-01T14:35:00Z",
      caption: "Amazing views from the top!",
      rating: 5 // 1-5 stars
    }
    // ... more photos
  ],
  
  // Notes
  notes: [
    {
      id: "note-001",
      checkpointId: 1,
      participantId: 1,
      text: "We spent more time here than expected because...",
      timestamp: "2025-06-01T14:40:00Z"
    }
    // ... more notes
  ],
  
  // Scoring
  scoring: {
    totalTeamPoints: 1000,
    pointsDistribution: {
      checkpointCompletion: 750,
      photoUploads: 150,
      notesWritten: 100
    },
    leaderboard: [
      { participantId: 1, name: "João", epic: "Navigator", points: 250 },
      { participantId: 2, name: "Maria", epic: "Archer", points: 220 }
      // ...sorted by points desc
    ]
  },
  
  // Metadata
  createdAt: "2025-05-15T10:00:00Z",
  lastUpdated: "2025-06-01T14:45:00Z",
  version: "1.0"
}
```

### IndexedDB Schema (Photos)

```javascript
// Database: doria_miniapp_v1
// Store: photos
{
  keyPath: 'id',
  indexes: [
    { name: 'checkpointId', keyPath: 'checkpointId' },
    { name: 'participantId', keyPath: 'participantId' },
    { name: 'timestamp', keyPath: 'timestamp' }
  ]
}

// Document structure
{
  id: "photo-001",
  checkpointId: 1,
  participantId: 1,
  dataUrl: "data:image/jpeg;base64,/9j/4AAQSkZJRg...", // actual image data
  mimeType: "image/jpeg",
  size: 250000, // bytes
  caption: "Amazing views",
  rating: 5,
  timestamp: 1717246500000
}
```

---

## 🎮 Interatividade

### Checklist Workflow

```javascript
function completeCheckpoint(checkpointId, participantIds) {
  // 1. Validate input
  if (!validateCheckpoint(checkpointId)) return;
  
  // 2. Mark checkpoint as completed
  state.checkpoints[checkpointId].completed = true;
  state.checkpoints[checkpointId].completedBy = participantIds;
  state.checkpoints[checkpointId].completedAt = new Date().toISOString();
  
  // 3. Award points
  const pointsAwarded = state.checkpoints[checkpointId].pointsAvailable;
  participantIds.forEach(pid => {
    state.participants[pid].totalPoints += pointsAwarded;
    state.participants[pid].checkpointsCompleted.push(checkpointId);
  });
  
  // 4. Update team score
  updateTeamScore();
  
  // 5. Check for epic upgrades
  updateEpics();
  
  // 6. Persist to localStorage
  saveState();
  
  // 7. Update UI
  renderUI();
  
  // 8. Notify (optional toast)
  showNotification(`+${pointsAwarded} points!`);
}
```

### Photo Upload Workflow

```javascript
async function uploadPhoto(checkpointId, participantId, file) {
  try {
    // 1. Validate file (size, type)
    if (!validateFile(file)) throw new Error('Invalid file');
    
    // 2. Convert to data URL (for small files)
    const dataUrl = await fileToDataUrl(file);
    
    // 3. Create photo object
    const photo = {
      id: generateId(),
      checkpointId,
      participantId,
      dataUrl,
      mimeType: file.type,
      size: file.size,
      caption: '',
      rating: 0,
      timestamp: new Date().toISOString()
    };
    
    // 4. Store in IndexedDB
    await indexedDB.store('photos').put(photo);
    
    // 5. Update state metadata
    state.photos.push({
      id: photo.id,
      checkpointId,
      participantId,
      timestamp: photo.timestamp,
      caption: '',
      rating: 0
    });
    
    // 6. Award points (photo bonus)
    state.participants[participantId].totalPoints += 10;
    state.participants[participantId].photosUploaded += 1;
    
    // 7. Persist state
    saveState();
    
    // 8. Update UI
    renderPhotoGallery();
    renderScoreboard();
  } catch (error) {
    showError(`Photo upload failed: ${error.message}`);
  }
}
```

### Note Taking

```javascript
function addNote(checkpointId, participantId, text) {
  if (!text.trim()) return;
  
  const note = {
    id: generateId(),
    checkpointId,
    participantId,
    text: text.trim(),
    timestamp: new Date().toISOString()
  };
  
  state.notes.push(note);
  state.participants[participantId].notesCount += 1;
  state.participants[participantId].totalPoints += 5; // bonus
  
  saveState();
  renderNotes();
}
```

---

## 🎭 Épicos (Dynamic Titles)

### Épico Assignment Logic

```javascript
function assignEpics() {
  state.participants.forEach(participant => {
    const epic = calculateEpic(
      participant.checkpointsCompleted.length,
      participant.photosUploaded,
      participant.notesCount,
      participant.totalPoints
    );
    participant.epic = epic;
  });
}

function calculateEpic(checkpoints, photos, notes, points) {
  // Navigator: explorer (high checkpoint completion)
  if (checkpoints >= state.checkpoints.length * 0.8) return 'Navigator';
  
  // Archer: accurate (high rating/quality - photos)
  if (photos >= 10) return 'Archer';
  
  // Brave: adventurous (balanced participation)
  if (checkpoints >= 5 && photos >= 5 && notes >= 5) return 'Brave';
  
  // Mage: storyteller (high notes)
  if (notes >= 15) return 'Mage';
  
  // Default
  return 'Wanderer';
}

// Visual representation
const epicMetadata = {
  Navigator: { emoji: '🧭', color: '#3498db', description: 'Master explorer' },
  Archer: { emoji: '🏹', color: '#e74c3c', description: 'Sharp-eyed photographer' },
  Brave: { emoji: '⚔️', color: '#f39c12', description: 'Fearless adventurer' },
  Mage: { emoji: '🧙', color: '#9b59b6', description: 'Master storyteller' },
  Wanderer: { emoji: '🚶', color: '#95a5a6', description: 'Curious traveler' }
};
```

---

## 🚨 SOS Integration

### SOS Button Behavior

```javascript
function handleSOS() {
  const adventure = {
    adventureId: state.adventureId,
    teamName: state.teamName,
    destination: state.destination
  };
  
  const currentCheckpoint = getCurrentCheckpoint();
  
  const sosMessage = `
    ADVENTURE ID: ${adventure.adventureId}
    TEAM: ${adventure.teamName}
    LOCATION: ${adventure.destination}
    CHECKPOINT: ${currentCheckpoint.name} (#${currentCheckpoint.id})
    TIME: ${new Date().toISOString()}
    
    WE NEED HELP!
    
    Participants: ${state.participants.map(p => p.name).join(', ')}
    
    Send to emergency contact or use local emergency services.
  `;
  
  // Option 1: Copy to clipboard
  navigator.clipboard.writeText(sosMessage);
  showModal('SOS message copied to clipboard');
  
  // Option 2: Open email client
  const mailtoLink = `mailto:support@doria-aventureira.com?subject=ADVENTURE%20SOS%20-${adventure.adventureId}&body=${encodeURIComponent(sosMessage)}`;
  window.open(mailtoLink);
}
```

---

## 📄 PDF Export

### PDF Generation (Client-Side)

```javascript
async function exportToPDF() {
  try {
    // 1. Prepare data
    const pdfData = {
      adventure: {
        name: state.teamName,
        destination: state.destination,
        dates: `${state.startDate} to ${state.endDate}`,
        group: state.participants.map(p => ({
          name: p.name,
          epic: p.epic,
          points: p.totalPoints,
          checkpointsCompleted: p.checkpointsCompleted.length
        }))
      },
      checkpoints: state.checkpoints.map(c => ({
        name: c.name,
        description: c.description,
        completed: c.completed,
        points: c.pointsAvailable
      })),
      totalScore: state.scoring.totalTeamPoints,
      finalBadge: generateFinalBadge()
    };
    
    // 2. Generate PDF using html2pdf or PDFKit
    const pdf = await html2pdf()
      .set({ margin: 10, filename: `adventure-${state.adventureId}.pdf` })
      .from(generatePDFHTML(pdfData))
      .save();
    
    // 3. Download
    showNotification('PDF exported successfully!');
  } catch (error) {
    showError(`PDF export failed: ${error.message}`);
  }
}

function generateFinalBadge() {
  return {
    teamName: state.teamName,
    adventureId: state.adventureId,
    date: new Date().toLocaleDateString('pt-PT'),
    totalScore: state.scoring.totalTeamPoints,
    participants: state.participants.map(p => ({
      name: p.name,
      epic: p.epic,
      score: p.totalPoints
    }))
  };
}
```

---

## 🔒 Security & Privacy

### Data Protection

```javascript
// ✅ All data stored locally (no server transmission)
// ✅ No tracking, analytics, or external calls
// ✅ localStorage is cleared when user deletes app
// ✅ Photos stored in IndexedDB with quota management

// CSP (Content Security Policy)
// <meta http-equiv="Content-Security-Policy" content="
//   default-src 'self';
//   script-src 'self' 'unsafe-inline';
//   style-src 'self' 'unsafe-inline';
//   img-src data: 'self';
//   media-src data: 'self';
// ">
```

### Storage Quotas

```javascript
// Monitor storage usage
async function checkStorageQuota() {
  const estimate = await navigator.storage.estimate();
  const percentUsed = (estimate.usage / estimate.quota) * 100;
  
  if (percentUsed > 80) {
    showWarning('Storage nearly full! Consider exporting and deleting old photos.');
  }
}

// Cleanup function
async function cleanupOldPhotos(daysToKeep = 7) {
  const cutoffDate = new Date(Date.now() - daysToKeep * 24 * 60 * 60 * 1000);
  const db = await openIndexedDB();
  const store = db.transaction('photos', 'readwrite').objectStore('photos');
  const index = store.index('timestamp');
  
  const range = IDBKeyRange.upperBound(cutoffDate.getTime());
  index.openCursor(range).onsuccess = (event) => {
    const cursor = event.target.result;
    if (cursor) {
      cursor.delete();
      cursor.continue();
    }
  };
}
```

---

## 🎯 Performance Optimization

### Lazy Loading Images

```javascript
// Load photos only when viewed
function lazyLoadPhotos() {
  const imageElements = document.querySelectorAll('img[data-src]');
  const imageObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const img = entry.target;
        img.src = img.dataset.src;
        img.removeAttribute('data-src');
        imageObserver.unobserve(img);
      }
    });
  });
  
  imageElements.forEach(img => imageObserver.observe(img));
}
```

### Debouncing Auto-Save

```javascript
function initAutoSave() {
  let saveTimeout;
  
  document.addEventListener('input', () => {
    clearTimeout(saveTimeout);
    saveTimeout = setTimeout(() => {
      saveState();
      showNotification('Saved ✓', 2000);
    }, 1000); // Save 1 second after user stops typing
  });
}
```

---

## 📲 Responsive Breakpoints

```css
/* Mobile-first approach */
/* Base: <= 480px */
/* Tablet: 481px - 1024px */
/* Desktop: > 1024px */

@media (min-width: 481px) { /* Tablet */ }
@media (min-width: 1025px) { /* Desktop */ }
```

---

## ✅ Testing Checklist

- [ ] localStorage persistence works offline
- [ ] IndexedDB photo storage functional
- [ ] All UI interactions responsive
- [ ] Scoring calculation accurate
- [ ] Épicos assigned correctly
- [ ] SOS button copies correct message
- [ ] PDF export includes all data
- [ ] No console errors
- [ ] Mobile layout responsive (all devices)
- [ ] Performance: initial load < 2s
- [ ] Performance: interactions < 100ms

---

<div align="center">

**Last Updated:** December 14, 2025

[Back to README](../README.md)

</div>