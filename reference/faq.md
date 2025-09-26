# ❓ Toolbox Pro - Häufig gestellte Fragen (FAQ)

> **[← 📋 Hauptdokumentation](../README.md)** | **[🏆 Contributing](contributing.md)**

## 🎯 Schnelle Antworten auf häufige Fragen

Diese FAQ-Sammlung basiert auf realen Benutzerfragen und Entwicklererfahrungen mit Toolbox Pro.

```mermaid
graph LR
    A[🔍 Allgemeine Fragen] --> B[🛠️ Installation & Setup]
    B --> C[💻 Entwicklung]
    C --> D[🚀 Deployment]
    D --> E[🐛 Troubleshooting]
    E --> F[⚡ Performance]
```

---

## 🔍 Allgemeine Fragen

### ❓ Was ist Toolbox Pro genau?

**Antwort:** Toolbox Pro ist eine professionelle Desktop-Anwendung für Bildkomprimierung und -optimierung. Sie kombiniert:
- **Electron** für die Desktop-Integration
- **Express.js** für das Backend
- **Sharp** für hochperformante Bildverarbeitung
- **Modern Web 3.0 UI** für eine intuitive Benutzeroberfläche

### ❓ Welche Bildformate werden unterstützt?

**Input-Formate (Lesen):**
```
✅ JPEG/JPG    - Standard-Fotoformat
✅ PNG         - Grafiken mit Transparenz
✅ WebP        - Modernes Google-Format
✅ GIF         - Animierte Grafiken
✅ BMP         - Windows Bitmap
✅ TIFF/TIF    - Professionelle Fotografie
✅ HEIC/HEIF   - Apple-Fotoformat
✅ AVIF        - Neuestes AV1-Format
```

**Output-Formate (Schreiben):**
```
📤 JPEG        - Beste Komprimierung für Fotos
📤 PNG         - Verlustfrei mit Transparenz
📤 WebP        - Optimal für Web-Anwendungen
📤 AVIF        - Experimentell, beste Qualität
```

### ❓ Ist Toolbox Pro kostenlos?

**Antwort:** Ja! Toolbox Pro ist **Open Source** unter der MIT-Lizenz:
- ✅ **Kostenlose Nutzung** für private und kommerzielle Zwecke
- ✅ **Quelcode verfügbar** auf GitHub
- ✅ **Keine Datenübertragung** - alles läuft lokal
- ✅ **Keine Registrierung** oder Account erforderlich

### ❓ Wie unterscheidet sich Toolbox Pro von Online-Tools?

| Feature | Toolbox Pro | Online-Tools |
|---------|-------------|--------------|
| **Privacy** | ✅ 100% lokal | ❌ Server-Upload |
| **Speed** | ✅ Native Performance | ❌ Upload/Download Zeit |
| **File Size** | ✅ Bis 50MB+ | ❌ Meist <10MB |
| **Batch Processing** | ✅ Unbegrenzt | ❌ Begrenzte Anzahl |
| **Offline** | ✅ Komplett offline | ❌ Internet erforderlich |
| **Quality** | ✅ Professionell | ❌ Oft reduziert |

---

## 🛠️ Installation & Setup

### ❓ Welche System-Anforderungen gibt es?

**Minimale Anforderungen:**
```
OS: Windows 10 (1903+)
RAM: 4 GB
Storage: 2 GB frei
CPU: Dual-Core 2.0 GHz
Node.js: 16.0+
```

**Empfohlen für beste Performance:**
```
OS: Windows 11
RAM: 8 GB+
Storage: 5 GB+ SSD
CPU: Quad-Core 3.0 GHz+
Node.js: 18.17+ (LTS)
```

### ❓ Kann ich Toolbox Pro ohne Node.js installieren?

**Antwort:** Ja! Es gibt zwei Installationsmöglichkeiten:

**1. Für Endbenutzer (Kein Node.js erforderlich):**
```
📦 Fertige EXE-Datei herunterladen
🚀 Einfach starten - alles ist integriert
💻 ~80MB Download
```

**2. Für Entwickler (Node.js erforderlich):**
```
📥 Repository klonen
📦 Dependencies installieren
🛠️ Anpassungen möglich
```

### ❓ Warum startet die Anwendung nicht?

**Häufigste Ursachen und Lösungen:**

```powershell
# 1. Port-Konflikt prüfen
netstat -ano | findstr :3000
# Lösung: Anderen Port verwenden oder Prozess beenden

# 2. Sharp-Module neu installieren
pnpm remove sharp
pnpm install sharp

# 3. Electron neu aufbauen
pnpm exec electron-rebuild

# 4. Cache leeren
pnpm cache clean
rm -rf node_modules
pnpm install
```

### ❓ Funktioniert Toolbox Pro auf Mac/Linux?

