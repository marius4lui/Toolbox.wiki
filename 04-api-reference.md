# 🔌 Toolbox Pro - API Referenz

> **[← 🧩 Core Components](03-core-components.md)** | **[📋 Hauptdokumentation](README.md)** | **[🎨 Frontend Guide →](05-frontend-guide.md)**

## 🎯 API-Übersicht

Toolbox Pro bietet eine **RESTful HTTP API** über `localhost`, die sowohl für die Desktop-Anwendung als auch für Web-Integrationen verwendet werden kann.

```
Base URL: http://localhost:{PORT}
Standard Port: 3000 (dynamisch ermittelt)
Protokoll: HTTP/1.1
Format: JSON + Multipart/Form-Data
Authentication: Keine (localhost-only)
```

---

## 📤 Bildkomprimierung-API

### `POST /compress` - Einzelbild komprimieren

**Zweck**: Lädt ein Bild hoch und startet die Komprimierung

```http
POST /compress HTTP/1.1
Host: localhost:3000
Content-Type: multipart/form-data

--boundary123
Content-Disposition: form-data; name="image"; filename="photo.jpg"
Content-Type: image/jpeg

[BINARY_IMAGE_DATA]
--boundary123
Content-Disposition: form-data; name="quality"

80
--boundary123
Content-Disposition: form-data; name="format"

webp
--boundary123--
```

#### 📋 Request Parameters

| Parameter | Typ | Erforderlich | Beschreibung |
|-----------|-----|-------------|-------------|
| `image` | File | ✅ | Bilddatei (JPEG, PNG, WebP, GIF, BMP, TIFF) |
| `quality` | Integer | ❌ | Qualität 1-100 (Default: 80) |
| `format` | String | ❌ | Ausgabeformat: 'jpeg', 'png', 'webp' (Default: 'jpeg') |

#### ✅ Response (200 OK)

```json
{
  "jobId": 1,
  "message": "Bild wird verarbeitet...",
  "filename": "photo.jpg"
}
```

#### ❌ Error Responses

```json
// 400 Bad Request - Keine Datei
{
  "error": "Keine Datei hochgeladen"
}

// 400 Bad Request - Ungültiger Dateityp
{
  "error": "Nur Bilddateien (JPEG, PNG, WebP, GIF, BMP, TIFF) sind erlaubt!"
}

// 413 Payload Too Large - Datei zu groß
{
  "error": "File too large"
}
```

### 📊 Implementierungs-Beispiel

```javascript
// Frontend JavaScript
async function compressImage(file, quality = 80, format = 'webp') {
  const formData = new FormData();
  formData.append('image', file);
  formData.append('quality', quality);
  formData.append('format', format);
  
  try {
    const response = await fetch('/compress', {
      method: 'POST',
      body: formData
    });
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    
    const result = await response.json();
    console.log('Job erstellt:', result.jobId);
    return result.jobId;
  } catch (error) {
    console.error('Komprimierung fehlgeschlagen:', error);
    throw error;
  }
}
```

---

## 📊 Status-Tracking-API

### `GET /status/:jobId` - Job-Status abrufen

**Zweck**: Fragt den aktuellen Status eines Komprimierungs-Jobs ab

```http
GET /status/1 HTTP/1.1
Host: localhost:3000
```

#### ✅ Response - Job läuft

```json
{
  "status": "waiting",
  "filename": "photo.jpg"
}
```

#### ✅ Response - Job aktiv

```json
{
  "status": "active", 
  "filename": "photo.jpg"
}
```

#### ✅ Response - Job abgeschlossen

```json
{
  "status": "completed",
  "filename": "photo.jpg",
  "result": {
    "originalSize": 2048576,
    "compressedSize": 524288,
    "compressionRatio": "74.4",
    "format": "webp"
  }
}
```

#### ❌ Response - Job fehlgeschlagen

```json
{
  "status": "failed",
  "filename": "photo.jpg", 
  "error": "Unsupported image format"
}
```

#### ❌ Response - Job nicht gefunden

```json
{
  "error": "Job nicht gefunden"
}
```

### 🔄 Polling-Implementierung

