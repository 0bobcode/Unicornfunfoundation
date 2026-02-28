# Lilly AI Website Chat Widget

**Unicorn Fun Foundation** — A modern, self-hosted conversational assistant that integrates into any website. It appears as a sleek, animated chat bubble in the bottom-right corner and delivers fast, intelligent responses powered by **Ollama** (locally hosted LLMs).

Built with **React (JSX)**, spring-based animations (**@react-spring/web**), and a **FastAPI** streaming backend. Fully containerized with **Docker** and **Docker Compose**.

---

## Features

- **Real-time streaming responses** (SSE)
- **Self-hosted LLM support** via Ollama
- **Modern React-based animated UI**
- **Clean, responsive design**
- **Containerized deployment** with Docker
- **Easy VM or GPU server deployment**
- **Persistent model storage**
- **Privacy-focused** — runs entirely under your control

---

## Quick Start

### 1. Run with Docker Compose

```bash
# Build and start backend + Ollama
docker compose up -d --build

# Pull a model (first time)
docker compose exec ollama ollama pull llama3.2
```

- **Unicorn Fun Foundation website:** http://localhost:8000 (homepage with Lilly AI embedded)  
- **API docs:** http://localhost:8000/docs  
- **Widget assets:** http://localhost:8000/static/

### 2. Embed on Your Website

Add this script to your site (e.g. Unicorn Fun Foundation), replacing the URL with your backend:

```html
<script
  src="https://your-chat-api.example.com/static/embed.js"
  data-api="https://your-chat-api.example.com"
></script>
```

For local testing:

```html
<script
  src="http://localhost:8000/static/embed.js"
  data-api="http://localhost:8000"
></script>
```

The chat bubble will appear in the bottom-right corner. CORS is configured so the widget can call your backend from any origin (restrict `CORS_ORIGINS` in production).

---

## Project Structure

```
├── backend/
│   ├── main.py          # FastAPI app, Ollama streaming, website + widget serve
│   ├── website/
│   │   └── index.html   # Unicorn Fun Foundation homepage (Lilly AI = foundation's AI)
│   ├── static/         # Built widget (from widget/dist)
│   ├── requirements.txt
│   └── Dockerfile
├── widget/
│   ├── src/
│   │   ├── embed.jsx    # IIFE entry for embed
│   │   ├── App.jsx      # Chat bubble + window, spring animations
│   │   ├── ChatWindow.jsx
│   │   ├── Bubble.jsx
│   │   ├── MessageList.jsx
│   │   ├── InputBar.jsx
│   │   └── styles.css
│   ├── public/
│   │   └── embed.js     # Loader script for sites
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## Development

### Backend (local)

```bash
cd backend
pip install -r requirements.txt
# Ensure Ollama is running (e.g. docker run -d -p 11434:11434 ollama/ollama)
export OLLAMA_HOST=http://localhost:11434
uvicorn main:app --reload --port 8000
```

### Widget / frontend (local)

With the **backend** already running on port 8000:

```bash
cd widget
npm install
npm run dev
```

Then open **http://localhost:5173** in your browser. The chat bubble runs with hot reload; `/api` requests are proxied to the backend, so no CORS setup is needed.

### Build widget only (for static hosting)

```bash
cd widget
npm ci
npm run build
# Output: dist/lilly-widget.js, dist/lilly-widget.css, dist/embed.js
```

---

## Configuration

Copy `.env.example` to `.env` and adjust:

| Variable        | Description                          | Default        |
|----------------|--------------------------------------|----------------|
| `OLLAMA_HOST`  | Ollama API URL                       | `http://localhost:11434` |
| `DEFAULT_MODEL`| Model name for chat                  | `llama3.2`     |
| `CORS_ORIGINS` | Allowed origins (comma-separated)   | `*`            |

---

## API

- `GET /api/health` — Health check and Ollama status  
- `GET /api/models` — List available Ollama models  
- `POST /api/chat` — Stream chat response (SSE). Body: `{ "message": "...", "model": "optional" }`

---

## Ideal For

- Personal websites  
- Startup landing pages  
- Educational platforms  
- AI-powered tools  
- Privacy-focused deployments  
- Developer portfolios  

**Lilly AI** is part of the **Unicorn Fun Foundation** and turns any website into an intelligent, interactive experience — fully controlled, customizable, and built for modern AI applications.
