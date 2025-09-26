# 🚀 Toolbox Pro - Installation & Setup Guide

> **[← 📋 Hauptdokumentation](../README.md)** | **[⚡ Quick Start →](quick-start.md)**

## 🎯 Überblick

Dieser Guide führt Sie durch die komplette Installation und Einrichtung von Toolbox Pro für Entwicklung und Produktion.

```mermaid
graph LR
    A[📋 Prerequisites] --> B[📦 Installation]
    B --> C[🔧 Configuration]
    C --> D[🚀 Build & Run]
    D --> E[✅ Verification]
```

---

## 📋 System-Anforderungen

### 💻 Minimale Anforderungen

| Komponente | Anforderung | Empfohlen |
|------------|-------------|-----------|
| **OS** | Windows 10 (1903+) | Windows 11 |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 2 GB frei | 5 GB+ |
| **CPU** | Dual-Core 2.0 GHz | Quad-Core 3.0 GHz+ |
| **Node.js** | 16.0+ | 18.17+ (LTS) |

### 🔧 Software-Voraussetzungen

#### ✅ Erforderliche Software

```powershell
# 1. Node.js (LTS Version)
# Download von: https://nodejs.org/
node --version  # Sollte v16.0+ sein

# 2. Package Manager (Empfohlen: pnpm)
npm install -g pnpm
pnpm --version

# 3. Git (für Versionskontrolle)
git --version

# 4. Visual Studio Build Tools (für native Module)
# Download von: https://visualstudio.microsoft.com/visual-cpp-build-tools/
```

#### 🎯 Optionale Software

```powershell
# 1. VS Code (Empfohlener Editor)
# Download von: https://code.visualstudio.com/

# 2. Windows Terminal (Bessere CLI-Erfahrung)
# Download von Microsoft Store

# 3. Docker Desktop (für Container-Entwicklung)
# Download von: https://docker.com/
```

### 🌐 Netzwerk-Anforderungen

```
Ausgehende Verbindungen:
- NPM Registry: registry.npmjs.org (Port 443)
- GitHub: github.com (Port 443)
- CDN: cdnjs.cloudflare.com (Port 443)

Eingehende Verbindungen:
- Localhost: 127.0.0.1 (Port 3000-3010)
- Keine externen Ports erforderlich
```

---

## 📦 Installation

### 1️⃣ Repository klonen

```powershell
# 📥 Repository herunterladen
git clone https://github.com/marius4lui/Compressor.git
cd Compressor

# 🔍 Branch überprüfen
git branch -a
git checkout v2.0-toolbox-transformation  # Falls erforderlich
```

### 2️⃣ Dependencies installieren

```powershell
# 📦 Alle Abhängigkeiten installieren
pnpm install

# ✅ Installation verifizieren
pnpm list --depth=0
```

**Erwartete Hauptabhängigkeiten:**
```
├── archiver@^7.0.1
├── express@^4.18.2
├── electron@^38.1.2
├── sharp@^0.34.4
├── multer@^1.4.5-lts.1
└── ...weitere Dependencies
```

### 3️⃣ Build-Tools konfigurieren

```powershell
# 🔨 Electron Rebuild (falls erforderlich)
pnpm exec electron-rebuild

# 📦 PKG global installieren (für EXE-Builds)
pnpm install -g pkg

# ✅ Build-Tools testen
pkg --version
electron --version
```

---

## 🔧 Konfiguration

### ⚙️ Umgebungs-Konfiguration

#### 1. `.env` Datei erstellen (Optional)

```powershell
# 📄 .env Datei im Projektroot erstellen
@"
NODE_ENV=development
DEBUG=toolbox-pro:*
PORT=3000
MAX_FILE_SIZE=52428800
"@ | Out-File -FilePath .env -Encoding UTF8
```

#### 2. VS Code Workspace konfigurieren

```json
// .vscode/settings.json
{
  "typescript.preferences.includePackageJsonAutoImports": "on",
  "eslint.workingDirectories": ["./"],
  "files.associations": {
    "*.md": "markdown"
  },
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

#### 3. Git-Konfiguration

```powershell
# 🔧 Git-Hooks einrichten (falls verwendet)
git config core.autocrlf true
git config core.ignorecase false

# 📝 Git-Benutzer konfigurieren
git config user.name "Ihr Name"
git config user.email "ihre.email@example.com"
```

### 🛠️ Erweiterte Konfiguration

#### Electron-spezifische Einstellungen

```javascript
// main.js - Entwicklungs-spezifische Anpassungen
const isDevelopment = process.env.NODE_ENV === 'development';

const windowConfig = {
  width: isDevelopment ? 1600 : 1400,
  height: isDevelopment ? 1200 : 1000,
  webPreferences: {
    devTools: isDevelopment,
    nodeIntegration: false,
    contextIsolation: true
  }
};
```

#### Sharp-Konfiguration optimieren

```javascript
// Sharp für bessere Performance konfigurieren
const sharp = require('sharp');

// Cache-Einstellungen
sharp.cache({ memory: 50 }); // 50MB Cache
sharp.concurrency(1); // Single-threaded für Stabilität

// SIMD-Optimierungen (falls verfügbar)
sharp.simd(true);
```

---

## 🚀 Build & Run

### 🏃‍♂️ Development-Modus

```powershell
# 🖥️ Electron-App im Development-Modus starten
pnpm run dev:electron

# 🌐 Standalone-Server starten (Alternative)
pnpm run dev:standalone

# 📊 Mit Debugging-Ausgabe
$env:DEBUG="toolbox-pro:*"; pnpm run dev:electron
```

### 🏗️ Production-Builds

#### 1. Electron Desktop-App

```powershell
# 🖥️ Windows Installer erstellen
pnpm run build:electron:win