```javascript
// Status-Polling mit exponential backoff
async function pollJobStatus(jobId, maxAttempts = 30) {
  let attempts = 0;
  let delay = 500; // Start with 500ms
  
  while (attempts < maxAttempts) {
    try {
      const response = await fetch(`/status/${jobId}`);
      const status = await response.json();
      
      if (status.status === 'completed') {
        return status;
      } else if (status.status === 'failed') {
        throw new Error(status.error);
      }
      
      // Job still processing, wait and retry
      await new Promise(resolve => setTimeout(resolve, delay));
      delay = Math.min(delay * 1.1, 2000); // Max 2s delay
      attempts++;
    } catch (error) {
      console.error('Status check failed:', error);
      throw error;
    }
  }
  
  throw new Error('Job timeout - took too long to complete');
}
```

---

## 📥 Download-API

### `GET /download/:jobId` - Verarbeitete Datei herunterladen

**Zweck**: Lädt das komprimierte Bild herunter

```http
GET /download/1 HTTP/1.1
Host: localhost:3000
```

#### ✅ Response (200 OK)

```http
HTTP/1.1 200 OK
Content-Type: image/webp
Content-Disposition: attachment; filename="photo_compressed.webp"
Content-Length: 524288

[BINARY_IMAGE_DATA]
```

#### ❌ Response - Datei nicht verfügbar

```json
{
  "error": "Datei nicht verfügbar"
}
```

### 💾 Download-Implementierung

```javascript
// Download-Helper-Funktion
async function downloadCompressedImage(jobId) {
  try {
    const response = await fetch(`/download/${jobId}`);
    
    if (!response.ok) {
      throw new Error(`Download failed: ${response.status}`);
    }
    
    // Get filename from Content-Disposition header
    const contentDisposition = response.headers.get('content-disposition');
    const filename = contentDisposition
      ?.split('filename=')[1]
      ?.replace(/"/g, '') || 'compressed_image';
    
    // Create blob and download
    const blob = await response.blob();
    const url = URL.createObjectURL(blob);
    
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  } catch (error) {
    console.error('Download fehlgeschlagen:', error);
    throw error;
  }
}
```

---

## 📦 Batch-Processing-API

### `POST /batch-compress` - Mehrere Bilder komprimieren

**Zweck**: Lädt mehrere Bilder gleichzeitig hoch und startet Batch-Verarbeitung

```http
POST /batch-compress HTTP/1.1
Host: localhost:3000
Content-Type: multipart/form-data

--boundary123
Content-Disposition: form-data; name="images"; filename="photo1.jpg"
Content-Type: image/jpeg

[BINARY_IMAGE_DATA_1]
--boundary123
Content-Disposition: form-data; name="images"; filename="photo2.png"
Content-Type: image/png

[BINARY_IMAGE_DATA_2]
--boundary123
Content-Disposition: form-data; name="quality"

75
--boundary123
Content-Disposition: form-data; name="format"

webp
--boundary123--
```

#### 📋 Request Parameters

| Parameter | Typ | Erforderlich | Beschreibung |
|-----------|-----|-------------|-------------|
| `images` | File[] | ✅ | Array von Bilddateien (max. 20) |
| `quality` | Integer | ❌ | Qualität für alle Bilder (Default: 80) |
| `format` | String | ❌ | Ausgabeformat für alle Bilder (Default: 'jpeg') |

#### ✅ Response (200 OK)

```json
{
  "jobIds": [1, 2, 3],
  "message": "3 Bilder werden verarbeitet...",
  "files": ["photo1.jpg", "photo2.png", "photo3.gif"]
}
```

### 🔄 Batch-Status-Tracking

```javascript
// Batch-Status verfolgen
async function trackBatchProgress(jobIds) {
  const results = [];
  const statusPromises = jobIds.map(id => pollJobStatus(id));
  
  try {
    const statuses = await Promise.allSettled(statusPromises);
    
    statuses.forEach((status, index) => {
      if (status.status === 'fulfilled') {
        results.push({
          jobId: jobIds[index],
          success: true,
          data: status.value
        });
      } else {
        results.push({
          jobId: jobIds[index], 
          success: false,
          error: status.reason.message
        });
      }
    });
    
    return results;
  } catch (error) {
    console.error('Batch tracking failed:', error);
    throw error;
  }
}
```

---

## 📥 Batch-Download-API

### `GET /download-all` - Alle Dateien als Archiv herunterladen

