**Version:** 3.1.0  
**Letztes Update:** 2025-01-18  
**Zielgruppe:** Endbenutzer aller Erfahrungsstufen

---

## 🎮 **BOT-OVERVIEW**

Der Rush Royale Bot V3.1 ist ein **intelligenter, sicherer und lernfähiger Spielassistent**, der Rush Royale vollautomatisch spielt. Das System basiert auf einer **Dreischichtigen Sicherheits-Intelligenz-Architektur** mit **Zero-Spending-Garantie**.

### **🌟 Hauptfunktionen:**
- **🛡️ Zero-Spending-Firewall:** Absoluter Schutz vor Echtgeldausgaben
- **🧠 Intelligente Spiellogik:** KI-gestützte Entscheidungsfindung
- **🎓 Autonomes Lernen:** Kontinuierliche Selbstverbesserung
- **⚔️ Multi-Mode Support:** PVE, PVP, Events, Co-op
- **🎯 Hero Management:** Dynamische Heldenfähigkeiten
- **📊 Real-time Monitoring:** Live-Dashboard mit Metriken

---

## 🚀 **SCHNELLSTART**

### **1. Bot starten**

```powershell
# Doppelklick auf:
Launch GUI.bat
```

### **2. Erste Konfiguration**

1. **Device Selection:**
   - Automatische Erkennung Ihres Android-Geräts
   - Standard: `emulator-5554` (Bluestacks)

2. **Game Mode wählen:**
   - **PVE Dungeon** (Empfohlen für Anfänger)
   - **PVP Arena** (Für erfahrene Spieler)
   - **Events** (Spezielle Events)

3. **Basic Settings:**
   - **Floor:** 10 (Ziel-Dungeon-Level)
   - **Units:** Standard-Deck laden
   - **Hero:** Gadget (Empfohlen)

### **3. Bot starten**

1. **"Start Bot"** klicken
2. Bot übernimmt automatisch die Steuerung
3. **Real-time Monitoring** verfolgen
4. Bei Bedarf **"Stop Bot"** für sofortigen Stopp

---

## 🖥️ **GUI-BENUTZEROBERFLÄCHE**

### **Main Control Panel**

```
┌─────────────────────────────────────────────────────────────┐
│  🎮 Rush Royale Bot V3.1 - Control Center                  │
├─────────────────────────────────────────────────────────────┤
│  Device: [emulator-5554 ▼]  Status: ✅ Connected          │
│                                                             │
│  🚀 [Start Bot]  ⏹️ [Stop Bot]  ⚙️ [Settings]  📊 [Stats] │
├─────────────────────────────────────────────────────────────┤
│  Game Mode: [PVE Dungeon ▼]     Security: 🛡️ Active      │
│  Floor: [10 ▼]                  Intelligence: 🧠 Learning │
│  Hero: [Gadget ▼]               Training: 🎓 Improving    │
└─────────────────────────────────────────────────────────────┘
```

### **Tabs-Übersicht**

#### **📊 Dashboard Tab**
- **Live Bot Status:** Aktueller Zustand & Aktivität
- **Performance Metrics:** Win-Rate, Runs/Hour, Efficiency
- **Security Monitor:** Sicherheitsereignisse & Threats
- **Resource Tracking:** Mana, Gold, XP-Fortschritt

#### **⚙️ Configuration Tab**
- **Game Settings:** Floor, Units, Hero, Strategy
- **Bot Behavior:** Timing, Priorities, Automation-Level
- **Security Settings:** Firewall-Konfiguration
- **Device Settings:** ADB, Resolution, Performance

#### **🛡️ Security Tab**
- **Spending Firewall:** Status & Configuration
- **Threat Detection:** Live-Monitoring gefährlicher Aktionen
- **Security Logs:** Protokoll aller Sicherheitsereignisse
- **Whitelist Management:** Sichere Aktionen verwalten

