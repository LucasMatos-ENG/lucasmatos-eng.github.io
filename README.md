<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Fazenda Carequinha de Jesus</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Geist+Mono:wght@400;500&family=Literata:wght@500;600&family=Nunito+Sans:wght@400;600;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"></script>
<style>
:root{--bg:#faf6ef;--s1:#f0eae0;--ink:#2a302b;--ink2:#4a524b;--line:#cbc5b8;--p:#366948;--pt:#fff;--pc:#d8efe0;--pcon:#1f4d30;--t:#8f5822;--err:#b83230;--d2:#8f5822;--d3:#a85438;--d4:#4b6b78;--ctx:#b5b0a3;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1a1f1b;--s1:#232a25;--ink:#ece8de;--ink2:#b9c0b6;--line:#3a443c;--p:#7fc08e;--pt:#10200f;--pc:#25402d;--pcon:#cdeed6;--t:#e0a566;--err:#ee8a86;--d2:#d9a05a;--d3:#d98266;--d4:#8db4c4;--ctx:#6b7068;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#1a1f1b;--s1:#232a25;--ink:#ece8de;--ink2:#b9c0b6;--line:#3a443c;--p:#7fc08e;--pt:#10200f;--pc:#25402d;--pcon:#cdeed6;--t:#e0a566;--err:#ee8a86;--d2:#d9a05a;--d3:#d98266;--d4:#8db4c4;--ctx:#6b7068;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);overflow-x:clip}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Nunito Sans",system-ui,sans-serif}
.w{max-width:1100px;margin:0 auto;padding:20px 16px;display:grid;gap:36px}
.w *{min-width:0}
h1,h2,h3{font-family:Literata,Georgia,serif;font-weight:600;margin:0;line-height:1.2}
h1{font-size:clamp(1.7rem,1.3rem + 1.5vw,2.3rem)}h2{font-size:1.4rem}h3{font-size:1.1rem}
.mut{color:var(--ink2);font-size:.9rem}
.mono{font-family:"Geist Mono",monospace;font-variant-numeric:tabular-nums}
header{display:flex;flex-wrap:wrap;gap:16px;justify-content:space-between;align-items:flex-end;padding-bottom:20px;border-bottom:1px solid var(--line)}
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.kpi,.card{background:var(--s1);border:1px solid var(--line);border-radius:14px;padding:16px}
.kpi .v{font-family:Literata,serif;font-size:1.9rem;font-weight:600;margin:2px 0}
.chips{display:flex;gap:6px;flex-wrap:wrap;margin-top:4px}
.chip{font-size:.8rem;padding:2px 10px;border-radius:99px;background:var(--pc);color:var(--pcon)}
.chip.t{background:transparent;border:1px solid var(--line);color:var(--ink2)}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:12px}
.cv{position:relative;height:260px;margin-top:10px}
.fg{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px}
label{display:block;font-size:.85rem;font-weight:600;color:var(--ink2)}
input,select{width:100%;min-height:44px;padding:8px 10px;margin-top:3px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);font:inherit}
input[type=checkbox]{width:auto;min-height:0;margin:0 8px 0 0}
.ck{display:flex;align-items:center;padding-top:22px}
.btn{min-height:44px;padding:0 18px;border:1px solid var(--p);border-radius:10px;background:var(--p);color:var(--pt);font:inherit;font-weight:700;cursor:pointer}
.btn.o{background:none;color:var(--p)}
.btn.sm{min-height:34px;padding:0 10px;font-size:.85rem}
.btn.x{color:var(--err);border-color:var(--err);background:none}
.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px;align-items:center}
.tw{overflow-x:auto;margin-top:12px}
table{width:100%;border-collapse:collapse;font-size:.92rem}
th{text-align:left;font-size:.75rem;color:var(--ink2);padding:8px 8px;border-bottom:2px solid var(--line);white-space:nowrap}
td{padding:9px 8px;border-bottom:1px solid var(--line);white-space:nowrap}
.n{text-align:right}
.pos{color:var(--p);font-weight:700}.neg{color:var(--err);font-weight:700}
.empty{padding:24px;text-align:center;color:var(--ink2)}
#toast{position:fixed;left:12px;right:12px;bottom:calc(12px + env(safe-area-inset-bottom,0px));max-width:520px;margin:auto;padding:12px 16px;border-radius:12px;background:var(--p);color:var(--pt);font-weight:600;display:none;z-index:5}
#toast.e{background:var(--err);color:#fff}
textarea{width:100%;height:90px;margin-top:10px;background:var(--bg);color:var(--ink);border:1px solid var(--line);border-radius:10px;padding:8px;font:12px "Geist Mono",monospace}
nav{display:flex;gap:6px;flex-wrap:wrap}nav button{min-height:44px;padding:0 16px;border:1px solid var(--line);border-radius:10px;background:var(--s1);color:var(--ink);font:inherit;font-weight:700;cursor:pointer}nav button.on{background:var(--p);color:var(--pt);border-color:var(--p)}[hidden]{display:none!important}summary{cursor:pointer}
:focus-visible{outline:3px solid var(--p);outline-offset:2px}
</style></head>
<body><div class="w">
<header><div><p class="mut" style="margin:0">Gestão pecuária digital · Recria e engorda</p><h1>Fazenda Carequinha de Jesus</h1></div>
<span class="chip mono" id="saved">Salvo neste aparelho</span></header>
<nav><button data-b="p" onclick="showTab('p')">Painel</button><button data-b="g" onclick="showTab('g')">Gado</button><button data-b="r" onclick="showTab('r')">Ração</button><button data-b="d" onclick="showTab('d')">Despesas</button><button data-b="v" onclick="showTab('v')">Compra e venda</button></nav>