# 📂 Output-Verzeichnis
ls dist-electron/
# Erwartete Dateien:
# - Toolbox Pro Setup 2.0.0.exe
# - latest.yml (Auto-Update)
# - win-unpacked/ (Entpackte App)
```

#### 2. Standalone EXE

```powershell
# 📦 Portable EXE erstellen
pnpm run build

# 🔍 Build-Verifikation
ls dist/
# Erwartete Datei:
# - compressor.exe (~80MB)
```

#### 3. Web-Version

```powershell
# 🌐 Standalone-Server für Deployment
node server-standalone.js

# 🔗 Browser öffnen
start http://localhost:3005
```

---

## ✅ Installation verifizieren

### 🧪 Funktions-Tests

#### 1. Basic Functionality Test

```powershell
# 🚀 App starten
pnpm run dev:electron

# ✅ Zu testende Features:
# - Fenster öffnet sich
# - UI lädt korrekt
# - Datei-Upload funktioniert
# - Bildkomprimierung funktioniert
# - Download funktioniert
```

#### 2. API-Tests

```powershell
# 🌐 Server starten
pnpm run dev:standalone

# 📊 API-Endpunkte testen
curl http://localhost:3005/queue-stats
curl http://localhost:3005/system-info
```

#### 3. Build-Tests

```powershell
# 🏗️ Test-Build erstellen
pnpm run build

# 🔍 EXE testen
./dist/compressor.exe
```

### 🐛 Troubleshooting

#### Häufige Probleme und Lösungen

```powershell
# ❌ Problem: Sharp Installation fehlgeschlagen
# ✅ Lösung:
pnpm remove sharp
pnpm install sharp --platform=win32 --arch=x64

# ❌ Problem: Electron App startet nicht
# ✅ Lösung:
pnpm exec electron-rebuild
pnpm cache clean
pnpm install

# ❌ Problem: Port bereits belegt
# ✅ Lösung:
netstat -ano | findstr :3000
# Prozess beenden oder anderen Port verwenden

# ❌ Problem: PKG Build fehlschlägt
# ✅ Lösung:
pnpm install -g pkg@latest
pkg --version
```

#### Debugging-Kommandos

```powershell
# 🔍 Detaillierte Logs
$env:DEBUG="*"; pnpm run dev:electron

# 📊 Memory-Usage überwachen
$env:NODE_OPTIONS="--max-old-space-size=4096"

# 🔧 Electron-Debugging
pnpm run dev:electron --inspect=9229
```

---

## 🔧 Entwicklungsumgebung optimieren

### 📝 VS Code Extensions

```json
// Empfohlene Extensions
{
  "recommendations": [
    "ms-vscode.vscode-typescript-next",
    "esbenp.prettier-vscode", 
    "dbaeumer.vscode-eslint",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-json",
    "redhat.vscode-yaml",
    "ms-vscode.powershell"
  ]
}
```

### ⚡ Performance-Optimierungen

```powershell
# 🚀 NPM Cache optimieren
pnpm store prune

# 💾 Windows-Defender Ausnahmen hinzufügen
# Projektordner zu Defender-Ausnahmen hinzufügen
# node_modules/ Ordner ausschließen

# 🔧 Windows-Entwickler-Modus aktivieren
# Einstellungen > Update & Sicherheit > Für Entwickler > Entwicklermodus
```

### 🛠️ Custom Scripts

```json
// package.json - Zusätzliche Entwickler-Scripts
{
  "scripts": {
    "clean": "rimraf dist dist-electron node_modules/.cache",
    "fresh-install": "pnpm clean && pnpm install",
    "test:api": "curl http://localhost:3000/system-info",
    "analyze": "pnpm exec webpack-bundle-analyzer",
    "docs:serve": "pnpm exec http-server docs/",
    "typecheck": "tsc --noEmit"
  }
}
```

---

## 🔐 Sicherheit & Best Practices

### 🛡️ Entwicklungsumgebung sichern

```powershell
# 🔒 NPM Audit ausführen
pnpm audit

# 🛡️ Sicherheitsupdates installieren
pnpm audit fix

# 🔍 Dependencies auf Schwachstellen prüfen
pnpm exec npm-check-updates -u
```

### 📋 Checkliste vor Deployment

- [ ] ✅ Alle Tests bestehen
- [ ] 🔒 Sicherheits-Audit erfolgreich
- [ ] 📦 Builds erstellen ohne Fehler
- [ ] 🧪 Funktions-Tests erfolgreich
- [ ] 📊 Performance-Tests zufriedenstellend
- [ ] 📚 Dokumentation aktualisiert
- [ ] 🏷️ Version-Tag erstellt

---

## 🔗 Nächste Schritte

### 📚 Weitere Dokumentation

- **[⚡ Quick Start Guide](quick-start.md)** - 5-Minuten-Setup
- **[📦 Build & Deployment](../deployment/build-guide.md)** - Production-Builds
- **[🧪 Testing Guide](../testing/testing-guide.md)** - Test-Setup

### 🛠️ Entwicklung

- **[📝 Code Guidelines](../development/coding-standards.md)** - Coding-Standards
- **[🔄 Development Workflow](../development/workflow.md)** - Arbeitsablauf
- **[🐛 Debugging Guide](../debugging/debug-guide.md)** - Debugging-Tipps

### 🎯 Features verstehen

- **[🧩 Core Components](../03-core-components.md)** - Komponenten verstehen
- **[🔌 API Referenz](../04-api-reference.md)** - API verwenden
- **[🎨 Frontend Guide](../05-frontend-guide.md)** - UI entwickeln

---

*Installation abgeschlossen? [⚡ Quick Start für den schnellen Einstieg](quick-start.md)*