# ❓ Toolbox Pro - FAQ

> **[🏠 Home](Home)** | **[🏆 Contributing](Contributing)**

## 🎯 Schnelle Antworten auf häufige Fragen

Diese FAQ-Sammlung basiert auf realen Benutzerfragen und Entwicklererfahrungen mit Toolbox Pro.

---

## 🔍 Allgemeine Fragen

### ❓ Was ist Toolbox Pro genau?

**Antwort:** Toolbox Pro ist eine professionelle Desktop-Anwendung für Bildkomprimierung und -optimierung. Sie kombiniert:
- **Elec### 💡 Support & Community
- **🐛 Issues**: [GitHub Issues](https://github.com/marius4lui/Toolbox/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/marius4lui/Toolbox/discussions)
- **📧 Direkt**: Über GitHub Profile kontaktieren

---

*Frage nicht beantwortet? [💬 Stellen Sie sie in den GitHub Discussions](https://github.com/marius4lui/Toolbox/discussions)*ür die Desktop-Integration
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
```bash
# Download Standalone EXE von GitHub Releases
https://github.com/marius4lui/Toolbox/releases/
# Einfach ausführen - fertig!
```

**2. Für Entwickler (Node.js erforderlich):**
```bash
git clone https://github.com/marius4lui/Toolbox.git
cd Toolbox
npm install
npm start
```

### ❓ Warum startet die App nicht?

**Häufige Lösungen:**

1. **Node.js Version prüfen:**
```bash
node --version
# Sollte 16.0+ sein
```

2. **Dependencies neu installieren:**
```bash
rm -rf node_modules package-lock.json
npm install
```

3. **Windows Defender ausschließen:**
- Toolbox Pro-Ordner zu Windows Defender-Ausnahmen hinzufügen

4. **Ports freigeben:**
```bash
# Port 3000 muss verfügbar sein
netstat -an | findstr 3000
```

### ❓ Kann ich Toolbox Pro portabel nutzen?

**Antwort:** Ja! Die EXE-Version ist **vollständig portabel**:
- ✅ Keine Installation erforderlich
- ✅ Läuft von USB-Stick
- ✅ Keine Registry-Einträge
- ✅ Alle Einstellungen in einem Ordner

---

## 💻 Entwicklung & Anpassung

### ❓ Wie kann ich Toolbox Pro erweitern?

**Plugin-System (geplant):**
```javascript
// plugins/custom-filter.js
module.exports = {
  name: 'Custom Filter',
  process: async (buffer, options) => {
    // Ihre eigene Bildverarbeitung
    return processedBuffer;
  }
};
```

**API-Erweiterungen:**
```javascript
// Neue Endpunkte hinzufügen
app.post('/api/custom-process', async (req, res) => {
  // Ihre eigene Logik
});
```

### ❓ Wie kann ich das Design anpassen?

**CSS-Anpassungen:**
```css
/* public/custom.css */
:root {
  --primary-color: #your-color;
  --background: #your-background;
}

/* Ihre eigenen Styles */
.custom-element {
  /* Anpassungen */
}
```

**Theme-System nutzen:**
```javascript
// Themes in localStorage
localStorage.setItem('toolbox-theme', JSON.stringify({
  primaryColor: '#667eea',
  accentColor: '#f093fb',
  darkMode: true
}));
```

### ❓ Wie kann ich zur Entwicklung beitragen?

**Beitragsmöglichkeiten:**
1. **Issues melden** - Bugs oder Feature-Requests
2. **Code beitragen** - Pull Requests willkommen
3. **Dokumentation** - Fehler korrigieren oder erweitern
4. **Testing** - Beta-Versionen testen
5. **Übersetzungen** - UI in andere Sprachen

**Workflow:**
```bash
# 1. Fork & Clone
git clone https://github.com/YOUR-USERNAME/Toolbox.git

# 2. Branch erstellen
git checkout -b feature/your-feature

# 3. Entwickeln & Testen
npm run dev
npm test

# 4. Pull Request erstellen
git push origin feature/your-feature
```

---

## 🚀 Performance & Optimization

### ❓ Warum ist die Bildverarbeitung langsam?

**Performance-Optimierungen:**

1. **Concurrent Jobs reduzieren:**
```javascript
// config.json
{
  "maxConcurrentJobs": 2  // Standard: 4
}
```

2. **Memory Limit anpassen:**
```javascript
{
  "memoryLimit": "2GB"  // Standard: 1GB
}
```

3. **Quality-Settings optimieren:**
```javascript
// Für Speed
{ quality: 70, progressive: false }

// Für Quality
{ quality: 90, progressive: true }
```

### ❓ Wie kann ich große Dateien (>50MB) verarbeiten?

**Für sehr große Dateien:**

1. **Streaming aktivieren:**
```javascript
{
  "useStreaming": true,
  "chunkSize": "10MB"
}
```

2. **Memory-Optimierung:**
```javascript
{
  "maxConcurrentJobs": 1,
  "memoryLimit": "4GB",
  "gcEnabled": true
}
```

3. **Format-Optimierung:**
```javascript
// TIFF → JPEG für große Dateien
{ format: 'jpeg', quality: 80, progressive: true }
```

### ❓ Welche Einstellungen sind optimal für Batch-Processing?

**Für viele kleine Dateien (<5MB):**
```javascript
{
  "maxConcurrentJobs": 8,
  "quality": 80,
  "format": "webp",
  "progressive": false
}
```

**Für wenige große Dateien (>20MB):**
```javascript
{
  "maxConcurrentJobs": 2,
  "quality": 75,
  "progressive": true,
  "useStreaming": true
}
```

---

## 🐛 Troubleshooting

### ❌ Fehler: "Sharp initialization failed"

**Lösungen:**
```bash
# 1. Sharp neu installieren
npm uninstall sharp
npm install sharp

# 2. Native Dependencies rebuilden
npm rebuild

# 3. Electron rebuild
npm install --save-dev electron-rebuild
npx electron-rebuild
```

### ❌ Fehler: "Port 3000 already in use"

**Port ändern:**
```javascript
// main.js
const PORT = process.env.PORT || 3001;
```

**Anderen Port finden:**
```bash
# Verfügbare Ports prüfen
netstat -an | findstr LISTENING
```

### ❌ Bilder werden nicht angezeigt

**Debugging-Schritte:**

1. **Browser-Console prüfen** (F12)
2. **Dateiformat validieren:**
```javascript
// Unterstützte Formate
const supported = ['jpg', 'jpeg', 'png', 'webp', 'gif', 'bmp', 'tiff'];
```

3. **Dateigröße prüfen:**
```javascript
// Max 100MB
if (file.size > 100 * 1024 * 1024) {
  console.error('File too large');
}
```

### ❌ UI reagiert nicht / friert ein

**Lösungsansätze:**

1. **DevTools öffnen:** `Ctrl+Shift+I`
2. **Performance-Tab prüfen**
3. **Memory-Usage überwachen**
4. **Background-Jobs checken:**
```javascript
// Queue-Status prüfen
fetch('/queue-stats')
  .then(r => r.json())
  .then(stats => console.log(stats));
```

---

## 🔧 Konfiguration & Settings

### ❓ Wo werden die Einstellungen gespeichert?

**Speicherorte:**
```
Windows: %APPDATA%/toolbox-pro/
  ├── config.json      (Hauptkonfiguration)  
  ├── presets.json     (Benutzer-Presets)
  ├── cache/           (Temporäre Dateien)
  └── logs/            (Debug-Logs)
```

### ❓ Kann ich eigene Presets erstellen?

**Custom Presets definieren:**
```javascript
// presets.json
{
  "myWebPreset": {
    "name": "Mein Web-Preset",
    "format": "webp",
    "quality": 85,
    "resize": { "maxWidth": 1920 },
    "description": "Optimiert für meine Website"
  },
  
  "socialMedia": {
    "name": "Social Media",
    "format": "jpeg", 
    "quality": 90,
    "resize": { "width": 1080, "height": 1080, "fit": "cover" }
  }
}
```

### ❓ Wie kann ich Debug-Informationen aktivieren?

**Debug-Modus einschalten:**
```javascript
// config.json
{
  "debug": true,
  "logLevel": "verbose",
  "devTools": true
}
```

**Logs anzeigen:**
```bash
# Windows
type %APPDATA%\toolbox-pro\logs\main.log

# PowerShell  
Get-Content $env:APPDATA\toolbox-pro\logs\main.log -Tail 50
```

---

## 🔗 Verwandte Dokumentation

### 📚 Weiterführende Hilfe
- **[⚡ Quick Start](Quick-Start)** - Schneller Einstieg
- **[🖼️ Image Processing](Image-Processing)** - Bildverarbeitung verstehen
- **[🏆 Contributing](Contributing)** - Zum Projekt beitragen

### 🛠️ Technische Details  
- **[🧩 Core Components](Core-Components)** - Systemarchitektur
- **[🔌 API Reference](API-Reference)** - Programmatische Nutzung
- **[📁 Code Structure](Code-Structure)** - Codebase verstehen

### 💡 Support & Community
- 🐛 **Issues**: [GitHub Issues](https://github.com/marius4lui/Compressor/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/marius4lui/Compressor/discussions)
- 📧 **Direkt**: Über GitHub Profile kontaktieren

---

*Frage nicht beantwortet? [💬 Stellen Sie sie in den GitHub Discussions](https://github.com/marius4lui/Compressor/discussions)*