<section data-t="p"><h2>Painel geral</h2>
<div class="kpis" style="margin-top:12px">
<div class="kpi"><div class="mut">Total de animais</div><div class="v" id="k1"></div><div class="chips" id="k1c"></div></div>
<div class="kpi"><div class="mut">Peso médio atual</div><div class="v" id="k2"></div><div class="mut" id="k2c"></div></div>
<div class="kpi"><div class="mut">Ganho total de peso</div><div class="v" id="k3"></div><div class="mut" id="k3c"></div></div>
<div class="kpi"><div class="mut">Ração por cabeça por dia</div><div class="v" id="k4"></div><div class="mut" id="k4c"></div></div>
<div class="kpi"><div class="mut">Despesas totais</div><div class="v" id="k5"></div><div class="mut" id="k5c"></div></div></div>
<div class="two" style="margin-top:12px">
<div class="card"><h3>Peso inicial e atual (kg)</h3><div class="cv"><canvas id="cw"></canvas></div></div>
<div class="card"><h3>Despesas por categoria (R$)</h3><div class="cv"><canvas id="ce"></canvas></div></div></div></section>

<section data-t="g"><h2>Controle de gado e GMD</h2>
<div class="card" style="margin-top:12px"><h3 id="ct">Cadastrar animal</h3>
<div class="fg" style="margin-top:10px">
<label>Brinco *<input id="c-tag"></label><label>Data de entrada *<input type="date" id="c-date"></label>
<label>Sexo *<select id="c-sex"><option>Macho</option><option>Fêmea</option></select></label>
<label>Lote / pasto<input id="c-lot"></label>
<label>Peso inicial (kg) *<input id="c-w0" inputmode="decimal"></label><label>Peso atual (kg) *<input id="c-w1" inputmode="decimal"></label></div>
<div class="row"><button class="btn" onclick="saveC()">Salvar animal</button><button class="btn o" onclick="clr('c')">Limpar</button></div></div>
<div class="card" style="margin-top:12px"><div class="fg">
<label>Buscar brinco ou lote<input id="c-q" oninput="rT()"></label>
<label>Sexo<select id="c-fs" onchange="rT()"><option>Todos</option><option>Macho</option><option>Fêmea</option></select></label>
<label>Ordenar por<select id="c-so" onchange="rT()"><option value="tag">Brinco</option><option value="gmd">Maior GMD</option><option value="w1">Maior peso</option><option value="date">Entrada recente</option></select></label></div>
<div class="tw"><table><thead><tr><th>Brinco / lote</th><th>Entrada</th><th>Sexo</th><th class="n">P. inicial</th><th class="n">P. atual</th><th class="n">Ganho</th><th class="n">Dias</th><th class="n">GMD kg/dia</th><th></th></tr></thead><tbody id="tc"></tbody></table></div></div></section>

