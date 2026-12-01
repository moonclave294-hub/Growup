<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f7eff6">
<title>Becoming Her</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Gaegu:wght@400;700&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#fbf4f8;--dot:#ecdcea;--paper:#fffdfb;--ink:#4a3b52;--muted:#9a8aa2;--line:#efdcec;--sh:#ecd6ea;
  --pink:#ffd9e6;--pink2:#ff9fbf;--lilac:#e7dbff;--lilac2:#a98be0;--butter:#fff1c2;--mint:#d6f2e4;--sky:#d9ecff;
  --accent:#b98ad6;--accent-ink:#fff;
  --hand:"Gaegu",cursive;--round:"Fredoka",system-ui,sans-serif;--body:"Nunito",system-ui,sans-serif;
}
body.dark{
  --bg:#231d2a;--dot:#352c3d;--paper:#2f2838;--ink:#f3eaf7;--muted:#b6a7c0;--line:#4a3e54;--sh:#18131d;
  --pink:#5a3a4b;--pink2:#ff9fbf;--lilac:#433a5c;--lilac2:#c6a9f2;--butter:#4f4630;--mint:#2f4a3f;--sky:#2f4157;--accent:#c79de3;
}
*{box-sizing:border-box}
body{margin:0;background-color:var(--bg);background-image:radial-gradient(var(--dot) 1.5px,transparent 2px);background-size:24px 24px;color:var(--ink);font-family:var(--body);font-size:15px;-webkit-font-smoothing:antialiased}
button,input,textarea,select{font:inherit;color:inherit}button{cursor:pointer}
::selection{background:var(--pink)}

/* latar Moci */
.bg{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden}
.bg svg{position:absolute;opacity:.5;animation:float 7s ease-in-out infinite}
.bg .m1{width:110px;top:8%;left:-26px;rotate:-14deg}.bg .m2{width:160px;top:34%;right:-46px;rotate:10deg;animation-delay:-2s}
.bg .m3{width:80px;top:62%;left:2%;animation-delay:-4s}.bg .m4{width:120px;bottom:4%;right:6%;rotate:-6deg;animation-delay:-1s}
.bg .doodle{position:absolute;font-family:var(--hand);color:var(--lilac2);opacity:.45;font-size:26px;animation:twinkle 4s ease-in-out infinite}
body.dark .bg svg{opacity:.18}
@keyframes float{0%,100%{translate:0 0}50%{translate:0 -12px}}
@keyframes twinkle{0%,100%{opacity:.2}50%{opacity:.6}}
@keyframes wiggle{0%,100%{rotate:-3deg}50%{rotate:3deg}}

.app{position:relative;z-index:1;max-width:1040px;margin:auto;padding:20px 18px 80px}

