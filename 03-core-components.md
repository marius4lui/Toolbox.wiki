# 🧩 Toolbox Pro - Core Components

> **[← 🏗️ Architektur](02-architecture.md)** | **[📋 Hauptdokumentation](README.md)** | **[🔌 API Referenz →](04-api-reference.md)**

## 🎯 Komponenten-Übersicht

Toolbox Pro besteht aus vier Hauptkomponenten, die nahtlos zusammenarbeiten:

```mermaid
graph TB
    subgraph "🖥️ ELECTRON MAIN PROCESS"
        A[main.js - 620 lines]
        A --> A1[Window Management]
        A --> A2[Server Creation]
        A --> A3[Menu System]
        A --> A4[Lifecycle Management]
    end
    
    subgraph "🌐 EXPRESS SERVER"
        B[Express App Instance]
        B --> B1[File Upload Handler]
        B --> B2[Image Processing Queue]
        B --> B3[API Endpoints]
        B --> B4[Static File Serving]
    end
    
    subgraph "🎨 FRONTEND UI"
        C[index.html - 1240 lines]
        C --> C1[Web 3.0 Design System]
        C --> C2[Interactive Components]
        C --> C3[Advanced Features]
        C --> C4[State Management]
    end
    
    subgraph "⚡ PROCESSING ENGINE"
        D[SimpleQueue Class]
        D --> D1[Job Management]
        D --> D2[Sharp Processing]
        D --> D3[Format Conversion]
        D --> D4[Progress Tracking]
    end
```

---

## 🖥️ Electron Main Process (main.js)

> **Datei**: `main.js` (620 Zeilen)  
> **Rolle**: Desktop-Integration und Server-Orchestrierung

### 🏗️ Struktur & Verantwortlichkeiten

```javascript
// Hauptkomponenten in main.js
const mainComponents = {
  imports: [
    'electron (app, BrowserWindow)',
    'express',
    'multer', 
    'sharp',
    'archiver'
  ],
  
  globalVariables: {
    mainWindow: 'BrowserWindow instance',
    server: 'Express server instance',
    PORT: 'Dynamic port (default: 3000)'
  },
  
  functions: {
    createServer: 'Express-Server erstellen und konfigurieren',
    createWindow: 'Electron-Fenster erstellen und konfigurieren',
    findAvailablePort: 'Verfügbaren Port dynamisch finden'
  }
}
```

### 🚀 createServer() - Express Server Setup

```javascript
function createServer() {
  const expressApp = express();
  
  // 🔧 Port-Management
  function findAvailablePort(startPort) {
    // Dynamische Port-Erkennung für Konfliktvermeidung
    return new Promise((resolve) => {
      const net = require('net');
      const server = net.createServer();
      // ... Port-Scanning-Logik
    });
  }
  
  // 🎯 In-Memory Queue System
  class SimpleQueue {
    constructor() {
      this.jobs = new Map();      // Job-Speicher
      this.jobCounter = 0;        // Eindeutige Job-IDs
      this.processing = false;    // Verarbeitungsstatus
    }
    // ... Queue-Management-Methoden
  }
  
  // 📤 File Upload Configuration
  const upload = multer({
    storage: multer.memoryStorage(),
    limits: { fileSize: 50 * 1024 * 1024 }, // 50MB
    fileFilter: (req, file, cb) => {
      const allowedTypes = [
        'image/jpeg', 'image/jpg', 'image/png',
        'image/webp', 'image/gif', 'image/bmp', 'image/tiff'
      ];
      cb(null, allowedTypes.includes(file.mimetype));
    }
  });
}
```

### 🖼️ createWindow() - Electron Window Setup

```javascript
function createWindow() {
  // 🎨 Window-Konfiguration
  mainWindow = new BrowserWindow({
    width: 1400,
    height: 1000,
    minWidth: 800,
    minHeight: 600,
    webPreferences: {
      nodeIntegration: false,    // Sicherheit
      contextIsolation: true,    // Isolierung
    },
    icon: path.join(__dirname, 'public', 'favicon.ico'),
    title: 'Toolbox Pro',
    backgroundColor: '#ffffff',
    vibrancy: 'light'          // macOS-Effekt
  });
  
  // 💾 Window State Persistence
  // Speichert Fenstergröße und -position zwischen Sessions
  
  // ⌨️ Keyboard Shortcuts
  mainWindow.webContents.on('before-input-event', (event, input) => {
    if (input.key === 'F5' || (input.control && input.key === 'r')) {
      event.preventDefault(); // Verhindert Reload
    }
  });
  
  // 🍽️ Menu System
  const template = [
    { label: 'Datei', submenu: [...] },
    { label: 'Bearbeiten', submenu: [...] },
    { label: 'Ansicht', submenu: [...] },
    { label: 'Hilfe', submenu: [...] }
  ];
}
```

