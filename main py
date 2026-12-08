
import json
import os
import re
import time
import html
import urllib.request
import urllib.error
from urllib.parse import urlparse, parse_qs
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PORT = int(os.environ.get("PORT", "8080"))

SOURCES = [
    "https://api.discordquest.com/api/quests",
]

DISCORD_QUESTS_URL = "https://discord.com/quest-home"
USER_AGENT = "Orb-Control/2.0"

CACHE = {"quests": [], "updated": 0, "error": None}
CACHE_SECONDS = 300


def request_json(url):
    req = urllib.request.Request(
        url,
        headers={
            "User-Agent": USER_AGENT,
            "Accept": "application/json",
        },
    )

    with urllib.request.urlopen(req, timeout=15) as response:
        content = response.read().decode("utf-8", errors="replace")
        return json.loads(content)


def find_quest_list(data):
    if isinstance(data, list):
        return data

    if isinstance(data, dict):
        for key in ("quests", "data", "results", "items", "campaigns"):
            value = data.get(key)

            if isinstance(value, list):
                return value

            if isinstance(value, dict):
                result = find_quest_list(value)
                if result:
                    return result

    return []


def get_value(item, names, default=None):
    if not isinstance(item, dict):
        return default

    for name in names:
        value = item.get(name)
        if value is not None and value != "":
            return value

    return default


def normalize_quest(item):
    if not isinstance(item, dict):
        return None

    quest_id = get_value(
        item,
        ("id", "quest_id", "questId", "campaign_id", "campaignId", "slug")
    )

    title = get_value(
        item,
        ("title", "name", "quest_name", "questName"),
        "Quest sem título"
    )

    description = get_value(
        item,
        ("description", "details", "summary"),
        "Sem descrição disponível."
    )

    image = get_value(
        item,
        ("image", "image_url", "imageUrl", "icon", "thumbnail")
    )

    link = get_value(
        item,
        ("url", "link", "quest_url", "questUrl")
    )

    orbs = get_value(
        item,
        ("orbs", "orb_reward", "orbReward", "reward_orbs"),
        0
    )

    region = get_value(
        item,
        ("region", "country", "regions", "countries"),
        "Não informado"
    )

    status = get_value(
        item,
        ("status", "state"),
        "Não informado"
    )

    requirements = get_value(
        item,
        ("requirements", "tasks", "activities", "steps"),
        []
    )

    if isinstance(orbs, str):
        match = re.search(r"\d+", orbs)
        orbs = int(match.group()) if match else 0

    try:
        orbs = int(orbs)
    except (ValueError, TypeError):
        orbs = 0

    if isinstance(requirements, str):
        requirements = [requirements]

    if not isinstance(requirements, list):
        requirements = []

    return {
        "id": str(quest_id or ""),
        "title": str(title),
        "description": str(description),
        "image": str(image or ""),
        "url": str(link or ""),
        "orbs": orbs,
        "region": str(region),
        "status": str(status),
        "requirements": requirements,
        "raw": item,
    }


def is_orb_quest(quest):
    if not quest:
        return False

    if quest["orbs"] > 0:
        return True

    raw = quest.get("raw", {})
    text = json.dumps(raw, ensure_ascii=False).lower()

    return "orb" in text or "orbs" in text


def load_quests(force=False):
    now = time.time()

    if (
        not force
        and CACHE["quests"]
        and now - CACHE["updated"] < CACHE_SECONDS
    ):
        return CACHE["quests"]

    errors = []

    for source in SOURCES:
        try:
            data = request_json(source)
            items = find_quest_list(data)

            if not items:
                errors.append("A fonte respondeu, mas não retornou uma lista reconhecida de campanhas.")
                continue

            quests = []

            for item in items:
                quest = normalize_quest(item)

                if quest and quest["id"] and is_orb_quest(quest):
                    quests.append(quest)

            CACHE["quests"] = quests
            CACHE["updated"] = now
            CACHE["error"] = None

            return quests

        except Exception as error:
            errors.append(str(error))

    CACHE["error"] = " | ".join(errors) or "Não foi possível consultar a fonte."

    # Não apaga dados anteriores quando a fonte falha.
    if CACHE["quests"]:
        return CACHE["quests"]

    return []


