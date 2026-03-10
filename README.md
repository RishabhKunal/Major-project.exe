# 🤖 COREBOT — IT Helpdesk AI

A full-stack AI-powered IT Helpdesk chatbot with a premium dark-tech UI.

---

## 📁 Project Structure

```
corebot-project/
├── index.html
├── vite.config.js
├── package.json
├── .env                        ← Add your API key here
├── server/
│   ├── index.js                ← Express API proxy (Node backend)
│   └── package.json
└── src/
    ├── main.jsx
    ├── App.jsx                 ← Root component + layout
    ├── constants.js            ← All shared data & helpers
    └── components/
        ├── Shared.jsx          ← Badge, StatusDot, TypingDots
        ├── ChatView.jsx        ← AI Chat tab
        ├── DashboardView.jsx   ← Dashboard tab
        ├── TicketsView.jsx     ← My Tickets tab
        ├── KBView.jsx          ← Knowledge Base tab
        ├── SystemStatusView.jsx← System Status tab
        ├── ProfileView.jsx     ← My Profile tab
        └── SettingsView.jsx    ← Settings tab
```

---

## 🚀 Setup & Run (Step by Step)

### 1. Install frontend dependencies
```bash
npm install
```

### 2. Install server dependencies
```bash
cd server
npm install
cd ..
```

### 3. Add your Anthropic API Key
Open `.env` and replace the placeholder:
```
ANTHROPIC_API_KEY=your_api_key_here
```
Get your key from: https://console.anthropic.com/

### 4. Run both servers together
```bash
npm run start
```

This starts:
- **React frontend** at → http://localhost:5173
- **Express backend** at → http://localhost:3001

### Or run them separately:
```bash
# Terminal 1 — Backend
node server/index.js

# Terminal 2 — Frontend
npm run dev
```

---

## 🖥️ Open in Chrome
Navigate to: **http://localhost:5173**

---

## ✨ Features
| Tab | Description |
|-----|-------------|
| 💬 AI Chat | Live COREBOT AI chat powered by Claude |
| ⬡ Dashboard | Stats, recent tickets, quick actions |
| 🎫 My Tickets | Filter & view support tickets |
| 📚 Knowledge Base | Searchable help articles |
| 📡 System Status | Real-time service health |
| 👤 My Profile | Editable user profile & security |
| ⚙️ Settings | Notification, security & appearance toggles |

---

## 🔧 Tech Stack
- **Frontend**: React 18 + Vite
- **Backend**: Node.js + Express
- **AI**: Anthropic Claude (claude-sonnet-4-20250514)
- **Styling**: Inline CSS with Google Fonts (Exo 2 + Space Mono)