**Aktueller Status:**
- ✅ **Windows**: Vollständig unterstützt und getestet
- 🟡 **Mac**: Technisch möglich, nicht offiziell unterstützt
- 🟡 **Linux**: Technisch möglich, nicht offiziell unterstützt

**Für Mac/Linux-Entwickler:**
```bash
# Sollte funktionieren (experimentell)
git clone https://github.com/marius4lui/Compressor.git
cd Compressor
npm install
npm run dev:electron
```

---

## 💻 Entwicklung

### ❓ Wie kann ich Toolbox Pro erweitern?

**Antwort:** Toolbox Pro ist modular aufgebaut und leicht erweiterbar:

```javascript
// 1. Neue Bildformate hinzufügen
const newFormat = {
  input: ['tga', 'psd'],  // Neue Input-Formate
  processing: (buffer) => {
    // Custom Sharp-Pipeline
    return sharp(buffer).custom().toBuffer();
  }
};

// 2. Neue API-Endpunkte
app.post('/custom-operation', (req, res) => {
  // Eigene Bildverarbeitungs-Logik
});

// 3. UI-Erweiterungen
const newTool = {
  name: 'Custom Tool',
  icon: 'fas fa-magic',
  handler: customProcessingFunction
};
```

### ❓ Kann ich eigene Bildfilter hinzufügen?

**Ja!** Beispiel für einen benutzerdefinierten Filter:

```javascript
// In main.js oder server-standalone.js
const customFilters = {
  vintage: (buffer) => {
    return sharp(buffer)
      .modulate({ saturation: 0.7, brightness: 0.9 })
      .tint({ r: 255, g: 240, b: 200 })
      .gamma(1.3)
      .toBuffer();
  },
  
  dramatic: (buffer) => {
    return sharp(buffer)
      .modulate({ saturation: 1.3, brightness: 0.95 })
      .sharpen(2, 1, 2)
      .gamma(0.9)
      .toBuffer();
  }
};

// API-Endpunkt für Filter
app.post('/apply-filter', upload.single('image'), async (req, res) => {
  const filter = req.body.filter;
  if (customFilters[filter]) {
    const result = await customFilters[filter](req.file.buffer);
    res.send(result);
  }
});
```

### ❓ Wie kann ich das UI anpassen?

**CSS-Variablen verwenden:**
```css
/* In public/index.html - <style> Bereich */
:root {
  /* Eigene Farben definieren */
  --my-primary-color: #your-color;
  --my-accent-color: #your-accent;
  
  /* Bestehende Variablen überschreiben */
  --accent-primary: var(--my-primary-color);
}

/* Eigene Komponenten stylen */
.my-custom-tool {
  background: var(--bg-glass);
  backdrop-filter: blur(20px);
  border-radius: 20px;
  padding: 2rem;
}
```

### ❓ Wie füge ich neue Dependencies hinzu?

```bash
# Neue Abhängigkeit installieren
pnpm add neue-library

# Für Development-Dependencies
pnpm add -D development-tool

# Nach Installation in Code verwenden
const newLib = require('neue-library');
```

---

## 🚀 Deployment & Distribution

### ❓ Wie erstelle ich eine EXE-Datei?

**Zwei Methoden verfügbar:**

```bash
# Methode 1: PKG (Standalone EXE)
pnpm run build
# Erstellt: dist/compressor.exe (~80MB)

# Methode 2: Electron Builder (Installer)
pnpm run build:electron:win
# Erstellt: dist-electron/Toolbox Pro Setup.exe (~150MB)
```

**Unterschiede:**
- **PKG**: Portable EXE, kein Installer erforderlich
- **Electron Builder**: Professioneller Installer mit Auto-Update

### ❓ Kann ich eine Web-Version deployen?

**Ja!** Für Web-Deployment:

```bash
# Standalone-Server starten
node server-standalone.js

# Oder als Service
pm2 start server-standalone.js --name toolbox-pro

# Nginx-Proxy-Konfiguration
server {
    listen 80;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://localhost:3005;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### ❓ Wie kann ich Auto-Updates implementieren?

**Electron Auto-Update mit electron-updater:**

```bash
# Dependency installieren
pnpm add electron-updater

# In main.js hinzufügen
const { autoUpdater } = require('electron-updater');

app.whenReady().then(() => {
  autoUpdater.checkForUpdatesAndNotify();
});
```

---

## 🐛 Troubleshooting

### ❓ "Sharp installation failed" - Was tun?

**Häufigste Lösung:**
```bash
# Sharp für spezifische Plattform neu installieren
pnpm remove sharp
pnpm install sharp --platform=win32 --arch=x64

# Bei weiterhin Problemen
pnpm install --force
```

**Alternative für Entwickler:**
```bash
# Visual Studio Build Tools installieren
# Download: https://visualstudio.microsoft.com/visual-cpp-build-tools/

