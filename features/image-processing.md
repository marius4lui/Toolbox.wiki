# 🖼️ Toolbox Pro - Image Processing Engine

> **[← 📋 Hauptdokumentation](../README.md)** | **[🧩 Core Components](../03-core-components.md)** | **[📊 Queue System →](queue-system.md)**

## 🎯 Bildverarbeitungs-Übersicht

Toolbox Pro verwendet **Sharp**, eine hochperformante Node.js-Bildverarbeitungsbibliothek, die auf der libvips C-Bibliothek basiert. Dies ermöglicht extrem schnelle und speichereffiziente Bildoperationen.

```mermaid
graph LR
    A[📤 Upload] --> B[🔍 Validation]
    B --> C[📊 Metadata]
    C --> D[⚙️ Sharp Processing]
    D --> E[🎨 Format Conversion]
    E --> F[📈 Quality Optimization]
    F --> G[💾 Buffer Output]
    G --> H[📥 Download]
```

---

## 🏗️ Sharp-Engine Architektur

### ⚡ Core Processing Pipeline

```javascript
// Hauptverarbeitungs-Pipeline in processJob()
async processJob(job) {
  const { buffer, originalname, quality, format } = job.data;
  
  // 🔍 1. Metadaten-Extraktion
  let sharpInstance = sharp(buffer);
  const metadata = await sharpInstance.metadata();
  const originalSize = buffer.length;
  
  // 🎨 2. Format-spezifische Optimierung
  if (format === 'webp') {
    sharpInstance = sharpInstance.webp({ 
      quality: quality,
      effort: 6,           // Komprimierungsaufwand (0-6)
      lossless: false,     // Verlustbehaftete Komprimierung
      nearLossless: false, // Nahezu verlustfreie Komprimierung
      smartSubsample: true // Intelligente Subsampling
    });
  } else if (format === 'jpeg') {
    sharpInstance = sharpInstance.jpeg({ 
      quality: quality,
      progressive: true,    // Progressive JPEG
      mozjpeg: true,       // Mozilla JPEG Encoder
      trellisQuantisation: true, // Bessere Quantisierung
      overshootDeringing: true,  // Deringing-Filter
      optimiseScans: true        // Scan-Optimierung
    });
  } else if (format === 'png') {
    sharpInstance = sharpInstance.png({
      quality: quality,
      compressionLevel: 9,  // Maximale Komprimierung
      adaptiveFiltering: true, // Adaptive Filterung
      palette: true,       // Palette-Optimierung
      colours: 256,        // Maximale Farbanzahl
      dither: 1.0         // Dithering-Stärke
    });
  }
  
  // ⚡ 3. Verarbeitung durchführen
  const compressedBuffer = await sharpInstance.toBuffer();
  
  // 📊 4. Statistiken berechnen
  const compressionRatio = ((originalSize - compressedBuffer.length) / originalSize * 100).toFixed(1);
  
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

### 📊 Unterstützte Formate & Features

```javascript
// Umfassende Format-Unterstützung
const supportedFormats = {
  // 📥 Input-Formate (Lesen)
  input: [
    'JPEG', 'JPG',        // Standard-JPEG
    'PNG',                // Portable Network Graphics
    'WebP',               // Google WebP
    'GIF',                // Graphics Interchange Format  
    'BMP',                // Windows Bitmap
    'TIFF', 'TIF',        // Tagged Image File Format
    'SVG',                // Scalable Vector Graphics
    'HEIC', 'HEIF',       // High Efficiency Image Container
    'AVIF',               // AV1 Image File Format
    'RAW', 'CR2', 'NEF'   // Camera RAW Formate
  ],
  
  // 📤 Output-Formate (Schreiben)
  output: [
    'JPEG',               // Optimiert für Fotos
    'PNG',                // Optimiert für Grafiken mit Transparenz
    'WebP',               // Modernster Standard mit bester Komprimierung
    'AVIF',               // Neuester Standard (experimentell)
    'TIFF'                // Für professionelle Workflows
  ]
}
```

---

## 🎨 Format-spezifische Optimierungen

### 📸 JPEG-Optimierung

```javascript
// Erweiterte JPEG-Konfiguration
const jpegOptimization = {
  quality: 80,                    // Qualität (1-100)
  progressive: true,              // Progressive Encoding
  mozjpeg: true,                  // Mozilla JPEG Encoder verwenden
  
  // 🔧 Erweiterte Optionen
  trellisQuantisation: true,      // Bessere Quantisierungsalgorithmen
  overshootDeringing: true,       // Reduziert Ringing-Artefakte
  optimiseScans: true,            // Optimiert Progressive Scans
  optimiseCoding: true,           // Optimiert Huffman-Kodierung
  
  // 📊 Ausgabe-Einstellungen
  force: false,                   // Format nicht erzwingen
  withoutEnlargement: false,      // Vergrößerung erlauben
  withoutReduction: false         // Verkleinerung erlauben
}

