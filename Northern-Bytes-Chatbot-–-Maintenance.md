<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Maintenance — Keep it running &amp; adapt it</h1>
<p><em>Task‑oriented, GNOME/KDE‑style. Audience: customer’s developers/ops after handover.</em></p>
<hr>
<h2>1) Ownership &amp; scope</h2>
<p>You maintain a local Docker stack (PHP/Apache app, MariaDB, phpMyAdmin, Ollama). The chatbot talks to Ollama via the <strong>ollama‑php</strong> client. A custom derivative model <strong><code inline="">wheely</code></strong> is built from <strong><code inline="">orca-mini:3b</code></strong> using a <code inline="">Modelfile</code>.</p>
<p><strong>You will typically change:</strong></p>
<ul>
<li>
<p><strong>Behavior &amp; parameters</strong> → <code inline="">/models/Modelfile</code> (and rebuild).</p>
</li>
<li>
<p><strong>Model name</strong> used by the app → <code inline="">/src/index.php</code> (and any callers).</p>
</li>
<li>
<p><strong>Model‑rebuild UI (dev‑only)</strong> → <code inline="">/src/update_model.php</code>.</p>
</li>
<li>
<p><strong>Ollama endpoint</strong> → environment var or in code.</p>
</li>
<li>
<p><strong>Dependencies</strong> → <code inline="">composer.json</code> / <code inline="">composer.lock</code>.</p>
</li>
<li>
<p><strong>Container base versions &amp; ports</strong> → <code inline="">docker-compose.yml</code>, <code inline="">Dockerfile</code>.</p>
</li>
</ul>
<hr>
<h2>2) Configuration &amp; secrets</h2>
<p>Use env vars rather than hard‑coding values.</p>
<p><strong>Recommended <code inline="">.env</code> (dev example):</strong></p>
<pre><code class="language-env">APP_ENV=dev
OLLAMA_BASE=http://ollama-scrum:11434
DB_HOST=mariadb
DB_NAME=scrum_project
DB_USER=root
DB_PASS=root
</code></pre>
<p><em>(Compose can interpolate these with <code inline="">${VAR}</code>. For production, do <strong>not</strong> commit <code inline="">.env</code>.)</em></p>
<p><strong>Where they apply:</strong></p>
<ul>
<li>
<p><strong>PHP</strong>: read <code inline="">OLLAMA_BASE</code> when creating the client.</p>
</li>
<li>
<p><strong>DB</strong>: if your app later connects directly, read <code inline="">DB_*</code> vars.</p>
</li>
</ul>
<hr>
<h2>3) LLM model lifecycle</h2>
<h3>3.1 Pull or upgrade base models</h3>
<pre><code class="language-bash">./tools/exec_ollama.sh
ollama pull orca-mini         # update to latest orca-mini
echo "Available models:"; ollama list
exit
</code></pre>
<h3>3.2 Edit behavior &amp; parameters</h3>
<p>File: <code inline="">/models/Modelfile</code></p>
<pre><code class="language-text">FROM orca-mini:3b
PARAMETER temperature 1
SYSTEM """
Your name is Wheely ...
"""
</code></pre>
<p><strong>Guidelines</strong></p>
<ul>
<li>
<p>Keep <code inline="">SYSTEM</code> concise and deterministic.</p>
</li>
<li>
<p>Tune <code inline="">PARAMETER</code> values (<code inline="">temperature</code>, <code inline="">top_p</code>, <code inline="">repeat_penalty</code>) sparingly.</p>
</li>
</ul>
<h3>3.3 Rebuild the derivative model</h3>
<pre><code class="language-bash">./tools/exec_ollama.sh
ollama create wheely -f /root/.ollama/models/Modelfile
exit
</code></pre>
<blockquote>
<p>Result: model <strong>wheely</strong> appears in <code inline="">ollama list</code> and is immediately usable by the app.</p>
</blockquote>
<h3>3.4 Rename or switch models</h3>
<ul>
<li>
<p><strong>Rename derivative</strong>: build with another name, e.g. <code inline="">ollama create nb-support -f ...</code>, then update <code inline="">/src/index.php</code> model to <code inline="">nb-support</code>.</p>
</li>
<li>
<p><strong>Switch base</strong>: change <code inline="">FROM</code> to e.g. <code inline="">llama3.2</code> in <code inline="">Modelfile</code>, then rebuild. Test latency &amp; quality.</p>
</li>
</ul>
<h3>3.5 (Optional) Rebuild via HTTP instead of shell</h3>
<p>For cleaner container separation, use the Ollama HTTP API from PHP:</p>
<pre><code class="language-php">use GuzzleHttp\Client;
$http = new Client(['base_uri' =&gt; getenv('OLLAMA_BASE') ?: 'http://ollama-scrum:11434', 'timeout' =&gt; 120]);
$modelfile = file_get_contents(__DIR__.'/../models/Modelfile');
$http-&gt;post('/api/create', ['json' =&gt; ['name' =&gt; 'wheely', 'modelfile' =&gt; $modelfile]]);
</code></pre>
<p>Secure behind admin auth; do not expose publicly.</p>
<hr>
<h2>4) Application code adjustments</h2>
<h3>4.1 Change the endpoint</h3>
<pre><code class="language-php">$base = getenv('OLLAMA_BASE') ?: 'http://ollama-scrum:11434';
$client = \ArdaGnsrn\Ollama\Ollama::client($base);
</code></pre>
<h3>4.2 Switch API style (Completions → Chat)</h3>
<pre><code class="language-php">$chat = $client-&gt;chat()-&gt;create([
  'model' =&gt; 'wheely',
  'messages' =&gt; [
    ['role' =&gt; 'system', 'content' =&gt; 'You are Wheely ...'],
    ['role' =&gt; 'user', 'content' =&gt; 'Which wheelbarrow for garden soil?']
  ],
]);
echo $chat-&gt;message-&gt;content ?? '';
</code></pre>
<h3>4.3 Timeouts &amp; error handling (pattern)</h3>
<p>Wrap calls and surface meaningful errors:</p>
<pre><code class="language-php">try {
  $res = $client-&gt;completions()-&gt;create(['model'=&gt;'wheely','prompt'=&gt;$p,'stream'=&gt;false]);
  echo $res-&gt;response;
} catch (\Throwable $e) {
  http_response_code(502);
  echo 'LLM unavailable. Please try again later.'; // avoid leaking stack traces
}
</code></pre>
<h3>4.4 Format &amp; post‑process responses</h3>
<p>Add light formatting (e.g., split by bullets, strip code fences) before rendering. Keep it server‑side for predictable output.</p>
<hr>
<h2>5) Container upkeep</h2>
<h3>5.1 Update images</h3>
<pre><code class="language-bash">docker compose pull &amp;&amp; docker compose up -d
</code></pre>
<p>Check release notes for <code inline="">php:8.3-apache</code>, <code inline="">mariadb</code>, <code inline="">phpmyadmin</code>, <code inline="">ollama</code> before major bumps.</p>
<h3>5.2 Health checks (add to compose)</h3>
<pre><code class="language-yaml">services:
  app:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/"]
      interval: 30s
      timeout: 5s
      retries: 3
  ollama:
    ports:
      - "11434:11434"   # recommended mapping
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:11434/api/tags"]
      interval: 30s
      timeout: 5s
      retries: 3
