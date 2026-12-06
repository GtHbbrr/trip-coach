# 🧠 Sprint 2 (Long-Term): Dynamic Europe Corridors & Cloud Replay Trainer

**Sprint Doel:** Na evaluatie van de Friday PoC het systeem uitbreiden van één vaste corridor naar heel Europa (Hendaye/Aragón, Ligurië, Turijn/Piemonte, Zwitserland, Duitsland) en een volledig geautomatiseerde zelflerende loop bouwen op **5 jaar TeslaMate-historie**.

---

## 📋 Sprint 2 Backlog (Geparkeerd tot na de PoC)

### Story 2.1 — Dynamic European Corridor & CH Roaming Guard
* Dynamische lader-selectie langs elke route via `supercharge.info` + OSRM routing + TomTom Traffic Delta.
* Automatische grens- en tunneldetectie voor heel Europa (incl. 15 km waarschuwing + offline shadow-modus vóór Zwitserland i.v.m. Vodafone buitenbundel-roaming, en Italiaanse ZTL/Telepass coaching).

### Story 2.2 — Trip Archiver Worker (`worker-archiver/`)
* Automatisch vastleggen van voltooide ritten en laadsessies in Cloudflare R2/KV + eenmalige lichtgewicht import van 5 jaar historische `drives` en `charging_processes`.

### Story 2.3 — GitHub Actions Virtual Trip Replay & DNA Optimizer
* Gratis cloud-rekenkracht (`.github/workflows/train-coach.yml`) die historische ritten op 100x snelheid virtueel narijdt tegen `physics-model.js`, de parameters in `driver-dna.json` kalibreert tot `< 1.0% SOC` afwijking, en *What-If* case studies genereert voor de Gemini system prompt.
