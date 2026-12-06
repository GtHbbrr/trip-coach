# 🚀 Sprint 1: Friday PoC — Live Data Pipeline, Core Physics & Voice Coach

**Sprint Doel:** Vóór aanstaande vrijdag een werkende, geteste Proof of Concept (PoC) op de **iPhone 12 Mini** voor de terugrit **Mont-de-Lans (Les Deux Alpes) → Amsterdam (020)**, gekoppeld aan de live TeslaMate MQTT-stream op GCP en een Cloudflare Worker met Gemini modelrotatie.

---

## 🎯 PoC Afbakening (Shortcuts voor Vrijdag vs. Long-Term)

| Onderdeel | PoC Aanpak (Deze Week) | Long-Term (Sprint 2+) |
| :--- | :--- | :--- |
| **Corridor & Laders** | Hard-coded corridor `Mont-de-Lans → 020` met beste V3/V4 stops, hoogtemeters & Télépéage last-meter notes. | Dynamisch voor heel Europa via `supercharge.info` + OSRM routing. |
| **Accu & Verbruik** | Gekalibreerd op heenreis (`40,5 kWh` netto) + live bijsturing o.b.v. laatste 10 km en hoogteverschil. | Zelflerend uit 5 jaar TeslaMate-historie via GitHub Actions Replay Trainer. |
| **Grenzen & Drops** | De 3 vaste grenzen (`FR→LU`, `LU→BE`, `BE→NL`) + GPS dead-reckoning fallback. | Automatische detectie van alle EU/CH grenzen & lange Alpen-tunnels. |
| **Weer & Verkeer** | Open-Meteo API (gratis, geen key) voor live kopwind/temperatuur; verkeer via Tesla/Flitsmeister. | Volledige TomTom/HERE Traffic Delta vergelijking in Cloudflare Worker. |

---

## 📋 Sprint 1 Backlog

### Story 1.1 — GCP Mosquitto WebSocket Bridge (`gcp-bridge/`)
* **Doel:** Live TeslaMate MQTT-topics veilig en read-only ontsluiten via `wss://` zonder extra RAM-gebruik op de `e2-micro` VM.
* **Acceptatiecriteria:**
  - `mosquitto.conf` uitgebreid met WebSocket listener op poort `9001`.
  - Read-only ACL-bestand (`acl.conf`) beperkt tot `teslamate/cars/1/#`.
  - `cloudflared` ingress-regel geconfigureerd voor `wss://mqtt.<domein>.nl`.

### Story 1.2 — Client-Side Telemetry, Sensor Fusion & Corridor (`pwa/js/`)
* **Doel:** Live MQTT-stream verwerken, naadloos overschakelen op iPhone-GPS bij grens-drops of Last-Meter (< 3 km), en de terugreis-corridor inladen.
* **Acceptatiecriteria:**
  - `mqtt-stream.js`: Luistert naar `usable_battery_level`, `power`, `charger_power`, `charge_energy_added`, `speed`, `elevation`, `outside_temp`, `latitude`, `longitude`, `state`, en `active_route_*`.
  - **2-Seconden Bestemmings-vanger + Discovery Dialoog:** Vangt de eindbestemming op vóór Tesla deze overschrijft met de eerstvolgende SuC (of start direct een snelle dialoog met tegels).
  - **Corridor `Mont-de-Lans → 020` (`data/corridor-alps-020.json`):** Bevat Saint-Priest/Dardilly, Mâcon, Beaune, Langres, Laxou, Arlon, Remouchamps en Urmond incl. afstanden, hoogtemeters en Télépéage last-meter tips.
  - **Shadow-SOC Dead-Reckoning:** Rekent door op iPhone-GPS wanneer MQTT > 10 sec wegvalt bij de 3 grensovergangen.
  - **Ingebouwde Simulator-modus:** Kan de terugrit (incl. afdaling Grenoble, laadsessie en gemiste afslag) thuis versneld afspelen.

### Story 1.3 — 2019 SR+ Fysica & Zelfkalibrerend Accublok (`pwa/js/physics-model.js`)
* **Doel:** Nauwkeurige voorspelling van aankomst-SOC, PTC-overhead en optimale kruissnelheid (125–130 km/u standaard vs. tactisch zakken om een extra stop te besparen).
* **Acceptatiecriteria:**
  - Kalibreert netto accucapaciteit (startwaarde `40.5 kWh`) automatisch bij elke snellaadsessie.
  - Berekent energiebehoefte o.b.v. snelheid, hoogteverschil ($\Delta h$, incl. regeneratie bij dalen) en live PTC-verwarmingsdetectie.
  - Geeft PTC-alert als een Supercharger > 35 km vóór aankomst in de Tesla-navigatie wordt gezet.

### Story 1.4 — OLED Glanceable UI, Watchdog & Prio-1/Prio-2 Audio (`pwa/`)
* **Doel:** Veilige bediening op iPhone 12 Mini met Nederlandse Siri-stem, Spotify-ducking en leermeester-correcties.
* **Acceptatiecriteria:**
  - Pitch-black (`#000000`) OLED-interface met 3 toestanden (*Cruisen*, *Split-screen Ja/Nee keuze*, *Laden*).
  - **Prio-1 Audio:** Dubbele alert-toon + directe spraak (breekt door Spotify/gesprek/tolpoort heen bij gemiste afslag, verkeerde SuC, marge < 1% of kritieke snelheidsafwijking).
  - **Prio-2 Audio:** Zachte chime + respecteert tolpoort-stilte (`< 45 km/u`).
  - **Self-Preservation:** Waarschuwing bij `< 30%` iPhone-batterij of thermische throttling op draadloze lader.

### Story 1.5 — Cloudflare Worker AI Coach & Gemini Modelrotatie (`worker/`)
* **Doel:** On-demand risico-afweging (2% vs. marge), 2-stint keuzes aan de paal, leermeester-interventies en vrije spraakvragen.
* **Acceptatiecriteria:**
  - Endpoint `POST /api/coach` accepteert gevalideerde JSON-telemetrie + stint-contract.
  - Haalt optioneel gratis Open-Meteo wind/temperatuur op vooruit op de route.
  - Implementeert modelrotatie (`gemini-2.5-flash` → `gemini-2.5-flash-lite` → `gemini-2.5-pro` → Workers AI fallback) met 4s timeout.
  - Retourneert strikte JSON: `{ spoken_text, priority, expects_reply, proposed_action }`.

---

## 🏁 Definition of Done (PoC Vrijdag)
1. `gcp-bridge/` draait stabiel op de `e2-micro` VM zonder merkbaar extra RAM-gebruik.
2. `pwa/` draait op Cloudflare Pages en staat op het beginscherm van de iPhone 12 Mini.
3. Eén korte praktijktest in de auto vóór vrijdag bevestigt dat live MQTT-data binnenkomt en de Nederlandse Siri-stem helder door Spotify/Bluetooth heen spreekt.
