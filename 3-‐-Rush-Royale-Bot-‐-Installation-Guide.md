
**Version:** 3.1.0  
**Letztes Update:** 2025-01-18  
**Zielgruppe:** Endbenutzer & Entwickler

---

## 🚀 **SCHNELLINSTALLATION (5 MINUTEN)**

### **📋 Voraussetzungen**

- **Windows 10/11** (64-bit)
- **Python 3.11+** installiert
- **Android Emulator** (Bluestacks empfohlen) oder physisches Android-Gerät
- **Rush Royale** auf dem Gerät installiert
- **Internetverbindung** für Dependency-Downloads

### **⚡ Automatische Installation**

1. **Repository klonen:**
```powershell
git clone https://github.com/mleem97/Rush-Royale-Bot.git
cd Rush-Royale-Bot
```

2. **Automatisches Setup starten:**
```powershell
# Für Produktiv-Bot (normale Nutzung)
.\Launch GUI.bat

# Für Training-Modus (KI-Training)
.\Launch Training GUI.bat
```

3. **Automatische Konfiguration:**
   - Der Bot erkennt automatisch Ihr Android-Gerät
   - Lädt benötigte Dependencies herunter
   - Startet die grafische Benutzeroberfläche

**🎯 Das war's! Der Bot ist einsatzbereit.**

---

## 🔧 **DETAILLIERTE INSTALLATION**

### **Schritt 1: Python-Umgebung Setup**

#### **Python 3.11+ Installation prüfen:**
```powershell
python --version
# Sollte Python 3.11.0 oder höher anzeigen
```

#### **Virtuelle Umgebung erstellen (empfohlen):**
```powershell
python -m venv .venv313
.venv313\Scripts\activate
```

### **Schritt 2: Dependencies Installation**

#### **Automatische Dependency-Installation:**
```powershell
# Startet intelligenten Dependency-Checker
python dependency_checker.py

# Oder manuell für verschiedene Komponenten:
pip install -r requirements.txt              # Basis-Dependencies
pip install -r requirements-rl.txt           # RL-Training-Dependencies (optional)
```

#### **Dependency-Gruppen:**
- **Core:** Basis-Bot-Funktionalität
- **GUI:** Grafische Benutzeroberfläche  
- **RL:** Reinforcement Learning (optional)
- **Training:** Training-System (optional)
- **OCR:** Text-Erkennung für Security
- **Security:** Erweiterte Sicherheitsfeatures

### **Schritt 3: Android-Gerät Konfiguration**

#### **Bluestacks Setup (empfohlen):**

