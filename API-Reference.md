# 🔌 Toolbox Pro - API Reference

> **[🏠 Home](Home)** | **[🏗️ Architektur](Architecture)** | **[🧩 Core Components](Core-Components)**

## 🎯 API Übersicht

Toolbox Pro stellt eine vollständige REST API zur Verfügung, die eine programmatische Nutzung der Bildverarbeitungs-Engine ermöglicht. Die API läuft standardmäßig auf `http://localhost:3000`.

```mermaid
graph TB
    A[Client Application] --> B[REST API Layer]
    B --> C[Request Validation]
    C --> D[Queue Management]
    D --> E[Sharp Processing]
    E --> F[Response Formatting]
    F --> A
```

## 🌐 Base Configuration

### 🔗 API Basis-URL
```
Base URL: http://localhost:3000/api/v1
Content-Type: application/json (für JSON)
Content-Type: multipart/form-data (für Uploads)
```

### 🔒 Authentication
```javascript
// Derzeit keine Authentifizierung erforderlich
// Zukunft: JWT Token Support geplant
const headers = {
  'Content-Type': 'application/json'
  // 'Authorization': 'Bearer YOUR_TOKEN' (geplant)
}
```

## 📊 Core Endpoints

### 🖼️ Single Image Processing

**`POST /api/v1/optimize`**

Verarbeitet ein einzelnes Bild mit den angegebenen Einstellungen.

```javascript
// Request
const formData = new FormData();
formData.append('image', fileInput.files[0]);
formData.append('quality', '80');
formData.append('format', 'webp');

const response = await fetch('/api/v1/optimize', {
  method: 'POST',
  body: formData
});

const result = await response.json();
```

**Response:**
```json
{
  "success": true,
  "jobId": "1634567890123",
  "originalFilename": "photo.jpg",
  "processedFilename": "photo_optimized.webp",
  "originalSize": 2048576,
  "processedSize": 524288,
  "compressionRatio": "74.4%",
  "downloadUrl": "/download/1634567890123",
  "processingTime": 1.23,
  "metadata": {
    "width": 1920,
    "height": 1080,
    "format": "webp",
    "quality": 80
  }
}
```

### 📦 Batch Processing

**`POST /api/v1/batch`**

Verarbeitet mehrere Bilder gleichzeitig.

```javascript
// Request
const formData = new FormData();
Array.from(fileInput.files).forEach((file, index) => {
  formData.append(`images`, file);
});
formData.append('settings', JSON.stringify({
  quality: 80,
  format: 'webp'
}));

const response = await fetch('/api/v1/batch', {
  method: 'POST',
  body: formData
});
```

**Response:**
```json
{
  "success": true,
  "batchId": "batch_1634567890",
  "totalFiles": 5,
  "queuedJobs": [
    {
      "jobId": "1634567890124",
      "filename": "image1.jpg",
      "status": "queued"
    },
    {
      "jobId": "1634567890125", 
      "filename": "image2.png",
      "status": "queued"
    }
  ],
  "estimatedTime": "15 seconds"
}
```

### 📊 Queue Management

**`GET /api/v1/queue-stats`**

Ruft aktuelle Queue-Statistiken ab.

```javascript
const response = await fetch('/api/v1/queue-stats');
const stats = await response.json();
```

**Response:**
```json
{
  "queue": {
    "waiting": 3,
    "active": 2,
    "completed": 47,
    "failed": 1
  },
  "performance": {
    "averageProcessingTime": 2.3,
    "throughput": "26 images/minute",
    "memoryUsage": "45MB",
    "cpuUsage": "35%"
  },
  "workers": {
    "maxConcurrent": 4,
    "activeWorkers": 2
  }
}
```

**`GET /api/v1/queue/:jobId`**

Ruft Status eines spezifischen Jobs ab.

```javascript
const response = await fetch(`/api/v1/queue/${jobId}`);
const jobStatus = await response.json();
```