# Dann Sharp neu kompilieren
pnpm rebuild sharp
```

### ❓ Hoher Speicherverbrauch - Normal?

**Antwort:** Ja, das ist bei Bildverarbeitung normal:

```
Typischer Speicherverbrauch:
- Baseline: ~50MB
- Pro Bild (1MB): +20-50MB während Verarbeitung
- Batch (20 Bilder): ~300MB Peak
- Nach Verarbeitung: Automatische Bereinigung
```

**Optimierungen:**
```javascript
// Memory-Limits setzen
process.env.NODE_OPTIONS = '--max-old-space-size=4096';

// Sharp-Cache begrenzen
sharp.cache({ memory: 50 }); // 50MB Cache-Limit
```

### ❓ Langsame Performance bei großen Bildern?

**Performance-Tipps:**

```javascript
// 1. Kleinere Batch-Größen
const BATCH_SIZE = 5; // Statt 20

// 2. Bildgröße vor Verarbeitung reduzieren
const preResize = await sharp(buffer)
  .resize(2000, 2000, { 
    fit: 'inside',
    withoutEnlargement: true 
  })
  .toBuffer();

// 3. Single-threaded Queue verwenden (bereits implementiert)
sharp.concurrency(1);

// 4. Progressive JPEG für bessere wahrgenommene Performance
.jpeg({ progressive: true })
```

### ❓ "Port already in use" Fehler?

**Lösungen:**
```bash
# 1. Port-Konflikte finden
netstat -ano | findstr :3000

# 2. Prozess beenden (Windows)
taskkill /PID <PID> /F

# 3. Anderen Port verwenden
$env:PORT=3001; npm run dev:electron

# 4. Automatische Port-Erkennung (bereits implementiert)
# App findet automatisch freien Port
```

---

## ⚡ Performance & Optimierung

### ❓ Welche Dateigröße kann verarbeitet werden?

**Standard-Limits:**
```
Single File: 50MB (konfigurierbar)
Batch Total: ~200MB
Memory Peak: ~300MB für große Batches
```

**Für größere Dateien:**
```javascript
// In main.js - Multer-Konfiguration anpassen
const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 100 * 1024 * 1024 // 100MB
  }
});

// Node.js Memory erhöhen
process.env.NODE_OPTIONS = '--max-old-space-size=8192';
```

### ❓ Wie kann ich die Komprimierung optimieren?

**Qualitäts-Einstellungen:**
```javascript
const optimizationSettings = {
  photos: {
    format: 'jpeg',
    quality: 85,    // Gute Balance
    progressive: true
  },
  
  graphics: {
    format: 'png',
    quality: 90,    // Hohe Qualität für Grafiken
    compressionLevel: 9
  },
  
  web: {
    format: 'webp', // Beste Web-Komprimierung
    quality: 80,
    effort: 6
  }
}
```

### ❓ Wie viele Bilder kann ich gleichzeitig verarbeiten?

**Standard-Konfiguration:**
- **Queue-Verarbeitung**: Single-threaded (1 Bild gleichzeitig)
- **Batch-Upload**: Bis zu 20 Bilder
- **Memory-Management**: Automatische Bereinigung

**Für höheren Durchsatz:**
```javascript
// Multi-threading aktivieren (Vorsicht: höherer Speicherverbrauch)
sharp.concurrency(2); // 2 parallele Verarbeitungen
```

---

## 🔧 Erweiterte Konfiguration

### ❓ Kann ich eigene Qualitäts-Presets definieren?

**Ja!** Beispiel für benutzerdefinierte Presets:

```javascript
const customPresets = {
  'social-media': {
    format: 'jpeg',
    quality: 75,
    resize: { width: 1080, height: 1080, fit: 'cover' }
  },
  
  'web-optimized': {
    format: 'webp',
    quality: 80,
    resize: { width: 1920, withoutEnlargement: true }
  },
  
  'archive-quality': {
    format: 'png',
    quality: 95,
    preserveMetadata: true
  }
};

// UI-Integration
const presetSelector = document.getElementById('quality-preset');
presetSelector.addEventListener('change', (e) => {
  const preset = customPresets[e.target.value];
  applyPreset(preset);
});
```

### ❓ Wie kann ich EXIF-Daten bearbeiten?

**Mit exif-reader (bereits in Dependencies):**

```javascript
const ExifReader = require('exif-reader');

// EXIF-Daten lesen
const exifData = ExifReader(buffer);

// EXIF-Daten entfernen (Privacy)
const cleanedBuffer = await sharp(buffer)
  .withMetadata(false) // Entfernt alle Metadaten
  .toBuffer();

// Selektive EXIF-Behandlung
const preservedBuffer = await sharp(buffer)
  .withMetadata({
    orientation: true,  // Orientierung beibehalten
    icc: false,        // ICC-Profil entfernen
    exif: false        // EXIF entfernen
  })
  .toBuffer();