---

## 🌐 Express Server Component

> **Integration**: Eingebettet in `main.js`  
> **Rolle**: HTTP-API und statische Datei-Bereitstellung

### 🔌 API-Endpunkte

```javascript
// Core API Endpoints
const apiEndpoints = {
  // 📤 Single Image Compression
  'POST /compress': {
    handler: 'upload.single("image")',
    processing: 'Queue Job Creation',
    response: '{ jobId, message, filename }'
  },
  
  // 📊 Job Status Tracking  
  'GET /status/:jobId': {
    purpose: 'Job-Status abrufen',
    response: '{ status, filename, result?, error? }'
  },
  
  // 📥 Download Processed Image
  'GET /download/:jobId': {
    purpose: 'Verarbeitete Datei herunterladen',
    headers: 'Content-Type, Content-Disposition'
  },
  
  // 📦 Batch Processing
  'POST /batch-compress': {
    handler: 'upload.array("images", 20)',
    processing: 'Multiple Queue Jobs',
    response: '{ jobIds[], message, files[] }'
  },
  
  // 📈 Queue Statistics
  'GET /queue-stats': {
    purpose: 'Aktuelle Queue-Statistiken',
    response: '{ waiting, active, completed, failed, workers }'
  }
}
```

### ⚙️ Middleware-Pipeline

```javascript
// Express Middleware Stack
const middlewareStack = [
  'express.static(public/)',     // Statische Dateien
  'express.json()',              // JSON Body Parser
  'multer middleware',           // File Upload Handling
  'custom error handlers',       // Fehlerbehandlung
  'CORS headers (implicit)',     // Cross-Origin (localhost only)
  'security headers (geplant)'   // Sicherheits-Headers
];
```

---

## 🎨 Frontend UI Component (index.html)

> **Datei**: `public/index.html` (1240 Zeilen)  
> **Design**: Web 3.0 + Neumorphism + Glassmorphism

### 🌟 Design System Komponenten

```css
/* Web 3.0 Design Token System */
:root {
  /* 🎨 Color System */
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --text-primary: #0f172a;
  --accent-primary: #6366f1;
  --accent-secondary: #8b5cf6;
  
  /* ✨ Neumorphism Shadows */
  --neu-shadow-light: 9px 9px 16px #d1d5db, -9px -9px 16px #ffffff;
  --neu-shadow-pressed: inset 4px 4px 8px #d1d5db, inset -4px -4px 8px #ffffff;
  
  /* 🌈 Gradient System */
  --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --gradient-mesh: linear-gradient(45deg, #667eea, #764ba2, #f093fb);
  
  /* 🎭 Animation System */
  --animation-speed: 0.3s;
  --animation-ease: cubic-bezier(0.4, 0, 0.2, 1);
}
```

### 🏗️ UI-Struktur

```html
<!-- Hauptstruktur der Benutzeroberfläche -->
<body>
  <!-- 🌌 Animated Background Elements -->
  <div class="gradient-mesh"></div>
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>
  <div class="grid-pattern"></div>
  
  <!-- 📱 Main Application Container -->
  <div class="main-container">
    <!-- 🎯 Hero Section -->
    <section class="hero-section">
      <div class="hero-badge">✨ AI-Powered Optimization</div>
      <h1 class="hero-title">Toolbox Pro</h1>
      <p class="hero-subtitle">The Future of File Optimization</p>
    </section>
    
    <!-- 🛠️ Main Tool Interface -->
    <section class="compression-tool">
      <!-- File Upload Area -->
      <!-- Quality Controls -->
      <!-- Format Selection -->
      <!-- Progress Tracking -->
      <!-- Results Display -->
    </section>
    
    <!-- 📊 Advanced Features -->
    <section class="advanced-tools">
      <!-- Batch Processing -->
      <!-- HEIC Conversion -->
      <!-- QR Code Generator -->
      <!-- Additional Tools -->
    </section>
  </div>
</body>
```

### 🎭 Interaktive Komponenten