<section data-t="r"><h2>Ração e suplementos</h2>
<div class="card" style="margin-top:12px"><h3 id="ft">Adicionar ração</h3>
<div class="fg" style="margin-top:10px">
<label>Nome *<input id="f-name"></label><label>Quantidade diária (kg) *<input id="f-qty" inputmode="decimal"></label>
<label>Custo por kg (R$) *<input id="f-cost" inputmode="decimal"></label>
<label class="ck"><input type="checkbox" id="f-all" checked onchange="fh()">Atende todo o rebanho (<span id="hc">0</span>)</label>
<label id="f-hw" style="display:none">Cabeças atendidas<input id="f-heads" inputmode="numeric"></label></div>
<div class="row"><button class="btn" onclick="saveF()">Salvar ração</button><button class="btn o" onclick="clr('f')">Limpar</button></div></div>
<div class="card" style="margin-top:12px"><div class="tw"><table><thead><tr><th>Ração</th><th class="n">kg/dia</th><th class="n">Custo/kg</th><th class="n">Cabeças</th><th class="n">Custo/cab/dia</th><th class="n">Total/dia</th><th class="n">Total 30 dias</th><th></th></tr></thead><tbody id="tf"></tbody></table></div></div></section>

<section data-t="d"><h2>Despesas da fazenda</h2>
<div class="card" style="margin-top:12px"><h3 id="et">Registrar despesa</h3>
<div class="fg" style="margin-top:10px">
<label>Descrição *<input id="e-desc"></label>
<label>Categoria *<select id="e-cat"></select></label><label>Data *<input type="date" id="e-date"></label>
<label>Valor (R$) *<input id="e-val" inputmode="decimal"></label>
<label>Pagamento *<select id="e-st"><option>Pago</option><option>Pendente</option></select></label></div>
<div class="row"><button class="btn" onclick="saveE()">Salvar despesa</button><button class="btn o" onclick="clr('e')">Limpar</button></div></div>
<div class="card" style="margin-top:12px"><div class="fg">
<label>Categoria<select id="e-fc" onchange="rT()"></select></label>
<label>Pagamento<select id="e-fs" onchange="rT()"><option>Todos</option><option>Pago</option><option>Pendente</option></select></label></div>
<div class="tw"><table><thead><tr><th>Data</th><th>Descrição</th><th>Categoria</th><th class="n">Valor</th><th>Status</th><th></th></tr></thead><tbody id="te"></tbody></table></div></div></section>

