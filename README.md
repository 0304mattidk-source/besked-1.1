<div align="center">
 
<img src="icon.png" width="96" alt="Master Debate ikon">
 
# Master Debate
 
**En chat-app til Windows, som du og dine venner kører på jeres egen server**
 
[![Latest release](https://img.shields.io/github/v/release/0304mattidk-source/besked-1.1?style=for-the-badge&labelColor=0d1117)](https://github.com/0304mattidk-source/besked-1.1/releases)
[![Downloads](https://img.shields.io/github/downloads/0304mattidk-source/besked-1.1/total?style=for-the-badge&labelColor=0d1117)](https://github.com/0304mattidk-source/besked-1.1/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/0304mattidk-source/besked-1.1/build.yml?style=for-the-badge&labelColor=0d1117)](https://github.com/0304mattidk-source/besked-1.1/actions)
 
[**Funktioner**](#funktioner) · [**Server**](#sæt-din-egen-server-op-render--neon) · [**Kom i gang**](#kom-i-gang-med-appen) · [**Udviklere**](#for-udviklere)
 
</div>
 
---
 
## Funktioner
 
- Private chats, grupper og venneanmodninger
- Billeder, filer, talebeskeder, reaktioner, svar og afstemninger
- Stemme- og videoopkald
- Gemini som AI-ven (`@gemini` i grupper) med valgfri personlighed
- Beskeder slettes senest efter 24 timer, medmindre de gemmes
- Profiler, temaer, streaks, debate score og rangliste
- Anmeldelser og admin-panel
- Systembakke, automatisk opdatering og skærmbilleds-beskyttelse
 
## Sådan virker det
 
```mermaid
flowchart LR
    A[App på din PC] <-->|WebSocket| S[Din server]
    B[Vennens app] <-->|WebSocket| S
    S --> D[(Postgres eller data.json)]
    S --> G[Gemini API]
    A <-.->|Opkald via WebRTC| B
```
 
Appen (Electron) forbinder til serveren (`server/server.js`), som gemmer brugere og beskeder og sender dem videre.
 
## Sæt din egen server op (Render + Neon)
 
### 1. Fork projektet
Tryk **Fork** øverst på GitHub.
 
### 2. Opret en database
Opret et projekt på [neon.tech](https://neon.tech), og kopiér din **connection string** (`postgresql://...`).
 
Uden database gemmes alt i `data.json`. På Renders gratis plan forsvinder den fil, når serveren genstarter.
 
### 3. Opret serveren på Render
1. Log ind på [render.com](https://render.com).
2. Vælg **New → Blueprint**, og vælg din fork. `render.yaml` sætter resten op.
3. Udfyld miljøvariablerne:
 
| Variabel | Påkrævet | Forklaring |
|---|---|---|
| `ACCESS_CODE` | Ja | Invitationskoden, som nye brugere skal skrive. Standard er `1234`, så vælg din egen |
| `DATABASE_URL` | Anbefales | Connection string fra Neon |
| `ADMINS` | Nej | Brugernavne på admins, adskilt med komma |
| `GEMINI_API_KEY` | Nej | Nøgle fra [Google AI Studio](https://aistudio.google.com/apikey) |
| `ICE_SERVERS` | Nej | JSON-liste med STUN/TURN-servere til opkald |
 
4. Deploy, og kopiér adressen, fx `besked-server.onrender.com`. Åbner du den i en browser, skal der stå `ok`.
 
> **Vigtigt:** Opret straks de brugere, du har skrevet i `ADMINS`. Den, der først opretter brugernavnet, får admin-rettighederne.
 
Valgfrie ekstra variabler: `GEMINI_MODEL`, `GEMINI_FALLBACK` (kommasepareret), `AI_RPM` (standard `8`) og `PORT` (standard `8080`).
 
Virker opkald ikke mellem to netværk, skal du sandsynligvis bruge en TURN-server:
 
```json
[{"urls":"stun:stun.l.google.com:19302"},
 {"urls":"turn:DIN-TURN-SERVER:3478","username":"BRUGER","credential":"KODE"}]
```
 
## Kom i gang med appen
 
1. Hent installationsfilen (`.exe`) under [Releases](https://github.com/0304mattidk-source/besked-1.1/releases/latest), og installér den.
2. Skriv din serveradresse under **Server-adresse** (Avancerede indstillinger).
3. Skriv brugernavn (2-20 tegn: a-z, tal, `.`, `-`, `_`), adgangskode (mindst 4 tegn) og invitationskoden.
4. Tryk **Opret konto**.
5. Tilføj dine venner med deres brugernavn.
 
> Har du forket projektet, henter den originale app stadig opdateringer fra det originale repo. Se afsnittet nedenfor.
 
### Genveje
 
| Genvej | Handling |
|---|---|
| `Ctrl+L` | Lås appen |
| `Ctrl+Alt+Shift+X` | **Panik:** sletter beskederne i alle dine chats, også hos de andre, og låser appen. Der spørges ikke først |
| `Ctrl+V` | Indsæt billede i chatten |
 
## For udviklere
 
### Kør lokalt
 
Kræver [Node.js](https://nodejs.org) 18 eller nyere til serveren. Appen bygges med Node 22.
 
```bash
# Terminal 1: server
cd server
npm install
# lav evt. en .env-fil med ACCESS_CODE=min-kode
npm start
 
# Terminal 2: app (fra projektets rod)
npm install
npm start
```
 
Brug `ws://localhost:8080` som serveradresse. Uden `ws://` forsøger appen en krypteret forbindelse, som ikke virker lokalt.
 
### Byg og udgiv
 
```bash
npm run dist   # laver installationsfilen i dist/
```
 
Hvert push til GitHub bygger og udgiver automatisk en ny release (`1.4.<build-nummer>`).
 
I din egen fork skal du:
- ændre `build.publish.owner` (og evt. `repo`) i `package.json`
- aktivere workflows under fanen **Actions**
- evt. skrive din adresse i `DEFAULT_SERVER` i `index.html`, så brugerne ikke selv skal indtaste den
 
## Godt at vide
 
- Beskeder er **ikke** end-to-end-krypterede. Den, der driver serveren eller databasen, kan læse dem.
- Beskeder til Gemini sendes til Google.
- Gratis servere på Render går i dvale, så første forbindelse kan tage op til et minut.
 