#### **🎓 Training Tab**
- **POI Learning:** Neue UI-Elemente trainieren
- **Training Queue:** Ausstehende Lernaufgaben
- **User Labeling:** Interactive Training-Oberfläche
- **Learning Progress:** Lernfortschritt verfolgen

#### **📈 Analytics Tab**
- **Performance Graphs:** Detaillierte Leistungsdiagramme
- **Success Analysis:** Win/Loss-Analyse
- **Resource Analytics:** Effizienz-Metriken
- **Trend Analysis:** Langzeit-Performance-Trends

---

## 🎮 **SPIELMODI KONFIGURATION**

### **🏔️ PVE Dungeon Mode**

#### **Basis-Konfiguration:**
```ini
[pve_dungeon]
target_floor = 10
strategy = defensive_farming
auto_restart = True
collect_rewards = True
watch_ads = False
```

#### **Erweiterte Einstellungen:**
- **13 Floors Mode:** Erweiterte PVE mit 13 Floors pro Chapter
- **Endless Mode:** Kontinuierliches Spielen bis zum Versagen
- **Floor Progression:** Automatisches Fortschreiten zu höheren Floors
- **Difficulty Adaptation:** KI passt Strategie an Floor-Schwierigkeit an

#### **Unit-Konfiguration:**
```
Standard PVE Deck:
┌─────────────┬─────────────┬─────────────┐
│  Chemist    │  Harlequin  │ Bombardier  │
│  (Support)  │  (Control)  │   (AoE)     │
├─────────────┼─────────────┼─────────────┤
│   Dryad     │ Demon Hunter│             │
│  (Support)  │    (DPS)    │             │
└─────────────┴─────────────┴─────────────┘
```

### **⚔️ PVP Arena Mode**

#### **PVP-Konfiguration:**
```ini
[pvp_arena]
strategy = aggressive_rush
enable_ad_rewards = True
auto_queue = True
rank_target = Crystal
adaptive_deck = True
```

#### **PVP-Strategien:**
- **Aggressive Rush:** Schneller Damage-Output
- **Defensive Control:** Kontrollierte Verteidigung
- **Hybrid Strategy:** Adaptiver Mix aus beiden
- **Meta Adaptation:** KI passt sich der aktuellen Meta an

#### **Ad-Reward Management:**
```python
# Sichere Werbungs-Verwaltung
ad_management = {
    'enable_ad_rewards': True,
    'ad_timeout': 30,  # seconds
    'safe_close_patterns': [
        'close_x.png',
        'skip_ad.png', 
        'back_button.png'
    ],
    'blocked_actions': [
        'install_app',
        'download_now',
        'play_store'
    ]
}
```

### **🎪 Events Mode**

#### **Event-Konfiguration:**
```ini
[events]
auto_detect_events = True
event_priority = high
complete_all_stages = True
collect_event_rewards = True
```

#### **Unterstützte Event-Typen:**
- **🏆 Tournament:** Competitive Events mit Ranking
- **🎯 Arena Challenge:** Spezielle Arena-Herausforderungen
- **🎁 Special Events:** Seasonal & Limited-Time Events
- **⚡ Lightning Round:** Schnelle Mini-Events
- **🌟 Seasonal Events:** Große saisonale Events

---

## 🦸 **HERO MANAGEMENT**

### **Dynamische Heldenfähigkeiten**

#### **Hero-Profile-System:**
```json
// Gadget Hero Profile
{
    "hero_name": "Gadget",
    "ability_type": "area_damage",
    "cooldown_seconds": 30,
    "trigger_conditions": [
        {
            "type": "monster_count",
            "threshold": 20,
            "priority": "high"
        },
        {
            "type": "boss_spawned",
            "boss_type": "any",
            "priority": "critical"
        }
    ],
    "targeting_strategy": "optimal_damage_area"
}
```

#### **Hero-Auswahl-Empfehlungen:**