```

---

## 📞 Support & Community

### ❓ Wo kann ich Hilfe bekommen?

**Community-Support:**
- 💬 **GitHub Discussions**: [Discussions](https://github.com/marius4lui/Compressor/discussions)
- 🐛 **Bug Reports**: [Issues](https://github.com/marius4lui/Compressor/issues)
- 📖 **Dokumentation**: [Vollständige Docs](README.md)

**Professioneller Support:**
- 📧 **E-Mail**: toolbox-pro@example.com
- 💼 **Business**: Anpassungen und Enterprise-Features

### ❓ Wie kann ich zur Entwicklung beitragen?

**Contribution-Möglichkeiten:**
```
🐛 Bug Reports & Fixes
✨ Feature-Vorschläge & Implementierung
📚 Dokumentation verbessern
🌍 Übersetzungen hinzufügen
🧪 Tests schreiben
📊 Performance-Optimierungen
```

**Getting Started:**
1. Repository forken
2. Feature-Branch erstellen
3. Changes implementieren
4. Tests hinzufügen
5. Pull Request erstellen

### ❓ Gibt es eine Roadmap für zukünftige Features?

**Geplante Features (2024-2025):**
```
🎯 Kurzfristig (Q4 2024):
- Drag & Drop Verbesserungen
- Mehr Bildformate (PSD, AI)
- Batch-Export-Optionen
- Performance-Dashboard

🚀 Mittelfristig (Q1-Q2 2025):
- Plugin-System
- Cloud-Integration (optional)
- AI-basierte Optimierung
- Video-Format-Support

🌟 Langfristig (2025+):
- Mobile App
- Web-Service-API
- Enterprise-Features
- Machine Learning Integration
```

---

## 🏷️ Version & Updates

### ❓ Welche Version verwende ich?

**Version prüfen:**
```javascript
// In der Browser-Konsole (F12)
console.log('App Version:', document.title);

// Programmatisch via API
fetch('/system-info')
  .then(r => r.json())
  .then(info => console.log('Version:', info.appVersion));
```

### ❓ Wie aktualisiere ich Toolbox Pro?

**Für EXE-Version:**
1. Neue Version von GitHub herunterladen
2. Alte Version ersetzen
3. Einstellungen bleiben erhalten

**Für Entwickler-Version:**
```bash
git pull origin main
pnpm install  # Updates Dependencies
npm run dev:electron
```

---

## 💡 Tipps & Tricks

### ❓ Welche Keyboard-Shortcuts gibt es?

```
Ctrl+O      - Datei öffnen
Ctrl+Enter  - Komprimierung starten
Escape      - Formular zurücksetzen
F5          - Deaktiviert (verhindert Reload)
F12         - Developer Tools (Development only)
Ctrl+N      - Neue Sitzung
Ctrl+Q      - App beenden
```

### ❓ Wie erreiche ich die beste Bildqualität?

**Pro-Tipps:**
```javascript
const proSettings = {
  forPhotos: {
    format: 'jpeg',
    quality: 90,           // Hohe Qualität
    progressive: true,     // Progressive Loading
    mozjpeg: true,        // Besserer Encoder
    trellisQuantisation: true
  },
  
  forGraphics: {
    format: 'png',
    compressionLevel: 6,   // Balance zwischen Größe/Zeit
    adaptiveFiltering: true,
    palette: true         // Automatische Palette-Optimierung
  },
  
  forWeb: {
    format: 'webp',
    quality: 85,          // Beste Balance
    effort: 6,            // Maximaler Aufwand
    smartSubsample: true  // Intelligente Optimierung
  }
}
```

---

## 🔗 Verwandte Dokumentation

### 📚 Weiterführende Guides
- **[⚡ Quick Start](../installation/quick-start.md)** - 5-Minuten-Setup
- **[🚀 Setup Guide](../installation/setup-guide.md)** - Detaillierte Installation
- **[🧪 Testing Guide](../testing/testing-guide.md)** - Tests schreiben

### 🛠️ Technische Details
- **[🧩 Core Components](../03-core-components.md)** - Architektur verstehen
- **[🖼️ Image Processing](../features/image-processing.md)** - Bildverarbeitung
- **[⚡ Performance](../features/performance.md)** - Performance-Optimierung

### 🔧 Entwicklung
- **[💡 Best Practices](best-practices.md)** - Entwicklungs-Guidelines
- **[🏆 Contributing](contributing.md)** - Beitragen zum Projekt
- **[📋 Changelog](changelog.md)** - Versionshistorie

---

*Frage nicht beantwortet? [💬 Stellen Sie sie in den GitHub Discussions](https://github.com/marius4lui/Compressor/discussions)*