**Response:**
```json
{
  "jobId": "1634567890123",
  "status": "completed",
  "progress": 100,
  "originalFilename": "photo.jpg",
  "processedFilename": "photo_optimized.webp",
  "result": {
    "originalSize": 2048576,
    "processedSize": 524288,
    "compressionRatio": "74.4%",
    "downloadUrl": "/download/1634567890123"
  },
  "createdAt": "2023-10-18T10:30:00Z",
  "completedAt": "2023-10-18T10:30:02Z",
  "processingTime": 1.23
}
```

**`DELETE /api/v1/queue/:jobId`**

Bricht einen Job ab (nur möglich wenn status = "waiting" oder "active").

```javascript
const response = await fetch(`/api/v1/queue/${jobId}`, {
  method: 'DELETE'
});
```

### 📥 File Download

**`GET /download/:jobId`**

Lädt das verarbeitete Bild herunter.

```javascript
// Direct Download
window.open(`/download/${jobId}`, '_blank');

// Programmatic Download
const response = await fetch(`/download/${jobId}`);
const blob = await response.blob();
const url = URL.createObjectURL(blob);
```

### 🏥 Health Check

**`GET /api/v1/health`**

System-Status prüfen.

```javascript
const response = await fetch('/api/v1/health');
const health = await response.json();
```

**Response:**
```json
{
  "status": "healthy",
  "version": "2.0.0",
  "uptime": 3661,
  "services": {
    "sharp": "operational",
    "queue": "operational",
    "storage": "operational"
  },
  "system": {
    "memory": {
      "used": "45MB",
      "free": "7.2GB",
      "usage": "0.6%"
    },
    "cpu": {
      "usage": "12%",
      "cores": 8
    }
  }
}
```

## ⚙️ Request Parameters

### 🖼️ Image Processing Options

```javascript
const processingOptions = {
  // Format-Conversion
  format: 'jpeg|png|webp|avif',  // Output format
  
  // Quality Settings
  quality: 1-100,                // Quality level
  
  // Resize Options
  width: Number,                 // Target width (optional)
  height: Number,                // Target height (optional)
  fit: 'cover|contain|fill|inside|outside', // Resize strategy
  
  // Advanced Options
  progressive: Boolean,          // Progressive JPEG
  lossless: Boolean,            // Lossless compression (WebP)
  effort: 0-6,                  // Compression effort (WebP)
  
  // Metadata
  preserveMetadata: Boolean,     // Keep EXIF data
  stripMetadata: Boolean,        // Remove all metadata
  
  // Sharp-specific
  withoutEnlargement: Boolean,   // Don't upscale
  background: String             // Background color for transparent images
}
```

### 📊 Batch Processing Options

```javascript
const batchOptions = {
  // Processing Settings (applied to all images)
  settings: {
    format: 'webp',
    quality: 80,
    progressive: true
  },
  
  // Batch Configuration  
  maxConcurrent: 4,              // Max parallel jobs
  priority: 'normal|high|low',   // Processing priority
  
  // Output Options
  naming: {
    pattern: '{filename}_{format}', // Naming pattern
    prefix: 'optimized_',           // Filename prefix
    suffix: '_compressed'           // Filename suffix
  },
  
  // Error Handling
  continueOnError: true,         // Continue if one file fails
  skipDuplicates: false         // Skip files already processed
}
```

## 📱 Client Libraries & SDKs

### 🌐 JavaScript/Browser

```javascript
// Toolbox Pro Client Library
class ToolboxClient {
  constructor(baseUrl = 'http://localhost:3000') {
    this.baseUrl = baseUrl;
  }
  
  // Single image optimization
  async optimizeImage(file, options = {}) {
    const formData = new FormData();
    formData.append('image', file);
    
    Object.entries(options).forEach(([key, value]) => {
      formData.append(key, value);
    });
    
    const response = await fetch(`${this.baseUrl}/api/v1/optimize`, {
      method: 'POST',
      body: formData
    });
    
    return response.json();
  }
  
  // Batch processing
  async batchOptimize(files, options = {}) {
    const formData = new FormData();
    
    files.forEach(file => {
      formData.append('images', file);
    });
    
    formData.append('settings', JSON.stringify(options));
    
    const response = await fetch(`${this.baseUrl}/api/v1/batch`, {
      method: 'POST', 
      body: formData
    });
    
    return response.json();
  }
  
  // Queue monitoring
  async getQueueStats() {
    const response = await fetch(`${this.baseUrl}/api/v1/queue-stats`);
    return response.json();
  }
  
  // Job status
  async getJobStatus(jobId) {
    const response = await fetch(`${this.baseUrl}/api/v1/queue/${jobId}`);
    return response.json();
  }
}

// Usage
const client = new ToolboxClient();
const result = await client.optimizeImage(file, { 
  format: 'webp', 
  quality: 80 
});
```