| Hero | PVE | PVP | Events | Special |
|------|-----|-----|--------|---------|
| **Gadget** | ✅ Excellent | ⚠️ Good | ✅ Excellent | AoE Damage |
| **Knight** | ✅ Good | ✅ Excellent | ⚠️ Situational | Tank/Control |
| **Priestess** | ✅ Good | ⚠️ Situational | ✅ Good | Healing/Support |
| **Robot** | ⚠️ Situational | ✅ Good | ⚠️ Situational | Utility |

### **Intelligente Ability-Timing**

```python
class HeroAbilityManager:
    """Intelligente Heldenfähigkeiten-Verwaltung"""
    
    def evaluate_ability_trigger(self, context: GameContext) -> bool:
        """Entscheidet intelligent wann Fähigkeit eingesetzt wird"""
        
        # Kritische Situationen (Sofortige Nutzung)
        if context.boss_hp > 0.8 and context.boss_type == "hard":
            return True
            
        # Optimale Effizienz (Min. 20 Monster)
        if context.monster_count >= 20:
            return True
            
        # Notfall-Situationen (Leben unter 50%)
        if context.player_hp < 0.5:
            return True
            
        return False
```

---

## 🛡️ **SICHERHEITSFUNKTIONEN**

### **Zero-Spending-Firewall**

#### **Automatische Bedrohungserkennung:**

```
🚨 SICHERHEITSALARM 🚨
╔════════════════════════════════════════╗
║  SPENDING-THREAT DETECTED!             ║
║                                        ║
║  Threat: "BUY NOW" Button erkannt      ║
║  Location: (425, 600)                  ║
║  Confidence: 98%                       ║
║  Action: BLOCKED                       ║
║                                        ║
║  [🛡️ Keep Blocked] [⚠️ Allow Once]    ║
╚════════════════════════════════════════╝
```

#### **Security-Dashboard:**

```
🛡️ SECURITY STATUS
├── Spending Firewall: ✅ ACTIVE
├── OCR Detection: ✅ ACTIVE (DE/EN)
├── Template Matching: ✅ ACTIVE
├── Whitelist Validation: ✅ STRICT MODE
├── Emergency Stop: ✅ ARMED
└── Threats Blocked Today: 0
```

### **Sicherheits-Konfiguration**

#### **Sensitivity Levels:**
- **Maximum Security (Empfohlen):** Blockiert alles Verdächtige
- **High Security:** Blockiert offensichtliche Threats
- **Medium Security:** Nur kritische Threats blockieren
- **Custom:** Benutzerdefinierte Einstellungen

#### **Whitelist Management:**
```
Sichere Aktionen (Whitelist):
✅ "GRATIS" / "FREE"
✅ "COLLECT" / "ABHOLEN"  
✅ "CLAIM" / "ANNEHMEN"
✅ "DAILY REWARD"
✅ "BATTLE" / "KAMPF"

Gesperrte Aktionen (Blacklist):
❌ "BUY" / "KAUFEN"
❌ "PURCHASE" / "BEZAHLEN"
❌ "PREMIUM" / "VIP"
❌ "OFFER" / "ANGEBOT"
❌ Währungssymbole (€, $, etc.)
```

---

## 🎓 **TRAINING & LEARNING**

### **POI-Training-System**

#### **Training-Workflow:**
1. **Bot erkennt unbekannte Situation**
2. **Screenshot wird für Training markiert**
3. **User bekommt Benachrichtigung**
4. **Interactive Labeling in Training-GUI**
5. **Neues POI wird gelernt und integriert**

#### **Training-GUI Bedienung:**

```
🎓 POI TRAINING INTERFACE
┌─────────────────────────────────────────────────────────┐
│  Screenshot: unknown_menu_2025_01_18_143022.png        │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                                                     │ │
│  │  [Hier Screenshot mit Annotation-Tools]            │ │
│  │                                                     │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                         │
│  POI Name: [          ]  Category: [Button ▼]          │
│  Click Point: (X: 425, Y: 600)                         │
│                                                         │
│  [🎯 Mark POI] [✅ Save] [❌ Skip] [🔄 Next]           │
└─────────────────────────────────────────────────────────┘
```

