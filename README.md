# English-games
English games for tutor students 
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>英文拼字對戰機器人</title>
<style>
:root{--acc:#f59e0b;--ok:#22c55e;--bad:#ef4444;--tx:#f1f5f9;--mut:#94a3b8;--card:#1e293b}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,"Noto Sans TC",sans-serif;background:radial-gradient(#1e3a5f,#0f172a) fixed;color:var(--tx);min-height:100vh;padding:env(safe-area-inset-top,0px) 14px env(safe-area-inset-bottom,0px)}
.wrap{max-width:720px;margin:0 auto;padding:12px 0}
.card{background:var(--card);border-radius:16px;padding:18px;margin:12px 0;box-shadow:0 8px 24px rgba(0,0,0,.35)}
h1{font-size:1.5rem;text-align:center;margin:10px 0}
h2{margin:0 0 8px;font-size:1.1rem}
button{font:inherit;border:0;border-radius:12px;padding:11px 15px;background:#334155;color:var(--tx);cursor:pointer;margin:4px}
button.pri{background:var(--acc);color:#111;font-weight:700}
button.sel{outline:3px solid var(--acc)}
input[type=text]{font:inherit;width:100%;padding:12px;border-radius:10px;border:2px solid #475569;background:#0f172a;color:var(--tx);font-size:1.3rem;margin-top:10px}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.lane{display:grid;grid-template-columns:44px 1fr 56px;gap:8px;align-items:center;margin:8px 0}
.bar{height:16px;background:#334155;border-radius:8px;overflow:hidden}
.bar>div{height:100%;transition:width .4s}
.big{font-size:1.6rem;font-weight:700;text-align:center;margin:14px 0}
.msg{min-height:28px;text-align:center;font-weight:700;margin-top:8px}
.shake{animation:sh .35s}
@keyframes sh{0%,100%{transform:translateX(0)}25%{transform:translateX(-8px)}75%{transform:translateX(8px)}}
textarea{width:100%;height:260px;font:13px/1.4 monospace;background:#0f172a;color:var(--tx);border:2px solid #475569;border-radius:10px;padding:8px}
table{width:100%;border-collapse:collapse;font-size:.9rem}
td,th{border-bottom:1px solid #334155;padding:6px;text-align:left}
.muted{color:var(--mut);font-size:.9rem}
.center{text-align:center}
.robotBox{background:#0b1220;border:3px solid var(--bad);border-radius:16px;padding:16px;margin-bottom:14px;box-shadow:0 0 20px rgba(239,68,68,.35)}
.rhead{display:flex;justify-content:space-between;align-items:center;font-size:1.2rem;font-weight:700}
.rbig{height:30px;margin:10px 0}
.rbig>div{background:var(--bad)}
.rwrite{font-family:monospace;font-size:1.6rem;letter-spacing:4px;text-align:center;min-height:44px;color:#fde68a}
.rmsg{text-align:center;font-weight:700;color:#fca5a5;min-height:22px}
</style>
</head>
<body>
<div class="wrap" id="app"></div>
<script>
const DEFAULT_BANK = { spell: [], collocation: [], sentence: [] };

const LEVELS = {
  easy:{name:"BOLT 小機器人",  emo:"🤖", min:6,   max:10,  miss:0.20, penalty:3},
  mid: {name:"REX 戰鬥機器人", emo:"🦾", min:4,   max:7,   miss:0.12, penalty:3},
  hard:{name:"OMEGA 終極機器人",emo:"👾", min:2.5, max:4.5, miss:0.05, penalty:3}
};
const MODES = {spell:"中翻英拼字", collocation:"搭配詞", sentence:"短句", mixed:"綜合"};
const ROUNDS = 10;

const $ = s => document.querySelector(s);
const ld = k => { try { return JSON.parse(localStorage.getItem("sb_"+k)); } catch(e){ return null; } };
const sv = (k,v) => { try { localStorage.setItem("sb_"+k, JSON.stringify(v)); } catch(e){} };
const norm = s => String(s).trim().toLowerCase().replace(/\s+/g," ");
const esc = s => String(s).replace(/[&<>"]/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const shuffle = a => { a=[...a]; for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];} return a; };

let bank = ld("bank") || {spell:[],collocation:[],sentence:[]};
let cfg = {name:"", mode:"spell", level:"easy"};
let G = null;
let DB = null, UID = null, TEACHER = false, SAMPLE = null;

// ---- 雲端資料（db）：題庫與成績共用；沒有 db 時退回本機瀏覽器 ----
async function cap(n){
  try { return (typeof claude !== "undefined" && claude.use) ? await claude.use(n) : null; } catch(e){ return null; }
}
async function init(){
  DB = await cap("db");
  const user = await cap("user");
  SAMPLE = await cap("sample");
  if(user){
    try { UID = await user.id(); TEACHER = !!((await user.isOwner()) || (await user.canEdit())); } catch(e){}
  }
  if(!DB) TEACHER = true; // 獨立網頁版：在自己的裝置上操作，視為老師
  if(DB){
    try {
      const s = await DB.doc("config/bank").get();
      const b = s.exists ? s.data() : null;
      bank = { spell: (b && b.spell) || [], collocation: (b && b.collocation) || [], sentence: (b && b.sentence) || [] };
    } catch(e){ bank = {spell:[],collocation:[],sentence:[]}; }
  }
}
async function saveRecord(rec){
  const row = {...rec, uid: UID, ts: Date.now()};
  if(DB){ try { await DB.collection("records").add(row); return; } catch(e){} }
  const all = ld("records") || []; all.push(row); sv("records", all);
}
async function loadRecords(){
  if(DB){
    try {
      const s = await DB.collection("records").get();
      return s.docs.filter(d => d.exists).map(d => ({id:d.id, ...d.data()})).sort((a,b)=>(b.ts||0)-(a.ts||0));
    } catch(e){}
  }
  return (ld("records")||[]).map((r,i)=>({id:String(i), ...r})).sort((a,b)=>(b.ts||0)-(a.ts||0));
}
async function clearRecords(all){
  if(DB){ for(const r of all){ try { await DB.doc("records/"+r.id).delete(); } catch(e){} } }
  sv("records", []);
}

function warn(t){ const w = $("#warn"); if(w) w.textContent = t; else alert(t); }
function home(){
  $("#app").innerHTML = `
  <h1>⚔️ 拼字對戰機器人</h1>
  <div class="card">
    <label>學生名字<input type="text" id="nm"
