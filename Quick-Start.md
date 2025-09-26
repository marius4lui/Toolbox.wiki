# ⚡ Toolbox Pro - Quick Start Guide

> **[🏠 Home](Home)** | **[📋 Übersicht](Project-Overview)** | **[🏗️ Architektur →](Architecture)**

Toolbox Pro in **5 Minuten** einsatzbereit! ⏱️

## 🎯 Voraussetzungen

| Komponente | Minimum | Empfohlen |
|------------|---------|-----------|
| **Windows** | 10 | 11 |
| **RAM** | 4 GB | 8 GB+ |
| **CPU** | Dual-Core | Quad-Core+ |
| **Speicher** | 500 MB | 1 GB+ |
| **Node.js** | 16.x | 18.x+ |

## 🚀 Installation (3 Wege)

### 📦 Option 1: Standalone EXE (Empfohlen)
```bash
# 1. Download von GitHub Releases
https://github.com/marius4lui/Compressor/releases/

# 2. EXE ausführen - Das war's! ✅
toolbox-pro-setup.exe
```

### 👨‍💻 Option 2: Development Setup
```bash
# 1. Repository clonen
git clone https://github.com/marius4lui/Compressor.git
cd Compressor

# 2. Dependencies installieren
npm install

# 3. Anwendung starten
npm start
```

### 🌐 Option 3: Web Version (Beta)
```bash
# 1. Web-Server starten
npm run web

# 2. Browser öffnen
http://localhost:3000
```

## ⚡ Erster Start

### 🖼️ Erstes Bild optimieren

1. **📂 Datei öffnen**
   - Drag & Drop in die Anwendung
   - Oder "Browse Files" Button

2. **⚙️ Einstellungen wählen**
   ```javascript
   // Beispiel-Konfiguration
   {
     format: 'jpeg',     // jpeg, png, webp
     quality: 80,        // 1-100
     resize: 'auto',     // auto, custom
     width: 1920,        // Optional
     height: 1080        // Optional
   }
   ```

3. **🚀 Optimierung starten**
   - "Optimize" Button klicken
   - Fortschritt in Echtzeit verfolgen
   - Ergebnis herunterladen

### 📊 Batch-Processing

```javascript
// Mehrere Dateien gleichzeitig
const files = [
  'image1.jpg',
  'image2.png',
  'image3.heic'
];

// Automatische Verarbeitung
files.forEach(file => {
  processImage(file, {
    quality: 85,
    format: 'webp'
  });
});
```

## 🎨 Interface-Übersicht

### 🖥️ Hauptbereiche

| Bereich | Funktion | Shortcuts |
|---------|----------|-----------|
| **Header** | Navigation & Settings | `Alt+S` |
| **Upload Zone** | Drag & Drop Bereich | `Ctrl+O` |
| **Preview** | Vorschau & Vergleich | `Space` |
| **Controls** | Qualität & Format | `Tab` |
| **Queue** | Batch-Verwaltung | `Ctrl+Q` |
| **Results** | Download & Export | `Ctrl+D` |

### ⌨️ Keyboard Shortcuts

```
🔤 Navigation
Ctrl+O     - Dateien öffnen
Ctrl+S     - Settings öffnen
Ctrl+Q     - Queue anzeigen
Escape     - Dialog schließen

🖼️ Bildverarbeitung  
Space      - Vorschau umschalten
Enter      - Optimierung starten
Ctrl+D     - Download starten
Ctrl+Z     - Letzte Aktion rückgängig

🎨 Interface
F11        - Vollbild
Ctrl++     - Zoom in
Ctrl+-     - Zoom out
Ctrl+0     - Zoom zurücksetzen
```

## 🛠️ Grundlegende Konfiguration

### ⚙️ Standardeinstellungen anpassen

