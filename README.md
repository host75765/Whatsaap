# 🐉 DINO X PRIME V27 — WhatsApp Multi-Bot + Telegram Control + Antilink

Single-file WhatsApp bot (Baileys) jise **`node bot.js`** se chalaya ja sakta hai.
`package.json` ki zaroorat nahi — pehli baar chalane par bot khud `package.json`
banata hai aur dependencies auto-install karta hai. Config ke liye sirf **`.env`** chahiye.

---

## 📁 Files

| File | Kaam |
|---|---|
| `bot.js` | Poora bot — ek hi file (ESM/CJS dono jagah chalta hai) |
| `.env` | Sirf yahan `BOT_TOKEN=` bharo (`.env.example` copy karke banao) |
| `package.json` | Auto-generated / Render-Railway build ke liye (delete ho sakta hai) |
| `.gitignore` | `node_modules`, `data`, `.env` commit na hone |

---

## ⚡ Quick Start — 2 tarike

### 🌐 Tarika 1: Website se ON karo (Render/Railway pe BEST — bina .env ke)

1. Deploy karo (neeche Render/Railway section) — **env me kuch bhi bharne ki zaroorat nahi**
2. Jo URL khulta hai (jaise `https://your-app.onrender.com`) wo **khud setup page hai**
3. Page par **BOT_TOKEN** paste karo (Telegram → @BotFather → /newbot) → **🚀 Bot ON karo**
4. Done! Token `data/runtime.env` me save ho jata hai — **agli baar auto ON**
5. Telegram me bot ko `/start` bhejo (owner claim) → `/addbot 91XXXXXXXXXX` se WhatsApp pair

Optional: env me `SETUP_PIN=1234` dalo to setup page PIN ke bina koi nahi khol sakta.

### 📄 Tarika 2: `.env` file se (local)

```bash
# 1) .env banao
cp .env.example .env
#    phir .env me BOT_TOKEN=<BotFather ka token> dalo

# 2) chalao — bas ye ek command
node bot.js
```

Pehli baar: dependencies auto-install hongi (2–3 min) + `package.json` auto-banega.
Uske baad seedha `node bot.js`.

> **Note:** Agar `package.json` delete kar diya to bhi bot chalega — bot khud banata hai.
> Par **Render/Railway pe `package.json` zaroori hai** (platform build step use dhundta hai).
>
> Token priority: platform env var > `data/runtime.env` (website se) > `.env`

---

## 🔐 Telegram setup

1. Telegram me `@BotFather` → `/newbot` → token lo.
2. `.env` me `BOT_TOKEN=<wo token>` dalo.
3. Bot ko apna Telegram user id dhoondhne ke liye `@userinfobot` ya bot me `/id` bhejo.
   `.env` me `TELEGRAM_ADMIN_ID=<id>` daalna ho to dalo (optional).
4. Bot start hone par Telegram me `/start` karo.

### WhatsApp number pair karna

Telegram panel me:

```
/addbot 91XXXXXXXXXX
```

Bot QR/pairing code dega → WhatsApp → Settings → Linked Devices → **Link with phone number**.
Har Telegram user ke liye alag number (tenant) hota hai, data isolated.

---

## 🛡️ `.antilink` — group link protection

Bot ko **group ADMIN** hona chahiye (tabhi wo doosre members ke messages delete kar payega).

| Command | Kaam |
|---|---|
| `.antilink on` | Enable — **SAB links delete** (call links, wa.me, meet, zoom, t.me, youtube — EVERYTHING) |
| `.antilink on invite` | Sirf other-group invite links/cards delete (relaxed mode) |
| `.antilink off` | Disable |
| `.antilink status` | Status + warning text |
| `.antilink reset [@user\|reply]` | Us user ke strikes reset |
| `.antilink warn <text>` | Warning message badlo |

**Detect karta hai:** text links, naya **"Join group" button wala invite-card** (inviteCode-only format),
forwarded/ephemeral invites, vcard/contact shares, image/video/document captions, ad-reply shares,
**call links, wa.me, Google Meet, Zoom, t.me, shorteners, www links** — poore message JSON ka deep scan.
(WhatsApp ke internal media URLs — photos/videos — ko galat delete nahi karta.)

---

## 🎉 `.welcome` — New Member Welcome Card

| Command | Kaam |
|---|---|
| `.welcome on` | Enable — naya member join kare to sundar welcome card auto-send |
| `.welcome off` | Disable |
| `.welcome status` | Status |
| `.welcome test` | Preview dekho (tumhara hi mention hoga) |

**Card me:** proper English welcome text + group ka naam + naye member ka **@mention** +
attached image (`zph2v9.jpg`) + DINO X PRIME branding. Multiple members ek saath join karein
to sabko mention karta hai.

### Strikes logic (multi-threaded)

Agar koi spammer fast-fast links bhejta hai, to **saare links ek saath (parallel threads)
delete** ho jate hain:

| Strike | Action |
|---|---|
| 1st link | Delete + (chup) |
| 2nd link | Delete + warning: `Slow Down Kid Otherwise I will Kick Your Ass Out From This Group 😝☝🏻` |
| 3rd link | Delete + **group se kick** 🚪 (strikes reset, 24h me dobara spam → fresh strikes) |

- Delete fleet ke **saare connected bots parallel** me fire karte hain.
- Group admins aur tenant admins ko warning/kick nahi milti.
- State `./data/antilink.json` me persist hota hai (restart ke baad bhi strikes bane rehte hain).

---

## 🚀 Render / Railway deploy

1. Repo upload / push karo.
2. **Build Command:** `npm install`  (ya kuch bhi — `node bot.js` khud install kar leta hai)
3. **Start Command:** `node bot.js`
4. Environment me kuch **bhi zaroori nahi** — deploy hone ke baad jo URL khulta hai
   (jaise `https://your-app.onrender.com`) usko kholo, **BOT_TOKEN paste karke
   "🚀 Bot ON karo"** daba do. Token `data/runtime.env` me save → restart par auto ON.
   (Chaho to env me `BOT_TOKEN` bhi de sakte ho, ya extra security ke liye `SETUP_PIN`.)
5. `PORT` platform khud inject karta hai; bot `0.0.0.0:PORT` par `/health` serve karta hai.
6. Sleep na ho, isliye `/health` ko **UptimeRobot** se 5 min monitor karo (free).

---

## 🧾 Commands

`menu` → 6 pages (Core, Name-Changer, Spam God, Target/Slide, Utilities, Songs/Fun),
`fmenu` = full menu, `fun` = fun & games.

Kuch notable: `.play .yt .song`, `.tts .voice`, `.ai .ask`, `.shayari`, `.roast`, `.love`,
`.rps`, `.ttt`, `.kick .promote .demote`, `.lock .mute`, `.tagall`, `.bc`, `.antilink`, `.welcome`.

---

## ⚠️ Legal / Safety

- Sirf **apne groups** me use karo. Group link-spam karna WhatsApp ke Terms ka violation hai
  aur number **ban** hone ka karan ban sakta hai.
- `data/`, `.env`, `store/` kabhi public repo me mat daalna (secrets lag jaate hain).
- Purana hardcoded Telegram token is code se **hata diya** hai — wo token abhi bhi
  public repo me pada hai, usse **BotFather se revoke/reenable** kar lena.
