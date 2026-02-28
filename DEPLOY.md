# Deploy Unicorn Fun Foundation to GitHub + Vercel

## Important: Use a Personal Access Token, not your password

**GitHub no longer accepts account passwords for Git.** You must use a **Personal Access Token (PAT)**.

1. Go to **GitHub → Settings → Developer settings → Personal access tokens** (or https://github.com/settings/tokens).
2. Generate a new token (classic) with scope **repo**.
3. Use that token instead of your password when Git asks for credentials.

**If you shared your GitHub password anywhere, change it now:** GitHub → Settings → Password.

---

## 1. Push to GitHub (username: 0bobcode)

1. **Create a new repo** on GitHub:
   - Go to https://github.com/new
   - Repository name: e.g. `unicorn-fun-foundation` (or any name you like)
   - Leave it empty (no README, no .gitignore).
   - Create repository.

2. **Push this project** (run in the project folder):

   ```bash
   git remote add origin https://github.com/0bobcode/YOUR-REPO-NAME.git
   git branch -M main
   git push -u origin main
   ```

   When prompted for **password**, paste your **Personal Access Token** (not your GitHub account password).

---

## 2. Deploy to Vercel

1. Go to **https://vercel.com** and sign in (with GitHub).
2. Click **Add New… → Project**.
3. **Import** the repo you just pushed (`0bobcode/unicorn-fun-foundation` or whatever you named it).
4. Vercel will use the repo’s `vercel.json`:
   - **Root Directory:** leave default (project root).
   - **Build Command:** `cd widget && npm ci && npm run build:site`
   - **Output Directory:** `widget/dist`
5. Click **Deploy**.

Your Unicorn Fun Foundation site will be live at a URL like `https://your-project.vercel.app`.

---

## 3. Lilly AI chat in production

The site on Vercel is **static**. The **Lilly AI chat** needs the **backend** (FastAPI + Ollama) to be running somewhere (e.g. Railway, Render, or a VPS). After you deploy the backend:

1. In the widget code (or via env), set the chat API to that backend URL.
2. Rebuild/redeploy the frontend so the chat bubble points to your live API.

For now, the site works without the chat; the bubble will show errors until the API URL is set and the backend is deployed.
