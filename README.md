<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no">
<meta name="theme-color" content="#fbf4f8">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Becoming Her">
<title>Becoming Her</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Gaegu:wght@400;700&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#fbf4f8;--dot:#ecdcea;--outer:#f3e6f0;--paper:#fffdfb;--ink:#4a3b52;--muted:#9a8aa2;--line:#f0e1ee;--sh:#ecd6ea;
  --pink:#ffd9e6;--pink2:#ff8fb5;--lilac:#e9ddff;--lilac2:#a98be0;--butter:#fff1c2;--mint:#d6f2e4;--sky:#dbeeff;--accent:#b98ad6;
  --hand:"Gaegu",cursive;--round:"Fredoka",system-ui,sans-serif;--body:"Nunito",system-ui,sans-serif;
  --nav-h:74px;--safe-b:env(safe-area-inset-bottom,0px);--safe-t:env(safe-area-inset-top,0px);
}
body.dark{
  --bg:#231d2a;--dot:#30283a;--outer:#18141d;--paper:#2f2838;--ink:#f3eaf7;--muted:#b3a4be;--line:#41374b;--sh:#18131d;
  --pink:#58384a;--lilac:#40375a;--butter:#4d452f;--mint:#2d473c;--sky:#2d3f55;--accent:#c79de3;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%}
body{margin:0;background:var(--outer);color:var(--ink);font-family:var(--body);font-size:15px;-webkit-font-smoothing:antialiased;overflow:hidden}
button,input,textarea,select{font:inherit;color:inherit}
button{cursor:pointer;user-select:none;-webkit-user-select:none}
::selection{background:var(--pink)}

/* ===== bingkai aplikasi ===== */
.phone{position:relative;width:100%;height:100%;max-width:440px;margin:auto;background-color:var(--bg);background-image:radial-gradient(var(--dot) 1.4px,transparent 1.8px);background-size:22px 22px;overflow:hidden;display:flex;flex-direction:column}
@media(min-width:520px){
  body{display:grid;place-items:center;background:var(--outer) radial-gradient(circle at 20% 20%,#ffe3ee,transparent 40%),radial-gradient(circle at 80% 80%,#e6dbff,transparent 40%)}
  body.dark{background:var(--outer)}
  .phone{height:min(880px,calc(100vh - 40px));border-radius:42px;border:10px solid #fff;box-shadow:0 30px 80px #6a4a7a33,0 0 0 2px #ecd6ea}
  body.dark .phone{border-color:#110e15;box-shadow:0 30px 80px #0008}
}

/* ===== app bar ===== */
.appbar{flex:none;display:flex;align-items:center;gap:8px;padding:calc(12px + var(--safe-t)) 16px 10px;position:relative;z-index:5;transition:background .2s,box-shadow .2s}
.appbar.scrolled{background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(10px);box-shadow:0 1px 0 var(--line)}
.appbar h1{flex:1;margin:0;font:600 21px var(--round);letter-spacing:-.3px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.appbar h1 span{color:var(--pink2)}
.ibtn{width:40px;height:40px;flex:none;border-radius:14px;border:0;background:var(--paper);display:grid;place-items:center;box-shadow:0 2px 0 var(--sh);font-size:18px}
.ibtn svg{width:22px;height:22px}
.ibtn[hidden]{display:none}

/* ===== layar ===== */
main{flex:1;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain;scrollbar-width:none;padding:2px 16px calc(var(--nav-h) + var(--safe-b) + 22px)}
main::-webkit-scrollbar{display:none}
.screen{display:none}
.screen.active{display:block;animation:slide .32s cubic-bezier(.2,.8,.3,1)}
.screen.active.back{animation-name:slideBack}
@keyframes slide{from{opacity:0;transform:translateX(26px)}}
@keyframes slideBack{from{opacity:0;transform:translateX(-26px)}}

/* ===== nav bawah ===== */
.bottomnav{position:absolute;left:0;right:0;bottom:0;z-index:20;height:calc(var(--nav-h) + var(--safe-b));padding:8px 10px var(--safe-b);display:grid;grid-template-columns:repeat(5,1fr);align-items:center;background:var(--paper);border-top:1px solid var(--line);border-radius:26px 26px 0 0;box-shadow:0 -6px 24px #8a5f9a14}
.nav{border:0;background:none;display:flex;flex-direction:column;align-items:center;gap:3px;color:var(--muted);font:600 11px var(--round);padding:6px 0;position:relative}
.nav svg{width:24px;height:24px;transition:transform .2s}
.nav.active{color:var(--ink)}
.nav.active svg{transform:translateY(-2px)}
.nav.active:after{content:"";position:absolute;bottom:-3px;width:5px;height:5px;border-radius:50%;background:var(--pink2)}
.fab{justify-self:center;width:58px;height:58px;margin-top:-30px;border-radius:21px;border:4px solid var(--paper);background:linear-gradient(145deg,#ffb0cb,#ff8fb5);color:#fff;display:grid;place-items:center;box-shadow:0 8px 18px #ff8fb566;transition:transform .15s}
.fab:active{transform:scale(.92)}
.fab svg{width:26px;height:26px}
svg.i{fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}

/* ===== komponen ===== */
.card{position:relative;background:var(--paper);border-radius:24px;padding:18px;margin-bottom:14px;box-shadow:0 3px 0 var(--sh)}
.card h2{font:600 18px var(--round);margin:0 0 4px;letter-spacing:-.2px}
.card h3{font:600 16px var(--round);margin:0 0 4px}
.sec-title{display:flex;justify-content:space-between;align-items:baseline;margin:20px 4px 10px}
.sec-title h2{font:600 18px var(--round);margin:0}
.sec-title button{border:0;background:none;font:600 13px var(--round);color:var(--pink2)}
.hand{font:700 18px/1.2 var(--hand);color:var(--muted);margin:0}
.muted{color:var(--muted);font-size:13px}
.tag{display:inline-block;font:700 15px var(--hand);background:var(--butter);border-radius:99px;padding:1px 9px;white-space:nowrap}

.input,textarea,select{width:100%;background:var(--bg);border:2px solid var(--line);border-radius:16px;padding:12px 14px;outline:none;transition:border .15s}
.input:focus,textarea:focus,select:focus{border-color:var(--accent)}
textarea{min-height:100px;resize:vertical;line-height:1.5}
::placeholder{color:var(--muted);opacity:.85}
.row{display:flex;gap:8px;align-items:center;margin-top:10px}.row .input{flex:1;min-width:0}
.btn{border:0;background:var(--ink);color:var(--paper);border-radius:16px;padding:12px 18px;font:600 15px var(--round);transition:transform .1s;white-space:nowrap}
.btn:active{transform:scale(.96)}
.btn.block{width:100%}
.btn.pink{background:var(--pink2);color:#fff}
.btn.soft{background:var(--bg);color:var(--ink)}
.btn.sm{padding:8px 13px;font-size:13px;border-radius:12px}
.lined{font:700 20px/30px var(--hand);background-color:var(--paper);background-image:linear-gradient(transparent 29px,var(--line) 29px);background-size:100% 30px;background-attachment:local;padding:4px 12px;min-height:260px;border-style:dashed}
label.lbl{display:block;font:700 17px var(--hand);color:var(--muted);margin:12px 0 4px}

.progress{height:10px;background:var(--bg);border-radius:99px;overflow:hidden;margin:8px 0}
.progress i{display:block;height:100%;width:0;border-radius:99px;transition:width .6s cubic-bezier(.2,.8,.3,1);background:linear-gradient(90deg,#ffb0cb,var(--pink2))}

/* list sel ala aplikasi */
.cells{background:var(--paper);border-radius:22px;overflow:hidden;box-shadow:0 3px 0 var(--sh);margin-bottom:14px}
.cell{display:flex;align-items:center;gap:12px;padding:13px 14px;border:0;background:none;width:100%;text-align:left;position:relative}
.cell+.cell:before{content:"";position:absolute;top:0;left:52px;right:0;height:1px;background:var(--line)}
.cell .txt{flex:1;min-width:0;font-weight:700;line-height:1.35}
.cell .txt small{display:block;font-weight:600;color:var(--muted);font-size:12.5px}
.cell.done .txt{color:var(--muted);text-decoration:line-through wavy var(--pink2)}
.cell .x{border:0;background:none;color:var(--muted);font-size:20px;opacity:.45;padding:0 2px}
.cell .chev{color:var(--muted);opacity:.6;font-size:20px}
.ico{width:34px;height:34px;flex:none;border-radius:11px;display:grid;place-items:center;font-size:17px;background:var(--pink)}
.ico.l{background:var(--lilac)}.ico.m{background:var(--mint)}.ico.b{background:var(--butter)}.ico.s{background:var(--sky)}
input.ck{appearance:none;-webkit-appearance:none;flex:none;width:26px;height:26px;margin:0 4px;border:2.5px solid var(--lilac2);border-radius:50%;background:var(--paper);display:grid;place-items:center;cursor:pointer;transition:.15s}
input.ck:checked{background:var(--pink2);border-color:var(--pink2);animation:popck .3s}
input.ck:checked:after{content:"♥";color:#fff;font-size:12px;line-height:1}
@keyframes popck{50%{transform:scale(1.3)}}
.empty{padding:26px 16px;text-align:center;font:700 19px var(--hand);color:var(--muted)}

/* ===== beranda ===== */
.greet{margin:4px 4px 14px}
.greet p{margin:0;font:700 19px var(--hand);color:var(--muted)}
.greet h2{margin:0;font:600 27px/1.15 var(--round);letter-spacing:-.5px}
.moci-card{display:flex;align-items:center;gap:6px;background:linear-gradient(135deg,var(--lilac),var(--pink));padding:14px 14px 14px 8px;overflow:visible}
.moci-card svg{width:96px;flex:none;animation:float 4s ease-in-out infinite}
.moci-card .bub{flex:1;position:relative;background:var(--paper);border-radius:18px;padding:12px 14px;font:700 19px/1.2 var(--hand)}
.moci-card .bub:before{content:"";position:absolute;left:-7px;top:50%;width:14px;height:14px;background:var(--paper);transform:translateY(-50%) rotate(45deg);border-radius:3px}
.moci-card .bub small{display:block;margin-top:4px;font:700 14px var(--hand);color:var(--muted)}
@keyframes float{50%{transform:translateY(-6px)}}

.overview{display:flex;align-items:center;gap:16px}
.ring{position:relative;width:96px;height:96px;flex:none}
.ring svg{width:100%;height:100%;transform:rotate(-90deg)}
.ring circle{fill:none;stroke-width:11;stroke-linecap:round}
.ring .bgc{stroke:var(--bg)}.ring .fgc{stroke:url(#rg);transition:stroke-dashoffset .8s cubic-bezier(.2,.8,.3,1)}
.ring b{position:absolute;inset:0;display:grid;place-items:center;font:700 22px var(--round)}
.ring b small{display:block;font:600 10px var(--body);color:var(--muted);margin-top:-18px}
.minis{flex:1;display:grid;gap:8px}
.mini{display:flex;align-items:center;gap:10px;font-weight:700;font-size:13.5px}
.mini b{font:700 18px var(--round);min-width:24px}

.shortcuts{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:6px}
.sc{border:0;background:none;display:flex;flex-direction:column;align-items:center;gap:6px;font:600 12px var(--round);color:var(--ink);padding:4px 0}
.sc span{width:58px;height:58px;border-radius:20px;display:grid;place-items:center;font-size:25px;box-shadow:0 3px 0 var(--sh);transition:transform .12s}
.sc:active span{transform:scale(.92)}

/* ===== bulanan ===== */
.monthscroll{display:flex;gap:10px;overflow-x:auto;scrollbar-width:none;margin:0 -16px 14px;padding:4px 16px 8px;scroll-snap-type:x mandatory}
.monthscroll::-webkit-scrollbar{display:none}
.month{flex:none;scroll-snap-align:center;width:84px;border:0;background:var(--paper);border-radius:20px;padding:12px 6px;text-align:center;box-shadow:0 3px 0 var(--sh);transition:.15s}
.month .e{font-size:26px;display:block}.month strong{display:block;font:600 13px var(--round);margin-top:4px}
.month.selected{background:var(--ink);color:var(--paper)}
.theme-hero{background:linear-gradient(135deg,var(--lilac),var(--pink));text-align:center}
.theme-hero .e{font-size:44px}
.theme-hero h2{font-size:22px}

/* ===== bertumbuh ===== */
.area{padding:12px 0}.area+.area{border-top:1px dashed var(--line)}
.area h3{display:flex;align-items:center;gap:10px}

/* ===== kenangan ===== */
.memories{display:grid;grid-template-columns:1fr 1fr;gap:14px;padding:4px 2px}
.memory{background:#fff;padding:8px 8px 11px;border-radius:5px;box-shadow:0 4px 12px #4a3b5222;color:#4a3b52;rotate:-1.6deg}
.memory:nth-child(2n){rotate:1.8deg}
.memory img,.memory .noimg{width:100%;aspect-ratio:1;object-fit:cover;border-radius:3px;display:block;margin-bottom:7px}
.memory .noimg{display:grid;place-items:center;background:#fdeef4;font-size:32px}
.memory h4{margin:0;font:700 19px/1.1 var(--hand)}.memory small{color:#9a8aa2;font-weight:700;font-size:11px}
.memory p{margin:3px 0 0;font-size:12.5px;white-space:pre-wrap}
.memory .x{float:right;border:0;background:none;color:#c9a9bd;font-size:18px;padding:0}
.file-drop{display:block;border:2px dashed var(--line);border-radius:16px;padding:14px;text-align:center;font:700 18px var(--hand);color:var(--muted);cursor:pointer;margin:10px 0}
.file-drop input{display:none}

/* ===== kalender ===== */
.cal-head{display:flex;justify-content:space-between;align-items:center}
.cal-head h2{margin:0;text-transform:capitalize}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;margin-top:10px}
.cal-grid .wd{text-align:center;font:700 15px var(--hand);color:var(--muted);padding-bottom:4px}
.cal-grid button{aspect-ratio:1;min-width:0;border:0;background:none;border-radius:50%;font:500 14px var(--round);position:relative;transition:background .15s}
.cal-grid button.today{background:var(--pink);font-weight:700}
.cal-grid button.selected{background:var(--ink);color:var(--paper)}
.cal-grid button.marked:after{content:"";position:absolute;bottom:4px;left:50%;width:5px;height:5px;margin-left:-2.5px;border-radius:50%;background:var(--pink2)}

/* ===== toggle ===== */
.switch{position:relative;width:52px;height:30px;flex:none}
.switch input{position:absolute;opacity:0;inset:0;margin:0;cursor:pointer;z-index:1}
.switch span{position:absolute;inset:0;background:var(--line);border-radius:99px;transition:.2s}
.switch span:before{content:"";position:absolute;width:24px;height:24px;left:3px;top:3px;background:#fff;border-radius:50%;transition:.2s;box-shadow:0 2px 4px #0002}
.switch input:checked+span{background:var(--pink2)}.switch input:checked+span:before{transform:translateX(22px)}

/* ===== bottom sheet ===== */
.scrim{position:absolute;inset:0;z-index:30;background:#2d203566;opacity:0;pointer-events:none;transition:opacity .25s}
.scrim.show{opacity:1;pointer-events:auto}
.sheet{position:absolute;left:0;right:0;bottom:0;z-index:31;background:var(--paper);border-radius:28px 28px 0 0;padding:10px 18px calc(22px + var(--safe-b));transform:translateY(105%);transition:transform .32s cubic-bezier(.2,.9,.3,1);max-height:85%;overflow:auto}
.sheet.show{transform:none}
.grab{width:42px;height:5px;border-radius:99px;background:var(--line);margin:0 auto 14px}
.sheet h2{font:600 20px var(--round);margin:0 0 12px}
.seg{display:flex;gap:6px;background:var(--bg);border-radius:16px;padding:4px}
.seg button{flex:1;border:0;background:none;border-radius:12px;padding:9px 4px;font:600 13px var(--round);color:var(--muted)}
.seg button.on{background:var(--paper);color:var(--ink);box-shadow:0 2px 6px #4a3b5215}
.quick{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}
.quick button{border:0;background:var(--bg);border-radius:18px;padding:14px;text-align:left;font:600 14px var(--round)}
.quick button span{display:block;font-size:22px;margin-bottom:4px}

/* ===== sampul / splash ===== */
.splash{position:absolute;inset:0;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:30px;background:linear-gradient(170deg,var(--lilac),var(--pink) 60%,var(--butter));transition:opacity .4s,transform .4s}
.splash.hide{opacity:0;transform:scale(1.05);pointer-events:none}
.splash svg{width:170px;animation:float 3s ease-in-out infinite}
.splash h1{font:700 52px/.95 var(--round);margin:14px 0 6px;letter-spacing:-1px}
.splash h1 span{color:var(--pink2)}
.splash .hand{color:var(--ink);opacity:.7;font-size:22px}
.splash p.sub{margin:18px 0 30px;line-height:1.5;opacity:.75;font-weight:600}
.splash .btn{padding:15px 34px;font-size:17px;border-radius:20px;box-shadow:0 8px 20px #4a3b5233}
.dots{display:flex;gap:6px;margin-top:22px}.dots i{width:7px;height:7px;border-radius:50%;background:var(--ink);opacity:.2}.dots i:first-child{opacity:.7;width:20px;border-radius:99px}

/* ===== kejutan ===== */
.overlay{position:absolute;inset:0;z-index:60;display:grid;place-items:center;padding:24px;background:#2d203580;backdrop-filter:blur(3px);animation:fade .25s}
.overlay[hidden]{display:none}
#confetti{position:absolute;inset:0;pointer-events:none;width:100%;height:100%}
.s-card{position:relative;width:100%;background:var(--paper);border-radius:30px;padding:20px 20px 16px;text-align:center;box-shadow:0 20px 50px #2d203540;animation:pop .5s cubic-bezier(.2,1.5,.4,1)}
.s-moci{width:120px;margin-top:-78px;animation:bounce 1.4s ease-in-out infinite}
.s-card h2{font:600 24px var(--round);margin:2px 0}
.s-card ul{list-style:none;padding:0;margin:14px 0;display:grid;gap:7px}
.s-card li{background:var(--pink);border-radius:14px;padding:10px;font-weight:700}
.s-card li:nth-child(2){background:var(--lilac)}.s-card li:nth-child(3){background:var(--mint)}.s-card li:nth-child(4){background:var(--butter)}
.s-card .say{font:700 21px/1.2 var(--hand);margin:4px 0 16px}
.link{display:block;margin:12px auto 0;border:0;background:none;font:700 16px var(--hand);color:var(--muted);text-decoration:underline}
@keyframes pop{from{transform:scale(.5) rotate(-6deg);opacity:0}}
@keyframes bounce{50%{transform:translateY(-10px)}}
@keyframes fade{from{opacity:0}}

/* ===== toast ===== */
.toast{position:absolute;left:50%;bottom:calc(var(--nav-h) + var(--safe-b) + 14px);z-index:40;transform:translate(-50%,10px);background:var(--ink);color:var(--paper);font:600 14px var(--round);padding:11px 18px;border-radius:99px;white-space:nowrap;opacity:0;pointer-events:none;transition:.25s;box-shadow:0 8px 20px #2d203533}
.toast.show{opacity:1;transform:translate(-50%,0)}

@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
<linearGradient id="rg" x1="0" x2="1"><stop offset="0" stop-color="#c6a9f2"/><stop offset="1" stop-color="#ff8fb5"/></linearGradient>
<symbol id="moci" viewBox="0 0 120 110">
<circle cx="30" cy="30" r="13" fill="#dcc6e8"/><circle cx="90" cy="30" r="13" fill="#dcc6e8"/>
<circle cx="30" cy="30" r="6.5" fill="#f7c4d6"/><circle cx="90" cy="30" r="6.5" fill="#f7c4d6"/>
<ellipse cx="60" cy="66" rx="49" ry="41" fill="#ebdcf4"/>
<ellipse cx="60" cy="78" rx="27" ry="18" fill="#faf3fc"/>
<ellipse cx="44" cy="59" rx="4.4" ry="5.4" fill="#4a3b52"/><ellipse cx="76" cy="59" rx="4.4" ry="5.4" fill="#4a3b52"/>
<circle cx="45.8" cy="57" r="1.7" fill="#fff"/><circle cx="77.8" cy="57" r="1.7" fill="#fff"/>
<ellipse cx="33" cy="70" rx="7.5" ry="4.3" fill="#ffb3cb"/><ellipse cx="87" cy="70" rx="7.5" ry="4.3" fill="#ffb3cb"/>
<path d="M55 67 q5 5 10 0" stroke="#4a3b52" stroke-width="2.6" fill="none" stroke-linecap="round"/>
<path d="M60 13 l3 7 7 1 -5 5 1.4 7 -6.4 -3.5 -6.4 3.5 1.4 -7 -5 -5 7 -1z" fill="#ffd66e" stroke="#e8b84a" stroke-width="1"/>
</symbol></defs></svg>

<div class="phone" id="phone">

<!-- splash -->
<div class="splash" id="cover">
  <svg viewBox="0 0 120 110" aria-hidden="true"><use href="#moci"/></svg>
  <h1>Becoming<br><span>Her</span></h1>
  <p class="hand">buku kecilku · 2027</p>
  <p class="sub">Tempat nyimpen mimpi, cerita,<br>dan progres kecil-kecilan.</p>
  <button class="btn" onclick="enterApp()">Mulai yuk →</button>
</div>

<header class="appbar" id="appbar">
  <button class="ibtn" id="backBtn" onclick="goBack()" aria-label="Kembali" hidden><svg class="i" viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7"/></svg></button>
  <h1 id="barTitle">Becoming <span>Her</span></h1>
  <button class="ibtn" id="themeBtn" onclick="toggleTheme()" aria-label="Mode gelap">🌙</button>
</header>

<main id="main">

<!-- BERANDA -->
<section class="screen active" id="home">
  <div class="greet"><p id="greet">hai kamu 👋</p><h2 id="todayBig"></h2></div>

  <div class="card moci-card" onclick="newQuote()">
    <svg viewBox="0 0 120 110" aria-hidden="true"><use href="#moci"/></svg>
    <div class="bub"><span id="quote">pelan-pelan aja, yang penting jalan.</span><small>ketuk buat kata-kata lain</small></div>
  </div>

  <div class="shortcuts">
    <button class="sc" onclick="go('monthly')"><span style="background:var(--lilac)">🗓️</span>Bulanan</button>
    <button class="sc" onclick="go('journal')"><span style="background:var(--butter)">📝</span>Jurnal</button>
    <button class="sc" onclick="go('growth')"><span style="background:var(--mint)">🌱</span>Bertumbuh</button>
    <button class="sc" onclick="go('memories')"><span style="background:var(--pink)">📸</span>Kenangan</button>
  </div>

  <div class="sec-title"><h2>Progres kamu</h2></div>
  <div class="card overview">
    <div class="ring"><svg viewBox="0 0 100 100"><circle class="bgc" cx="50" cy="50" r="42"/><circle class="fgc" id="ringFg" cx="50" cy="50" r="42" stroke-dasharray="263.9" stroke-dashoffset="263.9"/></svg><b><span id="ringPct">0%</span></b></div>
    <div class="minis">
      <div class="mini"><span class="ico">🌟</span><b id="doneCount">0</b>mimpi kesampaian</div>
      <div class="mini"><span class="ico l">✅</span><b id="goalCount">0</b>target beres</div>
      <div class="mini"><span class="ico m">📸</span><b id="memoryCount">0</b>kenangan</div>
    </div>
  </div>

  <div class="sec-title"><h2>Kebiasaan hari ini</h2><button onclick="go('growth')">atur</button></div>
  <div id="homeHabits"></div>

  <div class="sec-title"><h2>Bulan ini</h2><button onclick="go('monthly')">lihat</button></div>
  <div class="card" id="currentMonthBox" onclick="go('monthly')" style="cursor:pointer"></div>

  <div class="sec-title"><h2>Habis ini mau ngapain?</h2></div>
  <div class="card"><p class="hand">satu langkah kecil aja cukup</p><div class="row"><input class="input" id="nextThing" placeholder="misal: beli buku sketsa"><button class="btn" onclick="saveNext()">Simpan</button></div><p class="muted" id="nextSaved" style="margin:8px 0 0"></p></div>
</section>

<!-- MIMPI -->
<section class="screen" id="bucket">
  <div class="card" style="background:linear-gradient(135deg,var(--pink),var(--butter))"><p class="hand" style="color:var(--ink);opacity:.7">tulis aja dulu, nggak ada deadline-nya</p><h2 id="bucketHead" style="font-size:22px;margin-top:2px"></h2><div class="progress" style="background:#fff8"><i id="overallBar"></i></div></div>
  <div class="row" style="margin:0 0 14px"><input id="bucketInput" class="input" placeholder="mimpi baru..." style="background:var(--paper)"><button class="btn pink" onclick="addBucket()">Tambah</button></div>
  <div id="bucketList"></div>
</section>

<!-- KALENDER -->
<section class="screen" id="calendar">
  <div class="card"><div class="cal-head"><button class="ibtn" onclick="changeCal(-1)" aria-label="Bulan sebelumnya" style="background:var(--bg);box-shadow:none"><svg class="i" viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7"/></svg></button><h2 id="calTitle"></h2><button class="ibtn" onclick="changeCal(1)" aria-label="Bulan berikutnya" style="background:var(--bg);box-shadow:none"><svg class="i" viewBox="0 0 24 24"><path d="M9 5l7 7-7 7"/></svg></button></div><div class="cal-grid" id="calendarGrid"></div></div>
  <div class="card"><div style="display:flex;justify-content:space-between;align-items:center"><h2 id="calSelected" style="text-transform:capitalize">pilih tanggal</h2><button class="btn soft sm" onclick="calToday()">hari ini</button></div><textarea id="calNote" placeholder="rencana, kejadian lucu, apa aja..." style="margin-top:10px"></textarea><div class="row"><button class="btn" style="flex:1" onclick="saveCalNote()">Simpan</button><button class="btn soft" onclick="delCalNote()">Hapus</button></div></div>
  <div class="sec-title"><h2>Catatan bulan ini</h2></div>
  <div id="calMonthNotes"></div>
</section>

<!-- MENU -->
<section class="screen" id="menu">
  <div class="card" style="display:flex;align-items:center;gap:12px;background:linear-gradient(135deg,var(--lilac),var(--pink))"><svg viewBox="0 0 120 110" style="width:64px"><use href="#moci"/></svg><div><h2 style="margin:0">Buku kecilku</h2><p class="hand" style="color:var(--ink);opacity:.7">edisi 2027</p></div></div>
  <div class="sec-title"><h2>Fitur</h2></div>
  <div class="cells">
    <button class="cell" onclick="go('monthly')"><span class="ico l">🗓️</span><span class="txt">Target bulanan<small>tema tiap bulan</small></span><span class="chev">›</span></button>
    <button class="cell" onclick="go('journal')"><span class="ico b">📝</span><span class="txt">Jurnal<small>refleksi & corat-coret</small></span><span class="chev">›</span></button>
    <button class="cell" onclick="go('growth')"><span class="ico m">🌱</span><span class="txt">Bertumbuh<small>6 hal yang dirawat + kebiasaan</small></span><span class="chev">›</span></button>
    <button class="cell" onclick="go('memories')"><span class="ico">📸</span><span class="txt">Kenangan<small>rak polaroid</small></span><span class="chev">›</span></button>
  </div>
  <div class="sec-title"><h2>Pengaturan</h2></div>
  <div class="cells">
    <label class="cell"><span class="ico s">🌙</span><span class="txt">Mode gelap</span><span class="switch"><input type="checkbox" id="darkToggle" onchange="setDark(this.checked)"><span></span></span></label>
    <label class="cell"><span class="ico">🎁</span><span class="txt">Kejutan pas buka<small>Moci nyambut kalau ada progres</small></span><span class="switch"><input type="checkbox" id="surpriseToggle" onchange="setSurprise(this.checked)"><span></span></span></label>
    <button class="cell" onclick="demoSurprise()"><span class="ico b">👀</span><span class="txt">Intip contoh kejutan</span><span class="chev">›</span></button>
    <button class="cell" onclick="showCover()"><span class="ico l">✨</span><span class="txt">Lihat layar pembuka</span><span class="chev">›</span></button>
  </div>
  <p class="hand" style="text-align:center;margin-top:20px">semua isinya cuma kesimpen di HP/laptop ini 💜</p>
</section>

<!-- BULANAN -->
<section class="screen" id="monthly">
  <div class="monthscroll" id="monthGrid"></div>
  <div id="monthDetails"></div>
</section>

<!-- JURNAL -->
<section class="screen" id="journal">
  <div class="seg" style="margin-bottom:14px"><button class="on" id="segRef" onclick="journalTab(0)">Refleksi bulanan</button><button id="segFree" onclick="journalTab(1)">Corat-coret</button></div>
  <div id="jRef" class="card"><select id="journalMonth" aria-label="Pilih bulan"></select><div id="journalFields"></div><div class="row"><button class="btn" style="flex:1" onclick="saveJournal()">Simpan</button><button class="btn soft" onclick="clearJournal()">Kosongin</button></div></div>
  <div id="jFree" class="card" hidden><p class="hand">mau curhat, nulis ide, bebas</p><textarea id="freewrite" class="lined" placeholder="dear diary, hari ini..." style="margin-top:8px"></textarea><button class="btn block" style="margin-top:10px" onclick="saveFreewrite()">Simpan</button></div>
</section>

<!-- BERTUMBUH -->
<section class="screen" id="growth">
  <div class="sec-title" style="margin-top:4px"><h2>Kebiasaan harian</h2></div>
  <div class="row" style="margin:0 0 12px"><input id="habitInput" class="input" placeholder="misal: baca 10 halaman" style="background:var(--paper)"><button class="btn pink" onclick="addHabit()">Tambah</button></div>
  <div id="habitList"></div>
  <div class="sec-title"><h2>6 hal yang lagi aku rawat</h2></div>
  <div class="card" id="growthAreas"></div>
</section>

<!-- KENANGAN -->
<section class="screen" id="memories">
  <div class="card"><h2>Kenangan baru</h2><p class="hand">biar nanti bisa senyum-senyum sendiri</p>
    <input id="memTitle" class="input" placeholder="judulnya apa?" style="margin-top:10px">
    <textarea id="memText" placeholder="ceritain dikit dong..." style="margin-top:8px;min-height:80px"></textarea>
    <label class="file-drop"><input type="file" accept="image/*" id="memPhoto" onchange="fileName(this)"><span id="fileLbl">+ tambahin foto (boleh skip)</span></label>
    <button class="btn block" id="memBtn" onclick="addMemory()">Simpan kenangan</button>
  </div>
  <div class="sec-title"><h2>Rak kenangan</h2></div>
  <div id="memoryList" class="memories"></div>
</section>

</main>

<!-- nav bawah -->
<nav class="bottomnav">
  <button class="nav active" data-tab="home" onclick="go('home')"><svg class="i" viewBox="0 0 24 24"><path d="M3.5 11 12 4l8.5 7v8.5a1.5 1.5 0 0 1-1.5 1.5h-4v-6h-6v6H5a1.5 1.5 0 0 1-1.5-1.5z"/></svg>Beranda</button>
  <button class="nav" data-tab="bucket" onclick="go('bucket')"><svg class="i" viewBox="0 0 24 24"><path d="M12 3.5l2.6 5.3 5.9.9-4.3 4.1 1 5.8L12 16.9l-5.2 2.7 1-5.8-4.3-4.1 5.9-.9z"/></svg>Mimpi</button>
  <button class="fab" onclick="openSheet()" aria-label="Tambah"><svg class="i" viewBox="0 0 24 24" style="stroke-width:3"><path d="M12 5v14M5 12h14"/></svg></button>
  <button class="nav" data-tab="calendar" onclick="go('calendar')"><svg class="i" viewBox="0 0 24 24"><rect x="3.5" y="5" width="17" height="15.5" rx="3.5"/><path d="M3.5 10h17M8 3v4M16 3v4"/></svg>Kalender</button>
  <button class="nav" data-tab="menu" onclick="go('menu')"><svg class="i" viewBox="0 0 24 24"><rect x="4" y="4" width="6.5" height="6.5" rx="2"/><rect x="13.5" y="4" width="6.5" height="6.5" rx="2"/><rect x="4" y="13.5" width="6.5" height="6.5" rx="2"/><rect x="13.5" y="13.5" width="6.5" height="6.5" rx="3.25"/></svg>Menu</button>
</nav>

<!-- sheet tambah cepat -->
<div class="scrim" id="scrim" onclick="closeSheet()"></div>
<div class="sheet" id="sheet" role="dialog" aria-modal="true" aria-labelledby="sheetTitle">
  <div class="grab"></div>
  <h2 id="sheetTitle">Mau nambahin apa?</h2>
  <div class="seg" id="addSeg"><button class="on" data-k="dream">🌈 Mimpi</button><button data-k="habit">🔁 Kebiasaan</button><button data-k="note">📅 Catatan</button></div>
  <input class="input" id="quickInput" style="margin-top:12px" placeholder="mimpi baru...">
  <button class="btn pink block" style="margin-top:10px" onclick="quickSave()">Simpan</button>
  <div class="quick">
    <button onclick="closeSheet();go('memories')"><span>📸</span>Kenangan + foto</button>
    <button onclick="closeSheet();go('journal')"><span>📝</span>Tulis jurnal</button>
  </div>
</div>

<!-- kejutan -->
<div id="surprise" class="overlay" hidden>
  <canvas id="confetti"></canvas>
  <div class="s-card" role="dialog" aria-modal="true" aria-labelledby="sTitle">
    <svg class="s-moci" viewBox="0 0 120 110" aria-hidden="true"><use href="#moci"/></svg>
    <h2 id="sTitle">yeay, ada progres! 🎉</h2>
    <p class="muted" id="sIntro" style="margin:0">sejak terakhir kamu ke sini:</p>
    <ul id="sList"></ul>
    <p class="say" id="sCheer"></p>
    <button class="btn pink block" id="sClose" onclick="closeSurprise()">makasih Moci!</button>
    <button class="link" onclick="disableSurprise()">jangan munculin lagi</button>
  </div>
</div>
<div class="toast" id="toast" role="status"></div>
</div>

<script>
const KEY="becomingher";
const months=[
["Januari","❄️","Mulai lagi dari awal","Kenalan lagi sama diri sendiri, beresin kamar, mulai pelan-pelan.",["Nulis surat buat diriku di awal 2027","Beresin dan rapihin kamar","Bikin playlist buat tahun ini","Baca satu buku","Nulis minimal 4 kali bulan ini","Lukis satu karya","Nyobain solo date","Bikin daftar mimpi"]],
["Februari","💌","Sayang diri sendiri","Baik-baik sama diri sendiri, pede-in diri pelan-pelan.",["Tulis 10 hal yang aku suka dari diriku","Bikin rutinitas self-care yang bikin tenang","Pakai baju favorit","Latihan bilang 'nggak' kalau perlu","Ajak diri sendiri jalan-jalan","Nulis surat sayang buat diri sendiri"]],
["Maret","📚","Si kutu buku","Baca, belajar, dan lihat dunia lebih luas.",["Baca satu buku","Cari tahu satu topik sejarah","Belajar bahasa Prancis","Nonton satu film dokumenter","Hafalin 10 kata baru","Bikin catatan soal hal yang baru aku pelajari"]],
["April","🎨","Lagi mode kreatif","Kasih ruang buat seni, tulisan, dan khayalan.",["Nulis puisi","Mulai cerpen","Lukis atau sketsa","Bikin moodboard","Foto-foto dengan satu tema","Nyobain teknik gambar baru"]],
["Mei","⏰","Belajar disiplin","Bikin rutinitas yang ramah, bukan yang nyiksa.",["Bikin jadwal mingguan yang masuk akal","Catat jam tidur seminggu","Jaga meja tetap rapi","Selesaiin satu tugas yang ketunda","Rencanain minggu tiap hari Minggu","Ambil satu hari libur beneran"]],
["Juni","💸","Belajar mandiri","Skill baru, ngatur duit, dan pede soal karier.",["Catat pengeluaran sebulan","Update CV","Belajar satu rumus Excel","Cari tahu satu peluang kerja","Nabung walau dikit","Latihan nulis email yang profesional"]],
["Juli","🧳","Nyobain hal baru","Coba yang belum pernah, kumpulin cerita.",["Main ke tempat baru","Nyobain makanan baru","Jalan-jalan sehari","Datang ke pameran atau acara","Ngobrol sama orang baru","Bikin diary foto kecil"]],
["Agustus","🎤","Lebih pede","Latihan ngomong, berani tampil.",["Rekam diriku lagi ngomong","Latihan presentasi","Share satu tulisanku","Nyoba sesuatu di luar zona nyaman","Rayain satu momen berani","Tulis kelebihan-kelebihanku"]],
["September","🥐","Bonjour, Prancis","Bahasa, budaya, dan mimpi kuliah.",["Belajar bahasa Prancis tiap minggu","Kepoin seni atau sejarah Prancis","Cari info program kuliah","Nonton film Prancis","Nulis satu halaman catatan bahasa Prancis","Bikin moodboard kampus impian"]],
["Oktober","🖌️","Dunia seniku","Makin rajin berkarya, mulai kumpulin portofolio.",["Selesaiin satu lukisan","Revisi satu cerita","Kumpulin karya ke folder portofolio","Nyobain gaya nulis baru","Bikin sesuatu cuma buat seru-seruan","Dokumentasiin proses berkaryaku"]],
["November","🍂","Ngaca sebentar","Lihat udah sejauh apa, dan apa yang aku butuhin.",["Lihat lagi tahun ini udah ngapain aja","Nulis satu pelajaran hidup","Lihat-lihat foto lama","Rayain pencapaian kecil","Lepasin satu ekspektasi","Rencanain apa yang aku butuh berikutnya"]],
["Desember","🎄","Penutup yang manis","Rayain, kenang, terus mimpi lagi.",["Bikin recap setahun","Nulis surat buat aku di masa depan","Tulis kenangan favorit tahun ini","Rayain diriku yang udah tumbuh","Bikin vision board 2028","Istirahat dan nikmatin akhir tahun"]]
];
const defaultDreams=["S2 di luar negeri","Lihat Menara Eiffel langsung","Lancar ngomong bahasa Prancis","Nerbitin novel sendiri","Punya pojok baca yang nyaman","Dapet duit dari karya sendiri","Lukis pemandangan yang aku suka banget","Solo trip","Lihat sunset di pantai","Main ke museum seni","Pede ngomong di depan banyak orang","Koleksi buku makin banyak","Bikin album kenangan tiap tahun","Lihat langit penuh bintang","Hidup stabil tapi tetap cantik","Jalan-jalan ke tempat yang alamnya bagus banget","Punya portofolio karya sendiri","Belajar skill baru buat karier"];
const oldDreams=[["Study for a master's degree abroad","Kuliah S2 di luar negeri"],["Visit Paris and see the Eiffel Tower","Mengunjungi Paris dan melihat Menara Eiffel"],["Speak French confidently","Lancar berbahasa Prancis"],["Publish my own novel","Menerbitkan novelku sendiri"],["Have a cozy personal reading nook","Punya pojok baca yang nyaman"],["Earn money from my own skills or creations","Menghasilkan uang dari keterampilan atau karyaku"],["Paint a landscape I truly love","Melukis pemandangan yang benar-benar kusukai"],["Go on a solo trip","Bepergian sendirian"],["Watch a sunset by the sea","Menonton matahari terbenam di tepi laut"],["Visit an art museum","Mengunjungi museum seni"],["Build confidence speaking in public","Percaya diri berbicara di depan umum"],["Grow my own book collection","Menambah koleksi bukuku"],["Create a yearly memory album","Membuat album kenangan tahunan"],["See a sky full of stars","Melihat langit penuh bintang"],["Build a stable life that still feels beautiful","Membangun hidup yang stabil tapi tetap indah"],["Visit places with breathtaking nature","Mengunjungi tempat dengan alam yang memukau"],["Make my own creative portfolio","Membuat portofolio kreatifku sendiri"],["Learn a new skill that supports my career","Mempelajari keterampilan baru untuk karierku"]];
const areas=[["📖","Otak","Baca, belajar bahasa, sejarah, sastra, psikologi.",""],["🎨","Kreativitas","Nulis, lukis, foto, prakarya, proyek iseng.","l"],["💼","Karier & duit","Skill kerja, CV, portofolio, nabung.","b"],["🪞","Diri sendiri","Kenal diri, pede, batasan, cara ngomong.","s"],["🛁","Self-care","Tidur cukup, gerak, skincare, kamar yang adem.","m"],["🌍","Pengalaman","Solo date, jalan-jalan, temen, tempat baru.","l"]];
const quotes=["pelan-pelan aja, yang penting jalan.","hari ini segini juga udah cukup kok.","kamu udah sejauh ini lho!","istirahat juga termasuk progres.","nggak harus sempurna, yang penting nyoba.","minum air dulu yuk 💧","hal kecil hari ini, cerita seru nanti.","boleh capek, jangan nyerah ya.","kamu lagi bangun hidup, bukan lomba lari.","jangan lupa senyum, Moci liat nih 👀"];
const fields=["Bulan ini aku ngapain aja?","Hal baru yang aku pelajari","Momen paling seru","Sesuatu yang aku bikin","Yang bikin aku bangga","Yang bikin capek / susah","Yang pengen aku perbaiki","Bulan depan pengen nyobain..."];
const labels={dreams:"mimpi kesampaian",goals:"target bulanan beres",habits:"kali centang kebiasaan",journals:"refleksi bulanan ditulis",memories:"kenangan baru"};
const cheers=["ih keren banget sih kamu 🥹","Moci bangga, beneran deh!","lihat tuh, kamu jalan terus ✨","dikit-dikit lama-lama jadi bukit~","lanjut lagi yuk, aku temenin!"];
const titles={home:'Becoming <span>Her</span>',bucket:"Mimpiku 🌈",calendar:"Kalender",menu:"Menu",monthly:"Target bulanan",journal:"Jurnal",growth:"Bertumbuh",memories:"Kenangan"};
const TABS=["home","bucket","calendar","menu"];

let data={};try{data=JSON.parse(localStorage.getItem(KEY)||"{}")}catch(e){data={}}
let calDate=new Date(new Date().getFullYear(),new Date().getMonth(),1),selectedCalDay=null,selectedMonth=0,current="home",lastTab="home";
const $=id=>document.getElementById(id);
const pad=n=>String(n).padStart(2,"0");
function localDate(d=new Date()){return `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`}
function journeyMonth(){let d=new Date();return d.getFullYear()<2027?0:d.getMonth()}
function prettyDate(key){let [y,m,d]=key.split("-").map(Number);return new Date(y,m-1,d).toLocaleDateString("id-ID",{weekday:"long",day:"numeric",month:"long"})}
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function buzz(){try{navigator.vibrate&&navigator.vibrate(12)}catch(e){}}
let tt;function toast(msg){let t=$("toast");t.textContent=msg;t.classList.add("show");clearTimeout(tt);tt=setTimeout(()=>t.classList.remove("show"),2000)}

function persist(){try{localStorage.setItem(KEY,JSON.stringify(data));return true}catch(e){toast("Yah, memori penuh 😢 hapus beberapa foto dulu ya");return false}}
function save(){persist();renderAll()}

/* ===== navigasi ala aplikasi ===== */
function go(id){
  if(id===current)return;
  let backward=TABS.includes(id)&&!TABS.includes(current);
  document.querySelectorAll(".screen").forEach(s=>{s.classList.remove("active","back")});
  let el=$(id);el.classList.add("active");if(backward)el.classList.add("back");
  if(TABS.includes(id)){lastTab=id;document.querySelectorAll(".nav").forEach(b=>b.classList.toggle("active",b.dataset.tab===id))}
  $("backBtn").hidden=TABS.includes(id);
  $("themeBtn").hidden=id!=="home";
  $("barTitle").innerHTML=titles[id];
  $("main").scrollTop=0;$("appbar").classList.remove("scrolled");
  current=id;
  try{history.replaceState(null,"","#"+id)}catch(e){}
}
function goBack(){go(lastTab)}
$("main").addEventListener("scroll",()=>$("appbar").classList.toggle("scrolled",$("main").scrollTop>6),{passive:true});

/* ===== sheet ===== */
let addKind="dream";const ph={dream:"mimpi baru...",habit:"misal: minum 8 gelas air",note:"catatan buat hari ini..."};
document.querySelectorAll("#addSeg button").forEach(b=>b.onclick=()=>{addKind=b.dataset.k;document.querySelectorAll("#addSeg button").forEach(x=>x.classList.toggle("on",x===b));$("quickInput").placeholder=ph[addKind];$("quickInput").focus()});
function openSheet(){$("scrim").classList.add("show");$("sheet").classList.add("show");buzz();setTimeout(()=>$("quickInput").focus(),300)}
function closeSheet(){$("scrim").classList.remove("show");$("sheet").classList.remove("show");$("quickInput").blur()}
function quickSave(){let v=$("quickInput").value.trim();if(!v){toast("Tulis dulu dong 😄");return}
  if(addKind==="dream"){data.bucket.push({text:v,done:false});toast("Mimpi baru masuk 🌈")}
  else if(addKind==="habit"){data.habits.push({text:v,checks:{}});toast("Kebiasaan ditambah 🔁")}
  else{let k=localDate();data.calendar[k]=data.calendar[k]?data.calendar[k]+"\n"+v:v;toast("Dicatat di kalender 📅");renderCalendar()}
  $("quickInput").value="";save();closeSheet()}
$("quickInput").addEventListener("keydown",e=>{if(e.key==="Enter")quickSave()});

/* ===== init ===== */
function init(){
  applyTheme();
  if(!data.bucket)data.bucket=defaultDreams.map(x=>({text:x,done:false}));
  data.bucket.forEach(b=>{let k=oldDreams.findIndex(p=>p.includes(b.text));if(k>-1)b.text=defaultDreams[k]});
  for(const [k,v] of [["months",{}],["memories",[]],["habits",[]],["journals",{}],["growth",{}],["calendar",{}],["freewrite",""]])if(data[k]===undefined)data[k]=v;
  let h=new Date().getHours();$("greet").textContent=h<11?"selamat pagi ☀️":h<15?"selamat siang 🌤️":h<18?"selamat sore 🌇":"selamat malam 🌙";
  $("todayBig").textContent=new Date().toLocaleDateString("id-ID",{weekday:"long",day:"numeric",month:"long"});
  [["bucketInput",addBucket],["habitInput",addHabit],["nextThing",saveNext]].forEach(([id,fn])=>$(id).addEventListener("keydown",e=>{if(e.key==="Enter")fn()}));
  newQuote();setupMonths();setupJournal();renderGrowth();
  $("nextThing").value=data.next||"";$("freewrite").value=data.freewrite;
  $("surpriseToggle").checked=data.surprise!==false;
  selectedCalDay=localDate();renderCalendar();
  renderAll();persist();
  let start=(location.hash||"").slice(1);if(titles[start]&&start!=="home"){if(!TABS.includes(start))lastTab="menu";go(start)}
  if(entered)checkSurprise();
}
let entered=false;try{entered=localStorage.getItem("becomingher_entered")==="1"}catch(e){}
if(entered)$("cover").style.display="none";
function enterApp(){$("cover").classList.add("hide");setTimeout(()=>$("cover").style.display="none",400);try{localStorage.setItem("becomingher_entered","1")}catch(e){}checkSurprise()}
function showCover(){let c=$("cover");c.style.display="";c.classList.remove("hide")}
function applyTheme(){document.body.classList.toggle("dark",!!data.dark);$("themeBtn").textContent=data.dark?"☀️":"🌙";$("darkToggle").checked=!!data.dark;document.querySelector('meta[name=theme-color]').content=data.dark?"#231d2a":"#fbf4f8"}
function setDark(on){data.dark=on;applyTheme();persist()}
function toggleTheme(){setDark(!data.dark)}
let lastQ=-1;function newQuote(){let i;do{i=Math.floor(Math.random()*quotes.length)}while(i===lastQ);lastQ=i;$("quote").textContent=quotes[i]}

/* ===== mimpi ===== */
function addBucket(){let v=$("bucketInput").value.trim();if(!v)return;data.bucket.push({text:v,done:false});$("bucketInput").value="";save();toast("Mimpi baru masuk 🌈")}
function bucketHtml(){let arr=data.bucket;if(!arr.length)return '<div class="cells"><div class="empty">masih kosong nih, tulis satu yuk</div></div>';let order=arr.map((x,i)=>[x,i]).sort((a,b)=>a[0].done-b[0].done);return '<div class="cells">'+order.map(([x,i])=>`<div class="cell ${x.done?'done':''}"><input type="checkbox" class="ck" ${x.done?'checked':''} onchange="toggleBucket(${i},this.checked)" aria-label="Tandai kesampaian"><span class="txt">${esc(x.text)}</span><button class="x" aria-label="Hapus" onclick="delBucket(${i})">×</button></div>`).join("")+'</div>'}
function toggleBucket(i,v){data.bucket[i].done=v;buzz();save();if(v)toast("Aaa kesampaian! 🎉")}
function delBucket(i){let it=data.bucket.splice(i,1)[0];save();toastUndo("Dihapus",()=>{data.bucket.splice(i,0,it);save()})}
function toastUndo(msg,undo){let t=$("toast");t.innerHTML=`${msg} · <u style="cursor:pointer">urungkan</u>`;t.style.pointerEvents="auto";t.onclick=()=>{undo();t.classList.remove("show");t.onclick=null};t.classList.add("show");clearTimeout(tt);tt=setTimeout(()=>{t.classList.remove("show");t.style.pointerEvents="";t.onclick=null},3500)}

/* ===== bulanan ===== */
function setupMonths(){$("monthGrid").innerHTML=months.map((m,i)=>`<button class="month" id="m${i}" onclick="selectMonth(${i})"><span class="e">${m[1]}</span><strong>${m[0].slice(0,3)}</strong></button>`).join("");selectMonth(journeyMonth())}
function selectMonth(i){selectedMonth=i;document.querySelectorAll(".month").forEach(x=>x.classList.remove("selected"));let b=$("m"+i);b.classList.add("selected");if(current==="monthly")b.scrollIntoView({inline:"center",block:"nearest",behavior:"smooth"});let m=months[i],st=data.months[i]||[],n=st.filter(Boolean).length;$("monthDetails").innerHTML=`<div class="card theme-hero"><div class="e">${m[1]}</div><p class="hand">${m[0]} 2027</p><h2>${m[2]}</h2><p class="muted" style="margin:4px 0 10px">${m[3]}</p><div class="progress" style="background:#fff8"><i style="width:${n/m[4].length*100}%"></i></div><span class="tag" style="background:var(--paper)">${n} dari ${m[4].length} beres</span></div><div class="cells">${m[4].map((t,j)=>`<label class="cell ${st[j]?'done':''}"><input type="checkbox" class="ck" ${st[j]?'checked':''} onchange="toggleMonth(${i},${j},this.checked)"><span class="txt">${esc(t)}</span></label>`).join("")}</div>`}
function toggleMonth(m,j,v){if(!data.months[m])data.months[m]=[];data.months[m][j]=v;buzz();save();selectMonth(m)}
function renderHomeMonth(){let m=journeyMonth(),st=data.months[m]||[],info=months[m],n=st.filter(Boolean).length,early=new Date().getFullYear()<2027;$("currentMonthBox").innerHTML=`<div style="display:flex;gap:12px;align-items:center"><span class="ico l" style="width:48px;height:48px;font-size:24px;border-radius:16px">${info[1]}</span><div style="flex:1;min-width:0"><p class="hand" style="font-size:16px">${early?"mulai Januari nanti":info[0]}</p><h3 style="margin:0">${info[2]}</h3></div><span class="tag">${n}/${info[4].length}</span></div><div class="progress"><i style="width:${n/info[4].length*100}%"></i></div>`}

/* ===== jurnal ===== */
function journalTab(k){$("jRef").hidden=k===1;$("jFree").hidden=k===0;$("segRef").classList.toggle("on",k===0);$("segFree").classList.toggle("on",k===1)}
function setupJournal(){let s=$("journalMonth");s.innerHTML=months.map((m,i)=>`<option value="${i}">${m[1]} ${m[0]} 2027</option>`).join("");s.value=journeyMonth();s.onchange=renderJournalFields;renderJournalFields()}
function renderJournalFields(){let m=$("journalMonth").value,saved=data.journals[m]||{};$("journalFields").innerHTML=fields.map((f,i)=>`<label class="lbl" for="jf${i}">${f}</label><textarea id="jf${i}" style="min-height:60px">${esc(saved[i]||"")}</textarea>`).join("")}
function saveJournal(){let m=$("journalMonth").value;data.journals[m]=fields.map((_,i)=>$("jf"+i).value);save();toast("Refleksinya udah kesimpen 💜")}
function clearJournal(){fields.forEach((_,i)=>$("jf"+i).value="")}
function saveFreewrite(){data.freewrite=$("freewrite").value;if(persist())toast("Kesimpen, rahasia aman 🤫")}

/* ===== bertumbuh ===== */
function renderGrowth(){$("growthAreas").innerHTML=areas.map((a,i)=>`<div class="area"><h3><span class="ico ${a[3]}">${a[0]}</span>${a[1]}</h3><p class="muted" style="margin:0">${a[2]}</p><div class="row"><input class="input" id="g${i}" placeholder="lagi ngapain buat ini?" value="${esc(data.growth[i]||"")}"><button class="btn sm" onclick="saveGrowth(${i})">Simpan</button></div></div>`).join("")}
function saveGrowth(i){data.growth[i]=$("g"+i).value;if(persist())toast("Oke, dicatat 🌱")}
function addHabit(){let t=$("habitInput").value.trim();if(!t)return;data.habits.push({text:t,checks:{}});$("habitInput").value="";save()}
function streak(h){let n=0,d=new Date();if(!h.checks[localDate(d)])d.setDate(d.getDate()-1);while(h.checks[localDate(d)]){n++;d.setDate(d.getDate()-1)}return n}
function habitsHtml(del){let today=localDate();if(!data.habits.length)return `<div class="cells"><div class="empty">belum ada kebiasaan${del?"":", ketuk ➕ buat nambah"}</div></div>`;return '<div class="cells">'+data.habits.map((h,i)=>{let s=streak(h);return `<label class="cell ${h.checks[today]?'done':''}"><input type="checkbox" class="ck" ${h.checks[today]?'checked':''} onchange="habitCheck(${i},this.checked)" aria-label="Centang hari ini"><span class="txt">${esc(h.text)}</span>${s>1?`<span class="tag">🔥 ${s}</span>`:''}${del?`<button class="x" aria-label="Hapus" onclick="event.preventDefault();delHabit(${i})">×</button>`:''}</label>`}).join("")+'</div>'}
function renderHabits(){$("habitList").innerHTML=habitsHtml(true);$("homeHabits").innerHTML=habitsHtml(false)}
function habitCheck(i,v){data.habits[i].checks[localDate()]=v;buzz();save()}
function delHabit(i){let it=data.habits.splice(i,1)[0];save();toastUndo("Dihapus",()=>{data.habits.splice(i,0,it);save()})}

/* ===== kenangan ===== */
function fileName(inp){$("fileLbl").textContent=inp.files[0]?"📎 "+inp.files[0].name:"+ tambahin foto (boleh skip)"}
function compressImage(file){return new Promise((res,rej)=>{let img=new Image(),url=URL.createObjectURL(file);img.onload=()=>{let s=Math.min(1,900/Math.max(img.width,img.height)),c=document.createElement("canvas");c.width=Math.round(img.width*s);c.height=Math.round(img.height*s);c.getContext("2d").drawImage(img,0,0,c.width,c.height);URL.revokeObjectURL(url);res(c.toDataURL("image/jpeg",.72))};img.onerror=()=>{URL.revokeObjectURL(url);rej()};img.src=url})}
async function addMemory(){let t=$("memTitle").value.trim(),p=$("memText").value.trim(),file=$("memPhoto").files[0];if(!t&&!p&&!file){toast("Isi dulu dikit ya 😄");return}let photo="";if(file){$("memBtn").textContent="bentar ya...";try{photo=await compressImage(file)}catch(e){toast("Fotonya nggak kebaca, coba yang lain")}$("memBtn").textContent="Simpan kenangan"}data.memories.unshift({title:t||"momen kecil",text:p,date:new Date().toLocaleDateString("id-ID",{day:"numeric",month:"short",year:"numeric"}),photo});if(!persist()){data.memories.shift();return}$("memTitle").value="";$("memText").value="";$("memPhoto").value="";fileName($("memPhoto"));renderAll();toast("Kenangan disimpan 📸")}
function delMemory(i){if(!confirm("Yakin mau hapus kenangan ini?"))return;data.memories.splice(i,1);save()}
const noImg=["🌸","🍰","🌙","🎀","☁️","🍓"];
function renderMemories(){$("memoryList").innerHTML=data.memories.length?data.memories.map((m,i)=>`<div class="memory">${m.photo?`<img src="${m.photo}" alt="">`:`<div class="noimg">${noImg[i%noImg.length]}</div>`}<button class="x" aria-label="Hapus" onclick="delMemory(${i})">×</button><h4>${esc(m.title)}</h4><small>${esc(m.date)}</small>${m.text?`<p>${esc(m.text)}</p>`:""}</div>`).join(""):'<div class="empty" style="grid-column:1/-1">raknya masih kosong 📷</div>'}

function saveNext(){data.next=$("nextThing").value.trim();save();if(data.next)toast("Sip, semangat! 💪")}

/* ===== kalender ===== */
function changeCal(n){calDate.setMonth(calDate.getMonth()+n);renderCalendar()}
function calToday(){let d=new Date();calDate=new Date(d.getFullYear(),d.getMonth(),1);selectCal(localDate())}
function renderCalendar(){let y=calDate.getFullYear(),m=calDate.getMonth(),first=new Date(y,m,1).getDay(),days=new Date(y,m+1,0).getDate(),today=localDate();$("calTitle").textContent=calDate.toLocaleDateString("id-ID",{month:"long",year:"numeric"});let html=["M","S","S","R","K","J","S"].map(x=>`<div class="wd">${x}</div>`).join("");for(let k=0;k<first;k++)html+="<div></div>";for(let d=1;d<=days;d++){let key=`${y}-${pad(m+1)}-${pad(d)}`;html+=`<button class="${selectedCalDay===key?'selected':''} ${data.calendar[key]?'marked':''} ${today===key?'today':''}" onclick="selectCal('${key}')" aria-label="${prettyDate(key)}">${d}</button>`}$("calendarGrid").innerHTML=html;if(selectedCalDay){$("calNote").value=data.calendar[selectedCalDay]||"";$("calSelected").textContent=selectedCalDay===today?"Hari ini":prettyDate(selectedCalDay)}let prefix=`${y}-${pad(m+1)}-`,notes=Object.entries(data.calendar).filter(([k,v])=>k.startsWith(prefix)&&v).sort();$("calMonthNotes").innerHTML='<div class="cells">'+(notes.length?notes.map(([k,v])=>`<button class="cell" onclick="selectCal('${k}');$('main').scrollTo({top:0,behavior:'smooth'})"><span class="ico">${Number(k.slice(8))}</span><span class="txt" style="font-weight:600">${esc(v)}</span><span class="chev">›</span></button>`).join(""):'<div class="empty">belum ada catatan</div>')+'</div>'}
function selectCal(key){selectedCalDay=key;buzz();renderCalendar()}
function saveCalNote(){if(!selectedCalDay){toast("Pilih tanggalnya dulu ya");return}let v=$("calNote").value.trim();if(v)data.calendar[selectedCalDay]=v;else delete data.calendar[selectedCalDay];if(persist()){renderCalendar();toast("Dicatat 📅")}}
function delCalNote(){if(!selectedCalDay||!data.calendar[selectedCalDay])return;delete data.calendar[selectedCalDay];persist();renderCalendar();toast("Catatannya dihapus")}

/* ===== kejutan ===== */
function snapshot(){return{dreams:data.bucket.filter(x=>x.done).length,goals:Object.values(data.months).flat().filter(Boolean).length,habits:data.habits.reduce((n,h)=>n+Object.values(h.checks).filter(Boolean).length,0),journals:Object.values(data.journals).filter(j=>Array.isArray(j)&&j.some(v=>v&&v.trim())).length,memories:data.memories.length}}
function checkSurprise(){let now=snapshot(),prev=data.lastSeen;data.lastSeen=now;persist();if(!prev||data.surprise===false)return;let gains=Object.keys(labels).map(k=>[k,(now[k]||0)-(prev[k]||0)]).filter(([,d])=>d>0);if(gains.length)setTimeout(()=>showSurprise(gains,false),450)}
function showSurprise(gains,demo){$("sTitle").textContent=demo?"kira-kira gini nanti 👀":"yeay, ada progres! 🎉";$("sIntro").textContent=demo?"(ini cuma contoh ya)":"sejak terakhir kamu ke sini:";$("sList").innerHTML=gains.map(([k,n])=>`<li>+${n} ${labels[k]}</li>`).join("");$("sCheer").textContent=cheers[Math.floor(Math.random()*cheers.length)];$("surprise").hidden=false;$("sClose").focus();buzz();confetti()}
function demoSurprise(){showSurprise([["dreams",1],["goals",3],["habits",5]],true)}
function closeSurprise(){$("surprise").hidden=true}
function setSurprise(on){data.surprise=on;$("surpriseToggle").checked=on;persist();toast(on?"Kejutan nyala 🎁":"Oke, kejutannya dimatiin")}
function disableSurprise(){setSurprise(false);closeSurprise()}
document.addEventListener("keydown",e=>{if(e.key==="Escape"){if(!$("surprise").hidden)closeSurprise();else closeSheet()}});
$("surprise").addEventListener("click",e=>{if(e.target.id==="surprise")closeSurprise()});
function confetti(){if(matchMedia("(prefers-reduced-motion: reduce)").matches)return;let c=$("confetti"),x=c.getContext("2d"),r=$("phone").getBoundingClientRect();c.width=r.width;c.height=r.height;let cols=["#ff8fb5","#c6a9f2","#9be0bd","#ffd66e","#8fc8ff","#ffc4d8"],sh=["♥","★","●"],ps=Array.from({length:100},()=>({x:Math.random()*c.width,y:-20-Math.random()*c.height*.6,s:10+Math.random()*10,vx:-1+Math.random()*2,vy:2+Math.random()*2.5,a:Math.random()*6,va:-.08+Math.random()*.16,col:cols[Math.random()*cols.length|0],sh:sh[Math.random()*3|0]})),t0=performance.now();x.textAlign="center";(function f(t){x.clearRect(0,0,c.width,c.height);ps.forEach(p=>{p.x+=p.vx+Math.sin(p.y/40)*.6;p.y+=p.vy;p.a+=p.va;x.save();x.translate(p.x,p.y);x.rotate(p.a);x.fillStyle=p.col;x.font=p.s+"px sans-serif";x.fillText(p.sh,0,0);x.restore()});if(t-t0<4500)requestAnimationFrame(f);else x.clearRect(0,0,c.width,c.height)})(t0)}

function renderAll(){$("bucketList").innerHTML=bucketHtml();let done=data.bucket.filter(x=>x.done).length,n=data.bucket.length,pct=n?Math.round(done/n*100):0;$("doneCount").textContent=done;$("overallBar").style.width=pct+"%";$("bucketHead").textContent=`${done} dari ${n} mimpi udah kesampaian`;$("ringFg").style.strokeDashoffset=263.9*(1-pct/100);$("ringPct").textContent=pct+"%";$("goalCount").textContent=Object.values(data.months).flat().filter(Boolean).length;$("memoryCount").textContent=data.memories.length;renderHomeMonth();renderHabits();renderMemories();$("nextSaved").textContent=data.next?"📌 habis ini: "+data.next:""}

/* ikon & manifest biar bisa dipasang di layar utama */
(function(){try{let c=document.createElement("canvas");c.width=c.height=512;let g=c.getContext("2d");let grd=g.createLinearGradient(0,0,512,512);grd.addColorStop(0,"#e9ddff");grd.addColorStop(1,"#ffd9e6");g.fillStyle=grd;g.fillRect(0,0,512,512);let svg=document.querySelector("#moci").innerHTML,img=new Image();img.onload=()=>{g.drawImage(img,76,90,360,330);let url=c.toDataURL("image/png");let l=document.createElement("link");l.rel="apple-touch-icon";l.href=url;document.head.appendChild(l);let l2=document.createElement("link");l2.rel="icon";l2.href=url;document.head.appendChild(l2);let man={name:"Becoming Her",short_name:"Becoming Her",display:"standalone",background_color:"#fbf4f8",theme_color:"#fbf4f8",start_url:location.href.split("#")[0],icons:[{src:url,sizes:"512x512",type:"image/png"}]};let m=document.createElement("link");m.rel="manifest";m.href=URL.createObjectURL(new Blob([JSON.stringify(man)],{type:"application/manifest+json"}));document.head.appendChild(m)};img.src="data:image/svg+xml;charset=utf-8,"+encodeURIComponent(`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 110">${svg}</svg>`)}catch(e){}})();

init();
</script>
</body>
</html>