<section data-t="v"><h2>Compra e venda de gado</h2>
<div class="kpis" id="v-sum" style="margin-top:12px"></div>
<details class="card" style="margin-top:12px"><summary><b>O que registrar em cada negociação</b></summary><ul class="mut" style="margin:10px 0 0;padding-left:20px"><li><b>GTA:</b> obrigatória para transportar os animais. A nota fiscal não substitui a GTA.</li><li><b>Nota fiscal</b> da operação (e a contra nota, quando o comprador pesa e emite depois).</li><li><b>Peso e rendimento de carcaça:</b> pesam tanto quanto o preço. 1 @ = 15 kg de carcaça.</li><li><b>Custos e descontos:</b> frete, comissão, Funrural e taxas, descontos por contusão ou acabamento.</li><li><b>Origem do animal:</b> confira se vem de área regular.</li><li><b>Prazo e situação do pagamento</b> (pago ou pendente).</li></ul></details>
<div class="card" style="margin-top:12px"><h3 id="vt">Registrar compra ou venda</h3>
<div class="fg" style="margin-top:10px" oninput="vp()">
<label>Operação *<select id="v-type"><option>Compra</option><option>Venda</option></select></label>
<label>Data *<input type="date" id="v-date"></label>
<label>Comprador / vendedor *<input id="v-party"></label>
<label>Origem / destino<input id="v-loc" placeholder="Fazenda ou município"></label>
<label>Categoria<select id="v-cat"></select></label>
<label>Nº de animais *<input id="v-qty" inputmode="numeric"></label>
<label id="v-ww">Peso médio vivo (kg) *<input id="v-wt" inputmode="decimal"></label>
<label>Cálculo do preço<select id="v-mode" onchange="vm()"><option value="@">Por arroba (carcaça)</option><option value="cab">Por cabeça</option></select></label>
<label id="v-pl">Preço por @ (R$) *<input id="v-price" inputmode="decimal"></label>
<label id="v-rw">Rendimento de carcaça (%) *<input id="v-rend" inputmode="decimal"></label>
<label>Frete (R$)<input id="v-frete" inputmode="decimal"></label>
<label>Comissão (R$)<input id="v-com" inputmode="decimal"></label>
<label>Funrural e taxas (R$)<input id="v-tax" inputmode="decimal"></label>
<label>Nº da GTA<input id="v-gta"></label>
<label>Nº da nota fiscal<input id="v-nf"></label>
<label>Prazo de pagamento (dias)<input id="v-term" inputmode="numeric"></label>
<label>Pagamento<select id="v-st"><option>Pago</option><option>Pendente</option></select></label>
<label>Observações<input id="v-obs"></label></div>
<div class="mut" id="v-prev" style="margin-top:10px"></div>
<div class="row"><button class="btn" onclick="saveV()">Salvar operação</button><button class="btn o" onclick="clr('v')">Limpar</button></div></div>
<div class="card" style="margin-top:12px"><div class="fg"><label>Mostrar<select id="v-ft" onchange="rV()"><option>Todos</option><option>Compra</option><option>Venda</option></select></label></div>
<div class="tw"><table><thead><tr><th>Data</th><th>Operação</th><th>Parte / local</th><th>Categoria</th><th class="n">Animais</th><th class="n">Arrobas</th><th class="n">Valor bruto</th><th class="n">Frete e taxas</th><th class="n">Total</th><th>Documentos</th><th>Pagamento</th><th></th></tr></thead><tbody id="tv"></tbody></table></div></div></section>

<section data-t="p"><h2>Cópia de segurança</h2><div class="card" style="margin-top:12px">
<p class="mut" style="margin:0">Os dados ficam só neste navegador. Gere a cópia, copie o texto e guarde (por exemplo, no WhatsApp). Para restaurar, cole o texto e toque em Restaurar.</p>
<div class="row"><button class="btn" onclick="bk.value=JSON.stringify(S)">Gerar cópia</button><button class="btn o" onclick="rest()">Restaurar</button></div>
<textarea id="bk"></textarea></div></section>
</div><div id="toast"></div>
<script>
const CATS=['Ração','Medicamentos/Saúde','Infraestrutura','Mão de Obra','Combustível','Outros'];
let S={c:[],f:[],e:[],v:[]},ed={c:null,f:null,e:null,v:null},ch={};
try{const r=localStorage.getItem('gpd');if(r)S=Object.assign(S,JSON.parse(r))}catch(x){}
const $=i=>document.getElementById(i);
const R=n=>(+n||0).toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
const N=(n,d=1)=>(+n||0).toLocaleString('pt-BR',{minimumFractionDigits:d,maximumFractionDigits:d});
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const pf=v=>parseFloat(String(v).replace(',','.'));
const iso=()=>new Date().toISOString().slice(0,10);
const fd=d=>d.split('-').reverse().join('/');
const css=v=>getComputedStyle(document.documentElement).getPropertyValue(v).trim();
let tm;function msg(t,e){const o=$('toast');o.textContent=t;o.className=e?'e':'';o.style.display='block';clearTimeout(tm);tm=setTimeout(()=>o.style.display='none',3500)}
function save(){try{localStorage.setItem('gpd',JSON.stringify(S))}catch(x){msg('Não foi possível salvar neste navegador. Gere a cópia de segurança.',1)}}
const days=d=>Math.max(0,Math.floor((new Date(iso())-new Date(d))/864e5));
function cm(a){const d=days(a.date),g=a.w1-a.w0;return{d,g,gmd:d>0?g/d:0}}
function fm(f){const h=f.all?S.c.length:f.heads,day=f.qty*f.cost;return{h,day,per:h>0?day/h:0}}

