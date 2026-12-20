[index.html](https://github.com/user-attachments/files/36608768/index.html)[<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<title>Додзё: зомби</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@600;800&family=Manrope:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#E6EEE0;--surf:#F6F9F2;--ink:#1D2B22;--mut:#5B6B60;--bam:#3C7A4E;--gold:#C98F0A;--seal:#C2403A;--line:#C9D6C4;--s1:#8FCBEF;--s2:#DDF1E6;--sun:#FFE9A0;--gr:#5A8A4B;--cl:rgba(255,255,255,.85);--f1:#8DBB9B;--f2:#5C9470;--f3:#3A6E50;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#101A14;--surf:#17241C;--ink:#E4EEE2;--mut:#8FA196;--bam:#5FB07A;--gold:#F0BF45;--seal:#E0635C;--line:#26382C;--s1:#0A1730;--s2:#27455A;--sun:#E6EDF7;--gr:#1B3322;--cl:rgba(255,255,255,.08);--f1:#1F3D31;--f2:#163126;--f3:#0E2118;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#101A14;--surf:#17241C;--ink:#E4EEE2;--mut:#8FA196;--bam:#5FB07A;--gold:#F0BF45;--seal:#E0635C;--line:#26382C;--s1:#0A1730;--s2:#27455A;--sun:#E6EDF7;--gr:#1B3322;--cl:rgba(255,255,255,.08);--f1:#1F3D31;--f2:#163126;--f3:#0E2118;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:500 15px/1.4 Manrope,system-ui,sans-serif}
.app{max-width:480px;margin:0 auto;padding:12px 14px calc(84px + env(safe-area-inset-bottom,0px));min-height:calc(100svh - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px));display:flex;flex-direction:column}
section[hidden]{display:none!important}
#p1{display:flex;flex-direction:column;flex:1}
.top{display:flex;justify-content:space-between;align-items:flex-end;gap:16px}
.hp{flex:1}.hpt{font:700 14px Unbounded,system-ui,sans-serif;margin-bottom:6px}
.bar{height:10px;border-radius:99px;background:var(--line);overflow:hidden}
.bar i{display:block;height:100%;width:100%;background:var(--seal);transition:width .15s}
.wv{text-align:right;font:700 15px Unbounded,system-ui,sans-serif}.wv small{display:block;font:500 13px Manrope,system-ui,sans-serif;color:var(--mut)}
.stage,.hs{position:relative;border-radius:20px;border:2px solid var(--line);background:radial-gradient(ellipse 60px 16px at 22% 16%,var(--cl) 98%,transparent),radial-gradient(ellipse 80px 18px at 58% 30%,var(--cl) 98%,transparent),linear-gradient(var(--s1),var(--s2));overflow:hidden;user-select:none;-webkit-user-select:none}
.stage{flex:1;min-height:380px;margin-top:12px;touch-action:none;cursor:grab}
.hs{height:300px;margin-top:12px}
.stage::before,.hs::before{content:"";position:absolute;top:7%;right:12%;width:54px;height:54px;border-radius:50%;background:var(--sun);box-shadow:0 0 40px var(--sun)}
.forest{position:absolute;left:0;right:0;bottom:50px;width:100%;height:62%;pointer-events:none}
.stage::after,.hs::after{content:"";position:absolute;left:0;right:0;bottom:0;height:64px;background:var(--gr);z-index:0}
.hw{position:absolute;left:50%;bottom:24px;margin-left:-62px;width:124px;z-index:2}
#hero{display:block;width:124px;height:174px;transition:transform .1s}
#hero.r{transform:translateX(8px)}#hero.l{transform:translateX(-8px) scaleX(-1)}
#sword{transform-origin:62px 64px}#sword.hit{animation:swing .2s ease-out}
.slash{position:absolute;bottom:72px;width:92px;height:92px;border-radius:50%;border:5px solid var(--gold);border-color:transparent var(--gold) transparent transparent;opacity:0;pointer-events:none;z-index:3}
.slash.r{left:calc(50% + 4px)}.slash.l{right:calc(50% + 4px)}
.slash.r.go{animation:slr .24s ease-out}.slash.l.go{animation:sll .24s ease-out}
.z{position:absolute;bottom:24px;left:0;will-change:transform;z-index:1}
.z svg{display:block;width:100%;height:auto;animation:walk .45s ease-in-out infinite alternate}
.z.hit svg{filter:brightness(2)}
.zh{height:4px;background:var(--line);border-radius:9px;margin-bottom:3px}.zh i{display:block;height:100%;width:100%;background:var(--seal);border-radius:9px}
.combo{position:absolute;top:10px;left:0;right:0;text-align:center;font:800 15px Unbounded,system-ui,sans-serif;color:var(--bam);min-height:20px}
.hint{position:absolute;top:34px;left:0;right:0;text-align:center;color:var(--mut);font-size:13px;transition:opacity .4s}
.pop{position:absolute;bottom:150px;font:800 15px Unbounded,system-ui,sans-serif;color:var(--gold);pointer-events:none;white-space:nowrap;transform:translateX(-50%);animation:pop .8s ease-out forwards;z-index:4}
.pop.c{font-size:20px;color:var(--seal)}
#status{position:fixed;left:0;right:0;bottom:calc(76px + env(safe-area-inset-bottom,0px));width:fit-content;max-width:90%;margin:0 auto;padding:6px 14px;border-radius:999px;background:var(--surf);border:2px solid var(--line);font-size:13px;z-index:7;pointer-events:none}
#status:empty{display:none}
h2{font:700 15px Unbounded,system-ui,sans-serif;margin:16px 2px 8px}
h2 small{font:500 13px Manrope,system-ui,sans-serif;color:var(--mut)}
.eq{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
.slot{position:relative;aspect-ratio:1;border:2px solid var(--c,var(--line));border-radius:12px;background:var(--surf);color:var(--ink);font-size:24px;cursor:pointer;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;padding:2px}
.slot small{font:500 9px/1.1 Manrope,system-ui,sans-serif;color:var(--mut);text-align:center}
.slot.e{border-style:dashed;opacity:.55;cursor:default}
button:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin:10px 0 0}
.stats span{background:var(--surf);border:2px solid var(--line);border-radius:10px;padding:6px 2px;text-align:center;font-size:11px;color:var(--mut)}
.stats b{display:block;color:var(--ink);font:700 14px Unbounded,system-ui,sans-serif}
.loot{position:fixed;inset:0;display:none;flex-direction:column;align-items:center;justify-content:center;gap:14px;padding:20px;background:rgba(0,0,0,.62);z-index:8;touch-action:none;user-select:none;-webkit-user-select:none;text-align:center}
.loot.open{display:flex}
.lh{color:#fff;font-size:14px;font-weight:700}
.lc{width:100%;max-width:340px;background:var(--surf);border:2px solid var(--line);border-radius:20px;padding:20px 16px}
.lc .big{font-size:48px}.lc h3{margin:4px 0;font:800 18px Unbounded,system-ui,sans-serif}
.lc p{margin:10px 0;font-size:15px}.lc .m{color:var(--mut);font-size:13px}.lc .u{color:var(--bam)}.lc .d{color:var(--seal)}
.lb{display:flex;flex-direction:column;gap:8px;width:100%;max-width:340px}
.lb button{padding:12px;border-radius:999px;border:2px solid var(--line);background:var(--surf);color:var(--ink);font:700 15px Manrope,system-ui,sans-serif;cursor:pointer}
.lb .pri{background:var(--bam);border-color:var(--bam);color:#fff}
.tabs{position:fixed;left:0;right:0;bottom:0;display:flex;justify-content:center;padding:6px 8px calc(6px + env(safe-area-inset-bottom,0px));background:var(--surf);border-top:2px solid var(--line);z-index:6}
.tabs button{flex:1;max-width:120px;display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 0;border:0;border-radius:12px;background:transparent;color:var(--mut);font:700 12px Manrope,system-ui,sans-serif;cursor:pointer}
.tabs button span{font-size:22px;line-height:1}
.tabs .on{background:var(--line);color:var(--ink)}
.up{display:grid;grid-template-columns:1fr auto;gap:2px 12px;width:100%;margin:0 0 8px;padding:12px 14px;border:2px solid var(--line);border-radius:12px;background:var(--surf);color:inherit;text-align:left;font:inherit;cursor:pointer}
.up span{color:var(--mut);font-size:13px}
.up .cost{grid-row:1/3;grid-column:2;align-self:center;font:700 15px Unbounded,system-ui,sans-serif;color:var(--bam)}
.up[aria-disabled="true"]{opacity:.55}
.hh{position:absolute;top:10px;left:0;right:0;text-align:center;z-index:3}
.hh span{display:inline-block;margin:0 4px;padding:4px 12px;border-radius:999px;background:var(--surf);border:2px solid var(--line);font:700 14px Unbounded,system-ui,sans-serif}
#fhero{position:absolute;left:50%;bottom:24px;width:140px;height:198px;margin-left:-70px;z-index:2;color:var(--ink)}
.lv{display:flex;justify-content:space-between;align-items:center;width:100%;margin:0 0 8px;padding:12px 14px;border:2px solid var(--line);border-radius:12px;background:var(--surf);color:inherit;font:inherit;cursor:pointer}
.lv span{color:var(--mut);font-size:13px}.lv.on{border-color:var(--bam)}
.lk{padding:12px 14px;border:2px dashed var(--line);border-radius:12px;color:var(--mut);font-size:13px;margin-bottom:8px}
@keyframes walk{from{transform:rotate(-3deg)}to{transform:rotate(3deg) translateY(-2px)}}
@keyframes swing{0%{transform:rotate(-70deg)}100%{transform:rotate(0)}}
@keyframes slr{0%{opacity:1;transform:scale(.6) rotate(-30deg)}100%{opacity:0;transform:scale(1.15) rotate(25deg)}}
@keyframes sll{0%{opacity:1;transform:scale(-.6,.6) rotate(-30deg)}100%{opacity:0;transform:scale(-1.15,1.15) rotate(25deg)}}
@keyframes pop{to{margin-bottom:60px;opacity:0}}
@media (prefers-reduced-motion:reduce){*{animation-duration:.01ms!important;transition:none!important}}
</style>
</head>
<body>
<div class="app">
  <div class="top">
    <div class="hp"><div class="hpt" id="hpt"></div><div class="bar" role="progressbar" aria-label="Здоровье"><i id="hpf"></i></div></div>
    <div class="wv"><span id="wv">Уровень 1</span><small id="wl"></small><small id="gold"></small></div>
  </div>
  <section id="p1">
  <div class="stage" id="stage" aria-label="Поле боя: проводите пальцем влево и вправо, чтобы бить зомби">
    <div class="combo" id="combo"></div>
    <div class="hint" id="hint">Бейте зомби свайпом влево и вправо</div>
    <div class="hw"><svg id="hero" class="r" viewBox="0 0 100 140">
      <rect id="legs" x="37" y="96" width="26" height="36" rx="4" fill="#2A3A31"/>
      <rect id="body" x="30" y="52" width="40" height="52" rx="10" fill="#F1F1E8" stroke="currentColor" stroke-width="2"/>
      <rect x="30" y="82" width="40" height="8" fill="#9AA39B"/>
      <circle cx="50" cy="32" r="18" fill="#E9B98F" stroke="currentColor" stroke-width="2"/>
      <path d="M32 30 Q50 6 68 30 Q50 20 32 30Z" fill="#1B1B1B"/>
      <rect x="32" y="26" width="36" height="6" fill="#C2403A"/>
      <path id="helm" d="M30 28 Q50 -4 70 28 L70 22 Q50 -10 30 22Z" fill="#8A958D" stroke="currentColor" stroke-width="2" display="none"/>
      <circle cx="56" cy="36" r="2" fill="#1B1B1B"/><circle cx="64" cy="36" r="2" fill="#1B1B1B"/>
      <g id="sword"><line x1="62" y1="64" x2="84" y2="58" stroke="#E9B98F" stroke-width="7" stroke-linecap="round"/><line id="blade" x1="84" y1="58" x2="100" y2="26" stroke="#9AA7AF" stroke-width="4" stroke-linecap="round"/></g>
    </svg></div>
    <span class="slash l" id="sl"></span><span class="slash r" id="sr"></span>
  </div>
  </section>
  <section id="p2" hidden>
    <div class="hs" id="hs"><div class="hh"><span id="hl"></span><span id="hg"></span></div>
    <svg id="fhero" viewBox="0 0 120 170" aria-label="Герой">
      <rect class="fleg" x="42" y="112" width="15" height="50" rx="5" fill="#2A3A31"/><rect class="fleg" x="63" y="112" width="15" height="50" rx="5" fill="#2A3A31"/>
      <rect x="22" y="62" width="13" height="44" rx="6" fill="#E9B98F" stroke="currentColor" stroke-width="2"/><rect x="85" y="62" width="13" height="44" rx="6" fill="#E9B98F" stroke="currentColor" stroke-width="2"/>
      <rect id="fbody" x="34" y="58" width="52" height="62" rx="12" fill="#F1F1E8" stroke="currentColor" stroke-width="2"/><rect x="34" y="96" width="52" height="9" fill="#9AA39B"/>
      <circle cx="60" cy="34" r="24" fill="#E9B98F" stroke="currentColor" stroke-width="2"/>
      <path d="M36 32 Q60 2 84 32 Q60 20 36 32Z" fill="#1B1B1B"/><rect x="36" y="26" width="48" height="7" fill="#C2403A"/>
      <path id="fhelm" d="M34 32 Q60 -8 86 32 L86 25 Q60 -16 34 25Z" fill="#8A958D" stroke="currentColor" stroke-width="2" display="none"/>
      <circle cx="51" cy="40" r="2.6" fill="#1B1B1B"/><circle cx="69" cy="40" r="2.6" fill="#1B1B1B"/><path d="M53 49 Q60 54 67 49" stroke="#1B1B1B" fill="none" stroke-width="2" stroke-linecap="round"/>
      <line id="fblade" x1="91" y1="92" x2="91" y2="14" stroke="#9AA7AF" stroke-width="5" stroke-linecap="round"/><rect x="84" y="90" width="14" height="6" rx="2" fill="#6B4A2B"/>
    </svg></div>
    <div class="eq" id="eq" style="margin-top:12px"></div>
    <div class="stats" id="stats"></div>
    <h2>Прокачка</h2>
    <div id="ups"></div>
  </section>
  <section id="p3" hidden><h2>Уровни</h2><div id="lvl"></div></section>
  <section id="p4" hidden><h2>Магазин</h2><div class="lk">Скоро здесь появятся покупки. Следите за обновлениями.</div></section>
  <div id="status" aria-live="polite"></div>
  <nav class="tabs"><button id="t1" class="on" aria-selected="true"><span>⚔️</span>Бой</button><button id="t2" aria-selected="false"><span>🥋</span>Герой</button><button id="t3" aria-selected="false"><span>🗺️</span>Уровни</button><button id="t4" aria-selected="false"><span>🛒</span>Магазин</button></nav>
</div>

<div class="loot" id="loot" role="dialog" aria-modal="true" aria-label="Новый предмет">
  <div class="lh">↑ Свайп вверх: надеть</div>
  <div class="lc" id="lc"></div>
  <div class="lh">↓ Свайп вниз: продать</div>
  <div class="lb"><button class="pri" id="leq">Надеть</button><button id="lsell"></button></div>
</div>

<script>
const $=s=>document.querySelector(s);
const tg=window.Telegram&&window.Telegram.WebApp;
if(tg){try{tg.ready();tg.expand();tg.disableVerticalSwipes&&tg.disableVerticalSwipes()}catch(e){}}
const hap=t=>{try{tg&&tg.HapticFeedback.impactOccurred(t)}catch(e){}};
const KEY='dodzyo-v2';
let S={wave:1,best:1,nid:1,gold:0,str:0,vit:0,pity:0,eq:{}};
try{const r=localStorage.getItem(KEY);if(r){const o=JSON.parse(r);S={wave:o.wave||1,best:o.best||o.wave||1,nid:o.nid||1,gold:o.gold||0,str:o.str||0,vit:o.vit||0,pity:o.pity||0,eq:o.eq||{}}}}catch(e){}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
setInterval(save,3000);document.addEventListener('visibilitychange',save);

const SLOTS=['w','h','a','b','t'];
const IC={w:'⚔️',h:'🪖',a:'🛡️',b:'👢',t:'💎'};
const SN={w:'Оружие',h:'Шлем',a:'Броня',b:'Ботинки',t:'Артефакт'};
const BASE={w:{dmg:3},h:{hp:12,def:2},a:{hp:20,def:4},b:{hp:8,dodge:3}};
const ART={crit:6,luck:8,heal:2,slow:6};
const ARTN={crit:'Клык упыря',luck:'Монета удачи',heal:'Кровавый камень',slow:'Ледяной амулет'};
const NAMES={w:['Ржавый меч','Стальной клинок','Меч охотника','Рассветный клинок','Клинок бездны'],h:['Кожаный шлем','Железный шлем','Шлем стража','Корона рассвета','Шлем бездны'],a:['Кожаный жилет','Кольчуга','Латы стража','Доспех рассвета','Доспех бездны'],b:['Потёртые сапоги','Крепкие ботинки','Сапоги охотника','Сапоги ветра','Сапоги бездны']};
const RN=['Обычный','Редкий','Эпический','Легендарный','Мифический'];
const RC=['#8A958D','#3F7FD0','#9A5BD1','#D9A21B','#E2457A'];
const RM=[1,1.4,2,3,4.5];
const L={dmg:'урон',hp:'здоровье',def:'% защиты',dodge:'% уклонения',crit:'% крита',luck:'удачи',heal:'лечения за убийство',slow:'% замедления зомби'};
const W8={dmg:3,hp:.5,def:2,dodge:2,crit:2,luck:1,heal:3,slow:1.5};
const score=it=>it?Object.keys(it.s).reduce((a,k)=>a+it.s[k]*W8[k],0):0;
const rnd=a=>a[Math.floor(Math.random()*a.length)];

/* Баланс лута. Редкость открывается по волнам: UNL = с какой волны, SPAN = за сколько волн шанс вырастает до максимума */
const DROP=.02,PITY=.003;
const UNL=[0,5,15,40,100],SPAN=[1,10,20,40,60],WT=[100,30,8,2,.5];
function rollR(wave,luck){
  const w=WT.map((x,r)=>r?x*Math.min(1,Math.max(0,(wave-UNL[r])/SPAN[r]))*(1+Math.min(luck,300)/100):x);
  let x=Math.random()*w.reduce((p,q)=>p+q);
  for(let r=0;r<5;r++){x-=w[r];if(x<0)return r}return 0;
}
function mk(slot,wave,luck){
  const r=rollR(wave,luck);
  let base=BASE[slot],name;
  if(slot==='t'){const k=rnd(Object.keys(ART));base={[k]:ART[k]};name=ARTN[k]}else name=NAMES[slot][r];
  const s={};for(const k in base)s[k]=Math.max(1,Math.round(base[k]*(1+wave*.25)*RM[r]));
  return{id:S.nid++,slot,r,s,n:name,l:wave};
}
let ST;
function calc(){
  ST={dmg:4+S.str*2,hp:100+S.vit*15,def:0,dodge:0,crit:0,luck:0,heal:0,slow:0};
  SLOTS.forEach(k=>{const it=S.eq[k];if(it)for(const q in it.s)ST[q]+=it.s[q]});
  ST.def=Math.min(60,ST.def);ST.dodge=Math.min(50,ST.dodge);ST.crit=Math.min(75,ST.crit);ST.slow=Math.min(50,ST.slow);
}
calc();let hp=ST.hp;

function look(){
  const E=S.eq,c=k=>E[k]?RC[E[k].r]:null;
  const set=(q,at,v)=>document.querySelectorAll(q).forEach(e=>e.setAttribute(at,v));
  set('#body,#fbody','fill',c('a')||'#F1F1E8');
  set('#legs,.fleg','fill',c('b')||'#2A3A31');
  set('#blade,#fblade','stroke',c('w')||'#9AA7AF');
  set('#helm,#fhelm','display',E.h?'inline':'none');if(E.h)set('#helm,#fhelm','fill',c('h'));
}

/* интерфейс */
function renderHP(){
  $('#hpt').textContent='❤ '+Math.max(0,Math.ceil(hp))+' / '+ST.hp;
  $('#hpf').style.width=Math.max(0,hp/ST.hp*100)+'%';
}
function renderWave(){
  $('#wv').textContent='Уровень '+S.wave;
  $('#wl').textContent=W.brk>0?'передышка':'осталось '+(W.total-W.killed);
}
function renderUI(){
  calc();look();renderHP();
  $('#gold').textContent='🪙 '+S.gold;
  $('#hl').textContent='Уровень героя '+(1+S.str+S.vit);$('#hg').textContent='🪙 '+S.gold;renderLevels();
  $('#ups').innerHTML=UPS.map(u=>{const c=ucost(u.k);return `<button class="up" data-k="${u.k}" aria-disabled="${S.gold<c}"><b>${u.n}, ур. ${S[u.k]}</b><span>${u.d}, сейчас +${S[u.k]*u.v}</span><span class="cost">${c} 🪙</span></button>`}).join('');
  $('#eq').innerHTML=SLOTS.map(k=>{const it=S.eq[k];
    return `<div class="slot${it?'':' e'}" ${it?`style="--c:${RC[it.r]}"`:''}>${IC[k]}<small>${it?it.n:SN[k]}</small></div>`}).join('');
  const sv=[['dmg','Урон'],['hp','Здоровье'],['def','Защита'],['dodge','Уклон'],['crit','Крит'],['luck','Удача'],['heal','Лечение'],['slow','Замедл.']];
  $('#stats').innerHTML=sv.map(([k,n])=>`<span><b>${ST[k]}${['def','dodge','crit','slow'].includes(k)?'%':''}</b>${n}</span>`).join('');
}
const UPS=[{k:'str',n:'Сила',d:'+2 урона за уровень',v:2},{k:'vit',n:'Здоровье',d:'+15 здоровья за уровень',v:15}];
const ucost=k=>Math.round(15*Math.pow(1.15,S[k]));
$('#ups').addEventListener('click',e=>{
  const b=e.target.closest('.up');if(!b)return;const k=b.dataset.k,c=ucost(k);
  if(S.gold<c){say('Не хватает золота: нужно '+c+'.');return}
  const old=ST.hp;S.gold-=c;S[k]++;calc();hp=Math.min(ST.hp,hp+Math.max(0,ST.hp-old));hap('medium');save();renderUI();
});
let tab='fight',lvShown=20;
const TABS=['fight','hero','lvls','shop'];
function setTab(t){tab=t;TABS.forEach((n,i)=>{$('#p'+(i+1)).hidden=t!==n;$('#t'+(i+1)).classList.toggle('on',t===n);$('#t'+(i+1)).setAttribute('aria-selected',t===n)});renderUI()}
TABS.forEach((n,i)=>$('#t'+(i+1)).onclick=()=>setTab(n));
/* уровни: бесконечный список, открывается следующий после победы */
function renderLevels(){
  const top=S.best,low=Math.max(1,top-lvShown+1);
  let h=`<div class="lk">🔒 Уровень ${top+1} откроется после победы на уровне ${top}. Уровней бесконечно много. Прошлые уровни можно проходить заново ради золота и вещей.</div>`;
  for(let l=top;l>=low;l--)h+=`<button class="lv${l===S.wave?' on':''}" data-l="${l}"><b>Уровень ${l}${l%10===0?' 👹':''}</b><span>${l===S.wave?'сейчас':l===top?'новый':'пройден'}</span></button>`;
  if(low>1)h+='<button class="lv" id="more"><b>Показать ещё</b></button>';
  $('#lvl').innerHTML=h;
}
$('#lvl').addEventListener('click',e=>{
  if(e.target.closest('#more')){lvShown+=20;renderLevels();return}
  const b=e.target.closest('.lv[data-l]');if(!b)return;
  zs.forEach(z=>z.el.remove());zs=[];S.wave=+b.dataset.l;hp=ST.hp;combo=0;startWave();save();setTab('fight');
});
/* фон: небо уже в CSS, лес рисуем деревьями в три слоя */
function forest(host){
  let sd=7;const R=()=>(sd=(sd*9301+49297)%233280)/233280;
  const tree=(x,b,H)=>{const W=H*.32;return `<polygon points="${x},${b-H} ${x+W*.35},${b-H*.62} ${x+W*.2},${b-H*.62} ${x+W*.55},${b-H*.28} ${x+W*.35},${b-H*.28} ${x+W*.75},${b} ${x-W*.75},${b} ${x-W*.35},${b-H*.28} ${x-W*.55},${b-H*.28} ${x-W*.2},${b-H*.62} ${x-W*.35},${b-H*.62}"/>`};
  let g='';
  [['--f1',30,236,90,130],['--f2',24,240,110,170],['--f3',18,244,130,220]].forEach(([v,n,b,lo,hi])=>{
    g+=`<g style="fill:var(${v})">`;for(let i=0;i<n;i++)g+=tree(Math.round(-10+R()*420),b,Math.round(lo+R()*(hi-lo)));g+='</g>'});
  host.insertAdjacentHTML('afterbegin',`<svg class="forest" viewBox="0 0 400 240" preserveAspectRatio="xMidYMax slice" aria-hidden="true">${g}</svg>`);
}
forest($('#stage'));forest($('#hs'));
/* лут: игра на паузе, свайп вверх надевает, свайп вниз продаёт */
let loot=null;
const price=it=>Math.max(1,Math.round(score(it)*(1+it.r*.5)*.8));
function showLoot(it){
  loot=it;$('#lc').style.borderColor=RC[it.r];const cur=S.eq[it.slot];
  const keys=[...new Set([...Object.keys(it.s),...(cur?Object.keys(cur.s):[])])];
  const lines=keys.map(k=>{const v=it.s[k]||0,d=v-(cur?cur.s[k]||0:0);
    return `+${v} ${L[k]}`+(cur&&d?` <span class="${d>0?'u':'d'}">(${d>0?'+':''}${d})</span>`:'')}).join('<br>');
  $('#lc').innerHTML=`<div class="big">${IC[it.slot]}</div><h3 style="color:${RC[it.r]}">${it.n}</h3><div class="m">${RN[it.r]}, ${SN[it.slot].toLowerCase()}, ур. ${it.l||1}</div><p>${lines}</p><div class="m">${cur?'Сейчас надето: '+cur.n+' (заменённая вещь будет продана)':'Этот слот пока пуст'}</div>`;
  $('#lsell').textContent='Продать за '+price(it)+' 🪙';
  $('#loot').classList.add('open');hap('medium');
}
function resolve(act){
  if(!loot)return;const it=loot,prev=S.eq[it.slot];loot=null;$('#loot').classList.remove('open');
  if(act==='eq'){
    const old=ST.hp;S.eq[it.slot]=it;let g=prev?price(prev):0;S.gold+=g;calc();hp=Math.min(ST.hp,hp+Math.max(0,ST.hp-old));
    say('Надето: '+it.n+'.'+(g?' Старая вещь продана за '+g+' золота.':''));
  }else{S.gold+=price(it);say('Продано: '+it.n+', +'+price(it)+' золота.')}
  hap('light');save();renderUI();
}
const lo=$('#loot');let ly=null;
lo.addEventListener('pointerdown',e=>{if(e.target.closest('button'))return;ly=e.clientY;lo.setPointerCapture(e.pointerId)});
lo.addEventListener('pointermove',e=>{if(ly===null)return;const d=e.clientY-ly;if(Math.abs(d)>=50){ly=null;resolve(d<0?'eq':'sell')}});
lo.addEventListener('pointerup',()=>{ly=null});
$('#leq').onclick=()=>resolve('eq');$('#lsell').onclick=()=>resolve('sell');
window.addEventListener('keydown',e=>{if(e.key==='ArrowUp')resolve('eq');if(e.key==='ArrowDown')resolve('sell')});
let st;function say(t){$('#status').textContent=t;clearTimeout(st);st=setTimeout(()=>$('#status').textContent='',2800)}

/* бой */
const stage=$('#stage');
const ZT=[{hp:1,sp:1,dmg:1,s:1,c:'#6FA35B'},{hp:.6,sp:1.8,dmg:.7,s:.85,c:'#B4C24F'},{hp:3,sp:.6,dmg:2,s:1.3,c:'#4E8C7A'},{hp:14,sp:.5,dmg:2.5,s:1.8,c:'#7A3F6E'}];
const ZS='<svg viewBox="0 0 50 90"><rect x="15" y="52" width="8" height="35" rx="3" fill="#35423A"/><rect x="27" y="52" width="8" height="35" rx="3" fill="#35423A"/><rect x="12" y="28" width="26" height="30" rx="7" fill="#5B6B7A"/><rect x="34" y="33" width="15" height="6" rx="3" fill="var(--zc)"/><rect x="34" y="44" width="15" height="6" rx="3" fill="var(--zc)"/><circle cx="25" cy="17" r="13" fill="var(--zc)" stroke="#1D2B22" stroke-width="2"/><circle cx="30" cy="15" r="3" fill="#fff"/><circle cx="31" cy="15" r="1.4" fill="#C2403A"/><rect x="24" y="23" width="10" height="3" rx="1" fill="#1D2B22"/></svg>';
let zs=[],W={total:0,spawned:0,killed:0,t:0,brk:0},combo=0,lastDir='',lastT=0;
const half=()=>stage.clientWidth/2;
function startWave(){W={total:Math.min(40,6+Math.floor(S.wave*.8)),spawned:0,killed:0,t:.4,brk:0};renderWave()}
function spawn(){
  const roll=Math.random(),tt=S.wave>=5?Math.min(.25,.08+S.wave*.003):0,ft=S.wave>=3?tt+Math.min(.25,.12+S.wave*.004):0;
  const boss=S.wave%10===0&&W.spawned===W.total-1,T=boss?ZT[3]:roll<tt?ZT[2]:roll<ft?ZT[1]:ZT[0];
  const side=Math.random()<.5?-1:1,w=Math.round(52*T.s),max=Math.round((4+S.wave*2.5)*Math.pow(1.03,S.wave)*T.hp);
  const el=document.createElement('div');el.className='z';el.style.width=w+'px';el.style.setProperty('--zc',T.c);el.style.bottom=(24+Math.round(Math.random()*20))+'px';
  el.innerHTML='<div class="zh"><i></i></div>'+ZS;stage.appendChild(el);
  zs.push({side,d:half()+30,hp:max,max,sp:(40+Math.min(S.wave*1.5,70))*T.sp,dmg:Math.round((5+S.wave*1.5)*Math.pow(1.02,S.wave)*T.dmg),at:.4,w,el,tank:T===ZT[2],boss,kb:16/(T.s*T.s)});
  W.spawned++;if(boss)say('Появился босс!');
}
function pop(t,x,cls,col){const n=document.createElement('div');n.className='pop '+(cls||'');n.textContent=t;n.style.left=x+'px';if(col)n.style.color=col;stage.appendChild(n);n.addEventListener('animationend',()=>n.remove())}
const zx=z=>half()+z.side*z.d;
function place(z,h){z.el.style.transform=`translateX(${h+z.side*z.d-z.w/2}px) scaleX(${-z.side})`}
function hurt(z){
  if(Math.random()*100<ST.dodge){pop('Уклон',half(),'','#3F7FD0');return}
  const d=Math.max(1,Math.round(z.dmg*(1-ST.def/100)));hp-=d;pop('-'+d,half(),'c','#C2403A');hap('heavy');renderHP();
  if(hp<=0)die();
}
function die(){zs.forEach(z=>z.el.remove());zs=[];hp=ST.hp;say('Вы пали. Повторяем уровень '+S.wave+'.');W.brk=1.5;renderHP();renderWave()}
function kill(z){
  z.el.remove();zs.splice(zs.indexOf(z),1);W.killed++;
  if(ST.heal){hp=Math.min(ST.hp,hp+ST.heal);renderHP()}
  S.gold+=1+Math.floor(S.wave/3);S.pity=(S.pity||0)+1;
  const ch=(DROP+S.pity*PITY+(z.tank?.1:0))*(1+Math.min(ST.luck,200)/200);
  $('#gold').textContent='🪙 '+S.gold;
  if(z.boss||Math.random()<ch){S.pity=0;showLoot(mk(rnd(SLOTS),S.wave,ST.luck+(z.boss?150:0)))}
  renderWave();
}
function strike(dir){
  if(loot||tab!=='fight')return;
  const side=dir==='r'?1:-1,now=performance.now();
  const hero=$('#hero');hero.className.baseVal=dir;
  const sw=$('#sword');sw.classList.remove('hit');void sw.getBoundingClientRect();sw.classList.add('hit');
  const sl=$(dir==='l'?'#sl':'#sr');sl.classList.remove('go');void sl.offsetWidth;sl.classList.add('go');
  $('#hint').style.opacity=0;
  const reach=half()-20;let t=null;for(const z of zs)if(z.side===side&&z.d<=reach&&(!t||z.d<t.d))t=z;
  if(!t){hap('light');return}
  if(now-lastT>1200)combo=0;
  if(dir!==lastDir)combo=Math.min(10,combo+1);
  lastDir=dir;lastT=now;
  const crit=Math.random()*100<ST.crit,dmg=Math.max(1,Math.round(ST.dmg*(1+combo*.05)*(crit?2:1)));
  t.hp-=dmg;t.d=Math.min(t.d+t.kb,half()+20);
  t.el.firstChild.firstChild.style.width=Math.max(0,t.hp/t.max*100)+'%';
  t.el.classList.add('hit');setTimeout(()=>t.el.classList.remove('hit'),80);
  pop(dmg+(crit?'!':''),zx(t),crit?'c':'');
  $('#combo').textContent=combo>1?'Серия ×'+(1+combo*.05).toFixed(2):'';
  hap(crit?'medium':'light');
  if(t.hp<=0)kill(t);
}
let ax=null;
stage.addEventListener('pointerdown',e=>{ax=e.clientX;stage.setPointerCapture(e.pointerId)});
stage.addEventListener('pointermove',e=>{if(ax===null)return;const d=e.clientX-ax;if(Math.abs(d)>=36){strike(d>0?'r':'l');ax=e.clientX}});
const end=()=>{ax=null};stage.addEventListener('pointerup',end);stage.addEventListener('pointercancel',end);
window.addEventListener('keydown',e=>{if(e.key==='ArrowLeft')strike('l');if(e.key==='ArrowRight')strike('r')});

let last=0;
function loop(ts){
  requestAnimationFrame(loop);
  const dt=Math.min(.05,(ts-last)/1000||0);last=ts;
  if(loot||tab!=='fight')return;
  if(W.brk>0){W.brk-=dt;if(W.brk<=0)startWave();return}
  if(W.spawned<W.total){W.t-=dt;if(W.t<=0){spawn();W.t=Math.max(.35,1.6-S.wave*.05)}}
  const h=half();
  for(const z of zs.slice()){
    if(z.d>52)z.d-=z.sp*(1-ST.slow/100)*dt;
    else{z.at-=dt;if(z.at<=0){z.at=1;hurt(z);if(hp<=0)return}}
    place(z,h);
  }
  if(W.spawned===W.total&&!zs.length){if(S.wave===S.best){S.best++;S.wave++}hp=ST.hp;say('Уровень пройден. Здоровье восстановлено.');save();W.brk=1.5;renderHP();renderWave()}
}

renderUI();startWave();requestAnimationFrame(loop);
</script>
</body>
</html>
Uploading index.html…]()
