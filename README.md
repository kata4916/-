<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Цепочка фактов — в стиле Мао Мао</title>
<style>
  :root {
    --bg: #1a1410;
    --panel: #241c15;
    --panel-2: #2e241a;
    --border: #4a3a28;
    --gold: #d4a24e;
    --gold-dim: #9c7536;
    --text: #e8dccb;
    --text-dim: #b8a892;
    --green: #7ba86b;
    --red: #c05a4a;
    --blue: #6a9bd4;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: "Georgia", "Times New Roman", serif;
    background:
      radial-gradient(circle at 20% 0%, #2a2018 0%, transparent 60%),
      radial-gradient(circle at 80% 100%, #241a12 0%, transparent 60%),
      var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 16px;
  }
  .wrap { max-width: 1100px; margin: 0 auto; }
  h1 {
    text-align: center;
    font-size: 28px;
    color: var(--gold);
    letter-spacing: 2px;
    margin: 8px 0 4px;
    text-shadow: 0 0 12px rgba(212,162,78,0.4);
  }
  .subtitle {
    text-align: center;
    color: var(--text-dim);
    font-style: italic;
    margin-bottom: 20px;
    font-size: 14px;
  }
  .layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
  }
  @media (max-width: 760px) {
    .layout { grid-template-columns: 1fr; }
  }
  .panel {
    background: linear-gradient(180deg, var(--panel), var(--panel-2));
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.4);
  }
  .panel h2 {
    margin: 0 0 12px;
    font-size: 16px;
    color: var(--gold);
    letter-spacing: 1px;
    border-bottom: 1px solid var(--border);
    padding-bottom: 8px;
  }
  label { display: block; font-size: 13px; color: var(--text-dim); margin-bottom: 4px; }
  input, select {
    width: 100%;
    padding: 8px 10px;
    background: #1a130d;
    border: 1px solid var(--border);
    border-radius: 6px;
    color: var(--text);
    font-family: inherit;
    font-size: 14px;
    margin-bottom: 10px;
  }
  input:focus, select:focus {
    outline: none;
    border-color: var(--gold);
    box-shadow: 0 0 0 2px rgba(212,162,78,0.2);
  }
  .row { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; }
  .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  button {
    padding: 10px 14px;
    background: linear-gradient(180deg, #3a2c1e, #2a1f14);
    border: 1px solid var(--gold-dim);
    border-radius: 6px;
    color: var(--gold);
    font-family: inherit;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.15s;
    letter-spacing: 0.5px;
  }
  button:hover {
    background: linear-gradient(180deg, #4a3826, #3a2c1e);
    border-color: var(--gold);
    box-shadow: 0 0 10px rgba(212,162,78,0.3);
  }
  button:active { transform: translateY(1px); }
  button.full { width: 100%; margin-top: 4px; }
  button.small { padding: 6px 10px; font-size: 12px; }
  .btn-row { display: flex; gap: 8px; flex-wrap: wrap; }
  .btn-row > button { flex: 1; min-width: 120px; }

  .facts {
    max-height: 320px;
    overflow-y: auto;
    font-size: 13px;
    line-height: 1.6;
  }
  .fact {
    padding: 6px 10px;
    background: rgba(0,0,0,0.25);
    border-left: 3px solid var(--gold-dim);
    border-radius: 4px;
    margin-bottom: 5px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
  }
  .fact .txt { flex: 1; word-break: break-word; }
  .fact .rel { color: var(--gold); font-style: italic; }
  .fact .del {
    background: none; border: none; color: var(--red);
    cursor: pointer; font-size: 16px; padding: 0 4px; opacity: 0.6;
  }
  .fact .del:hover { opacity: 1; }

  .chain {
    font-size: 14px;
    line-height: 1.8;
    margin-top: 8px;
  }
  .chain .step {
    padding: 8px 12px;
    background: rgba(106,155,212,0.08);
    border-left: 3px solid var(--blue);
    border-radius: 4px;
    margin-bottom: 6px;
  }
  .chain .step .num { color: var(--blue); font-weight: bold; margin-right: 6px; }
  .chain .arrow { color: var(--gold); font-style: italic; }

  .msg {
    padding: 8px 12px;
    border-radius: 6px;
    margin-top: 8px;
    font-size: 13px;
  }
  .msg.ok { background: rgba(123,168,107,0.15); border: 1px solid var(--green); color: var(--green); }
  .msg.err { background: rgba(192,90,74,0.15); border: 1px solid var(--red); color: var(--red); }
  .msg.info { background: rgba(212,162,78,0.1); border: 1px solid var(--gold-dim); color: var(--gold); }

  .empty { color: var(--text-dim); font-style: italic; font-size: 13px; text-align: center; padding: 20px; }

  .stats {
    display: flex;
    justify-content: space-around;
    margin-top: 10px;
    padding-top: 10px;
    border-top: 1px solid var(--border);
    font-size: 12px;
    color: var(--text-dim);
  }
  .stats span b { color: var(--gold); }

  .hint {
    font-size: 12px;
    color: var(--text-dim);
    font-style: italic;
    margin-top: 6px;
  }
  ::-webkit-scrollbar { width: 8px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
  ::-webkit-scrollbar-thumb:hover { background: var(--gold-dim); }
</style>
</head>
<body>
<div class="wrap">
  <h1>🌸 Цепочка фактов</h1>
  <div class="subtitle">Блокнот в стиле Мао Мао — собери улики и свяжи их в цепь</div>

  <div class="layout">
    <!-- ЛЕВАЯ КОЛОНКА -->
    <div>
      <div class="panel">
        <h2>📒 Добавить факт</h2>
        <div class="row">
          <div>
            <label>Субъект</label>
            <input id="subj" placeholder="наложница" list="subjList">
          </div>
          <div>
            <label>Отношение</label>
            <input id="rel" placeholder="использует" list="relList">
          </div>
          <div>
            <label>Объект</label>
            <input id="obj" placeholder="пудра" list="objList">
          </div>
        </div>
        <datalist id="subjList"></datalist>
        <datalist id="relList"></datalist>
        <datalist id="objList"></datalist>
        <button class="full" onclick="addFact()">➕ Добавить в блокнот</button>
        <div id="addMsg"></div>
        <div class="hint">Пример: наложница — использует → пудра</div>
      </div>

      <div class="panel" style="margin-top:16px;">
        <h2>🔗 Найти цепочку</h2>
        <div class="row-2">
          <div>
            <label>От</label>
            <input id="from" placeholder="наложница" list="subjList">
          </div>
          <div>
            <label>До</label>
            <input id="to" placeholder="изменение цвета кожи" list="subjList">
          </div>
        </div>
        <button class="full" onclick="findChain()">🔍 Показать путь</button>
        <div id="chainResult"></div>
      </div>

      <div class="panel" style="margin-top:16px;">
        <h2>🛠 Инструменты</h2>
        <div class="btn-row">
          <button onclick="inferTransitive()">✨ Вывести новые</button>
          <button onclick="randomFact()">💡 Случайный</button>
        </div>
        <div class="btn-row" style="margin-top:8px;">
          <button onclick="loadDemo()">📜 Загрузить дело</button>
          <button onclick="clearAll()" style="border-color:var(--red); color:var(--red);">🗑 Очистить</button>
        </div>
        <div id="toolMsg"></div>
      </div>
    </div>

    <!-- ПРАВАЯ КОЛОНКА -->
    <div class="panel">
      <h2>📖 Блокнот улик</h2>
      <div id="factsList" class="facts"></div>
      <div class="stats">
        <span>Фактов: <b id="count">0</b></span>
        <span>Связей: <b id="pairs">0</b></span>
      </div>
    </div>
  </div>
</div>

<script>
// ============ СОСТОЯНИЕ ============
let facts = [];
const STORAGE_KEY = "factChainGame.v1";

const DEMO_FACTS = [
  ["пудра", "содержит", "свинец"],
  ["свинец", "вызывает", "отравление"],
  ["отравление", "проявляется как", "изменение цвета кожи"],
  ["наложница", "использует", "пудра"],
  ["наложница", "пьёт", "чай"],
  ["чай", "подаётся в", "посуда"],
  ["посуда", "хранится в", "кладовая"],
  ["кладовая", "доступна", "дежурный"],
  ["служанка", "приносит", "чай"],
  ["дежурный", "обслуживает", "наложница"],
];

function save() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(facts)); } catch(e) {}
}
function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) facts = JSON.parse(raw);
  } catch(e) { facts = []; }
}