**Zweck**: Lädt mehrere komprimierte Bilder als ZIP- oder TAR-Archiv herunter

```http
GET /download-all?jobs=1,2,3&type=zip HTTP/1.1
Host: localhost:3000
```

#### 📋 Query Parameters

| Parameter | Typ | Erforderlich | Beschreibung |
|-----------|-----|-------------|-------------|
| `jobs` | String | ✅ | Komma-getrennte Job-IDs |
| `type` | String | ❌ | 'zip' oder 'tar' (Default: 'zip') |

#### ✅ Response - ZIP Archive

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="compressed_images_1632825600000.zip"
Content-Length: 1572864

[BINARY_ZIP_DATA]
```

#### ✅ Response - TAR Archive

```http
HTTP/1.1 200 OK
Content-Type: application/gzip
Content-Disposition: attachment; filename="compressed_images_1632825600000.tar.gz"
Content-Length: 1398272

[BINARY_TAR_DATA]
```

---

## 📊 System-APIs

### `GET /queue-stats` - Queue-Statistiken

**Zweck**: Ruft aktuelle Statistiken des Verarbeitungs-Queue ab

```http
GET /queue-stats HTTP/1.1
Host: localhost:3000
```

#### ✅ Response (200 OK)

```json
{
  "waiting": 2,
  "active": 1,
  "completed": 15,
  "failed": 0,
  "workers": 1
}
```

### `GET /system-info` - Systeminformationen

**Zweck**: Ruft Systeminformationen und App-Status ab

```http
GET /system-info HTTP/1.1
Host: localhost:3000
```

#### ✅ Response (200 OK)

```json
{
  "platform": "win32",
  "arch": "x64",
  "nodeVersion": "v18.17.0",
  "memoryUsage": {
    "rss": 52428800,
    "heapTotal": 25165824,
    "heapUsed": 18874368,
    "external": 8765432
  },
  "uptime": 3600.5,
  "appVersion": "2.0.0"
}
```

### `POST /analyze` - Bildanalyse

**Zweck**: Analysiert ein Bild und gibt Optimierungsvorschläge

```http
POST /analyze HTTP/1.1
Host: localhost:3000
Content-Type: multipart/form-data

--boundary123
Content-Disposition: form-data; name="image"; filename="large_photo.jpg"
Content-Type: image/jpeg

