<!doctype html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>AI Cycle Grid EA</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@500;600;700&family=IBM+Plex+Sans+Thai:wght@300;400;500;600&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#050b1c; --bg2:#0a1530; --panel:#0c1a38; --panel2:#102248; --line:#1c3866;
  --cyan:#3cc8ff; --gold:#ffbe3c; --green:#46dc8c; --red:#ff5a5a; --fg:#eaf2ff; --dim:#8fa6cc;
  --display:"Chakra Petch","IBM Plex Sans Thai",system-ui,sans-serif;
  --body:"IBM Plex Sans Thai","Noto Sans Thai",system-ui,sans-serif;
  --mono:"JetBrains Mono",ui-monospace,Menlo,monospace;
  color-scheme:dark;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--fg);font:400 16px/1.7 var(--body);padding-block:0;overflow-x:hidden;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:60;background:var(--bg)}
a{color:inherit;text-decoration:none}
h1,h2,h3{font-family:var(--display);margin:0;line-height:1.12;text-wrap:balance}
.wrap{max-width:1160px;margin-inline:auto}
section{padding-block:clamp(56px,9vw,110px);position:relative}
.eyebrow{font:600 13px/1 var(--mono);letter-spacing:.18em;text-transform:uppercase;color:var(--gold);display:flex;align-items:center;gap:10px;margin-bottom:16px}
.eyebrow::before{content:"";width:28px;height:2px;background:var(--gold);box-shadow:0 0 10px var(--gold)}
h2{font-size:clamp(30px,5vw,52px);font-weight:700}
.lead{color:var(--dim);max-width:62ch;margin:14px 0 0;font-size:17px}
#net{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none}
#glow{position:fixed;left:0;top:0;width:520px;height:520px;margin:-260px 0 0 -260px;border-radius:50%;pointer-events:none;z-index:-1;
  background:radial-gradient(circle,rgba(60,200,255,.16),transparent 62%);transform:translate(-999px,-999px);will-change:transform}

/* nav */
nav{position:sticky;top:env(safe-area-inset-top,0px);z-index:50;margin-inline:calc(-1*max(16px,env(safe-area-inset-left,0px)));padding:12px max(16px,env(safe-area-inset-right,0px)) 12px max(16px,env(safe-area-inset-left,0px));
  backdrop-filter:blur(14px);background:rgba(5,11,28,.72);border-bottom:1px solid rgba(60,200,255,.14)}
nav .in{max-width:1160px;margin-inline:auto;display:flex;align-items:center;justify-content:space-between;gap:16px}
.logo{font:700 20px/1 var(--display);letter-spacing:.04em;display:flex;align-items:center;gap:10px;white-space:nowrap}
.logo i{width:12px;height:12px;border-radius:50%;background:var(--gold);box-shadow:0 0 0 0 rgba(255,190,60,.7);animation:pulse 2s infinite}
@keyframes pulse{70%{box-shadow:0 0 0 12px rgba(255,190,60,0)}100%{box-shadow:0 0 0 0 rgba(255,190,60,0)}}
nav ul{display:flex;gap:22px;list-style:none;margin:0;padding:0;font-size:14px;color:var(--dim)}
nav ul a:hover{color:var(--cyan)}
@media(max-width:760px){nav ul{display:none}}