function rT(){
  const q=$('c-q').value.toLowerCase(),fs=$('c-fs').value,so=$('c-so').value;
  let L=S.c.filter(a=>(fs==='Todos'||a.sex===fs)&&(a.tag+' '+a.lot).toLowerCase().includes(q));
  L.sort((a,b)=>so==='gmd'?cm(b).gmd-cm(a).gmd:so==='w1'?b.w1-a.w1:so==='date'?(a.date<b.date?1:-1):a.tag.localeCompare(b.tag,'pt',{numeric:true}));
  $('tc').innerHTML=L.length?L.map(a=>{const m=cm(a);return`<tr><td><b>${esc(a.tag)}</b><div class="mut">${esc(a.lot||'sem lote')}</div></td><td>${fd(a.date)}</td><td>${a.sex}</td><td class="n mono">${N(a.w0)}</td><td class="n mono">${N(a.w1)}</td><td class="n mono ${m.g>=0?'pos':'neg'}">${m.g>=0?'+':''}${N(m.g)}</td><td class="n mono">${m.d}</td><td class="n mono">${N(m.gmd,3)}</td><td class="n">${bt('c',a.id)}</td></tr>`}).join(''):'<tr><td colspan="9" class="empty">Nenhum animal encontrado. Cadastre o primeiro acima.</td></tr>';
  $('tf').innerHTML=S.f.length?S.f.map(f=>{const m=fm(f);return`<tr><td><b>${esc(f.name)}</b></td><td class="n mono">${N(f.qty)}</td><td class="n mono">${R(f.cost)}</td><td class="n mono">${m.h}</td><td class="n mono">${R(m.per)}</td><td class="n mono">${R(m.day)}</td><td class="n mono">${R(m.day*30)}</td><td class="n">${bt('f',f.id)}</td></tr>`}).join(''):'<tr><td colspan="8" class="empty">Nenhuma ração cadastrada.</td></tr>';
  const fc=$('e-fc').value,fst=$('e-fs').value;
  const E=S.e.filter(e=>(fc==='Todas'||e.cat===fc)&&(fst==='Todos'||e.st===fst)).sort((a,b)=>a.date<b.date?1:-1);
  $('te').innerHTML=E.length?E.map(e=>`<tr><td>${fd(e.date)}</td><td>${esc(e.desc)}</td><td>${e.cat}</td><td class="n mono">${R(e.val)}</td><td class="${e.st==='Pago'?'pos':'neg'}">${e.st}</td><td class="n">${bt('e',e.id)}</td></tr>`).join(''):'<tr><td colspan="6" class="empty">Nenhuma despesa registrada.</td></tr>';
}
const bt=(k,id)=>`<button class="btn o sm" onclick="edit('${k}',${id})">Editar</button> <button class="btn x sm" onclick="del(this,'${k}',${id})">Excluir</button>`;
function del(b,k,id){if(!b.dataset.s){b.dataset.s=1;b.textContent='Confirmar?';setTimeout(()=>{b.dataset.s='';b.textContent='Excluir'},3000);return}
  S[k]=S[k].filter(x=>x.id!==id);save();render();msg('Item excluído.')}