def verify_quest(quest_id):
    if not quest_id:
        return {
            "exists": False,
            "message": "ID da Quest não informado."
        }

    try:
        quests = load_quests(force=True)
    except Exception:
        quests = []

    for quest in quests:
        if quest["id"] == str(quest_id):
            return {
                "exists": True,
                "message": "A Quest foi encontrada novamente na fonte.",
                "quest": quest,
                "discord_url": safe_quest_url(quest.get("url"))
            }

    return {
        "exists": False,
        "message": (
            "A fonte não confirmou esta Quest. "
            "Ela pode ter expirado, sido removida ou a API pode estar indisponível."
        )
    }


def safe_quest_url(url):
    if not url:
        return DISCORD_QUESTS_URL

    try:
        parsed = urlparse(url)

        allowed = (
            parsed.scheme == "https"
            and (
                parsed.hostname == "discord.com"
                or parsed.hostname.endswith(".discord.com")
                or parsed.hostname == "discordquest.com"
                or parsed.hostname.endswith(".discordquest.com")
            )
        )

        if allowed:
            return url

    except Exception:
        pass

    return DISCORD_QUESTS_URL


PAGE = r"""<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d1b">
<title>Orb Control</title>

<style>
:root {
    color-scheme: dark;
    --bg: #080d1b;
    --panel: #111a2d;
    --panel2: #17233b;
    --blue: #3285ff;
    --cyan: #39d9ff;
    --text: #f1f5ff;
    --muted: #98a8c5;
    --green: #49dc9a;
    --red: #ff6578;
}

* { box-sizing: border-box; }

body {
    margin: 0;
    background:
        radial-gradient(circle at top right, #122a50 0, transparent 35%),
        var(--bg);
    color: var(--text);
    font-family: Arial, sans-serif;
    min-height: 100vh;
}

header {
    padding: 22px;
    border-bottom: 1px solid #263858;
    background: #080d1beF;
    position: sticky;
    top: 0;
    z-index: 5;
    backdrop-filter: blur(12px);
}

.header-inner {
    max-width: 1100px;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    flex-wrap: wrap;
}

.logo {
    font-size: 24px;
    font-weight: 900;
    letter-spacing: 1px;
}

.logo span { color: var(--cyan); }

main {
    max-width: 1100px;
    margin: auto;
    padding: 24px 16px 60px;
}

.hero {
    padding: 25px;
    background: linear-gradient(120deg, #14284a, #111a2d);
    border: 1px solid #29466f;
    border-radius: 18px;
    margin-bottom: 20px;
}

.hero h1 {
    margin: 0 0 8px;
    font-size: 27px;
}

.hero p {
    color: var(--muted);
    line-height: 1.5;
    margin-bottom: 0;
}

.toolbar {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin: 18px 0;
}

button, input {
    border-radius: 10px;
    font-size: 14px;
}

button {
    border: 0;
    padding: 12px 16px;
    background: var(--blue);
    color: white;
    font-weight: 700;
    cursor: pointer;
}

button:disabled {
    opacity: .5;
    cursor: wait;
}

button.secondary {
    background: #263958;
}

button.green {
    background: #147c59;
}

input {
    flex: 1;
    min-width: 160px;
    padding: 12px;
    border: 1px solid #304567;
    background: #101a2d;
    color: white;
}

.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    margin: 18px 0;
}

.stat {
    padding: 16px;
    background: var(--panel);
    border: 1px solid #263858;
    border-radius: 13px;
}

.stat strong {
    display: block;
    font-size: 24px;
    color: var(--cyan);
}

.stat small { color: var(--muted); }

#message {
    padding: 13px;
    border-radius: 10px;
    background: #14243c;
    color: var(--muted);
    margin: 14px 0;
    line-height: 1.5;
    white-space: pre-wrap;
}

#message.error {
    color: #ffb3bd;
    background: #351b2a;
}

#message.success {
    color: #9df5cb;
    background: #123328;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 15px;
}

.quest {
    overflow: hidden;
    border-radius: 15px;
    background: var(--panel);
    border: 1px solid #293c5e;
}

.quest img {
    width: 100%;
    height: 145px;
    object-fit: cover;
    background: #1a2943;
}

.quest-content { padding: 15px; }

.quest h3 {
    margin: 0 0 8px;
    font-size: 18px;
}

.quest p {
    color: var(--muted);
    line-height: 1.45;
    font-size: 13px;
}

.pills {
    display: flex;
    gap: 7px;
    flex-wrap: wrap;
    margin: 10px 0;
}

.pill {
    font-size: 11px;
    padding: 6px 9px;
    border-radius: 20px;
    background: #213653;
    color: #c8e8ff;
}

.actions {
    display: flex;
    gap: 8px;
    margin-top: 14px;
}

.actions button {
    flex: 1;
    padding: 10px 8px;
    font-size: 12px;
}

.empty {
    padding: 25px;
    text-align: center;
    color: var(--muted);
    background: var(--panel);
    border-radius: 14px;
    grid-column: 1 / -1;
}

footer {
    text-align: center;
    color: var(--muted);
    padding: 30px 15px;
    font-size: 12px;
}

@media(max-width: 550px) {
    .stats { grid-template-columns: 1fr 1fr; }
    .hero h1 { font-size: 22px; }
    .actions { flex-direction: column; }
}
</style>
</head>

<body>

<header>
    <div class="header-inner">
        <div class="logo">ORB <span>CONTROL</span></div>
        <button onclick="refreshQuests()">⟳ Atualizar campanhas</button>
    </div>
</header>

<main>

<section class="hero">
    <h1>Central de Quests</h1>
    <p>
        Encontre campanhas de Orbs, confira se elas continuam disponíveis
        e abra a Quest no Discord.
    </p>
</section>

<div class="stats">
    <div class="stat">
        <strong id="total">0</strong>
        <small>Quests encontradas</small>
    </div>
    <div class="stat">
        <strong id="orbTotal">0</strong>
        <small>Orbs identificados</small>
    </div>
    <div class="stat">
        <strong id="lastUpdate">--</strong>
        <small>Última atualização</small>
    </div>
</div>

<div class="toolbar">
    <input id="search" placeholder="Pesquisar Quest..." oninput="renderQuests()">
    <button class="secondary" onclick="refreshQuests()">Buscar novamente</button>
</div>

<div id="message">Conectando à fonte de campanhas...</div>

<section id="quests" class="grid">
    <div class="empty">Carregando campanhas...</div>
</section>

</main>

<footer>
    Orb Control · A verificação depende da disponibilidade da fonte pública.
    O progresso e o resgate são confirmados pelo Discord.
</footer>

<script>
let quests = [];

function showMessage(text, type = "") {
    const box = document.getElementById("message");
    box.textContent = text;
    box.className = type;
}

function safeText(value) {
    return String(value ?? "").replace(/[&<>"']/g, char => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#039;"
    })[char]);
}

async function api(path) {
    const response = await fetch(path, {cache: "no-store"});
    const data = await response.json();

    if (!response.ok) {
        throw new Error(data.error || "Erro na comunicação com o servidor.");
    }

    return data;
}

async function refreshQuests() {
    const buttons = document.querySelectorAll("button");
    buttons.forEach(button => button.disabled = true);

    showMessage("Consultando a fonte de campanhas...");

    try {
        const data = await api("/api/quests?refresh=1");

        quests = data.quests || [];

        document.getElementById("total").textContent = quests.length;

        const totalOrbs = quests.reduce(
            (sum, quest) => sum + (Number(quest.orbs) || 0), 0
        );

        document.getElementById("orbTotal").textContent = totalOrbs;

        document.getElementById("lastUpdate").textContent =
            data.updated ? new Date(data.updated * 1000).toLocaleTimeString() : "--";

        if (data.error) {
            showMessage(
                "A fonte apresentou um problema: " + data.error +
                "\nOs dados exibidos podem ser da última consulta bem-sucedida.",
                "error"
            );
        } else {
            showMessage("Consulta concluída. Campanhas recebidas da fonte.", "success");
        }

        renderQuests();

    } catch (error) {
        showMessage("Não foi possível atualizar: " + error.message, "error");
    } finally {
        buttons.forEach(button => button.disabled = false);
    }
}

function renderQuests() {
    const container = document.getElementById("quests");
    const term = document.getElementById("search").value.toLowerCase();

    const filtered = quests.filter(quest =>
        (quest.title + " " + quest.description + " " + quest.region)
            .toLowerCase().includes(term)
    );

    if (!filtered.length) {
        container.innerHTML =
            '<div class="empty">Nenhuma Quest correspondente foi encontrada.</div>';
        return;
    }

    container.innerHTML = filtered.map(quest => {
        const image = quest.image
            ? `<img src="${safeText(quest.image)}" alt="" onerror="this.style.display='none'">`
            : "";

        const id = safeText(quest.id);

        return `
        <article class="quest">
            ${image}
            <div class="quest-content">
                <h3>${safeText(quest.title)}</h3>
                <p>${safeText(quest.description)}</p>

                <div class="pills">
                    <span class="pill">${quest.orbs} Orbs</span>
                    <span class="pill">${safeText(quest.region)}</span>
                    <span class="pill">${safeText(quest.status)}</span>
                </div>

                <div class="actions">
                    <button class="secondary"
                        onclick="verifyQuest('${id}', this)">
                        Verificar
                    </button>

                    <button class="green"
                        onclick="openQuest('${id}', this)">
                        Verificar e abrir
                    </button>
                </div>
            </div>
        </article>`;
    }).join("");
}

async function verifyQuest(id, button) {
    button.disabled = true;
    button.textContent = "Verificando...";

    try {
        const result = await api("/api/verify?id=" + encodeURIComponent(id));

        if (result.exists) {
            showMessage(
                "Quest confirmada: " + result.quest.title +
                "\nEla foi encontrada novamente na fonte.",
                "success"
            );
        } else {
            showMessage(result.message, "error");
        }

    } catch (error) {
        showMessage("Falha na verificação: " + error.message, "error");
    } finally {
        button.disabled = false;
        button.textContent = "Verificar";
    }
}

async function openQuest(id, button) {
    button.disabled = true;
    button.textContent = "Confirmando...";

    try {
        const result = await api("/api/verify?id=" + encodeURIComponent(id));

        if (!result.exists) {
            showMessage(
                "Não foi possível confirmar a Quest. O Discord não será aberto como se ela estivesse disponível.\n" +
                result.message,
                "error"
            );
            return;
        }

        showMessage(
            "Quest confirmada na fonte.\nAbrindo a página oficial do Discord. " +
            "A conclusão da atividade precisa ser confirmada pelo próprio Discord.",
            "success"
        );

        const url = result.discord_url || "https://discord.com/quest-home";
        window.open(url, "_blank", "noopener,noreferrer");

    } catch (error) {
        showMessage("Não foi possível verificar a Quest: " + error.message, "error");
    } finally {
        button.disabled = false;
        button.textContent = "Verificar e abrir";
    }
}

refreshQuests();
</script>

</body>
</html>
"""


class Handler(BaseHTTPRequestHandler):

    def send_json(self, data, status=200):
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        parsed = urlparse(self.path)

        if parsed.path == "/":
            body = PAGE.encode("utf-8")

            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
            return

        if parsed.path == "/api/health":
            self.send_json({
                "status": "online",
                "application": "Orb Control",
                "time": int(time.time())
            })
            return

        if parsed.path == "/api/quests":
            params = parse_qs(parsed.query)
            force = params.get("refresh", ["0"])[0] == "1"

            quests = load_quests(force=force)

            self.send_json({
                "quests": [
                    {key: value for key, value in quest.items() if key != "raw"}
                    for quest in quests
                ],
                "count": len(quests),
                "updated": CACHE["updated"],
                "error": CACHE["error"]
            })
            return

        if parsed.path == "/api/verify":
            params = parse_qs(parsed.query)
            quest_id = params.get("id", [""])[0]

            result = verify_quest(quest_id)
            self.send_json(result)
            return

        self.send_json({"error": "Rota não encontrada."}, 404)

    def log_message(self, format, *args):
        print("[Orb Control]", format % args)


if __name__ == "__main__":
    server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)

    print("Orb Control iniciado na porta", PORT)

    server.serve_forever()