```javascript
// Frontend JavaScript Komponenten
const uiComponents = {
  fileUpload: {
    dragDrop: 'Drag & Drop Interface',
    preview: 'Image Preview Generation',
    validation: 'Client-side File Validation',
    progress: 'Upload Progress Tracking'
  },
  
  compressionTool: {
    qualitySlider: 'Interactive Quality Control',
    formatSelector: 'Format Selection Buttons',
    batchMode: 'Multiple File Handling',
    realTimePreview: 'Live Compression Preview'
  },
  
  resultsDisplay: {
    beforeAfter: 'Before/After Comparison',
    statistics: 'Compression Statistics',
    downloadOptions: 'Single/Batch Download',
    sharing: 'Result Sharing Options'
  }
}
```

---

## ⚡ Processing Engine (SimpleQueue)

> **Integration**: Klasse innerhalb des Express-Servers  
> **Rolle**: Bildverarbeitung und Job-Management

### 🔄 Queue-Management-System

```javascript
class SimpleQueue {
  constructor() {
    this.jobs = new Map();           // Job-Speicher: Map<id, job>
    this.jobCounter = 0;             // Eindeutige Job-IDs
    this.processing = false;         // Verhindert gleichzeitige Verarbeitung
  }
  
  // ➕ Job hinzufügen
  add(type, data) {
    const jobId = ++this.jobCounter;
    const job = {
      id: jobId,
      type: type,                    // 'compress', 'heic', 'qrcode', etc.
      data: data,                    // Verarbeitungsdaten
      status: 'waiting',             // waiting → active → completed/failed
      createdAt: new Date()
    };
    
    this.jobs.set(jobId, job);
    this.processNext();              // Starte Verarbeitung
    return { id: jobId };
  }
  
  // ⚙️ Nächsten Job verarbeiten
  async processNext() {
    if (this.processing) return;     // Prevent concurrent processing
    
    const waitingJob = Array.from(this.jobs.values())
      .find(job => job.status === 'waiting');
    
    if (!waitingJob) return;
    
    this.processing = true;
    waitingJob.status = 'active';
    
    try {
      const result = await this.processJob(waitingJob);
      waitingJob.status = 'completed';
      waitingJob.result = result;
    } catch (error) {
      waitingJob.status = 'failed';
      waitingJob.error = error.message;
    }
    
    this.processing = false;
    setTimeout(() => this.processNext(), 100);
  }
}
```

### 🖼️ Bildverarbeitungs-Pipeline

```javascript
// Sharp-basierte Bildverarbeitung
async processJob(job) {
  const { buffer, originalname, quality, format } = job.data;
  
  // 📊 Metadaten extrahieren
  let sharpInstance = sharp(buffer);
  const metadata = await sharpInstance.metadata();
  const originalSize = buffer.length;
  
  // 🎨 Format-spezifische Optimierung
  if (format === 'webp') {
    sharpInstance = sharpInstance.webp({ quality: quality });
  } else if (format === 'jpeg') {
    sharpInstance = sharpInstance.jpeg({ quality: quality });
  } else if (format === 'png') {
    sharpInstance = sharpInstance.png({
      quality: quality,
      compressionLevel: 9
    });
  }
  
  // ⚡ Verarbeitung durchführen
  const compressedBuffer = await sharpInstance.toBuffer();
  const compressionRatio = ((originalSize - compressedBuffer.length) / originalSize * 100).toFixed(1);
  
  // 📤 Ergebnis zurückgeben
  return {
    buffer: compressedBuffer,
    originalSize: originalSize,
    compressedSize: compressedBuffer.length,
    compressionRatio: compressionRatio,
    filename: originalname,
    format: format
  };
}
```

---

## 🔧 Advanced Features Component

> **Datei**: `public/advanced-features.js` (280 Zeilen)  
> **Rolle**: Erweiterte UI-Funktionalitäten

### 🎯 Feature-Module

```javascript
// Erweiterte Feature-Komponenten
const advancedFeatures = {
  // 🖼️ Image Preview Manager
  imagePreviewManager: {
    maxPreviews: 50,
    methods: ['addPreview', 'getPreview', 'clear'],
    storage: 'In-Memory Map'
  },
  
  // 📚 Compression History
  compressionHistory: {
    persistence: 'localStorage',
    maxItems: 100,
    methods: ['addJob', 'getStats', 'exportHistory']
  },
  
  // 🎛️ Settings Manager
  settingsManager: {
    themes: ['light', 'dark', 'auto'],
    preferences: 'Quality presets, Format defaults',
    sync: 'Cross-session persistence'
  },
  
  // 📊 Analytics Tracker
  analyticsTracker: {
    metrics: 'Usage statistics, Performance data',
    privacy: 'Local-only, no external sending',
    reports: 'Usage reports and insights'
  }
}
```