function render(){
  const n=S.c.length,m=S.c.filter(a=>a.sex==='Macho').length,sw1=S.c.reduce((s,a)=>s+a.w1,0),sw0=S.c.reduce((s,a)=>s+a.w0,0),gain=sw1-sw0;
  const gs=S.c.map(cm).filter(x=>x.d>0),g=gs.length?gs.reduce((s,x)=>s+x.gmd,0)/gs.length:0;
  $('k1').textContent=n;$('k1c').innerHTML=`<span class="chip">Machos: ${m}</span><span class="chip">Fêmeas: ${n-m}</span>`;
  $('k2').textContent=N(n?sw1/n:0)+' kg';$('k2c').textContent='Peso inicial médio: '+N(n?sw0/n:0)+' kg';
  $('k3').textContent=(gain>=0?'+':'')+N(gain)+' kg';$('k3c').textContent='GMD médio: '+N(g,3)+' kg/dia';
  let fd_=0,fp=0;S.f.forEach(f=>{const x=fm(f);fd_+=x.day;fp+=x.per});
  $('k4').textContent=R(fp);$('k4c').textContent='Custo diário do lote: '+R(fd_);
  const pg=S.e.filter(e=>e.st==='Pago').reduce((s,e)=>s+e.val,0),pe=S.e.filter(e=>e.st!=='Pago').reduce((s,e)=>s+e.val,0);
  $('k5').textContent=R(pg+pe);$('k5c').textContent='Pago: '+R(pg)+' · Pendente: '+R(pe);
  $('hc').textContent=n;rT();rV();charts();
}
function charts(){
  if(!window.Chart)return;
  const ink=css('--ink2'),grid=css('--line');
  Object.values(ch).forEach(c=>c.destroy());ch={};
  const sc=(h)=>({x:{grid:{display:h},ticks:{color:ink},beginAtZero:true},y:{grid:{display:!h},ticks:{color:ink},beginAtZero:true}});
  if(S.c.length){const L=S.c.slice(0,12);
    ch.w=new Chart($('cw'),{type:'bar',data:{labels:L.map(a=>a.tag),datasets:[{label:'Inicial',data:L.map(a=>a.w0),backgroundColor:css('--ctx'),borderRadius:5},{label:'Atual',data:L.map(a=>a.w1),backgroundColor:css('--p'),borderRadius:5}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:ink,boxWidth:12}}},scales:{x:{grid:{display:false},ticks:{color:ink}},y:{grid:{color:grid},ticks:{color:ink},beginAtZero:true}}}})}
  const T=CATS.map(c=>[c,S.e.filter(e=>e.cat===c).reduce((s,e)=>s+e.val,0)]).filter(x=>x[1]>0);
  if(T.length){const cols=[css('--p'),css('--d2'),css('--d3'),css('--d4'),css('--ctx'),css('--d2')];
    ch.e=new Chart($('ce'),{type:'bar',data:{labels:T.map(x=>x[0]),datasets:[{data:T.map(x=>x[1]),backgroundColor:T.map((_,i)=>cols[i%6]),borderRadius:5}]},options:{indexAxis:'y',responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{grid:{color:grid},ticks:{color:ink},beginAtZero:true},y:{grid:{display:false},ticks:{color:ink}}}}})}
}
const F={c:['tag','date','sex','lot','w0','w1'],f:['name','qty','cost','heads'],e:['desc','cat','date','val','st'],v:['type','date','party','loc','cat','qty','wt','mode','price','rend','frete','com','tax','gta','nf','term','st','obs']};
function clr(k){ed[k]=null;F[k].forEach(i=>{const o=$(k+'-'+i);o.value=''});
  if(k==='c'){$('c-date').value=iso();$('c-sex').value='Macho';$('ct').textContent='Cadastrar animal'}
  if(k==='f'){$('f-all').checked=true;fh();$('ft').textContent='Adicionar ração'}
  if(k==='e'){$('e-date').value=iso();$('e-cat').value=CATS[0];$('e-st').value='Pago';$('et').textContent='Registrar despesa'}
  if(k==='v'){$('v-type').value='Compra';$('v-date').value=iso();$('v-cat').value=CV[0];$('v-mode').value='@';$('v-rend').value='50';$('v-st').value='Pago';$('vt').textContent='Registrar compra ou venda';vm()}}
