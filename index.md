<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Oak &amp; Bean · Order from your table</title>
<style>
:root{--bg:#F7F7F3;--card:#fff;--ink:#17251F;--green:#1F4D3C;--on:#fff;--tint:#E1ECE5;--line:#D9DDD8;--muted:#5E6B64;--gold:#F4C542;--page:#E4E7E2;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121A16;--card:#1B2620;--ink:#EEF3EF;--green:#5FB38D;--on:#0E1713;--tint:#24352D;--line:#2E3D35;--muted:#9AAAA1;--page:#0B110E;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121A16;--card:#1B2620;--ink:#EEF3EF;--green:#5FB38D;--on:#0E1713;--tint:#24352D;--line:#2E3D35;--muted:#9AAAA1;--page:#0B110E;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;margin:0}
body{background:var(--page);color:var(--ink);font:16px/1.4 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
button,input{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none}
:focus-visible{outline:3px solid var(--ink);outline-offset:2px}
[hidden]{display:none!important}
.app{max-width:430px;min-height:100dvh;margin:0 auto;background:var(--bg);padding:16px 20px 170px}
.bar{display:flex;align-items:center;gap:12px}
.logo,.av{flex:none;width:42px;height:42px;border-radius:50%;background:var(--green);color:var(--on);display:grid;place-items:center;font-weight:700;font-size:.85rem}
.brand{font-weight:700;font-size:1.2rem}
.table{margin-left:auto;background:var(--tint);color:var(--green);font-weight:600;padding:8px 16px;border-radius:99px}
h1{font-size:1.85rem;line-height:1.15;margin:20px 0 14px}
h2{font-size:1.35rem}
.sub,small,.muted{color:var(--muted)}
.sub{margin:0 0 14px}
.card{background:var(--card);border:1.5px solid var(--line);border-radius:18px;padding:16px;margin-bottom:12px}
input{width:100%;height:50px;padding:0 16px;border-radius:14px;border:1.5px solid var(--line);background:var(--card);margin:4px 0 8px}
.chips{display:flex;gap:8px;margin:8px 0 12px;overflow-x:auto;padding:4px 0}
.chip{flex:none;padding:10px 18px;border-radius:99px;border:1.5px solid var(--line);background:var(--card);font-weight:600}
.chip[aria-pressed=true]{background:var(--green);border-color:var(--green);color:var(--on)}
.item{display:flex;align-items:center;gap:14px}
.ico{flex:none;width:64px;height:64px;border-radius:14px;background:var(--tint);color:var(--green);display:grid;place-items:center}
.info{flex:1;min-width:0}
.info b{display:block;font-size:1.05rem}
.info p{font-size:.9rem;color:var(--muted);margin:3px 0 5px}
.round{flex:none;width:50px;height:50px;border-radius:50%;background:var(--green);color:var(--on);font-size:1.6rem}
.step{flex:none;display:flex;align-items:center;background:var(--tint);border-radius:99px;padding:3px}
.step button{width:40px;height:40px;border-radius:50%;background:var(--green);color:var(--on);font-size:1.2rem}
.step span{display:inline-block;min-width:26px;text-align:center;font-weight:600}
.cust{display:block;margin-top:8px;min-height:44px;padding:0 18px;border-radius:99px;border:2px solid var(--green);color:var(--green);font-weight:700}
.opt{display:flex;align-items:center;justify-content:space-between;gap:12px;width:100%;min-height:58px;padding:0 16px;margin-bottom:10px;border-radius:14px;border:2px solid var(--line);background:var(--card);font-weight:600}
.opt[aria-pressed=true]{border-color:var(--green);background:var(--tint)}
.r{display:flex;justify-content:space-between;gap:12px;padding:4px 0}
.r.t{font-weight:700;font-size:1.2rem;padding-top:10px}
.line{display:flex;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}
.btn{width:100%;min-height:56px;margin-top:12px;border-radius:99px;background:var(--green);color:var(--on);font-weight:700;font-size:1.05rem}
.btn:disabled{opacity:.4;cursor:not-allowed}
.btn.sec{background:none;border:1.5px solid var(--green);color:var(--green)}
.float{position:fixed;left:16px;right:16px;max-width:390px;margin:0 auto;bottom:calc(78px + env(safe-area-inset-bottom,0px));display:none;justify-content:space-between;background:var(--ink);color:var(--bg);padding:14px 22px;border-radius:99px;font-weight:600;z-index:4}
.float.show{display:flex}
.tabs{position:fixed;left:0;right:0;bottom:0;z-index:5;display:flex;justify-content:center;background:var(--card);border-top:1.5px solid var(--line);padding-bottom:env(safe-area-inset-bottom,0px)}
.tab{flex:1;max-width:143px;min-height:62px;color:var(--muted);font-weight:600}
.tab[aria-current=page]{color:var(--green);box-shadow:inset 0 3px var(--green)}
.badge{display:inline-block;margin-left:6px;min-width:20px;border-radius:99px;background:var(--gold);color:#17251F;font-size:.75rem}
.seg{display:flex;gap:8px;margin-bottom:14px}.seg .chip{flex:1}
.err{color:#D2453B;font-size:.9rem}
dialog{border:0;padding:22px 22px calc(22px + env(safe-area-inset-bottom,0px));width:100%;max-width:430px;margin:auto auto 0;max-height:94dvh;border-radius:26px 26px 0 0;background:var(--bg);color:var(--ink);overflow:auto}
dialog::backdrop{background:rgba(10,18,14,.6)}
.warn{padding:12px 14px;border-radius:14px;background:#FFF1CC;color:#5A4200;margin:12px 0}
.toast{position:fixed;left:16px;right:16px;margin:0 auto;width:fit-content;bottom:calc(150px + env(safe-area-inset-bottom,0px));background:var(--ink);color:var(--bg);padding:12px 20px;border-radius:99px;font-weight:600;text-align:center;opacity:0;pointer-events:none;z-index:50;transition:opacity .2s}
.toast.show{opacity:1}

/* ---------- Responsive layout ---------- */
html{-webkit-text-size-adjust:100%;text-size-adjust:100%}
.app{padding-left:max(20px,env(safe-area-inset-left,0px));padding-right:max(20px,env(safe-area-inset-right,0px))}
.info{overflow-wrap:anywhere}
.r>span:first-child{min-width:0;overflow-wrap:anywhere}
.r>span:last-child{text-align:right}
.chips{scrollbar-width:thin}
/* Menu cards and order lines: controls drop to a new row when space is tight */
#list .item,.line{flex-wrap:wrap}
#list .info{flex:1 1 140px}
.line .info{flex:1 1 130px}
#list .step,#list .round{margin-left:auto}
.line>strong{margin-left:auto}
#list>.sub,#olist>.sub,#olist>.btn{grid-column:1/-1}
#qr-reader{max-width:min(100%,60dvh);margin-left:auto!important;margin-right:auto!important}

/* Small phones */
@media(max-width:359px){
  .app{padding-left:12px;padding-right:12px}
  h1{font-size:1.55rem}
  .brand{font-size:1.05rem}
  .table{padding:6px 12px}
  .card{padding:12px}
  .ico{width:52px;height:52px}
  dialog{padding-left:16px;padding-right:16px}
  .float{left:10px;right:10px;padding:12px 16px}
}

/* Tablets (and phones held sideways) */
@media(min-width:600px){
  body{background:var(--bg)}
  .app{max-width:960px;padding-left:max(28px,env(safe-area-inset-left,0px));padding-right:max(28px,env(safe-area-inset-right,0px))}
  h1{font-size:2.2rem}
  .chips{flex-wrap:wrap}
  #list,#olist{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,340px),1fr));gap:12px;margin-bottom:12px}
  #list>.card,#olist>.card{margin:0}
  #v-acct{max-width:480px;margin:0 auto}
  dialog{margin:auto;max-width:480px;max-height:90dvh;border-radius:26px;padding:26px}
}

/* Laptops, desktops and large tablets held sideways */
@media(min-width:1024px){
  .app{max-width:1280px;padding:80px 32px 48px}
  .tabs{top:0;bottom:auto;border-top:0;border-bottom:1.5px solid var(--line);padding-top:env(safe-area-inset-top,0px);padding-bottom:0}
  .tab{min-height:56px}
  .tab[aria-current=page]{box-shadow:inset 0 -3px var(--green)}
  #v-menu{display:grid;grid-template-columns:minmax(0,1fr) 370px;grid-template-rows:auto auto auto 1fr;column-gap:28px;align-items:start}
  #v-menu>*{grid-column:1;min-width:0}
  #v-menu>#order{grid-column:2;grid-row:1/span 4;position:sticky;top:calc(72px + env(safe-area-inset-top,0px));margin-top:20px;max-height:calc(100dvh - 96px - env(safe-area-inset-top,0px));overflow:auto}
  .float.show{display:none}
  .toast{bottom:32px}
  button.chip:hover,.opt:hover{border-color:var(--green)}
  .btn:not(:disabled):hover,.round:hover,.step button:hover{filter:brightness(1.1)}
}

/* ---------- Settings and item note ---------- */
.swatches{display:grid;grid-template-columns:repeat(auto-fill,minmax(88px,1fr));gap:10px;margin:12px 0}
.swatch{display:flex;flex-direction:column;align-items:center;gap:6px;padding:12px 4px;border-radius:14px;border:2px solid var(--line);font-weight:600;font-size:.9rem}
.swatch i{width:36px;height:36px;border-radius:50%;border:1px solid var(--muted)}
#v-settings h3{font-size:1rem;margin:18px 0 8px}
#modes .chip{flex:1;padding:10px 6px}
.swatch[aria-pressed=true]{border-color:var(--green);background:var(--tint)}
.pick{display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:50px;font-weight:600}
.pick input{width:64px;height:44px;padding:4px;margin:0;cursor:pointer}
.note-label{display:block;font-weight:600;margin-top:4px}
#onote{margin-bottom:4px}
.note{display:block;font-style:italic}

/* ---------- Hamburger drawer and home ---------- */
.burger{flex:none;width:44px;height:44px;border-radius:12px;display:grid;place-items:center;border:1.5px solid var(--line);background:var(--card)}
.drawer-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
#drawer ul{list-style:none;padding:0}
#drawer li button{width:100%;min-height:54px;padding:0 16px;text-align:left;border-radius:14px;font-weight:600}
#drawer li button[aria-current=page]{background:var(--tint);color:var(--green)}
.steps{padding-left:20px;margin-top:8px}
.steps li{padding:4px 0}
.cats{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin:14px 0}
.cats button{min-height:72px;border-radius:18px;background:var(--tint);color:var(--green);font-weight:700}
#v-home{max-width:640px;margin:0 auto}

/* ================= Version 2: polish and motion ================= */
html{scroll-behavior:smooth}
button{-webkit-tap-highlight-color:transparent;transition:transform .15s,background-color .2s,border-color .2s,color .2s,box-shadow .2s,filter .2s}
button:not(:disabled):active{transform:scale(.95)}
h1{letter-spacing:-.02em}
.logo,.av{box-shadow:0 4px 12px #0002}
.card{border-width:1px;border-radius:22px;box-shadow:0 1px 2px #0000000a,0 8px 24px #0000000d}
#list .item{transition:transform .2s,box-shadow .2s}
.ico{width:72px;height:72px;border-radius:20px;background:linear-gradient(145deg,var(--tint),var(--card));border:1px solid var(--line)}
.ico svg{width:36px;height:36px}
.info strong{color:var(--green);font-size:1.05rem}
.round,.btn:not(.sec){box-shadow:0 6px 16px #0000002b}
.btn.sec{box-shadow:none}
input[type=search]{border-radius:99px;padding-left:48px;background:var(--card) url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='20' height='20' fill='none' stroke='%23808a84' stroke-width='2' stroke-linecap='round'%3E%3Ccircle cx='9' cy='9' r='6'/%3E%3Cpath d='m14 14 4 4'/%3E%3C/svg%3E") 18px 50% no-repeat;box-shadow:0 4px 14px #0000000a}
.float{box-shadow:0 10px 28px #00000040}

/* Home banner */
.hero{position:relative;overflow:hidden;display:flex;align-items:center;gap:12px;margin:16px 0 14px;padding:24px 22px;border-radius:28px;color:var(--on);background:var(--green);background:linear-gradient(135deg,var(--green),color-mix(in srgb,var(--green) 82%,#000));box-shadow:0 14px 32px #0000002e}
.hero::after{content:"";position:absolute;right:-50px;top:-70px;width:200px;height:200px;border-radius:50%;background:currentColor;opacity:.08}
.hero>div{flex:1;min-width:0;position:relative;z-index:1}
.hero h1{margin:0 0 8px;font-size:1.7rem}
.hero p{margin-bottom:16px}
.hero .btn{width:auto;margin:0;padding:0 24px;min-height:48px;background:var(--card);color:var(--green)}
.hero svg{flex:none;width:92px;height:92px}
.steam{animation:steam 2.6s ease-in-out infinite}
@media(max-width:359px){.hero svg{display:none}}
.cats button{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;min-height:100px;background:var(--card);border:1px solid var(--line);box-shadow:0 8px 24px #0000000d;color:var(--ink)}
.cats svg{width:34px;height:34px;color:var(--green)}

/* Tabs with icons */
.tab{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;font-size:.85rem;position:relative}
.tab svg{width:22px;height:22px}
.tab .badge{position:absolute;top:6px;left:calc(50% + 6px);margin:0}
.tabs{background:color-mix(in srgb,var(--card) 88%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}

/* Categories stay reachable while scrolling */
@media(max-width:1023px){#chips{position:sticky;top:env(safe-area-inset-top,0px);z-index:3;background:var(--bg);margin-top:0;padding:10px 0}}
#order{scroll-margin-top:12px}

/* Desktop hover */
@media(hover:hover){#list .item:hover,.cats button:hover{transform:translateY(-3px);box-shadow:0 14px 32px #0000001a}}

/* Motion */
main>section{animation:rise .3s ease-out}
.enter>*{animation:rise .35s ease-out backwards}
.enter>:nth-child(2){animation-delay:.05s}
.enter>:nth-child(3){animation-delay:.1s}
.enter>:nth-child(n+4){animation-delay:.15s}
.bump{animation:bump .3s ease-out}
dialog[open]{animation:sheet .3s cubic-bezier(.2,.8,.2,1)}
dialog[open]::backdrop{animation:fade .3s}
@keyframes rise{from{opacity:0;transform:translateY(12px)}}
@keyframes sheet{from{opacity:0;transform:translateY(40px)}}
@keyframes slide{from{transform:translateX(100%)}}
@keyframes fade{from{opacity:0}}
@keyframes bump{50%{transform:scale(1.12)}}
@keyframes steam{50%{opacity:.35;transform:translateY(-3px)}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}}

/* ---------- Scrolling lists and category bar ---------- */
#chipbar{display:flex;align-items:center;gap:6px;min-width:0;margin-bottom:6px}
#v-menu #chips{flex:1;min-width:0;flex-wrap:nowrap;margin:0;padding:8px 2px;position:static;background:none;scroll-behavior:smooth;scroll-snap-type:x proximity;overscroll-behavior-x:contain}
#chips .chip{scroll-snap-align:start;white-space:nowrap}
.arrow{flex:none;width:38px;height:38px;border-radius:50%;border:1px solid var(--line);background:var(--card);color:var(--green);font-size:1.3rem;line-height:1;box-shadow:0 4px 12px #0000001a}
.arrow:disabled{opacity:.3;cursor:default}
@media(max-width:1023px){#chipbar{position:sticky;top:env(safe-area-inset-top,0px);z-index:3;background:var(--bg)}}

#list,#olist{overflow-y:auto;max-height:max(280px,calc(100dvh - 230px));padding:4px 10px 4px 4px;margin:0 -4px 12px;align-content:start;grid-auto-rows:max-content;-webkit-overflow-scrolling:touch}
#list:focus-visible,#olist:focus-visible{outline-offset:-2px}
@media(min-width:1024px){#list{max-height:max(320px,calc(100dvh - 350px))}}

/* Scrollbars in the theme colour */
#list,#olist,#order,#chips,#filters{scrollbar-width:thin;scrollbar-color:var(--green) transparent}
@supports selector(::-webkit-scrollbar){
  #list,#olist,#order,#chips,#filters{scrollbar-width:auto;scrollbar-color:auto}
  #list::-webkit-scrollbar,#olist::-webkit-scrollbar,#order::-webkit-scrollbar{width:8px}
  #chips::-webkit-scrollbar,#filters::-webkit-scrollbar{height:5px}
  ::-webkit-scrollbar-track{background:var(--tint);border-radius:99px}
  ::-webkit-scrollbar-thumb{background:var(--green);border-radius:99px}
}

/* Soft fade where there is more to see */
#list,#olist{--top:0px;--bottom:0px;-webkit-mask-image:linear-gradient(transparent,#000 var(--top),#000 calc(100% - var(--bottom)),transparent);mask-image:linear-gradient(transparent,#000 var(--top),#000 calc(100% - var(--bottom)),transparent)}
.more-up{--top:28px!important}
.more-down{--bottom:36px!important}
@media(max-width:599px){
  #list .item{column-gap:12px;padding:14px}
  #list .info{flex-basis:112px}
  #list .ico{width:60px;height:60px}
}
@media(max-width:359px){.arrow{width:32px;height:32px}}

/* Hidden scrollbars: swipe, wheel and arrows still scroll */
#list,#olist,#order,#chips,#filters{scrollbar-width:none;-ms-overflow-style:none}
#list::-webkit-scrollbar,#olist::-webkit-scrollbar,#order::-webkit-scrollbar,#chips::-webkit-scrollbar,#filters::-webkit-scrollbar{display:none;width:0;height:0}
#list,#olist{padding-right:4px}

/* ---------- Touch and alignment ---------- */
button,input,label{touch-action:manipulation}
button{-webkit-user-select:none;user-select:none;-webkit-touch-callout:none;line-height:1.2}
input{-webkit-appearance:none;appearance:none}
input[type=color]{-webkit-appearance:auto;appearance:auto}
html:has(dialog[open]){overflow:hidden}
dialog{overscroll-behavior:contain}
.tabs{background:var(--card);-webkit-backdrop-filter:none;backdrop-filter:none}
#list,#olist{-webkit-mask-image:none;mask-image:none}

/* Every menu card uses the same grid */
#list .item{display:grid;grid-template-columns:auto minmax(0,1fr) auto;grid-template-areas:"ico info act";align-items:center;gap:12px}
#list .item.in{grid-template-areas:"ico info info" "cust cust act"}
#list .ico{grid-area:ico}
#list .info{grid-area:info}
#list .round,#list .step{grid-area:act;justify-self:end;margin:0}
#list .cust{grid-area:cust;justify-self:start;margin:0;min-height:46px}
.round,.step button{display:grid;place-items:center;padding:0;line-height:1}
.step button{width:42px;height:42px}
.line{display:grid;grid-template-columns:minmax(0,1fr) auto auto;gap:10px}
.line>strong{margin:0;min-width:62px;text-align:right;font-variant-numeric:tabular-nums}

/* Phones and tablets: one natural page scroll, no boxes scrolling inside it */
@media(max-width:1023px){
  #list,#olist{max-height:none;overflow:visible;padding:0;margin:0 0 12px}
}
@media(max-width:599px){
  .line{grid-template-columns:minmax(0,1fr) auto;row-gap:8px}
  .line>.info{grid-column:1;grid-row:1}
  .line>strong{grid-column:2;grid-row:1}
  .line>.step{grid-column:1/-1;grid-row:2;justify-self:end}
  .card{box-shadow:0 1px 3px #0000000f}
  h1{font-size:1.7rem}
}

/* Touch screens: swipe the categories, lighter effects */
@media(hover:none) and (pointer:coarse){
  .arrow{display:none}
  #chips{scroll-snap-type:none;scroll-behavior:auto}
  .enter>*,.steam,main>section{animation:none}
  button{transition:transform .08s}
}
.brand,.table{white-space:nowrap}
.brand{min-width:0;overflow:hidden;text-overflow:ellipsis}
.table{flex:none}
@media(max-width:379px){
  .bar{gap:8px}
  .logo{width:36px;height:36px;font-size:.75rem}
  .brand{font-size:1rem}
  .table{padding:6px 10px;font-size:.85rem}
  h1{font-size:1.45rem}
  #list .item{column-gap:10px;padding:12px}
  #list .ico{display:grid;width:46px;height:46px;border-radius:14px}
  #list .ico svg{width:26px;height:26px}
  #list .info{font-size:.95rem}
}
.float.show.away{display:none}

/* ---------- Navigation drawer ---------- */
.drawer{position:fixed;top:0;right:0;bottom:0;left:0;z-index:40;visibility:hidden;transition:visibility 0s .25s}
.drawer.open{visibility:visible;transition:none}
.drawer-shade{position:absolute;top:0;right:0;bottom:0;left:0;background:#0a120e99;opacity:0;transition:opacity .25s;touch-action:none}
.drawer-panel{position:absolute;top:0;right:0;bottom:0;width:80%;max-width:320px;overflow-y:auto;overscroll-behavior:contain;background:var(--bg);border-radius:22px 0 0 22px;padding:calc(16px + env(safe-area-inset-top,0px)) max(16px,env(safe-area-inset-right,0px)) calc(16px + env(safe-area-inset-bottom,0px)) 16px;transform:translateX(100%);transition:transform .25s ease-out}
.drawer.open .drawer-shade{opacity:1}
.drawer.open .drawer-panel{transform:none}
html.locked,html.locked body{overflow:hidden}
.burger{width:46px;height:46px;cursor:pointer}
.burger svg,.burger{pointer-events:auto}

/* Header stays on screen on phones and tablets */
@media(max-width:1023px){
  .app{padding-top:0}
  .bar{position:sticky;top:env(safe-area-inset-top,0px);z-index:6;background:var(--bg);padding:10px 0;min-height:66px}
  #chipbar{top:calc(env(safe-area-inset-top,0px) + 66px)}
  #order{scroll-margin-top:140px}
}

/* ---------- Tabs wrap; only the items under them scroll ---------- */
#chips,#filters,#v-menu #chips{flex-wrap:wrap;overflow:visible}
#chipbar{position:static;flex-wrap:nowrap}
.scrollbox{position:relative;min-width:0;margin-bottom:12px}
#list,#olist{overflow-y:auto;max-height:max(240px,calc(100dvh - 210px));margin:0;padding:2px 18px 2px 0}
@media(min-width:1024px){#list{max-height:max(320px,calc(100dvh - 350px))}}
.vtrack{position:absolute;top:2px;right:0;bottom:2px;width:14px;cursor:pointer;touch-action:none}
.vtrack::before{content:"";position:absolute;top:0;bottom:0;right:2px;width:6px;border-radius:99px;background:var(--tint)}
.vtrack i{position:absolute;right:2px;width:6px;border-radius:99px;background:var(--green)}
/* No visible scrollbar on the item lists */
.vtrack{display:none}
#list,#olist{padding-right:0;scrollbar-width:none}

/* ---------- Borderless header ---------- */
.bar .burger{border:0;background:var(--tint);color:var(--green)}
.burger{padding:0}
.burger svg{display:block}
.bar::after{content:"";position:absolute;left:0;right:0;top:100%;height:12px;background:linear-gradient(var(--bg),transparent);pointer-events:none}
@media(max-width:1023px){
  .bar{margin:0 -12px;padding-left:12px;padding-right:12px}
}
@media(min-width:1024px){
  .bar{position:fixed;top:0;left:0;right:0;z-index:4;height:calc(72px + env(safe-area-inset-top,0px));padding:env(safe-area-inset-top,0px) max(32px,calc((100% - 1216px) / 2)) 0;background:var(--bg)}
  .tabs{left:50%;right:auto;top:env(safe-area-inset-top,0px);width:360px;transform:translateX(-50%);padding:10px 0 0;background:transparent;border:0;gap:6px}
  .tab{flex-direction:row;gap:8px;min-height:52px;border-radius:99px;font-size:.95rem}
  .tab[aria-current=page]{box-shadow:none;background:var(--tint)}
  .tab .badge{position:static}
}
.ico{overflow:hidden}
.ico img{width:100%;height:100%;object-fit:cover;display:block}
.subtabs .chip{flex:1;min-width:0;padding:10px 4px}
#curlist,#langlist{margin:12px 0 4px}

/* Category tabs: one row, swipe sideways, no scrollbar */
#v-menu #chips,#filters{flex-wrap:nowrap;overflow-x:auto;overflow-y:hidden;scrollbar-width:none;overscroll-behavior-x:contain;-webkit-overflow-scrolling:touch}
#v-menu #chips::-webkit-scrollbar,#filters::-webkit-scrollbar{display:none}
</style>
</head>
<body>

<main class="app">
  <header class="bar">
    <div class="logo" aria-hidden="true">O&amp;B</div>
    <span class="brand">Oak &amp; Bean</span>
    <span class="table">Table <span class="tbl">--</span></span>
    <button class="burger" id="burger" type="button" aria-label="Open navigation" aria-haspopup="dialog" aria-controls="drawer">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M4 7h16M4 12h16M4 17h16"/></svg>
    </button>
  </header>

  <section id="v-home">
    <div class="hero">
      <div>
        <h1>Welcome to Oak &amp; Bean</h1>
        <p>Order from your table and pay at the counter.</p>
        <button class="btn" data-tab="menu">Browse the menu</button>
      </div>
      <svg viewBox="0 0 96 96" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path class="steam" d="M34 28c-6-7 6-10 0-18M50 28c-6-7 6-10 0-18"/>
        <path d="M16 40h52v18a22 22 0 0 1-22 22h-8a22 22 0 0 1-22-22zM68 46h5a10 10 0 0 1 0 20h-7M14 88h60"/>
      </svg>
    </div>
    <div id="home-active"></div>
    <div class="cats" id="home-cats"></div>
    <section class="card">
      <h2>How to order</h2>
      <ol class="steps">
        <li>Add items from the menu.</li>
        <li>Check your order, then scan the QR code on your table.</li>
        <li>Confirm, and pay at the counter.</li>
      </ol>
    </section>
  </section>

  <section id="v-menu" hidden>
    <h1>What can we get you?</h1>
    <input id="q" type="search" placeholder="Search the menu" aria-label="Search the menu" autocomplete="off">
    <div id="chipbar">
      <div class="chips" id="chips" role="group" aria-label="Menu categories"></div>
    </div>
    <div class="scrollbox"><div id="list" tabindex="0" role="region" aria-label="Menu items"></div><div class="vtrack" data-for="list" aria-hidden="true"><i></i></div></div>
    <section class="card" id="order">
      <h2>Your order</h2>
      <div id="lines"></div>
      <div id="sums"></div>
      <button class="btn" id="place">Place order</button>
    </section>
  </section>

  <section id="v-orders" hidden>
    <h1>My orders</h1>
    <p class="sub">Everything ordered from this device. No account needed.</p>
    <div class="chips" id="filters"></div>
    <div class="scrollbox"><div id="olist" tabindex="0" role="region" aria-label="Your orders"></div><div class="vtrack" data-for="olist" aria-hidden="true"><i></i></div></div>
  </section>

  <section id="v-acct" hidden>
    <h1>Account</h1>
    <div id="acct"></div>
  </section>

  <section id="v-settings" hidden>
    <h1>Settings</h1>
    <div class="seg subtabs" role="group" aria-label="Settings sections">
      <button type="button" class="chip" data-sub="theme" aria-pressed="true">Theme</button>
      <button type="button" class="chip" data-sub="cur" aria-pressed="false">Currency</button>
      <button type="button" class="chip" data-sub="lang" aria-pressed="false">Language</button>
    </div>
    <div id="sub-theme">
    <div class="card">
      <h2>Change theme</h2>
      <p class="muted">Your choice is saved on this device.</p>

      <h3>Appearance</h3>
      <div class="seg" id="modes" role="group" aria-label="Appearance"></div>

      <h3>Colour theme</h3>
      <div class="swatches" id="swatches" role="group" aria-label="Colour theme"></div>

      <h3>Make your own</h3>
      <label class="pick">Main colour <input type="color" id="custom"></label>
      <label class="pick">Background colour <input type="color" id="custombg"></label>
      <small>Colours are adjusted if needed so text stays readable. The background colour applies in light mode.</small>

      <button class="btn sec" id="reset" type="button">Reset to green and white</button>
    </div>
    </div>
    <div class="card" id="sub-cur" hidden>
      <h2>Currency</h2>
      <p class="muted">Other currencies are approximate. You pay in US dollars at the counter.</p>
      <div id="curlist"></div>
      <small>Rates checked in December 2026. They do not update automatically.</small>
    </div>
    <div class="card" id="sub-lang" hidden>
      <h2>Language</h2>
      <p class="muted">Item names and descriptions stay as the café wrote them.</p>
      <div id="langlist"></div>
    </div>
  </section>
</main>

<button class="float" id="float"></button>

<nav class="tabs" aria-label="Main">
  <button class="tab" data-tab="home" aria-current="page"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 11l9-8 9 8M5 10v10h5v-6h4v6h5V10"/></svg>Home</button>
  <button class="tab" data-tab="menu"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 9h12v5a5 5 0 0 1-5 5h-2a5 5 0 0 1-5-5zM17 11h1.5a2.5 2.5 0 0 1 0 5H17M9 3v2M13 3v2"/></svg>Menu<span class="badge" id="cartbadge" hidden></span></button>
  <button class="tab" data-tab="orders"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 3h12v18l-3-2-3 2-3-2-3 2zM9 8h6M9 12h6"/></svg>Orders<span class="badge" id="badge" hidden></span></button>
</nav>

<div class="drawer" id="drawer">
  <div class="drawer-shade" data-shut="1"></div>
  <div class="drawer-panel" role="dialog" aria-modal="true" aria-label="Navigation">
    <div class="drawer-head"><h2>More</h2><button class="burger" id="shut" type="button" data-shut="1" aria-label="Close navigation">&#10005;</button></div>
    <nav aria-label="More">
      <ul>
        <li><button type="button" data-tab="settings">Settings</button></li>
        <li><button type="button" data-tab="acct">Account</button></li>
      </ul>
    </nav>
  </div>
</div>

<dialog id="opt" aria-labelledby="oth">
  <h2 id="oth"></h2>
  <p class="sub" id="osub"></p>
  <div id="obody"></div>
  <label class="note-label" for="onote">Note for this item (optional)</label>
  <input id="onote" type="text" maxlength="100" placeholder="e.g. less foam, please" autocomplete="off">
  <small>For allergies, please also tell our staff.</small>
  <button class="btn" data-close="opt" id="odone">Done</button>
</dialog>

<dialog id="confirm" aria-labelledby="ch">
  <h2 id="ch">Confirm your order</h2>
  <p class="sub">Check your items, then scan the QR code on your current table.</p>
  <div class="card" id="clines"></div>
  <label for="cname">Your name (optional)</label>
  <input id="cname" autocomplete="name">
  <button class="btn" id="next">Continue</button>
  <button class="btn sec" data-close="confirm">Back to my order</button>
</dialog>

<dialog id="warn" aria-labelledby="wh">
  <h2 id="wh">Before you send</h2>
  <p class="warn">Once sent, your order goes straight to the kitchen and <b>cannot be changed or cancelled</b> here. Please check your items, sugar and extras, and tell our staff about any allergies. Payment is at the counter.</p>
  <div class="card" id="wbody"></div>
  <button class="btn" id="wyes">Yes, place my order</button>
  <button class="btn sec" id="wback">Go back and check</button>
</dialog>

<dialog id="scan" aria-labelledby="scanTitle">
  <h2 id="scanTitle">Scan your table QR code</h2>
  <p class="sub">Scan the QR code on the table where you are sitting. This is required for every order.</p>
  <div id="qr-reader" style="width:100%;margin:12px 0"></div>
  <p class="err" id="scanErr" role="alert"></p>
  <button class="btn sec" id="scanCancel" type="button">Cancel</button>
</dialog>

<div class="toast" id="toast" role="status"></div>

<script defer src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

<script>
(function(){

var TAX=.08;
var CATS=["Coffee","Cold drinks","Bakery","Brunch"];

var MENU=[
["flat",0,"Flat white","Double espresso, silky steamed milk",450,"sugar shot"],
["capp",0,"Cappuccino","Espresso with thick milk foam",450,"sugar shot"],
["moch",0,"Mocha","Espresso, dark chocolate, steamed milk",500,"sugar shot"],
["amer",0,"Americano","Espresso topped with hot water",375,"sugar shot"],
["espr",0,"Espresso","A single short, strong shot",300,"sugar shot"],
["dopp",0,"Doppio","A double shot of espresso",350,"sugar"],
["rist",0,"Ristretto","A shorter, more concentrated shot",325,"sugar shot"],
["lung",0,"Lungo","A longer pull with more water",350,"sugar shot"],
["macc",0,"Macchiato","Espresso marked with milk foam",375,"sugar shot"],
["cort",0,"Cortado","Espresso with an equal splash of warm milk",400,"sugar shot"],
["latt",0,"Caffè latte","Espresso with plenty of steamed milk",475,"sugar shot"],
["vanl",0,"Vanilla latte","Latte with vanilla syrup",525,"sugar shot"],
["carl",0,"Caramel latte","Latte with caramel syrup",525,"sugar shot"],
["hazl",0,"Hazelnut latte","Latte with hazelnut syrup",525,"sugar shot"],
["cmac",0,"Caramel macchiato","Vanilla milk, espresso and caramel drizzle",550,"sugar shot"],
["wmoc",0,"White mocha","Espresso, white chocolate, steamed milk",550,"sugar shot"],
["breve",0,"Caffè breve","Espresso with steamed half-and-half",500,"sugar shot"],
["vien",0,"Vienna coffee","Espresso topped with whipped cream",450,"sugar shot"],
["redy",0,"Red eye","Filter coffee with a shot of espresso",425,"sugar shot"],
["filt",0,"Filter coffee","Freshly brewed drip coffee",325,"sugar"],
["affo",0,"Affogato","Espresso poured over vanilla ice cream",550,"shot"],
["iame",0,"Iced Americano","Espresso and cold water over ice",400,"sugar shot ice"],
["iced",1,"Iced latte","Espresso over ice with cold milk",525,"sugar shot ice"],
["cold",1,"Cold brew","Steeped for 18 hours, served over ice",500,"sugar ice"],
["lemo",1,"Fresh lemonade","Squeezed to order, lightly sweet",400,"sugar ice"],
["croi",2,"Butter croissant","Flaky, baked this morning",375,"warm butter"],
["bana",2,"Banana bread","Toasted, served with salted butter",400,"butter"],
["muff",2,"Blueberry muffin","Soft crumb with an oat topping",350,"warm butter"],
["avoc",3,"Avocado toast","Sourdough, smashed avocado, chilli",950,"egg nochilli"],
["eggs",3,"Eggs on sourdough","Two poached eggs, herb butter",1000,"egg side"],
["gran",3,"Granola bowl","Yoghurt, seasonal fruit, honey",800,"honey"]
].map(function(a){
  return{id:a[0],cat:CATS[a[1]],name:a[2],desc:a[3],p:a[4],opts:a[5].split(" ")};
});

var O={
sugar:["Add sugar",0],
shot:["Extra shot",75],
ice:["Extra ice",0],
warm:["Warm it up",0],
butter:["Extra butter",50],
egg:["Extra egg",150],
side:["Chilli sauce on the side",0],
nochilli:["No chilli",0],
honey:["Extra honey",0]
};

var ICON={
"Coffee":'<path d="M5 9h12v5a5 5 0 0 1-5 5h-2a5 5 0 0 1-5-5V9z"/><path d="M17 11h1.5a2.5 2.5 0 0 1 0 5H17M9 3v2M13 3v2"/>',
"Cold drinks":'<path d="M6 5h12l-1.4 14.2a1.5 1.5 0 0 1-1.5 1.3H8.9a1.5 1.5 0 0 1-1.5-1.3L6 5zM6.4 10h11.2M14 2l-1 3"/>',
"Bakery":'<path d="M3 14c0-4 4-7 9-7s9 3 9 7c0 1.5-1 2.5-2.5 2.5h-13C4 16.5 3 15.5 3 14zM8 8.5l1.5 7M12 7.5v9M16 8.5l-1.5 7"/>',
"Brunch":'<circle cx="12" cy="12" r="8"/><circle cx="12" cy="12" r="3.5"/>'
};

var $=function(s){return document.querySelector(s)};
/* code: name, symbol, units per 1 US dollar (checked December 2026) */
var CURRENCIES={USD:["US dollar","$",1],NPR:["Nepalese rupee","Rs ",147.65],INR:["Indian rupee","₹",92.2],EUR:["Euro","€",0.93],GBP:["British pound","£",0.777],AUD:["Australian dollar","A$",1.542]};
var currency="USD",lang="en";
var money=function(c){var r=CURRENCIES[currency];return r[1]+(c/100*r[2]).toFixed(2)};
function approx(){return currency==="USD"?"":'<small class="approx">Other currencies are approximate. You pay in US dollars at the counter.</small>'}
function locale(){return lang==="ne"?"ne-NP":lang==="hi"?"hi-IN":[]}
var esc=function(s){
  return String(s).replace(/[&<>"]/g,function(c){
    return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c];
  });
};
var plural=function(n,w){return n+" "+(w||"item")+(n===1?"":"s")};

function load(k,d){
  try{
    var v=localStorage.getItem(k);
    return v?JSON.parse(v):d;
  }catch(e){return d}
}
function save(k,v){
  try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}
}

/* Menu saved by the staff page (oak-and-bean-admin.html) */
function loadMenu(){
  var d=load("ob_menu_v1",null);
  if(!d||!Array.isArray(d.cats)||!d.cats.length||!Array.isArray(d.items))return;
  CATS=d.cats.map(String);
  MENU=d.items.filter(function(m){return m&&/^[a-z0-9]+$/i.test(m.id)&&CATS.indexOf(m.cat)>-1}).map(function(m){
    return{id:m.id,cat:m.cat,name:String(m.name),desc:String(m.desc||""),p:Math.max(0,Math.round(+m.p)||0),
      img:/^data:image\/jpeg;base64,[A-Za-z0-9+\/=]+$/.test(m.img||"")?m.img:"",
      opts:(m.opts||[]).filter(function(k){return O.hasOwnProperty(k)})};
  });
}
loadMenu();

var orders=load("ob_orders_v1",[]);
var accounts=load("ob_accounts_v1",{});
var session=load("ob_session_v1",null);

var cart={},mods={},cat=CATS[0],query="",tab="home",filter="all",mode="login",authErr="";
var STEPS=["Received","Preparing","Ready","Served"];

/*
  TABLE QR URL FORMAT:

  https://www.democafe.com/table?=12
  https://www.democafe.com/table?=5
  https://www.democafe.com/table?=20

  The table number is the value after ?=.
*/

// Extract the table number from the QR URL.
function getValidTableNumber(decoded){
  var value=String(decoded||"").trim();

  try{
    var u=new URL(value);

    // Require the /table route.
    if(u.pathname.replace(/\/+$/,"")!=="/table"){
      return null;
    }

    // Read the empty query parameter: ?=12
    var table=u.searchParams.get("");

    // Only accept positive numeric table numbers, up to 6 digits.
    if(!table || !/^[1-9]\d{0,5}$/.test(table)){
      return null;
    }

    return table;

  }catch(e){
    return null;
  }
}

// Read the table number from the URL that opened this page.
var tb=getValidTableNumber(window.location.href);

// Display the table number in the header.
function updateTableDisplay(table){
  tb=table;

  document.querySelectorAll(".tbl").forEach(function(e){
    e.textContent=table || "--";
  });
}

// Initial header update from the incoming QR URL.
updateTableDisplay(tb);

var orderTable=null;
var qrScanner=null;
var scanBusy=false;

function byId(id){
  return MENU.filter(function(m){return m.id===id})[0];
}
function picked(m){
  var o=mods[m.id]||{};
  return m.opts.filter(function(k){return o[k]});
}
function up(m){
  return picked(m).reduce(function(s,k){return s+O[k][1]},m.p);
}
function optText(m){
  return picked(m).map(function(k){return O[k][0]}).join(", ");
}
function noteText(id){
  return((mods[id]||{}).note||"").trim();
}
function noteHtml(n){
  return n?'<small class="note">Note: '+esc(n)+'</small>':"";
}
function inCart(){
  return MENU.filter(function(m){return cart[m.id]});
}
function totals(){
  var n=0,s=0;
  inCart().forEach(function(m){
    n+=cart[m.id];
    s+=cart[m.id]*up(m);
  });
  var x=Math.round(s*TAX);
  return{n:n,sub:s,tax:x,tot:s+x};
}
function mine(){
  var me=session?session.email:null;
  return orders.filter(function(o){
    return(o.acct||null)===me;
  }).sort(function(a,b){return b.ts-a.ts});
}
function row(a,b,cls){
  return '<div class="r '+(cls||"")+'"><span>'+a+'</span><span>'+b+'</span></div>';
}
function toast(msg){
  var t=$("#toast");
  t.textContent=msg;
  t.classList.add("show");
  clearTimeout(toast.t);
  toast.t=setTimeout(function(){t.classList.remove("show")},3000);
}
function stepper(id,q){
  return '<div class="step"><button data-act="dec" data-id="'+id+'" aria-label="Remove one">&minus;</button><span>'+q+'</span><button data-act="inc" data-id="'+id+'" aria-label="Add one">+</button></div>';
}
function chips(list,attr,sel){
  return list.map(function(f){
    return '<button class="chip" data-'+attr+'="'+esc(f[0])+'" aria-pressed="'+(sel===f[0])+'">'+esc(f[1])+'</button>';
  }).join("");
}

function replay(el,cls){
  if(!el)return;
  el.classList.remove(cls);
  void el.offsetWidth;
  el.classList.add(cls);
}
function updateScroll(){
  ["#list","#olist"].forEach(function(sel){
    var el=$(sel);
    el.classList.toggle("more-up",el.scrollTop>4);
    el.classList.toggle("more-down",el.scrollHeight-el.clientHeight-el.scrollTop>4);
  });
  document.querySelectorAll(".vtrack").forEach(function(t){
    var el=$("#"+t.dataset.for),max=el.scrollHeight-el.clientHeight;
    t.hidden=max<=4;
    if(t.hidden)return;
    var h=t.clientHeight,th=Math.max(36,h*el.clientHeight/el.scrollHeight),i=t.firstChild;
    i.style.height=th+"px";
    i.style.top=(h-th)*Math.min(1,el.scrollTop/max)+"px";
  });
}
/* Keeps the selected category in view without moving the page. */
function centreChip(){
  var c=$("#chips"),on=c.querySelector('[aria-pressed="true"]');
  if(!on)return;
  var a=on.getBoundingClientRect(),b=c.getBoundingClientRect();
  c.scrollLeft+=a.left-b.left-(b.width-a.width)/2;
}
function renderMenu(){
  var q=query.trim().toLowerCase();

  var bar=$("#chips"),x=bar.scrollLeft;
  bar.innerHTML=chips(CATS.map(function(c){return[c,c]}),"cat",q?"":cat);
  bar.scrollLeft=x;

  var rows=MENU.filter(function(m){
    return q?(m.name+" "+m.desc+" "+m.cat).toLowerCase().indexOf(q)>-1:m.cat===cat;
  });

  $("#list").innerHTML=rows.map(function(m){
    var n=cart[m.id]||0,t=optText(m);

    return '<article class="card item'+(n?" in":"")+'"><div class="ico">'+(m.img?'<img src="'+m.img+'" alt="" loading="lazy">':'<svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">'+(ICON[m.cat]||ICON["Coffee"])+'</svg>')+'</div><div class="info"><b>'+esc(m.name)+'</b><p>'+esc(m.desc)+'</p><strong>'+money(up(m))+'</strong>'+
    (n?(t?'<p>✓ '+t+'</p>':'')+noteHtml(noteText(m.id)):'')+'</div>'+
    (n?'<button class="cust" data-cust="'+m.id+'">Customise</button>':'')+
    (n?stepper(m.id,n):'<button class="round" data-act="inc" data-id="'+m.id+'" aria-label="Add '+esc(m.name)+'">+</button>')+'</article>';
  }).join("")||'<p class="sub">Nothing matches. Try a shorter word, like “latte”.</p>';

  var T=totals();

  $("#lines").innerHTML=inCart().map(function(m){
    var t=optText(m);
    return '<div class="line"><div class="info"><b>'+esc(m.name)+'</b><small>'+money(up(m))+' each'+(t?" · "+t:"")+'</small>'+noteHtml(noteText(m.id))+'</div>'+stepper(m.id,cart[m.id])+'<strong>'+money(cart[m.id]*up(m))+'</strong></div>';
  }).join("")||'<p class="sub">Your cup is empty. Tap + to add something.</p>';

  $("#sums").innerHTML=row("Subtotal",money(T.sub))+row("Tax (8%)",money(T.tax))+row("Total",money(T.tot),"t")+approx();

  $("#place").disabled=!T.n;
  $("#place").textContent="Place order · "+money(T.tot);

  $("#cartbadge").textContent=T.n;
  $("#cartbadge").hidden=!T.n;

  $("#float").classList.toggle("show",T.n>0&&tab==="menu");
  $("#float").innerHTML="<span>"+plural(T.n)+"</span><span>View order · "+money(T.tot)+"</span>";
  updateScroll();
}

function renderOpt(id){
  var m=byId(id),o=mods[id]||{};

  $("#obody").innerHTML=m.opts.map(function(k){
    var on=!!o[k];
    return '<button class="opt" aria-pressed="'+on+'" data-ok="'+k+'" data-oid="'+id+'"><span>'+(on?"☑":"☐")+" "+O[k][0]+'</span><span>'+(O[k][1]?"+"+money(O[k][1]):"Free")+'</span></button>';
  }).join("");

  $("#odone").textContent="Done · "+money(up(m))+" each";
}
function openOpt(id){
  var n=cart[id]||0;
  $("#oth").textContent=byId(id).name;
  $("#osub").textContent="Tap what you’d like."+(n>1?" This applies to all "+n+" in your order.":"");
  renderOpt(id);
  $("#onote").value=(mods[id]||{}).note||"";
  $("#onote").dataset.id=id;
  $("#opt").showModal();
}

function renderBadge(){
  var n=mine().filter(function(o){return(o.status||0)<3}).length;
  $("#badge").textContent=n;
  $("#badge").hidden=!n;
}

function renderOrders(){
  var list=mine(),isAct=function(o){return(o.status||0)<3},act=list.filter(isAct).length;

  $("#filters").innerHTML=chips([
    ["all","All ("+list.length+")"],
    ["active","Active Order ("+act+")"],
    ["past","Past Order ("+(list.length-act)+")"]
  ],"f",filter);

  $("#olist").innerHTML=list.filter(function(o){
    return filter==="all"||(filter==="active"?isAct(o):!isAct(o));
  }).map(function(o){
    var when=new Date(o.ts).toLocaleString(locale(),{
      weekday:"short",day:"numeric",month:"short",year:"numeric",
      hour:"numeric",minute:"2-digit",second:"2-digit"
    });

    return '<article class="card">'+row("<b>Order #"+o.id+"</b>","<b>"+STEPS[o.status||0]+"</b>")+'<small>'+when+' · Table '+esc(o.table)+(o.name?" · "+esc(o.name):"")+'</small>'+
    o.items.map(function(i){
      return row(i.q+" × "+esc(i.name)+(i.o?"<br><small>"+esc(i.o)+"</small>":"")+noteHtml(i.note),money(i.q*i.p));
    }).join("")+row("Total",money(o.tot),"t")+approx()+'</article>';
  }).join("")||'<p class="sub">No orders to show.</p><button class="btn" data-tab="menu">Browse the menu</button>';
  updateScroll();

  renderBadge();
}

function renderHome(){
  var active=mine().filter(function(o){return(o.status||0)<3})[0];
  $("#home-active").innerHTML=active?'<div class="card">'+row("<b>Order #"+active.id+"</b>","<b>"+STEPS[active.status||0]+"</b>")+'<button class="btn sec" data-tab="orders">View my orders</button></div>':"";
  $("#home-cats").innerHTML=CATS.map(function(c){
    return '<button type="button" data-go="'+esc(c)+'"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">'+(ICON[c]||ICON["Coffee"])+'</svg>'+esc(c)+'</button>';
  }).join("");
}

function renderAcct(){
  var h;

  if(session){
    var list=mine();
    var spent=list.reduce(function(s,o){return s+o.tot},0);
    var nm=session.name||session.email.split("@")[0];

    h='<div class="card item"><div class="av">'+esc(nm.charAt(0).toUpperCase())+'</div><div class="info"><b>'+esc(nm)+'</b><p>'+esc(session.email)+'</p></div></div><div class="card">'+row("Orders",list.length)+row("Spent",money(spent))+'</div><button class="btn" data-tab="orders">View my orders</button><button class="btn sec" data-logout="1">Log out</button>';
  }else{
    var su=mode==="signup";

    h='<p class="sub">Optional. An account keeps your order history on this device. You can always order as a guest.</p><form class="card" id="aform" novalidate><div class="seg">'+
    ["login","signup"].map(function(x){
      return '<button type="button" class="chip" data-m="'+x+'" aria-pressed="'+(mode===x)+'">'+(x==="login"?"Log in":"Sign up")+'</button>';
    }).join("")+'</div>'+
    (su?'<label for="aname">Name (optional)</label><input id="aname" autocomplete="name">':'')+
    '<label for="aemail">Email</label><input id="aemail" type="email" autocomplete="email"><label for="apw">Password</label><input id="apw" type="password" placeholder="At least 6 characters" autocomplete="'+(su?"new":"current")+'-password"><p class="err" id="aerr" role="alert">'+authErr+'</p><button class="btn" type="submit">'+(su?"Create account":"Log in")+'</button><button class="btn sec" type="button" data-tab="menu">Continue as guest</button></form>';
  }

  $("#acct").innerHTML=h;
}

function hash(s){
  if(window.crypto&&crypto.subtle){
    return crypto.subtle.digest("SHA-256",new TextEncoder().encode(s)).then(function(b){
      return Array.from(new Uint8Array(b),function(x){
        return("0"+x.toString(16)).slice(-2);
      }).join("");
    });
  }
  return Promise.resolve(btoa(unescape(encodeURIComponent(s))));
}

function signIn(email,name){
  session={email:email,name:name};
  save("ob_session_v1",session);

  orders.forEach(function(o){
    if(!o.acct)o.acct=email;
  });

  save("ob_orders_v1",orders);
  authErr="";
  renderAcct();
  renderBadge();
  toast("Welcome, "+name);
}

function setDrawer(open){
  $("#drawer").classList.toggle("open",open);
  document.documentElement.classList.toggle("locked",open);
  $("#burger").setAttribute("aria-expanded",String(open));
  [".app",".tabs","#float"].forEach(function(sel){$(sel).inert=open});
}
function openDrawer(){
  setDrawer(true);
  setTimeout(function(){$("#shut").focus({preventScroll:true})},50);
}
function closeDrawer(refocus){
  if(!$("#drawer").classList.contains("open"))return;
  setDrawer(false);
  if(refocus)$("#burger").focus({preventScroll:true});
}

function show(t){
  tab=t;

  ["home","menu","orders","acct","settings"].forEach(function(v){
    $("#v-"+v).hidden=v!==t;
  });

  document.querySelectorAll(".tab,#drawer li button").forEach(function(b){
    if(b.dataset.tab===t)b.setAttribute("aria-current","page");
    else b.removeAttribute("aria-current");
  });

  closeDrawer();
  if(t==="home")renderHome();
  if(t==="orders")renderOrders();
  if(t==="acct"){authErr="";renderAcct()}
  if(t==="settings")renderSettings();

  renderMenu();
  replay($("#list"),"enter");
  $("#list").scrollTop=0;
  $("#olist").scrollTop=0;
  centreChip();
  updateScroll();
  scrollTo({top:0,behavior:"instant"});
}

document.addEventListener("click",function(e){
  var b=e.target.closest("button");
  if(!b)return;

  var d=b.dataset;

  if(d.cust)openOpt(d.cust);

  else if(d.ok){
    var o=mods[d.oid]||(mods[d.oid]={});
    o[d.ok]=!o[d.ok];
    renderOpt(d.oid);
    renderMenu();
    $('#obody [data-ok="'+d.ok+'"]').focus();
  }

  else if(d.close)$("#"+d.close).close();

  else if(d.act){
    cart[d.id]=Math.max(0,(cart[d.id]||0)+(d.act==="inc"?1:-1));

    if(!cart[d.id]){
      delete cart[d.id];
      delete mods[d.id];
    }

    renderMenu();
    replay($("#float"),"bump");
    replay($("#cartbadge"),"bump");
    document.querySelectorAll('[data-act="inc"][data-id="'+d.id+'"]').forEach(function(x){
      replay(x.parentNode.querySelector("span"),"bump");
    });
    if(d.act==="inc"&&cart[d.id]===1)toast(byId(d.id).name+" added");

    var f=$('[data-act="'+d.act+'"][data-id="'+d.id+'"]')||$('[data-act="inc"][data-id="'+d.id+'"]');
    if(f)f.focus();
  }

  else if(d.cat){
    cat=d.cat;
    query="";
    $("#q").value="";
    renderMenu();
    replay($("#list"),"enter");
    $("#list").scrollTop=0;
    centreChip();
    var sel=$('#chips [aria-pressed="true"]');
    if(sel)sel.focus({preventScroll:true});
  }

  else if(d.tab)show(d.tab);
  else if(d.sub)showSub(d.sub);
  else if(d.cur){currency=d.cur;save("ob_currency_v1",currency);refreshAll();$('[data-cur="'+d.cur+'"]').focus({preventScroll:true})}
  else if(d.lang){lang=d.lang;save("ob_lang_v1",lang);refreshAll();translate(document.body);$('[data-lang="'+d.lang+'"]').focus({preventScroll:true})}
  else if(d.go){cat=d.go;query="";$("#q").value="";show("menu")}
  else if(d.preset){var t=THEMES[d.preset];setTheme({p:t[1],bg:t[2]});$('[data-preset="'+d.preset+'"]').focus()}
  else if(d.look!==undefined){setTheme({mode:d.look});$('[data-look="'+d.look+'"]').focus()}
  else if(d.f){filter=d.f;$("#olist").scrollTop=0;renderOrders()}
  else if(d.m){mode=d.m;authErr="";renderAcct()}

  else if(d.logout){
    session=null;
    save("ob_session_v1",null);
    renderAcct();
    renderBadge();
    toast("Logged out");
  }
});

["#list","#olist","#chips"].forEach(function(sel){
  $(sel).addEventListener("scroll",function(){
    if(updateScroll.wait)return;
    updateScroll.wait=requestAnimationFrame(function(){updateScroll.wait=0;updateScroll()});
  },{passive:true});
});
window.addEventListener("resize",updateScroll);

/* Drag or tap an item scrollbar */
document.querySelectorAll(".vtrack").forEach(function(t){
  function drag(e){
    var el=$("#"+t.dataset.for),r=t.getBoundingClientRect(),th=t.firstChild.offsetHeight;
    var f=Math.max(0,Math.min(1,(e.clientY-r.top-th/2)/(r.height-th)));
    el.scrollTop=f*(el.scrollHeight-el.clientHeight);
  }
  t.addEventListener("pointerdown",function(e){t.setPointerCapture(e.pointerId);drag(e)});
  t.addEventListener("pointermove",function(e){if(t.hasPointerCapture(e.pointerId))drag(e)});
});


/* Hide the floating cart bar once the real order button is on screen */
if(window.IntersectionObserver){
  new IntersectionObserver(function(entries){
    $("#float").classList.toggle("away",entries[entries.length-1].isIntersecting);
  },{rootMargin:"0px 0px -70px 0px"}).observe($("#place"));
}

$("#burger").setAttribute("aria-expanded","false");
$("#burger").addEventListener("click",openDrawer);
$("#drawer").addEventListener("click",function(e){
  if(e.target.closest("[data-shut]"))closeDrawer(e.detail===0);
});
document.addEventListener("keydown",function(e){
  if(e.key==="Escape"&&$("#drawer").classList.contains("open"))closeDrawer(true);
});

$("#q").addEventListener("input",function(e){
  query=e.target.value;
  $("#list").scrollTop=0;
  renderMenu();
});

$("#float").addEventListener("click",function(){
  $("#order").scrollIntoView({behavior:"smooth"});
});

["opt","confirm","warn","scan"].forEach(function(id){
  $("#"+id).addEventListener("click",function(e){
    if(e.target===this)this.close();
  });
});

$("#place").addEventListener("click",function(){
  var T=totals();
  if(!T.n)return;

  $("#clines").innerHTML=inCart().map(function(m){
    var t=optText(m);
    return row(cart[m.id]+" × "+esc(m.name)+(t?"<br><small>"+t+"</small>":"")+noteHtml(noteText(m.id)),money(cart[m.id]*up(m)));
  }).join("")+row("Total incl. tax",money(T.tot),"t")+approx();

  $("#cname").value=session&&session.name?session.name:"";
  $("#confirm").showModal();
});

function stopScanner(){
  if(qrScanner){
    var old=qrScanner;
    qrScanner=null;
    old.stop().catch(function(){}).finally(function(){
      old.clear();
    });
  }
  scanBusy=false;
}

function openTableScanner(){
  $("#scanErr").textContent="";
  $("#scan").showModal();

  if(!window.Html5Qrcode){
    $("#scanErr").textContent="QR scanner could not load. Check your internet connection and reload the page.";
    return;
  }

  qrScanner=new Html5Qrcode("qr-reader");

  qrScanner.start(
    {facingMode:"environment"},
    {fps:10,qrbox:function(w,h){
      var side=Math.max(50,Math.floor(Math.min(w,h)*.7));
      return{width:side,height:side};
    }},

    function(decoded){

      if(scanBusy)return;
      scanBusy=true;

      // Read the table number from the scanned QR URL.
      var table=getValidTableNumber(decoded);

      if(!table){
        scanBusy=false;
        $("#scanErr").textContent="Invalid QR code. Scan an Oak & Bean table URL, such as https://www.democafe.com/table?=12";
        return;
      }

      // The scanned QR is the final source of the table number.
      orderTable=table;

      // Update the page header using the scanned table number.
      updateTableDisplay(table);

      stopScanner();
      $("#scan").close();

      var T=totals();
      var now=new Date();

      $("#wbody").innerHTML=
        row("Scanned table",orderTable)+
        row("Date",now.toLocaleDateString(locale(),{
          weekday:"long",day:"numeric",month:"long",year:"numeric"
        }))+
        row("Time",now.toLocaleTimeString(locale(),{
          hour:"numeric",minute:"2-digit",second:"2-digit"
        }))+
        row("Items",plural(T.n))+
        row("Total incl. tax",money(T.tot),"t")+approx();

      $("#wyes").textContent="Yes, place order for Table "+orderTable;
      $("#warn").showModal();

    },

    function(){}
  ).catch(function(err){
    $("#scanErr").textContent="Camera could not start. Allow camera access and make sure this page is opened over HTTPS. "+String(err||"");
  });
}

$("#next").addEventListener("click",function(){
  if(!totals().n)return;

  $("#confirm").close();
  openTableScanner();
});

$("#scanCancel").addEventListener("click",function(){
  stopScanner();
  $("#scan").close();
  $("#confirm").showModal();
});

$("#scan").addEventListener("close",function(){
  stopScanner();
});

$("#wback").addEventListener("click",function(){
  $("#warn").close();
  $("#confirm").showModal();
});

$("#wyes").addEventListener("click",function(){
  var T=totals();

  if(!T.n||!orderTable)return;

  var id=load("ob_counter_v1",100)+1;
  save("ob_counter_v1",id);

  orders.push({
    id:id,
    ts:Date.now(),
    table:orderTable,
    name:$("#cname").value.trim(),
    acct:session?session.email:null,

    items:inCart().map(function(m){
      return{
        id:m.id,
        name:m.name,
        q:cart[m.id],
        p:up(m),
        o:optText(m),
        note:noteText(m.id)
      };
    }),

    sub:T.sub,
    tax:T.tax,
    tot:T.tot
  });

  save("ob_orders_v1",orders);

  cart={};
  mods={};
  query="";
  orderTable=null;
  $("#q").value="";
  $("#warn").close();

  show("orders");
  toast("Order #"+id+" placed. Pay at the counter.");
});

document.addEventListener("submit",function(e){
  if(e.target.id!=="aform")return;

  e.preventDefault();

  var email=$("#aemail").value.trim().toLowerCase();
  var pw=$("#apw").value;
  var name=$("#aname")?$("#aname").value.trim():"";

  function fail(m){
    authErr=m;
    $("#aerr").textContent=m;
  }

  if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email))
    return fail("Enter a valid email address.");

  if(pw.length<6)
    return fail("Password must be at least 6 characters.");

  hash(pw).then(function(h){
    var acc=accounts[email];

    if(mode==="signup"){
      if(acc)return fail("An account with this email exists. Try logging in.");

      accounts[email]={
        name:name||email.split("@")[0],
        h:h
      };

      save("ob_accounts_v1",accounts);
      signIn(email,accounts[email].name);

    }else if(!acc){
      fail("No account with this email. Try signing up.");

    }else if(acc.h!==h){
      fail("Incorrect password.");

    }else{
      signIn(email,acc.name);
    }
  });
});

$("#onote").addEventListener("input",function(e){
  var id=e.target.dataset.id;
  (mods[id]||(mods[id]={})).note=e.target.value;
  renderMenu();
});
$("#onote").addEventListener("keydown",function(e){
  if(e.key==="Enter"){e.preventDefault();$("#opt").close()}
});

/* Theme: p = main colour, bg = light-mode background. "" means the original. */
var THEMES=[["Green & white","",""],["Blue","#1d4ed8","#f4f7ff"],["Purple","#6d28d9","#f8f5ff"],["Pink","#be185d","#fff5f9"],["Red","#b91c1c","#fff6f5"],["Orange","#b45309","#fff8ef"],["Teal","#0f766e","#f2fbf9"],["Coffee","#6f4e37","#f8f1e7"]];
var HEX=/^(#[0-9a-f]{6})?$/i;
var saved=load("ob_theme_v1",null);
if(typeof saved==="string")saved={p:saved};
saved=saved||{};
var theme={
  p:HEX.test(saved.p||"")?saved.p||"":"",
  bg:HEX.test(saved.bg||"")?saved.bg||"":"",
  mode:saved.mode==="light"||saved.mode==="dark"?saved.mode:""
};
var darkQuery=window.matchMedia("(prefers-color-scheme: dark)");

function rgb(h){return[1,3,5].map(function(i){return parseInt(h.slice(i,i+2),16)})}
function hex(c){return"#"+c.map(function(v){return("0"+Math.round(v).toString(16)).slice(-2)}).join("")}
function mix(a,b,t){var x=rgb(a),y=rgb(b);return hex(x.map(function(v,i){return v+(y[i]-v)*t}))}
function lum(h){
  var c=rgb(h).map(function(v){v/=255;return v<=.03928?v/12.92:Math.pow((v+.055)/1.055,2.4)});
  return .2126*c[0]+.7152*c[1]+.0722*c[2];
}
function contrast(a,b){var x=lum(a),y=lum(b);return(Math.max(x,y)+.05)/(Math.min(x,y)+.05)}

function applyTheme(){
  var root=document.documentElement,st=root.style;
  if(theme.mode)root.setAttribute("data-theme",theme.mode);
  else root.removeAttribute("data-theme");

  ["--green","--on","--tint","--bg","--card","--line","--page"].forEach(function(v){st.removeProperty(v)});
  if(!theme.p&&!theme.bg)return;

  var dark=theme.mode==="dark"||(!theme.mode&&darkQuery.matches);
  var a=theme.p||(dark?"#5fb38d":"#1f4d3c");
  var bg,card;

  if(dark){
    bg=mix("#121212",a,.07);
    card=mix("#1d1d1d",a,.08);
  }else{
    bg=theme.bg||"#f7f7f3";
    /* keep grey text readable on the chosen background */
    for(var j=0;j<40&&contrast("#5e6b64",bg)<4.5;j++)bg=mix(bg,"#ffffff",.15);
    card="#ffffff";
  }

  var base=dark?card:"#ffffff",tint;
  for(var i=0;i<30;i++){
    tint=mix(base,a,dark?.18:.13);
    if(contrast(a,tint)>=4.5&&contrast(a,bg)>=4.5)break;
    a=mix(a,dark?"#ffffff":"#000000",.08);
  }

  st.setProperty("--green",a);
  st.setProperty("--tint",tint);
  st.setProperty("--on",dark?"#0e1713":"#ffffff");
  st.setProperty("--bg",bg);
  st.setProperty("--card",card);
  st.setProperty("--page",bg);
  st.setProperty("--line",mix(bg,dark?"#ffffff":"#000000",.12));
}

function renderSettings(){
  $("#modes").innerHTML=[["","Auto"],["light","Light"],["dark","Dark"]].map(function(m){
    return '<button type="button" class="chip" data-look="'+m[0]+'" aria-pressed="'+(theme.mode===m[0])+'">'+m[1]+'</button>';
  }).join("");

  $("#swatches").innerHTML=THEMES.map(function(t,i){
    var on=theme.p===t[1]&&theme.bg===t[2];
    return '<button class="swatch" data-preset="'+i+'" aria-pressed="'+on+'"><i style="background:linear-gradient(135deg,'+(t[1]||"#1f4d3c")+' 50%,'+(t[2]||"#ffffff")+' 50%)"></i>'+t[0]+'</button>';
  }).join("");

  $("#custom").value=theme.p||"#1f4d3c";
  $("#custombg").value=theme.bg||"#f7f7f3";
}
function setTheme(change){
  for(var k in change)theme[k]=change[k];
  save("ob_theme_v1",theme);
  applyTheme();
  renderSettings();
}
$("#custom").addEventListener("input",function(e){setTheme({p:e.target.value})});
$("#custombg").addEventListener("input",function(e){setTheme({bg:e.target.value,mode:"light"})});
$("#reset").addEventListener("click",function(){
  setTheme({p:"",bg:"",mode:""});
  toast("Theme reset");
});
if(darkQuery.addEventListener)darkQuery.addEventListener("change",applyTheme);

/* Update at once when staff save changes in another tab */
window.addEventListener("storage",function(e){
  if(e.key!=="ob_menu_v1")return;
  if(e.newValue===null)return location.reload();
  loadMenu();
  Object.keys(cart).forEach(function(id){if(!byId(id)){delete cart[id];delete mods[id]}});
  if(CATS.indexOf(cat)<0)cat=CATS[0];
  if($("#opt").open)$("#opt").close();
  if($("#confirm").open)$("#confirm").close();
  if($("#warn").open)$("#warn").close();
  renderHome();
  renderMenu();
});

/* ----- Currency and language settings ----- */
var LANGS=[["en","English"],["ne","नेपाली"],["hi","हिन्दी"]];
var savedCur=load("ob_currency_v1","USD"),savedLang=load("ob_lang_v1","en");
if(CURRENCIES.hasOwnProperty(savedCur))currency=savedCur;
if(savedLang==="ne"||savedLang==="hi")lang=savedLang;

/* English: [Nepali, Hindi] */
var WORDS={
"Home":["गृह","होम"],"Menu":["मेनु","मेन्यू"],"Orders":["अर्डरहरू","ऑर्डर"],"Settings":["सेटिङ","सेटिंग्स"],"Account":["खाता","खाता"],"More":["थप","और"],
"Table":["टेबल","टेबल"],"Open navigation":["मेनु खोल्नुहोस्","मेनू खोलें"],"Close navigation":["मेनु बन्द गर्नुहोस्","मेनू बंद करें"],
"Welcome to Oak & Bean":["Oak & Bean मा स्वागत छ","Oak & Bean में आपका स्वागत है"],
"Order from your table and pay at the counter.":["आफ्नो टेबलबाट अर्डर गर्नुहोस् र काउन्टरमा भुक्तानी गर्नुहोस्।","अपनी टेबल से ऑर्डर करें और काउंटर पर भुगतान करें।"],
"Browse the menu":["मेनु हेर्नुहोस्","मेन्यू देखें"],"How to order":["अर्डर कसरी गर्ने","ऑर्डर कैसे करें"],
"Add items from the menu.":["मेनुबाट परिकार थप्नुहोस्।","मेन्यू से चीज़ें जोड़ें।"],
"Check your order, then scan the QR code on your table.":["अर्डर जाँच्नुहोस्, अनि टेबलको QR कोड स्क्यान गर्नुहोस्।","ऑर्डर जाँचें, फिर टेबल का QR कोड स्कैन करें।"],
"Confirm, and pay at the counter.":["पुष्टि गर्नुहोस् र काउन्टरमा भुक्तानी गर्नुहोस्।","पुष्टि करें और काउंटर पर भुगतान करें।"],
"What can we get you?":["तपाईंलाई के ल्याइदिऊँ?","आपके लिए क्या लाएँ?"],"Search the menu":["मेनुमा खोज्नुहोस्","मेन्यू में खोजें"],
"Coffee":["कफी","कॉफ़ी"],"Cold drinks":["चिसो पेय","ठंडे पेय"],"Bakery":["बेकरी","बेकरी"],"Brunch":["ब्रन्च","ब्रंच"],
"Customise":["आफ्नो अनुसार","अपनी पसंद"],"Remove one":["एउटा घटाउनुहोस्","एक घटाएँ"],"Add one":["एउटा थप्नुहोस्","एक बढ़ाएँ"],
"Nothing matches. Try a shorter word, like “latte”.":["केही भेटिएन। “latte” जस्तो छोटो शब्द खोज्नुहोस्।","कुछ नहीं मिला। “latte” जैसा छोटा शब्द आज़माएँ।"],
"Your order":["तपाईंको अर्डर","आपका ऑर्डर"],"Your cup is empty. Tap + to add something.":["तपाईंको कप खाली छ। थप्न + थिच्नुहोस्।","आपका कप खाली है। जोड़ने के लिए + दबाएँ।"],
"Subtotal":["उप-जम्मा","उप-योग"],"Tax (8%)":["कर (८%)","कर (8%)"],"Total":["जम्मा","कुल"],"Total incl. tax":["कर सहित जम्मा","कर सहित कुल"],
"Tap what you’d like.":["आफूलाई चाहिएको थिच्नुहोस्।","जो चाहिए उसे दबाएँ।"],"Free":["निःशुल्क","मुफ़्त"],
"Add sugar":["चिनी थप्नुहोस्","चीनी डालें"],"Extra shot":["थप शट","अतिरिक्त शॉट"],"Extra ice":["थप बरफ","ज़्यादा बर्फ़"],"Warm it up":["तताइदिनुहोस्","गर्म करें"],"Extra butter":["थप बटर","ज़्यादा मक्खन"],"Extra egg":["थप अण्डा","अतिरिक्त अंडा"],"Chilli sauce on the side":["खुर्सानी सस छुट्टै","चिली सॉस अलग से"],"No chilli":["खुर्सानी नहाल्नुहोस्","मिर्च नहीं"],"Extra honey":["थप मह","ज़्यादा शहद"],
"Note for this item (optional)":["यो परिकारका लागि टिप्पणी (ऐच्छिक)","इस चीज़ के लिए नोट (वैकल्पिक)"],"e.g. less foam, please":["जस्तै: फिँज कम राख्नुहोस्","जैसे: झाग कम रखें"],
"For allergies, please also tell our staff.":["एलर्जी भए कर्मचारीलाई पनि भन्नुहोस्।","एलर्जी हो तो स्टाफ़ को भी बताएँ।"],
"Confirm your order":["अर्डर पुष्टि गर्नुहोस्","ऑर्डर की पुष्टि करें"],"Check your items, then scan the QR code on your current table.":["परिकार जाँच्नुहोस्, अनि आफ्नो टेबलको QR कोड स्क्यान गर्नुहोस्।","अपनी चीज़ें जाँचें, फिर अपनी टेबल का QR कोड स्कैन करें।"],
"Your name (optional)":["तपाईंको नाम (ऐच्छिक)","आपका नाम (वैकल्पिक)"],"Continue":["अगाडि बढ्नुहोस्","आगे बढ़ें"],"Back to my order":["अर्डरमा फर्कनुहोस्","ऑर्डर पर वापस जाएँ"],
"Before you send":["पठाउनुअघि","भेजने से पहले"],"Once sent, your order goes straight to the kitchen and":["पठाएपछि तपाईंको अर्डर सिधै भान्सामा जान्छ र","भेजने के बाद आपका ऑर्डर सीधे रसोई में जाता है और"],"cannot be changed or cancelled":["परिवर्तन वा रद्द गर्न सकिँदैन","बदला या रद्द नहीं किया जा सकता"],
"here. Please check your items, sugar and extras, and tell our staff about any allergies. Payment is at the counter.":["। कृपया परिकार, चिनी र थप कुरा जाँच्नुहोस्, र कुनै एलर्जी भए कर्मचारीलाई भन्नुहोस्। भुक्तानी काउन्टरमा हुन्छ।","। कृपया अपनी चीज़ें, चीनी और अतिरिक्त चीज़ें जाँचें, और कोई एलर्जी हो तो स्टाफ़ को बताएँ। भुगतान काउंटर पर होगा।"],
"Yes, place my order":["हो, मेरो अर्डर पठाउनुहोस्","हाँ, मेरा ऑर्डर भेजें"],"Go back and check":["फर्केर जाँच्नुहोस्","वापस जाकर जाँचें"],
"Scanned table":["स्क्यान गरिएको टेबल","स्कैन की गई टेबल"],"Date":["मिति","तारीख़"],"Time":["समय","समय"],"Items":["परिकार","चीज़ें"],
"Scan your table QR code":["टेबलको QR कोड स्क्यान गर्नुहोस्","अपनी टेबल का QR कोड स्कैन करें"],"Scan the QR code on the table where you are sitting. This is required for every order.":["तपाईं बसेको टेबलको QR कोड स्क्यान गर्नुहोस्। हरेक अर्डरमा यो आवश्यक छ।","जिस टेबल पर बैठे हैं उसका QR कोड स्कैन करें। हर ऑर्डर के लिए यह ज़रूरी है।"],"Cancel":["रद्द गर्नुहोस्","रद्द करें"],
"QR scanner could not load. Check your internet connection and reload the page.":["QR स्क्यानर लोड भएन। इन्टरनेट जाँचेर पेज फेरि खोल्नुहोस्।","QR स्कैनर लोड नहीं हुआ। इंटरनेट जाँचकर पेज दोबारा खोलें।"],
"My orders":["मेरा अर्डरहरू","मेरे ऑर्डर"],"Everything ordered from this device. No account needed.":["यस उपकरणबाट गरिएका सबै अर्डर। खाता चाहिँदैन।","इस डिवाइस से किए गए सभी ऑर्डर। खाते की ज़रूरत नहीं।"],
"No orders to show.":["देखाउने कुनै अर्डर छैन।","दिखाने के लिए कोई ऑर्डर नहीं।"],"View my orders":["मेरा अर्डर हेर्नुहोस्","मेरे ऑर्डर देखें"],
"Received":["प्राप्त भयो","मिल गया"],"Preparing":["तयार हुँदै","बन रहा है"],"Ready":["तयार","तैयार"],"Served":["पस्कियो","परोसा गया"],
"Spent":["खर्च","खर्च"],"Log out":["बाहिर निस्कनुहोस्","लॉग आउट"],"Log in":["लग इन","लॉग इन"],"Sign up":["दर्ता गर्नुहोस्","साइन अप"],"Create account":["खाता बनाउनुहोस्","खाता बनाएँ"],
"Optional. An account keeps your order history on this device. You can always order as a guest.":["ऐच्छिक। खाताले यस उपकरणमा अर्डर इतिहास राख्छ। तपाईं अतिथिका रूपमा पनि अर्डर गर्न सक्नुहुन्छ।","वैकल्पिक। खाता इस डिवाइस पर आपका ऑर्डर इतिहास रखता है। आप मेहमान के रूप में भी ऑर्डर कर सकते हैं।"],
"Name (optional)":["नाम (ऐच्छिक)","नाम (वैकल्पिक)"],"Email":["इमेल","ईमेल"],"Password":["पासवर्ड","पासवर्ड"],"At least 6 characters":["कम्तीमा ६ अक्षर","कम से कम 6 अक्षर"],"Continue as guest":["अतिथिका रूपमा जारी राख्नुहोस्","मेहमान के रूप में जारी रखें"],
"Enter a valid email address.":["मान्य इमेल ठेगाना लेख्नुहोस्।","सही ईमेल पता लिखें।"],"Password must be at least 6 characters.":["पासवर्ड कम्तीमा ६ अक्षरको हुनुपर्छ।","पासवर्ड कम से कम 6 अक्षर का होना चाहिए।"],"An account with this email exists. Try logging in.":["यो इमेलको खाता पहिल्यै छ। लग इन गर्नुहोस्।","इस ईमेल का खाता पहले से है। लॉग इन करें।"],"No account with this email. Try signing up.":["यो इमेलको खाता छैन। दर्ता गर्नुहोस्।","इस ईमेल का कोई खाता नहीं। साइन अप करें।"],"Incorrect password.":["पासवर्ड मिलेन।","गलत पासवर्ड।"],"Logged out":["बाहिर निस्कनुभयो","लॉग आउट हो गया"],
"Theme":["थिम","थीम"],"Currency":["मुद्रा","मुद्रा"],"Language":["भाषा","भाषा"],"Change theme":["थिम बदल्नुहोस्","थीम बदलें"],"Your choice is saved on this device.":["तपाईंको रोजाइ यसै उपकरणमा सुरक्षित हुन्छ।","आपकी पसंद इसी डिवाइस पर सहेजी जाती है।"],
"Appearance":["रूप","रूप-रंग"],"Auto":["स्वतः","ऑटो"],"Light":["उज्यालो","लाइट"],"Dark":["अँध्यारो","डार्क"],"Colour theme":["रङ थिम","रंग थीम"],
"Green & white":["हरियो र सेतो","हरा और सफ़ेद"],"Blue":["निलो","नीला"],"Purple":["बैजनी","बैंगनी"],"Pink":["गुलाबी","गुलाबी"],"Red":["रातो","लाल"],"Orange":["सुन्तला","नारंगी"],"Teal":["हरियो-निलो","टील"],
"Make your own":["आफ्नै बनाउनुहोस्","अपनी थीम बनाएँ"],"Main colour":["मुख्य रङ","मुख्य रंग"],"Background colour":["पृष्ठभूमि रङ","पृष्ठभूमि रंग"],
"Colours are adjusted if needed so text stays readable. The background colour applies in light mode.":["अक्षर पढिने राख्न आवश्यक परे रङ मिलाइन्छ। पृष्ठभूमि रङ उज्यालो मोडमा लागू हुन्छ।","टेक्स्ट पढ़ने लायक रहे, इसलिए ज़रूरत पर रंग समायोजित होते हैं। पृष्ठभूमि रंग लाइट मोड में लागू होता है।"],
"Reset to green and white":["हरियो र सेतोमा फर्काउनुहोस्","हरे और सफ़ेद पर लौटें"],"Theme reset":["थिम पूर्ववत् भयो","थीम रीसेट हो गई"],
"Other currencies are approximate. You pay in US dollars at the counter.":["अन्य मुद्राका मूल्य अनुमानित हुन्। काउन्टरमा अमेरिकी डलरमा भुक्तानी गर्नुहोस्।","अन्य मुद्राओं के दाम अनुमानित हैं। काउंटर पर भुगतान अमेरिकी डॉलर में होगा।"],
"Rates checked in December 2026. They do not update automatically.":["विनिमय दर डिसेम्बर २०२६ मा जाँचिएको। यो आफैं अद्यावधिक हुँदैन।","दरें दिसंबर 2026 में जाँची गईं। ये अपने-आप अपडेट नहीं होतीं।"],
"Item names and descriptions stay as the café wrote them.":["परिकारका नाम र विवरण क्याफेले लेखेकै भाषामा रहन्छन्।","चीज़ों के नाम और विवरण वैसे ही रहते हैं जैसे कैफ़े ने लिखे हैं।"],
"US dollar":["अमेरिकी डलर","अमेरिकी डॉलर"],"Nepalese rupee":["नेपाली रुपैयाँ","नेपाली रुपया"],"Indian rupee":["भारतीय रुपैयाँ","भारतीय रुपया"],"Euro":["युरो","यूरो"],"British pound":["ब्रिटिश पाउन्ड","ब्रिटिश पाउंड"],"Australian dollar":["अस्ट्रेलियन डलर","ऑस्ट्रेलियाई डॉलर"]
};
function word(en,i){return WORDS.hasOwnProperty(en)?WORDS[en][i]:en}
function list(str,i){return str.split(", ").map(function(x){return word(x,i)}).join(", ")}
/* Text that contains a number or a name: [pattern, Nepali, Hindi] */
var PATTERNS=[
[/^Place order · (.+)$/,"अर्डर गर्नुहोस् · $1","ऑर्डर करें · $1"],
[/^View order · (.+)$/,"अर्डर हेर्नुहोस् · $1","ऑर्डर देखें · $1"],
[/^(\d+) items?$/,"$1 वटा","$1 चीज़ें"],
[/^Done · (.+) each$/,"भयो · प्रति $1","हो गया · प्रति $1"],
[/^Yes, place order for Table (\d+)$/,"हो, टेबल $1 का लागि पठाउनुहोस्","हाँ, टेबल $1 के लिए भेजें"],
[/^All \((\d+)\)$/,"सबै ($1)","सभी ($1)"],
[/^Active Order \((\d+)\)$/,"चालु अर्डर ($1)","चालू ऑर्डर ($1)"],
[/^Past Order \((\d+)\)$/,"पुराना अर्डर ($1)","पुराने ऑर्डर ($1)"],
[/^Order #(\d+)$/,"अर्डर #$1","ऑर्डर #$1"],
[/^Order #(\d+) placed\. Pay at the counter\.$/,"अर्डर #$1 पठाइयो। काउन्टरमा भुक्तानी गर्नुहोस्।","ऑर्डर #$1 भेज दिया गया। काउंटर पर भुगतान करें।"],
[/^Welcome, (.+)$/,"स्वागत छ, $1","स्वागत है, $1"],
[/^(.+) added$/,"$1 थपियो","$1 जोड़ा गया"],
[/^Note: (.+)$/,"टिप्पणी: $1","नोट: $1"]
];
function say(en){
  var i=lang==="ne"?0:1,m;
  if(WORDS.hasOwnProperty(en))return WORDS[en][i];
  if((m=en.match(/^([☐☑✓]) (.+)$/)))return m[1]+" "+list(m[2],i);
  if((m=en.match(/^(\S+(?: \S+)?) each(?: · (.+))?$/)))return(i?"प्रति ":"प्रति ")+m[1]+(m[2]?" · "+list(m[2],i):"");
  if((m=en.match(/^Tap what you’d like\. This applies to all (\d+) in your order\.$/)))
    return WORDS["Tap what you’d like."][i]+" "+(i?"यह आपके ऑर्डर की सभी "+m[1]+" पर लागू होगा।":"यो अर्डरका सबै "+m[1]+" वटामा लागू हुन्छ।");
  if(/ · Table /.test(en))return en.replace(" · Table "," · "+WORDS.Table[i]+" ");
  for(var k=0;k<PATTERNS.length;k++)if(PATTERNS[k][0].test(en))return en.replace(PATTERNS[k][0],PATTERNS[k][i+1]);
  if(en.indexOf(", ")>-1&&en.split(", ").every(function(x){return WORDS.hasOwnProperty(x)}))return list(en,i);
  return en;
}
/* Remembers the English on each piece of text so it can be switched back. */
function swap(store,key,current,write){
  if(store[key+"Out"]!==current)store[key+"En"]=current;
  var en=store[key+"En"],t=en.replace(/\s+/g," ").trim();
  var out=lang==="en"||!t?en:en.match(/^\s*/)[0]+say(t)+en.match(/\s*$/)[0];
  store[key+"Out"]=out;
  if(out!==current)write(out);
}
function translate(root){
  var w=document.createTreeWalker(root,NodeFilter.SHOW_TEXT),n;
  while((n=w.nextNode())){
    if(/^(SCRIPT|STYLE)$/.test(n.parentNode.nodeName))continue;
    swap(n,"t",n.nodeValue,function(v){n.nodeValue=v});
  }
  root.querySelectorAll("[placeholder],[aria-label]").forEach(function(el){
    ["placeholder","aria-label"].forEach(function(a){
      if(el.hasAttribute(a))swap(el,a,el.getAttribute(a),function(v){el.setAttribute(a,v)});
    });
  });
  document.documentElement.lang=lang;
}
new MutationObserver(function(){translate(document.body)}).observe(document.body,{subtree:true,childList:true,characterData:true,attributes:true,attributeFilter:["placeholder","aria-label"]});

function choice(attr,value,on,label,side){
  return '<button type="button" class="opt" data-'+attr+'="'+value+'" aria-pressed="'+on+'"><span>'+label+'</span><span>'+(on?"✓":side)+'</span></button>';
}
function renderChoices(){
  $("#curlist").innerHTML=Object.keys(CURRENCIES).map(function(k){
    return choice("cur",k,currency===k,CURRENCIES[k][0],CURRENCIES[k][1].trim());
  }).join("");
  $("#langlist").innerHTML=LANGS.map(function(l){return choice("lang",l[0],lang===l[0],l[1],"")}).join("");
}
function showSub(name){
  ["theme","cur","lang"].forEach(function(n){$("#sub-"+n).hidden=n!==name});
  document.querySelectorAll("[data-sub]").forEach(function(b){b.setAttribute("aria-pressed",b.dataset.sub===name)});
}
function refreshAll(){
  renderChoices();
  renderHome();
  renderMenu();
  renderOrders();
}
renderChoices();
translate(document.body);

applyTheme();
renderHome();
renderMenu();
renderBadge();


/* Mouse wheel scrolls the category tabs sideways */
["#chips","#filters"].forEach(function(sel){
  var el=$(sel);
  el.addEventListener("wheel",function(e){
    if(el.scrollWidth<=el.clientWidth||Math.abs(e.deltaX)>Math.abs(e.deltaY))return;
    var max=el.scrollWidth-el.clientWidth;
    if((e.deltaY<0&&el.scrollLeft<=0)||(e.deltaY>0&&el.scrollLeft>=max-1))return;
    e.preventDefault();
    el.scrollLeft+=e.deltaY;
  },{passive:false});
});

})();
</script>
</body>
</html>
