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
@keyframes glitch{0%{text-shadow:3px 0 var(--red),-3px 0 var(--cyan)}50%{text-shadow:-3px 0 var(--red),3px 0 var(--cyan);transform
