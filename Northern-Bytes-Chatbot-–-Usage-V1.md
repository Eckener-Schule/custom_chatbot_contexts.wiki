# Usage — How to use the code

*Task‑oriented, GNOME/KDE‑style guide*

This chapter shows how to run the local stack, pull/build models, call the LLM from PHP, and rebuild the custom `wheely` model. It assumes the repository layout and files you provided.

---

## 1. Start the stack

**Goal:** Bring up all services (app, MariaDB, phpMyAdmin, Ollama).

```bash
# from the repository root
docker compose up -d --build
```

**What starts**

* **app** (`scrum-app`): PHP 8.3 + Apache (serves `/src`)
* **mariadb** (`mariadb-scrum`): database
* **phpmyadmin** (`phpmyadmin-scrum`): DB UI
* **ollama** (`ollama-scrum`): LLM server

> **Note:** Inter‑container networking uses service names. From PHP you reach Ollama at `http://ollama-scrum:11434` (no host port needed).

---

## 2. Install PHP dependencies

**Goal:** Install composer packages inside the app container.

```bash
./tools/exec.sh       # opens a shell in scrum-app
composer install
exit
```

Packages include `ardagnsrn/ollama-php` (Ollama client) and dev tooling.

---

## 3. Pull a base model (orca‑mini)

**Goal:** Ensure the default model exists in Ollama.

```bash
# quick helper
chmod +x ./tools/*
./tools/pull_model.sh orca-mini
```

or manually:

```bash
./tools/exec_ollama.sh
ollama pull orca-mini
exit
```

Models persist in `./models` (bind‑mounted to `/root/.ollama/models`).

---

## 4. Build the custom `wheely` model (from Modelfile)

**Goal:** Create a derivative model that bakes in the system prompt.

**Modelfile** (`/models/Modelfile`):

```text
FROM orca-mini:3b
PARAMETER temperature 1
SYSTEM """
Your name is Wheely, you are a chatbot dedicated to helping customers pick the correct Wheelbarrow...
"""
```

**Build it:**

```bash
./tools/exec_ollama.sh
ollama create wheely -f /root/.ollama/models/Modelfile
exit
```

Result: a local model named **`wheely`** available to the app.

---

## 5. Call the LLM from PHP (Completions API)

**Goal:** Render a page and print the model output.

File: `/src/index.php` (already provided)

```php
$client = \ArdaGnsrn\Ollama\Ollama::client('http://ollama-scrum:11434');
$completions = $client->completions()->create([
  'model'  => 'wheely',
  'prompt' => 'First 5 numbers of the Fibonacci sequence'
]);
echo $completions->response;
```

**Verify:**

* Open **[http://localhost:8080/src/](http://localhost:8080/src/)**
* You should see the Hello World header and the model’s answer.

> **Tip:** To switch the backend URL without code changes, set an env var in the container (e.g., `OLLAMA_BASE=http://ollama-scrum:11434`) and read it in code.

---

## 6. Rebuild `wheely` from a web form (dev‑only)

**Goal:** Update the system prompt without touching the file system manually.

File: `/src/update_model.php` provides a simple form:

1. Navigate to **[http://localhost:8080/src/update_model.php](http://localhost:8080/src/update_model.php)**
2. Paste your new **behavior** text and **Submit**
3. The page writes an updated `../models/Modelfile` and calls `ollama create wheely ...`

**Security & portability notes**

* The app container does **not** ship with the `ollama` binary. If `shell_exec('ollama ...')` fails, trigger the build via:

  * **Docker exec** from a CLI job, or
  * **Ollama HTTP API** (`POST /api/create`) from PHP (recommended for separation). Gate behind admin auth.

---

## 7. Use the helper scripts

**Goal:** Faster access to containers & models.

* **`./tools/exec.sh`** → shell into **scrum-app** (run composer, inspect logs, etc.)
* **`./tools/exec_ollama.sh`** → shell into **ollama-scrum** (manage models)
* **`./tools/pull_model.sh <model>`** → pull a model (e.g., `orca-mini`, `llama3.2`)

Make them executable once:

```bash
chmod +x ./tools/*
```

---

## 8. Database access

**Goal:** Inspect or change data with a UI.

* Open **phpMyAdmin** at **[http://localhost:8081/](http://localhost:8081)**
* Host: `mariadb`
  User: `root`
  Password: `root` (dev‑only)

Config lives at `/phpmyadmin/config.inc.php`.

---

## 9. Optional: Call Ollama via HTTP directly

**Goal:** Smoke‑test Ollama without PHP.

If you map host port to container **11434** (recommended):

```bash
curl -s http://localhost:11434/api/generate \
  -H 'Content-Type: application/json' \
  -d '{"model":"orca-mini","prompt":"Hello, who are you?","stream":false}'
```

If you insist on host **8082**, map it as `8082:11434` in `docker-compose.yml` and use `http://localhost:8082`.

---

## 10. Logs & troubleshooting

**App logs**

```bash
./tools/exec.sh
# Apache access/error logs
cat /var/log/apache2/access.log | tail -n 100
cat /var/log/apache2/error.log | tail -n 200
exit
```

**Container status**

```bash
docker compose ps
docker compose logs -f app ollama mariadb phpmyadmin
```

**Common issues**

* **Blank/slow response** → Model not pulled or `wheely` not created. Run §3 and §4.
* **Cannot reach Ollama** → Use `http://ollama-scrum:11434` inside containers; check port mapping if calling from host.
* **phpMyAdmin cannot connect** → Use host `mariadb`, creds `root/root`; ensure DB container is healthy.
* **`.htaccess` rewrite 404** → Rule redirects `/` to `/src/`. Ensure `/src` exists or adjust the rule.

---

## 11. Typical workflows

* **Change Wheely’s behavior** → Edit textarea in `/src/update_model.php` → Submit → `wheely` rebuilt → refresh `/src/`.
* **Try a different base model** → `./tools/pull_model.sh llama3.2` → update `FROM` line in `Modelfile` → rebuild `wheely`.
* **Point PHP to another Ollama host** → set `OLLAMA_BASE` env var and use it in client creation.

---

## 12. Quick checklist

* [ ] `docker compose up -d --build` completed
* [ ] `composer install` ran in `scrum-app`
* [ ] `orca-mini` pulled, `wheely` created
* [ ] `/src/` renders and prints a model response
* [ ] phpMyAdmin reachable on 8081