function fh(){$('f-hw').style.display=$('f-all').checked?'none':'block'}
function edit(k,id){const o=S[k].find(x=>x.id===id);ed[k]=id;
  F[k].forEach(i=>{const key=({c:{tag:'tag',date:'date',sex:'sex',lot:'lot',w0:'w0',w1:'w1'}})[k]?i:i;$(k+'-'+i).value=o[i]??''});
  if(k==='f'){$('f-all').checked=!!o.all;fh()}
  if(k==='v')vm();
  const tt=$({c:'ct',f:'ft',e:'et',v:'vt'}[k]);tt.textContent='Editando item';tt.scrollIntoView({behavior:'smooth'})}
function saveC(){const o={tag:$('c-tag').value.trim(),date:$('c-date').value,sex:$('c-sex').value,lot:$('c-lot').value.trim(),w0:pf($('c-w0').value),w1:pf($('c-w1').value)};
  if(!o.tag||!o.date||!(o.w0>0)||!(o.w1>0))return msg('Preencha brinco, data e os dois pesos.',1);
  if(S.c.some(a=>a.tag===o.tag&&a.id!==ed.c))return msg('Já existe um animal com esse brinco.',1);
  put('c',o)}
function saveF(){const o={name:$('f-name').value.trim(),qty:pf($('f-qty').value),cost:pf($('f-cost').value),all:$('f-all').checked,heads:parseInt($('f-heads').value)||0};
  if(!o.name||!(o.qty>0)||!(o.cost>=0)||isNaN(o.cost))return msg('Preencha nome, quantidade e custo por kg.',1);
  if(!o.all&&o.heads<1)return msg('Informe quantas cabeças a ração atende.',1);put('f',o)}
function saveE(){const o={desc:$('e-desc').value.trim(),cat:$('e-cat').value,date:$('e-date').value,val:pf($('e-val').value),st:$('e-st').value};
  if(!o.desc||!o.date||!(o.val>0))return msg('Preencha descrição, data e valor.',1);put('e',o)}
const CV=['Boi gordo','Boi magro / garrote','Vaca','Novilha','Bezerro(a)','Outros'];
const vb=o=>o.mode==='@'?o.qty*o.wt*(o.rend/100)/15*o.price:o.qty*o.price;
const va=o=>o.mode==='@'?o.qty*o.wt*(o.rend/100)/15:0;
const vtot=o=>o.type==='Venda'?vb(o)-o.frete-o.com-o.tax:vb(o)+o.frete+o.com+o.tax;
function readV(){const g=i=>$('v-'+i).value;return{type:g('type'),date:g('date'),party:g('party').trim(),loc:g('loc').trim(),cat:g('cat'),qty:parseInt(g('qty'))||0,wt:pf(g('wt'))||0,mode:g('mode'),price:pf(g('price'))||0,rend:pf(g('rend'))||0,frete:pf(g('frete'))||0,com:pf(g('com'))||0,tax:pf(g('tax'))||0,gta:g('gta').trim(),nf:g('nf').trim(),term:parseInt(g('term'))||0,st:g('st'),obs:g('obs').trim()}}
function vm(){const a=$('v-mode').value==='@';$('v-rw').style.display=a?'block':'none';$('v-ww').style.display=a?'block':'none';$('v-pl').firstChild.textContent=a?'Preço por @ (R$) *':'Preço por cabeça (R$) *';vp()}
function vp(){const o=readV();$('v-prev').textContent=o.qty>0&&o.price>0?'Valor bruto: '+R(vb(o))+(o.mode==='@'?' · '+N(va(o))+' @':'')+' · '+(o.type==='Venda'?'Líquido a receber: ':'Custo total: ')+R(vtot(o)):''}
function saveV(){const o=readV();
  if(!o.date||!o.party||o.qty<1||!(o.price>0)||(o.mode==='@'&&!(o.wt>0&&o.rend>0)))return msg('Preencha data, nome, quantidade, peso, rendimento e preço.',1);
  put('v',o);if(!o.gta)msg('Salvo. Falta o número da GTA, que é obrigatória para transportar bovinos.')}