/* sampul */
.cover{position:fixed;inset:0;z-index:40;display:grid;place-items:center;padding:24px;background:var(--bg);background-image:radial-gradient(var(--dot) 1.5px,transparent 2px);background-size:24px 24px;text-align:center;overflow:auto}
.cover-book{position:relative;max-width:420px;width:100%;background:var(--paper);border:2.5px solid var(--line);border-radius:30px;padding:36px 28px 30px;box-shadow:7px 8px 0 var(--sh)}
.cover-book:before{content:"";position:absolute;top:-14px;left:50%;width:120px;height:30px;translate:-50% 0;rotate:-3deg;background:repeating-linear-gradient(45deg,#ffc4d8cc 0 8px,#ffd9e6cc 8px 16px);border-radius:4px}
.cover-moci{width:150px;animation:wiggle 3s ease-in-out infinite}
.cover h1{font:700 clamp(46px,13vw,64px)/.95 var(--round);margin:10px 0 4px;color:var(--ink);letter-spacing:-1px}
.cover h1 span{color:var(--pink2)}
.cover .hand{font:700 24px var(--hand);color:var(--lilac2);margin:0}
.cover p.sub{color:var(--muted);margin:14px 0 22px;line-height:1.5}
.big-btn{border:2.5px solid var(--ink);background:var(--pink);color:#4a3b52;font:600 17px var(--round);padding:12px 26px;border-radius:99px;box-shadow:3px 4px 0 var(--ink);transition:.15s}
.big-btn:hover{translate:-1px -1px;box-shadow:4px 5px 0 var(--ink)}.big-btn:active{translate:2px 3px;box-shadow:1px 1px 0 var(--ink)}
body.dark .big-btn{border-color:#f3eaf7;box-shadow:3px 4px 0 #f3eaf7;background:#ff9fbf}

/* atas */
.top{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:16px}
.brand{font:700 26px var(--round);letter-spacing:-.5px}.brand span{color:var(--pink2)}
.brand small{display:block;font:700 17px/1 var(--hand);color:var(--muted);letter-spacing:0}
.top-right{display:flex;align-items:center;gap:8px;font:700 17px var(--hand);color:var(--muted)}
.icon-btn{width:40px;height:40px;border-radius:50%;border:2px solid var(--line);background:var(--paper);font-size:18px;box-shadow:2px 3px 0 var(--sh)}

/* hero */
.hero{position:relative;display:grid;grid-template-columns:1fr auto;align-items:center;gap:18px;background:linear-gradient(135deg,var(--lilac),var(--pink) 70%,var(--butter));border:2.5px solid var(--line);border-radius:28px;padding:26px 26px 24px;box-shadow:5px 6px 0 var(--sh)}
.hero .hi{font:700 22px var(--hand);color:var(--lilac2);margin:0}
body:not(.dark) .hero .hi{color:#8d62b5}
.hero h1{font:600 clamp(26px,5vw,38px)/1.15 var(--round);margin:4px 0 10px;max-width:560px;letter-spacing:-.5px}
.hero h1 mark{background:linear-gradient(transparent 58%,#fff5 58%);color:inherit;padding:0 2px}
.hero p{margin:0;line-height:1.6;max-width:520px;opacity:.85}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:16px}
.chip{background:var(--paper);border:2px solid var(--line);border-radius:99px;padding:6px 12px;font-weight:700;font-size:13px}
.hero-moci{position:relative;width:190px;text-align:center}
.hero-moci svg{width:140px;animation:float 4s ease-in-out infinite}
.bubble{position:relative;background:var(--paper);border:2.5px solid var(--ink);border-radius:18px;padding:10px 12px 8px;font:700 18px/1.15 var(--hand);margin-bottom:12px;box-shadow:2px 3px 0 var(--ink)}
.bubble:after{content:"";position:absolute;bottom:-11px;left:50%;width:16px;height:16px;background:var(--paper);border-right:2.5px solid var(--ink);border-bottom:2.5px solid var(--ink);translate:-50% 0;rotate:45deg}
body.dark .bubble{border-color:#f3eaf7;box-shadow:2px 3px 0 #f3eaf7}body.dark .bubble:after{border-color:#f3eaf7}
.bubble button{display:block;margin:4px auto 0;border:0;background:none;font:700 15px var(--hand);color:var(--muted);text-decoration:underline wavy;text-underline-offset:3px}

/* tab */
.tabs{display:flex;gap:8px;overflow-x:auto;padding:20px 4px 14px;scrollbar-width:none}.tabs::-webkit-scrollbar{display:none}
.tabs button{flex:none;border:2px solid var(--line);background:var(--paper);padding:9px 15px;border-radius:99px;font:500 15px var(--round);box-shadow:2px 3px 0 var(--sh);transition:.15s}
.tabs button:hover{translate:0 -2px}
.tabs button.active{background:var(--ink);color:var(--paper);border-color:var(--ink);box-shadow:2px 3px 0 var(--pink2)}

.section{display:none}.section.active{display:block;animation:in .35s ease}
@keyframes in{from{opacity:0;translate:0 8px}}
.grid{display:grid;grid-template-columns:repeat(12,1fr);gap:18px}
.s5{grid-column:span 5}.s6{grid-column:span 6}.s7{grid-column:span 7}.s12{grid-column:span 12}

/* kartu ala stiker */
.card{position:relative;background:var(--paper);border:2.5px solid var(--line);border-radius:24px;padding:22px 20px 20px;box-shadow:5px 6px 0 var(--sh)}
.card.tape:before{content:"";position:absolute;top:-12px;left:28px;width:84px;height:24px;rotate:-4deg;border-radius:3px;background:repeating-linear-gradient(45deg,#ffc4d8bb 0 7px,#ffdde8bb 7px 14px)}
.card.tape.t2:before{left:auto;right:30px;rotate:5deg;background:repeating-linear-gradient(90deg,#cbb6f5bb 0 7px,#e3d7ffbb 7px 14px)}
.card.tape.t3:before{background:repeating-linear-gradient(45deg,#b8e6cfbb 0 7px,#d9f4e6bb 7px 14px);rotate:3deg}
.card.tape.t4:before{left:50%;translate:-50% 0;background:repeating-linear-gradient(90deg,#ffe49abb 0 7px,#fff1c7bb 7px 14px)}
h2,h3{font-family:var(--round);font-weight:600;margin:0 0 6px;letter-spacing:-.3px}
h2{font-size:22px}h3{font-size:18px}
.hand-note{font:700 18px/1.25 var(--hand);color:var(--muted);margin:0 0 12px}
.muted{color:var(--muted);font-size:13.5px}

.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:12px 0 16px}
.stat{border-radius:18px;padding:14px 12px;text-align:center;border:2px solid #0000}
.stat:nth-child(1){background:var(--pink)}.stat:nth-child(2){background:var(--lilac)}.stat:nth-child(3){background:var(--mint)}
.stat .e{font-size:22px}.stat b{display:block;font:700 30px/1.1 var(--round)}.stat span{font-size:12.5px;font-weight:700;opacity:.75}

.progress{height:14px;background:var(--bg);border:2px solid var(--line);border-radius:99px;overflow:hidden;margin:8px 0}
.progress i{display:block;height:100%;width:0;border-radius:99px;transition:width .5s;background:repeating-linear-gradient(-45deg,var(--pink2) 0 8px,#ffb6cf 8px 16px)}

.btn{border:2px solid var(--ink);background:var(--ink);color:var(--paper);border-radius:14px;padding:9px 15px;font:500 14.5px var(--round);box-shadow:2px 3px 0 var(--pink2);transition:.12s;white-space:nowrap}
.btn:active{translate:1px 2px;box-shadow:1px 1px 0 var(--pink2)}
.btn.soft{background:var(--paper);color:var(--ink);border-color:var(--line);box-shadow:2px 3px 0 var(--sh)}
.btn.danger{background:var(--pink);color:var(--ink);border-color:var(--pink);box-shadow:none}
.btn.small{padding:6px 11px;font-size:13px;border-radius:11px}
.row{display:flex;gap:8px;margin:10px 0;align-items:center}.row .input{flex:1;min-width:0}
.input,textarea,select{width:100%;background:var(--bg);border:2px solid var(--line);border-radius:14px;padding:11px 13px;outline:none;transition:border .15s}
.input:focus,textarea:focus,select:focus{border-color:var(--accent)}
textarea{min-height:110px;resize:vertical;line-height:1.5}
::placeholder{color:var(--muted);opacity:.8}
.lined{font:700 20px/30px var(--hand);background-color:var(--paper);background-image:linear-gradient(transparent 29px,var(--line) 29px);background-size:100% 30px;background-attachment:local;padding:6px 14px;min-height:240px}
label.lbl{display:block;font:700 17px var(--hand);color:var(--muted);margin:10px 0 3px}

/* list + checkbox */
.list{display:grid;gap:8px}
.item{display:flex;align-items:center;gap:11px;background:var(--bg);border:2px solid transparent;padding:10px 12px;border-radius:16px;transition:.15s}
.item:hover{border-color:var(--line)}
.item .txt{flex:1;line-height:1.4;font-weight:600}
.item.done .txt{text-decoration:line-through wavy var(--pink2);color:var(--muted)}
.item .x{border:0;background:none;color:var(--muted);font-size:20px;line-height:1;opacity:.5;padding:0 4px}.item .x:hover{opacity:1;color:var(--pink2)}
button.item{width:100%;text-align:left}
input.ck{appearance:none;-webkit-appearance:none;flex:none;width:24px;height:24px;margin:0;border:2.5px solid var(--lilac2);border-radius:50%;background:var(--paper);display:grid;place-items:center;transition:.15s;cursor:pointer}
input.ck:checked{background:var(--pink2);border-color:var(--pink2);animation:popck .3s}
input.ck:checked:after{content:"♥";color:#fff;font-size:12px;line-height:1}
@keyframes popck{50%{transform:scale(1.25)}}
.empty{padding:22px;text-align:center;font:700 19px var(--hand);color:var(--muted)}

/* bulanan */
.monthgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:12px}
.month{border:2px solid var(--line);background:var(--paper);border-radius:18px;padding:12px;text-align:left;box-shadow:2px 3px 0 var(--sh);transition:.15s}
.month:hover{translate:0 -2px}
.month .e{font-size:22px}.month strong{display:block;font:600 15px var(--round);margin-top:2px}.month small{font-size:12px;color:var(--muted);font-weight:600}
.month.selected{background:var(--pink);border-color:var(--pink2)}
.theme-box{background:var(--lilac);border-radius:20px;padding:16px;margin-bottom:14px}
.theme-box .e{font-size:34px}
.tag{display:inline-block;font:700 16px var(--hand);background:var(--paper);border-radius:99px;padding:2px 10px}

/* bertumbuh */
.area{padding:14px 0;border-bottom:2px dashed var(--line)}.area:last-child{border:0}
.area h3{display:flex;align-items:center;gap:8px}
.area h3 .e{width:34px;height:34px;border-radius:12px;display:grid;place-items:center;font-size:18px;background:var(--butter)}
.area:nth-child(2n) h3 .e{background:var(--mint)}.area:nth-child(3n) h3 .e{background:var(--sky)}

/* kenangan */
.memories{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
.memory{background:#fff;padding:9px 9px 12px;border-radius:6px;box-shadow:0 3px 10px #4a3b5222;color:#4a3b52;rotate:-1.5deg;transition:.2s}
.memory:nth-child(2n){rotate:1.8deg}.memory:hover{rotate:0deg;scale:1.02}
.memory img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:3px;display:block;margin-bottom:8px}
.memory .noimg{aspect-ratio:1.4;display:grid;place-items:center;background:#fdeef4;border-radius:3px;font-size:30px;margin-bottom:8px}
.memory h4{margin:0;font:700 20px/1.1 var(--hand)}.memory small{color:#9a8aa2;font-weight:700;font-size:11.5px}
.memory p{margin:4px 0 0;font-size:13px;white-space:pre-wrap}
.memory .x{float:right;border:0;background:none;color:#c9a9bd;font-size:18px}
.file-drop{display:block;border:2.5px dashed var(--line);border-radius:16px;padding:14px;text-align:center;font:700 18px var(--hand);color:var(--muted);cursor:pointer;margin:10px 0}
.file-drop input{display:none}

/* kalender */
.cal-head{display:flex;justify-content:space-between;align-items:center;gap:8px}
.cal-head h2{margin:0;text-transform:capitalize}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin:14px 0}
.cal-grid .wd{text-align:center;font:700 16px var(--hand);color:var(--muted)}
.cal-grid button{aspect-ratio:1;min-width:0;border:2px solid transparent;background:var(--bg);border-radius:14px;font:500 14px var(--round);position:relative}
.cal-grid button:hover{border-color:var(--line)}
.cal-grid button.today{border-color:var(--pink2)}
.cal-grid button.selected{background:var(--ink);color:var(--paper)}
.cal-grid button.marked:after{content:"♥";position:absolute;bottom:2px;left:50%;translate:-50% 0;font-size:9px;color:var(--pink2)}

/* toggle */
.settings{display:flex;align-items:center;gap:14px;flex-wrap:wrap}.settings>div{flex:1;min-width:220px}
.switch{position:relative;width:54px;height:30px;flex:none}.switch input{position:absolute;opacity:0;inset:0;margin:0;cursor:pointer;z-index:1}
.switch span{position:absolute;inset:0;background:var(--line);border-radius:99px;transition:.2s}
.switch span:before{content:"";position:absolute;width:22px;height:22px;left:4px;top:4px;background:#fff;border-radius:50%;transition:.2s;box-shadow:0 2px 4px #0002}
.switch input:checked+span{background:var(--pink2)}.switch input:checked+span:before{transform:translateX(24px)}
.switch input:focus-visible+span{outline:2px solid var(--accent);outline-offset:2px}

/* kejutan */
.overlay{position:fixed;inset:0;z-index:60;display:grid;place-items:center;padding:20px;background:#3b2b4566;backdrop-filter:blur(3px);animation:fade .25s}
.overlay[hidden]{display:none}#confetti{position:fixed;inset:0;pointer-events:none}
.s-card{position:relative;max-width:360px;width:100%;background:var(--paper);border:2.5px solid var(--ink);border-radius:28px;padding:20px 22px 18px;text-align:center;box-shadow:5px 6px 0 var(--ink);animation:pop .5s cubic-bezier(.2,1.5,.4,1)}
body.dark .s-card{border-color:#f3eaf7;box-shadow:5px 6px 0 #f3eaf7}
.s-moci{width:120px;margin-top:-80px;animation:bounce 1.4s ease-in-out infinite}
.s-card h2{font-size:26px;margin:4px 0}
.s-card ul{list-style:none;padding:0;margin:14px 0;display:grid;gap:7px}
.s-card li{background:var(--pink);border-radius:14px;padding:9px;font-weight:700}
.s-card li:nth-child(2){background:var(--lilac)}.s-card li:nth-child(3){background:var(--mint)}.s-card li:nth-child(4){background:var(--butter)}
.s-card .say{font:700 21px/1.2 var(--hand);margin:6px 0 16px}
.link{display:block;margin:12px auto 0;border:0;background:none;font:700 16px var(--hand);color:var(--muted);text-decoration:underline}
@keyframes pop{from{transform:scale(.5) rotate(-6deg);opacity:0}}
@keyframes bounce{50%{transform:translateY(-10px)}}
@keyframes fade{from{opacity:0}}

/* toast */
.toast{position:fixed;left:50%;bottom:24px;z-index:70;translate:-50% 0;background:var(--ink);color:var(--paper);font:600 15px var(--round);padding:11px 18px;border-radius:99px;box-shadow:3px 4px 0 var(--pink2);opacity:0;pointer-events:none;transition:.25s}
.toast.show{opacity:1;bottom:34px}

footer{text-align:center;font:700 18px var(--hand);color:var(--muted);padding:34px 0 0}

@media(max-width:760px){
  .s5,.s6,.s7{grid-column:span 12}
  .hero{grid-template-columns:1fr;padding:22px 20px}
  .hero-moci{position:absolute;right:-6px;top:-30px;width:96px}.hero-moci svg{width:92px}.hero-moci .bubble{display:none}
  .hero .hi{padding-right:70px}
  .monthgrid{grid-template-columns:repeat(2,1fr)}
  .top-right #today{display:none}
  .app{padding:16px 14px 70px}
}
@media(max-width:420px){.memories{grid-template-columns:1fr 1fr;gap:10px}.stats{gap:7px}.stat b{font-size:24px}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<!-- Moci: maskot orisinal -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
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

<div class="bg" aria-hidden="true">
  <svg class="m1" viewBox="0 0 120 110"><use href="#moci"/></svg>
  <svg class="m2" viewBox="0 0 120 110"><use href="#moci"/></svg>
  <svg class="m3" viewBox="0 0 120 110"><use href="#moci"/></svg>
  <svg class="m4" viewBox="0 0 120 110"><use href="#moci"/></svg>
  <span class="doodle" style="top:4%;left:34%">♡</span><span class="doodle" style="top:20%;left:90%;animation-delay:-1s">☆</span><span class="doodle" style="top:50%;left:12%;animation-delay:-2s">✿</span><span class="doodle" style="top:76%;left:70%;animation-delay:-.5s">♡</span><span class="doodle" style="top:92%;left:24%;animation-delay:-3s">☆</span>
</div>

<div id="cover" class="cover">
  <div class="cover-book">
    <svg class="cover-moci" viewBox="0 0 120 110" aria-hidden="true"><use href="#moci"/></svg>
    <h1>Becoming<br><span>Her</span></h1>
    <p class="hand">buku kecilku · 2027</p>
    <p class="sub">Isinya mimpi, catatan, sama progres kecil-kecilan.<br>Khusus buat aku.</p>
    <button class="big-btn" onclick="enterApp()">buka bukunya →</button>
  </div>
</div>

<div class="app">
<header class="top">
  <div class="brand">Becoming <span>Her</span><small>buku kecilku 2027</small></div>
  <div class="top-right"><span id="today"></span><button class="icon-btn" onclick="toggleTheme()" id="themeBtn" aria-label="Ganti mode terang/gelap">🌙</button></div>
</header>

<div class="hero">
  <div>
    <p class="hi" id="greet">hai kamu 👋</p>
    <h1>Pelan-pelan jadi <mark>versi diriku</mark> yang aku mau.</h1>
    <p>Nggak usah buru-buru. Di sini tempat nyimpen mimpi, cerita, dan semua progres, sekecil apa pun.</p>
    <div class="chips"><span class="chip">🐢 ritme sendiri</span><span class="chip">🍓 hal kecil juga dihitung</span><span class="chip">😴 rebahan itu boleh</span></div>
  </div>
  <div class="hero-moci">
    <div class="bubble"><span id="quote">pelan-pelan aja, yang penting jalan.</span><button onclick="newQuote()">kasih lagi dong</button></div>
    <svg viewBox="0 0 120 110" aria-hidden="true" onclick="newQuote()"><use href="#moci"/></svg>
  </div>
</div>

<nav class="tabs">
<button class="active" data-tab="home">🏠 Beranda</button><button data-tab="bucket">🌈 Mimpiku</button><button data-tab="monthly">🗓️ Bulanan</button><button data-tab="journal">📝 Jurnal</button><button data-tab="growth">🌱 Bertumbuh</button><button data-tab="memories">📸 Kenangan</button><button data-tab="calendar">📅 Kalender</button>
</nav>

<section class="section active" id="home">
<div class="grid">
  <div class="card tape s7"><h2>Progres sejauh ini</h2>
    <div class="stats"><div class="stat"><div class="e">🌟</div><b id="doneCount">0</b><span>mimpi kesampaian</span></div><div class="stat"><div class="e">✅</div><b id="goalCount">0</b><span>target beres</span></div><div class="stat"><div class="e">📸</div><b id="memoryCount">0</b><span>kenangan</span></div></div>
    <div class="progress"><i id="overallBar"></i></div><p class="muted" id="overallText"></p>
  </div>
  <div class="card tape t2 s5"><h2>Bulan ini</h2><div id="currentMonthBox"></div><button class="btn soft small" onclick="go('monthly')">lihat targetnya →</button></div>
  <div class="card tape t3 s6"><h2>Mimpi-mimpiku</h2><p class="hand-note">yang paling atas dulu</p><div id="homeBucket"></div><button class="btn soft small" onclick="go('bucket')" style="margin-top:12px">lihat semua →</button></div>
  <div class="card tape t4 s6"><h2>Habis ini mau ngapain?</h2><p class="hand-note">satu langkah kecil aja cukup</p><div class="row"><input class="input" id="nextThing" placeholder="misal: beli buku sketsa baru"><button class="btn" onclick="saveNext()">Simpan</button></div><p class="muted" id="nextSaved"></p></div>
  <div class="card s12 settings"><div><h3>🎁 Kejutan pas buka web</h3><p class="muted" style="margin:0">Kalau ada progres sejak terakhir kamu mampir, Moci bakal nyambut kamu. Nggak suka? Matiin aja.</p></div><button class="btn soft small" onclick="demoSurprise()">intip dulu</button><label class="switch" title="Nyalain/matiin kejutan"><input type="checkbox" id="surpriseToggle" onchange="setSurprise(this.checked)" aria-label="Kejutan pas buka web"><span></span></label></div>
</div>
</section>

<section class="section" id="bucket"><div class="grid"><div class="card tape s12">
  <h2>Hal-hal yang pengen aku alamin 🌈</h2><p class="hand-note">tulis aja dulu, nggak ada deadline-nya kok</p>
  <div class="row"><input id="bucketInput" class="input" placeholder="mimpi gede atau receh, dua-duanya boleh"><button class="btn" onclick="addBucket()">Tambah</button></div>
  <div id="bucketList"></div>
</div></div></section>

<section class="section" id="monthly"><div class="grid">
  <div class="card tape t2 s12"><h2>Tema tiap bulan di 2027</h2><p class="hand-note" style="margin:0">pilih bulannya, terus centang yang udah</p><div class="monthgrid" id="monthGrid"></div></div>
  <div class="card s12" id="monthDetails"></div>
</div></section>

<section class="section" id="journal"><div class="grid">
  <div class="card tape s6"><h2>Refleksi bulanan 📝</h2><p class="hand-note">nggak harus diisi semua</p><select id="journalMonth" aria-label="Pilih bulan"></select><div id="journalFields"></div><div class="row"><button class="btn" onclick="saveJournal()">Simpan</button><button class="btn soft" onclick="clearJournal()">Kosongin</button></div></div>
  <div class="card tape t3 s6"><h2>Corat-coret bebas</h2><p class="hand-note">mau curhat, nulis ide, atau kalimat setengah jadi, bebas</p><textarea id="freewrite" class="lined" placeholder="dear diary, hari ini..."></textarea><div class="row"><button class="btn" onclick="saveFreewrite()">Simpan</button></div></div>
</div></section>

<section class="section" id="growth"><div class="grid">
  <div class="card tape t4 s12"><h2>6 hal yang lagi aku rawat 🌱</h2><p class="hand-note">isi satu langkah kecil aja per bagian</p><div id="growthAreas"></div></div>
  <div class="card tape t2 s12"><h2>Kebiasaan harian</h2><p class="hand-note">lupa centang? gapapa, besok masih ada</p><div class="row"><input id="habitInput" class="input" placeholder="misal: baca 10 halaman"><button class="btn" onclick="addHabit()">Tambah</button></div><div id="habitList"></div></div>
</div></section>

<section class="section" id="memories"><div class="grid">
  <div class="card tape s5"><h2>Simpan kenangan 📸</h2><p class="hand-note">biar nanti bisa senyum-senyum sendiri</p>
    <input id="memTitle" class="input" placeholder="judulnya apa?">
    <textarea id="memText" placeholder="ceritain dikit dong..." style="margin-top:8px;min-height:90px"></textarea>
    <label class="file-drop"><input type="file" accept="image/*" id="memPhoto" onchange="fileName(this)"><span id="fileLbl">+ tambahin foto (boleh skip)</span></label>
    <button class="btn" id="memBtn" onclick="addMemory()">Simpan kenangan</button>
  </div>
  <div class="card tape t2 s7"><h2>Rak kenangan</h2><div id="memoryList" class="memories" style="margin-top:14px"></div></div>
</div></section>

<section class="section" id="calendar"><div class="grid">
  <div class="card tape s6"><div class="cal-head"><button class="btn soft small" onclick="changeCal(-1)" aria-label="Bulan sebelumnya">←</button><h2 id="calTitle"></h2><button class="btn soft small" onclick="changeCal(1)" aria-label="Bulan berikutnya">→</button></div><div class="cal-grid" id="calendarGrid"></div><button class="btn soft small" onclick="calToday()">balik ke hari ini</button></div>
  <div class="card tape t3 s6"><h2>Catatan harian</h2><p class="hand-note" id="calSelected">pilih tanggal dulu</p><textarea id="calNote" placeholder="rencana, kejadian lucu, apa aja..."></textarea><div class="row"><button class="btn" onclick="saveCalNote()">Simpan</button><button class="btn danger" onclick="delCalNote()">Hapus</button></div><h3 style="margin-top:18px">Bulan ini ada catatan</h3><div id="calMonthNotes" class="list" style="margin-top:8px"></div></div>
</div></section>

<footer>dibuat buat kamu 💜<br><span style="font-size:15px">semua isinya cuma kesimpen di browser HP/laptop ini</span></footer>
</div>

<div id="surprise" class="overlay" hidden>
  <canvas id="confetti"></canvas>
  <div class="s-card" role="dialog" aria-modal="true" aria-labelledby="sTitle">
    <svg class="s-moci" viewBox="0 0 120 110" aria-hidden="true"><use href="#moci"/></svg>
    <h2 id="sTitle">yeay, ada progres! 🎉</h2>
    <p class="muted" id="sIntro" style="margin:0">sejak terakhir kamu ke sini:</p>
    <ul id="sList"></ul>
    <p class="say" id="sCheer"></p>
    <button class="big-btn" id="sClose" onclick="closeSurprise()">makasih Moci!</button>
    <button class="link" onclick="disableSurprise()">jangan munculin lagi</button>
  </div>
</div>
<div class="toast" id="toast" role="status"></div>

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
// versi lama, biar yang udah tersimpan ikut ganti
const oldDreams=[["Study for a master's degree abroad","Kuliah S2 di luar negeri"],["Visit Paris and see the Eiffel Tower","Mengunjungi Paris dan melihat Menara Eiffel"],["Speak French confidently","Lancar berbahasa Prancis"],["Publish my own novel","Menerbitkan novelku sendiri"],["Have a cozy personal reading nook","Punya pojok baca yang nyaman"],["Earn money from my own skills or creations","Menghasilkan uang dari keterampilan atau karyaku"],["Paint a landscape I truly love","Melukis pemandangan yang benar-benar kusukai"],["Go on a solo trip","Bepergian sendirian"],["Watch a sunset by the sea","Menonton matahari terbenam di tepi laut"],["Visit an art museum","Mengunjungi museum seni"],["Build confidence speaking in public","Percaya diri berbicara di depan umum"],["Grow my own book collection","Menambah koleksi bukuku"],["Create a yearly memory album","Membuat album kenangan tahunan"],["See a sky full of stars","Melihat langit penuh bintang"],["Build a stable life that still feels beautiful","Membangun hidup yang stabil tapi tetap indah"],["Visit places with breathtaking nature","Mengunjungi tempat dengan alam yang memukau"],["Make my own creative portfolio","Membuat portofolio kreatifku sendiri"],["Learn a new skill that supports my career","Mempelajari keterampilan baru untuk karierku"]];
const areas=[["📖","Otak","Baca, belajar bahasa, sejarah, sastra, psikologi."],["🎨","Kreativitas","Nulis, lukis, foto, prakarya, proyek iseng."],["💼","Karier & duit","Skill kerja, CV, portofolio, nabung."],["🪞","Diri sendiri","Kenal diri, pede, batasan, cara ngomong."],["🛁","Self-care","Tidur cukup, gerak, skincare, kamar yang adem."],["🌍","Pengalaman","Solo date, jalan-jalan, temen, tempat baru."]];
const quotes=["pelan-pelan aja, yang penting jalan.","hari ini segini juga udah cukup kok.","kamu udah sejauh ini lho!","istirahat juga termasuk progres.","nggak harus sempurna, yang penting nyoba.","minum air dulu yuk 💧","hal kecil hari ini, cerita seru nanti.","boleh capek, jangan nyerah ya.","kamu lagi bangun hidup, bukan lomba lari.","jangan lupa senyum, Moci liat nih 👀"];
const fields=["Bulan ini aku ngapain aja?","Hal baru yang aku pelajari","Momen paling seru","Sesuatu yang aku bikin","Yang bikin aku bangga","Yang bikin capek / susah","Yang pengen aku perbaiki","Bulan depan pengen nyobain..."];
const labels={dreams:"mimpi kesampaian",goals:"target bulanan beres",habits:"kali centang kebiasaan",journals:"refleksi bulanan ditulis",memories:"kenangan baru"};
const cheers=["ih keren banget sih kamu 🥹","Moci bangga, beneran deh!","lihat tuh, kamu jalan terus ✨","dikit-dikit lama-lama jadi bukit~","lanjut lagi yuk, aku temenin!"];

let data={};try{data=JSON.parse(localStorage.getItem(KEY)||"{}")}catch(e){data={}}
let calDate=new Date(new Date().getFullYear(),new Date().getMonth(),1),selectedCalDay=null,selectedMonth=0;
const $=id=>document.getElementById(id);
const pad=n=>String(n).padStart(2,"0");
function localDate(d=new Date()){return `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`}
function journeyMonth(){let d=new Date();return d.getFullYear()<2027?0:d.getMonth()}
function prettyDate(key){let [y,m,d]=key.split("-").map(Number);return new Date(y,m-1,d).toLocaleDateString("id-ID",{weekday:"long",day:"numeric",month:"long"})}
function esc(s){return String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
let tt;function toast(msg){let t=$("toast");t.textContent=msg;t.classList.add("show");clearTimeout(tt);tt=setTimeout(()=>t.classList.remove("show"),2000)}

function persist(){try{localStorage.setItem(KEY,JSON.stringify(data));return true}catch(e){toast("Yah, memori penuh 😢 hapus beberapa foto dulu ya");return false}}
function save(){persist();renderAll()}

function init(){
  applyTheme();
  if(!data.bucket)data.bucket=defaultDreams.map(x=>({text:x,done:false}));
  data.bucket.forEach(b=>{let k=oldDreams.findIndex(p=>p.includes(b.text));if(k>-1)b.text=defaultDreams[k]});
  for(const [k,v] of [["months",{}],["memories",[]],["habits",[]],["journals",{}],["growth",{}],["calendar",{}],["freewrite",""]])if(data[k]===undefined)data[k]=v;
  let h=new Date().getHours();$("greet").textContent=h<11?"pagi, kamu ☀️":h<15?"siang, kamu 🌤️":h<18?"sore, kamu 🌇":"malam, kamu 🌙";
  $("today").textContent=new Date().toLocaleDateString("id-ID",{weekday:"long",day:"numeric",month:"long"});
  document.querySelectorAll(".tabs button").forEach(b=>b.onclick=()=>go(b.dataset.tab));
  [["bucketInput",addBucket],["habitInput",addHabit],["nextThing",saveNext]].forEach(([id,fn])=>$(id).addEventListener("keydown",e=>{if(e.key==="Enter")fn()}));
  newQuote();setupMonths();setupJournal();renderGrowth();
  $("nextThing").value=data.next||"";$("freewrite").value=data.freewrite;
  $("surpriseToggle").checked=data.surprise!==false;
  selectedCalDay=localDate();renderCalendar();
  renderAll();persist();
  if(entered)checkSurprise();
}

let entered=false;try{entered=localStorage.getItem("becomingher_entered")==="1"}catch(e){}
if(entered)$("cover").style.display="none";
function enterApp(){$("cover").style.display="none";try{localStorage.setItem("becomingher_entered","1")}catch(e){}checkSurprise()}
function applyTheme(){document.body.classList.toggle("dark",!!data.dark);$("themeBtn").textContent=data.dark?"☀️":"🌙"}
function toggleTheme(){data.dark=!data.dark;applyTheme();persist()}
function go(tab){document.querySelectorAll(".tabs button").forEach(b=>b.classList.toggle("active",b.dataset.tab===tab));document.querySelectorAll(".section").forEach(s=>s.classList.toggle("active",s.id===tab));window.scrollTo({top:0,behavior:"smooth"})}
let lastQ=-1;function newQuote(){let i;do{i=Math.floor(Math.random()*quotes.length)}while(i===lastQ);lastQ=i;$("quote").textContent=quotes[i]}

/* mimpi */
function addBucket(){let v=$("bucketInput").value.trim();if(!v)return;data.bucket.push({text:v,done:false});$("bucketInput").value="";save();toast("Mimpi baru masuk 🌈")}
function bucketHtml(limit){let arr=data.bucket||[];if(!arr.length)return '<div class="empty">masih kosong nih, tulis satu yuk</div>';return '<div class="list">'+arr.slice(0,limit||arr.length).map((x,i)=>`<div class="item ${x.done?'done':''}"><input type="checkbox" class="ck" ${x.done?'checked':''} onchange="toggleBucket(${i},this.checked)" aria-label="Tandai kesampaian"><span class="txt">${esc(x.text)}</span>${limit?'':`<button class="x" title="Hapus" aria-label="Hapus" onclick="delBucket(${i})">×</button>`}</div>`).join("")+'</div>'}
function toggleBucket(i,v){data.bucket[i].done=v;save();if(v)toast("Aaa kesampaian! 🎉")}
function delBucket(i){data.bucket.splice(i,1);save()}

/* bulanan */
function setupMonths(){$("monthGrid").innerHTML=months.map((m,i)=>`<button class="month" id="m${i}" onclick="selectMonth(${i})"><span class="e">${m[1]}</span><strong>${m[0]}</strong><small>${m[2]}</small></button>`).join("");selectMonth(journeyMonth())}
function selectMonth(i){selectedMonth=i;document.querySelectorAll(".month").forEach(x=>x.classList.remove("selected"));$("m"+i)?.classList.add("selected");let m=months[i],st=data.months[i]||[],n=st.filter(Boolean).length;$("monthDetails").innerHTML=`<div class="theme-box"><span class="e">${m[1]}</span><h2>${m[0]}: ${m[2]}</h2><p style="margin:0 0 8px">${m[3]}</p><span class="tag">${n} dari ${m[4].length} beres</span><div class="progress"><i style="width:${n/m[4].length*100}%"></i></div></div><div class="list">${m[4].map((t,j)=>`<div class="item ${st[j]?'done':''}"><input type="checkbox" class="ck" ${st[j]?'checked':''} onchange="toggleMonth(${i},${j},this.checked)"><span class="txt">${esc(t)}</span></div>`).join("")}</div>`}
function toggleMonth(m,j,v){if(!data.months[m])data.months[m]=[];data.months[m][j]=v;save();selectMonth(m)}
function renderHomeMonth(){let m=journeyMonth(),st=data.months[m]||[],info=months[m],n=st.filter(Boolean).length,early=new Date().getFullYear()<2027;$("currentMonthBox").innerHTML=`<p class="hand-note" style="margin:0">${early?"mulai Januari nanti, siap-siap dulu~":info[0]}</p><h3>${info[1]} ${info[2]}</h3><p class="muted" style="margin:2px 0 6px">${info[3]}</p><div class="progress"><i style="width:${n/info[4].length*100}%"></i></div><p class="muted" style="margin:0 0 12px">${n} dari ${info[4].length} beres</p>`}

/* jurnal */
function setupJournal(){let s=$("journalMonth");s.innerHTML=months.map((m,i)=>`<option value="${i}">${m[1]} ${m[0]} 2027</option>`).join("");s.value=journeyMonth();s.onchange=renderJournalFields;renderJournalFields()}
function renderJournalFields(){let m=$("journalMonth").value,saved=data.journals[m]||{};$("journalFields").innerHTML=fields.map((f,i)=>`<label class="lbl" for="jf${i}">${f}</label><textarea id="jf${i}" style="min-height:62px">${esc(saved[i]||"")}</textarea>`).join("")}
function saveJournal(){let m=$("journalMonth").value;data.journals[m]=fields.map((_,i)=>$("jf"+i).value);save();toast("Refleksinya udah kesimpen 💜")}
function clearJournal(){fields.forEach((_,i)=>$("jf"+i).value="")}
function saveFreewrite(){data.freewrite=$("freewrite").value;if(persist())toast("Kesimpen, rahasia aman 🤫")}

/* bertumbuh */
function renderGrowth(){$("growthAreas").innerHTML=areas.map((a,i)=>`<div class="area"><h3><span class="e">${a[0]}</span>${a[1]}</h3><p class="muted" style="margin:0">${a[2]}</p><div class="row"><input class="input" id="g${i}" placeholder="lagi ngapain buat ini?" value="${esc(data.growth[i]||"")}"><button class="btn soft" onclick="saveGrowth(${i})">Simpan</button></div></div>`).join("")}
function saveGrowth(i){data.growth[i]=$("g"+i).value;if(persist())toast("Oke, dicatat 🌱")}
function addHabit(){let t=$("habitInput").value.trim();if(!t)return;data.habits.push({text:t,checks:{}});$("habitInput").value="";save()}
function streak(h){let n=0,d=new Date();if(!h.checks[localDate(d)])d.setDate(d.getDate()-1);while(h.checks[localDate(d)]){n++;d.setDate(d.getDate()-1)}return n}
function renderHabits(){let today=localDate();$("habitList").innerHTML=data.habits.length?'<div class="list">'+data.habits.map((h,i)=>{let s=streak(h);return `<div class="item ${h.checks[today]?'done':''}"><input type="checkbox" class="ck" ${h.checks[today]?'checked':''} onchange="habitCheck(${i},this.checked)" aria-label="Centang hari ini"><span class="txt">${esc(h.text)}</span>${s>1?`<span class="tag" style="background:var(--butter)">🔥 ${s} hari</span>`:''}<button class="x" title="Hapus" aria-label="Hapus" onclick="delHabit(${i})">×</button></div>`}).join("")+'</div>':'<div class="empty">belum ada kebiasaan, mulai satu aja dulu</div>'}
function habitCheck(i,v){data.habits[i].checks[localDate()]=v;save()}
function delHabit(i){data.habits.splice(i,1);save()}

/* kenangan */
function fileName(inp){$("fileLbl").textContent=inp.files[0]?"📎 "+inp.files[0].name:"+ tambahin foto (boleh skip)"}
function compressImage(file){return new Promise((res,rej)=>{let img=new Image(),url=URL.createObjectURL(file);img.onload=()=>{let s=Math.min(1,900/Math.max(img.width,img.height)),c=document.createElement("canvas");c.width=Math.round(img.width*s);c.height=Math.round(img.height*s);c.getContext("2d").drawImage(img,0,0,c.width,c.height);URL.revokeObjectURL(url);res(c.toDataURL("image/jpeg",.72))};img.onerror=()=>{URL.revokeObjectURL(url);rej()};img.src=url})}
async function addMemory(){let t=$("memTitle").value.trim(),p=$("memText").value.trim(),file=$("memPhoto").files[0];if(!t&&!p&&!file){toast("Isi dulu dikit ya 😄");return}let photo="";if(file){$("memBtn").textContent="bentar ya...";try{photo=await compressImage(file)}catch(e){toast("Fotonya nggak kebaca, coba yang lain")}$("memBtn").textContent="Simpan kenangan"}data.memories.unshift({title:t||"momen kecil",text:p,date:new Date().toLocaleDateString("id-ID",{day:"numeric",month:"short",year:"numeric"}),photo});if(!persist()){data.memories.shift();return}$("memTitle").value="";$("memText").value="";$("memPhoto").value="";fileName($("memPhoto"));renderAll();toast("Kenangan disimpan 📸")}
function delMemory(i){if(!confirm("Yakin mau hapus kenangan ini?"))return;data.memories.splice(i,1);save()}
const noImg=["🌸","🍰","🌙","🎀","☁️","🍓"];
function renderMemories(){$("memoryList").innerHTML=data.memories.length?data.memories.map((m,i)=>`<div class="memory">${m.photo?`<img src="${m.photo}" alt="">`:`<div class="noimg">${noImg[i%noImg.length]}</div>`}<button class="x" title="Hapus" aria-label="Hapus" onclick="delMemory(${i})">×</button><h4>${esc(m.title)}</h4><small>${esc(m.date)}</small>${m.text?`<p>${esc(m.text)}</p>`:""}</div>`).join(""):'<div class="empty" style="grid-column:1/-1">raknya masih kosong 📷</div>'}

function saveNext(){data.next=$("nextThing").value.trim();save();if(data.next)toast("Sip, semangat! 💪")}

/* kalender */
function changeCal(n){calDate.setMonth(calDate.getMonth()+n);renderCalendar()}
function calToday(){let d=new Date();calDate=new Date(d.getFullYear(),d.getMonth(),1);selectCal(localDate())}
function renderCalendar(){let y=calDate.getFullYear(),m=calDate.getMonth(),first=new Date(y,m,1).getDay(),days=new Date(y,m+1,0).getDate(),today=localDate();$("calTitle").textContent=calDate.toLocaleDateString("id-ID",{month:"long",year:"numeric"});let html=["Min","Sen","Sel","Rab","Kam","Jum","Sab"].map(x=>`<div class="wd">${x}</div>`).join("");for(let k=0;k<first;k++)html+="<div></div>";for(let d=1;d<=days;d++){let key=`${y}-${pad(m+1)}-${pad(d)}`;html+=`<button class="${selectedCalDay===key?'selected':''} ${data.calendar[key]?'marked':''} ${today===key?'today':''}" onclick="selectCal('${key}')" aria-label="${prettyDate(key)}">${d}</button>`}$("calendarGrid").innerHTML=html;if(selectedCalDay){$("calNote").value=data.calendar[selectedCalDay]||"";$("calSelected").textContent=(selectedCalDay===today?"hari ini, ":"")+prettyDate(selectedCalDay)}let prefix=`${y}-${pad(m+1)}-`,notes=Object.entries(data.calendar).filter(([k,v])=>k.startsWith(prefix)&&v).sort();$("calMonthNotes").innerHTML=notes.length?notes.map(([k,v])=>`<button class="item" onclick="selectCal('${k}')"><span class="tag" style="background:var(--pink)">${Number(k.slice(8))}</span><span class="txt">${esc(v)}</span></button>`).join(""):'<div class="empty">belum ada catatan</div>'}
function selectCal(key){selectedCalDay=key;renderCalendar()}
function saveCalNote(){if(!selectedCalDay){toast("Pilih tanggalnya dulu ya");return}let v=$("calNote").value.trim();if(v)data.calendar[selectedCalDay]=v;else delete data.calendar[selectedCalDay];if(persist()){renderCalendar();toast("Dicatat 📅")}}
function delCalNote(){if(!selectedCalDay||!data.calendar[selectedCalDay])return;delete data.calendar[selectedCalDay];persist();renderCalendar();toast("Catatannya dihapus")}

/* kejutan */
function snapshot(){return{dreams:data.bucket.filter(x=>x.done).length,goals:Object.values(data.months).flat().filter(Boolean).length,habits:data.habits.reduce((n,h)=>n+Object.values(h.checks).filter(Boolean).length,0),journals:Object.values(data.journals).filter(j=>Array.isArray(j)&&j.some(v=>v&&v.trim())).length,memories:data.memories.length}}
function checkSurprise(){let now=snapshot(),prev=data.lastSeen;data.lastSeen=now;persist();if(!prev||data.surprise===false)return;let gains=Object.keys(labels).map(k=>[k,(now[k]||0)-(prev[k]||0)]).filter(([,d])=>d>0);if(gains.length)setTimeout(()=>showSurprise(gains,false),450)}
function showSurprise(gains,demo){$("sTitle").textContent=demo?"kira-kira gini nanti 👀":"yeay, ada progres! 🎉";$("sIntro").textContent=demo?"(ini cuma contoh ya)":"sejak terakhir kamu ke sini:";$("sList").innerHTML=gains.map(([k,n])=>`<li>+${n} ${labels[k]}</li>`).join("");$("sCheer").textContent=cheers[Math.floor(Math.random()*cheers.length)];$("surprise").hidden=false;$("sClose").focus();confetti()}
function demoSurprise(){showSurprise([["dreams",1],["goals",3],["habits",5]],true)}
function closeSurprise(){$("surprise").hidden=true}
function setSurprise(on){data.surprise=on;$("surpriseToggle").checked=on;persist();toast(on?"Kejutan nyala 🎁":"Oke, kejutannya dimatiin")}
function disableSurprise(){setSurprise(false);closeSurprise()}
document.addEventListener("keydown",e=>{if(e.key==="Escape"&&!$("surprise").hidden)closeSurprise()});
$("surprise").addEventListener("click",e=>{if(e.target.id==="surprise")closeSurprise()});
function confetti(){if(matchMedia("(prefers-reduced-motion: reduce)").matches)return;let c=$("confetti"),x=c.getContext("2d");c.width=innerWidth;c.height=innerHeight;let cols=["#ff9fbf","#c6a9f2","#9be0bd","#ffd66e","#8fc8ff","#ffc4d8"],sh=["♥","★","●"],ps=Array.from({length:120},()=>({x:Math.random()*c.width,y:-20-Math.random()*c.height*.6,s:10+Math.random()*10,vx:-1+Math.random()*2,vy:2+Math.random()*2.5,a:Math.random()*6,va:-.08+Math.random()*.16,col:cols[Math.random()*cols.length|0],sh:sh[Math.random()*3|0]})),t0=performance.now();x.textAlign="center";(function f(t){x.clearRect(0,0,c.width,c.height);ps.forEach(p=>{p.x+=p.vx+Math.sin(p.y/40)*.6;p.y+=p.vy;p.a+=p.va;x.save();x.translate(p.x,p.y);x.rotate(p.a);x.fillStyle=p.col;x.font=p.s+"px sans-serif";x.fillText(p.sh,0,0);x.restore()});if(t-t0<4500)requestAnimationFrame(f);else x.clearRect(0,0,c.width,c.height)})(t0)}

function renderAll(){$("bucketList").innerHTML=bucketHtml();$("homeBucket").innerHTML=bucketHtml(4);let done=data.bucket.filter(x=>x.done).length,n=data.bucket.length;$("doneCount").textContent=done;$("overallBar").style.width=(n?done/n*100:0)+"%";$("overallText").textContent=done?`${done} dari ${n} mimpi udah kesampaian. Lanjut pelan-pelan ya!`:`Belum ada yang dicentang, santai aja. Mulai dari satu dulu.`;$("goalCount").textContent=Object.values(data.months).flat().filter(Boolean).length;$("memoryCount").textContent=data.memories.length;renderHomeMonth();renderHabits();renderMemories();$("nextSaved").textContent=data.next?"📌 habis ini: "+data.next:""}

init();
</script>
</body>
</html>