// Anwendung:
sharpInstance.jpeg(jpegOptimization);
```

### 🎭 PNG-Optimierung

```javascript
// PNG-spezifische Optimierungen
const pngOptimization = {
  // 🎯 Qualitäts-Einstellungen
  quality: 80,                    // Qualität für Palette-basierte PNGs
  compressionLevel: 9,            // Zlib-Komprimierungslevel (0-9)
  
  // 🌈 Farb-Optimierungen  
  palette: true,                  // Konvertiere zu Palette wenn möglich
  colours: 256,                   // Maximale Farbanzahl in Palette
  dither: 1.0,                   // Dithering-Intensität (0.0-1.0)
  
  // 🔧 Erweiterte Optionen
  adaptiveFiltering: true,        // Adaptive PNG-Filter
  progressive: false,             // PNG unterstützt kein Progressive
  force: false                    // Format nicht erzwingen
}

// Spezielle PNG-Optimierungen
const advancedPngSettings = {
  // 📏 Bit-Tiefe Optimierung
  bitdepth: 8,                   // 1, 2, 4, 8, 16 Bit
  
  // 🎨 Farbtyp-Optimierung
  colourType: 'auto',            // auto, grey, rgb, palette
  
  // 🔍 Transparenz-Behandlung
  alphaQuality: 80,              // Qualität für Alpha-Kanal
  
  // 💾 Speicher-Optimierung
  effort: 7                      // CPU-Aufwand für bessere Komprimierung
}
```

### 🚀 WebP-Optimierung

```javascript
// WebP - Modernste Bildkomprimierung
const webpOptimization = {
  // 🎯 Qualitäts-Modi
  quality: 80,                    // Qualität für verlustbehaftete Komprimierung
  alphaQuality: 100,              // Qualität für Alpha-Kanal
  
  // 🔧 Komprimierungs-Modi
  lossless: false,                // Verlustfreie Komprimierung
  nearLossless: false,            // Nahezu verlustfreie Komprimierung
  
  // ⚡ Performance-Einstellungen
  effort: 6,                      // Komprimierungsaufwand (0-6)
  method: 6,                      // Komprimierungsmethode (0-6)
  
  // 🎨 Erweiterte Optionen
  smartSubsample: true,           // Intelligente Chroma-Subsampling
  preset: 'default',              // 'default', 'photo', 'picture', 'drawing', 'icon', 'text'
  
  // 🔍 Animation-Support (für animierte WebP)
  loop: 0,                        // Loop-Anzahl (0 = unendlich)
  delay: [100],                   // Frame-Delays in ms
  
  // 📊 Ausgabe-Kontrolle
  force: false                    // Format nicht erzwingen
}