function rV(){
  const A=S.v,f=$('v-ft').value,sum=(L,fn)=>L.reduce((s,o)=>s+fn(o),0);
  const C=A.filter(o=>o.type==='Compra'),V=A.filter(o=>o.type==='Venda');
  const pm=L=>{const a=sum(L,va);return a>0?sum(L.filter(o=>o.mode==='@'),vb)/a:0};
  const pend=A.filter(o=>o.st!=='Pago'),ap=sum(pend.filter(o=>o.type==='Compra'),vtot),ar=sum(pend.filter(o=>o.type==='Venda'),vtot);
  const cT=sum(C,vtot),vT=sum(V,vtot);
  $('v-sum').innerHTML=[['Compras',R(cT),sum(C,o=>o.qty)+' animais · @ médio '+(pm(C)?R(pm(C)):'—')],['Vendas (líquido)',R(vT),sum(V,o=>o.qty)+' animais · @ médio '+(pm(V)?R(pm(V)):'—')],['Saldo',R(vT-cT),'Vendas líquidas menos compras'],['A pagar / a receber',R(ap)+' / '+R(ar),'Operações com pagamento pendente']].map(x=>`<div class="kpi"><div class="mut">${x[0]}</div><div class="v" style="font-size:1.5rem">${x[1]}</div><div class="mut">${x[2]}</div></div>`).join('');
  const L=A.filter(o=>f==='Todos'||o.type===f).sort((a,b)=>a.date<b.date?1:-1);
  $('tv').innerHTML=L.length?L.map(o=>`<tr><td>${fd(o.date)}</td><td><b>${o.type}</b></td><td><b>${esc(o.party)}</b><div class="mut">${esc(o.loc||'')}</div></td><td>${o.cat}</td><td class="n mono">${o.qty}</td><td class="n mono">${o.mode==='@'?N(va(o)):'—'}</td><td class="n mono">${R(vb(o))}</td><td class="n mono">${R(o.frete+o.com+o.tax)}</td><td class="n mono"><b>${R(vtot(o))}</b></td><td>${o.gta?'GTA '+esc(o.gta):'<span class="neg">sem GTA</span>'}<div class="mut">${o.nf?'NF '+esc(o.nf):'sem nota fiscal'}</div></td><td class="${o.st==='Pago'?'pos':'neg'}">${o.st}${o.term?'<div class="mut">'+o.term+' dias</div>':''}</td><td class="n">${bt('v',o.id)}</td></tr>`).join(''):'<tr><td colspan="12" class="empty">Nenhuma compra ou venda registrada.</td></tr>';
}
function showTab(t){document.querySelectorAll('[data-t]').forEach(s=>s.hidden=s.dataset.t!==t);document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('on',b.dataset.b===t));if(t==='p')charts();window.scrollTo(0,0)}
function put(k,o){if(ed[k]){const i=S[k].findIndex(x=>x.id===ed[k]);S[k][i]=Object.assign(S[k][i],o)}else{o.id=Date.now();S[k].push(o)}
  save();clr(k);render();msg('Salvo.')}
function rest(){try{const d=JSON.parse($('bk').value);if(!Array.isArray(d.c)||!Array.isArray(d.f)||!Array.isArray(d.e))throw 0;
  S=Object.assign({v:[]},d);save();render();msg('Cópia restaurada.')}catch(x){msg('Cole aqui o texto da cópia de segurança.',1)}}
const opt=a=>a.map(c=>`<option>${c}</option>`).join('');
$('e-cat').innerHTML=opt(CATS);$('e-fc').innerHTML=opt(['Todas',...CATS]);$('v-cat').innerHTML=opt(CV);
clr('c');clr('f');clr('e');clr('v');render();showTab('p');
matchMedia('(prefers-color-scheme: dark)').addEventListener('change',charts);
</script></body></html>
