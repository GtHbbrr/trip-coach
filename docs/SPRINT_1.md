# 🚀 Sprint 1: Live Data Pipeline, Core Physics & Voice Prototype (MVP)

**Sprint Doel:** Een werkende end-to-end keten van **GCP Mosquitto WebSockets → iPhone 12 Mini PWA** (inclusief ingebouwde rit-simulator), met lokaal verbruiksmodel, Prio-1/Prio-2 Nederlandse Siri-spraak en een eerste Cloudflare Worker koppeling met Gemini modelrotatie.

---

## 📋 Sprint 1 Backlog

### Story 1.1 — GCP Mosquitto WebSocket Bridge (`gcp-bridge/`)
* **Doel:** Live TeslaMate MQTT-topics veilig en read-only ontsluiten via `wss://` zonder extra RAM-gebruik op de `e2-micro` VM.
* **Acceptatiecriteria:**
  - `mosquitto.conf` uitgebreid met WebSocket listener op poort `9001`.
  - Read-only ACL-bestand (`acl.conf`) beperkt tot `teslamate/cars/1/#`.
  - `cloudflared` ingress-regel geconfigureerd voor `wss://mqtt.<domein>.nl`.

### Story 1.2 — Client-Side Telemetry & Sensor Fusion (`pwa/js/mqtt-stream.js` & `sensor-fusion.js`)
* **Doel:** Verbinding maken met Mosquitto via `MQTT.js`, rolling buffer bijhouden en naadloos overschakelen op iPhone-GPS bij datadrops of Last-Meter (< 3 km).
* **Acceptatiecriteria:**
  - Luistert naar `usable_battery_level`, `power`, `charger_power`, `charge_energy_added`, `speed`, `elevation`, `outside_temp`, `latitude`, `longitude`, `state`, en `active_route_*`.
  - **2-Seconden Bestemmings-vanger:** Slaat eindbestemming op vóórdat Tesla API deze overschrijft met de eerste Supercharger (en biedt fallback-dialoog als deze gemist is).
  - **Shadow-SOC Dead-Reckoning:** Rekent door op iPhone-GPS wanneer MQTT > 10 sec wegvalt (grens/tunnel).
  - **Ingebouwde Simulator-modus:** Kan zonder live auto een realistische rit (incl. klim, laadsessie en gemiste afslag) afspelen.

### Story 1.3 — 2019 SR+ Fysica & Zelfkalibrerend Accublok (`pwa/js/physics-model.js`)
* **Doel:** Nauwkeurige voorspelling van aankomst-SOC en ideale kruissnelheid.
* **Acceptatiecriteria:**
  - Kalibreert netto accucapaciteit (startwaarde `40.5 kWh`) automatisch bij elke snellaadsessie.
  - Berekent energiebehoefte o.b.v. snelheid ($85 + 0.0092 \cdot v^2$), hoogteverschil ($\Delta h$) en live PTC/airco-overhead.
  - Berekent exacte doelsnelheid om een lader met 5–8% marge te halen zonder extra stop.

### Story 1.4 — OLED Glanceable UI & Prio-1/Prio-2 Audio Engine (`pwa/index.html` & `voice-dialogue.js`)
* **Doel:** Veilige bediening op iPhone 12 Mini met Nederlandse Siri-stem en Spotify-ducking.
* **Acceptatiecriteria:**
  - Pitch-black (`#000000`) OLED-interface met 3 toestanden (*Cruisen*, *Split-screen Ja/Nee keuze*, *Laden*).
  - **Prio-1 Audio:** Dubbele alert-toon + directe spraak (breekt door Spotify/gesprek heen bij fouten/marge < 2%).
  - **Prio-2 Audio:** Zachte chime + respecteert tolpoort-stilte (`< 45 km/u`).
  - **Self-Preservation:** Waarschuwing bij `< 30%` iPhone-batterij of thermische throttling.

### Story 1.5 — Cloudflare Worker AI Coach & Gemini Modelrotatie (`worker/`)
* **Doel:** On-demand strategisch overleg, 2-stint keuzes en leermeester-reacties via Gemini.
* **Acceptatiecriteria:**
  - Endpoint `POST /api/coach` accepteert gevalideerde JSON-telemetrie + stint-contract.
  - Implementeert modelrotatie (`gemini-2.5-flash` → `gemini-2.5-flash-lite` → `gemini-2.5-pro` → Workers AI fallback) met 4s timeout.
  - Retourneert altijd strikte JSON: `{ spoken_text, priority, expects_reply, proposed_action }`.

---

## 🏁 Definition of Done (Sprint 1)
1. Code staat schoon gestructureerd in `https://github.com`.
2. De PWA draait op Cloudflare Pages en is als icoon op het beginscherm van de iPhone 12 Mini geïnstalleerd.
3. In de **Simulator-modus** spreekt de iPhone met een Nederlandse Siri-stem een Prio-1 afslag-waarschuwing en een Prio-2 2-stint laadkeuze uit via de Cloudflare Worker.
