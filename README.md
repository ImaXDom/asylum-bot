# 🕊️ Sanctuary Embed Builder v3

Discord bot untuk Staff dengan Embed Builder berbasis Modal + Preview.

## Fitur
- `/embed` — buka form Embed Builder
- `/announce` — buka form Announcement Builder
- Preview sebelum mengirim
- Tombol Send / Edit / Cancel
- Title
- Description
- Footer
- Color
- Image URL
- `/say`
- `/clear`
- `/help`
- `/ping`
- Semua command Staff Only

## Install
```bash
npm install
```

Rename `.env.example` menjadi `.env`, lalu isi:
```env
TOKEN=TOKEN_BOT_KAMU
CLIENT_ID=CLIENT_ID_BOT_KAMU
GUILD_ID=ID_SERVER_KAMU
```

Deploy:
```bash
npm run deploy
```

Start:
```bash
npm start
```

## Permission
Staff ditentukan menggunakan permission:
`Manage Messages`

Bot membutuhkan:
- View Channels
- Send Messages
- Embed Links
- Manage Messages untuk `/clear`

Jangan bagikan TOKEN bot.
"# asylum-bot" 