</code></pre>
<h3>5.3 Logs</h3>
<pre><code class="language-bash">docker compose logs -f app ollama mariadb phpmyadmin
# inside app
./tools/exec.sh &amp;&amp; tail -f /var/log/apache2/error.log
</code></pre>
<hr>
<h2>6) Database: backup &amp; restore</h2>
<h3>6.1 Backup (mysqldump)</h3>
<pre><code class="language-bash">docker exec -i mariadb-scrum mysqldump -uroot -proot scrum_project &gt; backup_$(date +%F).sql
</code></pre>
<h3>6.2 Restore</h3>
<pre><code class="language-bash">cat backup.sql | docker exec -i mariadb-scrum mysql -uroot -proot scrum_project
</code></pre>
<blockquote>
<p>For production: use a non‑root DB user and scheduled backups (cron or CI).</p>
</blockquote>
<hr>
<h2>7) Security hardening (pre‑production)</h2>
<ul>
<li>
<p><strong>Remove dev tools</strong>: drop <code inline="">phpmyadmin</code> service and <code inline="">/src/update_model.php</code> from deploy images.</p>
</li>
<li>
<p><strong>Credentials</strong>: replace <code inline="">root/root</code>; store secrets via env/secret manager.</p>
</li>
<li>
<p><strong>Network</strong>: restrict exposed ports; only publish what’s needed. Keep Ollama private to the app network if possible.</p>
</li>
<li>
<p><strong>Composer</strong>: lock versions; commit <code inline="">composer.lock</code> for reproducible builds.</p>
</li>
<li>
<p><strong>Headers</strong>: add basic security headers in Apache (HSTS, X‑Content‑Type‑Options, Referrer‑Policy).</p>
</li>
<li>
<p><strong>Input</strong>: sanitize any user‑provided content sent to the LLM; filter PII where applicable.</p>
</li>
</ul>
<hr>
<h2>8) Adapting the solution (what to change for specifics)</h2>
<p><strong>Change behavior/tone</strong> → edit <code inline="">/models/Modelfile</code> → rebuild (3.3).</p>
<p><strong>Use a different model</strong> → <code inline="">ollama pull &lt;model&gt;</code> → update <code inline="">FROM</code> in <code inline="">Modelfile</code> → rebuild → update <code inline="">/src/index.php</code> model name if changed.</p>
<p><strong>Point to a remote Ollama</strong> → set <code inline="">OLLAMA_BASE=http://&lt;host&gt;:11434</code> and restart <code inline="">app</code> container.</p>
<p><strong>Rename the project model</strong> → build <code inline="">ollama create &lt;newname&gt; -f ...</code> → set <code inline="">'model' =&gt; '&lt;newname&gt;'</code> in all PHP calls.</p>
<p><strong>Switch from Completions to Chat</strong> → follow 4.2; migrate prompts accordingly.</p>
<p><strong>Add streaming</strong> → use the client with <code inline="">stream =&gt; true</code> and flush output chunks to the browser (Server‑Sent Events or chunked responses).</p>
<p><strong>Harden ports</strong> → map Ollama as <code inline="">11434:11434</code> (or keep internal only), and expose only port <strong>8080</strong> for the app.</p>
<hr>
<h2>9) Runbooks</h2>
<p><strong>Restart everything</strong></p>
<pre><code class="language-bash">docker compose down &amp;&amp; docker compose up -d --build
</code></pre>
<p><strong>Restart one service</strong></p>
<pre><code class="language-bash">docker compose restart app
</code></pre>
<p><strong>Prune old images/volumes (careful!)</strong></p>
<pre><code class="language-bash">docker system prune -f
</code></pre>
<hr>
<h2>10) Troubleshooting quick table</h2>

Symptom | Likely cause | Fix
-- | -- | --
502 from app | Ollama not reachable | Use http://ollama-scrum:11434; check compose mapping; docker compose logs ollama
Model not found | wheely not created | Build with ollama create wheely -f ...; verify ollama list
phpMyAdmin cannot log in | Wrong host/user | Host mariadb, user root, pass root (dev). Change in prod
App shows 404 at / | .htaccess rewrite to /src/ | Ensure /src exists or change rule
Composer errors | Memory/timeouts | Run inside container; set COMPOSER_MEMORY_LIMIT=-1 temporarily


<hr>
<h2>11) Checklist before a release</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">composer install</code> clean; lockfile committed</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <code inline="">ollama list</code> shows target model (e.g., <code inline="">wheely</code>)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Env vars set (<code inline="">OLLAMA_BASE</code>, DB creds)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Dev‑only endpoints removed/secured</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Backups tested; health checks green</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>