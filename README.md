# 🚘 TeslaMate Trip Coach

Een actieve, spraakgestuurde AI-co-piloot en strategie-engineer voor lange Europese ritten met een **Tesla Model 3 Standard Range Plus (dec 2019 / MY2020, ~250k km, geen warmtepomp)**.

Gebouwd om met **vrijwel 0 MB extra RAM** op een bestaande **GCP Always Free (`e2-micro`) TeslaMate VM** te draaien, met alle intelligentie, sensor-fusie en spraakinteractie in een **iOS Safari PWA (iPhone 12 Mini)** en on-demand **Cloudflare Workers (Gemini modelrotatie)**.

---

## 🎯 Kernfilosofie (ISR & Wiskunde vóór LLM)
1. **Wiskunde vs. Taalmodellen:** Snelheidscoaching, verbruiksberekening, hoogteprofielen en laadcurves zijn pure natuurkunde. Die draaien **100% lokaal en deterministisch** op de iPhone (< 1 ms, 0 API-tokens, werkt offline).
2. **On-Demand AI (Gemini Rotatie):** De Cloudflare Worker wordt alleen aangeroepen voor strategische 2-stint afwegingen, debriefs en natuurlijke spraakdialogen (~10–15 calls per 1.200 km).
3. **Zero-Load GCP Bridge:** De GCP `e2-micro` (1 GB RAM) draait geen extra API-containers of SQL-queries, maar stelt uitsluitend de bestaande Mosquitto MQTT-broker open via **WebSockets (`wss://`)** achter een Cloudflare Tunnel.

---

## 🏗️ Systeemarchitectuur

```text
[Tesla Model 3] ──(Fleet/Streaming API)──> [GCP e2-micro: TeslaMate + Mosquitto]
                                                        │
                                            (MQTT over WebSockets :9001)
                                                        │
                                              [Cloudflare Tunnel]
                                                        │
                                                        ▼
[External OSINT] ──> [Cloudflare Worker] <───> [iPhone 12 Mini PWA (Safari)]
 • Gemini Rotatie     • /api/corridor           • Sensor Fusion (MQTT + GPS)
 • Supercharge.info   • /api/coach              • Physics & Battery Model
 • Open-Meteo (Wind)  • /api/traffic            • Stint-Contract & Watchdog
 • TomTom Traffic                               • Prio-1/Prio-2 Siri Audio
```

---

## 🚗 Voertuigprofiel: 2019 Model 3 SR+ (MY2020)
* **Accu:** NCA, ~40,5 kWh netto bruikbaar (dynamisch zelfkalibrerend bij elke snellaadsessie).
* **Thermisch:** Geen warmtepomp (**PTC-weerstandsverwarming**). Te vroeg navigeren naar een Supercharger kost 5–7 kW extra; voorverwarmen pas starten op **25 km** voor de lader.
* **Laadstrategie ("Riding the Bottom"):** Snelste segment ligt tussen **2% en 68% SOC** (~70–78 kW gemiddeld). Boven 68% zakt het vermogen in → afkoppelen zodra `charger_power < 55 kW` (tenzij een lader wordt overgeslagen).
* **Kruissnelheid:** Standaard **125–130 km/u** pushen (altijd sneller dan 105 km/u sukkelen), tenzij tactisch terugzakken naar 112–118 km/u een hele extra laadstop of trage V2-lader voorkomt.

---

## 🧠 Coaching & UX Principes (iPhone 12 Mini)
* **Destination Discovery:** Tesla API geeft alleen de *eerstvolgende* Supercharger door via `active_route_destination` (na een flits van 1–2 sec van het einddoel). Mist de PWA die flits, dan vraagt hij direct bij vertrek naar de eindbestemming (of via 4 grote snelkeuze-tegels).
* **3 Strategische Horizons:**
  1. *Aan de paal (~45% SOC):* 2 stints vooruitkijken (kort laden + 2 stops vs. doorladen + 1 stop overslaan).
  2. *Vertrek briefing:* Vastleggen van het **Stint-Contract** (doel-lader, kruissnelheid, aankomst-SOC, voorverwarm-afstand).
  3. *Halverwege de stint:* Vroege bijsturing bij wind/hoogte-afwijking (> 2,5% drift).
* **Leermeester-rol:** Spreekt de bestuurder feitelijk en sportief aan bij breken van het Stint-Contract (te hard rijden op een kritieke stint, te vroeg PTC-verwarmen, blijven hangen boven 70% aan de paal) en geeft een korte debrief bij aankomst.
* **Prio-1 vs. Prio-2 Audio:**
  * **Prio-1 (Direct inbreken):** Breekt direct door Spotify, gesprekken en tolpoorten heen bij gemiste afslag, verkeerde SuC, marge `< 2%`, of kritieke snelheidscorrectie.
  * **Prio-2 (Tactvol):** Zachte *chime* + OLED split-screen Ja/Nee-knoppen; wacht bij tolpoortjes (`< 45 km/u` voor F/I/S/P tolbadge).
* **Border & Tunnel Guard:** Anticipeert op Vodafone NL roaming-handovers (NL/BE/LU/FR/I/E), geeft 15 km vóór **Zwitserland (CH)** een waarschuwing i.v.m. buitenbundel-roaming, en gebruikt *Dead-Reckoning Shadow-SOC* tijdens lange tunnels (Fréjus, Mont Blanc, Gotthard).
* **Self-Preservation:** Gebruikt primair TeslaMate GPS (spaart iPhone-accu), schakelt iPhone-GPS alleen bij voor Last-Meter (< 3 km) of drops, en vraagt tijdig om de Lightning-kabel bij `< 30%` iPhone-accu of thermische throttling.

---

## 📁 Repository Structuur
```text
teslamate-trip-coach/
├── README.md
├── docs/
│   ├── SYSTEM_PROMPT.md      # Context & instructies voor AI coding-sessies
│   └── SPRINT_1.md           # Agile backlog voor Sprint 1 (MVP & Core Engine)
├── gcp-bridge/               # Mosquitto WebSocket & Cloudflare Tunnel config
├── worker/                   # Cloudflare Worker (Gemini rotatie, OSINT & Coach API)
└── pwa/                      # iOS Safari PWA (OLED UI, Physics, Watchdog, Voice)
```
