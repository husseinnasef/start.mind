<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Start Mind — Started Blind, Ended Bright</title>
<meta name="description" content="Start Mind — مؤسسة تعليمية افتراضية من مصر لكل العالم منذ 2015.">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Baloo+Bhaijaan+2:wght@500;700;800&family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>:root{
  --red:#F5200F;--red2:#C80F04;--pur:#4C14D6;--pur2:#2B0C80;
  --red-t:#E0190A;--pur-t:#4C14D6;
  --bg:#FBF8FF;--surf:#FFFFFF;--surf2:#F1EBFF;--ink:#1A0F3C;--mute:#5E5483;
  --line:rgba(76,20,214,.14);--glow:rgba(245,32,15,.28);
  --accent:var(--red);--accent2:var(--pur);--accent-t:var(--red-t);--accent2-t:var(--pur-t);
  --grad:linear-gradient(135deg,var(--accent),var(--accent2));
  --sh:0 18px 50px -18px rgba(43,12,128,.35);--sh2:0 8px 24px -10px rgba(43,12,128,.3);
  --fs:100%;--d:'Baloo Bhaijaan 2','Baloo 2','Fredoka','Segoe UI Rounded','Nunito',system-ui,sans-serif;
  --b:'Cairo','Segoe UI','Tahoma',system-ui,sans-serif;
}
html[data-theme=dark]{
  --red-t:#FF7A6E;--pur-t:#B39BFF;
  --bg:#0D0820;--surf:#171036;--surf2:#211850;--ink:#F3EEFF;--mute:#A99FD1;
  --line:rgba(255,255,255,.12);--glow:rgba(120,80,255,.35);
  --sh:0 18px 50px -18px rgba(0,0,0,.8);--sh2:0 8px 24px -10px rgba(0,0,0,.7);
}
html[data-accent=purple]{--accent:var(--pur);--accent2:var(--red);--accent-t:var(--pur-t);--accent2-t:var(--red-t)}
html[data-accent=duo]{--grad:linear-gradient(100deg,var(--red) 0%,var(--pur) 100%)}
*{box-sizing:border-box;margin:0;padding:0}
html{font-size:var(--fs);scroll-behavior:smooth;scroll-padding-top:84px;-webkit-text-size-adjust:100%}
body{font-family:var(--b);background:var(--bg);color:var(--ink);line-height:1.75;overflow-x:hidden;transition:background .4s,color .4s}
body.lock{overflow:hidden}
img,svg{max-width:100%;display:block}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;background:none;border:0}
:focus-visible{outline:3px solid var(--accent2-t);outline-offset:3px;border-radius:10px}
h1,h2,h3,h4{font-family:var(--d);line-height:1.15;font-weight:800;letter-spacing:-.01em}
.wrap{width:min(1240px,100% - 2.4rem);margin-inline:auto}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
.bg-blobs{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none}
.bg-blobs i{position:absolute;border-radius:50%;filter:blur(90px);opacity:.38;animation:drift 22s ease-in-out infinite alternate}
.bg-blobs i:nth-child(1){width:46vmax;height:46vmax;background:var(--red);inset-block-start:-14vmax;inset-inline-start:-10vmax}
.bg-blobs i:nth-child(2){width:52vmax;height:52vmax;background:var(--pur);inset-block-end:-20vmax;inset-inline-end:-14vmax;animation-delay:-8s}
.bg-blobs i:nth-child(3){width:26vmax;height:26vmax;background:#ff9d2e;inset-block-start:40%;inset-inline-start:55%;opacity:.14;animation-delay:-14s}
html[data-theme=dark] .bg-blobs i{opacity:.26}
@keyframes drift{to{transform:translate(8vmax,6vmax) scale(1.15)}}

/* splash */
#splash{position:fixed;inset:0;z-index:999;display:grid;place-items:center;background:linear-gradient(160deg,var(--pur2),var(--pur) 55%,#7A3BFF);transition:opacity .7s .2s,visibility .7s .2s,transform .9s cubic-bezier(.7,0,.2,1)}
#splash.done{opacity:0;visibility:hidden;transform:scale(1.15)}
#splash .card{width:min(360px,78vw);aspect-ratio:1;background:#fff;border-radius:44px;display:grid;place-items:center;box-shadow:0 0 0 14px rgba(255,255,255,.12),0 0 0 34px rgba(255,255,255,.07),0 40px 90px -20px #000;animation:pop 1s cubic-bezier(.2,1.4,.4,1) both,pulse 1.6s 1s ease-in-out infinite}
#splash img{width:92%;border-radius:30px}
#splash p{position:absolute;bottom:9vh;color:#fff;font-family:var(--d);font-size:1.3rem;letter-spacing:.04em;animation:blink 1.2s infinite}
@keyframes pop{from{transform:scale(.3) rotate(-14deg);opacity:0}}
@keyframes pulse{50%{transform:scale(1.04)}}
@keyframes blink{50%{opacity:.35}}

/* header */
.hd{position:sticky;top:0;z-index:60;backdrop-filter:blur(16px) saturate(1.4);background:color-mix(in srgb,var(--bg) 78%,transparent);border-bottom:1px solid var(--line)}
.hd-in{display:flex;align-items:center;gap:1rem;height:70px}
.brand{background:#fff;border-radius:16px;padding:5px 12px;box-shadow:var(--sh2);transition:transform .4s cubic-bezier(.3,1.6,.5,1);flex:none}
.brand:hover{transform:rotate(-3deg) scale(1.06)}
.brand img{height:40px;width:auto}
.nav{display:none;gap:.2rem;margin-inline:auto}
.nav a{padding:.45rem .9rem;border-radius:99px;font-weight:700;font-size:.95rem;color:var(--mute);transition:.25s}
.nav a:hover,.nav a.on{background:var(--surf2);color:var(--ink)}
.ctl{display:flex;align-items:center;gap:.55rem;margin-inline-start:auto}
.seg{display:inline-flex;background:var(--surf2);border-radius:99px;padding:3px;gap:2px}
.seg button{padding:.25rem .8rem;border-radius:99px;font-weight:700;font-size:.85rem;color:var(--mute);transition:.25s}
.seg button[aria-pressed=true]{background:var(--grad);color:#fff;box-shadow:0 4px 12px -4px var(--glow)}
.ib{width:42px;height:42px;border-radius:14px;background:var(--surf2);display:grid;place-items:center;font-size:1.15rem;transition:.3s;flex:none}
.ib:hover{transform:translateY(-2px) rotate(8deg);background:var(--surf);box-shadow:var(--sh2)}
.burger{flex-direction:column;gap:5px;display:flex;align-items:center;justify-content:center}
.burger span{display:block;width:20px;height:2.5px;border-radius:3px;background:var(--ink);transition:.35s}
.burger span:nth-child(2){width:14px;margin-inline-end:-6px}
.burger:hover span:nth-child(2){width:20px;margin:0}
#progress{position:absolute;inset-inline:0;bottom:-1px;height:3px;background:var(--grad);transform-origin:var(--origin,left);transform:scaleX(0)}
html[dir=rtl]{--origin:right}
@media(min-width:1020px){.nav{display:flex}}
@media(max-width:560px){.seg button{padding:.25rem .55rem;font-size:.78rem}.brand img{height:32px}.hd-in{gap:.5rem}}

/* buttons */
.btn{display:inline-flex;align-items:center;gap:.6rem;padding:.85rem 1.5rem;border-radius:99px;font-weight:800;transition:.3s cubic-bezier(.3,1.5,.5,1);position:relative;overflow:hidden}
.btn-p{background:var(--grad);color:#fff;box-shadow:0 12px 28px -10px var(--glow)}
.btn-p:hover{transform:translateY(-3px) scale(1.03)}
.btn-p::after{content:"";position:absolute;inset:0;background:linear-gradient(110deg,transparent 30%,rgba(255,255,255,.45) 50%,transparent 70%);transform:translateX(-120%);transition:transform .7s}
.btn-p:hover::after{transform:translateX(120%)}
.btn-g{background:var(--surf);border:2px solid var(--line)}
.btn-g:hover{border-color:var(--accent2-t);transform:translateY(-3px)}
.btn .ar{display:inline-block;transition:transform .3s}
.btn:hover .ar{transform:translateX(5px)}
html[dir=rtl] .btn .ar{transform:scaleX(-1)}
html[dir=rtl] .btn:hover .ar{transform:scaleX(-1) translateX(5px)}

/* drawer */
#scrim{position:fixed;inset:0;background:rgba(15,5,40,.55);backdrop-filter:blur(4px);opacity:0;visibility:hidden;transition:.4s;z-index:70}
#scrim.on{opacity:1;visibility:visible}
.drawer{position:fixed;inset-block:0;inset-inline-end:0;width:min(440px,100%);background:var(--bg);z-index:80;transform:translateX(105%);transition:transform .55s cubic-bezier(.2,.9,.25,1);overflow-y:auto;padding:1.2rem 1.3rem 2rem;box-shadow:-30px 0 80px -30px rgba(0,0,0,.6);border-inline-start:1px solid var(--line)}
html[dir=rtl] .drawer{transform:translateX(-105%)}
.drawer.on{transform:none!important}
.dr-h{display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem}
.dr-h h3{font-size:1.6rem}
.dr-g{margin-block:1.3rem .6rem;font-weight:800;color:var(--mute);font-size:.95rem}
.dr-links{display:grid;grid-template-columns:1fr 1fr;gap:.5rem}
.dr-links a{padding:.7rem 1rem;border-radius:16px;background:var(--surf);border:1px solid var(--line);font-weight:700;transition:.25s}
.dr-links a:hover{background:var(--grad);color:#fff;transform:translateY(-2px)}
.dr-hubs{display:grid;grid-template-columns:1fr 1fr;gap:.7rem}
.dr-hub{display:flex;flex-direction:column;gap:.3rem;text-align:start;padding:1rem;border-radius:22px;background:var(--surf);border:1px solid var(--line);transition:.3s cubic-bezier(.3,1.5,.5,1);position:relative;overflow:hidden}
.dr-hub:hover{transform:translateY(-4px) rotate(-1deg);box-shadow:var(--sh)}
.dr-hub b{font-family:var(--d);font-size:1.1rem}
.dr-hub small{color:var(--mute);line-height:1.4}
.dr-hub .e{font-size:2rem;display:inline-block;animation:wig 3.5s ease-in-out infinite}
.pref{display:flex;align-items:center;justify-content:space-between;gap:.8rem;padding:.6rem 0;border-bottom:1px dashed var(--line);flex-wrap:wrap}
.pref>span{font-weight:700}
.sw{width:50px;height:28px;border-radius:99px;background:var(--surf2);position:relative;transition:.3s;border:1px solid var(--line)}
.sw::after{content:"";position:absolute;inset-block-start:3px;inset-inline-start:3px;width:20px;height:20px;border-radius:50%;background:var(--mute);transition:.3s}
.sw[aria-pressed=true]{background:var(--grad)}
.sw[aria-pressed=true]::after{inset-inline-start:25px;background:#fff}
.dots{display:flex;gap:.5rem}
.dots button{width:30px;height:30px;border-radius:50%;border:3px solid var(--surf);box-shadow:0 0 0 2px var(--line);transition:.3s}
.dots button[aria-pressed=true]{box-shadow:0 0 0 3px var(--ink);transform:scale(1.12)}
.dr-ft{margin-top:1.4rem;display:grid;gap:.5rem;color:var(--mute);font-size:.95rem}

/* hero */
.hero{position:relative;padding-block:3.5rem 3rem;overflow:hidden;--mx:50%;--my:30%}
.hero::before{content:"";position:absolute;inset:0;background:radial-gradient(520px circle at var(--mx) var(--my),var(--glow),transparent 70%);opacity:.55;pointer-events:none;transition:opacity .4s}
.hero-g{display:grid;gap:2.5rem;align-items:center;position:relative}
@media(min-width:960px){.hero-g{grid-template-columns:1.1fr .9fr}.hero{padding-block:5rem 4rem}}
.pills{display:flex;flex-wrap:wrap;gap:.5rem;margin-bottom:1.2rem}
.pill{display:inline-flex;align-items:center;gap:.5rem;padding:.35rem .9rem;border-radius:99px;background:var(--surf);border:1px solid var(--line);font-weight:700;font-size:.9rem;box-shadow:var(--sh2)}
.pill .live{width:9px;height:9px;border-radius:50%;background:#22c55e;box-shadow:0 0 0 0 #22c55e;animation:ping 1.8s infinite}
@keyframes ping{70%{box-shadow:0 0 0 10px transparent}100%{box-shadow:0 0 0 0 transparent}}
.slogan{font-size:clamp(2.7rem,7.2vw,5.6rem);direction:ltr;text-align:start;margin-bottom:.4rem}
html[dir=rtl] .slogan{text-align:right}
.slogan span{display:block}
.slogan .blind{color:var(--mute);filter:blur(0);opacity:.7;animation:toBlind 1.4s 1.4s both;transition:filter .5s,opacity .5s}
.slogan .blind:hover{filter:none;opacity:1}
.slogan .bright{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;background-size:200% 100%;animation:focusIn 1.6s 2s both,shine 5s 3.6s linear infinite;filter:drop-shadow(0 6px 24px var(--glow))}
@keyframes toBlind{from{filter:blur(0);opacity:1}to{filter:blur(2.4px);opacity:.7}}
@keyframes focusIn{from{filter:blur(18px) drop-shadow(0 0 0 transparent);opacity:0;letter-spacing:.08em}to{opacity:1}}
@keyframes shine{to{background-position:-200% 0}}
.slogan-tr{font-family:var(--d);font-size:clamp(1.2rem,2.5vw,1.7rem);color:var(--accent2-t);font-weight:700;margin-bottom:1.1rem}
.lead{font-size:1.18rem;color:var(--mute);max-width:56ch}
.hero .cta{display:flex;flex-wrap:wrap;gap:.8rem;margin-top:1.8rem}
.stage{position:relative;display:grid;place-items:center;padding:1.5rem;perspective:1000px;min-height:380px}
.ring{position:absolute;inset:6%;border-radius:50%;border:2px dashed var(--line);animation:spin 40s linear infinite}
.ring.r2{inset:-2%;border-style:dotted;animation-duration:70s;animation-direction:reverse}
@keyframes spin{to{transform:rotate(360deg)}}
.logo-card{position:relative;width:min(440px,86%);aspect-ratio:1;background:#fff;border-radius:48px;display:grid;place-items:center;box-shadow:var(--sh),0 0 0 10px color-mix(in srgb,var(--surf) 60%,transparent),0 0 80px -10px var(--glow);transform-style:preserve-3d;transition:transform .15s ease-out,box-shadow .4s;cursor:pointer;overflow:hidden}
.logo-card img{width:100%;transform:translateZ(40px) scale(1.06);animation:bob 6s ease-in-out infinite}
.logo-card::after{content:"";position:absolute;inset:0;background:linear-gradient(115deg,transparent 35%,rgba(255,255,255,.7) 50%,transparent 65%);transform:translateX(-120%);animation:sweep 6s 3s infinite}
@keyframes sweep{30%,100%{transform:translateX(120%)}}
@keyframes bob{50%{transform:translateZ(40px) scale(1.06) translateY(-6px)}}
.orb{position:absolute;width:58px;height:58px;border-radius:20px;background:var(--surf);display:grid;place-items:center;font-size:1.7rem;box-shadow:var(--sh2);border:1px solid var(--line);animation:floaty 5s ease-in-out infinite;z-index:2}
.orb:nth-of-type(1){inset-block-start:2%;inset-inline-start:6%}
.orb:nth-of-type(2){inset-block-start:10%;inset-inline-end:2%;animation-delay:-1s}
.orb:nth-of-type(3){inset-block-end:12%;inset-inline-start:0;animation-delay:-2s}
.orb:nth-of-type(4){inset-block-end:2%;inset-inline-end:10%;animation-delay:-3s}
.orb:nth-of-type(5){inset-block-start:46%;inset-inline-end:-2%;animation-delay:-4s}
@keyframes floaty{50%{transform:translateY(-16px) rotate(8deg)}}
@keyframes wig{0%,88%,100%{transform:rotate(0)}92%{transform:rotate(-12deg)}96%{transform:rotate(10deg)}}
.hint{margin-top:.9rem;color:var(--mute);font-size:.9rem;text-align:center}

/* marquee */
.marq{overflow:hidden;padding-block:1rem;border-block:1px solid var(--line);background:color-mix(in srgb,var(--surf) 70%,transparent);direction:ltr}
.marq-t{display:flex;gap:1rem;width:max-content;animation:mq 38s linear infinite}
.marq:hover .marq-t{animation-play-state:paused}
.marq-t span{display:inline-flex;align-items:center;gap:.6rem;padding:.55rem 1.2rem;border-radius:99px;background:var(--surf);border:1px solid var(--line);font-family:var(--d);font-weight:700;font-size:1.1rem;white-space:nowrap}
.marq-t span b{font-size:1.4rem;display:inline-block;animation:wig 4s infinite}
@keyframes mq{to{transform:translateX(-50%)}}

/* sections */
.sec{padding-block:5.5rem}
.sh{max-width:760px;margin-bottom:2.8rem}
.sh h2{font-size:clamp(2rem,4.6vw,3.4rem);margin-bottom:.8rem}
.sh p{color:var(--mute);font-size:1.12rem}
.rv{opacity:0;transform:translateY(26px) scale(.98);transition:opacity .8s,transform .8s cubic-bezier(.2,.9,.3,1)}
.rv.in{opacity:1;transform:none}
.grid{display:grid;gap:1.2rem}
.g2{grid-template-columns:repeat(auto-fit,minmax(270px,1fr))}
.g3{grid-template-columns:repeat(auto-fit,minmax(250px,1fr))}
.g4{grid-template-columns:repeat(auto-fit,minmax(230px,1fr))}
.card{background:var(--surf);border:1px solid var(--line);border-radius:28px;padding:1.6rem;box-shadow:var(--sh2);transition:.4s cubic-bezier(.3,1.4,.5,1);position:relative;overflow:hidden}
.card:hover{transform:translateY(-6px);box-shadow:var(--sh)}
.card h3{font-size:1.45rem;margin-block:.9rem .5rem}
.card p{color:var(--mute)}
.ico{width:68px;height:68px;border-radius:22px;display:grid;place-items:center;font-size:2.1rem;background:linear-gradient(135deg,color-mix(in srgb,var(--accent) 22%,var(--surf)),color-mix(in srgb,var(--accent2) 22%,var(--surf)));position:relative}
.ico span{display:inline-block;animation:wig 4s ease-in-out infinite;animation-delay:var(--dl,0s)}
.card:hover .ico span{animation:spinpop .8s}
@keyframes spinpop{50%{transform:scale(1.35) rotate(18deg)}}

/* riddles */
.riddle{padding:1.8rem;border-radius:32px;background:var(--surf);border:1px solid var(--line);position:relative;overflow:hidden;min-height:250px;display:flex;flex-direction:column;justify-content:flex-end;isolation:isolate}
.riddle::before{content:attr(data-glyph);position:absolute;inset-block-start:-1.5rem;inset-inline-end:-.5rem;font-family:var(--d);font-size:9rem;line-height:1;opacity:.12;color:var(--accent2-t);z-index:-1;transition:.6s}
.riddle:hover::before{transform:rotate(12deg) scale(1.2);opacity:.22}
.riddle h3{font-size:1.6rem;margin-bottom:.5rem}
.riddle p{color:var(--mute)}
.riddle:nth-child(odd){background:linear-gradient(160deg,var(--surf),var(--surf2))}
.manifesto{margin-top:2.5rem;padding:2.5rem;border-radius:36px;background:var(--grad);color:#fff;text-align:center;font-family:var(--d);font-size:clamp(1.5rem,3.4vw,2.6rem);line-height:1.3;position:relative;overflow:hidden;box-shadow:0 30px 70px -25px var(--glow)}
.manifesto small{display:block;font-family:var(--b);font-size:1rem;opacity:.85;margin-top:.8rem;font-weight:400}
.manifesto::before,.manifesto::after{content:"";position:absolute;width:260px;height:260px;border-radius:50%;background:rgba(255,255,255,.12);animation:drift 14s ease-in-out infinite alternate}
.manifesto::before{inset-block-start:-120px;inset-inline-start:-60px}.manifesto::after{inset-block-end:-140px;inset-inline-end:-40px;animation-delay:-6s}
.manifesto>*{position:relative;z-index:1}

/* stats */
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:1rem}
.stat{text-align:center;padding:1.6rem 1rem;border-radius:26px;background:var(--surf);border:1px solid var(--line)}
.stat b{display:block;font-family:var(--d);font-size:3.2rem;background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;line-height:1.1}
.stat span{color:var(--mute);font-weight:700}

/* programs */
.prog{display:flex;flex-direction:column}
.prog .tag{align-self:flex-start;font-size:.8rem;font-weight:800;padding:.15rem .7rem;border-radius:99px;background:var(--surf2);color:var(--accent2-t);margin-top:auto}
.prog p{margin-bottom:1rem}
.prog::after{content:"";position:absolute;inset-inline:0;bottom:0;height:5px;background:var(--grad);transform:scaleX(0);transition:.5s;transform-origin:var(--origin,left)}
.prog:hover::after{transform:scaleX(1)}

/* method */
.steps{display:grid;gap:1rem;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));counter-reset:s;position:relative}
.step{position:relative;padding:1.6rem;border-radius:28px;background:var(--surf);border:1px solid var(--line);counter-increment:s}
.step::before{content:counter(s);position:absolute;inset-block-start:-18px;inset-inline-start:20px;width:40px;height:40px;border-radius:14px;background:var(--grad);color:#fff;font-family:var(--d);font-size:1.3rem;display:grid;place-items:center;box-shadow:0 8px 20px -6px var(--glow)}
.step:nth-child(1){filter:saturate(.4)}.step:nth-child(2){filter:saturate(.7)}
.step h3{margin-block:.6rem .4rem;font-size:1.35rem}.step p{color:var(--mute)}
.step .bulb{font-size:2.2rem}

/* reach */
.chips{display:flex;flex-wrap:wrap;gap:.8rem}
.chip{display:inline-flex;align-items:center;gap:.7rem;padding:.8rem 1.3rem;border-radius:99px;background:var(--surf);border:1px solid var(--line);font-weight:800;font-size:1.05rem;transition:.3s;box-shadow:var(--sh2)}
.chip:hover{transform:translateY(-4px) scale(1.04)}
.chip small{font-weight:600;color:var(--mute)}
.chip.soon{border-style:dashed;background:transparent}
.chip.soon .live{background:#f59e0b}
.chip .live{width:10px;height:10px;border-radius:50%;background:#22c55e;animation:ping 2s infinite}

/* hubs */
.hubs{display:grid;gap:1.2rem;grid-template-columns:repeat(auto-fit,minmax(260px,1fr))}
.hub{text-align:start;padding:2rem 1.6rem;border-radius:34px;color:#fff;position:relative;overflow:hidden;min-height:260px;display:flex;flex-direction:column;gap:.5rem;transition:.45s cubic-bezier(.3,1.4,.5,1);isolation:isolate}
.hub:hover{transform:translateY(-8px) rotate(-.8deg)}
.hub:nth-child(1){background:linear-gradient(150deg,#F5200F,#a30c04)}
.hub:nth-child(2){background:linear-gradient(150deg,#6a3cff,#3a0fb5)}
.hub:nth-child(3){background:linear-gradient(150deg,#d11a8a,#4C14D6
