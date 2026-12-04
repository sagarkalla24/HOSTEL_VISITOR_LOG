# HOSTEL_VISITOR_LOG
The Hostel Visitor Log is a program that keeps track of everyone who enters or leaves a hostel. A hostel gets many guests, such as parents, friends and delivery people, and a paper register is slow and easy to get wrong. This project replaces it with a simple digital log. It records who came, whom they met, when they came in and when they left.
!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Hostel Visitor Log</title>
<style>
:root{--bg:#F6F1E7;--card:#FFFFFF;--text:#1B2A2F;--muted:#5A6468;--line:#D9D2C0;--accent:#0F766E;--on-accent:#FFFFFF;--warn:#B45309;--ok-bg:#D8F0EC;--out-bg:#ECE7DA;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F1020;--card:#181A33;--text:#F4F3FA;--muted:#B4B7D0;--line:#3A3D63;--accent:#4FD1C5;--on-accent:#0F1020;--warn:#FBBF24;--ok-bg:#12403D;--out-bg:#2A2C4A}}
:root[data-theme="dark"]{--bg:#0F1020;--card:#181A33;--text:#F4F3FA;--muted:#B4B7D0;--line:#3A3D63;--accent:#4FD1C5;--on-accent:#0F1020;--warn:#FBBF24;--ok-bg:#12403D;--out-bg:#2A2C4A}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.5}
.wrap{max-width:1000px;margin:0 auto;padding:32px 20px 48px}
header{margin-bottom:28px}
.tag{font-size:13px;letter-spacing:.2em;color:var(--accent);font-weight:600;margin:0 0 8px}
h1{margin:0;font-size:clamp(32px,6vw,52px);letter-spacing:-.02em;line-height:1.1}
.sub{color:var(--muted);margin:8px 0 0}
.stats{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:20px}
.stat{flex:1 1 140px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 18px}
.stat b{display:block;font-size:28px;line-height:1.2}
.stat span{font-size:13px;color:var(--muted)}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:22px;margin-bottom:20px}
h2{margin:0 0 14px;font-size:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
label{display:block;font-size:13px;color:var(--muted);margin-bottom:4px}
input{width:100%;min-height:44px;padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--text);font:inherit}
input:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
button{min-height:44px;padding:10px 20px;border:0;border-radius:10px;background:var(--accent);color:var(--on-accent);font:inherit;font-weight:600;cursor:pointer}
button.ghost{background:transparent;color:var(--text);border:1px solid var(--line)}
button.ghost[aria-pressed="true"]{background:var(--accent);color:var(--on-accent);border-color:var(--accent)}
button.small{min-height:36px;padding:6px 14px}
.actions{margin-top:16px;display:flex;gap:10px;align-items:center;flex-wrap:wrap}
#msg{font-size:14px;color:var(--muted)}
#msg.err{color:var(--warn)}
.tabs{display:flex;gap:8px;margin-bottom:14px}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:720px;font-size:15px}
th{text-align:left;font-size:12px;letter-spacing:.08em;color:var(--muted);padding:8px 10px;border-bottom:1px solid var(--line)}
td{padding:12px 10px;border-bottom:1px solid var(--line)}
.pill{display:inline-block;padding:2px 10px;border-radius:999px;font-size:12px;font-weight:600;letter-spacing:.06em}
.in{background:var(--ok-bg);color:var(--accent)}
.out{background:var(--out-bg);color:var(--muted)}
.empty{color:var(--muted);text-align:center;padding:28px 0}
footer{color:var(--muted);font-size:13px;text-align:center;margin-top:8px}
</style>
</head>
<body>
<div class="wrap">
<header>
<p class="tag">HOSTEL VISITOR LOG</p>
<h1>Who’s in the hostel</h1>
<p class="sub">Record every visitor who enters or leaves. Records are saved in this browser.</p>
</header>

<div class="stats">
<div class="stat"><b id="sTotal">0</b><span>Total visitors</span></div>
<div class="stat"><b id="sIn">0</b><span>Currently inside</span></div>
<div class="stat"><b id="sOut">0</b><span>Already left</span></div>
</div>

<section class="card" aria-labelledby="h-entry">
<h2 id="h-entry">Record visitor entry</h2>
<div class="grid">
<div><label for="name">Visitor name</label><input id="name" maxlength="39" autocomplete="off"></div>
<div><label for="phone">Phone number</label><input id="phone" maxlength="14" inputmode="numeric" autocomplete="off"></div>
<div><label for="host">Visiting (resident)</label><input id="host" maxlength="39" autocomplete="off"></div>
</div>
<div class="actions">
<button id="add">Record entry</button>
<span id="msg" role="status"></span>
</div>
</section>

