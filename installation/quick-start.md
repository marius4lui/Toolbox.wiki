# ⚡ Toolbox Pro - 5-Minuten Quick Start

> **[← 🚀 Setup Guide](setup-guide.md)** | **[📋 Hauptdokumentation](../README.md)**

## 🎯 Schnellstart-Übersicht

Bringen Sie Toolbox Pro in weniger als 5 Minuten zum Laufen - von der Installation bis zur ersten Bildkomprimierung.

```mermaid
gantt
    title Quick Start Timeline (5 Minuten)
    dateFormat  X
    axisFormat %s
    
    section Setup
    Prerequisites Check :0, 30s
    Clone & Install     :30s, 120s
    
    section Run
    Start Application   :150s, 60s
    First Compression   :210s, 90s
    
    section Verify
    Test Features       :300s, 90s
```

---

## ⏱️ Minute 1: Prerequisites

### 🔍 Quick System Check

```powershell
# ✅ Prüfen Sie diese 3 Dinge:
node --version    # Sollte v16+ sein
npm --version     # Oder pnpm --version  
git --version     # Für Repository-Klon
```

**Alles vorhanden?** ✅ Weiter zu Minute 2  
**Etwas fehlt?** 📥 [Node.js installieren](https://nodejs.org/) → LTS Version

---

## ⏱️ Minute 2-3: Installation

### 📦 Ein-Kommando-Installation

```powershell
# 🚀 Komplette Installation in einem Schritt
git clone https://github.com/marius4lui/Compressor.git toolbox-pro && cd toolbox-pro && npm install
```

**Alternative mit pnpm (schneller):**
```powershell
git clone https://github.com/marius4lui/Compressor.git toolbox-pro && cd toolbox-pro && pnpm install
```

### ✅ Installation bestätigen

```powershell
# 📊 Prüfen ob alle Dependencies installiert sind
ls node_modules | measure-object | select Count
# Sollte ~200+ Ordner anzeigen
```

---

## ⏱️ Minute 4: Erste Ausführung

### 🖥️ Desktop-App starten

```powershell
# 🚀 Electron-App starten (Empfohlen)
npm run dev:electron
```

**Was Sie sehen sollten:**
1. 🖥️ Electron-Fenster öffnet sich
2. 🌐 Web-Interface lädt
3. 🎨 Moderne UI mit Web 3.0 Design
4. ✅ "Toolbox Pro" im Titel

### 🌐 Alternative: Web-Version

```powershell
# 🌐 Wenn Desktop-App Probleme macht
npm run dev:standalone
# Dann Browser öffnen: http://localhost:3005
```

---

## ⏱️ Minute 5: Erste Bildkomprimierung

### 🖼️ Test-Bild vorbereiten

```powershell
# 📸 Test-Bild herunterladen (optional)
curl -o test-image.jpg "https://picsum.photos/2000/1500.jpg"
```

**Oder:** Verwenden Sie ein eigenes JPEG/PNG Bild (max. 50MB)

### 🎯 Komprimierung testen

1. **📤 Upload**: Klicken Sie auf "Dateien auswählen" oder ziehen Sie Ihr Bild per Drag & Drop
2. **⚙️ Einstellungen**: 
   - Qualität: `80%` (Standard)
   - Format: `WebP` (für beste Komprimierung)
3. **🚀 Start**: Klicken Sie "Komprimierung starten"
4. **📊 Fortschritt**: Beobachten Sie die Fortschrittsanzeige
5. **📥 Download**: Laden Sie das komprimierte Bild herunter

### ✅ Erfolg bestätigen

**Sie haben erfolgreich:**
- ✅ Toolbox Pro installiert
- ✅ Die Anwendung gestartet  
- ✅ Ein Bild komprimiert
- ✅ Das Ergebnis heruntergeladen

---

## 🚀 Erweiterte Features (Bonus)

### 📦 Batch-Verarbeitung testen

```javascript
// In der Browser-Konsole (F12):
console.log('🎯 Batch-Upload verfügbar:', document.querySelector('[multiple]'));
```

1. **Multi-Select**: Wählen Sie mehrere Bilder aus (Strg+Klick)
2. **Batch-Start**: Alle werden gleichzeitig verarbeitet
3. **ZIP-Download**: Laden Sie alle als ZIP-Archiv herunter

### 🔧 API direkt testen

```powershell
# 📊 Server-Status prüfen
curl http://localhost:3000/queue-stats

# 💻 System-Info abrufen  
curl http://localhost:3000/system-info
```

---

## 🐛 Schnelle Problemlösung

### ❌ App startet nicht?

```powershell
# 🔧 Häufigste Lösung:
pnpm install --force
npm run dev:electron
```

### ❌ Port-Konflikt?

```powershell
# 🔍 Port prüfen und freimachen
netstat -ano | findstr :3000
# Prozess mit PID beenden oder anderen Port verwenden
```

### ❌ Sharp-Fehler?

```powershell
# 🔧 Sharp neu installieren
npm uninstall sharp
npm install sharp --platform=win32 --arch=x64
```

### ❌ Electron-Probleme?

```powershell
# 🔄 Electron neu aufbauen
npm run postinstall
# oder
npx electron-rebuild
```

---

## 🎯 Nächste Schritte

### 📚 Verstehen Sie das System

- **[🧩 Core Components](../03-core-components.md)** - Wie funktioniert es?
- **[🔌 API Referenz](../04-api-reference.md)** - Programmatischer Zugriff
- **[🎨 Frontend Guide](../05-frontend-guide.md)** - UI anpassen

### 🛠️ Entwicklung starten

- **[📝 Code Guidelines](../development/coding-standards.md)** - Coding-Standards
- **[🔄 Development Workflow](../development/workflow.md)** - Arbeitsablauf
- **[🧪 Testing Guide](../testing/testing-guide.md)** - Tests schreiben

### 🚀 Production-Ready machen

- **[📦 Build Guide](../deployment/build-guide.md)** - EXE/Installer erstellen
- **[🔒 Security Setup](../admin/security-setup.md)** - Sicherheit konfigurieren
- **[📊 Monitoring](../admin/monitoring.md)** - Performance überwachen

---

## ⭐ Pro-Tipps

### 🚀 Performance-Boost

```powershell
# 💾 Mehr RAM für Node.js
$env:NODE_OPTIONS="--max-old-space-size=4096"

# ⚡ Entwicklungsserver mit Auto-Reload
npm install -g nodemon
nodemon server-standalone.js
```

### 🎨 UI-Anpassungen

```css
/* Browser-Konsole: Schnelle Theme-Änderung */
document.documentElement.setAttribute('data-theme', 'dark');
```

### 🔧 Debugging aktivieren

```powershell
# 📝 Detaillierte Logs
$env:DEBUG="toolbox-pro:*"
npm run dev:electron
```

---

## ✅ Quick Start Checklist

- [ ] ✅ **System-Check** - Node.js v16+ installiert
- [ ] 📦 **Installation** - Repository geklont und Dependencies installiert  
- [ ] 🚀 **Start** - App erfolgreich gestartet
- [ ] 🖼️ **Test** - Erstes Bild komprimiert
- [ ] 📥 **Download** - Ergebnis heruntergeladen
- [ ] 🔍 **Verifikation** - Dateigrößenreduktion bestätigt

**🎉 Herzlichen Glückwunsch!** Sie haben Toolbox Pro erfolgreich in Betrieb genommen.

---

## 📞 Support & Community

### 🆘 Hilfe benötigt?

- **📖 Dokumentation**: [Vollständige Docs](../README.md)
- **🐛 Issues**: [GitHub Issues](https://github.com/marius4lui/Compressor/issues)
- **💬 Diskussionen**: [GitHub Discussions](https://github.com/marius4lui/Compressor/discussions)

### 🤝 Community beitreten

- **⭐ Star** das Repository wenn es hilft
- **🍴 Fork** für eigene Anpassungen
- **📝 Beitragen** via Pull Requests
- **📣 Teilen** mit anderen Entwicklern

---

*Fertig mit Quick Start? [🧩 Verstehen Sie die Core Components](../03-core-components.md)*