function norm(x) { return x.trim().toLowerCase(); }
function factKey(f) { return f.s + "|||" + f.r + "|||" + f.o; }

function msg(elId, text, type) {
  const el = document.getElementById(elId);
  el.innerHTML = text ? `<div class="msg ${type||'info'}">${text}</div>` : "";
}

function allEntities() {
  const set = new Set();
  facts.forEach(f => { set.add(f.s); set.add(f.o); });
  return [...set].sort();
}
function allRelations() {
  return [...new Set(facts.map(f => f.r))].sort();
}

function render() {
  const list = document.getElementById("factsList");
  if (facts.length === 0) {
    list.innerHTML = '<div class="empty">Блокнот пуст. Добавьте первый факт или загрузите дело.</div>';
  } else {
    list.innerHTML = facts.map((f, i) => `
      <div class="fact">
        <span class="txt"><b>${escapeHtml(f.s)}</b> <span class="rel">—${escapeHtml(f.r)}→</span> <b>${escapeHtml(f.o)}</b></span>
        <button class="del" title="Удалить" onclick="deleteFact(${i})">✕</button>
      </div>
    `).join("");
  }

  document.getElementById("count").textContent = facts.length;
  document.getElementById("pairs").textContent = allEntities().length;

  const ents = allEntities();
  const rels = allRelations();
  fillDatalist("subjList", ents);
  fillDatalist("objList", ents);
  fillDatalist("relList", rels);

  save();
}

