<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PBR OFFICIAL TEAM</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Inter:wght@400;500;600&display=swap">
<style>
:root{--bg1:#04122e;--bg2:#0a3a7a;--ice:#bfe6ff;--ice2:#7cc4ff;--card:rgba(255,255,255,.09);--line:rgba(190,230,255,.35);--tx:#eaf6ff;--ok:#6fe3b0;--bad:#ff8a9a;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root{--bg1:#030b1f}}
*{box-sizing:border-box;margin:0}
html,body{min-height:100%}
body{font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;color:var(--tx);background:linear-gradient(160deg,var(--bg1),var(--bg2));background-attachment:fixed;overflow-x:hidden}
#snow{position:fixed;inset:0;pointer-events:none;z-index:0}
.glow{position:fixed;width:60vmax;height:60vmax;border-radius:50%;background:radial-gradient(circle,rgba(124,196,255,.28),transparent 65%);top:-20vmax;left:-15vmax;animation:drift 14s ease-in-out infinite alternate;pointer-events:none}
@keyframes drift{to{transform:translate(25vmax,15vmax)}}
.screen{position:relative;z-index:1;min-height:100vh;display:none}
.screen.on{display:block}
h1,h2,h3{font-family:Georgia,"Palatino Linotype",serif;letter-spacing:.02em}
.ice-text{background:linear-gradient(90deg,#fff,var(--ice2),#fff,var(--ice2));background-size:200% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 4s linear infinite}
@keyframes shine{to{background-position:200% center}}
/* LOGIN */
#login{display:none;place-items:center;padding:20px}
#login.on{display:grid;min-height:100vh}
.lbox{width:min(400px,100%);padding:34px 26px;border-radius:26px;background:var(--card);border:1px solid var(--line);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);box-shadow:0 0 60px rgba(124,196,255,.25),inset 0 0 30px rgba(255,255,255,.08);text-align:center;position:relative;animation:rise 1s cubic-bezier(.2,.8,.2,1) both}
.lbox::before{content:"";position:absolute;inset:-2px;border-radius:28px;background:conic-gradient(from 0deg,transparent,var(--ice),transparent 40%);z-index:-1;animation:spin 6s linear infinite;opacity:.7}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes rise{from{opacity:0;transform:translateY(40px) scale(.95)}}
.flake{font-size:54px;animation:flo 3s ease-in-out infinite;display:inline-block;filter:drop-shadow(0 0 12px var(--ice2))}
@keyframes flo{50%{transform:translateY(-8px) rotate(30deg)}}
.lbox h1{font-size:26px;margin:6px 0 4px}
.lbox p{font-size:13px;opacity:.75;margin-bottom:20px}
input{width:100%;padding:14px 16px;margin-bottom:12px;border-radius:14px;border:1px solid var(--line);background:rgba(255,255,255,.1);color:#fff;font-size:16px;outline:none;transition:.25s}
input::placeholder{color:rgba(234,246,255,.55)}
input:focus{border-color:var(--ice);box-shadow:0 0 18px rgba(124,196,255,.55)}
button.btn{width:100%;padding:14px;border:0;border-radius:14px;font-size:16px;font-weight:700;color:#04122e;background:linear-gradient(90deg,#dff3ff,var(--ice2));cursor:pointer;transition:.25s;position:relative;overflow:hidden}
button.btn:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(124,196,255,.5)}
button.btn:active{transform:scale(.97)}
button.btn:focus-visible,.nav button:focus-visible,.tab:focus-visible{outline:3px solid #fff;outline-offset:2px}
.err{color:var(--bad);font-size:13px;min-height:18px;margin-top:8px}
.freeze #login .lbox{animation:thaw .9s ease-in forwards}
@keyframes thaw{to{opacity:0;transform:scale(1.15);filter:blur(14px)}}
/* APP */
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;display:flex;align-items:center;justify-content:space-between;padding:14px 18px;background:rgba(4,18,46,.72);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
header b{font-family:Georgia,serif;font-size:17px}
#burger{background:none;border:1px solid var(--line);color:#fff;font-size:22px;border-radius:10px;padding:4px 12px;cursor:pointer}
#side{position:fixed;top:0;right:0;bottom:0;width:min(270px,80vw);z-index:30;padding:calc(24px + env(safe-area-inset-top,0px)) 18px 18px;background:rgba(6,30,70,.92);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border-left:1px solid var(--line);transform:translateX(105%);transition:transform .45s cubic-bezier(.2,.8,.2,1)}
#side.open{transform:none}
#veil{position:fixed;inset:0;z-index:25;background:rgba(0,0,0,.45);opacity:0;pointer-events:none;transition:.3s}
#veil.on{opacity:1;pointer-events:auto}
.nav button{display:block;width:100%;text-align:left;padding:14px 16px;margin-bottom:8px;border-radius:12px;border:1px solid transparent;background:transparent;color:var(--tx);font-size:16px;cursor:pointer;transition:.25s}
.nav button:hover,.nav button.act{background:var(--card);border-color:var(--line);padding-left:24px}
main{max-width:760px;margin:0 auto;padding:26px 18px 60px}
.page{display:none}
.page.on{display:block;animation:rise .6s cubic-bezier(.2,.8,.2,1) both}
.hero{text-align:center;padding:40px 10px 20px}
.hero h2{font-size:clamp(26px,7vw,40px);line-height:1.2;margin:8px 0 16px}
.hero p{max-width:520px;margin:0 auto;line-height:1.7;opacity:.88}
.glass{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:22px;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);margin-top:20px}
.quick{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:12px;margin-top:26px}
.quick button{padding:18px 10px;border-radius:16px;border:1px solid var(--line);background:var(--card);color:#fff;font-size:16px;cursor:pointer;transition:.3s}
.quick button:hover{transform:translateY(-4px);box-shadow:0 10px 26px rgba(124,196,255,.35)}
label{display:block;font-size:14px;margin:6px 0}
.note{font-size:13px;opacity:.8;margin-top:14px;line-height:1.5}
.ok{color:var(--ok);font-size:14px;margin-top:12px}
.tabs{display:flex;gap:8px;margin:14px 0}
.tab{padding:9px 20px;border-radius:99px;border:1px solid var(--line);background:transparent;color:#fff;cursor:pointer;font-size:15px}
.tab.act{background:var(--ice2);color:#04122e;font-weight:700}
.item{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:16px;margin-bottom:12px;border-radius:16px;background:var(--card);border:1px solid var(--line);transition:.3s}
.item:hover{transform:translateX(5px);box-shadow:0 0 22px rgba(124,196,255,.3)}
.item a{padding:9px 16px;border-radius:12px;background:linear-gradient(90deg,#dff3ff,var(--ice2));color:#04122e;text-decoration:none;font-weight:700;white-space:nowrap}
.item small{display:block;opacity:.7;margin-top:3px}
.empty{opacity:.7;text-align:center;padding:20px}
.badge{font-size:12px;padding:3px 10px;border-radius:99px;margin-left:6px}
.badge.p{background:rgba(255,205,100,.25);color:#ffd98a}
.badge.a{background:rgba(111,227,176,.22);color:var(--ok)}
.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
.row .btn{width:auto;padding:9px 16px;font-size:14px}
.row .btn.red{background:linear-gradient(90deg,#ffd1d8,var(--bad))}
/* ===== UPGRADE: profesional + animasi ===== */
body{font-family:Inter,"Segoe UI",system-ui,sans-serif;background:radial-gradient(120% 90% at 50% -10%,#0d4fa8 0%,#06265c 45%,#020a1f 100%);background-attachment:fixed}
h1,h2,h3,header b,.item b,.tab,button.btn,.nav button,.quick button{font-family:Rajdhani,"Segoe UI",sans-serif;font-weight:700;letter-spacing:.06em}
.glow{display:none}
.aurora{position:fixed;inset:-30%;z-index:0;pointer-events:none;background:conic-gradient(from 0deg at 50% 50%,rgba(56,160,255,.0),rgba(56,160,255,.25),rgba(140,230,255,.0) 35%,rgba(90,120,255,.22) 60%,rgba(56,160,255,0));filter:blur(70px);animation:aur 22s linear infinite}
@keyframes aur{to{transform:rotate(360deg)}}
#snow{opacity:.9}
.crest{width:84px;height:84px;margin:0 auto 6px;position:relative;filter:drop-shadow(0 0 14px #5cc0ff)}
.crest::before,.crest::after{content:"";position:absolute;inset:-8px;border-radius:50%;border:1px solid rgba(160,220,255,.6);animation:ping 2.8s ease-out infinite}
.crest::after{animation-delay:1.4s}
@keyframes ping{from{transform:scale(.7);opacity:1}to{transform:scale(1.6);opacity:0}}
.crest svg{width:100%;height:100%;animation:cr 14s linear infinite}
@keyframes cr{to{transform:rotate(360deg)}}
.flake{display:none}
.lbox{border-radius:28px;background:linear-gradient(145deg,rgba(255,255,255,.16),rgba(255,255,255,.04));box-shadow:0 30px 80px rgba(0,10,40,.6),0 0 70px rgba(80,170,255,.3),inset 0 1px 0 rgba(255,255,255,.4);transition:transform .15s;will-change:transform}
.lbox h1{font-size:30px;letter-spacing:.12em}
.lbox::after,.glass::after,.item::after,.quick button::after{content:"";position:absolute;inset:0;border-radius:inherit;pointer-events:none;background:radial-gradient(240px circle at var(--mx,50%) var(--my,0%),rgba(255,255,255,.18),transparent 60%);opacity:0;transition:opacity .3s}
.lbox:hover::after,.glass:hover::after,.item:hover::after,.quick button:hover::after{opacity:1}
.glass,.item,.quick button{position:relative;transition:transform .15s,box-shadow .3s,border-color .3s;will-change:transform;background:linear-gradient(145deg,rgba(255,255,255,.12),rgba(255,255,255,.04));border:1px solid rgba(170,220,255,.28);box-shadow:0 10px 30px rgba(0,10,40,.35),inset 0 1px 0 rgba(255,255,255,.25)}
.item:hover{transform:none;border-color:rgba(190,235,255,.7)}
button.btn,.item a{background:linear-gradient(120deg,#e8f7ff,#7cc4ff 55%,#3b8ff0);box-shadow:0 6px 20px rgba(60,150,255,.45);position:relative;overflow:hidden}
button.btn::before,.item a::before{content:"";position:absolute;top:0;left:-80%;width:50%;height:100%;background:linear-gradient(100deg,transparent,rgba(255,255,255,.85),transparent);transform:skewX(-20deg);transition:left .6s}
button.btn:hover::before,.item a:hover::before{left:130%}
.item a{display:inline-block}
header{background:linear-gradient(90deg,rgba(3,14,38,.85),rgba(8,40,92,.8));border-bottom:0;box-shadow:0 8px 30px rgba(0,10,40,.5)}
header::after{content:"";position:absolute;left:0;right:0;bottom:0;height:2px;background:linear-gradient(90deg,transparent,#7cc4ff,#fff,#7cc4ff,transparent);background-size:200% 100%;animation:shine 3s linear infinite}
header b{font-size:21px;letter-spacing:.16em}
.ice-text{background:linear-gradient(100deg,#9fd8ff 0%,#fff 25%,#6ab7ff 50%,#fff 75%,#9fd8ff 100%);background-size:250% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 3.5s linear infinite;filter:drop-shadow(0 0 12px rgba(100,190,255,.5))}
.hero{position:relative;padding:56px 10px 24px}
.hero h2{font-size:clamp(30px,8vw,52px);line-height:1.1;letter-spacing:.08em;animation:zoomIn 1s cubic-bezier(.2,.8,.2,1) both}
@keyframes zoomIn{from{opacity:0;letter-spacing:.4em;filter:blur(12px)}}
.hero p{animation:rise 1s .4s cubic-bezier(.2,.8,.2,1) both;color:#d4ebff}
.speed{position:absolute;left:0;right:0;top:0;height:100%;overflow:hidden;pointer-events:none;z-index:-1}
.speed i{position:absolute;height:2px;width:40%;left:-45%;background:linear-gradient(90deg,transparent,#9fd8ff,transparent);animation:zoom 2.6s ease-in infinite}
.speed i:nth-child(1){top:22%}.speed i:nth-child(2){top:48%;animation-delay:.9s}.speed i:nth-child(3){top:74%;animation-delay:1.7s}
@keyframes zoom{to{left:110%}}
.quick button{padding:22px 10px;font-size:18px}
.quick button:hover{box-shadow:0 14px 34px rgba(80,170,255,.5);border-color:#bfe6ff}
.quick button{animation:rise .7s both}.quick button:nth-child(2){animation-delay:.1s}.quick button:nth-child(3){animation-delay:.2s}.quick button:nth-child(4){animation-delay:.3s}
.item{animation:slideIn .6s both}.item:nth-child(2){animation-delay:.08s}.item:nth-child(3){animation-delay:.16s}.item:nth-child(4){animation-delay:.24s}
@keyframes slideIn{from{opacity:0;transform:translateX(-30px)}}
.page h2{font-size:30px}
.tab{font-size:16px;transition:.3s}.tab.act{box-shadow:0 0 20px rgba(124,196,255,.7)}
#side{background:linear-gradient(180deg,rgba(8,40,92,.96),rgba(3,14,38,.96))}
.nav button.act{border-color:#7cc4ff;box-shadow:inset 3px 0 0 #7cc4ff}
#wipe{position:fixed;inset:0;z-index:100;pointer-events:none;opacity:0;background:radial-gradient(circle,#fff 0%,#bfe6ff 40%,#3b8ff0 100%);clip-path:circle(0% at 50% 50%)}
.freeze #wipe{opacity:1;clip-path:circle(150% at 50% 50%);transition:clip-path .8s cubic-bezier(.7,0,.3,1)}
#wipe.out{opacity:1;clip-path:circle(150% at 50% 50%);animation:wout 1s ease-out forwards}
@keyframes wout{to{opacity:0}}
.spark{position:fixed;width:6px;height:6px;margin:-3px;border-radius:50%;background:#dff3ff;box-shadow:0 0 10px #7cc4ff,0 0 20px #3b8ff0;pointer-events:none;z-index:200;animation:sp .7s ease-out forwards}
@keyframes sp{to{transform:translateY(18px) scale(0);opacity:0}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="aurora"></div><canvas id="snow"></canvas><div id="wipe"></div><div class="glow"></div>

<!-- LOGIN -->
<section id="login" class="screen on">
  <div class="lbox">
    <div class="flake">❄</div>
    <div class="crest"><svg viewBox="0 0 100 100"><g fill="none" stroke="#bfe6ff" stroke-width="3" stroke-linecap="round"><path d="M50 8v84M14 29l72 42M14 71l72-42"/><path d="M50 20l-7-7M50 20l7-7M50 80l-7 7M50 80l7 7M24 35l-9-1M24 35l-2-9M76 65l9 1M76 65l2 9M24 65l-9 1M24 65l-2 9M76 35l9-1M76 35l2-9"/></g><circle cx="50" cy="50" r="6" fill="#fff"/></svg></div>
    <h1 class="ice-text">PBR OFFICIAL TEAM</h1>
    <p>Masuk untuk membuka beranda</p>
    <input id="u" placeholder="Username" autocomplete="username">
    <input id="k" placeholder="Key (opsional)" autocomplete="off">
    <button class="btn" id="go">Login</button>
    <div class="err" id="lerr"></div>
  </div>
</section>

<!-- APP -->
<section id="app" class="screen">
  <header><b class="ice-text">PBR OFFICIAL TEAM</b><button id="burger" aria-label="Buka menu">☰</button></header>
  <div id="veil"></div>
  <aside id="side"><h3 style="margin-bottom:6px">Halo, <span id="who"></span></h3><p class="note" style="margin:0 0 18px">Menu</p>
    <div class="nav">
      <button data-p="dash" class="act">Dashboard</button>
      <button data-p="daftar">Daftar</button>
      <button data-p="toko">Toko</button>
      <button data-p="admin">Admin</button>
      <button id="out">Keluar</button>
    </div>
  </aside>
  <main>
    <div class="page on" id="p-dash">
      <div class="hero">
        <div class="flake">❄</div>
        <div class="speed"><i></i><i></i><i></i></div><h2 class="ice-text">SELAMAT DATANG DI PBR OFFICIAL TEAM</h2>
        <p>Halo, selamat datang di website PBR Official Team. Di sini kalian bisa mendapatkan beberapa informasi tentang Pasukan Balap Racing Team, dan kalian juga dapat bergabung ke komunitas melalui website ini dengan cara mendaftar.</p>
      </div>
      <div class="quick">
        <button data-p="dash">Dashboard</button><button data-p="daftar">Daftar</button><button data-p="toko">Toko</button><button data-p="admin">Admin</button>
      </div>
    </div>

    <div class="page" id="p-daftar">
      <h2>Daftar untuk masuk ke komunitas PBR OFFICIAL TEAM</h2>
      <div class="glass">
        <label for="dn">Masukan nama</label><input id="dn" placeholder="Nama kamu">
        <label for="dw">Masukan nomor WA</label><input id="dw" type="tel" inputmode="tel" placeholder="Nomor kamu">
        <button class="btn" id="send">Kirim pendaftaran</button>
        <div class="err" id="derr"></div><div class="ok" id="dok"></div>
        <p class="note">*Harap tunggu sekitar 1-30 menit, untuk admin mengecek dan menerima pendaftaran.</p>
      </div>
    </div>

    <div class="page" id="p-toko">
      <h2>Toko</h2>
      <input id="q" placeholder="Cari produk" style="margin-top:14px">
      <div class="tabs"><button class="tab act" data-t="baju">Baju</button><button class="tab" data-t="celana">Celana</button></div>
      <div id="plist"></div>
    </div>

    <div class="page" id="p-admin">
      <h2>Admin</h2>
      <div class="glass" id="akey">
        <label for="ak">Masukkan key admin</label><input id="ak" placeholder="Key admin">
        <button class="btn" id="ago">Buka panel admin</button><div class="err" id="aerr"></div>
      </div>
      <div id="apanel" style="display:none">
        <div class="glass"><b>Tambah ke komunitas langsung</b>
          <input id="an" placeholder="Nama" style="margin-top:10px"><input id="aw" type="tel" placeholder="Nomor telepon">
          <button class="btn" id="aadd">Tambahkan ke komunitas</button><div class="err" id="aerr2"></div>
        </div>
        <h3 style="margin-top:24px">List pendaftaran</h3>
        <div id="reg" style="margin-top:12px"></div>
        <h3 style="margin-top:24px">Anggota komunitas</h3>
        <div id="mem" style="margin-top:12px"></div>
      </div>
    </div>
  </main>
</section>

<script>
const ADMIN_KEY="PBR-55432AB";
const PRODUK={
 baju:[{n:"BAJU V1",h:"$5",u:"https://www.roblox.com/share?code=2902bfe61dde5d46af9e275d87f1e5cd&type=AvatarItemDetails"},
       {n:"BAJU V2",h:"$5",u:"https://www.roblox.com/id/catalog/102378760105222/PBR"},
       {n:"BAJU V3",h:"$5",u:"https://www.roblox.com/catalog/78679658059175"}],
 celana:[{n:"CELANA V2",h:"$5",u:"https://www.roblox.com/id/catalog/115973128356396/PBR"},
         {n:"CELANA V3",h:"$5",u:"https://www.roblox.com/catalog/116937033332045"}]
};
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
// penyimpanan (per browser)
function load(k){try{return JSON.parse(localStorage.getItem(k))||[]}catch(e){return[]}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
function esc(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
let isAdmin=false, tab="baju";

// tilt 3D + kilau kursor
if(matchMedia("(hover:hover)").matches){
 document.addEventListener("mousemove",e=>{
  const c=e.target.closest&&e.target.closest(".glass,.item,.quick button,.lbox");
  if(c){const r=c.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;
   c.style.transform=`perspective(700px) rotateY(${x*8}deg) rotateX(${-y*8}deg) translateZ(0)`;c.style.setProperty("--mx",(x+.5)*100+"%");c.style.setProperty("--my",(y+.5)*100+"%")}
  $$(".glass,.item,.quick button,.lbox").forEach(o=>{if(o!==c)o.style.transform=""});
  const s=document.createElement("span");s.className="spark";s.style.left=e.clientX+"px";s.style.top=e.clientY+"px";document.body.appendChild(s);setTimeout(()=>s.remove(),700);
 });
}
// salju
const cv=$("#snow"),cx=cv.getContext("2d");let fl=[];
function rs(){cv.width=innerWidth;cv.height=innerHeight}
rs();addEventListener("resize",rs);
for(let i=0;i<90;i++)fl.push({x:Math.random()*innerWidth,y:Math.random()*innerHeight,r:Math.random()*3+1,s:Math.random()*1+.4,d:Math.random()*Math.PI*2});
(function snow(){cx.clearRect(0,0,cv.width,cv.height);cx.fillStyle="rgba(255,255,255,.85)";
 fl.forEach(f=>{f.y+=f.s;f.d+=.01;f.x+=Math.sin(f.d)*.6;if(f.y>cv.height){f.y=-5;f.x=Math.random()*cv.width}
 cx.beginPath();cx.arc(f.x,f.y,f.r,0,7);cx.fill()});requestAnimationFrame(snow)})();

// login
function masuk(){
 const u=$("#u").value.trim();
 if(!u){$("#lerr").textContent="Isi username dulu.";return}
 const k=$("#k").value.trim();
 isAdmin=(k===ADMIN_KEY);
 $("#who").textContent=u;
 document.body.classList.add("freeze");
 setTimeout(()=>{$("#login").classList.remove("on");$("#app").classList.add("on");document.body.classList.remove("freeze");$("#wipe").classList.add("out");setTimeout(()=>$("#wipe").classList.remove("out"),1000);go("dash")},800);
}
$("#go").onclick=masuk;
["u","k"].forEach(i=>$("#"+i).addEventListener("keydown",e=>{if(e.key==="Enter")masuk()}));
$("#out").onclick=()=>{$("#app").classList.remove("on");$("#login").classList.add("on");isAdmin=false;toggle(false)};

// navigasi
function toggle(o){$("#side").classList.toggle("open",o);$("#veil").classList.toggle("on",o)}
$("#burger").onclick=()=>toggle(!$("#side").classList.contains("open"));
$("#veil").onclick=()=>toggle(false);
function go(p){
 $$(".page").forEach(e=>e.classList.toggle("on",e.id==="p-"+p));
 $$(".nav button[data-p]").forEach(b=>b.classList.toggle("act",b.dataset.p===p));
 toggle(false);scrollTo(0,0);
 if(p==="toko")renderToko();
 if(p==="admin"){const ok=isAdmin;$("#akey").style.display=ok?"none":"block";$("#apanel").style.display=ok?"block":"none";if(ok)renderAdmin()}
}
$$("[data-p]").forEach(b=>b.addEventListener("click",()=>go(b.dataset.p)));

// daftar
$("#send").onclick=()=>{
 const n=$("#dn").value.trim(),w=$("#dw").value.trim().replace(/[\s-]/g,"");
 $("#derr").textContent="";$("#dok").textContent="";
 if(!n){$("#derr").textContent="Nama wajib diisi.";return}
 if(!/^\+?\d{9,15}$/.test(w)){$("#derr").textContent="Nomor WA tidak valid. Contoh: 08123456789";return}
 const r=load("pbr_reg");r.push({id:Date.now(),n,w,t:new Date().toLocaleString("id-ID")});save("pbr_reg",r);
 $("#dn").value="";$("#dw").value="";
 $("#dok").textContent="Pendaftaran terkirim. Tunggu 1-30 menit sampai admin menerima.";
};

// toko
function renderToko(){
 const q=$("#q").value.trim().toLowerCase();
 let list=PRODUK[tab].filter(p=>p.n.toLowerCase().includes(q));
 if(q){list=[...PRODUK.baju,...PRODUK.celana].filter(p=>p.n.toLowerCase().includes(q))}
 $("#plist").innerHTML=list.length?list.map(p=>`<div class="item"><div><b>${p.n}</b><small>${p.h}</small></div><a href="${p.u}" target="_blank" rel="noopener">Beli ${p.h}</a></div>`).join(""):'<div class="empty">Produk tidak ditemukan.</div>';
}
$("#q").oninput=renderToko;
$$(".tab").forEach(t=>t.onclick=()=>{tab=t.dataset.t;$$(".tab").forEach(x=>x.classList.toggle("act",x===t));renderToko()});

// admin
$("#ago").onclick=()=>{
 if($("#ak").value.trim()===ADMIN_KEY){isAdmin=true;go("admin")}else $("#aerr").textContent="Key admin salah.";
};
function renderAdmin(){
 const r=load("pbr_reg"),m=load("pbr_mem");
 $("#reg").innerHTML=r.length?r.map(x=>`<div class="item"><div><b>${esc(x.n)}</b><small>${esc(x.w)} · ${esc(x.t)}</small>
  <div class="row"><button class="btn" onclick="acc(${x.id})">Terima</button><button class="btn red" onclick="tolak(${x.id})">Tolak</button></div></div></div>`).join(""):'<div class="empty">Belum ada pendaftaran.</div>';
 $("#mem").innerHTML=m.length?m.map(x=>`<div class="item"><div><b>${esc(x.n)}</b><span class="badge a">Anggota</span><small>${esc(x.w)}</small></div>
  <a href="https://wa.me/${esc(x.w.replace(/^0/,"62").replace("+",""))}" target="_blank" rel="noopener">Chat WA</a></div>`).join(""):'<div class="empty">Belum ada anggota.</div>';
}
function acc(id){const r=load("pbr_reg"),x=r.find(a=>a.id===id);if(!x)return;
 const m=load("pbr_mem");m.push({n:x.n,w:x.w});save("pbr_mem",m);save("pbr_reg",r.filter(a=>a.id!==id));renderAdmin()}
function tolak(id){save("pbr_reg",load("pbr_reg").filter(a=>a.id!==id));renderAdmin()}
$("#aadd").onclick=()=>{
 const n=$("#an").value.trim(),w=$("#aw").value.trim().replace(/[\s-]/g,"");
 if(!n||!/^\+?\d{9,15}$/.test(w)){$("#aerr2").textContent="Isi nama dan nomor telepon yang valid.";return}
 $("#aerr2").textContent="";const m=load("pbr_mem");m.push({n,w});save("pbr_mem",m);$("#an").value="";$("#aw").value="";renderAdmin();
};
</script>
</body>
</html>

