# 🔗 Resume URL Shortener — Render Ready

Deploy to Render in 4 steps. Only update your MongoDB URI.

---

## ⚡ Deploy in 4 steps

### Step 1 — Get a free MongoDB Atlas URI
1. Go to [mongodb.com/atlas](https://mongodb.com/atlas) → create free account
2. Create a **free M0 cluster** (any region)
3. **Database Access** → Add User → set username + password
4. **Network Access** → Add IP → `0.0.0.0/0` ← required, allows Render's dynamic IPs
5. **Connect** → Drivers → copy the connection string:
```
mongodb+srv://myuser:mypassword@cluster0.abc12.mongodb.net/urlshortener?retryWrites=true&w=majority
```

---

### Step 2 — Push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/YOUR_USERNAME/url-shortener.git
git push -u origin main
```
> `.env` is in `.gitignore` — it will NOT be pushed. Good.

---

### Step 3 — Create a Web Service on Render
1. Go to [render.com](https://render.com) → **New** → **Web Service**
2. Connect your GitHub repo
3. Render auto-detects Node.js. Confirm these settings:
   | Field | Value |
   |-------|-------|
   | **Build Command** | `npm install` |
   | **Start Command** | `npm start` |
   | **Instance Type** | Free |

---

### Step 4 — Add Environment Variables in Render
In your service dashboard → **Environment** tab → add:

| Key | Value |
|-----|-------|
| `MONGODB_URI` | `mongodb+srv://user:pass@cluster0.xxx.mongodb.net/urlshortener?...` |
| `BASE_URL` | `https://your-service-name.onrender.com` |

> ⚠ Do NOT set `PORT` — Render injects it automatically. Setting it manually can break the deploy.

Click **Save Changes** → Render will redeploy automatically.

---

## 🖥 Run locally

```bash
npm install
# Edit .env — paste your MONGODB_URI
npm run dev
```
Open http://localhost:3000

---

## 📁 File structure
```
url-shortener/
├── server.js          ← Express app with app.listen() (works on Render)
├── public/
│   ├── index.html     ← Dashboard UI
│   └── 404.html       ← Not-found page
├── render.yaml        ← Optional: Render Blueprint config
├── package.json
├── .env               ← Your secrets (never committed)
├── .gitignore
└── README.md
```

---

## ⚠ Free tier note
Render free tier **spins down after 15 minutes of inactivity**. The first request after sleep takes ~30 seconds. Upgrade to a paid instance ($7/mo) for always-on.

---

## 🌐 API reference

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/shorten` | Create short URL |
| `GET` | `/api/links` | List all links + click counts |
| `GET` | `/api/links/:code/stats` | Stats for one link |
| `DELETE` | `/api/links/:code` | Delete a link |
| `GET` | `/:code` | Redirect to original URL |