function fillDatalist(id, arr) {
  document.getElementById(id).innerHTML =
    arr.map(x => `<option value="${escapeHtml(x)}">`).join("");
}

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, c => (
    {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]
  ));
}

function addFact(s, r, o) {
  let subj, rel, obj;
  if (s !== undefined) { subj = s; rel = r; obj = o; }
  else {
    subj = document.getElementById("subj").value;
    rel  = document.getElementById("rel").value;
    obj  = document.getElementById("obj").value;
  }
  subj = norm(subj); rel = norm(rel); obj = norm(obj);
  if (!subj || !rel || !obj) {
    msg("addMsg", "⚠️ Заполните все три поля.", "err");
    return;
  }
  const f = { s: subj, r: rel, o: obj };
  if (facts.some(x => factKey(x) === factKey(f))) {
    msg("addMsg", "⚠️ Такой факт уже есть в блокноте.", "err");
    return;
  }
  facts.push(f);
  render();
  msg("addMsg", `✅ Добавлено: <b>${escapeHtml(subj)}</b> —${escapeHtml(rel)}→ <b>${escapeHtml(obj)}</b>`, "ok");
  if (s === undefined) {
    document.getElementById("subj").value = "";
    document.getElementById("rel").value = "";
    document.getElementById("obj").value = "";
  }
}

function deleteFact(i) {
  facts.splice(i, 1);
  render();
  msg("addMsg", "");
  document.getElementById("chainResult").innerHTML = "";
}

