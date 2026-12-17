<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
 <title>ميدان الزعماء — BossRush</title>
  <link rel="manifest" href="manifest.json">
<meta name="claude:search" content="لعبة ميدان الزعماء BossRush حرب أركيد من منظور علوي بالعربي والإنجليزي. اللاعب يتحرك بالسحب ويضرب تلقائياً موجات أعداء وزعماء، ويكسب كوينات يصرفها في متجر أسلحة ومتفجرات وشخصيات وخرائط وتطويرات. فيها شحن كوينات. شكلها داكن بألوان عسكرية. تشبه ألعاب الشوتر وتاور ديفنس العلوية.">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@500;700;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#10140f;--panel:#1b2218;--panel2:#252e20;--ink:#e9efe2;--mut:#98a58c;--acc:#e8b13a;--red:#d9443a;--grn:#6fbf5a;color-scheme:dark}
html,body{margin:0;height:100%;background:#070a06;overflow:hidden;touch-action:none;-webkit-user-select:none;user-select:none;-webkit-tap-highlight-color:transparent;font-family:'Cairo',Tahoma,sans-serif;color:var(--ink)}
button{font:inherit;color:inherit}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
 <script>
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
      navigator.serviceWorker.register('./sw.js');
    });
  }
</script>

<body>
<style>
#wrap{position:relative;height:100dvh;width:min(100vw,calc(100dvh*9/16));margin:0 auto;background:#2b3523;overflow:hidden}
#cv{position:absolute;inset:0;width:100%;height:100%;display:block}
.btn{border:0;border-radius:14px;padding:11px 16px;background:#3b4a30;font-weight:700;font-size:16px;cursor:pointer;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;gap:6px;box-sizing:border-box}
.btn:active{transform:scale(.97)}
.btn.gold{background:var(--acc);color:#1b1500}
.btn.red{background:var(--red)}
.btn.big{padding:15px;font-size:20px;width:100%}
.btn.dis,.btn:disabled{opacity:.45;cursor:default}
.screen{position:absolute;inset:0;display:none;flex-direction:column;background:linear-gradient(180deg,rgba(12,16,10,.96),rgba(16,22,13,.98));padding:14px;box-sizing:border-box;overflow:auto;touch-action:pan-y;z-index:5}
.screen.on{display:flex;padding-top:calc(36px + env(safe-area-inset-top));box-sizing:border-box}
.chip{background:var(--panel2);border:1px solid #3b4a30;border-radius:999px;padding:5px 12px;font-weight:700;color:var(--acc);white-space:nowrap}
#toast{position:absolute;left:50%;top:70px;transform:translateX(-50%);background:rgba(0,0,0,.85);border:1px solid #4a5a3d;padding:8px 16px;border-radius:12px;font-weight:700;font-size:14px;opacity:0;pointer-events:none;transition:opacity .25s;z-index:20;white-space:nowrap;max-width:92%;text-overflow:ellipsis;overflow:hidden}
#toast.on{opacity:1}
</style>
<div id="wrap">
<canvas id="cv" width="360" height="640"></canvas>
<style>
#pauseBtn{position:absolute;left:8px;top:6px;width:38px;height:38px;border-radius:10px;border:1px solid #556646;background:rgba(0,0,0,.5);font-size:18px;display:none;z-index:4}
#exbar{position:absolute;left:6px;right:6px;bottom:8px;display:none;gap:5px;justify-content:center;pointer-events:none;z-index:4}
.exb{pointer-events:auto;flex:1;max-width:58px;height:58px;border-radius:14px;border:2px solid #6a7a58;background:rgba(0,0,0,.6);position:relative;cursor:pointer;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:0}
.exb .i{font-size:21px;line-height:1}
.exb small{font-size:11px;color:var(--mut)}
.exb .n{position:absolute;top:-7px;right:-4px;background:var(--acc);color:#1b1500;font-style:normal;font-weight:900;font-size:12px;min-width:20px;height:20px;border-radius:10px;display:flex;align-items:center;justify-content:center}
.exb.zero{opacity:.45}
</style>
<button id="pauseBtn" aria-label="إيقاف">⏸</button>
<div id="exbar"></div>
<div id="toast"></div>

<section class="screen on" id="menu">
<style>
#menu{align-items:center;justify-content:center;text-align:center;gap:10px}
#menu h1{margin:0;font-size:44px;font-weight:900;letter-spacing:0;color:var(--acc);text-shadow:0 3px 0 #5a3d00,0 0 24px rgba(232,177,58,.35)}
#menu p{margin:0;color:var(--mut);font-size:15px}
#menu .logo{font-size:64px;line-height:1}
#menu .col{display:flex;flex-direction:column;gap:10px;width:100%;max-width:300px;margin-top:8px}
#menu input{background:var(--panel2);border:1px solid #3b4a30;border-radius:12px;color:var(--ink);font:inherit;font-weight:700;padding:7px 10px;text-align:center;width:160px;-webkit-user-select:text;user-select:text}
#menu .tip{font-size:13px;color:var(--mut);max-width:290px;line-height:1.7;margin-top:6px}
</style>
<div class="logo">🪖</div>
<h1 id="menuTitle">BossRush</h1>
<p id="menuTag">Clear waves, defeat bosses, and gear up</p>
<input id="nameIn" maxlength="14" aria-label="اسم اللاعب" placeholder="اسمك">
<p id="menuLv"></p>
<div class="chip" id="menuSel"></div>
<div class="chip">🪙 <span id="menuCoins">0</span> &nbsp;·&nbsp; <span id="bestLbl">Best wave</span>: <span id="menuBest">0</span></div>
<div class="col">
<button class="btn gold big" id="bPlay">ابدأ المعركة ⚔️</button>
<button class="btn big" id="bShop">🛒 المتجر</button>
<button class="btn big" id="bTop">🪙 شحن كوينات</button>
<button class="btn" id="bMute">🔊 الصوت شغّال</button>
<button class="btn" id="bLang">🌐 English / العربية</button>
</div>
<div class="tip"><span id="tip1">Drag on screen to move — aiming and firing are automatic.</span><br><span id="tip2">Tap explosion buttons below to throw. (Keys: Arrows/WASD, 1–6)</span></div>
</section>

<section class="screen" id="shop">
<style>
.hdr{display:flex;align-items:center;gap:8px;margin-bottom:10px}
.hdr h2{margin:0;font-size:22px;flex:1}
.tabs{display:flex;gap:6px;margin-bottom:10px;overflow-x:auto;flex:none}
.tabs button{flex:none;border:1px solid #3b4a30;background:var(--panel);border-radius:12px;padding:9px 12px;font-weight:700;font-size:14px;cursor:pointer;white-space:nowrap}
.tabs button.on{background:var(--acc);color:#1b1500;border-color:var(--acc)}
#shopBody{display:flex;flex-direction:column;gap:9px;padding-bottom:14px}
.card{display:flex;align-items:center;gap:10px;background:var(--panel);border:1px solid #2f3b27;border-radius:16px;padding:10px}
.card.eq{border-color:var(--grn);box-shadow:0 0 0 1px var(--grn) inset}
.card .ic{font-size:30px;width:46px;height:46px;display:flex;align-items:center;justify-content:center;background:var(--panel2);border-radius:12px;flex:none}
.card .inf{flex:1;min-width:0;display:flex;flex-direction:column;gap:3px}
.card .inf b{font-size:16px}
.card .inf small{color:var(--mut);font-size:12.5px;line-height:1.5}
.bar{height:6px;border-radius:3px;background:#10150d;overflow:hidden}
.bar i{display:block;height:100%;background:linear-gradient(90deg,#c9742a,var(--acc))}
.card .act{display:flex;flex-direction:column;gap:5px;flex:none}
.card .act .btn{padding:6px 10px;font-size:13.5px}
.pips{display:flex;gap:4px}
.pips i{width:16px;height:6px;border-radius:3px;background:#10150d}
.pips i.f{background:var(--grn)}
</style>
<div class="hdr"><button class="btn" id="shopBack">→</button><h2 id="shopTitle">Shop</h2><span class="chip">🪙 <span id="shopCoins">0</span></span><button class="btn gold" id="shopPlus">＋</button></div>
<div class="tabs"><button data-t="w" class="on">🔫 أسلحة</button><button data-t="e">💣 متفجرات</button><button data-t="u">🛡️ تطويرات</button><button data-t="c">🧑‍✈️ شخصيات</button><button data-t="m">🗺️ خرائط</button></div>
<div id="shopBody"></div>
</section>

<section class="screen" id="topup">
<style>
.note{background:#222b1b;border:1px solid #495c3a;border-radius:14px;padding:10px 12px;font-size:13px;line-height:1.7;color:var(--ink);margin-bottom:10px}
.note b{color:var(--acc)}
.contactBox{display:flex;align-items:center;justify-content:space-between;gap:8px;background:var(--panel);border:1px solid #495c3a;border-radius:14px;padding:9px 12px;margin-bottom:10px}
.contactMeta{display:flex;flex-direction:column;gap:2px;min-width:0}
.contactMeta small{font-size:12px;color:var(--mut)}
.contactMeta b{font-size:14.5px;color:var(--grn);direction:ltr;text-align:start}
.contactActs{display:flex;gap:6px;flex:none}
.contactActs .btn{padding:7px 11px;font-size:13px}
.idbar{display:flex;align-items:center;justify-content:space-between;gap:8px;background:var(--panel);border:1px solid #3b4a30;border-radius:14px;padding:8px 12px;margin-bottom:12px}
.idbar span{font-size:13.5px;font-weight:700;color:var(--mut)}
.idbar b{color:var(--acc);font-size:15px}
.idbar .btn{padding:6px 12px;font-size:13px}
.packs{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px}
.pack{position:relative;background:var(--panel);border:1px solid #3b4a30;border-radius:18px;padding:16px 8px 12px;text-align:center;cursor:pointer;display:flex;flex-direction:column;gap:4px;align-items:center}
.pack:active{transform:scale(.97)}
.pack .c{font-size:24px;font-weight:900;color:var(--acc)}
.pack .e{font-size:30px}
.pack .p{margin-top:6px;background:var(--grn);color:#0e1a09;font-weight:900;border-radius:10px;padding:5px 14px}
.pack .tag{position:absolute;top:-9px;background:var(--red);color:#fff;font-size:11px;font-weight:900;border-radius:8px;padding:2px 8px}
.redeem{background:var(--panel);border:1px solid #3b4a30;border-radius:16px;padding:12px;display:flex;flex-direction:column;gap:8px}
.redeem label{font-size:13.5px;font-weight:700;color:var(--ink)}
.redeem .row{display:flex;gap:8px}
.redeem input{flex:1;min-width:0;background:var(--panel2);border:1px solid #495c3a;border-radius:12px;color:var(--ink);font:inherit;font-weight:700;padding:8px 10px;text-align:center;text-transform:uppercase;-webkit-user-select:text;user-select:text}
.redeem .btn{padding:8px 14px;font-size:14px;white-space:nowrap}
#pay{position:absolute;inset:0;background:rgba(0,0,0,.85);display:none;flex-direction:column;align-items:center;justify-content:center;gap:14px;font-size:17px;font-weight:700;text-align:center;padding:20px;z-index:8}
#pay.on{display:flex}
#pay .sp{width:46px;height:46px;border:5px solid #3b4a30;border-top-color:var(--acc);border-radius:50%;animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
</style>
<div class="hdr"><button class="btn" id="topBack">→</button><h2 id="topTitle">Top Up Coins</h2><span class="chip">🪙 <span id="topCoins">0</span></span></div>
<div class="note" id="topNote">Manual top-up mode is active via WhatsApp / Wallet 201130810824. Send your ID and selected pack to get a redeem code and claim coins below.</div>
<div class="contactBox">
<div class="contactMeta"><small id="contactLbl">WhatsApp &amp; Wallet:</small><b id="contactNum">201130810824</b></div>
<div class="contactActs">
<button class="btn" id="copyPhone">Copy</button>
<a class="btn gold" id="waBtn" href="https://wa.me/201130810824" target="_blank" rel="noopener noreferrer">WhatsApp</a>
</div>
</div>
<div class="idbar"><span><span id="idPrefix">Your ID: </span><b id="topPid">ID #----</b></span><button class="btn" id="copyPid">Copy ID</button></div>
<div class="packs" id="packs"></div>
<div class="redeem">
<label id="redeemLbl" for="redeemIn">🎟️ Have a redeem code? Enter it here to claim coins:</label>
<div class="row">
<input id="redeemIn" maxlength="24" placeholder="e.g. WAR500-A7K2">
<button class="btn gold" id="redeemBtn">Redeem</button>
</div>
</div>
<div id="pay"><div class="sp"></div><div id="payTxt">جاري تجهيز صفحة الدفع…</div></div>
</section>

<section class="screen" id="pause">
<style>#pause{align-items:center;justify-content:center;gap:12px;text-align:center}#pause h2{font-size:34px;margin:0 0 8px}#pause .col{display:flex;flex-direction:column;gap:10px;width:100%;max-width:280px}</style>
<h2 id="pauseTitle">⏸ Paused</h2>
<div class="col">
<button class="btn gold big" id="pResume">Resume</button>
<button class="btn big" id="pShop">🛒 المتجر</button>
<button class="btn" id="pMute">🔊 الصوت شغّال</button>
<button class="btn" id="pLang">🌐 English / العربية</button>
<button class="btn red" id="pQuit">Quit to Menu</button>
</div>
</section>

<section class="screen" id="over">
<style>#over{align-items:center;justify-content:center;gap:10px;text-align:center}#over h2{font-size:36px;margin:0;color:var(--red)}#over .st{background:var(--panel);border:1px solid #3b4a30;border-radius:16px;padding:12px 22px;line-height:2;font-size:17px;min-width:230px}#over .col{display:flex;flex-direction:column;gap:10px;width:100%;max-width:290px;margin-top:6px}</style>
<h2 id="overTitle">Game Over 💀</h2>
<div class="st" id="overStats"></div>
<div class="col">
<button class="btn gold big" id="oRevive">Revive ❤️ (200 🪙)</button>
<button class="btn big" id="oAgain">Play Again ⚔️</button>
<button class="btn" id="oShop">🛒 المتجر</button>
<button class="btn" id="oMenu">Main Menu</button>
</div>
</section>
</div>

<script>
(()=>{
'use strict';
const $=s=>document.querySelector(s);
const W=360,H=640,KEY='bossrush_arena_v1';
const rnd=(a,b)=>a+Math.random()*(b-a),clamp=(v,a,b)=>v<a?a:v>b?b:v,dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y),fmt=n=>Math.floor(n).toLocaleString('en-US');
const cv=$('#cv'),ctx=cv.getContext('2d');
const TAU=Math.PI*2;

/* ---------- data ---------- */
const MANUAL_TOPUP=true;
const CONTACT_PHONE_DISPLAY='201130810824';
const CONTACT_WA='201130810824';
const MAX_W_LV=10;
const WEAPONS={
 pistol:{n:'مسدس',ic:'🔫',dmg:12,rate:340,pel:1,spr:.04,spd:560,price:0,life:1.3,len:14,d:'سلاح البداية — مجاني'},
 smg:{n:'رشاش خفيف',ic:'🔫',dmg:8,rate:105,pel:1,spr:.13,spd:600,price:400,life:1.2,len:17,d:'سريع وخفيف الحركة'},
 rifle:{n:'بندقية هجومية',ic:'🪖',dmg:15,rate:130,pel:1,spr:.06,spd:680,price:900,life:1.3,len:21,d:'دقيقة وقوية'},
 shotgun:{n:'شوتجن',ic:'💥',dmg:11,rate:620,pel:6,spr:.34,spd:520,price:1300,life:.45,len:19,d:'مدمّر على المدى القريب'},
 sniper:{n:'قناص',ic:'🎯',dmg:95,rate:850,pel:1,spr:0,spd:1100,pierce:3,price:2200,life:1.2,len:27,d:'الطلقة بتخترق لحد 4 أعداء'},
 lmg:{n:'رشاش ثقيل',ic:'🔫',dmg:18,rate:90,pel:1,spr:.09,spd:700,price:2800,life:1.3,len:23,d:'تقيل وضربته قوية'},
 flame:{n:'قاذف لهب',ic:'🔥',dmg:5,rate:45,pel:1,spr:.22,spd:380,pierce:2,price:3500,life:.32,len:18,col:'#ff8a3d',d:'بيحرق اللي قدامك'},
 minigun:{n:'ميني جن',ic:'⚙️',dmg:10,rate:50,pel:1,spr:.17,spd:650,price:4500,life:1.2,len:20,d:'مطر من الرصاص'},
 laser:{n:'مدفع ليزر',ic:'⚡',dmg:34,rate:190,pel:1,spr:0,spd:1700,pierce:5,price:6500,life:1,len:22,col:'#7df9ff',d:'بيخترق الصفوف كلها'}
};
const EXPL={
 grenade:{n:'قنبلة يدوية',ic:'💣',s:'قنبلة',price:50,r:85,dmg:90,d:'بتنفجر في أكبر تجمع للأعداء'},
 rocket:{n:'صاروخ RPG',ic:'🚀',s:'صاروخ',price:150,r:120,dmg:170,d:'بيجري ورا أقرب عدو'},
 air:{n:'ضربة جوية',ic:'✈️',s:'ضربة',price:400,r:80,dmg:140,d:'8 قنابل على ساحة المعركة'},
 mine:{n:'لغم أرضي',ic:'🧨',s:'لغم',price:80,r:75,dmg:120,d:'بتحطه مكانك وبينفجر لما عدو يقرب'},
 freeze:{n:'قنبلة تجميد',ic:'🧊',s:'تجميد',price:200,d:'بتجمّد الأعداء القريبين 4 ثواني'},
 nuke:{n:'قنبلة ضخمة',ic:'☢️',s:'ضخمة',price:1500,d:'بتمسح كل الأعداء العاديين، والزعيم بياخد 35%'}
};
const PACKS=[
 {id:'pack_25',c:500,p:25,url:''},
 {id:'pack_60',c:1500,p:60,tag:'الأكثر طلباً',url:''},
 {id:'pack_150',c:4000,p:150,url:''},
 {id:'pack_350',c:10000,p:350,tag:'أحسن قيمة',url:''},
 {id:'pack_700',c:25000,p:700,tag:'باقة المحترفين',url:''},
 {id:'pack_1500',c:60000,p:1500,tag:'قوة نارية',url:''},
 {id:'pack_2800',c:125000,p:2800,tag:'مضاعف ضخم',url:''},
 {id:'pack_5000',c:250000,p:5000,tag:'باقة الزعماء',url:''}
];
const REDEEM_CODES={
 'WAR500-A7K2':500,
 'WAR500-M9P4':500,
 'WAR500-X3L8':500,
 'WAR500-R6T1':500,
 'WAR1500-B5R9':1500,
 'WAR1500-T2V6':1500,
 'WAR1500-Q8N1':1500,
 'WAR1500-K4Y7':1500,
 'WAR4000-D6W3':4000,
 'WAR4000-H9J5':4000,
 'WAR4000-P2Z8':4000,
 'WAR4000-L7C4':4000,
 'WAR10000-88M2':10000,
 'WAR10000-44X9':10000,
 'WAR10000-21P7':10000,
 'WAR10000-95V3':10000,
 'WAR25000-K1M8':25000,
 'WAR25000-P4R9':25000,
 'WAR60000-X7T2':60000,
 'WAR60000-N3V6':60000,
 'WAR125000-B9L4':125000,
 'WAR125000-Z5Q1':125000,
 'WAR250000-BOSS99':250000,
 'WAR250000-KING77':250000,
 'ARENA250':250,
 'WAR500':500,
 'WAR750':750,
 'SQUAD1000':1000,
 'WAR1500':1500,
 'ARENA2500':2500,
 'WAR4000':4000,
 'WAR6000':6000,
 'WAR10000':10000,
 'WAR25000':25000,
 'WAR60000':60000,
 'WAR125000':125000,
 'WAR250000':250000,
 'VIP20000':20000
};
const ET={
 grunt:{hp:32,r:12,sp:42,val:0,dmg:6,rate:2.4,col:'#b5654a'},
 runner:{hp:20,r:10,sp:105,val:0,dmg:6,rate:2.4,col:'#e0b341'},
 gunner:{hp:55,r:13,sp:34,val:0,dmg:5,rate:1.1,col:'#9a5ec2'},
 tank:{hp:240,r:22,sp:22,val:0,dmg:9,rate:2,col:'#6d7480'},
 boss:{hp:1200,r:38,sp:30,val:0,dmg:8,rate:1.2,col:'#e8b13a'}
};
const SMALL_SKINS={
 grunt:[
  {body:'#b5654a',trim:'#ff8a65',eye:'#4a281d',shape:'rect'},
  {body:'#c97a2b',trim:'#ffd166',eye:'#3d230a',shape:'hex'},
  {body:'#8c527a',trim:'#f4a2d8',eye:'#2b1224',shape:'diamond'},
  {body:'#4e8268',trim:'#95e1b8',eye:'#172b21',shape:'pill'}
 ],
 runner:[
  {body:'#e0b341',trim:'#fff176',eye:'#ff3b2f',shape:'rect'},
  {body:'#ff7043',trim:'#ffcc80',eye:'#ffffff',shape:'diamond'},
  {body:'#ab47bc',trim:'#ea80fc',eye:'#ffeb3b',shape:'hex'},
  {body:'#26c6da',trim:'#b2ebf2',eye:'#ff5252',shape:'pill'}
 ],
 gunner:[
  {body:'#9a5ec2',trim:'#e1bee7',eye:'#ff5964',shape:'rect'},
  {body:'#5c6bc0',trim:'#c5cae9',eye:'#ffd54f',shape:'hex'},
  {body:'#ec407a',trim:'#f8bbd0',eye:'#80deea',shape:'diamond'},
  {body:'#66bb6a',trim:'#c8e6c9',eye:'#ff8a65',shape:'pill'}
 ]
};
const EMPEROR_TIERS={
 10:{
  nameEn:'Rising Emperor',nameAr:'الإمبراطور الصاعد',
  bannerEn:'👑 Rising Emperor · Wave 10',bannerAr:'👑 الإمبراطور الصاعد · الجولة 10',
  defeatedEn:'Rising Emperor Defeated! 💥',defeatedAr:'تم إسقاط الإمبراطور الصاعد! 💥',
  form:'royal',body:'#e8b13a',trim:'#fff2a6',eye:'#ff3b2f',glow:'rgba(255,214,90,.3)',
  scale:1.05,hpMult:1.25,dmgMult:1.25,spMult:1.15,rateMult:.9,pattern:'burst6'
 },
 20:{
  nameEn:'Grand Emperor',nameAr:'الإمبراطور الأعظم',
  bannerEn:'👑 Grand Emperor · Wave 20',bannerAr:'👑 الإمبراطور الأعظم · الجولة 20',
  defeatedEn:'Grand Emperor Defeated! 💥',defeatedAr:'تم إسقاط الإمبراطور الأعظم! 💥',
  form:'hex',body:'#9b4dff',trim:'#f0c8ff',eye:'#ff2a85',glow:'rgba(185,95,255,.36)',
  scale:1.14,hpMult:1.6,dmgMult:1.55,spMult:1.35,rateMult:.76,pattern:'spiral8'
 },
 30:{
  nameEn:'Infernal Emperor',nameAr:'إمبراطور الجحيم',
  bannerEn:'👑 Infernal Emperor · Wave 30',bannerAr:'👑 إمبراطور الجحيم · الجولة 30',
  defeatedEn:'Infernal Emperor Defeated! 💥',defeatedAr:'تم إسقاط إمبراطور الجحيم! 💥',
  form:'inferno',body:'#d93829',trim:'#ffd166',eye:'#fff176',glow:'rgba(255,75,45,.42)',
  scale:1.24,hpMult:2.05,dmgMult:1.9,spMult:1.55,rateMult:.62,pattern:'storm12'
 }
};
function isEmperorWave(w){return w>=10&&w%10===0}
function getEmperorConfig(wave){
 if(EMPEROR_TIERS[wave])return Object.assign({},EMPEROR_TIERS[wave]);
 const step=Math.max(1,Math.floor(wave/10));
 const forms=['royal','hex','inferno','octa','crown'];
 const palettes=[
  {body:'#e8b13a',trim:'#fff2a6',eye:'#ff3b2f',glow:'rgba(255,214,90,.34)',pattern:'burst6'},
  {body:'#9b4dff',trim:'#f0c8ff',eye:'#ff2a85',glow:'rgba(185,95,255,.38)',pattern:'spiral8'},
  {body:'#d93829',trim:'#ffd166',eye:'#fff176',glow:'rgba(255,75,45,.44)',pattern:'storm12'},
  {body:'#19b5fe',trim:'#c8f3ff',eye:'#ffe66d',glow:'rgba(25,181,254,.36)',pattern:'spiral8'}
 ];
 const pal=palettes[(step-1)%palettes.length];
 const extra=Math.max(0,step-3);
 return Object.assign({},pal,{
  nameEn:'Overlord Emperor '+step,
  nameAr:'الإمبراطور المطلق '+step,
  bannerEn:'👑 Overlord Emperor · Wave '+wave,
  bannerAr:'👑 الإمبراطور المطلق · الجولة '+wave,
  defeatedEn:'Overlord Emperor Defeated! 💥',
  defeatedAr:'تم إسقاط الإمبراطور المطلق! 💥',
  form:forms[(step-1)%forms.length],
  scale:Math.min(1.42,1.24+extra*.05),
  hpMult:2.05+extra*.45,
  dmgMult:1.9+extra*.35,
  spMult:Math.min(2.1,1.55+extra*.12),
  rateMult:Math.max(.42,.62-extra*.05)
 });
}
const CHARS={
 omar:{n:'عمر — الجندي',ic:'🪖',hp:0,spd:1,dmg:1,regen:0,price:0,col:'#4f8a3a',hc:'#35602a',d:'متوازن — مجاني'},
 laila:{n:'ليلى — المسعفة',ic:'👩‍⚕️',hp:-10,spd:1.1,dmg:1,regen:1.2,price:800,col:'#3f7fa8',hc:'#2e5f80',d:'بتعالج نفسها تدريجياً وأسرع شوية'},
 hamza:{n:'حمزة — الحديدي',ic:'🛡️',hp:60,spd:.85,dmg:1,regen:0,price:1500,col:'#7a7f88',hc:'#555b63',d:'+60 صحة لكن حركته أبطأ'},
 salma:{n:'سلمى — القناصة',ic:'🎖️',hp:-15,spd:1,dmg:1.25,regen:0,price:2500,col:'#a8553f',hc:'#7d3b2b',d:'+25% ضرر لكل الأسلحة'}
};
const MAPS={
 jungle:{n:'غابة الزيتون',ic:'🌿',bg:'#2b3523',dc:['#252e1e','#313d28','#3a4530','#222a1c'],hp:1,coin:1,price:0,d:'الخريطة الأساسية — مجانية'},
 desert:{n:'صحراء سيناء',ic:'🏜️',bg:'#a58b52',dc:['#957c46','#b49a60','#8a7340','#c2a96f'],hp:1.15,coin:1.25,price:600,d:'أعداء أقوى 15% — كوينات +25%'},
 snow:{n:'جبال الثلج',ic:'❄️',bg:'#aab8c4',dc:['#9aa9b6','#bfccd8','#8c9ba8','#d3dde6'],hp:1.3,coin:1.5,price:1500,d:'أعداء أقوى 30% — كوينات +50%'},
 city:{n:'مدينة الليل',ic:'🏙️',bg:'#262a33',dc:['#1f232b','#30343e','#3a3f4b','#1a1d24'],hp:1.5,coin:2,price:3000,d:'أعداء أقوى 50% — كوينات ×2'}
};
const cs=()=>CHARS[S.char]||CHARS.omar;
const EXKEYS=['grenade','mine','freeze','rocket','air','nuke'];

/* ---------- save ---------- */
let S={coins:300,own:{pistol:1},wCount:{},wLv:{},eq:'pistol',ex:{grenade:3,rocket:0,air:0,nuke:0,mine:0,freeze:0},armor:0,dmgLv:0,best:0,mute:false,lang:'en',name:'',pid:'',kills:0,char:'omar',map:'jungle',ownC:{omar:1},ownM:{jungle:1},usedCodes:{}};
try{
 const r=JSON.parse(localStorage.getItem(KEY)||localStorage.getItem('sahet_harb_v1')||'null');
 if(r&&typeof r==='object'){
  S=Object.assign(S,r);
  S.own=Object.assign({pistol:1},S.own);
  S.wCount=Object.assign({},S.wCount);
  S.wLv=Object.assign({},S.wLv);
  S.ex=Object.assign({grenade:0,rocket:0,air:0,nuke:0,mine:0,freeze:0},S.ex);
  S.ownC=Object.assign({omar:1},S.ownC);
  S.ownM=Object.assign({jungle:1},S.ownM);
  S.usedCodes=Object.assign({},S.usedCodes);
 }
}catch(e){}
if(!S.pid)S.pid=Math.random().toString(36).slice(2,6).toUpperCase();
const wCountOf=id=>Math.max(S.own[id]?1:0,S.wCount[id]||0);
const wCurrentPrice=id=>{
 const w=WEAPONS[id];
 if(!S.own[id])return w.price||0;
 const extraBuys=Math.max(0,wCountOf(id)-1);
 const base=Math.max(250,w.price||300);
 return Math.round(base*Math.pow(1.35,extraBuys));
};
const wLevel=id=>clamp(S.wLv[id]||0,0,MAX_W_LV);
const wUpgradePrice=id=>{const base=Math.max(180,Math.round((WEAPONS[id].price||250)*.35));return Math.round(base*(1+wLevel(id)*.55))};
const wDmgMult=id=>1+.12*wLevel(id)+.08*Math.max(0,wCountOf(id)-1);
const wRateMs=id=>Math.max(32,Math.round(WEAPONS[id].rate*Math.pow(.965,wLevel(id))));
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}if(window.__onSave)window.__onSave(S)};
setInterval(save,3000);

/* ---------- i18n ---------- */
const I18N={
 en:{
  title:'BossRush',
  tagline:'Clear waves, defeat bosses, and gear up',
  namePh:'Your name',
  bestWave:'Best wave',
  play:'Start Battle ⚔️',
  shop:'🛒 Shop',
  topup:'🪙 Top Up Coins',
  soundOn:'🔊 Sound On',
  soundOff:'🔇 Sound Muted',
  langBtn:'🌐 Language: EN (عربي)',
  tip1:'Drag on screen to move — aiming and firing are automatic.',
  tip2:'Tap explosion buttons below to throw. (Keys: Arrows/WASD, 1–6)',
  shopTitle:'Shop',
  tabW:'🔫 Weapons',tabE:'💣 Explosives',tabU:'🛡️ Upgrades',tabC:'🧑‍✈️ Heroes',tabM:'🗺️ Maps',
  equipped:'Equipped ✔',equip:'Equip',upgradeBtn:'⬆️ Lv.',buy:'🪙 ',buyMore:'🪙 ',
  wLvLbl:'Lv. ',wDmgBonus:' · +12% DMG/Lv',wCopyBonus:' · +8% DMG/copy (Endless)',
  ownedCount:'Owned: ',x5:'×5 · ',
  select:'Select',maxLv:'Max Level',
  topTitle:'Top Up Coins',
  topNote:'Manual top-up mode is active via WhatsApp / Wallet 201130810824. Send your ID and selected pack to get a redeem code and claim coins below.',
  contactLbl:'WhatsApp & Wallet:',copyPhone:'Copy',copiedPhone:'Copied ',waBtn:'WhatsApp',
  yourId:'Your ID: ',copyId:'Copy ID',copiedId:'Copied ID ',
  redeemLbl:'🎟️ Have a redeem code? Enter it here to claim coins:',
  redeemPh:'e.g. WAR500-A7K2',redeemBtn:'Redeem',
  openingPay:'Opening checkout for ',
  addLinkToast:'Manual top-up active — send your ID to 201130810824',
  manualPackToast:'Manual top-up: send ID #',
  redeemEmpty:'Enter a redeem code first',
  redeemUsed:'This code has already been used',
  redeemInvalid:'Invalid redeem code',
  redeemOk:'Claimed +',
  pauseTitle:'⏸ Paused',resume:'Resume',quit:'Quit to Menu',
  overTitle:'Game Over 💀',
  revive:'Revive ❤️ (200 🪙)',playAgain:'Play Again ⚔️',mainMenu:'Main Menu',
  reachedWave:'Reached Wave ',enemiesKilled:'Enemies defeated: ',earnedCoins:'Earned: ',
  revivedToast:'Back in the fight! ❤️',
  noCoins:'Not enough coins — tap ＋ to top up',
  bought:'Bought ',equippedMark:' and equipped ✔',unlocked:'Unlocked ',upgraded:'Upgraded ✔',
  outOfEx:'Out of stock! Buy in Shop 🛒',noTargets:'No enemies on screen',
  minePlanted:'🧨 Mine planted',frozenToast:'🧊 Frozen!',airToast:'✈️ Air strike incoming!',
  wave:'Wave ',bossWave:'👑 Arena Boss · Wave ',bossDefeated:'Arena Boss Defeated! 💥',
  victory:'Wave Clear! +',bossName:'Arena Boss',
  level:'Level ',
  w:{
   pistol:{n:'Pistol',d:'Starter weapon — free'},
   smg:{n:'Light SMG',d:'Fast and nimble'},
   rifle:{n:'Assault Rifle',d:'Accurate and strong'},
   shotgun:{n:'Shotgun',d:'Devastating at close range'},
   sniper:{n:'Sniper',d:'Pierces up to 4 enemies'},
   lmg:{n:'Heavy LMG',d:'Heavy frame, strong punch'},
   flame:{n:'Flamethrower',d:'Burns enemies ahead'},
   minigun:{n:'Minigun',d:'Hail of bullets'},
   laser:{n:'Laser Cannon',d:'Pierces entire lines'}
  },
  e:{
   grenade:{n:'Frag Grenade',s:'Grenade',d:'Explodes on largest enemy cluster'},
   rocket:{n:'RPG Rocket',s:'Rocket',d:'Chases the nearest enemy'},
   air:{n:'Air Strike',s:'Strike',d:'8 bombs across the battlefield'},
   mine:{n:'Land Mine',s:'Mine',d:'Plant at your spot; detonates near enemies'},
   freeze:{n:'Freeze Bomb',s:'Freeze',d:'Freezes nearby enemies for 4s'},
   nuke:{n:'Mega Nuke',s:'Nuke',d:'Wipes regular foes; boss takes 35%'}
  },
  c:{
   omar:{n:'Omar — Soldier',d:'Balanced — free'},
   laila:{n:'Layla — Medic',d:'Gradual self-heal and slightly faster'},
   hamza:{n:'Hamza — Ironclad',d:'+60 HP but slower movement'},
   salma:{n:'Salma — Marksman',d:'+25% damage with all weapons'}
  },
  m:{
   jungle:{n:'Olive Woods',d:'Starter map — free'},
   desert:{n:'Sinai Desert',d:'Enemies +15% HP — Coins +25%'},
   snow:{n:'Snow Peaks',d:'Enemies +30% HP — Coins +50%'},
   city:{n:'Night City',d:'Enemies +50% HP — Coins ×2'}
  },
  u:{
   armor:{n:'Armor',d:'+25 max HP per level'},
   dmgLv:{n:'High-Caliber Ammo',d:'+10% damage for all weapons'}
  },
  tags:{mostPop:'Most Popular',bestVal:'Best Value'}
 },
 ar:{
  title:'ميدان الزعماء',
  tagline:'خلّص الموجات، اهزم الزعماء، وسلّح نفسك',
  namePh:'اسمك',
  bestWave:'أفضل موجة',
  play:'ابدأ المعركة ⚔️',
  shop:'🛒 المتجر',
  topup:'🪙 شحن كوينات',
  soundOn:'🔊 الصوت شغّال',
  soundOff:'🔇 الصوت مقفول',
  langBtn:'🌐 اللغة: عربي (English)',
  tip1:'اسحب صباعك على الشاشة عشان تتحرك — التصويب والضرب أوتوماتيك.',
  tip2:'اضغط على أزرار المتفجرات تحت عشان ترميها. (كيبورد: الأسهم أو WASD، والأرقام 1–6)',
  shopTitle:'المتجر',
  tabW:'🔫 أسلحة',tabE:'💣 متفجرات',tabU:'🛡️ تطويرات',tabC:'🧑‍✈️ شخصيات',tabM:'🗺️ خرائط',
  equipped:'مجهّز ✔',equip:'جهّز',upgradeBtn:'⬆️ تطوير ',buy:'🪙 ',buyMore:'🪙 ',
  wLvLbl:'مستوى ',wDmgBonus:' · +12% ضرر/مستوى',wCopyBonus:' · +8% ضرر/شراء (مستمر بلا حدود)',
  ownedCount:'معاك: ',x5:'×5 · ',
  select:'اختار',maxLv:'أقصى مستوى',
  topTitle:'شحن كوينات',
  topNote:'وضع الشحن اليدوي مفعّل على واتساب / محفظة 201130810824. ابعت معرّف حسابك (ID) والباقة المطلوبة للحصول على كود شحن وتفعيله بالأسفل.',
  contactLbl:'واتساب ومحفظة:',copyPhone:'نسخ الرقم',copiedPhone:'تم نسخ الرقم ',waBtn:'واتساب',
  yourId:'معرّف حسابك: ',copyId:'نسخ ID',copiedId:'تم نسخ المعرّف ',
  redeemLbl:'🎟️ معاك كود شحن؟ اكتبه هنا لاستلام الكوينات:',
  redeemPh:'مثال: WAR500-A7K2',redeemBtn:'تفعيل',
  openingPay:'جاري فتح صفحة الدفع لـ ',
  addLinkToast:'الشحن اليدوي مفعّل — ابعت معرّف حسابك على 201130810824',
  manualPackToast:'شحن يدوي: أرسل ID #',
  redeemEmpty:'اكتب كود الشحن أولاً',
  redeemUsed:'تم استخدام هذا الكود من قبل',
  redeemInvalid:'كود الشحن غير صحيح',
  redeemOk:'تم شحن +',
  pauseTitle:'⏸ إيقاف مؤقت',resume:'كمّل',quit:'اخرج للقائمة',
  overTitle:'انتهت المعركة 💀',
  revive:'إحياء ❤️ (200 🪙)',playAgain:'ألعب تاني ⚔️',mainMenu:'القائمة الرئيسية',
  reachedWave:'وصلت للموجة ',enemiesKilled:'أعداء اتقتلوا: ',earnedCoins:'كسبت: ',
  revivedToast:'رجعت للمعركة! ❤️',
  noCoins:'الكوينات مش كفاية — اشحن من زر ＋',
  bought:'اشتريت ',equippedMark:' وجهّزته ✔',unlocked:'فتحت ',upgraded:'تم التطوير ✔',
  outOfEx:'خلصت! اشتري من المتجر 🛒',noTargets:'مفيش أعداء على الشاشة',
  minePlanted:'🧨 اتزرع لغم',frozenToast:'🧊 اتجمّدوا!',airToast:'✈️ ضربة جوية قادمة!',
  wave:'الموجة ',bossWave:'👑 زعيم الميدان · الجولة ',bossDefeated:'تم إسقاط زعيم الميدان! 💥',
  victory:'نهاية الجولة! +',bossName:'زعيم الميدان',
  level:'مستوى ',
  w:{
   pistol:{n:'مسدس',d:'سلاح البداية — مجاني'},
   smg:{n:'رشاش خفيف',d:'سريع وخفيف الحركة'},
   rifle:{n:'بندقية هجومية',d:'دقيقة وقوية'},
   shotgun:{n:'شوتجن',d:'مدمّر على المدى القريب'},
   sniper:{n:'قناص',d:'الطلقة بتخترق لحد 4 أعداء'},
   lmg:{n:'رشاش ثقيل',d:'تقيل وضربته قوية'},
   flame:{n:'قاذف لهب',d:'بيحرق اللي قدامك'},
   minigun:{n:'ميني جن',d:'مطر من الرصاص'},
   laser:{n:'مدفع ليزر',d:'بيخترق الصفوف كلها'}
  },
  e:{
   grenade:{n:'قنبلة يدوية',s:'قنبلة',d:'بتنفجر في أكبر تجمع للأعداء'},
   rocket:{n:'صاروخ RPG',s:'صاروخ',d:'بيجري ورا أقرب عدو'},
   air:{n:'ضربة جوية',s:'ضربة',d:'8 قنابل على ساحة المعركة'},
   mine:{n:'لغم أرضي',s:'لغم',d:'بتحطه مكانك وبينفجر لما عدو يقرب'},
   freeze:{n:'قنبلة تجميد',s:'تجميد',d:'بتجمّد الأعداء القريبين 4 ثواني'},
   nuke:{n:'قنبلة ضخمة',s:'ضخمة',d:'بتمسح كل الأعداء العاديين، والزعيم بياخد 35%'}
  },
  c:{
   omar:{n:'عمر — الجندي',d:'متوازن — مجاني'},
   laila:{n:'ليلى — المسعفة',d:'بتعالج نفسها تدريجياً وأسرع شوية'},
   hamza:{n:'حمزة — الحديدي',d:'+60 صحة لكن حركته أبطأ'},
   salma:{n:'سلمى — القناصة',d:'+25% ضرر لكل الأسلحة'}
  },
  m:{
   jungle:{n:'غابة الزيتون',d:'الخريطة الأساسية — مجانية'},
   desert:{n:'صحراء سيناء',d:'أعداء أقوى 15% — كوينات +25%'},
   snow:{n:'جبال الثلج',d:'أعداء أقوى 30% — كوينات +50%'},
   city:{n:'مدينة الليل',d:'أعداء أقوى 50% — كوينات ×2'}
  },
  u:{
   armor:{n:'درع',d:'+25 صحة لكل مستوى'},
   dmgLv:{n:'ذخيرة قوية',d:'+10% ضرر لكل الأسلحة'}
  },
  tags:{mostPop:'الأكثر طلباً',bestVal:'أحسن قيمة'}
 }
};
const L=()=>I18N[S.lang]||I18N.en;
const wInfo=id=>L().w[id]||WEAPONS[id];
const eInfo=id=>L().e[id]||EXPL[id];
const cInfo=id=>L().c[id]||CHARS[id];
const mInfo=id=>L().m[id]||MAPS[id];
function bossLabel(e){
 if(!e||!e.emp)return L().bossName;
 return S.lang==='ar'?e.emp.nameAr:e.emp.nameEn;
}
function getSmallSkin(e){
 const list=SMALL_SKINS[e.t];
 if(!list)return null;
 return list[(e.skin||0)%list.length];
}
function buildWaLink(pack){
 const baseMsg=S.lang==='ar'
  ?`مرحباً، أريد شحن كوينات في لعبة ميدان الزعماء (BossRush) — معرّف حسابي: #${S.pid}`
  :`Hello, I want to top up coins in BossRush — Player ID: #${S.pid}`;
 const msg=pack
  ?(S.lang==='ar'
   ?`${baseMsg} — الباقة: ${fmt(pack.c)} كوين (${pack.p} ج.م)`
   :`${baseMsg} — Pack: ${fmt(pack.c)} coins (${pack.p} EGP)`)
  :baseMsg;
 return `https://wa.me/${CONTACT_WA}?text=${encodeURIComponent(msg)}`;
}
function syncWaLink(pack){
 const wa=$('#waBtn');
 if(wa)wa.href=buildWaLink(pack||null);
}
function applyLang(){
 const isAr=S.lang==='ar';
 document.documentElement.lang=isAr?'ar':'en';
 document.documentElement.dir=isAr?'rtl':'ltr';
 document.title=L().title+' — BossRush';
 $('#menuTitle').textContent=L().title;
 $('#menuTag').textContent=L().tagline;
 $('#nameIn').placeholder=L().namePh;
 $('#bestLbl').textContent=L().bestWave;
 $('#bPlay').textContent=L().play;
 $('#bShop').textContent=L().shop;
 $('#bTop').textContent=L().topup;
 $('#tip1').textContent=L().tip1;
 $('#tip2').textContent=L().tip2;
 $('#shopTitle').textContent=L().shopTitle;
 document.querySelector('.tabs button[data-t="w"]').textContent=L().tabW;
 document.querySelector('.tabs button[data-t="e"]').textContent=L().tabE;
 document.querySelector('.tabs button[data-t="u"]').textContent=L().tabU;
 document.querySelector('.tabs button[data-t="c"]').textContent=L().tabC;
 document.querySelector('.tabs button[data-t="m"]').textContent=L().tabM;
 $('#topTitle').textContent=L().topTitle;
 $('#topNote').textContent=L().topNote;
 if($('#contactLbl'))$('#contactLbl').textContent=L().contactLbl;
 if($('#contactNum'))$('#contactNum').textContent=CONTACT_PHONE_DISPLAY;
 if($('#copyPhone'))$('#copyPhone').textContent=L().copyPhone;
 if($('#waBtn'))$('#waBtn').textContent=L().waBtn;
 $('#copyPid').textContent=L().copyId;
 $('#redeemLbl').textContent=L().redeemLbl;
 $('#redeemIn').placeholder=L().redeemPh;
 $('#redeemBtn').textContent=L().redeemBtn;
 $('#pauseTitle').textContent=L().pauseTitle;
 $('#pResume').textContent=L().resume;
 $('#pQuit').textContent=L().quit;
 $('#overTitle').textContent=L().overTitle;
 $('#oRevive').textContent=L().revive;
 $('#oAgain').textContent=L().playAgain;
 $('#oShop').textContent=L().shop;
 $('#oMenu').textContent=L().mainMenu;
 const lb=L().langBtn;
 $('#bLang').textContent=lb;$('#pLang').textContent=lb;
 setMuteLabels();refreshCoins();renderShop();renderExBar();renderPacks();syncWaLink();
}

/* ---------- audio ---------- */
let ac=null,nb=null,lastS=0;
function initAudio(){if(ac)return;try{ac=new(window.AudioContext||window.webkitAudioContext)();const l=ac.sampleRate*.5;nb=ac.createBuffer(1,l,ac.sampleRate);const d=nb.getChannelData(0);for(let i=0;i<l;i++)d[i]=Math.random()*2-1}catch(e){ac=null}}
function tone(f,d,type,v,slide){if(!ac||S.mute)return;try{const t=ac.currentTime,o=ac.createOscillator(),g=ac.createGain();o.type=type||'square';o.frequency.setValueAtTime(f,t);if(slide)o.frequency.exponentialRampToValueAtTime(Math.max(30,f+slide),t+d);g.gain.setValueAtTime(v||.04,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g);o.connect(ac.destination);o.start(t);o.stop(t+d)}catch(e){}}
function noise(d,v,fr){if(!ac||S.mute||!nb)return;try{const t=ac.currentTime,s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();s.buffer=nb;f.type='lowpass';f.frequency.setValueAtTime(fr||900,t);f.frequency.exponentialRampToValueAtTime(120,t+d);g.gain.setValueAtTime(v||.2,t);g.gain.exponentialRampToValueAtTime(.0001,t+d);s.connect(f);f.connect(g);f.connect(ac.destination);s.start(t);s.stop(t+d)}catch(e){}}
function sfx(k){const n=performance.now();
 if(k==='shot'){if(n-lastS<65)return;lastS=n;tone(260,.06,'square',.025,-140)}
 else if(k==='boom'){noise(.45,.22,1100)}
 else if(k==='big'){noise(1.1,.35,1600);tone(70,.8,'sawtooth',.08,-40)}
 else if(k==='hurt'){tone(140,.15,'sawtooth',.06,-60)}
 else if(k==='coin'){tone(880,.07,'sine',.03,300)}
 else if(k==='throw'){tone(400,.15,'triangle',.04,200)}
 else if(k==='rocket'){noise(.5,.12,2400);tone(180,.4,'sawtooth',.04,300)}
 else if(k==='buy'){tone(660,.08,'sine',.05,0);setTimeout(()=>tone(990,.12,'sine',.05,0),80)}
 else if(k==='bad'){tone(160,.18,'square',.04,-60)}
}
function setMuteLabels(){const t=S.mute?L().soundOff:L().soundOn;$('#bMute').textContent=t;$('#pMute').textContent=t}

/* ---------- ui helpers ---------- */
const keys=new Set();
let state='menu',shopFrom='menu',tab='w',G=null,toastT=0;
function show(id){document.querySelectorAll('.screen').forEach(s=>s.classList.toggle('on',s.id===id))}
function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('on');clearTimeout(toastT);toastT=setTimeout(()=>e.classList.remove('on'),1800)}
function refreshCoins(){const c=fmt(S.coins);$('#menuCoins').textContent=c;$('#shopCoins').textContent=c;$('#topCoins').textContent=c;$('#menuBest').textContent=S.best;const ni=$('#nameIn');if(document.activeElement!==ni)ni.value=S.name||'';$('#menuLv').textContent=L().level+(Math.floor(Math.sqrt(S.kills/8))+1)+' · ID #'+S.pid;if($('#idPrefix'))$('#idPrefix').textContent=L().yourId;if($('#topPid'))$('#topPid').textContent='ID #'+S.pid;$('#menuSel').textContent=MAPS[S.map].ic+' '+mInfo(S.map).n+' · '+cs().ic+' '+cInfo(S.char).n}
function hud(on){$('#pauseBtn').style.display=on?'block':'none';$('#exbar').style.display=on?'flex':'none'}
function renderExBar(){
 $('#exbar').innerHTML=EXKEYS.map(k=>`<button class="exb ${S.ex[k]?'':'zero'}" data-k="${k}"><span class="i">${EXPL[k].ic}</span><small>${eInfo(k).s}</small><i class="n">${S.ex[k]}</i></button>`).join('');
}
$('#exbar').addEventListener('pointerdown',e=>{const b=e.target.closest('.exb');if(!b)return;e.stopPropagation();useEx(b.dataset.k)});

/* ---------- shop ---------- */
const spend=c=>{if(S.coins>=c){S.coins-=c;save();return true}toast(L().noCoins);sfx('bad');return false};
function dps(w,id,lv){const cnt=id?wCountOf(id):1;const effDmg=w.dmg*(1+.12*(lv||0)+.08*Math.max(0,cnt-1));const effRate=Math.max(32,w.rate*Math.pow(.965,(lv||0)));return effDmg*w.pel*1000/effRate}
function renderShop(){
 let h='';
 if(tab==='w'){
  for(const [id,w] of Object.entries(WEAPONS)){
   const wi=wInfo(id),own=S.own[id],eq=S.eq===id,lv=wLevel(id),cnt=wCountOf(id),buyPr=wCurrentPrice(id),upPr=wUpgradePrice(id);
   const pct=clamp(dps(w,id,lv)/420*100,6,100);
   const metaTxt=`${L().wLvLbl}${lv}/${MAX_W_LV}${L().wDmgBonus} · ×${cnt}${L().wCopyBonus}`;
   let actHtml='';
   if(!own){
    actHtml=`<button class="btn gold" data-a="buyw" data-id="${id}">${L().buy}${fmt(buyPr)}</button>`;
   }else{
    actHtml+=eq?`<button class="btn dis" disabled>${L().equipped}</button>`:`<button class="btn" data-a="eq" data-id="${id}">${L().equip}</button>`;
    actHtml+=`<button class="btn gold" data-a="buyw" data-id="${id}">${L().buyMore}${fmt(buyPr)}</button>`;
    if(lv<MAX_W_LV){
     actHtml+=`<button class="btn" data-a="upw" data-id="${id}">${L().upgradeBtn}${lv+1} · 🪙${fmt(upPr)}</button>`;
    }
   }
   h+=`<div class="card ${eq?'eq':''}"><div class="ic">${w.ic}</div><div class="inf"><b>${wi.n}</b><small>${wi.d}</small><small style="color:var(--acc)">${metaTxt}</small><div class="bar"><i style="width:${pct}%"></i></div></div><div class="act">${actHtml}</div></div>`;
  }
 }else if(tab==='e'){
  for(const k of EXKEYS){const x=EXPL[k],xi=eInfo(k);
   h+=`<div class="card"><div class="ic">${x.ic}</div><div class="inf"><b>${xi.n}</b><small>${xi.d}</small><small>${L().ownedCount}<b style="color:var(--acc)">${S.ex[k]}</b></small></div><div class="act"><button class="btn gold" data-a="buye" data-id="${k}" data-n="1">${L().buy}${fmt(x.price)}</button><button class="btn" data-a="buye" data-id="${k}" data-n="5">${L().x5}${fmt(x.price*5)}</button></div></div>`;
  }
 }else{
  if(tab==='c'||tab==='m'){
   const src=tab==='c'?CHARS:MAPS,own=tab==='c'?S.ownC:S.ownM,cur=tab==='c'?S.char:S.map,sfx2=tab==='c'?'c':'m';
   for(const [id,o] of Object.entries(src)){
    const oi=tab==='c'?cInfo(id):mInfo(id);
    h+=`<div class="card ${cur===id?'eq':''}"><div class="ic">${o.ic}</div><div class="inf"><b>${oi.n}</b><small>${oi.d}</small></div><div class="act">${own[id]?(cur===id?`<button class="btn dis" disabled>${L().equipped}</button>`:`<button class="btn" data-a="eq${sfx2}" data-id="${id}">${L().select}</button>`):`<button class="btn gold" data-a="buy${sfx2}" data-id="${id}">${L().buy}${fmt(o.price)}</button>`}</div></div>`;
   }
  }else{
  const up=[{id:'armor',ic:'🛡️',n:L().u.armor.n,d:L().u.armor.d,lv:S.armor,base:300},{id:'dmgLv',ic:'🔥',n:L().u.dmgLv.n,d:L().u.dmgLv.d,lv:S.dmgLv,base:400}];
  for(const u of up){
   const max=u.lv>=5,pr=u.base*(u.lv+1);
   h+=`<div class="card"><div class="ic">${u.ic}</div><div class="inf"><b>${u.n}</b><small>${u.d}</small><div class="pips">${[0,1,2,3,4].map(i=>`<i class="${i<u.lv?'f':''}"></i>`).join('')}</div></div><div class="act">${max?`<button class="btn dis" disabled>${L().maxLv}</button>`:`<button class="btn gold" data-a="up" data-id="${u.id}">${L().buy}${fmt(pr)}</button>`}</div></div>`;
  }
  }
 }
 $('#shopBody').innerHTML=h;refreshCoins();
}
$('#shopBody').addEventListener('click',e=>{
 const b=e.target.closest('button[data-a]');if(!b||b.disabled)return;
 const a=b.dataset.a,id=b.dataset.id,n=+b.dataset.n||1;
 if(a==='eq'){S.eq=id;save();sfx('buy')}
 else if(a==='buyw'){const pr=wCurrentPrice(id);if(spend(pr)){const wasOwn=!!S.own[id];S.own[id]=1;S.wCount[id]=wCountOf(id)+1;if(!S.wLv[id])S.wLv[id]=0;S.eq=id;save();sfx('buy');toast(wasOwn?(wInfo(id).n+' ×'+wCountOf(id)+' ✔'):(L().bought+wInfo(id).n+L().equippedMark))}}
 else if(a==='upw'){const curLv=wLevel(id);if(curLv<MAX_W_LV&&spend(wUpgradePrice(id))){S.wLv[id]=curLv+1;save();sfx('buy');toast(wInfo(id).n+' · '+L().wLvLbl+(curLv+1)+' ✔')}}
 else if(a==='buye'){if(spend(EXPL[id].price*n)){S.ex[id]+=n;save();sfx('buy');toast('+'+n+' '+eInfo(id).n)}}
 else if(a==='eqc'){S.char=id;save();sfx('buy')}
 else if(a==='buyc'){if(spend(CHARS[id].price)){S.ownC[id]=1;S.char=id;save();sfx('buy');toast(L().bought+cInfo(id).n+' ✔')}}
 else if(a==='eqm'){S.map=id;save();sfx('buy')}
 else if(a==='buym'){if(spend(MAPS[id].price)){S.ownM[id]=1;S.map=id;save();sfx('buy');toast(L().unlocked+mInfo(id).n+' ✔')}}
 else if(a==='up'){const u=S[id],pr=(id==='armor'?300:400)*(u+1);if(u<5&&spend(pr)){S[id]++;save();sfx('buy');toast(L().upgraded)}}
 renderShop();
});
document.querySelectorAll('.tabs button').forEach(b=>b.addEventListener('click',()=>{tab=b.dataset.t;document.querySelectorAll('.tabs button').forEach(x=>x.classList.toggle('on',x===b));renderShop()}));
function openShop(from){shopFrom=from;renderShop();show('shop')}
$('#shopBack').onclick=()=>{show(shopFrom);refreshCoins();if(shopFrom==='pause'||shopFrom==='over')renderExBar()};
$('#shopPlus').onclick=()=>{renderPacks();syncWaLink();show('topup')};

/* ---------- top-up ---------- */
function buildCheckoutUrl(pack){
 if(!pack||!pack.url)return'';
 const u=new URL(pack.url);
 u.searchParams.set('player_id','#'+S.pid);
 u.searchParams.set('pack_id',pack.id);
 u.searchParams.set('coins',String(pack.c));
 u.searchParams.set('amount',String(pack.p));
 return u.toString();
}
function renderPacks(){
 $('#packs').innerHTML=PACKS.map((p,i)=>`<div class="pack" data-i="${i}">${p.tag?`<span class="tag">${p.tag}</span>`:''}<span class="e">🪙</span><span class="c">${fmt(p.c)}</span><span class="p">${fmt(p.p)} ج.م</span></div>`).join('');
 refreshCoins();
}
$('#packs').addEventListener('click',e=>{
 const c=e.target.closest('.pack');if(!c)return;
 const idx=+c.dataset.i,p=PACKS[idx];
 if(!p)return;
 syncWaLink(p);
 const order={playerId:'#'+S.pid,packId:p.id,coins:p.c,amount:p.p,phone:CONTACT_PHONE_DISPLAY,mode:MANUAL_TOPUP?'manual':'gateway',at:new Date().toISOString()};
 try{localStorage.setItem(KEY+'_pending_topup',JSON.stringify(order))}catch(_){}
 if(window.__topup){window.__topup(idx,p,order);return}
 if(MANUAL_TOPUP||!p.url){
  const ri=$('#redeemIn');
  if(ri){ri.focus();try{ri.scrollIntoView({behavior:'smooth',block:'center'})}catch(_){}}
  toast(`${L().manualPackToast}${S.pid} → ${CONTACT_PHONE_DISPLAY}`);
  sfx('buy');
  return;
 }
 const checkoutUrl=buildCheckoutUrl(p);
 if(checkoutUrl){
  $('#payTxt').innerHTML=`${L().openingPay}<b>ID #${S.pid}</b><br>${fmt(p.c)} 🪙 · ${fmt(p.p)} EGP / ج.م`;
  $('#pay').classList.add('on');
  window.open(checkoutUrl,'_blank','noopener');
  setTimeout(()=>$('#pay').classList.remove('on'),1400);
  return;
 }
 toast(L().addLinkToast+'ID #'+S.pid);
 sfx('bad');
});
if($('#copyPhone'))$('#copyPhone').onclick=async()=>{
 try{await navigator.clipboard.writeText(CONTACT_PHONE_DISPLAY);toast(L().copiedPhone+CONTACT_PHONE_DISPLAY+' ✔')}catch(_){toast(CONTACT_PHONE_DISPLAY)}
};
$('#copyPid').onclick=async()=>{
 const txt='#'+S.pid;
 try{await navigator.clipboard.writeText(txt);toast(L().copiedId+txt+' ✔')}catch(_){toast(L().yourId+txt)}
};
function redeemCode(){
 const inp=$('#redeemIn');
 const code=(inp.value||'').trim().toUpperCase();
 if(!code){toast(L().redeemEmpty);sfx('bad');return}
 if(S.usedCodes[code]){toast(L().redeemUsed);sfx('bad');return}
 const reward=REDEEM_CODES[code];
 if(!reward){toast(L().redeemInvalid);sfx('bad');return}
 S.usedCodes[code]=Date.now();
 S.coins+=reward;
 save();refreshCoins();renderShop();
 inp.value='';
 sfx('buy');
 toast(L().redeemOk+fmt(reward)+' 🪙 ✔');
}
$('#redeemBtn').onclick=redeemCode;
$('#redeemIn').addEventListener('keydown',e=>{if(e.key==='Enter')redeemCode()});
$('#topBack').onclick=()=>{renderShop();show('shop')};

/* ---------- screens wiring ---------- */
$('#bPlay').onclick=startRun;
$('#bShop').onclick=()=>openShop('menu');
$('#bTop').onclick=()=>{renderPacks();syncWaLink();shopFrom='menu';show('topup');$('#topBack').onclick=()=>{show('menu');refreshCoins()}};
$('#shopPlus').addEventListener('click',()=>{$('#topBack').onclick=()=>{renderShop();show('shop')}});
const toggleMute=()=>{S.mute=!S.mute;save();setMuteLabels()};
const toggleLang=()=>{S.lang=(S.lang==='en'?'ar':'en');save();applyLang()};
$('#nameIn').addEventListener('input',e=>{S.name=e.target.value.slice(0,14);save()});
$('#bMute').onclick=toggleMute;$('#pMute').onclick=toggleMute;
$('#bLang').onclick=toggleLang;$('#pLang').onclick=toggleLang;
$('#pResume').onclick=resume;
$('#pShop').onclick=()=>openShop('pause');
$('#pQuit').onclick=()=>{save();state='menu';G=null;hud(false);refreshCoins();show('menu')};
$('#oAgain').onclick=startRun;
$('#oShop').onclick=()=>openShop('over');
$('#oMenu').onclick=()=>{state='menu';G=null;hud(false);refreshCoins();show('menu')};
$('#oRevive').onclick=()=>{
 if(!G||G.revived)return;if(!spend(200))return;
 G.revived=true;const p=G.p;p.hp=Math.round(p.max*.6);p.inv=2.5;G.eb=[];G.red=0;
 state='play';show(null);hud(true);renderExBar();toast(L().revivedToast);
};
$('#pauseBtn').addEventListener('pointerdown',e=>{e.stopPropagation();pause()});
function pause(){if(state!=='play')return;state='pause';save();show('pause');keys.clear()}
function resume(){if(state!=='pause')return;state='play';show(null);hud(true);renderExBar()}
document.addEventListener('visibilitychange',()=>{if(document.hidden)pause()});
document.addEventListener('pointerdown',initAudio);

/* ---------- game ---------- */
const deco=[];for(let i=0;i<34;i++)deco.push({x:rnd(0,W),y:rnd(0,H),r:rnd(4,16),k:i%4});

function startRun(){
 const max=100+S.armor*25+cs().hp;
 G={wave:0,p:{x:W/2,y:H-170,hp:max,max,r:11,ang:-Math.PI/2,fire:0,inv:0},
  en:[],pb:[],eb:[],fx:[],ps:[],tx:[],pr:[],mk:[],pk:[],mn:[],
  spawnLeft:0,spawnT:0,wait:0,shake:0,flash:0,red:0,banner:'',bt:0,earned:0,kills:0,revived:false,time:0};
 state='play';show(null);hud(true);renderExBar();nextWave();
}
function nextWave(){
 G.wave++;const w=G.wave,boss=w%5===0,emp=isEmperorWave(w)?getEmperorConfig(w):null;
 G.spawnLeft=boss?3+w:Math.floor(4+w*2.6);G.spawnT=1.2;G.wait=0;
 if(emp){G.banner=S.lang==='ar'?emp.bannerAr:emp.bannerEn}
 else{G.banner=boss?L().bossWave+w:L().wave+w}
 G.bt=2.2;
 if(boss)spawnEnemy('boss',W/2,-60,emp);
}
function pickType(){const w=G.wave,r=Math.random();if(w>=5&&r<.12)return'tank';if(w>=3&&r<.35)return'gunner';if(w>=2&&r<.6)return'runner';return'grunt'}
function spawnEnemy(t,x,y,emp){
 const D=ET[t],sc=t==='boss'?1+G.wave*.12:1+(G.wave-1)*.14,mh=MAPS[S.map].hp;
 const em=t==='boss'?(emp||(isEmperorWave(G.wave)?getEmperorConfig(G.wave):null)):null;
 const baseR=t==='boss'?D.r*(em?em.scale:1):D.r;
 const hp=(t==='boss'?(1200+G.wave*140)*(em?em.hpMult:1):D.hp*sc)*mh;
 const sp=D.sp*(1+Math.min(G.wave,15)*.015)*(em?em.spMult:1);
 const dmg=D.dmg*(em?em.dmgMult:1);
 const rate=D.rate*(em?em.rateMult:1);
 const initSkin=SMALL_SKINS[t]?((G.wave+Math.floor(rnd(0,SMALL_SKINS[t].length)))%SMALL_SKINS[t].length):0;
 G.en.push({t,x,y,hp,max:hp,r:baseR,sp,dmg,rate,fire:rnd(.8,2.2),hy:t==='boss'?110:rnd(70,260),ph:rnd(0,6.28),hit:0,ang:Math.PI/2,bs:0,emp:em,skin:initSkin,skinT:rnd(1.4,2.4)});
}
function ebul(x,y,a,sp,dmg){G.eb.push({x,y,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp,dmg,r:4})}
function enemyShoot(e){
 const D=ET[e.t],a=e.ang,dmg=e.dmg||D.dmg,rate=e.rate||D.rate;e.fire=rate*rnd(.8,1.2);
 if(e.t==='tank'){for(let i=-1;i<=1;i++)ebul(e.x,e.y,a+i*.22,150,dmg)}
 else if(e.t==='boss'){
  e.bs++;
  if(e.emp){
   if(e.emp.pattern==='storm12'&&e.bs%3===0){for(let i=0;i<16;i++)ebul(e.x,e.y,i/16*TAU+e.ph*1.4,155,dmg)}
   else if(e.emp.pattern==='spiral8'&&e.bs%3===0){for(let i=0;i<10;i++)ebul(e.x,e.y,i/10*TAU+e.ph,140,dmg)}
   else if(e.bs%7===0){for(let k=0;k<3;k++)spawnEnemy('runner',e.x+rnd(-30,30),e.y+30)}
   else{const spread=e.emp.pattern==='storm12'?7:6;for(let i=-Math.floor(spread/2);i<=Math.floor(spread/2);i++)ebul(e.x,e.y,a+i*.16,185,dmg)}
  }else{
   if(e.bs%4===0){for(let i=0;i<14;i++)ebul(e.x,e.y,i/14*TAU+e.ph,125,dmg)}
   else if(e.bs%7===0){for(let k=0;k<3;k++)spawnEnemy('runner',e.x+rnd(-30,30),e.y+30)}
   else for(let i=-2;i<=2;i++)ebul(e.x,e.y,a+i*.18,165,dmg);
  }
 }else ebul(e.x,e.y,a+rnd(-.08,.08),170,dmg);
 if(e.t!=='boss'&&Math.random()<.3)tone(120,.05,'square',.015,-30);
}
function floatTx(x,y,s,c){G.tx.push({x,y,s,c:c||'#ffd166',t:0})}
function burst(x,y,n,c,sp){for(let i=0;i<n;i++){const a=rnd(0,TAU),v=rnd(30,sp||180);G.ps.push({x,y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,life:rnd(.25,.6),max:.6,c:Array.isArray(c)?c[i%c.length]:c,s:rnd(2,4.5)})}}
function damageEnemy(e,d){if(e.dead)return;e.hp-=d;e.hit=.08;if(e.hp<=0)kill(e)}
function kill(e){
 e.dead=true;const D=ET[e.t],sk=getSmallSkin(e);const v=Math.round((D.val||0)*MAPS[S.map].coin);
 if(v>0){S.coins+=v;G.earned+=v;floatTx(e.x,e.y-e.r,'+'+v);sfx('coin')}
 G.kills++;S.kills++;
 burst(e.x,e.y,e.t==='boss'?60:12,[e.emp?e.emp.body:(sk?sk.body:D.col),e.emp?e.emp.trim:(sk?sk.trim:'#ffd166'),'#fff'],e.t==='boss'?300:170);
 if(e.t==='boss'){G.fx.push({x:e.x,y:e.y,r:150,t:0,dur:.9});G.shake=14;sfx('big');G.banner=e.emp?(S.lang==='ar'?e.emp.defeatedAr:e.emp.defeatedEn):L().bossDefeated;G.bt=2.4;G.pk.push({x:e.x-25,y:e.y,t:0},{x:e.x+25,y:e.y,t:0})}
 else if(Math.random()<.07)G.pk.push({x:e.x,y:e.y,t:0});
}
function hitPlayer(d){const p=G.p;if(p.inv>0||state!=='play')return;p.hp-=d;p.inv=.4;G.shake=Math.max(G.shake,6);G.red=.35;sfx('hurt');if(p.hp<=0)endGame()}
function explode(x,y,r,dmg){
 G.fx.push({x,y,r,t:0,dur:.5});G.shake=Math.max(G.shake,r>100?10:6);sfx('boom');
 burst(x,y,Math.floor(r/5),['#ffb347','#ff6a2b','#555'],r*2.2);
 for(const e of G.en){if(e.dead)continue;const d=Math.hypot(e.x-x,e.y-y);if(d<r+e.r)damageEnemy(e,dmg*(1-.5*d/(r+e.r)))}
 G.eb=G.eb.filter(b=>Math.hypot(b.x-x,b.y-y)>r);
}
function nearest(){const p=G.p;let t=null,bd=1e9;for(const e of G.en){if(e.dead||e.y<-5)continue;const d=dist(e,p);if(d<bd){bd=d;t=e}}return t}
function bestCluster(){let best=null,bc=-1;const p=G.p;for(const e of G.en){if(e.dead||e.y<0)continue;let c=0;for(const o of G.en)if(!o.dead&&Math.hypot(o.x-e.x,o.y-e.y)<85)c++;c+=e.t==='boss'?3:0;if(c>bc||(c===bc&&dist(e,p)<dist(best,p))){bc=c;best=e}}return best}
function useEx(k){
 if(state!=='play'||!G)return;
 if(!S.ex[k]){toast(L().outOfEx);sfx('bad');return}
 const p=G.p;
 if(k==='grenade'){const t=bestCluster();if(!t){toast(L().noTargets);return}S.ex[k]--;G.pr.push({k:'g',sx:p.x,sy:p.y,tx:t.x,ty:t.y,t:0});sfx('throw')}
 else if(k==='rocket'){const t=nearest();if(!t){toast(L().noTargets);return}S.ex[k]--;G.pr.push({k:'r',x:p.x,y:p.y-14,tgt:t,life:3});sfx('rocket')}
 else if(k==='mine'){S.ex[k]--;G.mn.push({x:p.x,y:p.y,t:0});sfx('throw');toast(L().minePlanted)}
 else if(k==='freeze'){S.ex[k]--;for(const e of G.en)if(!e.dead&&Math.hypot(e.x-p.x,e.y-p.y)<190)e.frz=e.t==='boss'?1.5:4;burst(p.x,p.y,45,['#9fe3ff','#fff','#6fc3ff'],300);tone(900,.4,'sine',.05,-500);toast(L().frozenToast)}
 else if(k==='air'){S.ex[k]--;for(let i=0;i<8;i++)G.mk.push({x:rnd(30,W-30),y:rnd(50,430),t:0,at:.9+i*.22});toast(L().airToast);tone(500,.5,'sawtooth',.04,-250)}
 else if(k==='nuke'){S.ex[k]--;G.flash=1;G.shake=20;sfx('big');for(const e of G.en){if(e.t==='boss')damageEnemy(e,e.max*.35);else damageEnemy(e,1e9)}G.eb=[];burst(W/2,H/2,80,['#fff','#ffd166','#ff8a3d'],420)}
 save();renderExBar();
}
function endGame(){
 state='over';save();hud(false);S.best=Math.max(S.best,G.wave);save();refreshCoins();
 $('#overStats').innerHTML=`${L().reachedWave}<b style="color:var(--acc)">${G.wave}</b><br>${L().enemiesKilled}<b>${G.kills}</b><br>${L().earnedCoins}<b style="color:var(--acc)">🪙 ${fmt(G.earned)}</b>`;
 const rv=$('#oRevive');rv.style.display=G.revived?'none':'block';rv.disabled=S.coins<200;rv.classList.toggle('dis',S.coins<200);
 show('over');
}

function shoot(){
 const p=G.p,w=WEAPONS[S.eq],mul=(1+.1*S.dmgLv)*cs().dmg*wDmgMult(S.eq);
 for(let i=0;i<w.pel;i++){
  const a=p.ang+(w.pel>1?(i/(w.pel-1)-.5)*w.spr*2+rnd(-.04,.04):rnd(-w.spr,w.spr));
  G.pb.push({x:p.x+Math.cos(a)*(w.len+6),y:p.y+Math.sin(a)*(w.len+6),vx:Math.cos(a)*w.spd,vy:Math.sin(a)*w.spd,dmg:w.dmg*mul,pierce:w.pierce||0,life:w.life,hits:w.pierce?new Set():null});
 }
 sfx('shot');
}

function update(dt){
 const p=G.p;G.time+=dt;
 let dx=0,dy=0;
 if(keys.has('ArrowLeft')||keys.has('KeyA'))dx--;if(keys.has('ArrowRight')||keys.has('KeyD'))dx++;
 if(keys.has('ArrowUp')||keys.has('KeyW'))dy--;if(keys.has('ArrowDown')||keys.has('KeyS'))dy++;
 p.x+=dx*220*dt*cs().spd;p.y+=dy*220*dt*cs().spd;if(cs().regen)p.hp=Math.min(p.max,p.hp+cs().regen*dt);p.x=clamp(p.x,14,W-14);p.y=clamp(p.y,150,H-90);
 p.inv=Math.max(0,p.inv-dt);
 const tg=nearest();
 if(tg)p.ang=Math.atan2(tg.y-p.y,tg.x-p.x);else p.ang+=(-Math.PI/2-p.ang)*Math.min(1,dt*6);
 p.fire-=dt*1000;
 if(tg&&p.fire<=0){shoot();p.fire=wRateMs(S.eq)}
 if(G.spawnLeft>0){G.spawnT-=dt;if(G.spawnT<=0&&G.en.length<18){spawnEnemy(pickType(),rnd(30,W-30),-24);G.spawnLeft--;G.spawnT=Math.max(.3,1.15-G.wave*.05)*rnd(.7,1.3)}}
 for(const e of G.en){
  if(e.dead)continue;
  e.hit=Math.max(0,e.hit-dt);if(e.frz>0){e.frz-=dt;continue}e.ph+=dt*(e.emp?1.35:1);
  if(SMALL_SKINS[e.t]){
   e.skinT=(e.skinT||2)-dt;
   if(e.skinT<=0){e.skin=((e.skin||0)+1)%SMALL_SKINS[e.t].length;e.skinT=2.2}
  }
  if(e.t==='runner'){const a=Math.atan2(p.y-e.y,p.x-e.x);e.x+=Math.cos(a)*e.sp*dt;e.y+=Math.sin(a)*e.sp*dt;e.ang=a}
  else{
   if(e.y<e.hy)e.y+=e.sp*dt*(e.t==='boss'?1.6:1.2);
   else e.x+=Math.sin(e.ph*(e.t==='boss'?(e.emp?1.15:.8):1.2))*e.sp*(e.emp?.95:.8)*dt;
   e.x=clamp(e.x,e.r,W-e.r);e.ang=Math.atan2(p.y-e.y,p.x-e.x);
   if(e.y>10){e.fire-=dt;if(e.fire<=0)enemyShoot(e)}
  }
  if(Math.hypot(e.x-p.x,e.y-p.y)<e.r+p.r){
   if(e.t==='runner'){hitPlayer(22);e.dead=true;G.fx.push({x:e.x,y:e.y,r:42,t:0,dur:.35});burst(e.x,e.y,10,['#ffb347','#ff6a2b'],160);sfx('boom')}
   else hitPlayer(10);
  }
 }
 for(const b of G.pb){
  b.life-=dt;b.x+=b.vx*dt;b.y+=b.vy*dt;
  if(b.life<=0||b.x<-20||b.x>W+20||b.y<-20||b.y>H+20){b.dead=true;continue}
  for(const e of G.en){
   if(e.dead||(b.hits&&b.hits.has(e)))continue;
   if(Math.hypot(e.x-b.x,e.y-b.y)<e.r+3){
    damageEnemy(e,b.dmg);burst(b.x,b.y,2,'#ffd166',90);
    if(b.pierce>0){b.pierce--;b.hits.add(e)}else{b.dead=true;break}
   }
  }
 }
 for(const b of G.eb){
  b.x+=b.vx*dt;b.y+=b.vy*dt;
  if(b.x<-20||b.x>W+20||b.y<-20||b.y>H+20){b.dead=true;continue}
  if(Math.hypot(b.x-p.x,b.y-p.y)<p.r+b.r){b.dead=true;hitPlayer(b.dmg)}
 }
 for(const o of G.pr){
  if(o.k==='g'){o.t+=dt/.6;if(o.t>=1){o.dead=true;explode(o.tx,o.ty,EXPL.grenade.r,EXPL.grenade.dmg)}}
  else{
   o.life-=dt;let a=-Math.PI/2;
   if(o.tgt&&!o.tgt.dead)a=Math.atan2(o.tgt.y-o.y,o.tgt.x-o.x);else{const t=nearest();if(t)o.tgt=t}
   o.a=a;o.x+=Math.cos(a)*430*dt;o.y+=Math.sin(a)*430*dt;
   G.ps.push({x:o.x,y:o.y,vx:rnd(-20,20),vy:rnd(-20,20),life:.3,max:.3,c:'#ffb347',s:3});
   let hit=false;for(const e of G.en)if(!e.dead&&Math.hypot(e.x-o.x,e.y-o.y)<e.r+8){hit=true;break}
   if(hit){o.dead=true;explode(o.x,o.y,EXPL.rocket.r,EXPL.rocket.dmg)}
   else if(o.life<=0||o.y<-30){o.dead=true}
  }
 }
 for(const m of G.mk){m.t+=dt;if(m.t>=m.at){m.dead=true;explode(m.x,m.y,EXPL.air.r,EXPL.air.dmg)}}
 for(const m of G.mn){m.t+=dt;let tr=false;for(const e of G.en)if(!e.dead&&Math.hypot(e.x-m.x,e.y-m.y)<e.r+24){tr=true;break}if(tr||m.t>90){m.dead=true;if(tr)explode(m.x,m.y,EXPL.mine.r,EXPL.mine.dmg)}}
 G.mn=G.mn.filter(m=>!m.dead);
 for(const k of G.pk){k.t+=dt;if(k.t>14){k.dead=true;continue}if(Math.hypot(k.x-p.x,k.y-p.y)<p.r+14){k.dead=true;p.hp=Math.min(p.max,p.hp+30);floatTx(p.x,p.y-16,'+30 ❤️','#ff8f8f');sfx('buy')}}
 G.en=G.en.filter(e=>!e.dead);G.pb=G.pb.filter(b=>!b.dead);G.eb=G.eb.filter(b=>!b.dead);
 G.pr=G.pr.filter(o=>!o.dead);G.mk=G.mk.filter(m=>!m.dead);G.pk=G.pk.filter(k=>!k.dead);
 if(G.spawnLeft<=0&&G.en.length===0&&state==='play'){
  if(G.wait<=0){G.wait=2.4;const bonus=Math.round((25+G.wave*10)*MAPS[S.map].coin);S.coins+=bonus;G.earned+=bonus;p.hp=Math.min(p.max,p.hp+15);G.banner=L().victory+bonus+' 🪙';G.bt=2.2;sfx('buy');S.best=Math.max(S.best,G.wave);save()}
  else{G.wait-=dt;if(G.wait<=0)nextWave()}
 }
}
function updateFx(dt){
 if(!G)return;
 for(const f of G.fx){f.t+=dt;if(f.t>=f.dur)f.dead=true}
 for(const q of G.ps){q.life-=dt;q.x+=q.vx*dt;q.y+=q.vy*dt;q.vx*=.94;q.vy*=.94}
 for(const t of G.tx){t.t+=dt;t.y-=28*dt}
 G.fx=G.fx.filter(f=>!f.dead);G.ps=G.ps.filter(q=>q.life>0);G.tx=G.tx.filter(t=>t.t<.9);
 G.shake=Math.max(0,G.shake-dt*30);G.flash=Math.max(0,G.flash-dt*1.2);G.red=Math.max(0,G.red-dt);G.bt=Math.max(0,G.bt-dt);
}

/* ---------- drawing ---------- */
function rr(x,y,w,h,r){ctx.beginPath();ctx.moveTo(x+r,y);ctx.arcTo(x+w,y,x+w,y+h,r);ctx.arcTo(x+w,y+h,x,y+h,r);ctx.arcTo(x,y+h,x,y,r);ctx.arcTo(x,y,x+w,y,r);ctx.closePath()}
function shadow(x,y,r){ctx.fillStyle='rgba(0,0,0,.3)';ctx.beginPath();ctx.ellipse(x+2,y+5,r,r*.7,0,0,TAU);ctx.fill()}
function drawSmallBody(e,c,tr,sh){
 ctx.fillStyle=c;
 if(sh==='hex'){
  ctx.beginPath();
  for(let i=0;i<6;i++){const a=i/6*TAU,px=Math.cos(a)*e.r*.92,py=Math.sin(a)*e.r*.92;if(i===0)ctx.moveTo(px,py);else ctx.lineTo(px,py)}
  ctx.closePath();ctx.fill();
 }else if(sh==='diamond'){
  ctx.beginPath();ctx.moveTo(e.r*1.05,0);ctx.lineTo(0,e.r*1.02);ctx.lineTo(-e.r*1.05,0);ctx.lineTo(0,-e.r*1.02);ctx.closePath();ctx.fill();
 }else if(sh==='pill'){
  rr(-e.r*.92,-e.r*.78,e.r*1.84,e.r*1.56,e.r*.75);ctx.fill();
 }else{
  rr(-e.r*.75,-e.r*.95,e.r*1.5,e.r*1.9,6);ctx.fill();
 }
 ctx.strokeStyle=tr;ctx.lineWidth=1.2;ctx.stroke();
}
function drawEnemy(e){
 const D=ET[e.t],sk=getSmallSkin(e);shadow(e.x,e.y,e.r+2);
 ctx.save();ctx.translate(e.x,e.y);ctx.rotate(e.ang);
 const c=e.hit>0?'#fff':(e.emp?e.emp.body:(sk?sk.body:D.col)),tr=e.hit>0?'#fff':(sk?sk.trim:'#ffd166'),leg=Math.sin(e.ph*9)*3;
 if(e.t==='tank'){
  ctx.fillStyle='#1f2328';rr(-e.r-2,-e.r*.95,e.r*2+4,e.r*.36,3);ctx.fill();
  rr(-e.r-2,e.r*.59,e.r*2+4,e.r*.36,3);ctx.fill();
  ctx.fillStyle='#3a4048';for(let tx=-e.r+2;tx<e.r;tx+=6){ctx.fillRect(tx,-e.r*.9,3,e.r*.26);ctx.fillRect(tx,e.r*.64,3,e.r*.26)}
  ctx.fillStyle=c;rr(-e.r*.88,-e.r*.62,e.r*1.76,e.r*1.24,6);ctx.fill();
  ctx.strokeStyle='#22262b';ctx.lineWidth=1.5;ctx.stroke();
  ctx.fillStyle='#353a42';ctx.fillRect(-e.r*.65,-e.r*.45,e.r*.5,e.r*.9);
  ctx.fillStyle='#1b1e22';ctx.fillRect(2,-3.5,e.r+12,7);ctx.fillStyle='#555e68';ctx.fillRect(e.r+8,-4.5,6,9);
  ctx.fillStyle=e.hit>0?'#fff':'#4d5561';ctx.beginPath();ctx.arc(0,0,e.r*.52,0,TAU);ctx.fill();
  ctx.fillStyle='#d9443a';ctx.beginPath();ctx.arc(-2,0,3.2,0,TAU);ctx.fill();
 }else if(e.t==='boss'){
  const em=e.emp;
  const trim=e.hit>0?'#fff':(em?em.trim:'#ffe28a');
  const eye=e.hit>0?'#fff':(em?em.eye:'#ff2a2a');
  if(em&&em.glow&&e.hit<=0){
   ctx.fillStyle=em.glow;
   ctx.beginPath();ctx.arc(0,0,e.r+11+Math.sin(e.ph*6)*3.5,0,TAU);ctx.fill();
  }
  ctx.fillStyle='#2a2109';rr(-e.r*.85,-e.r*.95,e.r*.6,e.r*.42,4);ctx.fill();
  rr(-e.r*.85,e.r*.53,e.r*.6,e.r*.42,4);ctx.fill();
  if(em&&em.form==='hex'){
   ctx.fillStyle=trim;
   for(let k=-2;k<=2;k++){ctx.beginPath();ctx.moveTo(-4,k*10);ctx.lineTo(-e.r-10,k*12);ctx.lineTo(-4,k*10+6);ctx.closePath();ctx.fill()}
  }else if(em&&em.form==='inferno'){
   ctx.fillStyle=trim;
   for(let k=-2;k<=2;k++){ctx.beginPath();ctx.moveTo(e.r*.4,k*9);ctx.lineTo(e.r+12,k*11);ctx.lineTo(e.r*.4,k*9+5);ctx.closePath();ctx.fill()}
  }
  ctx.fillStyle=c;
  if(em&&em.form==='hex'){
   ctx.beginPath();
   for(let i=0;i<6;i++){const a=i/6*TAU,px=Math.cos(a)*e.r*.95,py=Math.sin(a)*e.r*.95;if(i===0)ctx.moveTo(px,py);else ctx.lineTo(px,py)}
   ctx.closePath();ctx.fill();
  }else if(em&&em.form==='octa'){
   ctx.beginPath();
   for(let i=0;i<8;i++){const a=i/8*TAU,px=Math.cos(a)*e.r*.96,py=Math.sin(a)*e.r*.96;if(i===0)ctx.moveTo(px,py);else ctx.lineTo(px,py)}
   ctx.closePath();ctx.fill();
  }else{
   rr(-e.r*.78,-e.r*.82,e.r*1.56,e.r*1.64,em&&em.form==='inferno'?7:14);ctx.fill();
  }
  ctx.strokeStyle=trim;ctx.lineWidth=em?2.4:2;ctx.stroke();
  ctx.fillStyle='#3a2b09';ctx.fillRect(4,-e.r*.68,e.r+12,9);ctx.fillRect(4,e.r*.68-9,e.r+12,9);
  ctx.fillStyle='#241a04';ctx.fillRect(6,-6,e.r+18,12);
  ctx.fillStyle=trim;ctx.fillRect(e.r+16,-7,7,14);
  ctx.fillStyle='rgba(0,0,0,.38)';ctx.beginPath();ctx.arc(-2,0,e.r*.56,0,TAU);ctx.fill();
  ctx.fillStyle=eye;ctx.beginPath();ctx.arc(4,0,em?7.2:6.5,0,TAU);ctx.fill();
  ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(5.5,0,3,0,TAU);ctx.fill();
 }else if(e.t==='runner'){
  ctx.fillStyle='#1f1f1f';ctx.fillRect(-3+leg,-e.r*.72,6,4);ctx.fillRect(-3-leg,e.r*.72-4,6,4);
  drawSmallBody(e,c,tr,sk?sk.shape:'rect');
  ctx.fillStyle=Math.floor(G.time*14)%2?'#ff3b2f':'#7a1812';ctx.beginPath();ctx.arc(-e.r*.38,0,5.2,0,TAU);ctx.fill();
  ctx.fillStyle='#2a2a2a';ctx.beginPath();ctx.arc(2,0,e.r*.62,0,TAU);ctx.fill();
  ctx.fillStyle=e.hit>0?'#fff':(sk?sk.eye:'#ffef7a');ctx.fillRect(e.r*.35,-4.5,3.5,9);
 }else if(e.t==='gunner'){
  ctx.fillStyle='#222';ctx.fillRect(2,-4.5,e.r+7,3);ctx.fillRect(2,1.5,e.r+7,3);
  drawSmallBody(e,c,tr,sk?sk.shape:'rect');
  ctx.fillStyle='#321d42';ctx.beginPath();ctx.arc(-e.r*.45,0,5,0,TAU);ctx.fill();
  ctx.fillStyle='#251830';ctx.beginPath();ctx.arc(1,0,e.r*.62,0,TAU);ctx.fill();
  ctx.fillStyle=e.hit>0?'#fff':(sk?sk.eye:'#ff5964');ctx.fillRect(e.r*.35,-5,3.5,10);
 }else{
  ctx.fillStyle='#1c1c1c';ctx.fillRect(2,-2.2,e.r+8,4.4);
  ctx.fillStyle='#3d3d3d';ctx.fillRect(e.r+4,-2.8,4,5.6);
  drawSmallBody(e,c,tr,sk?sk.shape:'rect');
  ctx.fillStyle='rgba(0,0,0,.35)';rr(-e.r*.85,-e.r*.5,e.r*.45,e.r,3);ctx.fill();
  ctx.fillStyle=e.hit>0?'#fff':(sk?sk.eye:'#4a281d');ctx.beginPath();ctx.arc(1,0,e.r*.62,0,TAU);ctx.fill();
  ctx.fillStyle=e.hit>0?'#fff':tr;ctx.fillRect(e.r*.35,-4,3,8);
 }
 ctx.restore();
 if(e.frz>0){ctx.fillStyle='rgba(140,210,255,.55)';ctx.beginPath();ctx.arc(e.x,e.y,e.r+3,0,TAU);ctx.fill()}
 if(e.hp<e.max&&e.t!=='boss'){ctx.fillStyle='#000';ctx.fillRect(e.x-e.r,e.y-e.r-9,e.r*2,3.5);ctx.fillStyle='#e0553a';ctx.fillRect(e.x-e.r,e.y-e.r-9,e.r*2*Math.max(0,e.hp/e.max),3.5)}
}
function drawPlayer(){
 const p=G.p,w=WEAPONS[S.eq],C=cs();shadow(p.x,p.y,14);
 ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.ang);
 const flash=p.inv>0&&Math.floor(G.time*20)%2;
 ctx.fillStyle='#181a17';ctx.fillRect(4,-2.8,w.len+5,5.6);
 ctx.fillStyle='#4a5248';ctx.fillRect(6,-1.6,w.len-2,3.2);
 if(S.eq==='minigun'||S.eq==='shotgun'){ctx.fillStyle='#181a17';ctx.fillRect(4,-5,w.len+1,10)}
 if(S.eq==='laser'){ctx.fillStyle='#7df9ff';ctx.fillRect(8,-1.5,w.len,3)}
 if(S.eq==='flame'){ctx.fillStyle='#d96b27';ctx.fillRect(6,-3.5,w.len,7)}
 ctx.fillStyle=flash?'#fff':C.col;
 rr(-2,-11,11,5,2.5);ctx.fill();
 rr(-2,6,11,5,2.5);ctx.fill();
 ctx.fillStyle='#d9b88a';ctx.beginPath();ctx.arc(9,-7,2.4,0,TAU);ctx.arc(9,7,2.4,0,TAU);ctx.fill();
 ctx.fillStyle=flash?'#fff':C.col;
 rr(-8,-12,15,24,7);ctx.fill();
 ctx.strokeStyle='rgba(0,0,0,.35)';ctx.lineWidth=1.4;ctx.stroke();
 ctx.fillStyle=flash?'#fff':'#252b22';
 rr(-11,-6.5,5,13,2.5);ctx.fill();
 ctx.fillStyle=flash?'#fff':C.hc;
 ctx.beginPath();ctx.arc(0,0,7.8,0,TAU);ctx.fill();
 ctx.fillStyle='#7df9ff';
 rr(4.2,-5,3,10,1.5);ctx.fill();
 ctx.restore();
}
function drawHud(){
 const p=G.p;
 ctx.fillStyle='rgba(0,0,0,.45)';ctx.fillRect(0,0,W,52);
 ctx.fillStyle='#3a1111';rr(54,10,150,14,7);ctx.fill();
 const r=Math.max(0,p.hp/p.max);ctx.fillStyle=r>.5?'#6fbf5a':r>.25?'#e8b13a':'#d9443a';rr(54,10,150*r,14,7);ctx.fill();
 ctx.font='700 11px Cairo,Tahoma,sans-serif';ctx.textAlign='center';ctx.fillStyle='#fff';ctx.fillText('‪'+Math.ceil(Math.max(0,p.hp))+' / '+p.max+'‬',129,21);
 ctx.textAlign='right';ctx.font='900 17px Cairo,Tahoma,sans-serif';ctx.fillStyle='#e8b13a';ctx.fillText(L().wave+G.wave,W-12,24);
 ctx.font='700 13px Cairo,Tahoma,sans-serif';ctx.fillStyle='#e9efe2';ctx.fillText('🪙 '+fmt(G.earned)+'  ·  '+wInfo(S.eq).n,W-12,44);
 ctx.textAlign='left';ctx.fillStyle='#98a58c';ctx.fillText('☠ '+G.kills,54,44);
 const b=G.en.find(e=>e.t==='boss');
 if(b){const barCol=b.emp?b.emp.body:'#e8b13a';const txtCol=b.emp?b.emp.trim:'#ffe28a';ctx.fillStyle='#000';rr(30,62,300,10,5);ctx.fill();ctx.fillStyle=barCol;rr(30,62,300*Math.max(0,b.hp/b.max),10,5);ctx.fill();ctx.textAlign='center';ctx.font='700 11px Cairo,Tahoma,sans-serif';ctx.fillStyle=txtCol;ctx.fillText(bossLabel(b)+' · '+G.wave,180,82)}
 if(G.bt>0){ctx.globalAlpha=Math.min(1,G.bt);ctx.textAlign='center';ctx.font='900 26px Cairo,Tahoma,sans-serif';ctx.lineWidth=5;ctx.strokeStyle='rgba(0,0,0,.7)';ctx.strokeText(G.banner,W/2,H*.38);ctx.fillStyle='#ffe28a';ctx.fillText(G.banner,W/2,H*.38);ctx.globalAlpha=1}
}
function draw(){
 ctx.save();
 if(G&&G.shake>0)ctx.translate(rnd(-1,1)*G.shake,rnd(-1,1)*G.shake);
 ctx.fillStyle=MAPS[S.map].bg;ctx.fillRect(-20,-20,W+40,H+40);
 for(const d of deco){ctx.fillStyle=MAPS[S.map].dc[d.k];ctx.beginPath();ctx.ellipse(d.x,d.y,d.r,d.r*.7,0,0,TAU);ctx.fill()}
 if(G){
  for(const k of G.pk){ctx.font='20px sans-serif';ctx.textAlign='center';ctx.fillText('❤️',k.x,k.y+Math.sin(k.t*5)*3+6)}
  for(const m of G.mk){const k=m.t/m.at,pul=1+Math.sin(m.t*18)*.12;ctx.strokeStyle='rgba(255,70,50,'+(.4+.4*k)+')';ctx.lineWidth=2;ctx.beginPath();ctx.arc(m.x,m.y,EXPL.air.r*.55*pul,0,TAU);ctx.stroke();ctx.beginPath();ctx.moveTo(m.x-8,m.y);ctx.lineTo(m.x+8,m.y);ctx.moveTo(m.x,m.y-8);ctx.lineTo(m.x,m.y+8);ctx.stroke();
   const by=m.y-(1-k)*(m.y+40);ctx.fillStyle='#222';ctx.beginPath();ctx.ellipse(m.x,by,5,9,0,0,TAU);ctx.fill();ctx.fillStyle='#c33';ctx.fillRect(m.x-3,by-12,6,4)}
  for(const m of G.mn){ctx.fillStyle='#2a2d2a';ctx.beginPath();ctx.arc(m.x,m.y,8,0,TAU);ctx.fill();ctx.fillStyle=Math.floor(m.t*3)%2?'#ff4d3a':'#661510';ctx.beginPath();ctx.arc(m.x,m.y,2.6,0,TAU);ctx.fill()}
  for(const e of G.en)drawEnemy(e);
  if(state!=='over')drawPlayer();
  ctx.lineCap='round';
  for(const b of G.pb){const wc=WEAPONS[S.eq];ctx.strokeStyle=wc.col||(S.eq==='sniper'?'#9be7ff':'#ffe28a');ctx.lineWidth=(S.eq==='sniper'||S.eq==='laser')?3:(S.eq==='flame'?5:2.2);ctx.beginPath();ctx.moveTo(b.x,b.y);ctx.lineTo(b.x-b.vx*.02,b.y-b.vy*.02);ctx.stroke()}
  for(const b of G.eb){ctx.fillStyle='#ff5a47';ctx.beginPath();ctx.arc(b.x,b.y,b.r,0,TAU);ctx.fill();ctx.fillStyle='#ffd0c8';ctx.beginPath();ctx.arc(b.x,b.y,1.8,0,TAU);ctx.fill()}
  for(const o of G.pr){
   if(o.k==='g'){const t=o.t,x=o.sx+(o.tx-o.sx)*t,y=o.sy+(o.ty-o.sy)*t,h=Math.sin(t*Math.PI)*60;ctx.fillStyle='rgba(0,0,0,.3)';ctx.beginPath();ctx.ellipse(x,y,6,4,0,0,TAU);ctx.fill();ctx.fillStyle='#3b4a30';ctx.beginPath();ctx.arc(x,y-h,6,0,TAU);ctx.fill();ctx.fillStyle='#e8b13a';ctx.fillRect(x-2,y-h-9,4,4)}
   else{ctx.save();ctx.translate(o.x,o.y);ctx.rotate(o.a||-Math.PI/2);ctx.fillStyle='#b5b9a8';ctx.fillRect(-8,-3,16,6);ctx.fillStyle='#d9443a';ctx.beginPath();ctx.moveTo(8,-3);ctx.lineTo(14,0);ctx.lineTo(8,3);ctx.fill();ctx.restore()}
  }
  for(const f of G.fx){const k=f.t/f.dur,r=f.r*(.3+.7*Math.min(1,k*2.2)),g=ctx.createRadialGradient(f.x,f.y,0,f.x,f.y,r);g.addColorStop(0,'rgba(255,240,170,'+(1-k)+')');g.addColorStop(.55,'rgba(255,140,40,'+.8*(1-k)+')');g.addColorStop(1,'rgba(120,30,0,0)');ctx.fillStyle=g;ctx.beginPath();ctx.arc(f.x,f.y,r,0,TAU);ctx.fill()}
  for(const q of G.ps){ctx.globalAlpha=Math.max(0,q.life/q.max);ctx.fillStyle=q.c;ctx.fillRect(q.x-q.s/2,q.y-q.s/2,q.s,q.s)}
  ctx.globalAlpha=1;
  ctx.font='900 15px Cairo,Tahoma,sans-serif';ctx.textAlign='center';
  for(const t of G.tx){ctx.globalAlpha=1-t.t/.9;ctx.lineWidth=3;ctx.strokeStyle='rgba(0,0,0,.6)';ctx.strokeText(t.s,t.x,t.y);ctx.fillStyle=t.c;ctx.fillText(t.s,t.x,t.y)}
  ctx.globalAlpha=1;
  if(G.red>0){ctx.fillStyle='rgba(200,30,20,'+G.red*.7+')';ctx.fillRect(-20,-20,W+40,H+40)}
  if(G.flash>0){ctx.fillStyle='rgba(255,255,255,'+Math.min(1,G.flash)+')';ctx.fillRect(-20,-20,W+40,H+40)}
 }
 ctx.restore();
 if(G&&state!=='menu')drawHud();
}

/* ---------- input ---------- */
let ptr=null;
cv.addEventListener('pointerdown',e=>{initAudio();if(state!=='play')return;ptr={id:e.pointerId,x:e.clientX,y:e.clientY};try{cv.setPointerCapture(e.pointerId)}catch(_){}});
cv.addEventListener('pointermove',e=>{
 if(!ptr||e.pointerId!==ptr.id||state!=='play')return;
 const k=W/cv.getBoundingClientRect().width,p=G.p;
 p.x=clamp(p.x+(e.clientX-ptr.x)*k*1.25*cs().spd,14,W-14);p.y=clamp(p.y+(e.clientY-ptr.y)*k*1.25*cs().spd,150,H-90);
 ptr.x=e.clientX;ptr.y=e.clientY;
});
const up=e=>{if(ptr&&e.pointerId===ptr.id)ptr=null};
cv.addEventListener('pointerup',up);cv.addEventListener('pointercancel',up);
addEventListener('keydown',e=>{
 keys.add(e.code);
 if(e.code==='KeyP'||e.code==='Escape'){state==='play'?pause():resume()}
 const i=['Digit1','Digit2','Digit3','Digit4','Digit5','Digit6'].indexOf(e.code);if(i>=0)useEx(EXKEYS[i]);
 if(e.code.startsWith('Arrow'))e.preventDefault();
});
addEventListener('keyup',e=>keys.delete(e.code));

/* ---------- loop ---------- */
let last=performance.now();
function loop(t){
 const dt=Math.min(.033,(t-last)/1000);last=t;
 for(const d of deco){d.y+=18*dt;if(d.y>H+20){d.y=-20;d.x=rnd(0,W)}}
 if(G){if(state==='play')update(dt);if(state!=='pause')updateFx(dt)}
 draw();requestAnimationFrame(loop);
}
window.__game={get:()=>S,apply:o=>{Object.assign(S,o);refreshCoins();renderShop();renderExBar()},addCoins:n=>{S.coins+=n;save();refreshCoins();renderShop()},toast,fmt,PACKS};
applyLang();
requestAnimationFrame(loop);
})();
</script>
</body>
</html>
