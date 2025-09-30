Version: v0.1 • Date: 2025‑09‑30

This **minimal guide** gets the project running locally in a few steps. All further chapters are marked as **TBD** (to be done).

---

## 1. What is this?

A modular **chatbot** for embedding into **WordPress** (block/shortcode). Local development uses **Docker + Compose**. The LLM is accessed via **Ollama**; the app uses **ollama‑php**. Default model: **orca‑mini**.

---

## 2. Requirements (minimal)

* **Docker Engine** & **Docker Compose**
* **Git**
* (optional) **Composer** — can be run inside the container
* Open ports **8080** (App) & **8081** (phpMyAdmin)

> For WordPress embedding (production later): WP **6.1+**, PHP **8.1+**, HTTPS — **TBD**

---

## 3. Getting Started (5‑minute setup)

```bash
# 1) Clone repository
git clone https://github.com/JoseEscauriza/Scrum_Project.git
cd Scrum_Project

# 2) Build & start containers (first run can take a while)
docker compose up -d --build

# 3) Make helper scripts executable
chmod +x ./tools/*

# 4) Pull the default model (orca-mini)
./tools/pull_model.sh orca-mini

# 5) Install PHP dependencies (inside the app container)
./tools/exec.sh
composer install
exit
```

**Check:**

* App: [http://localhost:8080/](http://localhost:8080)
* phpMyAdmin: [http://localhost:8081/](http://localhost:8081)

---

## 4. Function Test (LLM)

**A) From the app in PHP (example pattern):**

```php
$prompt = 'wie man prompts schreibt';
$completions = $ollamaClient->generate([
  'model' => 'orca-mini',
  'prompt' => $prompt,
  'stream' => false,
]);
echo $completions->response;
```

**B) Alternatively via HTTP inside the Ollama container:**

```bash
./tools/exec_ollama.sh
curl -s http://localhost:11434/api/generate \
  -H 'Content-Type: application/json' \
  -d '{"model":"orca-mini","prompt":"Hello, who are you?","stream":false}'
exit
```

> Tip: In the app you can set `OLLAMA_BASE` (e.g., `http://ollama-scrum:11434`).

---

## 5. WordPress Embedding (minimal)

**Status: TBD** – Plugin/block “NB Chatbot” with shortcode e.g.:

```
[nb_chatbot title="Questions?" profile="support"]
```

Config: Stage/Live, API key, default profile — **TBD**

---

## 6. To‑Be‑Done (chapter list)

* **Admin Console** (Health, Logs, Branding) — **TBD**
* **Behavior Profiles** & **Advice Rules** (next‑response hints) — **TBD**
* **Stage/Live switch** + health checks — **TBD**
* **Privacy (GDPR):** Export/Erase, Consent, Retention — **TBD**
* **Theming & i18n** (CSS variables, locale) — **TBD**
* **Metrics/KPIs** (TTFT, deflection, uptime) — **TBD**
* **Dual Licensing** (SBL vs. Enterprise) — **TBD**
* **Security Checklist** (API keys, CORS, TLS) — **TBD**
* **Release Notes** (Sprint 1/2) — **TBD**

---

## 7. Container Overview (orientation only)

* `scrum-app` – PHP/Apache (web)
* `ollama-scrum` – Ollama model runner (port 11434)
* `db` – MySQL
* `phpmyadmin` – DB web UI

Helpers:

* `./tools/exec.sh` → shell into **scrum-app**
* `./tools/exec_ollama.sh` → shell into **ollama-scrum**
* `./tools/pull_model.sh <model>` → pull a model (e.g., `orca-mini`)

---

## Appendix A – Retro (Sprint 1) – Action Items

* Re‑read the Scrum Guide (everyone) — [https://scrumguides.org/download.html](https://scrumguides.org/download.html)
* Clarify communication channels (Jordan) — wiki to follow
* Schedule Scrum ceremonies at project start (Jordan)
* Clarify & tighten task descriptions (POs)
* Rework setup process; prepare **Stage & Live**
* Team up/pair to reduce knowledge gaps
* Invite customer to GitHub & provide wiki access