### 🎨 UI Enhancement Classes

```javascript
// Image Preview Manager
class ImagePreviewManager {
  constructor() {
    this.previews = new Map();
    this.maxPreviews = 50;
  }
  
  async addPreview(fileId, file) {
    // Limit preview cache size
    if (this.previews.size >= this.maxPreviews) {
      const oldestKey = this.previews.keys().next().value;
      this.previews.delete(oldestKey);
    }
    
    // Generate preview with metadata
    return new Promise((resolve) => {
      const reader = new FileReader();
      reader.onload = (e) => {
        const img = new Image();
        img.onload = () => {
          this.previews.set(fileId, {
            src: e.target.result,
            width: img.width,
            height: img.height,
            size: file.size,
            type: file.type,
            name: file.name
          });
          resolve();
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    });
  }
}
```

---

## 🔄 Komponenten-Interaktion

### 📡 Kommunikationsfluss

```mermaid
sequenceDiagram
    participant U as User/Frontend
    participant E as Electron Main
    participant S as Express Server
    participant Q as SimpleQueue
    participant P as Sharp Processor
    
    Note over U,P: Bildkomprimierung Workflow
    
    U->>E: File Upload via HTTP
    E->>S: Route to /compress endpoint
    S->>Q: Add job to queue
    Q->>P: Process with Sharp
    P->>Q: Return compressed image
    Q->>S: Job completed
    S->>U: Return job ID
    
    Note over U,P: Status Polling
    
    U->>S: GET /status/:id
    S->>Q: Check job status
    Q->>S: Return status + result
    S->>U: Job status response
    
    Note over U,P: Download Result
    
    U->>S: GET /download/:id  
    S->>Q: Get completed job
    Q->>S: Return image buffer
    S->>U: Send compressed image
```

### 🔗 Datenfluss zwischen Komponenten

```javascript
// Typischer Datenfluss
const dataFlow = {
  // 1. Frontend → Server
  upload: {
    method: 'POST /compress',
    payload: 'FormData with image file',
    headers: 'multipart/form-data'
  },
  
  // 2. Server → Queue
  queueing: {
    action: 'imageQueue.add("compress", data)',
    data: '{ buffer, originalname, quality, format }'
  },
  
  // 3. Queue → Processor
  processing: {
    engine: 'Sharp library',
    operations: 'Resize, compress, convert format',
    output: 'Optimized image buffer'
  },
  
  // 4. Results → Frontend
  response: {
    status: 'GET /status/:id polling',
    download: 'GET /download/:id for result',
    format: 'Binary image data'
  }
}
```

---

## 🛠️ Konfiguration & Anpassung

### ⚙️ Komponentenkonfiguration

```javascript
// Konfigurierbare Aspekte der Komponenten
const componentConfig = {
  electronWindow: {
    configurable: [
      'Window dimensions (width, height)',
      'Minimum size constraints',
      'Theme and visual effects',
      'Menu structure',
      'Keyboard shortcuts'
    ]
  },
  
  expressServer: {
    configurable: [
      'Port number (auto-detection)',
      'File size limits (50MB default)',
      'Allowed file types',
      'CORS settings',
      'Rate limiting (geplant)'
    ]
  },
  
  processingQueue: {
    configurable: [
      'Concurrent job limit (1 default)',
      'Job timeout settings',
      'Queue size limits',
      'Cleanup intervals',
      'Priority handling (geplant)'
    ]
  },
  
  frontend: {
    configurable: [
      'Theme selection (light/dark)',
      'Language settings',
      'Quality presets',
      'Default formats',
      'Animation preferences'
    ]
  }
}
```

---

## 🔗 Verwandte Dokumentation

### 📚 Direkte Fortsetzungen
- **[🔌 API Referenz](04-api-reference.md)** - Detaillierte API-Dokumentation
- **[🎨 Frontend Guide](05-frontend-guide.md)** - Frontend-Implementierung verstehen

### 🛠️ Implementierungs-Details
- **[💾 Backend Services](06-backend-services.md)** - Backend-Services im Detail
- **[🖼️ Image Processing](features/image-processing.md)** - Bildverarbeitung verstehen

### 🔧 Technische Referenzen
- **[📁 Code Structure](reference/code-structure.md)** - Detaillierte Code-Organisation
- **[🔧 Dependencies](reference/dependencies.md)** - Dependency-Analyse

---

*Nächste Schritte: [🔌 API Referenz verstehen](04-api-reference.md)*