1. **Bluestacks installieren:**
   - Download von [bluestacks.com](https://www.bluestacks.com/)
   - Standard-Installation mit empfohlenen Einstellungen

2. **Bluestacks-Einstellungen optimieren:**
```
Einstellungen → Erweitert:
- Auflösung: 1600x900 (KRITISCH für Bilderkennung)
- DPI: 240 DPI
- CPU-Kerne: 4
- RAM: 4GB
- ADB aktivieren: EIN
```

3. **Rush Royale installieren:**
   - Google Play Store öffnen
   - Rush Royale suchen und installieren
   - Einmal starten für initiale Konfiguration

#### **Physisches Android-Gerät Setup:**

1. **Entwickleroptionen aktivieren:**
   - Einstellungen → Über das Telefon
   - Build-Nummer 7x antippen
   - Entwickleroptionen → USB-Debugging aktivieren

2. **ADB-Verbindung testen:**
```powershell
# Gerät sollte in der Liste erscheinen
python tools\device_manager.py --list
```

### **Schritt 4: Bot-Konfiguration**

#### **Basis-Konfiguration (config.ini):**
```ini
[bot]
version = 3.1.0
floor = 10
mana_level = 1,3,5
units = chemist, harlequin, bombardier, dryad, demon_hunter
dps_unit = demon_hunter
pve = True

[device]
device_id = emulator-5554
resolution = 1600x900
scrcpy_enabled = True

[security_v31]
enable_spending_firewall = True
ocr_keyword_detection = True
whitelist_mode = strict

[intelligence_v31]
contextual_game_state = True
hero_profile_manager = True
adaptive_decision_engine = True
```

#### **Hero-Profile konfigurieren:**
```json
// configs/heroes/gadget.json
{
    "hero_name": "Gadget",
    "ability_button_poi": "templates/heroes/gadget_ability.png",
    "trigger_conditions": [
        {
            "type": "monster_count",
            "threshold": 20,
            "path_section": "any"
        }
    ],
    "target_type": "area",
    "cooldown_seconds": 30,
    "priority": "high"
}
```

---

## 🛡️ **SICHERHEITS-SETUP**

### **Zero-Spending-Firewall aktivieren:**

1. **Sicherheitskonfiguration überprüfen:**
```json
// configs/security_config.json
{
  "spending_firewall": {
    "enabled": true,
    "mode": "maximum_security",
    "detection_sensitivity": "highest"
  }
}
```

2. **Sicherheits-Templates aktualisieren:**
```powershell
# Download neueste Sicherheits-Templates
python tools\update_security_templates.py
```

3. **Sicherheitstest durchführen:**
```powershell
# Testet alle Sicherheitsfunktionen
python tools\security_validation_test.py
```

---

## 🎓 **TRAINING-SYSTEM SETUP (OPTIONAL)**

### **RL-Training-Environment:**

1. **RL-Dependencies installieren:**
```powershell
pip install -r requirements-rl.txt
```

2. **Training-Konfiguration:**
```ini
[training_v31]
adaptive_poi_learning = True
interactive_labeling_system = True
unknown_element_detection = True
web_training_interface = True
```

3. **Training-GUI starten:**
```powershell
.\Launch Training GUI.bat
```

---

## 🔍 **SYSTEM-VALIDIERUNG**

### **Vollständiger System-Check:**

```powershell
# Umfassende System-Validierung
python tools\health_check.py

# Expected Output:
✅ Python Version: 3.11.x
✅ Dependencies: 25/25 installed
✅ Android Device: emulator-5554 connected
✅ Rush Royale: Detected and accessible
✅ Security System: All layers active
✅ Intelligence System: Ready
✅ Training System: Optional - Available
```

### **Performance-Test:**

```powershell
# Performance-Benchmark
python tools\performance_test.py

# Expected Output:
📊 Screen Capture: <50ms
📊 Image Recognition: <100ms
📊 Security Validation: <50ms
📊 Decision Making: <200ms
```

---

## 🚀 **ERSTE SCHRITTE**

### **Bot-Start und Basis-Usage:**

1. **Production Bot starten:**
```powershell
.\Launch GUI.bat
```

2. **Erstes Setup in der GUI:**
   - **Device auswählen:** emulator-5554
   - **Game Mode wählen:** PVE Dungeon
   - **Floor einstellen:** 10
   - **Units konfigurieren:** Standard-Deck laden
   - **Security überprüfen:** ✅ Zero-Spending-Firewall aktiv

3. **ersten Bot-Run starten:**
   - **Start Bot** klicken
   - Bot navigiert automatisch zu Rush Royale
   - Führt komplette Dungeon-Runs durch
   - Sammelt Rewards automatisch

### **Training-Modus (Erweitert):**

1. **Training-GUI starten:**
```powershell
.\Launch Training GUI.bat
```

2. **POI-Training beginnen:**
   - **Training Queue** überprüfen
   - **Unlabeled Screenshots** durchgehen
   - **POI-Annotationen** erstellen
   - **Training-Fortschritt** verfolgen

---

## 🔧 **TROUBLESHOOTING HÄUFIGER PROBLEME**

### **Problem: "Mehrere Geräte gefunden"**
```powershell
# Lösung: Spezifisches Gerät auswählen
python tools\fix_multiple_devices.py
```

### **Problem: "Scrcpy nicht gefunden"**
```powershell
# Lösung: Scrcpy automatisch herunterladen
python tools\setup_scrcpy.py
```

### **Problem: "Unit-Erkennung fehlgeschlagen"**
```powershell
# Lösung: Unit-Templates regenerieren
python tools\regenerate_unit_templates.py
```

### **Problem: "Security-System blockiert alles"**
```powershell
# Lösung: Security-Sensitivität anpassen
python tools\adjust_security_sensitivity.py --level medium
```

---

## 🆙 **UPDATES & WARTUNG**

### **Automatische Updates:**

```powershell
# Bot auf neueste Version updaten
python tools\update_bot.py

# Security-Templates aktualisieren
python tools\update_security_templates.py

# Hero-Profile synchronisieren  
python tools\sync_hero_profiles.py
```

### **Backup & Restore:**

```powershell
# Konfiguration sichern
python tools\backup_config.py

# Konfiguration wiederherstellen
python tools\restore_config.py --backup 2025-01-18_config.zip
```

---

## 📊 **SYSTEM-REQUIREMENTS**

### **Minimum Requirements:**
- **OS:** Windows 10 (64-bit)
- **RAM:** 8GB
- **CPU:** Intel i5 / AMD Ryzen 5
- **Speicher:** 5GB freier Speicherplatz
- **Internet:** Breitbandverbindung

### **Empfohlene Requirements:**
- **OS:** Windows 11 (64-bit)
- **RAM:** 16GB+
- **CPU:** Intel i7 / AMD Ryzen 7
- **GPU:** Dedicated GPU für RL-Training
- **Speicher:** 10GB+ freier Speicherplatz
- **Internet:** Glasfaser-Verbindung

### **RL-Training Requirements (Optional):**
- **RAM:** 32GB+
- **GPU:** NVIDIA RTX 3060+ mit 12GB+ VRAM
- **CPU:** Intel i9 / AMD Ryzen 9
- **Speicher:** 50GB+ für Training-Daten

---

## 📞 **SUPPORT & HILFE**

### **Erste Anlaufstellen:**
1. **[Troubleshooting.md](Troubleshooting.md)** - Häufige Probleme & Lösungen
2. **[User-Manual.md](User-Manual.md)** - Vollständiges Benutzerhandbuch
3. **GitHub Issues** - Community-Support
4. **[Configuration-Guide.md](Configuration-Guide.md)** - Detaillierte Konfiguration

### **Erweiterte Hilfe:**
- **Developer Discord** - Real-time Community-Support
- **Wiki Documentation** - Umfassende technische Dokumentation
- **YouTube Tutorials** - Video-Anleitungen
- **GitHub Discussions** - Feature-Requests & Diskussionen

---

**🎯 Glückwunsch! Ihr Rush Royale Bot V3.1 ist jetzt einsatzbereit.**