[BINARY_IMAGE_DATA]
--boundary123--
```

#### ✅ Response (200 OK)

```json
{
  "metadata": {
    "format": "jpeg",
    "width": 4000,
    "height": 3000,
    "channels": 3,
    "density": 72,
    "hasAlpha": false,
    "size": "2.5 MB"
  },
  "suggestions": [
    {
      "type": "resize",
      "message": "Bild ist sehr groß. Consider resizing for web use.",
      "current": "4000x3000",
      "suggested": "1920x1080 or smaller"
    },
    {
      "type": "compression",
      "message": "Large file size. Quality reduction recommended.",
      "current": "2.5 MB",
      "suggested": "Try 70-80% quality"
    }
  ]
}
```

---

## 🔒 Sicherheit & Validierung

### 🛡️ Request Validation

```javascript
// Server-seitige Validierung
const securityMeasures = {
  fileTypeValidation: {
    allowedMimeTypes: [
      'image/jpeg', 'image/jpg', 'image/png',
      'image/webp', 'image/gif', 'image/bmp', 'image/tiff'
    ],
    magicNumberCheck: 'Prüfung der tatsächlichen Dateiheader',
    extensionValidation: 'Dateiendung vs. MIME-Type Abgleich'
  },
  
  fileSizeValidation: {
    maxSize: '50MB per file',
    totalBatchSize: '200MB per batch request',
    memoryLimit: 'Multer memory storage limits'
  },
  
  rateLimiting: {
    implemented: false,
    planned: 'IP-based rate limiting for abuse prevention'
  },
  
  accessControl: {
    origin: 'localhost only',
    cors: 'Same-origin policy enforced',
    authentication: 'None required (local app)'
  }
}
```

### 🚨 Error Handling

```javascript
// Umfassende Fehlerbehandlung
const errorHandling = {
  clientErrors: {
    400: 'Bad Request - Invalid parameters',
    413: 'Payload Too Large - File size exceeded',
    415: 'Unsupported Media Type - Invalid file type',
    429: 'Too Many Requests - Rate limit exceeded (geplant)'
  },
  
  serverErrors: {
    500: 'Internal Server Error - Processing failed',
    503: 'Service Unavailable - Queue overloaded',
    507: 'Insufficient Storage - Disk space low'
  },
  
  processingErrors: {
    imageCorruption: 'Sharp library error handling',
    memoryExhaustion: 'Out of memory protection',
    timeoutHandling: 'Long-running job cancellation'
  }
}
```

---

## 📈 Performance & Monitoring

### ⚡ Performance Characteristics

```javascript
// Typische Performance-Metriken
const performanceMetrics = {
  uploadSpeed: {
    local: '100+ MB/s (memory only)',
    bottleneck: 'Disk I/O for very large files',
    optimization: 'Streaming upload processing'
  },
  
  processingSpeed: {
    jpeg_1MB: '~200ms average',
    png_5MB: '~800ms average',
    webp_conversion: '~300ms additional',
    batch_20_images: '~5-8s total'
  },
  
  memoryUsage: {
    baseline: '~50MB',
    perImage: '~20-50MB during processing',
    peak: '~300MB for large batch',
    cleanup: 'Automatic garbage collection'
  }
}
```

### 📊 Monitoring Endpoints

```javascript
// Monitoring und Debugging
const monitoringAPIs = {
  healthCheck: {
    endpoint: 'GET /health',
    response: '{ status: "ok", timestamp: "..." }',
    planned: true
  },
  
  metrics: {
    endpoint: 'GET /metrics', 
    format: 'Prometheus format',
    metrics: ['request_count', 'processing_time', 'queue_size'],
    planned: true
  },
  
  logs: {
    endpoint: 'GET /logs',
    levels: ['error', 'warn', 'info', 'debug'],
    format: 'JSON structured logs',
    planned: true
  }
}
```

---

## 🔧 API Client Libraries

### 🌐 JavaScript/TypeScript Client

```typescript
// TypeScript API Client
class ToolboxProClient {
  private baseUrl: string;
  
  constructor(baseUrl = 'http://localhost:3000') {
    this.baseUrl = baseUrl;
  }
  
  async compressImage(
    file: File, 
    options: { quality?: number; format?: string } = {}
  ): Promise<{ jobId: number; filename: string }> {
    const formData = new FormData();
    formData.append('image', file);
    
    if (options.quality) formData.append('quality', options.quality.toString());
    if (options.format) formData.append('format', options.format);
    
    const response = await fetch(`${this.baseUrl}/compress`, {
      method: 'POST',
      body: formData
    });
    
    if (!response.ok) {
      throw new Error(`API Error: ${response.status}`);
    }
    
    return response.json();
  }
  
  async getJobStatus(jobId: number): Promise<JobStatus> {
    const response = await fetch(`${this.baseUrl}/status/${jobId}`);
    return response.json();
  }
  
  async downloadResult(jobId: number): Promise<Blob> {
    const response = await fetch(`${this.baseUrl}/download/${jobId}`);
    
    if (!response.ok) {
      throw new Error(`Download failed: ${response.status}`);
    }
    
    return response.blob();
  }
}

// TypeScript Interfaces
interface JobStatus {
  status: 'waiting' | 'active' | 'completed' | 'failed';
  filename: string;
  result?: CompressionResult;
  error?: string;
}

interface CompressionResult {
  originalSize: number;
  compressedSize: number;
  compressionRatio: string;
  format: string;
}
```

---

## 🔗 Verwandte Dokumentation

### 📚 Direkte Fortsetzungen
- **[🎨 Frontend Guide](05-frontend-guide.md)** - Frontend-Implementierung verstehen
- **[💾 Backend Services](06-backend-services.md)** - Backend-Services im Detail

### 🛠️ Praktische Guides
- **[🖼️ Image Processing](features/image-processing.md)** - Bildverarbeitung mit Sharp
- **[📊 Queue Management](features/queue-system.md)** - Queue-System verstehen

### 🔧 Technische Referenzen
- **[🔒 Security Features](features/security.md)** - Sicherheitskonzepte
- **[⚡ Performance](features/performance.md)** - Performance-Optimierungen

---

*Nächste Schritte: [🎨 Frontend Implementation verstehen](05-frontend-guide.md)*