function inferTransitive() {
  const existing = new Set(facts.map(factKey));
  const newFacts = [];
  for (const f1 of facts) {
    for (const f2 of facts) {
      if (f1.o === f2.s && f1.r === f2.r) {
        const cand = { s: f1.s, r: f1.r, o: f2.o };
        const k = factKey(cand);
        if (!existing.has(k) && cand.s !== cand.o) {
          existing.add(k);
          newFacts.push(cand);
        }
      }
    }
  }
  if (newFacts.length === 0) {
    msg("toolMsg", "🤔 Новых фактов по транзитивности не появилось.", "info");
    return;
  }
  facts.push(...newFacts);
  render();
  msg("toolMsg",
    `🔍 Выведено ${newFacts.length} новых фактов:<br>` +
    newFacts.map(f =>
      `• <b>${escapeHtml(f.s)}</b> —${escapeHtml(f.r)}→ <b>${escapeHtml(f.o)}</b>`
    ).join("<br>"),
    "ok");
}

function findChain() {
  const start = norm(document.getElementById("from").value);
  const end   = norm(document.getElementById("to").value);
  const box   = document.getElementById("chainResult");

  if (!start || !end) {
    box.innerHTML = '<div class="msg err">⚠️ Введите начальный и конечный пункт.</div>';
    return;
  }
  if (start === end) {
    box.innerHTML = '<div class="msg info">🔁 Это один и тот же пункт.</div>';
    return;
  }

  const graph = {};
  facts.forEach(f => {
    (graph[f.s] = graph[f.s] || []).push({ next: f.o, rel: f.r });
  });

  const queue = [[start, []]];
  const visited = new Set([start]);
  let found = null;

  while (queue.length && !found) {
    const [node, path] = queue.shift();
    for (const edge of (graph[node] || [])) {
      if (visited.has(edge.next)) continue;
      const newPath = [...path, { from: node, rel: edge.rel, to: edge.next }];
      if (edge.next === end) { found = newPath; break; }
      visited.add(edge.next);
      queue.push([edge.next, newPath]);
    }
  }

  if (!found) {
    box.innerHTML = `<div class="msg err">❌ Цепочка от «${escapeHtml(start)}» до «${escapeHtml(end)}» не найдена.<br><span style="color:var(--text-dim);font-size:12px;">Попробуйте добавить недостающие факты или «Вывести новые».</span></div>`;
    return;
  }

  box.innerHTML = `
    <div class="chain">
      <div style="color:var(--blue);margin-bottom:6px;">🧩 Найдено ${found.length} шаг(ов):</div>
      ${found.map((st, i) => `
        <div class="step">
          <span class="num">${i+1}.</span>
          <b>${escapeHtml(st.from)}</b>
          <span class="arrow">—${escapeHtml(st.rel)}→</span>
          <b>${escapeHtml(st.to)}</b>
        </div>
      `).join("")}
      <div class="msg ok">🎯 Вывод: <b>${escapeHtml(start)}</b> связан(а) с <b>${escapeHtml(end)}</b>.</div>
    </div>
  `;
}

function randomFact() {
  const templates = DEMO_FACTS;
  const pool = templates.filter(t => {
    const f = { s: t[0], r: t[1], o: t[2] };
    return !facts.some(x => factKey(x) === factKey(f));
  });
  if (pool.length === 0) {
    msg("toolMsg", "💡 Все факты из демо-базы уже в блокноте.", "info");
    return;
  }
  const t = pool[Math.floor(Math.random() * pool.length)];
  addFact(t[0], t[1], t[2]);
  msg("toolMsg", `💡 Озарение: <b>${escapeHtml(t[0])}</b> —${escapeHtml(t[1])}→ <b>${escapeHtml(t[2])}</b>`, "info");
}

function loadDemo() {
  facts = [];
  DEMO_FACTS.forEach(t => facts.push({ s: t[0], r: t[1], o: t[2] }));
  render();
  msg("toolMsg", "📜 Дело об отравлении загружено в блокнот.", "ok");
  document.getElementById("chainResult").innerHTML = "";
}

function clearAll() {
  if (!confirm("Очистить весь блокнот?")) return;
  facts = [];
  render();
  msg("toolMsg", "🗑 Блокнот очищен.", "info");
  document.getElementById("chainResult").innerHTML = "";
  msg("addMsg", "");
}

load();
if (facts.length === 0) loadDemo();
render();
</script>
</body>
</html>