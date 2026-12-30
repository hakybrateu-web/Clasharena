# TikTok LIVE konekcija — podešavanje i rešavanje problema

Igra koristi `tiktok-live-connector` **na serveru** (Node.js proces). Browser samo
prikazuje arenu, pa **server mora da ima slobodan pristup internetu** ka:

- `https://www.tiktok.com/` (pronalaženje Room ID iz username-a)
- `https://webcast.tiktok.com/` (LIVE soba, poruke, lajkovi, pokloni)
- `https://eulerstream.com/` (besplatno potpisivanje WebSocket konekcije)

Ako server ne može da dopre do ova tri domena, u igri se prikazuje:
**„Server ne može da priđe TikTok servisima (firewall/VPN/internet).“**

⚠️ **Arena LIVE preview (sandbox) ima ograničen izlazni internet** — dozvoljeni su
samo GitHub i npm registry, a TikTok i Euler Stream su blokirani na nivou mreže
(TLS handshake se prekida sa `ECONNRESET`). Zato se iz preview-a **ne može**
povezati na TikTok LIVE, bez obzira na kod. Rešenje je pokrenuti isti repo negde
gde internet nije ograničen.

---

## Opcija 1 — Render.com (besplatno, preporučeno za LIVE)

1. Pushuj ovaj repozitorijum na svoj GitHub (već je na `hakybrateu-web/Clasharena`).
2. Otvori <https://dashboard.render.com/> → **New + → Web Service** → poveži repo.
   `render.yaml` u korenu već podešava sve (`npm ci`, `npm start`, port), a u repou
   postoji i `Dockerfile` ako Render u dashboardu izabere **Docker** kao environment
   (tada sam koristi `Dockerfile` i `PORT` promenljivu koju Render dodeljuje).
3. Po želji dodaj env promenljive:
   - `ADMIN_PIN` — PIN za `/admin/` (podrazumevano `1234`)
   - `TIKTOK_USERNAME` — tvoj TikTok username (bez `@`), auto-konekcija pri startu
   - `API_KEY` — **besplatan** ključ sa <https://www.eulerstream.com> (potreban samo
     ako TikTok blokira anonimno potpisivanje u tvojoj zemlji)
4. Sačekaj da se servis pokrene (2–3 min), otvori `https://tvoj-servis.onrender.com/`.
5. Ukucaj TikTok username u polje **POVEZI TIKTOK LIVE** → **SPOJI SE** (ili Enter).
6. Pokreni LIVE na TikTok-u. Čim strim krene, gledaoci automatski ulaze u arenu.

> Na besplatnom Render planu servis zaspi posle 15 min neaktivnosti; kada se
> probudi, username iz `data/tiktok-username.json` se automatski ponovo povezuje.

## Opcija 2 — sopstveni PC / laptop (najbolji latency za strim)

```bash
npm install
npm start
```

Otvori `http://localhost:3000/` na telefonu/PC-ju koji koristiš za strim i ukucaj
username. Ako si na istom Wi-Fi-ju, telefon može otvoriti `http://<IP-tvog-PC-a>:3000/`.

## Opcija 3 — VPS (Oracle / Google Cloud free tier)

```bash
npm ci
npm start
```

ili pod pm2: `pm2 start server/index.js --name clasharena`.

---

## Dijagnostika

U igri klikni **🎯 ADMIN** → **🩺 DIJAGNOSTIKA**, ili direktno:

```bash
node -e "import('./server/tiktok.js').then(async ({TikTokManager})=>console.log(await new TikTokManager().diagnose()))"
```

| Rezultat | Uzrok / rešenje |
|---|---|
| `tiktok.com` ❌ `ECONNRESET` | Server/hosting blokira TikTok (Arena sandbox, firewall, VPN) — prebaci server na Render/PC/VPS |
| `eulerstream.com` ❌ | Potreban besplatan `API_KEY` u `.env` ili blokirana mreža |
| Sve ✅, ali piše „kanal nije LIVE“ | Kanal zaista nije LIVE ili pogrešan username; server proverava svakih 15s |
| Sve ✅, `SignError` / `403` | Registruj besplatan ključ na eulerstream.com, dodaj `API_KEY=` u `.env` i restartuj |

## Provera da li je mreža uopšte PROBLEM

Ako `diagnose()` prikaže tri zelena ✅, mreža je OK i konekcija će uspeti čim
počneš LIVE strim. Ako je makar jedno ❌ sa `ECONNRESET`, problem je isključivo
mreža servera — kod igre radi.
