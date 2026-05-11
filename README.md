# 🔥 TrendSense AI — Smart Trend Validation Platform

<div align="center">

![TrendSense AI](https://img.shields.io/badge/TrendSense-AI%20Powered-00c2d1?style=for-the-badge&logo=sparkles&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Vanilla JS](https://img.shields.io/badge/Built%20With-Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No Framework](https://img.shields.io/badge/Framework-None%20(raw%20power)-e8365d?style=for-the-badge)

> *Validate trends. Discover real value. Connect with top creators.*

**Built with 💜 by Team Syntax Squad**

[🚀 Live Demo](#) · [📸 Screenshots](#screenshots) · [🛠️ Setup](#setup) · [🤝 Contributing](#contributing)

</div>

---

## ✨ What is TrendSense AI?

TrendSense AI is a full-stack, AI-powered trend intelligence platform that helps:

- 🏢 **Companies** upload and get their products AI-scored for hype vs. real value
- 👤 **Users** browse trend-validated products filtered by budget and interest
- ⭐ **Influencers** register and get matched with brands based on AI-calculated engagement scores

No bloated frameworks. No backend server. Just clean, pure HTML/CSS/JS powered by Firebase Firestore — running entirely in the browser.

---

## 🧠 Core Features

### 🤖 AI Trend Scoring Engine
Every product uploaded gets an instant AI score out of 10, broken down into:
- **💰 Price Score** — is it worth the money?
- **🛠️ Utility Score** — actually useful or just aesthetics?
- **✨ Aesthetic Score** — does it *look* trendy?

Verdict: `WORTH IT 🔥` · `BALANCED ⚖️` · `OVERHYPED ❌`

### 🏢 Company Portal
- Register / Login as a brand
- Upload products with image, description, URL, and influencer review link
- Instant AI analysis with top 3 matched influencers by category
- Manage and delete your product catalogue

### 👤 User Portal
- Register / Login as a consumer
- Browse trend-validated products in your interest category (Fashion / Home Decor / Makeup)
- Filter by budget: Under ₹1000 · ₹1000–₹3000 · Above ₹3000
- Click any product to see full details + buy link + influencer review video

### ⭐ Influencer Hub
- Register as an influencer with your Instagram profile
- Categorized listings: Fashion · Home Decor · Makeup
- AI-calculated score based on follower count + engagement rate
- Edit / Delete influencer profiles with a ⋮ menu
- Preloaded with 7 real Indian influencers to seed the platform

### 📊 Live Platform Stats
- Real-time counters: Total Users · Companies · Influencers
- Clickable stat cards → expandable detail modals with delete controls

---

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES Modules) |
| Database | Firebase Firestore (NoSQL, real-time) |
| Storage | Client-side Base64 image compression (no Firebase Storage needed) |
| Auth | Custom email + password (stored in Firestore) |
| Fonts | Playfair Display · DM Sans (Google Fonts) |
| Video BG | Pexels free stock video |
| Hosting | Any static host (GitHub Pages, Vercel, Netlify) |

---

## 📁 Project Structure

```
trendsense-ai/
│
├── index.html          # The entire app — single file, zero dependencies
└── README.md           # You're reading it
```

Yes, it's a single-file app. No `node_modules`. No build step. No webpack config crying at 3am. Just open it and it works.

---

## 🚀 Setup

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/trendsense-ai.git
cd trendsense-ai
```

### 2. Set up Firebase

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable **Firestore Database** (start in test mode)
4. Copy your Firebase config and replace the `firebaseConfig` object in `index.html`:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 3. Set Firestore Rules (for development)

In Firebase Console → Firestore → Rules, paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

> ⚠️ This is for development only. Add proper auth rules before going to production.

### 4. Open the app

```bash
# Option A: just open the file
open index.html

# Option B: use a local server (recommended)
npx serve .
# or
python3 -m http.server 8080
```

---

## 📸 Screenshots

| Home | Company Dashboard | User Feed |
|---|---|---|
| *(hero + influencer strip + live stats)* | *(product upload + AI scoring)* | *(filtered product grid)* |

> Add your own screenshots here after deploying!

---

## 🌐 Deploy to GitHub Pages

1. Push your code to a GitHub repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://YOUR_USERNAME.github.io/trendsense-ai`

---

## 🤝 Contributing

Pull requests are welcome! Here's how:

```bash
git checkout -b feature/your-feature-name
# make your changes
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
# open a PR
```

---

## 🔮 Roadmap

- [ ] Real Firebase Authentication (email/password)
- [ ] Proper Firebase Storage for images
- [ ] Influencer DM / collab request system
- [ ] Trend graph over time (Chart.js)
- [ ] Admin dashboard for platform moderation
- [ ] PWA support (offline-first)

---

## 📜 License

MIT — do whatever you want with it, just give credit to **Team Syntax Squad** 🫶

---

<div align="center">

Made with 💜 by **Team Syntax Squad** · *"We code, we vibe, we trend."*

</div>