// WebP-spezifische Erweiterte Features
const webpAdvanced = {
  // 🎭 Animations-Optimierung
  animated: false,                // Animierte WebP-Unterstützung
  
  // 🔧 Encoder-Optionen  
  minSize: false,                 // Minimiere Dateigröße über Qualität
  mixed: false,                   // Mische verlustbehaftete/verlustfreie Bereiche
  
  // 📈 Qualitäts-Kontrolle
  targetSize: 0,                  // Ziel-Dateigröße in Bytes
  targetPSNR: 0                   // Ziel-PSNR-Wert
}
```

---

## 📊 Metadaten-Extraktion & Analyse

### 🔍 Comprehensive Metadata Analysis

```javascript
// Vollständige Metadaten-Extraktion
async function extractMetadata(buffer) {
  const sharp_instance = sharp(buffer);
  const metadata = await sharp_instance.metadata();
  
  return {
    // 📏 Grundlegende Dimensionen
    format: metadata.format,           // Bildformat
    width: metadata.width,             // Breite in Pixeln
    height: metadata.height,           // Höhe in Pixeln
    channels: metadata.channels,       // Anzahl der Farbkanäle
    
    // 🎨 Farb-Informationen
    space: metadata.space,             // Farbraum (srgb, rgb, cmyk, etc.)
    depth: metadata.depth,             // Bit-Tiefe pro Kanal
    density: metadata.density,         // DPI-Auflösung
    hasProfile: metadata.hasProfile,   // ICC-Farbprofil vorhanden
    hasAlpha: metadata.hasAlpha,       // Alpha-Kanal vorhanden
    
    // 📐 Erweiterte Eigenschaften
    orientation: metadata.orientation, // EXIF-Orientierung (1-8)
    chromaSubsampling: metadata.chromaSubsampling, // Chroma-Subsampling
    isProgressive: metadata.isProgressive, // Progressive JPEG
    
    // 📊 Dateigröße und Performance
    size: buffer.length,               // Dateigröße in Bytes
    pixelCount: metadata.width * metadata.height, // Gesamtpixel
    aspectRatio: (metadata.width / metadata.height).toFixed(2),
    
    // 🔍 Format-spezifische Details
    formatSpecific: {
      jpeg: {
        quality: await estimateJpegQuality(buffer),
        progressive: metadata.isProgressive
      },
      png: {
        bitDepth: metadata.depth,
        colourType: getColorType(metadata)
      },
      webp: {
        hasAnimation: await checkWebPAnimation(buffer),
        lossless: await checkWebPLossless(buffer)
      }
    }
  };
}
```

### 🧮 Image Analysis Functions

```javascript
// Erweiterte Bildanalyse-Funktionen
const imageAnalysis = {
  // 📊 Qualitäts-Schätzung für JPEG
  async estimateJpegQuality(buffer) {
    // Analysiert JPEG-Header für Qualitäts-Schätzung
    // Implementierung basiert auf Quantisierungstabellen
    const quantTables = await extractQuantizationTables(buffer);
    return estimateQualityFromQuant(quantTables);
  },
  
  // 🎨 Farbanalyse
  async analyzeColors(buffer) {
    const image = sharp(buffer);
    const stats = await image.stats();
    
    return {
      dominantColors: await extractDominantColors(buffer),
      colorSpace: stats.channels.map(channel => ({
        mean: channel.mean,
        stdev: channel.stdev,
        min: channel.min,
        max: channel.max
      })),
      histogram: await image.histogram(),
      isMonochrome: stats.isOpaque && stats.channels.length === 1
    };
  },
  
  // 📐 Geometrie-Analyse
  analyzeGeometry(metadata) {
    const { width, height } = metadata;
    const aspectRatio = width / height;
    
    return {
      aspectRatio: aspectRatio.toFixed(3),
      orientation: width > height ? 'landscape' : height > width ? 'portrait' : 'square',
      megapixels: ((width * height) / 1000000).toFixed(2),
      printSize: {
        at72dpi: `${(width/72).toFixed(1)}" × ${(height/72).toFixed(1)}"`,
        at300dpi: `${(width/300).toFixed(1)}" × ${(height/300).toFixed(1)}"`
      }
    };
  }
}
```

---

## ⚙️ Erweiterte Verarbeitungsoperationen

### 🔄 Dynamische Größenanpassung

```javascript
// Intelligente Resize-Operationen
const resizeOperations = {
  // 📏 Smart Resize mit Seitenverhältnis-Erhaltung
  smartResize: async (buffer, maxWidth, maxHeight) => {
    const image = sharp(buffer);
    const metadata = await image.metadata();
    
    // Berechne optimale Dimensionen
    const aspectRatio = metadata.width / metadata.height;
    let newWidth, newHeight;
    
    if (aspectRatio > maxWidth / maxHeight) {
      newWidth = maxWidth;
      newHeight = Math.round(maxWidth / aspectRatio);
    } else {
      newHeight = maxHeight;
      newWidth = Math.round(maxHeight * aspectRatio);
    }
    
    return image
      .resize(newWidth, newHeight, {
        kernel: sharp.kernel.lanczos3,    // Hochwertiger Resampling-Algorithmus
        withoutEnlargement: true,         // Keine Vergrößerung
        fastShrinkOnLoad: true           // Schnelles Verkleinern beim Laden
      })
      .toBuffer();
  },
  
  // 🎯 Web-optimierte Größen
  generateWebSizes: async (buffer) => {
    const sizes = [
      { suffix: '_thumb', width: 150, height: 150 },
      { suffix: '_small', width: 400, height: 300 },
      { suffix: '_medium', width: 800, height: 600 },
      { suffix: '_large', width: 1200, height: 900 },
      { suffix: '_xl', width: 1920, height: 1440 }
    ];
    
    const results = [];
    for (const size of sizes) {
      const resized = await sharp(buffer)
        .resize(size.width, size.height, {
          fit: sharp.fit.inside,
          withoutEnlargement: true
        })
        .toBuffer();
      
      results.push({
        suffix: size.suffix,
        buffer: resized,
        width: size.width,
        height: size.height
      });
    }
    
    return results;
  }
}
```

### 🎨 Bildverbesserungs-Filter

```javascript
// Erweiterte Bildverbesserungs-Pipeline
const imageEnhancement = {
  // ✨ Automatische Bildverbesserung
  autoEnhance: async (buffer) => {
    return sharp(buffer)
      .normalize()              // Automatische Kontrast-/Helligkeits-Normalisierung
      .sharpen()               // Schärfung
      .gamma(1.2)              // Leichte Gamma-Korrektur
      .modulate({
        brightness: 1.05,       // 5% heller
        saturation: 1.1,        // 10% gesättigtere Farben
        hue: 0                  // Keine Farbton-Änderung
      })
      .toBuffer();
  },
  
  // 🔧 Selektive Bildkorrekturen
  colorCorrection: async (buffer, options = {}) => {
    const {
      brightness = 1.0,        // 0.5 - 2.0
      contrast = 1.0,          // 0.5 - 2.0
      saturation = 1.0,        // 0.0 - 2.0
      hue = 0,                // -180 bis +180 Grad
      gamma = 1.0,            // 0.1 - 3.0
      vibrance = 0            // -100 bis +100
    } = options;
    
    return sharp(buffer)
      .gamma(gamma)
      .modulate({
        brightness: brightness,
        saturation: saturation,
        hue: hue
      })
      .linear(contrast, -(128 * contrast) + 128) // Kontrast-Anpassung
      .toBuffer();
  },
  
  // 🎭 Spezialeffekte
  applyEffects: async (buffer, effect) => {
    const effects = {
      vintage: () => sharp(buffer)
        .modulate({ saturation: 0.7, brightness: 0.9 })
        .tint({ r: 255, g: 240, b: 200 })
        .gamma(1.3),
        
      bw: () => sharp(buffer)
        .grayscale()
        .modulate({ brightness: 1.1, contrast: 1.2 }),
        
      sepia: () => sharp(buffer)
        .modulate({ saturation: 0.3 })
        .tint({ r: 255, g: 220, b: 170 }),
        
      dramatic: () => sharp(buffer)
        .modulate({ saturation: 1.3, brightness: 0.95 })
        .sharpen(2, 1, 2)
        .gamma(0.9)
    };
    
    return effects[effect] ? effects[effect]().toBuffer() : buffer;
  }
}
```

---

## 📈 Performance-Optimierungen

### ⚡ Sharp Configuration Tuning

```javascript
// Sharp-Performance-Konfiguration
const optimizeSharpPerformance = () => {
  // 💾 Memory-Management
  sharp.cache({
    memory: 50,              // 50MB Cache für verarbeitete Bilder
    files: 20,               // Maximale Anzahl gecachter Dateien
    items: 100               // Maximale Cache-Einträge
  });
  
  // 🔧 Thread-Management  
  sharp.concurrency(1);      // Single-threaded für Stabilität
  
  // 🚀 SIMD-Optimierungen (wenn verfügbar)
  if (sharp.format.webp.input.buffer) {
    sharp.simd(true);        // Aktiviere SIMD-Beschleunigung
  }
  
  // 📊 Queue-Konfiguration
  sharp.queue.on('change', (queueLength) => {
    console.log(`Sharp Queue Length: ${queueLength}`);
    if (queueLength > 10) {
      console.warn('⚠️ Sharp Queue überlastet');
    }
  });
};