/* hero */
.hero{padding-top:clamp(40px,7vw,88px);padding-bottom:clamp(40px,6vw,80px)}
.hero .grid{display:grid;grid-template-columns:1.05fr .95fr;gap:clamp(28px,5vw,64px);align-items:center}
@media(max-width:900px){.hero .grid{grid-template-columns:1fr}}
.tag{display:inline-flex;gap:10px;align-items:center;font:600 12px/1 var(--mono);color:var(--cyan);border:1px solid rgba(60,200,255,.35);padding:9px 14px;border-radius:99px;background:rgba(60,200,255,.07);letter-spacing:.1em}
.tag b{width:7px;height:7px;border-radius:50%;background:var(--green);box-shadow:0 0 10px var(--green);animation:blink 1.2s infinite}
@keyframes blink{50%{opacity:.25}}
h1{font-size:clamp(44px,8.4vw,96px);font-weight:700;letter-spacing:-.01em;margin:22px 0 18px}
h1 .g{background:linear-gradient(100deg,var(--cyan),#9be7ff 35%,var(--gold) 70%,var(--cyan));background-size:220% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 6s linear infinite}
@keyframes shine{to{background-position:-220% 0}}
h1:hover{animation:glitch .35s steps(2) 1}
@keyframes glitch{0%{text-shadow:3px 0 var(--red),-3px 0 var(--cyan)}50%{text-shadow:-3px 0 var(--red),3px 0 var(--cyan);transform:translateX(2px)}100%{text-shadow:none}}
.sub{font-size:clamp(18px,2.4vw,23px);color:var(--fg);max-width:34ch}
.rot{color:var(--gold);font-family:var(--display);font-weight:600;border-right:3px solid var(--gold);padding-right:6px;white-space:nowrap}
.cta{display:flex;flex-wrap:wrap;gap:14px;margin-top:30px}
.btn{position:relative;font:600 16px/1 var(--display);padding:16px 26px;border-radius:12px;border:1px solid var(--cyan);color:var(--bg);background:linear-gradient(135deg,var(--cyan),#8be3ff);cursor:pointer;overflow:hidden;transition:transform .2s,box-shadow .2s;box-shadow:0 0 0 rgba(60,200,255,0)}
.btn:hover{transform:translateY(-3px);box-shadow:0 10px 36px rgba(60,200,255,.45)}
.btn::after{content:"";position:absolute;top:0;left:-60%;width:40%;height:100%;background:linear-gradient(100deg,transparent,rgba(255,255,255,.7),transparent);transform:skewX(-20deg);animation:sweep 3.4s infinite}
@keyframes sweep{60%,100%{left:140%}}
.btn.ghost{background:transparent;color:var(--fg);border-color:var(--line)}
.btn.ghost:hover{border-color:var(--gold);box-shadow:0 10px 36px rgba(255,190,60,.2)}
.btn.ghost::after{display:none}
.btn:focus-visible,input:focus-visible,select:focus-visible,button:focus-visible{outline:2px solid var(--gold);outline-offset:3px}

/* terminal */
.term{position:relative;border-radius:18px;padding:2px;background:conic-gradient(from var(--a,0deg),var(--cyan),transparent 25%,var(--gold),transparent 60%,var(--cyan));animation:spin 7s linear infinite}
@property --a{syntax:"<angle>";inherits:false;initial-value:0deg}
@keyframes spin{to{--a:360deg}}
.term .box{border-radius:16px;background:linear-gradient(180deg,var(--panel2),var(--bg2));overflow:hidden;position:relative}
.term .bar{display:flex;justify-content:space-between;align-items:center;padding:12px 16px;font:600 12px/1 var(--mono);color:var(--dim);border-bottom:1px solid var(--line)}
.term .bar span:first-child{color:var(--gold)}
#hc{display:block;width:100%;height:300px}
.term .box::after{content:"";position:absolute;inset:0;pointer-events:none;background:repeating-linear-gradient(0deg,rgba(255,255,255,.025) 0 1px,transparent 1px 3px)}
.hud{display:grid;grid-template-columns:repeat(3,1fr);border-top:1px solid var(--line)}
.hud div{padding:14px 16px;border-right:1px solid var(--line);min-width:0}
.hud div:last-child{border:0}
.hud small{display:block;font:400 11px/1 var(--mono);color:var(--dim);letter-spacing:.1em;margin-bottom:8px}
.hud b{font:600 15px/1.2 var(--mono);display:block;overflow-wrap:anywhere}
.ok{color:var(--green)}.wt{color:var(--gold)}.no{color:var(--red)}

/* ticker */
.ticker{margin-inline:calc(-1*max(16px,env(safe-area-inset-left,0px)));border-block:1px solid var(--line);background:rgba(10,21,48,.7);overflow:hidden;white-space:nowrap}
.ticker div{display:inline-block;padding:12px 0;animation:mq 38s linear infinite;font:500 13px/1 var(--mono);color:var(--dim)}
.ticker span{margin-right:44px}.ticker em{font-style:normal;color:var(--cyan)}
@keyframes mq{to{transform:translateX(-50%)}}

/* stats */
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:8px}
@media(max-width:760px){.stats{grid-template-columns:repeat(2,1fr)}}
.stat{padding:26px 18px;border:1px solid var(--line);border-radius:16px;background:linear-gradient(160deg,var(--panel),transparent);text-align:left}
.stat b{font:700 clamp(34px,5vw,54px)/1 var(--display);color:var(--fg);display:block}
.stat b sup{font-size:.45em;color:var(--gold);margin-left:4px;vertical-align:top}
.stat span{color:var(--dim);font-size:14px}

/* pipeline */
.pipe{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:40px;position:relative}
@media(max-width:900px){.pipe{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.pipe{grid-template-columns:1fr}}
.card{position:relative;padding:26px 24px 28px;border-radius:18px;border:1px solid var(--line);background:linear-gradient(165deg,var(--panel2),var(--panel));transform-style:preserve-3d;transition:transform .15s ease-out,border-color .25s,box-shadow .25s;overflow:hidden;min-width:0}
.card::before{content:"";position:absolute;inset:0;background:radial-gradient(420px circle at var(--mx,50%) var(--my,0%),rgba(60,200,255,.18),transparent 45%);opacity:0;transition:opacity .3s}
.card:hover{border-color:var(--cyan);box-shadow:0 18px 50px rgba(0,0,0,.5)}
.card:hover::before{opacity:1}
.card svg{width:54px;height:54px;margin-bottom:16px;overflow:visible}
.card svg *{fill:none;stroke:var(--cyan);stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.card svg .gd{stroke:var(--gold)}
.card h3{font-size:22px;margin-bottom:8px}
.card p{margin:0;color:var(--dim);font-size:15px}
.card .n{position:absolute;right:18px;top:14px;font:700 13px/1 var(--mono);color:var(--gold)}
.dash{stroke-dasharray:6 6;animation:dash 1.4s linear infinite}
@keyframes dash{to{stroke-dashoffset:-24}}

/* panel layouts */
.two{display:grid;grid-template-columns:1fr 1fr;gap:clamp(24px,4vw,56px);align-items:start;margin-top:40px}
@media(max-width:900px){.two{grid-template-columns:1fr}}
.pane{border:1px solid var(--line);border-radius:18px;background:linear-gradient(170deg,var(--panel2),var(--panel));padding:clamp(18px,3vw,30px);min-width:0}
.sw{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:16px 0;border-bottom:1px dashed var(--line)}
.sw:last-of-type{border:0}
.sw label{cursor:pointer;flex:1;min-width:0}
.sw label b{display:block;font:600 18px/1.3 var(--display)}
.sw label small{color:var(--dim);font:400 12px/1.4 var(--mono)}
.sw input{appearance:none;width:56px;height:30px;border-radius:30px;background:#16264a;border:1px solid var(--line);position:relative;cursor:pointer;transition:.25s;flex:none}
.sw input::after{content:"";position:absolute;top:3px;left:3px;width:22px;height:22px;border-radius:50%;background:var(--dim);transition:.25s}
.sw input:checked{background:rgba(70,220,140,.2);border-color:var(--green)}
.sw input:checked::after{left:29px;background:var(--green);box-shadow:0 0 14px var(--green)}
.ring{width:min(100%,240px);aspect-ratio:1;margin:0 auto;position:relative}
.ring svg{width:100%;height:100%;transform:rotate(-90deg)}
.ring circle{fill:none;stroke-width:14}
.ring .bg{stroke:#14264b}
.ring .fg{stroke:var(--gold);stroke-linecap:round;transition:stroke-dashoffset .7s cubic-bezier(.2,.8,.2,1),stroke .4s;filter:drop-shadow(0 0 8px currentColor)}
.ring .c{position:absolute;inset:0;display:grid;place-content:center;text-align:center}
.ring .c b{font:700 54px/1 var(--display)}
.ring .c small{font:400 12px/1 var(--mono);color:var(--dim);margin-top:6px}
.verdict{margin-top:22px;text-align:center;padding:18px;border-radius:14px;font:700 clamp(22px,4vw,30px)/1.2 var(--mono);border:1px solid var(--line);transition:.35s}
.verdict.ok{background:rgba(70,220,140,.1);border-color:var(--green);box-shadow:0 0 40px rgba(70,220,140,.25) inset,0 0 30px rgba(70,220,140,.15)}
.verdict.wt{background:rgba(255,190,60,.08);border-color:var(--gold)}

/* simulator */
#gc{display:block;width:100%;height:340px;border-radius:12px;background:#07102a;border:1px solid var(--line)}
.ctl{display:flex;flex-wrap:wrap;gap:10px;margin-top:14px;align-items:center}
.chip{font:600 14px/1 var(--display);padding:12px 18px;border-radius:10px;border:1px solid var(--line);background:var(--panel);color:var(--fg);cursor:pointer;transition:.2s}
.chip:hover{border-color:var(--cyan);color:var(--cyan)}
.chip[aria-pressed="true"]{background:rgba(60,200,255,.14);border-color:var(--cyan);color:var(--cyan)}
select{font:500 14px var(--mono);background:var(--panel);color:var(--fg);border:1px solid var(--line);border-radius:10px;padding:11px 12px}
.kpis{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:14px}
@media(max-width:620px){.kpis{grid-template-columns:repeat(2,1fr)}}
.kpi{padding:12px 14px;border:1px solid var(--line);border-radius:12px;background:rgba(5,11,28,.5);min-width:0}
.kpi small{display:block;font:400 11px/1 var(--mono);color:var(--dim);letter-spacing:.08em;margin-bottom:8px}
.kpi b{font:600 20px/1 var(--mono);overflow-wrap:anywhere}
#log{margin:14px 0 0;padding:0;list-style:none;font:400 13px/1.9 var(--mono);color:var(--dim);min-height:7.2em}
#log li{animation:in .4s}
@keyframes in{from{opacity:0;transform:translateX(-10px)}}

/* stress */
input[type=range]{width:100%;accent-color:var(--gold);height:30px}
.bars{display:grid;grid-template-columns:repeat(8,1fr);gap:8px;align-items:end;height:200px;margin-top:20px;position:relative}
.bar1{background:linear-gradient(180deg,var(--red),#8b2a3a);border-radius:6px 6px 2px 2px;min-height:3px;transition:height .25s;position:relative}
.bar1.zero{background:#1a2c52}
.bar1 span{position:absolute;bottom:-26px;left:50%;transform:translateX(-50%);font:400 11px/1 var(--mono);color:var(--dim)}
.big{font:700 clamp(34px,6vw,58px)/1 var(--display);margin-top:36px}
.meter{height:12px;border-radius:12px;background:#14264b;position:relative;margin-top:14px;overflow:visible}
.meter i{position:absolute;inset:0 auto 0 0;border-radius:12px;background:linear-gradient(90deg,var(--green),var(--gold),var(--red));transition:width .25s}
.meter u{position:absolute;top:-8px;bottom:-8px;width:2px;background:var(--fg)}
.meter u::after{content:"ตัดขาดทุน 10%";position:absolute;top:-22px;right:-6px;font:400 11px/1 var(--mono);color:var(--fg);white-space:nowrap;text-decoration:none}
.warn{border:1px solid rgba(255,150,80,.5);background:linear-gradient(160deg,rgba(255,150,80,.09),transparent);border-radius:18px;padding:clamp(20px,3vw,34px)}
.warn h3{color:#ffa55a;font-size:24px;margin-bottom:10px}
.warn ul{margin:10px 0 0;padding-left:20px;color:var(--dim)}
footer{padding-block:48px 70px;color:var(--dim);font-size:14px;border-top:1px solid var(--line);margin-top:40px}

/* faq */
.dirs{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:34px}
@media(max-width:560px){.dirs{grid-template-columns:1fr}}
.dir{display:flex;align-items:center;gap:18px;padding:22px 24px;border-radius:18px;border:1px solid var(--line);background:var(--panel);min-width:0}
.dir svg{width:56px;height:56px;flex:none;overflow:visible}
.dir svg *{fill:none;stroke-width:3;stroke-linecap:round;stroke-linejoin:round}
.dir b{font:700 24px/1.2 var(--display);display:block}
.dir span{font:700 18px/1 var(--mono)}
.dir.up{border-color:rgba(70,220,140,.5);background:linear-gradient(160deg,rgba(70,220,140,.1),var(--panel))}
.dir.up svg *{stroke:var(--green)}.dir.up span{color:var(--green)}
.dir.dn{border-color:rgba(255,90,90,.5);background:linear-gradient(160deg,rgba(255,90,90,.1),var(--panel))}
.dir.dn svg *{stroke:var(--red)}.dir.dn span{color:var(--red)}
.faq{display:grid;gap:12px;margin-top:30px}
.q{border:1px solid var(--line);border-radius:16px;background:linear-gradient(170deg,var(--panel2),var(--panel));transition:border-color .25s}
.q:hover,.q[open]{border-color:var(--cyan)}
.q summary{list-style:none;cursor:pointer;padding:20px 22px;font:600 clamp(17px,2.4vw,21px)/1.4 var(--display);display:flex;justify-content:space-between;gap:16px;align-items:center}
.q summary::-webkit-details-marker{display:none}
.q summary::after{content:"+";flex:none;width:32px;height:32px;display:grid;place-content:center;border-radius:50%;border:1px solid var(--gold);color:var(--gold);font:600 20px/1 var(--mono);transition:transform .3s}
.q[open] summary::after{transform:rotate(135deg)}
.q>div{padding:0 22px 22px;color:var(--dim);animation:in .4s}
.q ul{margin:12px 0 0;padding-left:20px;display:grid;gap:8px}
.q li b{margin-right:6px}
/* reveal */
.rv{opacity:0;transform:translateY(34px) scale(.98);transition:opacity .8s cubic-bezier(.2,.7,.2,1),transform .8s cubic-bezier(.2,.7,.2,1)}
.rv.on{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}html{scroll-behavior:auto}}
</style>

<div id="glow"></div>
<canvas id="net" aria-hidden="true"></canvas>

<nav><div class="in">
  <a class="logo" href="#top"><i></i>AI CYCLE GRID</a>
  <ul>
    <li><a href="#flow">ขั้นตอน</a></li><li><a href="#filter">ตัวกรอง</a></li><li><a href="#sim">จำลอง Grid</a></li>
    <li><a href="#risk">ความเสี่ยง</a></li><li><a href="#faq">ถามตอบ</a></li>
  </ul>
</div></nav>

<main class="wrap" id="top">
<section class="hero">
  <div class="grid">
    <div>
      <span class="tag"><b></b>MT5 &nbsp;/&nbsp; XAUUSD &nbsp;/&nbsp; BASKET GRID</span>
      <h1>AI Cycle<br><span class="g">Grid EA</span></h1>
      <p class="sub">ระบบเทรดทองคำแบบ Grid ที่ตรวจสัญญาณก่อนเข้า แล้ว<span class="rot" id="rot">ปิดกำไรเป็นชุด</span></p>
      <p class="lead">เปิดไม้แรกเมื่อผ่านเงื่อนไขครบ เพิ่มไม้ตามระยะที่ตั้งไว้เมื่อราคาสวน ปิดทั้งชุดเมื่อถึงเป้า แล้วรีเซ็ตรอบอัตโนมัติ พร้อมตัวจำกัดไม้และตัวตัดขาดทุนรวม</p>
      <div class="cta">
        <a class="btn" href="#sim">ลองจำลอง Grid</a>
        <a class="btn ghost" href="#risk">ดูความเสี่ยงก่อน</a>
      </div>
    </div>
    <div class="term rv">
      <div class="box">
        <div class="bar"><span>XAUUSD · M5 · ภาพจำลอง</span><span id="clock">--:--:--</span></div>
        <canvas id="hc"></canvas>
        <div class="hud">
          <div><small>DECISION</small><b id="hd">WAIT</b></div>
          <div><small>SCORE</small><b id="hs">0/4</b></div>
          <div><small>ราคา (จำลอง)</small><b id="hp">3678.00</b></div>
        </div>
      </div>
    </div>
  </div>
</section>
</main>

<div class="ticker" aria-hidden="true"><div id="tk"></div></div>

<main class="wrap">
<section style="padding-block:44px 0">
  <div class="stats">
    <div class="stat rv"><b data-n="4">0</b><span>เงื่อนไขกรองก่อนเข้า ต้องผ่าน 3</span></div>
    <div class="stat rv"><b data-n="8">0</b><span>ไม้สูงสุดต่อชุด</span></div>
    <div class="stat rv"><b data-n="1" data-pre="$">0</b><span>ระยะห่างระหว่างไม้ในตัวอย่าง</span></div>
    <div class="stat rv"><b data-n="10" data-post="%">0</b><span>เพดานตัดขาดทุนรวม</span></div>
  </div>
</section>

<section id="flow">
  <div class="eyebrow">การทำงาน</div>
  <h2 class="rv">หนึ่งรอบ มีหกขั้นตอน</h2>
  <p class="lead rv">EA ทำงานเป็นวงจร จบหนึ่งรอบแล้วเริ่มรอบใหม่เองโดยไม่ต้องมีใครสั่ง</p>
  <div class="pipe">
    <article class="card rv"><span class="n">01</span>
      <svg viewBox="0 0 54 54"><path d="M6 44V10"/><path d="M6 44h42"/><path class="dash" d="M12 36l10-10 8 6 16-18"/></svg>
      <h3>อ่านตลาด</h3><p>คำนวณ EMA 20/50, RSI, ATR และ ADX จากแท่งเทียนที่ปิดแล้วบนไทม์เฟรมที่เลือก</p></article>
    <article class="card rv"><span class="n">02</span>
      <svg viewBox="0 0 54 54"><circle cx="27" cy="27" r="19"/><path class="gd" d="M17 28l7 7 14-15"/></svg>
      <h3>ตัดสินใจ</h3><p>ให้คะแนน 4 ข้อ ต้องได้อย่างน้อย 3 คะแนนถึงจะขึ้น ALLOW ถ้าไม่ถึงก็ WAIT</p></article>
    <article class="card rv"><span class="n">03</span>
      <svg viewBox="0 0 54 54"><path d="M27 8v38"/><path class="gd" d="M15 22l12-14 12 14"/></svg>
      <h3>เปิดไม้แรก</h3><p>เข้าตามทิศของเทรนด์ ขึ้นเปิด BUY ลงเปิด SELL</p></article>
    <article class="card rv"><span class="n">04</span>
      <svg viewBox="0 0 54 54"><path d="M8 12h38"/><path d="M8 24h38"/><path d="M8 36h38"/><path class="gd dash" d="M27 6v42"/></svg>
      <h3>เฉลี่ยราคา</h3><p>ราคาสวนครบระยะ ก็เพิ่มไม้ทิศเดิม จนถึงจำนวนสูงสุดของชุด</p></article>
    <article class="card rv"><span class="n">05</span>
      <svg viewBox="0 0 54 54"><path d="M8 40a19 19 0 1138 0"/><path class="gd" d="M27 40l10-14"/></svg>
      <h3>ปิดทั้งชุด</h3><p>กำไรรวมถึงเป้าเมื่อไร ปิดทุกไม้พร้อมกัน ถ้าชุดลึก จะลดเป้าให้ออกใกล้ทุน</p></article>
    <article class="card rv"><span class="n">06</span>
      <svg viewBox="0 0 54 54"><path d="M42 20a17 17 0 10 2 12"/><path class="gd" d="M44 10v10H34"/></svg>
      <h3>รีเซ็ตรอบ</h3><p>พักสั้นๆ แล้วรอสัญญาณใหม่ แผงบนกราฟแสดงจำนวนรอบ Win rate และ Max DD</p></article>
  </div>
</section>

<section id="filter">
  <div class="eyebrow">ตัวกรอง ALLOW / WAIT</div>
  <h2 class="rv">ลองเปิดปิดเงื่อนไขเอง</h2>
  <p class="lead rv">เทรนด์ต้องมีก่อน แล้วดูว่าโมเมนตัม ความแรง และความผันผวนผ่านกี่ข้อ ค่าเริ่มต้นต้องได้ 3 จาก 4</p>
  <div class="two">
    <div class="pane rv">
      <div class="sw"><label for="f1"><b>เทรนด์</b><small>EMA 20 อยู่เหนือ EMA 50</small></label><input type="checkbox" id="f1" checked></div>
      <div class="sw"><label for="f2"><b>โมเมนตัม</b><small>RSI อยู่ฝั่งเดียวกับเทรนด์</small></label><input type="checkbox" id="f2" checked></div>
      <div class="sw"><label for="f3"><b>ความแรงของเทรนด์</b><small>ADX ตั้งแต่ 20 ขึ้นไป</small></label><input type="checkbox" id="f3"></div>
      <div class="sw"><label for="f4"><b>ความผันผวน</b><small>ATR อยู่ในช่วงที่ยอมรับ</small></label><input type="checkbox" id="f4" checked></div>
    </div>
    <div class="pane rv">
      <div class="ring">
        <svg viewBox="0 0 120 120"><circle class="bg" cx="60" cy="60" r="52"/><circle class="fg" id="rfg" cx="60" cy="60" r="52" stroke-dasharray="326.7" stroke-dashoffset="326.7"/></svg>
        <div class="c"><b id="sc">0</b><small>SCORE / 4</small></div>
      </div>
      <div class="verdict wt" id="vd">WAIT</div>
    </div>
  </div>
</section>

<section id="sim">
  <div class="eyebrow">เครื่องจำลอง Grid</div>
  <h2 class="rv">ดูตะกร้าไม้ทำงานแบบสด</h2>
  <p class="lead rv">ราคาสุ่มเดินขึ้นลง EA ตัวจำลองเปิดไม้ทุกครั้งที่ราคาสวน $1 ปิดทั้งชุดเมื่อถึงเป้า และตัดขาดทุนเมื่อลอยติดลบเกิน 10% ของ Balance สมมติ 10,000 USD นี่คือภาพให้เข้าใจกลไก ไม่ใช่ผลเทรดจริง</p>
  <div class="pane rv" style="margin-top:36px">
    <canvas id="gc"></canvas>
    <div class="ctl">
      <button class="chip" id="pp" aria-pressed="true">หยุด</button>
      <button class="chip" id="rs">เริ่มใหม่</button>
      <label for="sp" style="color:var(--dim);font-size:14px">ความเร็ว</label>
      <select id="sp"><option value="1">ปกติ</option><option value="2" selected>เร็ว</option><option value="4">เร็วมาก</option></select>
      <label for="vo" style="color:var(--dim);font-size:14px">ความแกว่งราคา</label>
      <select id="vo"><option value="0.12">ต่ำ</option><option value="0.2" selected>กลาง</option><option value="0.32">สูง</option></select>
    </div>
    <div class="kpis">
      <div class="kpi"><small>ไม้ในชุด</small><b id="k1">0</b></div>
      <div class="kpi"><small>ล็อตรวม</small><b id="k2">0.00</b></div>
      <div class="kpi"><small>P/L ลอยตัว</small><b id="k3">0.00</b></div>
      <div class="kpi"><small>ชุดที่ปิดแล้ว / โดนตัด</small><b id="k4">0 / 0</b></div>
    </div>
    <ul id="log"></ul>
  </div>
</section>

<section id="risk">
  <div class="eyebrow">ความเสี่ยง</div>
  <h2 class="rv">ถ้าราคาไม่กลับ จะเสียเท่าไร</h2>
  <p class="lead rv">ลากแถบเพื่อดูว่าถ้าราคาลงต่อเนื่องหลังเปิดไม้แรก ขาดทุนลอยตัวของชุดเต็ม 8 ไม้ (0.30 ล็อต ห่างกัน $1) เป็นเท่าไร ทองคำ 1 ล็อตเท่ากับ 100 ออนซ์ ราคาขยับ $1 กับ 0.30 ล็อตคือ $30 ต่อไม้</p>
  <div class="pane rv" style="margin-top:36px">
    <label for="dr" style="font:600 18px var(--display)">ราคาลงจากไม้แรก: <span id="drv" style="color:var(--gold)">$6.00</span></label>
    <input type="range" id="dr" min="0" max="16" step="0.5" value="6">
    <div class="bars" id="bars"></div>
    <div class="big" id="lossv" style="color:var(--red)">-0</div>
    <div class="meter"><i id="mt" style="width:0"></i><u style="left:100%"></u></div>
    <p style="color:var(--dim);font-size:14px;margin:18px 0 0" id="lossn"></p>
  </div>
  <div class="warn rv" style="margin-top:28px">
    <h3>อ่านก่อนใช้งานจริง</h3>
    <ul>
      <li>Grid ไม่มี stop loss รายไม้ ชนะบ่อยแต่ครั้งที่แพ้ใหญ่ได้ ตัวตัดขาดทุนรวมและจำนวนไม้สูงสุดเป็นเพียงเพดาน</li>
      <li>ขนาดล็อตต้องสัมพันธ์กับทุน ตัวอย่างข้างบนใช้ Balance สมมติ 10,000 USD</li>
      <li>ผลทดสอบย้อนหลังไม่รับประกันอนาคต ควรทดสอบบนบัญชีเดโมและใน Strategy Tester ก่อนเสมอ</li>
    </ul>
  </div>
</section>

<section id="faq">
  <div class="eyebrow">คำถามที่พบบ่อย</div>
  <h2 class="rv">เข้ายังไง ออกยังไง เสี่ยงแค่ไหน</h2>
  <p class="lead rv">ตอบสั้นๆ ตรงๆ เรื่องที่คนถามบ่อยที่สุด</p>
  <div class="dirs">
    <div class="dir up rv"><svg viewBox="0 0 60 60"><path class="dash" d="M30 52V10"/><path d="M14 26L30 8l16 18"/></svg><b>เทรนด์ขึ้น</b><span>เปิด BUY</span></div>
    <div class="dir dn rv"><svg viewBox="0 0 60 60"><path class="dash" d="M30 8v42"/><path d="M14 34l16 18 16-18"/></svg><b>เทรนด์ลง</b><span>เปิด SELL</span></div>
  </div>
  <p class="lead rv" style="margin-top:14px">ชุดหนึ่งเปิดทิศเดียว ไม่เปิดซื้อและขายสู้กันพร้อมกัน</p>
  <div class="faq">
    <details class="q rv" open><summary>เปิด Buy หรือ Sell</summary><div>ดูตามเทรนด์ ถ้า EMA 20 อยู่เหนือ EMA 50 จะเปิด BUY ถ้าอยู่ใต้จะเปิด SELL ไม้ที่เพิ่มระหว่างทางเป็นทิศเดียวกับไม้แรกเสมอ</div></details>
    <details class="q rv"><summary>ต้องผ่านกี่เงื่อนไขถึงจะเข้า</summary><div>มี 4 เงื่อนไข คือ เทรนด์ โมเมนตัม ความแรงของเทรนด์ และความผันผวน ต้องมีเทรนด์และผ่านรวมอย่างน้อย 3 ข้อ ถ้าไม่ครบจะขึ้น WAIT และยังไม่เปิดไม้</div></details>
    <details class="q rv"><summary>ปิดไม้ยังไง</summary><div>ปิดทั้งชุดพร้อมกัน ไม่ปิดทีละไม้ มี 3 ทาง
      <ul><li><b class="ok">ถึงเป้ากำไรรวม</b> กำไรของทุกไม้รวมกันถึงเป้า ปิดหมด</li>
      <li><b class="wt">ชุดลึก</b> เมื่อเปิดไม้มากแล้ว จะลดเป้าลง เพื่อออกใกล้ทุนให้เร็วขึ้น</li>
      <li><b class="no">ถึงเพดานขาดทุน</b> ถ้าติดลบรวมถึง 10% ของ Balance ปิดทั้งหมดและหยุดพัก</li></ul></div></details>
    <details class="q rv"><summary>ปิดแล้วต้องเปิดใหม่หรือซื้อใหม่เองไหม</summary><div>ไม่ต้อง หลังปิดชุด EA พักสั้นๆ แล้วตรวจสัญญาณใหม่ ถ้าขึ้น ALLOW จะเปิดรอบใหม่เอง ขอแค่ MT5 เปิดทำงานอยู่ตลอด จะใช้ VPS ก็ได้</div></details>
    <details class="q rv"><summary>ถ้าราคาสวนไปเรื่อยๆ จะเกิดอะไรขึ้น</summary><div>EA เพิ่มไม้ตามระยะจนถึงจำนวนสูงสุดแล้วหยุดเพิ่ม จากนั้นรอราคากลับมาปิดชุด หรือรอถึงเพดานตัดขาดทุน ช่วงนี้คือช่วงที่เสี่ยงที่สุด</div></details>
    <details class="q rv"><summary>เสี่ยงไหม</summary><div><b class="no">เสี่ยง</b> Grid ไม่มี stop loss รายไม้ ปกติปิดกำไรเล็กๆ ได้บ่อย แต่ถ้าตลาดวิ่งทางเดียวแรงๆ ขาดทุนอาจใหญ่กว่ากำไรที่สะสมมาหลายรอบ ตัวจำกัดไม้และเพดานตัดขาดทุนช่วยลดความเสียหาย แต่ไม่ได้ป้องกันทั้งหมด ลองลากแถบในส่วน <a href="#risk" style="color:var(--cyan)">ความเสี่ยง</a> ดูได้</div></details>
    <details class="q rv"><summary>ต้องใช้อะไรบ้าง</summary><div>โปรแกรม MetaTrader 5 บัญชีแบบ Hedging ซื้อขายทองคำ XAUUSD และเครื่องที่เปิดต่อเนื่อง ควรทดสอบบนบัญชีเดโมก่อน</div></details>
  </div>
</section>
</main>

<footer><div class="wrap">
  <b style="color:var(--fg);font-family:var(--display);font-size:18px">AI Cycle Grid EA</b>
  <p style="max-width:70ch;margin:10px 0 0">เนื้อหาและตัวเลขในหน้านี้เป็นภาพประกอบเพื่ออธิบายระบบ ไม่ใช่ผลการเทรดจริงและไม่ใช่คำแนะนำการลงทุน การเทรดมีความเสี่ยง อาจสูญเสียเงินทุนได้ ราคาและแท่งเทียนในหน้านี้สร้างขึ้นแบบสุ่ม</p>
</div></footer>

<script>
(function(){
"use strict";
var RM=window.matchMedia("(prefers-reduced-motion: reduce)").matches;
var $=function(id){return document.getElementById(id)};
function gauss(){var u=0,v=0;while(!u)u=Math.random();v=Math.random();return Math.sqrt(-2*Math.log(u))*Math.cos(2*Math.PI*v)}
function fit(c,h){var d=Math.min(2,window.devicePixelRatio||1),w=c.clientWidth,H=h||c.clientHeight;c.width=w*d;c.height=H*d;var x=c.getContext("2d");x.setTransform(d,0,0,d,0,0);return {x:x,w:w,h:H}}

/* ---------- particle network ---------- */
var net=$("net"),nx,nw,nh,P=[],mouse={x:-999,y:-999};
function netInit(){var r=fit(net,window.innerHeight);nx=r.x;nw=r.w;nh=r.h;var n=Math.min(90,Math.round(nw*nh/16000));P=[];for(var i=0;i<n;i++)P.push({x:Math.random()*nw,y:Math.random()*nh,vx:(Math.random()-.5)*.35,vy:(Math.random()-.5)*.35,g:Math.random()<.14})}
function netDraw(){
  nx.clearRect(0,0,nw,nh);
  for(var i=0;i<P.length;i++){var a=P[i];
    if(!RM){a.x+=a.vx;a.y+=a.vy;if(a.x<0||a.x>nw)a.vx*=-1;if(a.y<0||a.y>nh)a.vy*=-1;
      var dx=mouse.x-a.x,dy=mouse.y-a.y,d=dx*dx+dy*dy;if(d<22000){a.x+=dx*.0016;a.y+=dy*.0016}}
    for(var j=i+1;j<P.length;j++){var b=P[j],ex=a.x-b.x,ey=a.y-b.y,e=ex*ex+ey*ey;
      if(e<17000){nx.strokeStyle="rgba(60,200,255,"+(.2*(1-e/17000))+")";nx.lineWidth=1;nx.beginPath();nx.moveTo(a.x,a.y);nx.lineTo(b.x,b.y);nx.stroke()}}
    nx.fillStyle=a.g?"rgba(255,190,60,.9)":"rgba(120,215,255,.7)";nx.beginPath();nx.arc(a.x,a.y,a.g?2.2:1.4,0,6.3);nx.fill()}
  if(!RM)requestAnimationFrame(netDraw)}
netInit();netDraw();
var gl=$("glow");
window.addEventListener("pointermove",function(e){mouse.x=e.clientX;mouse.y=e.clientY;if(!RM)gl.style.transform="translate("+e.clientX+"px,"+e.clientY+"px)"},{passive:true});

/* ---------- rotating phrase ---------- */
var words=["ปิดกำไรเป็นชุด","เฉลี่ยราคาอย่างมีกฎ","รีเซ็ตรอบอัตโนมัติ","ตัดขาดทุนเมื่อถึงเพดาน"],wi=0,ci=0,del=false,rot=$("rot");
function type(){var w=words[wi];
  if(RM){rot.textContent=w;return}
  rot.textContent=w.slice(0,ci);
  if(!del&&ci<w.length){ci++;setTimeout(type,90)}
  else if(!del){del=true;setTimeout(type,1500)}
  else if(ci>0){ci--;setTimeout(type,40)}
  else{del=false;wi=(wi+1)%words.length;setTimeout(type,300)}}
type();

/* ---------- hero live chart ---------- */
var hc=$("hc"),H,C=[],price=3678,emaF=price,emaS=price,kf=2/21,ks=2/51;
function seed(){C=[];price=3678;emaF=emaS=price;for(var i=0;i<46;i++)pushC(true)}
function pushC(silent){var o=price,cl=o+gauss()*1.1+.12*Math.sin(C.length/9);var hi=Math.max(o,cl)+Math.abs(gauss())*.5,lo=Math.min(o,cl)-Math.abs(gauss())*.5;
  price=cl;emaF=emaF+(cl-emaF)*kf;emaS=emaS+(cl-emaS)*ks;
  C.push({o:o,h:hi,l:lo,c:cl,f:emaF,s:emaS});if(C.length>60)C.shift();
  if(!silent)hud()}
function hud(){
  var t=emaF>emaS?1:-1,a=C.slice(-6),m=(a[a.length-1].c-a[0].c)*t>0,adx=Math.abs(emaF-emaS)>.35,vol=true,sc=1+(m?1:0)+(adx?1:0)+(vol?1:0);
  var d=$("hd");if(sc>=3){d.textContent="ALLOW "+(t>0?"BUY":"SELL");d.className=t>0?"ok":"no";if(t<0)d.className="wt"}else{d.textContent="WAIT";d.className="wt"}
  $("hs").textContent=sc+"/4";$("hp").textContent=price.toFixed(2)}
function hdraw(){
  var r=fit(hc,300),x=r.x,w=r.w,h=r.h;x.clearRect(0,0,w,h);
  var mn=1e9,mx=-1e9;C.forEach(function(k){mn=Math.min(mn,k.l);mx=Math.max(mx,k.h)});mn-=1;mx+=1;
  var Y=function(v){return h-14-(v-mn)/(mx-mn)*(h-28)},cw=w/60;
  x.strokeStyle="rgba(60,200,255,.07)";x.lineWidth=1;for(var g=1;g<6;g++){x.beginPath();x.moveTo(0,g*h/6);x.lineTo(w,g*h/6);x.stroke()}
  var base=C[Math.max(0,C.length-12)].c;x.setLineDash([5,6]);x.strokeStyle="rgba(255,190,60,.45)";
  for(var i=1;i<=4;i++){var yy=Y(base-i);if(yy<h-4){x.beginPath();x.moveTo(0,yy);x.lineTo(w,yy);x.stroke()}}
  x.setLineDash([]);
  C.forEach(function(k,i){var cx=i*cw+cw/2,up=k.c>=k.o;x.strokeStyle=x.fillStyle=up?"#46dc8c":"#ff5a5a";x.lineWidth=1.4;
    x.beginPath();x.moveTo(cx,Y(k.h));x.lineTo(cx,Y(k.l));x.stroke();var t=Y(Math.max(k.o,k.c)),b=Y(Math.min(k.o,k.c));x.fillRect(cx-cw*.3,t,cw*.6,Math.max(2,b-t))});
  [["f","#3cc8ff"],["s","#ffbe3c"]].forEach(function(p){x.strokeStyle=p[1];x.lineWidth=2;x.shadowColor=p[1];x.shadowBlur=8;x.beginPath();
    C.forEach(function(k,i){var cx=i*cw+cw/2;i?x.lineTo(cx,Y(k[p[0]])):x.moveTo(cx,Y(k[p[0]]))});x.stroke();x.shadowBlur=0});
  var ly=Y(price);x.fillStyle="#3cc8ff";x.fillRect(w-62,ly-10,62,20);x.fillStyle="#050b1c";x.font="600 11px JetBrains Mono,monospace";x.fillText(price.toFixed(2),w-58,ly+4)}
seed();hud();hdraw();
if(!RM)setInterval(function(){pushC();hdraw();var d=new Date();$("clock").textContent=d.toTimeString().slice(0,8)},650);
else $("clock").textContent="STATIC";
window.addEventListener("resize",function(){netInit();hdraw()});

/* ---------- ticker ---------- */
(function(){var s="",items=[["ทิศทาง","BUY / SELL ตามเทรนด์"],["เข้าเมื่อ","ผ่าน 3 จาก 4 เงื่อนไข"],["การปิด","ปิดทั้งชุดพร้อมกัน"],["ชุดลึก","ลดเป้า ออกใกล้ทุน"],["เพดาน","ตัดขาดทุนรวม"],["หลังปิด","เริ่มรอบใหม่เอง"],["ความเสี่ยง","มี ทดสอบเดโมก่อน"]];
  for(var k=0;k<2;k++)items.forEach(function(i){s+="<span>"+i[0]+" <em>"+i[1]+"</em></span>"});$("tk").innerHTML=s+s})();

/* ---------- counters ---------- */
function count(el){var n=+el.dataset.n,dec=+el.dataset.dec||0,pre=el.dataset.pre||"",t0=null;
  if(RM){el.textContent=pre+n.toFixed(dec)+(el.dataset.post||"");return}
  function f(t){if(!t0)t0=t;var p=Math.min(1,(t-t0)/1400),e=1-Math.pow(1-p,3);el.textContent=pre+(n*e).toFixed(dec)+(el.dataset.post||"");if(p<1)requestAnimationFrame(f)}requestAnimationFrame(f)}
document.querySelectorAll("[data-n]").forEach(function(e){var d=+e.dataset.dec||0;e.textContent=(e.dataset.pre||"")+(+e.dataset.n).toFixed(d)+(e.dataset.post||"")});

/* ---------- reveal (only things below the fold are hidden) ---------- */
var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add("on");e.target.querySelectorAll&&e.target.querySelectorAll("[data-n]").forEach(count);if(e.target.hasAttribute&&e.target.hasAttribute("data-n"))count(e.target);io.unobserve(e.target)}})},{threshold:.12});
document.querySelectorAll(".rv").forEach(function(el,i){var r=el.getBoundingClientRect();
  if(r.top>window.innerHeight*.95&&!RM){el.classList.add("rv");el.style.transitionDelay=(i%3)*90+"ms";io.observe(el)}else{el.classList.add("on")}});
document.querySelectorAll(".stat").forEach(function(s){if(s.classList.contains("on")){var b=s.querySelector("[data-n]");if(b)count(b)}});

/* ---------- card tilt + spotlight ---------- */
document.querySelectorAll(".card").forEach(function(c){
  c.addEventListener("pointermove",function(e){var r=c.getBoundingClientRect(),px=(e.clientX-r.left)/r.width,py=(e.clientY-r.top)/r.height;
    c.style.setProperty("--mx",px*100+"%");c.style.setProperty("--my",py*100+"%");
    if(!RM)c.style.transform="perspective(700px) rotateX("+((.5-py)*8)+"deg) rotateY("+((px-.5)*10)+"deg) translateY(-4px)"});
  c.addEventListener("pointerleave",function(){c.style.transform=""})});

/* ---------- filter playground ---------- */
var fs=["f1","f2","f3","f4"].map($),CIRC=326.7;
function filt(){var s=0;fs.forEach(function(f){if(f.checked)s++});
  var ok=fs[0].checked&&s>=3;
  $("sc").textContent=s;var r=$("rfg");r.style.strokeDashoffset=CIRC*(1-s/4);r.style.stroke=ok?"#46dc8c":"#ffbe3c";r.style.color=ok?"#46dc8c":"#ffbe3c";
  var v=$("vd");v.className="verdict "+(ok?"ok":"wt");
  v.textContent=ok?"ALLOW  BUY  "+s+"/4":(!fs[0].checked?"WAIT  ไม่มีเทรนด์":"WAIT  คะแนน "+s+"/4 ยังไม่ถึง 3")}
fs.forEach(function(f){f.addEventListener("change",filt)});filt();

/* ---------- grid simulator ---------- */
var gc=$("gc"),S,LOT=.3,OZ=100,BAL=10000,TARGET=60,REC_FROM=5,REC=10,MAXL=8,STEP=1,DDP=.10;
var run=true,speed=2,vol=.2,closed=0,stopped=0,pause=0,hist=[],orders=[],logs=[];
function sreset(){S=3678;hist=[S];orders=[];closed=0;stopped=0;pause=0;logs=[];$("log").innerHTML="";upd();}
function say(t,c){logs.unshift([t,c]);if(logs.length>5)logs.pop();$("log").innerHTML=logs.map(function(l){return '<li class="'+l[1]+'">'+l[0]+"</li>"}).join("")}
function pl(){var s=0;orders.forEach(function(o){s+=(S-o)*LOT*OZ});return s}
function stepSim(){
  if(pause>0){pause--;return}
  S+=gauss()*vol-(S-3678)*.0006;hist.push(S);if(hist.length>260)hist.shift();
  if(!orders.length){orders.push(S);return}
  var p=pl(),n=orders.length,tgt=n>=REC_FROM?REC:TARGET;
  if(p<=-BAL*DDP){stopped++;say("ตัดขาดทุนรวม "+p.toFixed(0)+" USD ปิด "+n+" ไม้ แล้วพัก","no");orders=[];pause=70;return}
  if(p>=tgt){closed++;say("ปิดทั้งชุด +"+p.toFixed(1)+" USD จาก "+n+" ไม้"+(n>=REC_FROM?" (โหมด Recovery)":""),"ok");orders=[];pause=20;return}
  if(n<MAXL&&S<=Math.min.apply(null,orders)-STEP){orders.push(S);say("เปิดไม้ที่ "+(n+1)+" ที่ราคา "+S.toFixed(2),"wt")}
}
function upd(){var p=pl(),n=orders.length;$("k1").textContent=n+" / "+MAXL;$("k2").textContent=(n*LOT).toFixed(2);var k=$("k3");k.textContent=(p>=0?"+":"")+p.toFixed(2);k.style.color=p>=0?"#46dc8c":"#ff5a5a";$("k4").textContent=closed+" / "+stopped}
function gdraw(){
  var r=fit(gc,340),x=r.x,w=r.w,h=r.h;x.clearRect(0,0,w,h);
  var all=hist.concat(orders),mn=Math.min.apply(null,all)-1.2,mx=Math.max.apply(null,all)+1.2;if(mx-mn<8){var m=(mx+mn)/2;mn=m-4;mx=m+4}
  var Y=function(v){return h-12-(v-mn)/(mx-mn)*(h-24)},X=function(i){return i/259*(w-70)};
  x.strokeStyle="rgba(60,200,255,.07)";for(var g=0;g<6;g++){x.beginPath();x.moveTo(0,12+g*(h-24)/5);x.lineTo(w,12+g*(h-24)/5);x.stroke()}
  orders.forEach(function(o,i){var y=Y(o);x.setLineDash([4,5]);x.strokeStyle="rgba(70,220,140,.55)";x.beginPath();x.moveTo(0,y);x.lineTo(w-66,y);x.stroke();x.setLineDash([]);
    x.fillStyle="#46dc8c";x.font="600 11px JetBrains Mono,monospace";x.fillText("#"+(i+1)+" 0.30",8,y-5);x.fillText(o.toFixed(2),w-62,y+4)});
  if(orders.length){var avg=orders.reduce(function(a,b){return a+b},0)/orders.length,ty=Y(avg+(orders.length>=REC_FROM?REC:TARGET)/(orders.length*LOT*OZ));
    x.strokeStyle="rgba(255,190,60,.85)";x.setLineDash([2,4]);x.beginPath();x.moveTo(0,ty);x.lineTo(w-66,ty);x.stroke();x.setLineDash([]);x.fillStyle="#ffbe3c";x.fillText("เป้าปิดชุด",w-120,ty-5)}
  var gr=x.createLinearGradient(0,0,0,h);gr.addColorStop(0,"rgba(60,200,255,.25)");gr.addColorStop(1,"rgba(60,200,255,0)");
  x.beginPath();hist.forEach(function(v,i){i?x.lineTo(X(i+260-hist.length),Y(v)):x.moveTo(X(260-hist.length),Y(v))});
  x.strokeStyle="#3cc8ff";x.lineWidth=2;x.shadowColor="#3cc8ff";x.shadowBlur=8;x.stroke();x.shadowBlur=0;
  x.lineTo(X(259),h);x.lineTo(X(260-hist.length),h);x.fillStyle=gr;x.fill();
  var ly=Y(S),lx=X(259);x.fillStyle="#ffbe3c";x.beginPath();x.arc(lx,ly,5,0,6.3);x.fill();x.fillText(S.toFixed(2),lx+10,ly+4);
  if(pause>0){x.fillStyle="rgba(5,11,28,.55)";x.fillRect(0,0,w,h);x.fillStyle="#eaf2ff";x.font="700 18px Chakra Petch,sans-serif";x.textAlign="center";x.fillText("รอบถัดไป...",w/2,h/2);x.textAlign="left"}
}
sreset();gdraw();
var last=0;
function loop(t){if(run&&!RM&&t-last>50){last=t;for(var i=0;i<speed;i++)stepSim();upd();gdraw()}requestAnimationFrame(loop)}
if(RM){for(var q=0;q<420;q++)stepSim();upd();gdraw();run=false;$("pp").setAttribute("aria-pressed","false");$("pp").textContent="เล่นต่อ"}
requestAnimationFrame(loop);
$("pp").addEventListener("click",function(){run=!run;this.setAttribute("aria-pressed",run);this.textContent=run?"หยุด":"เล่นต่อ"});
$("rs").addEventListener("click",function(){sreset();gdraw()});
$("sp").addEventListener("change",function(){speed=+this.value});
$("vo").addEventListener("change",function(){vol=+this.value});
window.addEventListener("resize",gdraw);

/* ---------- stress test ---------- */
var bars=$("bars");for(var b=0;b<8;b++){var d=document.createElement("div");d.className="bar1";d.innerHTML="<span>#"+(b+1)+"</span>";bars.appendChild(d)}
function stress(){var d=+$("dr").value;$("drv").textContent="$"+d.toFixed(2);var tot=0,mxv=0,vals=[];
  for(var i=0;i<8;i++){var open=d>=i;var l=open?(d-i)*LOT*OZ:0;vals.push(l);tot+=l}
  mxv=Math.max(16*LOT*OZ,1);
  [].forEach.call(bars.children,function(el,i){el.style.height=Math.max(3,vals[i]/(16*LOT*OZ)*100)+"%";el.classList.toggle("zero",vals[i]===0)});
  $("lossv").textContent="-"+tot.toLocaleString("th-TH",{maximumFractionDigits:0})+" USD";
  var pc=tot/BAL;$("mt").style.width=Math.min(100,pc/DDP*100)+"%";
  var opened=Math.min(8,Math.floor(d)+1);
  $("lossn").textContent="เปิดไปแล้ว "+opened+" ไม้ ("+(opened*LOT).toFixed(2)+" ล็อต) ขาดทุนลอย "+(pc*100).toFixed(1)+"% ของ Balance 10,000 USD"+(pc>=DDP?" ถึงเพดานตัดขาดทุน 10% EA จะปิดทั้งหมด":"")}
$("dr").addEventListener("input",stress);stress();
})();
</script>