### **Learning Progress Tracking**

#### **Learning Metrics:**
- **New POIs Learned:** Anzahl neu gelernter UI-Elemente
- **Recognition Accuracy:** Verbesserung der Erkennungsgenauigkeit
- **User Engagement:** Beteiligung am Training-Prozess
- **Bot Performance:** Leistungsverbesserung durch Training

---

## 📊 **MONITORING & ANALYTICS**

### **Real-time Dashboard**

#### **Bot Performance Metrics:**
```
📊 PERFORMANCE DASHBOARD
╭─────────────────────────────────────────────────────────╮
│  🎮 Current Run: PVE Floor 10 - Wave 18/20            │
│  ⏱️ Session Time: 2h 35m                               │
│  🏆 Success Rate: 89% (17/19 runs)                     │
│  💰 Resources/Hour: 2,450 Gold, 145 XP                 │
│  ⚡ Actions/Min: 12.3                                   │
│  🛡️ Security Events: 0                                 │
╰─────────────────────────────────────────────────────────╯
```

#### **Detailed Analytics:**
- **Win/Loss Ratio:** Erfolgsquote nach Spielmodus
- **Resource Efficiency:** Gold/XP pro Stunde
- **Bot Actions:** Häufigkeit verschiedener Bot-Aktionen
- **Error Recovery:** Erfolgreiche Fehlerbehandlungen
- **Learning Progress:** Training-Fortschritt über Zeit

### **Custom Reports**

#### **Daily Summary Report:**
```
📋 DAILY BOT REPORT - 2025-01-18
════════════════════════════════════════
🎮 Gaming Activity:
   - Total Playtime: 6h 23m
   - PVE Runs Completed: 47
   - Success Rate: 91%
   - Resources Earned: 11,532 Gold, 678 XP

🛡️ Security:
   - Threats Detected: 0
   - Security Actions: 0
   - System Integrity: 100%

🎓 Learning:
   - New POIs Learned: 3
   - Training Accuracy: +2.3%
   - User Training Sessions: 1

📈 Performance:
   - Avg Response Time: 0.89s
   - System Uptime: 99.7%
   - Memory Usage: 1.2GB
```

---

## ⚙️ **ERWEITERTE KONFIGURATION**

### **Bot Behavior Tuning**

#### **Timing Einstellungen:**
```ini
[bot_timing]
action_delay_min = 0.5     # Minimum delay zwischen Aktionen
action_delay_max = 2.0     # Maximum delay zwischen Aktionen
screenshot_interval = 1.0   # Screenshot-Erfassungsintervall
decision_timeout = 5.0     # Timeout für Entscheidungsfindung
```

#### **Intelligence Settings:**
```ini
[intelligence]
contextual_analysis = True     # Kontextuelle Spielanalyse
adaptive_strategy = True       # Adaptive Strategieanpassung
learning_mode = continuous     # Kontinuierliches Lernen
decision_confidence = 0.8      # Mindest-Confidence für Aktionen
```

### **Performance Optimization**

#### **Resource Management:**
```ini
[performance]
max_memory_usage = 2048       # MB - Maximaler RAM-Verbrauch
cpu_cores = 4                 # Anzahl CPU-Kerne für Bot
gpu_acceleration = auto       # GPU-Beschleunigung für RL
cache_size = 512             # MB - Screenshot-Cache-Größe
```

#### **Visual Recognition Tuning:**
```ini
[recognition]
template_threshold = 0.8      # Template-Matching-Schwelle
ocr_confidence = 0.7         # OCR-Mindest-Confidence
color_tolerance = 10         # Farb-Toleranz für Unit-Erkennung
edge_detection_sensitivity = 50  # Edge-Detection-Empfindlichkeit
```

---

## 🔧 **TROUBLESHOOTING**

### **Häufige Probleme & Lösungen**