```javascript
// %APPDATA%/toolbox-pro/config.json
{
  "defaults": {
    "quality": 80,
    "format": "jpeg",
    "preserveMetadata": false,
    "outputLocation": "./optimized/",
    "theme": "auto"
  },
  
  "advanced": {
    "maxConcurrentJobs": 4,
    "memoryLimit": "1GB",
    "tempDirectory": "./temp/",
    "logLevel": "info"
  }
}
```

### 🎨 Theme-Anpassungen

```css
/* Custom CSS für erweiterte Anpassungen */
:root {
  --primary-color: #667eea;
  --secondary-color: #764ba2;
  --accent-color: #f093fb;
  --background: #f8fafc;
  --surface: #ffffff;
}
```

## 🚨 Häufige Probleme & Lösungen

### ❌ Problem: App startet nicht
```bash
# Lösung 1: Dependencies neu installieren
npm ci

# Lösung 2: Node.js Version prüfen
node --version  # Sollte 16.x+ sein

# Lösung 3: Cache leeren
npm cache clean --force
```

### ❌ Problem: Bildverarbeitung langsam
```javascript
// Lösung: Memory-Limit erhöhen
{
  "advanced": {
    "memoryLimit": "2GB",
    "maxConcurrentJobs": 2  // Für schwächere CPUs
  }
}
```

### ❌ Problem: Unsupported Format
```javascript
// Unterstützte Formate prüfen
const supportedFormats = [
  'jpeg', 'jpg',
  'png',
  'webp',
  'heic', 'heif',
  'avif',
  'tiff'
];
```

## 📊 Performance-Tipps

### 🚀 Optimierung für bessere Performance

| Einstellung | Standard | Empfohlen für Performance |
|-------------|----------|---------------------------|
| **Quality** | 80 | 70-75 |
| **Concurrent Jobs** | 4 | CPU-Kerne ÷ 2 |
| **Memory Limit** | 1GB | RAM ÷ 4 |
| **Format** | JPEG | WebP |

### 📈 Batch-Processing optimieren

```javascript
// Für große Dateien (>10MB)
{
  quality: 70,
  progressive: true,
  optimizeScans: true
}

// Für viele kleine Dateien (<1MB)  
{
  quality: 85,
  maxConcurrentJobs: 8,
  memoryLimit: "2GB"
}
```

## 🎯 Nächste Schritte

### 📚 Verstehen Sie das System
- **[🧩 Core Components](Core-Components)** - Wie funktioniert es?
- **[🔌 API Referenz](API-Reference)** - Programmatischer Zugriff
- **[🖼️ Image Processing](Image-Processing)** - Features im Detail

### 🛠️ Entwicklung starten
- **[📁 Code Structure](Code-Structure)** - Codebase verstehen
- **[🏆 Contributing](Contributing)** - Zum Projekt beitragen
- **[💡 Best Practices](Best-Practices)** - Entwicklungsstandards

### 💡 Für Benutzer
- **[❓ FAQ](FAQ)** - Häufige Fragen beantwortet
- **[🐛 Debugging](Debugging)** - Probleme lösen

## 🎉 Erfolg! Was nun?

✅ **Toolbox Pro läuft** - Sie können jetzt Bilder optimieren!  
✅ **Interface verstanden** - Navigation und Grundfunktionen bekannt  
✅ **Erste Optimierung** - Erstes Bild erfolgreich verarbeitet  

### 🚀 Advanced Features entdecken
- **HEIC → JPEG Konvertierung**
- **Batch-Processing mit Queue**
- **QR-Code Generator**
- **Metadata-Preservation**
- **Custom Presets**

### 📞 Support bekommen
- 🐛 **Bugs**: [GitHub Issues](https://github.com/marius4lui/Compressor/issues)
- 💬 **Fragen**: [GitHub Discussions](https://github.com/marius4lui/Compressor/discussions)
- 📚 **Docs**: [Vollständige Dokumentation](Home)

---

**🎊 Willkommen bei Toolbox Pro!** Beginnen Sie jetzt mit der Bildoptimierung und entdecken Sie alle Features.

*Nächste Schritte: [🏗️ Architektur verstehen](Architecture)*