// Beim App-Start aufrufen
optimizeSharpPerformance();
```

### 📊 Memory-Efficient Processing

```javascript
// Speichereffiziente Bildverarbeitung für große Dateien
const efficientProcessing = {
  // 🌊 Streaming-Verarbeitung für große Dateien
  streamProcess: async (inputPath, outputPath, operations) => {
    const transformer = sharp()
      .jpeg({ quality: 80, progressive: true })
      .on('info', (info) => {
        console.log(`📊 Processing: ${info.width}x${info.height}, ${info.format}`);
      })
      .on('warning', (warning) => {
        console.warn(`⚠️ Sharp Warning: ${warning}`);
      });
    
    // Wende Operationen an
    operations.forEach(op => transformer[op.method](...op.args));
    
    // Stream-Pipeline
    return pipeline(
      fs.createReadStream(inputPath),
      transformer,
      fs.createWriteStream(outputPath)
    );
  },
  
  // 📏 Progressive Loading für sehr große Bilder
  progressiveLoad: async (buffer, maxMemory = 100 * 1024 * 1024) => {
    const metadata = await sharp(buffer).metadata();
    const estimatedMemory = metadata.width * metadata.height * metadata.channels * 4;
    
    if (estimatedMemory > maxMemory) {
      // Lade in kleineren Tiles für Speicher-Effizienz
      const tileSize = Math.floor(Math.sqrt(maxMemory / (metadata.channels * 4)));
      return processTiled(buffer, tileSize);
    }
    
    return sharp(buffer);
  },
  
  // 🔄 Batch-Optimierung mit Speicher-Kontrolle
  batchOptimized: async (files, options) => {
    const results = [];
    const maxConcurrent = 3; // Maximale gleichzeitige Verarbeitungen
    
    for (let i = 0; i < files.length; i += maxConcurrent) {
      const batch = files.slice(i, i + maxConcurrent);
      const batchResults = await Promise.all(
        batch.map(file => processWithMemoryLimit(file, options))
      );
      results.push(...batchResults);
      
      // Kurze Pause zwischen Batches für Garbage Collection
      await new Promise(resolve => setTimeout(resolve, 100));
      
      // Explizite Garbage Collection anfordern
      if (global.gc) global.gc();
    }
    
    return results;
  }
}
```

---

## 🔍 Qualitätskontrolle & Validierung

### 📊 Image Quality Assessment

```javascript
// Bildqualitäts-Bewertung und -Validierung
const qualityAssessment = {
  // 📈 PSNR (Peak Signal-to-Noise Ratio) Berechnung
  calculatePSNR: async (originalBuffer, compressedBuffer) => {
    const original = sharp(originalBuffer).raw();
    const compressed = sharp(compressedBuffer).raw();
    
    const [origData, compData] = await Promise.all([
      original.toBuffer({ resolveWithObject: true }),
      compressed.toBuffer({ resolveWithObject: true })
    ]);
    
    // MSE berechnen
    let mse = 0;
    for (let i = 0; i < origData.data.length; i++) {
      const diff = origData.data[i] - compData.data[i];
      mse += diff * diff;
    }
    mse /= origData.data.length;
    
    // PSNR berechnen
    const psnr = 20 * Math.log10(255 / Math.sqrt(mse));
    return {
      psnr: psnr,
      quality: psnr > 40 ? 'excellent' : psnr > 30 ? 'good' : psnr > 20 ? 'fair' : 'poor'
    };
  },
  
  // 🎯 Optimale Qualitäts-Einstellung finden
  findOptimalQuality: async (buffer, targetSize, format = 'jpeg') => {
    let low = 1, high = 100;
    let bestQuality = 80;
    let bestSize = Infinity;
    
    while (low <= high) {
      const mid = Math.floor((low + high) / 2);
      const testBuffer = await sharp(buffer)[format]({ quality: mid }).toBuffer();
      
      if (testBuffer.length <= targetSize) {
        bestQuality = mid;
        bestSize = testBuffer.length;
        low = mid + 1;
      } else {
        high = mid - 1;
      }
    }
    
    return {
      quality: bestQuality,
      size: bestSize,
      compressionRatio: ((buffer.length - bestSize) / buffer.length * 100).toFixed(1)
    };
  },
  
  // 🔍 Bildinhalt-Analyse für Optimierungsvorschläge
  analyzeContent: async (buffer) => {
    const image = sharp(buffer);
    const metadata = await image.metadata();
    const stats = await image.stats();
    
    const analysis = {
      hasTransparency: metadata.hasAlpha,
      isPhotographic: stats.entropy > 6, // Hohe Entropie = fotografisch
      hasText: await detectText(image),
      colorComplexity: calculateColorComplexity(stats),
      edgeComplexity: await calculateEdgeComplexity(image)
    };
    
    // Optimierungsvorschläge basierend auf Inhalt
    const suggestions = [];
    
    if (analysis.isPhotographic) {
      suggestions.push({
        format: 'jpeg',
        reason: 'Fotografische Inhalte profitieren von JPEG-Komprimierung'
      });
    }
    
    if (!analysis.hasTransparency && !analysis.hasText) {
      suggestions.push({
        format: 'webp',
        reason: 'WebP bietet bessere Komprimierung für Bilder ohne Text'
      });
    }
    
    if (analysis.hasText || analysis.colorComplexity < 0.3) {
      suggestions.push({
        format: 'png',
        reason: 'PNG eignet sich besser für Grafiken mit Text oder wenigen Farben'
      });
    }
    
    return { analysis, suggestions };
  }
}
```

---

## 🔗 Integration mit Queue-System

### 🔄 Queue-Integration

```javascript
// Integration der Bildverarbeitung mit dem Queue-System
class ImageProcessingQueue extends SimpleQueue {
  async processJob(job) {
    console.log(`🖼️ Processing ${job.type} job ${job.id}`);
    
    switch (job.type) {
      case 'compress':
        return await this.processCompression(job.data);
      case 'batch_compress':
        return await this.processBatchCompression(job.data);
      case 'enhance':
        return await this.processEnhancement(job.data);
      case 'analyze':
        return await this.processAnalysis(job.data);
      default:
        throw new Error(`Unknown job type: ${job.type}`);
    }
  }
  