#### **Problem: Bot findet Rush Royale nicht**
```powershell
# Lösung 1: Device-Verbindung prüfen
python tools\device_manager.py --check

# Lösung 2: Rush Royale-Erkennung kalibrieren
python tools\calibrate_game_detection.py

# Lösung 3: Screenshot-Validierung
python tools\validate_screenshots.py
```

#### **Problem: Unit-Erkennung fehlerhaft**
```powershell
# Lösung 1: Unit-Templates aktualisieren
python tools\update_unit_templates.py

# Lösung 2: Color-Kalibrierung durchführen
python tools\calibrate_colors.py

# Lösung 3: Neue Unit-Samples hinzufügen
python tools\add_unit_samples.py --unit chemist
```

#### **Problem: Bot hängt in Navigation**
```powershell
# Lösung 1: Navigation-POIs aktualisieren
python tools\update_navigation_pois.py

# Lösung 2: Screen-State-Detection kalibrieren
python tools\calibrate_screen_detection.py

# Lösung 3: Training-Mode aktivieren für neue POIs
# Start Training GUI → POI Learning → Label unknown screens
```

### **Debug-Modi**

#### **Verbose Logging aktivieren:**
```ini
[logging]
level = DEBUG
log_screenshots = True
log_decisions = True
log_security_events = True
```

#### **Test-Modi:**
- **Dry-Run Mode:** Bot simuliert Aktionen ohne Ausführung
- **Screenshot-Only Mode:** Nur Screenshots, keine Aktionen
- **Training-Mode:** Sammelt Training-Daten während normalem Betrieb
- **Safe-Mode:** Nur explizit sichere Aktionen werden ausgeführt

---

## 📈 **BEST PRACTICES**

### **Optimale Bot-Nutzung**

1. **Beginnen Sie mit PVE:** Einfachster Modus für Einsteiger
2. **Niedrige Floors zuerst:** Starten Sie mit Floor 5-10
3. **Standard-Units verwenden:** Bewährte Unit-Kombinationen
4. **Security nie deaktivieren:** Sicherheit hat oberste Priorität
5. **Training unterstützen:** Helfen Sie dem Bot beim Lernen

### **Performance-Optimierung**

1. **Bluestacks-Einstellungen optimieren:** 1600x900 Resolution
2. **Unnötige Programme schließen:** Mehr RAM für Bot
3. **Stabile Internetverbindung:** Für Cloud-Features
4. **Regelmäßige Updates:** Neueste Templates & Features
5. **Clean Windows:** Regelmäßige System-Wartung

### **Sicherheits-Best-Practices**

1. **Niemals Sicherheit deaktivieren:** Zero-Spending-Garantie behalten
2. **Regelmäßige Security-Logs prüfen:** Verdächtige Aktivitäten überwachen
3. **Kontostand überwachen:** Regelmäßige Überprüfung auf unerwartete Ausgaben
4. **Bot nie unbeaufsichtigt in Shops:** Nur in sicheren Bereichen
5. **Sofortiger Stopp bei Verdacht:** Bei unklaren Situationen stoppen

---

## 📞 **SUPPORT & COMMUNITY**

### **Hilfe erhalten:**

1. **Wiki durchsuchen:** [Troubleshooting.md](Troubleshooting.md)
2. **GitHub Issues:** Community-basierter Support
3. **Discord Community:** Real-time Chat-Support
4. **Video-Tutorials:** YouTube-Kanal mit Anleitungen

### **Zur Community beitragen:**

1. **Bug-Reports:** Probleme melden auf GitHub
2. **Feature-Requests:** Neue Funktionen vorschlagen
3. **Training-Beiträge:** POI-Training unterstützen
4. **Dokumentation verbessern:** Wiki-Beiträge

---

**🎯 Herzlichen Glückwunsch! Sie beherrschen jetzt den Rush Royale Bot V3.1.**

**Nächste Schritte:**
- **[Configuration-Guide.md](Configuration-Guide.md)** - Erweiterte Konfiguration
- **[Troubleshooting.md](Troubleshooting.md)** - Bei Problemen
- **[Training-System.md](Training-System.md)** - Bot-Training unterstützen