### 🐍 Python SDK (Community)

```python
# pip install toolbox-pro-client
import toolbox_pro

client = toolbox_pro.Client('http://localhost:3000')

# Single optimization
result = client.optimize_image(
    file_path='photo.jpg',
    format='webp',
    quality=80
)

# Batch processing  
results = client.batch_optimize(
    files=['img1.jpg', 'img2.png'],
    settings={'format': 'webp', 'quality': 80}
)
```

### 🦀 Rust Crate (Community)

```rust
// Cargo.toml: toolbox-pro = "0.1.0"
use toolbox_pro::Client;

let client = Client::new("http://localhost:3000");
let result = client.optimize_image("photo.jpg", OptimizeOptions {
    format: Format::WebP,
    quality: 80,
    ..Default::default()
}).await?;
```

## 🔄 Real-time Updates (WebSocket)

### 📡 WebSocket Connection

```javascript
// Connect to WebSocket for real-time updates
const ws = new WebSocket('ws://localhost:3000/ws');

ws.onmessage = (event) => {
  const update = JSON.parse(event.data);
  
  switch(update.type) {
    case 'job_progress':
      updateProgress(update.jobId, update.progress);
      break;
      
    case 'job_completed':
      showCompletion(update.jobId, update.result);
      break;
      
    case 'queue_stats':
      updateQueueDisplay(update.stats);
      break;
  }
};

// Subscribe to specific job updates
ws.send(JSON.stringify({
  type: 'subscribe_job',
  jobId: '1634567890123'
}));
```

## 🚨 Error Handling

### 📋 Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "INVALID_FORMAT",
    "message": "Unsupported image format: .xyz",
    "details": {
      "supportedFormats": ["jpg", "png", "webp", "gif"],
      "receivedFormat": "xyz"
    }
  },
  "requestId": "req_1634567890123",
  "timestamp": "2023-10-18T10:30:00Z"
}
```

### 🔧 Common Error Codes

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `INVALID_FORMAT` | Unsupported image format | 400 |
| `FILE_TOO_LARGE` | File exceeds size limit | 413 |
| `PROCESSING_FAILED` | Image processing error | 500 |
| `QUEUE_FULL` | Too many pending jobs | 503 |
| `JOB_NOT_FOUND` | Job ID not found | 404 |
| `INVALID_PARAMETERS` | Invalid request parameters | 400 |

### 🛠️ Error Handling Best Practices

```javascript
// Robust error handling
async function optimizeWithRetry(file, options, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const result = await client.optimizeImage(file, options);
      return result;
    } catch (error) {
      if (error.code === 'QUEUE_FULL' && attempt < maxRetries) {
        // Wait and retry for queue full
        await sleep(2000 * attempt);
        continue;
      }
      
      if (error.code === 'FILE_TOO_LARGE') {
        // Reduce quality and retry
        options.quality = Math.max(50, options.quality - 20);
        continue;
      }
      
      throw error; // Re-throw for other errors
    }
  }
}
```

## 🔗 Verwandte Dokumentation

### 📚 Implementation Details
- **[🧩 Core Components](Core-Components)** - Backend-Implementierung
- **[🖼️ Image Processing](Image-Processing)** - Processing-Engine
- **[📊 Queue System](Queue-System)** - Queue-Management

### 🛠️ Development
- **[⚡ Quick Start](Quick-Start)** - Schneller Einstieg
- **[🏆 Contributing](Contributing)** - API erweitern
- **[📁 Code Structure](Code-Structure)** - Codebase verstehen

---

*Die API ist vollständig dokumentiert und wird kontinuierlich erweitert. Für spezielle Anforderungen können weitere Endpunkte hinzugefügt werden.*