  async processCompression(data) {
    const startTime = Date.now();
    
    try {
      // Metadaten extrahieren
      const metadata = await sharp(data.buffer).metadata();
      
      // Qualitäts-Optimierung anwenden
      const result = await this.applyCompression(data.buffer, {
        quality: data.quality,
        format: data.format,
        originalname: data.originalname
      });
      
      // Performance-Metriken
      const processingTime = Date.now() - startTime;
      
      return {
        ...result,
        metadata: {
          original: metadata,
          processingTime: processingTime,
          throughput: (data.buffer.length / processingTime * 1000).toFixed(0) + ' bytes/sec'
        }
      };
    } catch (error) {
      console.error(`❌ Compression failed for ${data.originalname}:`, error);
      throw error;
    }
  }
}
```

---

## 🔗 Verwandte Dokumentation

### 📚 Direkte Fortsetzungen
- **[📊 Queue Management](queue-system.md)** - Queue-System verstehen
- **[⚡ Performance](performance.md)** - Performance-Optimierungen

### 🛠️ Technische Details
- **[🔌 API Referenz](../04-api-reference.md)** - API für Bildverarbeitung
- **[🧩 Core Components](../03-core-components.md)** - Systemarchitektur

### 🔧 Praktische Guides
- **[💾 Backend Services](../06-backend-services.md)** - Backend-Integration
- **[🔒 Security Features](security.md)** - Sicherheits-Aspekte

---

*Nächste Schritte: [📊 Queue-System verstehen](queue-system.md)*