<section class="card" aria-labelledby="h-log">
<h2 id="h-log">Visitor records</h2>
<div class="tabs">
<button class="ghost small" id="tAll" aria-pressed="true">All records</button>
<button class="ghost small" id="tIn" aria-pressed="false">Currently inside</button>
</div>
<div class="scroll">
<table>
<thead><tr><th>ID</th><th>Name</th><th>Phone</th><th>Visiting</th><th>In</th><th>Out</th><th>Status</th><th></th></tr></thead>
<tbody id="rows"></tbody>
</table>
</div>
<div id="empty" class="empty" hidden>No records to show.</div>
</section>
<footer>Sagar Kalla · 26U010101</footer>
</div>

<script>
var KEY = "hostelVisitorLog";
var v = [];
var onlyInside = false;
var $ = function (id) { return document.getElementById(id); };

function load() {
  try { v = JSON.parse(localStorage.getItem(KEY)) || []; } catch (e) { v = []; }
}
function save() {
  try { localStorage.setItem(KEY, JSON.stringify(v)); } catch (e) {}
}
function fmt(t) {
  if (!t) return "--";
  var d = new Date(t), p = function (n) { return String(n).padStart(2, "0"); };
  return p(d.getDate()) + "-" + p(d.getMonth() + 1) + " " + p(d.getHours()) + ":" + p(d.getMinutes());
}
function say(text, isErr) {
  var m = $("msg");
  m.textContent = text;
  m.className = isErr ? "err" : "";
}
function cell(tr, text) {
  var td = document.createElement("td");
  td.textContent = text;
  tr.appendChild(td);
  return td;
}

function render() {
  var inside = v.filter(function (x) { return x.inside; }).length;
  $("sTotal").textContent = v.length;
  $("sIn").textContent = inside;
  $("sOut").textContent = v.length - inside;
  $("tAll").setAttribute("aria-pressed", String(!onlyInside));
  $("tIn").setAttribute("aria-pressed", String(onlyInside));

  var tb = $("rows");
  tb.textContent = "";
  var shown = 0;
  v.forEach(function (x, i) {
    if (onlyInside && !x.inside) return;
    shown++;
    var tr = document.createElement("tr");
    cell(tr, x.id); cell(tr, x.name); cell(tr, x.phone); cell(tr, x.host);
    cell(tr, fmt(x.in)); cell(tr, fmt(x.out));
    var st = cell(tr, "");
    var pill = document.createElement("span");
    pill.className = "pill " + (x.inside ? "in" : "out");
    pill.textContent = x.inside ? "INSIDE" : "LEFT";
    st.appendChild(pill);
    var act = cell(tr, "");
    if (x.inside) {
      var b = document.createElement("button");
      b.className = "small";
      b.textContent = "Record exit";
      b.setAttribute("aria-label", "Record exit for " + x.name);
      b.onclick = function () { exitVisitor(i); };
      act.appendChild(b);
    }
    tb.appendChild(tr);
  });
  $("empty").hidden = shown > 0;
}

function addEntry() {
  var name = $("name").value.trim(), phone = $("phone").value.trim(), host = $("host").value.trim();
  if (!name || !host) return say("Please enter the visitor’s name and the resident they are visiting.", true);
  if (!/^\d{7,14}$/.test(phone)) return say("Phone number must be 7–14 digits.", true);
  var id = 1001 + v.length;
  v.push({ id: id, name: name, phone: phone, host: host, in: Date.now(), out: 0, inside: 1 });
  save();
  ["name", "phone", "host"].forEach(function (k) { $(k).value = ""; });
  say("Entry recorded. Visitor ID: " + id);
  render();
}

function exitVisitor(i) {
  if (!v[i] || !v[i].inside) return;
  v[i].out = Date.now();
  v[i].inside = 0;
  save();
  say("Exit recorded for " + v[i].name + ".");
  render();
}

$("add").onclick = addEntry;
$("tAll").onclick = function () { onlyInside = false; render(); };
$("tIn").onclick = function () { onlyInside = true; render(); };
["name", "phone", "host"].forEach(function (k) {
  $(k).addEventListener("keydown", function (e) { if (e.key === "Enter") addEntry(); });
});

load();
render();
</script>
</body>
</html>
