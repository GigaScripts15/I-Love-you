<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Uma Carta Para Você 💌</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400;1,600&family=Cinzel+Decorative:wght@400;700&family=Cinzel:wght@400;600&family=Great+Vibes&family=Jost:wght@200;300;400&family=IM+Fell+English:ital@0;1&display=swap" rel="stylesheet">
<style>
:root {
  --ink:    #060108;
  --rose:   #9a2f52;
  --blush:  #cc5570;
  --petal:  #e4a0b0;
  --gold:   #b88860;
  --goldlt: #d8bc90;
  --paper1: #fefaf0;
  --paper2: #f4e5cb;
  --paper3: #e8d2aa;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html,body{width:100%;height:100%;overflow:hidden;background:var(--ink);font-family:'Jost',sans-serif}

/* ── Cursor ── */
body{cursor:none}
#cur{position:fixed;width:10px;height:10px;border-radius:50%;background:rgba(204,85,112,.9);pointer-events:none;z-index:9999;transform:translate(-50%,-50%);mix-blend-mode:screen;box-shadow:0 0 14px rgba(204,85,112,.7);transition:width .18s,height .18s}
#cur.big{width:24px;height:24px;background:rgba(204,85,112,.35)}
#cur2{position:fixed;width:38px;height:38px;border-radius:50%;border:1px solid rgba(184,136,96,.28);pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:left .1s ease,top .1s ease}

/* ── Base layers ── */
#bg{position:fixed;inset:0;width:100%;height:100%;z-index:0}
.vig{position:fixed;inset:0;z-index:1;pointer-events:none;background:radial-gradient(ellipse 88% 88% at 50% 50%,transparent 22%,rgba(6,1,8,.54) 65%,rgba(4,0,6,.97) 100%)}
.grain{position:fixed;inset:0;z-index:2;pointer-events:none;opacity:.048;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E")}

/* ── Overlay ── */
#overlay{position:fixed;inset:0;z-index:80;pointer-events:none;background:radial-gradient(ellipse at center,#1e0810,#040104);opacity:0;transition:opacity .52s ease}
#overlay.on{opacity:1;pointer-events:all}

/* ── Progress bar ── */
#rpb{position:fixed;top:0;left:0;height:2px;width:0%;background:linear-gradient(90deg,var(--rose),var(--gold));z-index:95;transition:width .25s ease;box-shadow:0 0 8px rgba(154,47,82,.65)}

/* ── Heart trail ── */
.heart-trail{position:fixed;pointer-events:none;z-index:9990;transform:translate(-50%,-50%);animation:htFade 1s ease forwards}
@keyframes htFade{0%{opacity:.75;transform:translate(-50%,-50%) scale(1.1)}100%{opacity:0;transform:translate(-50%,-140%) scale(.2)}}

/* ── Burst particles ── */
.bp{position:fixed;pointer-events:none;z-index:9988;border-radius:50%}

/* ── Letter petals floating ── */
.lp-float{position:fixed;pointer-events:none;z-index:85;animation:lpFall var(--d) linear var(--dl) infinite;opacity:0}
@keyframes lpFall{0%{opacity:0;transform:translateX(0) rotate(0deg)}5%{opacity:.55}90%{opacity:.35}100%{opacity:0;transform:translateX(var(--dx)) translateY(105vh) rotate(540deg)}}

.scene{position:relative;z-index:10;width:100%;height:100%;display:flex;justify-content:center;align-items:center}

/* ════ TELA 1 ════ */
#t1{display:flex;flex-direction:column;align-items:center}

.eyebrow{font-family:'Cinzel',serif;font-size:.68rem;letter-spacing:.55em;color:var(--gold);opacity:.6;text-transform:uppercase;margin-bottom:22px;animation:rise 1.4s .1s cubic-bezier(.16,1,.3,1) both}
.envTitle{font-family:'Cinzel Decorative',serif;font-size:clamp(2.8rem,8vw,6rem);font-weight:400;letter-spacing:.13em;line-height:1;background:linear-gradient(148deg,var(--goldlt) 0%,var(--petal) 38%,var(--blush) 65%,var(--gold) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;animation:rise 1.4s cubic-bezier(.16,1,.3,1) both,shimmer 7s 1.5s infinite alternate;margin-bottom:8px}
@keyframes shimmer{from{filter:drop-shadow(0 0 22px rgba(204,85,112,.16))}to{filter:drop-shadow(0 0 66px rgba(204,85,112,.58))}}
.envSub{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:clamp(.82rem,1.8vw,1rem);letter-spacing:.22em;color:var(--petal);opacity:.68;margin-bottom:50px;animation:rise 1.6s .22s cubic-bezier(.16,1,.3,1) both}
@keyframes rise{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}

.env-perspective{perspective:900px;perspective-origin:50% 22%;animation:rise 1.6s .32s cubic-bezier(.16,1,.3,1) both,floatE 6s 2s infinite ease-in-out}
@keyframes floatE{0%,100%{transform:translateY(0) rotate(-.28deg)}50%{transform:translateY(-14px) rotate(.28deg)}}

.env-box{position:relative;width:340px;height:228px;transform-style:preserve-3d;cursor:pointer;filter:drop-shadow(0 28px 54px rgba(0,0,0,.78));transition:filter .35s}
.env-box:hover{filter:drop-shadow(0 30px 78px rgba(154,47,82,.52))}

.env-body-svg{position:absolute;inset:0;width:100%;height:100%;z-index:2}
.env-inner{position:absolute;left:10%;top:10%;width:80%;height:75%;background:linear-gradient(168deg,var(--paper1),var(--paper2));border:.5px solid rgba(184,136,96,.3);box-shadow:0 4px 22px rgba(0,0,0,.36);z-index:1;border-radius:2px;display:flex;align-items:center;justify-content:center;font-family:'Great Vibes',cursive;font-size:2.2rem;color:rgba(154,47,82,.32);transform:translateY(24px);opacity:0;transition:transform 1.15s .72s cubic-bezier(.16,1,.3,1),opacity .65s .72s ease}
.env-inner.rise{transform:translateY(-36px);opacity:1}

/* Envelope stamp */
.env-stamp{position:absolute;top:14px;right:15px;z-index:6;pointer-events:none;animation:rise 1.6s .55s cubic-bezier(.16,1,.3,1) both;filter:drop-shadow(0 2px 5px rgba(0,0,0,.4))}
/* Postmark */
.env-postmark{position:absolute;top:16px;right:78px;z-index:6;pointer-events:none;opacity:.38;animation:rise 1.6s .62s cubic-bezier(.16,1,.3,1) both}
/* Address lines */
.env-addr{position:absolute;bottom:30px;left:84px;z-index:6;pointer-events:none;animation:rise 1.6s .45s cubic-bezier(.16,1,.3,1) both}
.al{display:block;height:1px;background:rgba(140,96,52,.2);margin-bottom:8px}
.al:nth-child(1){width:88px}.al:nth-child(2){width:70px}.al:nth-child(3){width:82px}

.env-flap{position:absolute;top:0;left:0;width:100%;height:50%;transform-origin:top center;transition:transform 1.5s cubic-bezier(.4,0,.2,1);backface-visibility:hidden;-webkit-backface-visibility:hidden;will-change:transform;z-index:5}
.env-flap.open{transform:rotateX(-184deg)}
.env-flap-svg{width:100%;height:100%;display:block;overflow:visible}

.seal-wrap{position:absolute;bottom:-24px;left:50%;transform:translateX(-50%);pointer-events:none;transition:transform .28s ease,opacity .28s ease}
.seal-pulse{animation:sP 2.8s infinite ease-in-out;transform-origin:center}
@keyframes sP{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.7;transform:scale(.96)}}
.seal-wrap.crack{animation:sCrack .35s ease forwards}
@keyframes sCrack{0%{transform:translateX(-50%) scale(1)}45%{transform:translateX(-50%) scale(1.26)}100%{transform:translateX(-50%) scale(0);opacity:0}}

.hint{margin-top:26px;font-family:'Cormorant Garamond',serif;font-style:italic;font-size:.9rem;letter-spacing:.22em;color:var(--petal);opacity:0;animation:rise 1s 2.2s ease both,breathe 3s 3.2s infinite ease-in-out}
@keyframes breathe{0%,100%{opacity:.36}50%{opacity:.7}}

/* ════ TELA 2 ════ */
#t2{display:none;width:100%;height:100%;justify-content:center;align-items:center;padding:18px;animation:fadeUp .95s cubic-bezier(.16,1,.3,1) both}
@keyframes fadeUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}

.scroll-outer{max-width:780px;width:100%;max-height:93vh;overflow-y:auto;scrollbar-width:thin;scrollbar-color:rgba(154,47,82,.2) transparent}
.scroll-outer::-webkit-scrollbar{width:3px}
.scroll-outer::-webkit-scrollbar-thumb{background:rgba(154,47,82,.26);border-radius:2px}

.papel{position:relative;background:linear-gradient(170deg,var(--paper1) 0%,#f6ecda 26%,#f0dfbf 60%,var(--paper3) 100%);border-radius:2px;padding:72px 90px 68px;overflow:hidden;box-shadow:0 2px 0 rgba(184,136,96,.44),0 5px 0 rgba(130,90,40,.14),0 44px 92px rgba(0,0,0,.78),inset 0 0 140px rgba(196,132,80,.05);animation:paperIn .95s cubic-bezier(.16,1,.3,1) both}
@keyframes paperIn{from{opacity:0;transform:translateY(22px) scale(.984) rotate(-.45deg)}to{opacity:1;transform:translateY(0) scale(1) rotate(0)}}

/* Left margin rule */
.papel::before{content:'';position:absolute;top:0;left:70px;bottom:0;width:1px;background:linear-gradient(180deg,transparent,rgba(154,47,82,.1) 12%,rgba(154,47,82,.1) 88%,transparent)}
/* Horizontal fold crease */
.fold-crease{position:absolute;left:0;right:0;top:49.5%;z-index:0;pointer-events:none}
.fold-crease::before{content:'';display:block;height:1px;background:linear-gradient(90deg,transparent 6%,rgba(110,70,30,.13) 20%,rgba(110,70,30,.13) 80%,transparent 94%)}
.fold-crease::after{content:'';display:block;height:16px;background:linear-gradient(180deg,rgba(80,40,10,.04),transparent)}

.ruled{position:absolute;inset:0;pointer-events:none;background:repeating-linear-gradient(180deg,transparent 0,transparent 33px,rgba(152,88,66,.038) 33px,rgba(152,88,66,.038) 34px)}
.wm{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);font-family:'Great Vibes',cursive;font-size:20rem;line-height:1;color:rgba(154,47,82,.02);pointer-events:none;user-select:none;white-space:nowrap}

/* Corner ornaments */
.co{position:absolute;width:48px;height:48px;pointer-events:none;opacity:.34}
.co.tl{top:14px;left:14px}
.co.tr{top:14px;right:14px;transform:scaleX(-1)}
.co.bl{bottom:14px;left:14px;transform:scaleY(-1)}
.co.br{bottom:14px;right:14px;transform:scale(-1,-1)}

/* Paper header ornament */
.ph{position:relative;z-index:1;text-align:center;margin-bottom:44px;padding-bottom:16px}
.ph-mono{font-family:'Great Vibes',cursive;font-size:2.3rem;color:rgba(154,47,82,.24);display:block;line-height:1;margin-bottom:8px}
.ph-rule{display:flex;align-items:center;justify-content:center;gap:10px}
.phr{flex:1;height:1px;max-width:90px;background:linear-gradient(90deg,transparent,rgba(154,47,82,.2))}
.phr.r{background:linear-gradient(90deg,rgba(154,47,82,.2),transparent)}
.phd{width:5px;height:5px;background:rgba(154,47,82,.28);transform:rotate(45deg);flex-shrink:0}
.phd.lg{width:8px;height:8px;background:rgba(154,47,82,.18)}

.ch{position:relative;z-index:1;display:flex;justify-content:space-between;align-items:center;margin-bottom:42px;padding-bottom:14px;border-bottom:1px solid rgba(154,47,82,.1)}
.data{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:.86rem;color:var(--rose);opacity:.6;letter-spacing:.08em}
.ch-r{display:flex;align-items:center;gap:10px}
.ch-hrt{font-size:1rem;color:var(--rose);opacity:.4;animation:hb 2.4s infinite}
@keyframes hb{0%,100%{transform:scale(1)}14%{transform:scale(1.32)}28%{transform:scale(1)}42%{transform:scale(1.18)}60%{transform:scale(1)}}
.ch-line{width:36px;height:1px;background:linear-gradient(90deg,transparent,rgba(154,47,82,.24))}

.saud{position:relative;z-index:1;font-family:'Great Vibes',cursive;font-size:clamp(3rem,5.5vw,4.5rem);color:var(--rose);line-height:1.05;margin-bottom:36px}
.saud-rule{width:0;height:1px;margin-top:9px;background:linear-gradient(90deg,var(--rose),transparent);animation:ruleGrow 1s .5s ease both}
@keyframes ruleGrow{from{width:0}to{width:92px}}

/* Line-by-line handwriting reveal */
.stanzas{position:relative;z-index:1}
.stanza{margin-bottom:1.85em}
.lline{font-family:'IM Fell English',serif;font-style:italic;font-size:clamp(1.04rem,1.9vw,1.2rem);line-height:2.15;color:#26101a;display:block;clip-path:inset(0 100% 0 0);opacity:0;transition:clip-path .7s ease,opacity .28s ease}
.lline.vis{clip-path:inset(0 0% 0 0);opacity:1}

.sep{position:relative;z-index:1;text-align:center;margin:42px 0 32px;opacity:0;transition:opacity 1.1s ease}
.sep.vis{opacity:1}
.sep-i{display:inline-flex;align-items:center;gap:14px;font-family:'Cormorant Garamond',serif;font-size:.72rem;letter-spacing:.3em;color:var(--gold)}
.sb{width:50px;height:1px}.sb.l{background:linear-gradient(90deg,transparent,var(--gold))}.sb.r{background:linear-gradient(90deg,var(--gold),transparent)}

.assin{position:relative;z-index:1;text-align:right;opacity:0;transform:translateY(12px);transition:opacity 1.1s ease,transform 1.1s ease}
.assin.vis{opacity:1;transform:translateY(0)}
.assin-pre{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:.87rem;color:var(--rose);opacity:.58;letter-spacing:.1em;margin-bottom:4px}
.assin-nome{font-family:'Great Vibes',cursive;font-size:clamp(2.5rem,4vw,3.3rem);color:var(--rose);line-height:1.1}
/* SVG signature underline draw-in */
.sig-svg{display:block;margin-left:auto;margin-top:4px}
.sig-path{stroke-dasharray:240;stroke-dashoffset:240;transition:stroke-dashoffset 1.4s .55s ease}
.assin.vis .sig-path{stroke-dashoffset:0}

.btn-a{position:relative;z-index:1;margin-top:52px;text-align:center;opacity:0;transition:opacity .9s ease .3s}
.btn-a.vis{opacity:1}
.btn-f{padding:13px 52px;font-family:'Cinzel',serif;font-size:.72rem;letter-spacing:.38em;text-transform:uppercase;color:var(--rose);background:transparent;border:1px solid rgba(154,47,82,.28);border-radius:1px;cursor:none;transition:all .42s ease}
.btn-f:hover{background:rgba(154,47,82,.07);border-color:rgba(154,47,82,.62);color:var(--blush);transform:translateY(-2px);box-shadow:0 9px 32px rgba(154,47,82,.18)}

@media(max-width:640px){
  .papel{padding:44px 28px 52px}
  .papel::before{left:22px}
  .wm{font-size:11rem}
  .ch{flex-wrap:wrap;gap:6px}
  .env-box{width:280px;height:188px}
  .co{width:32px;height:32px}
  .env-stamp{top:10px;right:12px}
  .env-postmark{right:70px}
  .ph{margin-bottom:28px}
}
</style>
</head>
<body>

<div id="cur"></div>
<div id="cur2"></div>
<canvas id="bg"></canvas>
<div class="vig"></div>
<div class="grain"></div>
<div id="overlay"></div>
<div id="rpb"></div>

<div class="scene">

  <!-- ══ TELA 1: ENVELOPE ══ -->
  <div id="t1">
    <div class="eyebrow">✦ &nbsp; para você &nbsp; ✦</div>
    <h1 class="envTitle">Amor</h1>
    <p class="envSub">uma carta escrita com o coração</p>

    <div class="env-perspective" id="envPerspective">
      <div class="env-box" id="envBox">

        <!-- Body -->
        <svg class="env-body-svg" viewBox="0 0 340 228" fill="none">
          <defs>
            <filter id="eS"><feDropShadow dx="0" dy="4" stdDeviation="8" flood-color="#000" flood-opacity=".5"/></filter>
            <linearGradient id="eB" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#f8ead8"/><stop offset="100%" stop-color="#e8d0ac"/></linearGradient>
            <linearGradient id="eBot" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#dcc8a0"/><stop offset="100%" stop-color="#cab28a"/></linearGradient>
            <linearGradient id="eLft" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#eedabc"/><stop offset="100%" stop-color="#ddc8a0"/></linearGradient>
            <linearGradient id="eRgt" x1="1" y1="0" x2="0" y2="0"><stop offset="0%" stop-color="#eedabc"/><stop offset="100%" stop-color="#ddc8a0"/></linearGradient>
          </defs>
          <rect x="6" y="6" width="328" height="216" rx="4" fill="url(#eB)" filter="url(#eS)"/>
          <rect x="6" y="6" width="328" height="216" rx="4" stroke="#be9460" stroke-width=".9" stroke-opacity=".46" fill="none"/>
          <rect x="14" y="14" width="312" height="200" rx="2" stroke="#c29668" stroke-width=".4" stroke-opacity=".18" fill="none"/>
          <path d="M6 222 L170 130 L334 222 Z" fill="url(#eBot)"/>
          <path d="M6 222 L170 130 L334 222" stroke="#be9460" stroke-width=".8" stroke-opacity=".38" fill="none"/>
          <path d="M6 6 L6 222 L170 130 Z" fill="url(#eLft)"/>
          <path d="M334 6 L334 222 L170 130 Z" fill="url(#eRgt)"/>
          <line x1="6" y1="6" x2="170" y2="130" stroke="#be9460" stroke-width=".65" stroke-opacity=".28"/>
          <line x1="334" y1="6" x2="170" y2="130" stroke="#be9460" stroke-width=".65" stroke-opacity=".28"/>
        </svg>

        <!-- Address lines -->
        <div class="env-addr">
          <span class="al"></span><span class="al"></span><span class="al"></span>
        </div>

        <!-- Postmark -->
        <div class="env-postmark">
          <svg width="54" height="54" viewBox="0 0 54 54" fill="none">
            <circle cx="27" cy="27" r="23" stroke="#8a5c38" stroke-width=".7" stroke-dasharray="2.8 1.8"/>
            <circle cx="27" cy="27" r="17" stroke="#8a5c38" stroke-width=".45"/>
            <text x="27" y="25" text-anchor="middle" font-family="'Cinzel',serif" font-size="4.5" fill="#8a5c38" opacity=".85">AMOR</text>
            <text x="27" y="31" text-anchor="middle" font-family="serif" font-size="3.6" fill="#8a5c38" opacity=".7">ETERNO</text>
            <line x1="9" y1="34" x2="45" y2="34" stroke="#8a5c38" stroke-width=".55" opacity=".5"/>
          </svg>
        </div>

        <!-- Stamp -->
        <div class="env-stamp">
          <svg width="52" height="60" viewBox="0 0 52 60" fill="none">
            <defs>
              <linearGradient id="stG" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#180810"/>
                <stop offset="100%" stop-color="#2c1020"/>
              </linearGradient>
            </defs>
            <rect x="4" y="4" width="44" height="52" rx="1" fill="url(#stG)" stroke="#be9460" stroke-width=".55" stroke-dasharray="2.8 2"/>
            <rect x="8" y="8" width="36" height="44" rx="1" fill="none" stroke="#be9460" stroke-width=".35" stroke-opacity=".38"/>
            <path d="M26 37 C26 37 14 29.5 14 22.8 C14 18.5 17.5 16 21 16 C23.2 16 25.2 17.1 26 18.4 C26.8 17.1 28.8 16 31 16 C34.5 16 38 18.5 38 22.8 C38 29.5 26 37 26 37Z" fill="none" stroke="#be9460" stroke-width=".9" stroke-opacity=".65"/>
            <text x="26" y="46" text-anchor="middle" font-family="'Cinzel',serif" font-size="4.2" fill="#be9460" opacity=".65">AMOR</text>
          </svg>
        </div>

        <div class="env-inner" id="envInner">♡</div>

        <!-- Flap -->
        <div class="env-flap" id="envFlap">
          <svg class="env-flap-svg" viewBox="0 0 340 114" fill="none">
            <defs>
              <linearGradient id="fG" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#eedabc"/><stop offset="100%" stop-color="#ddc8a0"/></linearGradient>
            </defs>
            <path d="M6 6 L334 6 L170 114 Z" fill="url(#fG)"/>
            <path d="M6 6 L170 114 L334 6" stroke="#be9460" stroke-width=".9" stroke-opacity=".42" fill="none"/>
          </svg>
          <div class="seal-wrap" id="sealWrap">
            <svg width="64" height="64" viewBox="0 0 64 64" fill="none">
              <defs>
                <radialGradient id="sG" cx="50%" cy="32%" r="65%">
                  <stop offset="0%" stop-color="#c42034"/>
                  <stop offset="58%" stop-color="#8c1420"/>
                  <stop offset="100%" stop-color="#5e0c14"/>
                </radialGradient>
                <filter id="sF"><feGaussianBlur stdDeviation="3.5" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
              </defs>
              <g class="seal-pulse" filter="url(#sF)">
                <ellipse cx="34" cy="34" rx="27" ry="27" fill="rgba(0,0,0,.3)"/>
                <circle cx="32" cy="32" r="27" fill="url(#sG)"/>
                <circle cx="32" cy="32" r="27" fill="none" stroke="#cc2842" stroke-width="1.2" stroke-opacity=".32"/>
                <circle cx="32" cy="32" r="22" fill="none" stroke="#e04060" stroke-width=".5" stroke-opacity=".26" stroke-dasharray="3 1.5"/>
                <circle cx="32" cy="32" r="18" fill="rgba(198,36,56,.1)" stroke="#e04060" stroke-width=".55" stroke-opacity=".3"/>
                <text x="32" y="40" text-anchor="middle" font-family="serif" font-style="italic" font-size="20" fill="rgba(255,208,188,.92)" font-weight="600">♡</text>
                <ellipse cx="24" cy="23" rx="7" ry="3.8" fill="rgba(255,180,160,.2)" transform="rotate(-28,24,23)"/>
              </g>
            </svg>
          </div>
        </div>

      </div>
    </div>
    <p class="hint">toque para abrir</p>
  </div>

  <!-- ══ TELA 2: CARTA ══ -->
  <div id="t2">
    <div class="scroll-outer" id="scrollOuter">
      <div class="papel">
        <div class="fold-crease"></div>
        <div class="ruled"></div>
        <div class="wm">amor</div>

        <!-- Corner ornaments -->
        <svg class="co tl" viewBox="0 0 48 48" fill="none"><path d="M4 44 L4 4 L44 4" stroke="#9a2f52" stroke-width=".85" stroke-opacity=".42"/><circle cx="4" cy="4" r="2.4" fill="#9a2f52" fill-opacity=".36"/><path d="M4 24 Q14 14 24 4" stroke="#9a2f52" stroke-width=".55" stroke-opacity=".26" fill="none"/><circle cx="14" cy="14" r="1.7" fill="#b88860" fill-opacity=".38"/><path d="M10 4 Q7 10 4 10" stroke="#b88860" stroke-width=".65" stroke-opacity=".26" fill="none"/><circle cx="4" cy="14" r="1.1" fill="#9a2f52" fill-opacity=".2"/></svg>
        <svg class="co tr" viewBox="0 0 48 48" fill="none"><path d="M4 44 L4 4 L44 4" stroke="#9a2f52" stroke-width=".85" stroke-opacity=".42"/><circle cx="4" cy="4" r="2.4" fill="#9a2f52" fill-opacity=".36"/><path d="M4 24 Q14 14 24 4" stroke="#9a2f52" stroke-width=".55" stroke-opacity=".26" fill="none"/><circle cx="14" cy="14" r="1.7" fill="#b88860" fill-opacity=".38"/><path d="M10 4 Q7 10 4 10" stroke="#b88860" stroke-width=".65" stroke-opacity=".26" fill="none"/><circle cx="4" cy="14" r="1.1" fill="#9a2f52" fill-opacity=".2"/></svg>
        <svg class="co bl" viewBox="0 0 48 48" fill="none"><path d="M4 44 L4 4 L44 4" stroke="#9a2f52" stroke-width=".85" stroke-opacity=".42"/><circle cx="4" cy="4" r="2.4" fill="#9a2f52" fill-opacity=".36"/><path d="M4 24 Q14 14 24 4" stroke="#9a2f52" stroke-width=".55" stroke-opacity=".26" fill="none"/><circle cx="14" cy="14" r="1.7" fill="#b88860" fill-opacity=".38"/><path d="M10 4 Q7 10 4 10" stroke="#b88860" stroke-width=".65" stroke-opacity=".26" fill="none"/><circle cx="4" cy="14" r="1.1" fill="#9a2f52" fill-opacity=".2"/></svg>
        <svg class="co br" viewBox="0 0 48 48" fill="none"><path d="M4 44 L4 4 L44 4" stroke="#9a2f52" stroke-width=".85" stroke-opacity=".42"/><circle cx="4" cy="4" r="2.4" fill="#9a2f52" fill-opacity=".36"/><path d="M4 24 Q14 14 24 4" stroke="#9a2f52" stroke-width=".55" stroke-opacity=".26" fill="none"/><circle cx="14" cy="14" r="1.7" fill="#b88860" fill-opacity=".38"/><path d="M10 4 Q7 10 4 10" stroke="#b88860" stroke-width=".65" stroke-opacity=".26" fill="none"/><circle cx="4" cy="14" r="1.1" fill="#9a2f52" fill-opacity=".2"/></svg>

        <!-- Paper header -->
        <div class="ph">
          <span class="ph-mono">✦</span>
          <div class="ph-rule">
            <div class="phr"></div>
            <div class="phd"></div>
            <div class="phd lg"></div>
            <div class="phd"></div>
            <div class="phr r"></div>
          </div>
        </div>

        <div class="ch">
          <div class="data" id="dataEl"></div>
          <div class="ch-r"><div class="ch-line"></div><div class="ch-hrt">♡</div></div>
        </div>

        <div class="saud">Meu amor,<div class="saud-rule"></div></div>
        <div class="stanzas" id="stanzas"></div>

        <div class="sep" id="sep">
          <div class="sep-i"><div class="sb l"></div>✦<div class="sb r"></div></div>
        </div>

        <div class="assin" id="assin">
          <div class="assin-pre">com todo o meu amor,</div>
          <div class="assin-nome">Para sempre seu</div>
          <svg class="sig-svg" width="220" height="22" viewBox="0 0 220 22" fill="none">
            <path class="sig-path" d="M8 17 Q54 4 110 14 Q162 23 212 9" stroke="#9a2f52" stroke-width="1" stroke-opacity=".38" fill="none"/>
          </svg>
        </div>

        <div class="btn-a" id="btnA">
          <button class="btn-f" id="btnVoltar">← Fechar</button>
        </div>
      </div>
    </div>
  </div>

</div>

<script>
/* ─── Cursor ─── */
const cur  = document.getElementById('cur');
const cur2 = document.getElementById('cur2');
document.addEventListener('mousemove', e => {
  cur.style.left = e.clientX + 'px'; cur.style.top = e.clientY + 'px';
  setTimeout(() => { cur2.style.left = e.clientX + 'px'; cur2.style.top = e.clientY + 'px'; }, 80);
});
function addCurHover(el) {
  el.addEventListener('mouseenter', () => cur.classList.add('big'));
  el.addEventListener('mouseleave', () => cur.classList.remove('big'));
}

/* ─── Canvas ─── */
(function () {
  const cv = document.getElementById('bg'), cx = cv.getContext('2d');
  let W, H, t = 0, mx = .5, my = .5;
  document.addEventListener('mousemove', e => { mx = e.clientX / innerWidth; my = e.clientY / innerHeight; });
  function resize() { W = cv.width = innerWidth; H = cv.height = innerHeight; }
  resize(); window.addEventListener('resize', resize);

  const SC = ['rgba(228,160,176,', 'rgba(192,148,102,', 'rgba(255,212,196,', 'rgba(204,85,112,', 'rgba(255,234,212,'];
  const stars = Array.from({ length: 320 }, () => ({ x: Math.random(), y: Math.random(), r: Math.random() * 1.9 + .15, ph: Math.random() * Math.PI * 2, sp: Math.random() * .028 + .007, col: SC[Math.floor(Math.random() * 5)], b: Math.random() * .55 + .08, dim: Math.random() > .84 }));
  const shoots = [];
  const flies = Array.from({ length: 24 }, () => ({ x: Math.random(), y: Math.random(), ph: Math.random() * Math.PI * 2, spx: (Math.random() - .5) * .0008, spy: (Math.random() - .5) * .0008 }));
  const petals = Array.from({ length: 28 }, () => ({ x: Math.random(), y: Math.random() - .8, sz: Math.random() * 8 + 4, sp: Math.random() * .42 + .14, dr: (Math.random() - .5) * .26, rot: Math.random() * Math.PI * 2, rs: (Math.random() - .5) * .016, op: Math.random() * .2 + .055, hue: Math.random() * 22 - 11 }));
  const bands = [{ y: .62, a: .065, f: 1.3, s: .17, c: 'rgba(128,16,50,', b: .12 }, { y: .70, a: .052, f: .9, s: .12, c: 'rgba(88,10,40,', b: .09 }, { y: .54, a: .040, f: 1.7, s: .22, c: 'rgba(156,42,74,', b: .07 }, { y: .78, a: .035, f: 2.1, s: .09, c: 'rgba(104,20,52,', b: .055 }];

  function drawAurora() {
    bands.forEach(b => {
      const yb = b.y * H + Math.sin(t * b.s + 1) * b.a * H;
      const g = cx.createLinearGradient(0, yb - 60, 0, yb + 80);
      g.addColorStop(0, b.c + '0)'); g.addColorStop(.4, b.c + b.b + ')'); g.addColorStop(1, b.c + '0)');
      cx.save(); cx.fillStyle = g; cx.beginPath(); cx.moveTo(0, yb);
      for (let x = 0; x <= W; x += 7) cx.lineTo(x, yb + Math.sin(x / W * Math.PI * b.f * 2 + t * b.s * 3) * b.a * H * .7);
      cx.lineTo(W, H); cx.lineTo(0, H); cx.closePath(); cx.fill(); cx.restore();
    });
  }

  function frame() {
    t += .01;
    const bg = cx.createRadialGradient(W * (.58 + mx * .1), H * (.14 + my * .06), 0, W * .5, H * .5, H * 1.12);
    bg.addColorStop(0, '#2c0a16'); bg.addColorStop(.38, '#180610'); bg.addColorStop(1, '#060108');
    cx.fillStyle = bg; cx.fillRect(0, 0, W, H);
    const m2x = W * (.78 + (mx - .5) * .04), m2y = H * (.11 + (my - .5) * .025), mr = Math.min(W, H) * .058;
    const mg = cx.createRadialGradient(m2x, m2y, 0, m2x, m2y, mr * 8);
    mg.addColorStop(0, 'rgba(255,200,172,.13)'); mg.addColorStop(.3, 'rgba(204,88,112,.07)'); mg.addColorStop(1, 'rgba(0,0,0,0)');
    cx.fillStyle = mg; cx.beginPath(); cx.arc(m2x, m2y, mr * 8, 0, Math.PI * 2); cx.fill();
    const mf = cx.createRadialGradient(m2x - mr * .22, m2y - mr * .22, 0, m2x, m2y, mr);
    mf.addColorStop(0, '#fff6ed'); mf.addColorStop(.65, '#fcdfc4'); mf.addColorStop(1, '#ecc49e');
    cx.fillStyle = mf; cx.beginPath(); cx.arc(m2x, m2y, mr, 0, Math.PI * 2); cx.fill();
    cx.fillStyle = 'rgba(252,228,204,.16)'; cx.beginPath(); cx.arc(m2x + mr * .1, m2y + mr * .1, mr * .7, 0, Math.PI * 2); cx.fill();
    drawAurora();
    stars.forEach(s => {
      const px = s.x * W + (mx - .5) * 18 * (1 - s.b), py = s.y * H + (my - .5) * 12 * (1 - s.b);
      const tw = .42 + .58 * Math.sin(t * s.sp * 60 + s.ph);
      cx.beginPath(); cx.arc(px, py, s.dim ? s.r * 1.7 : s.r, 0, Math.PI * 2); cx.fillStyle = s.col + (s.b * tw) + ')'; cx.fill();
    });
    flies.forEach(f => {
      f.x += f.spx + Math.sin(t * .3 + f.ph) * .0003; f.y += f.spy + Math.cos(t * .2 + f.ph) * .0003;
      if (f.x < 0) f.x = 1; if (f.x > 1) f.x = 0; if (f.y < 0) f.y = 1; if (f.y > 1) f.y = 0;
      const fw = .3 + .7 * Math.abs(Math.sin(t * .8 + f.ph));
      const fg = cx.createRadialGradient(f.x * W, f.y * H, 0, f.x * W, f.y * H, 4);
      fg.addColorStop(0, `rgba(228,196,144,${.44 * fw})`); fg.addColorStop(1, 'rgba(228,196,144,0)');
      cx.fillStyle = fg; cx.beginPath(); cx.arc(f.x * W, f.y * H, 4, 0, Math.PI * 2); cx.fill();
    });
    if (Math.random() < .005) shoots.push({ x: Math.random() * W * .75, y: Math.random() * H * .28, len: Math.random() * 140 + 60, sp: Math.random() * 12 + 7, life: 1, ang: Math.PI * .18, op: Math.random() * .55 + .25 });
    for (let i = shoots.length - 1; i >= 0; i--) {
      const s = shoots[i]; s.x += Math.cos(s.ang) * s.sp; s.y += Math.sin(s.ang) * s.sp; s.life -= .042;
      if (s.life <= 0) { shoots.splice(i, 1); continue; }
      const sg = cx.createLinearGradient(s.x, s.y, s.x - Math.cos(s.ang) * s.len, s.y - Math.sin(s.ang) * s.len);
      sg.addColorStop(0, `rgba(255,222,190,${s.op * s.life})`); sg.addColorStop(1, 'rgba(255,222,190,0)');
      cx.beginPath(); cx.moveTo(s.x, s.y); cx.lineTo(s.x - Math.cos(s.ang) * s.len, s.y - Math.sin(s.ang) * s.len);
      cx.strokeStyle = sg; cx.lineWidth = 1.5; cx.stroke();
    }
    petals.forEach(p => {
      p.y += p.sp * .0028; p.x += (p.dr + Math.sin(t * .38 + p.y * 5) * .0012) * .5; p.rot += p.rs;
      if (p.y > 1.06) { p.y = -.04; p.x = Math.random(); }
      cx.save(); cx.translate(p.x * W, p.y * H); cx.rotate(p.rot);
      cx.globalAlpha = p.op; cx.fillStyle = `hsl(${344 + p.hue},60%,72%)`;
      cx.beginPath(); cx.ellipse(0, 0, p.sz * .42, p.sz, 0, 0, Math.PI * 2); cx.fill(); cx.restore();
    });
    requestAnimationFrame(frame);
  }
  frame();
})();

/* ─── Date ─── */
document.getElementById('dataEl').textContent =
  new Date().toLocaleDateString('pt-BR', { day: 'numeric', month: 'long', year: 'numeric' });

/* ─── Letter stanzas ─── */
const estrofes = [
  `Desde o instante em que te vi, o tempo ganhou cor,\nteu sorriso é a aurora que acorda meu interior.`,
  `Em teus olhos encontro o céu mais estrelado,\nem teus braços, o refúgio mais sagrado.`,
  `Teu nome é poesia que meus lábios repetem,\nteu cheiro é o perfume que meus sonhos interpretam.`,
  `Cada batida do meu peito é uma canção,\ncada pensamento voa em tua direção.`,
  `Amar você não é escolha — é a própria essência,\né a mais doce e eterna experiência.`,
  `Que a lua testemunhe o que sinto por ti,\nque o vento leve meu amor até aqui.`,
  `E mesmo que o mundo se desfaça em pó,\nmeu amor por você será sempre o nó\nque une duas almas num só coração,\nnesta eterna e linda canção.`
];

/* ─── Heart trail ─── */
let heartTrailActive = false, lastHeart = 0;
document.addEventListener('mousemove', e => {
  if (!heartTrailActive) return;
  const now = Date.now(); if (now - lastHeart < 85) return; lastHeart = now;
  const h = document.createElement('div'); h.className = 'heart-trail';
  h.textContent = ['♡', '❤', '✦', '✿'][Math.floor(Math.random() * 4)];
  h.style.left = e.clientX + 'px'; h.style.top = e.clientY + 'px';
  h.style.color = ['#cc5570', '#b88860', '#e4a0b0'][Math.floor(Math.random() * 3)];
  h.style.fontSize = (.48 + Math.random() * .72) + 'rem';
  document.body.appendChild(h); setTimeout(() => h.remove(), 950);
});

/* ─── Burst particles ─── */
function burstParticles(ox, oy, count = 34) {
  const cols = ['#9a2f52', '#cc5570', '#e4a0b0', '#b88860', '#d8bc90', '#f0c0b0'];
  for (let i = 0; i < count; i++) {
    const el = document.createElement('div');
    el.className = 'bp';
    const angle = (i / count) * Math.PI * 2 + (Math.random() - .5) * .45;
    const dist = 55 + Math.random() * 170;
    const tx = Math.cos(angle) * dist;
    const ty = Math.sin(angle) * dist;
    const dur = 550 + Math.random() * 650;
    const sz = Math.random() * 6 + 3;
    Object.assign(el.style, {
      left: ox + 'px', top: oy + 'px',
      width: sz + 'px', height: sz + 'px',
      background: cols[Math.floor(Math.random() * cols.length)],
    });
    document.body.appendChild(el);
    el.animate([
      { transform: 'translate(-50%,-50%) scale(1)', opacity: 1 },
      { transform: `translate(calc(-50% + ${tx}px), calc(-50% + ${ty}px)) scale(0)`, opacity: 0 }
    ], { duration: dur, easing: 'cubic-bezier(0,.55,.2,1)', fill: 'forwards' });
    setTimeout(() => el.remove(), dur + 60);
  }
}

/* ─── Overlay ─── */
const ov = document.getElementById('overlay');
function fadeOverlay(dir, cb) {
  if (dir === 'in') { ov.classList.add('on'); setTimeout(cb, 530); }
  else { ov.classList.remove('on'); if (cb) setTimeout(cb, 530); }
}

/* ─── Envelope 3D tilt ─── */
const envPerspective = document.getElementById('envPerspective');
const envBoxEl = document.getElementById('envBox');
let tiltActive = true;

envPerspective.addEventListener('mousemove', e => {
  if (!tiltActive) return;
  const r = envBoxEl.getBoundingClientRect();
  const rx = ((e.clientY - r.top) / r.height - .5) * -16;
  const ry = ((e.clientX - r.left) / r.width - .5) * 20;
  envBoxEl.style.transform = `rotateX(${rx}deg) rotateY(${ry}deg)`;
});
envPerspective.addEventListener('mouseleave', () => {
  envBoxEl.style.transition = 'transform .7s ease, filter .35s';
  envBoxEl.style.transform = '';
  setTimeout(() => envBoxEl.style.transition = 'filter .35s', 720);
});
envPerspective.addEventListener('mouseenter', () => {
  envBoxEl.style.transition = 'transform .12s ease, filter .35s';
});

/* ─── Open envelope ─── */
let opened = false;
function abrirEnvelope(e) {
  if (opened) return; opened = true;
  tiltActive = false;
  envBoxEl.style.transition = 'filter .35s';
  envBoxEl.style.transform = '';

  // Crack the seal with burst
  const sw = document.getElementById('sealWrap');
  sw.classList.add('crack');
  const sr = sw.getBoundingClientRect();
  burstParticles(sr.left + sr.width / 2, sr.top + sr.height / 2, 38);

  // Flash the page briefly
  ov.style.transition = 'opacity .08s ease';
  ov.style.opacity = '.18';
  setTimeout(() => { ov.style.opacity = '0'; setTimeout(() => ov.style.transition = 'opacity .52s ease', 100); }, 100);

  setTimeout(() => document.getElementById('envFlap').classList.add('open'), 320);
  setTimeout(() => document.getElementById('envInner').classList.add('rise'), 780);

  setTimeout(() => {
    heartTrailActive = true;
    fadeOverlay('in', () => {
      document.getElementById('t1').style.display = 'none';
      document.getElementById('t2').style.display = 'flex';
      fadeOverlay('out', () => mostrarCarta());
    });
  }, 2600);
}
document.getElementById('envBox').addEventListener('click', abrirEnvelope);
addCurHover(document.getElementById('envBox'));

/* ─── Show letter line by line ─── */
function mostrarCarta() {
  const cont = document.getElementById('stanzas');
  cont.innerHTML = '';
  let li = 0;

  estrofes.forEach((txt, si) => {
    const stEl = document.createElement('div');
    stEl.className = 'stanza'; stEl.id = 'st' + si;
    txt.split('\n').forEach(line => {
      const lEl = document.createElement('span');
      lEl.className = 'lline'; lEl.id = 'll' + li;
      lEl.textContent = line;
      stEl.appendChild(lEl); li++;
    });
    cont.appendChild(stEl);
  });

  const total = li;
  for (let i = 0; i < total; i++) {
    setTimeout(() => {
      document.getElementById('ll' + i)?.classList.add('vis');
      if (i === total - 1) {
        setTimeout(() => {
          document.getElementById('sep').classList.add('vis');
          setTimeout(() => {
            document.getElementById('assin').classList.add('vis');
            document.getElementById('btnA').classList.add('vis');
          }, 520);
        }, 720);
      }
    }, 160 + i * 215);
  }

  // Floating petals
  spawnLetterPetals();

  // Scroll progress
  const so = document.getElementById('scrollOuter');
  const pb = document.getElementById('rpb');
  so.addEventListener('scroll', () => {
    const pct = so.scrollTop / Math.max(1, so.scrollHeight - so.clientHeight) * 100;
    pb.style.width = Math.min(pct, 100) + '%';
  });

  // Back button
  const btn = document.getElementById('btnVoltar');
  btn.addEventListener('click', voltarEnvelope);
  addCurHover(btn);
}

/* ─── Floating petals over letter ─── */
function spawnLetterPetals() {
  const chars = ['♡', '✦', '✿', '·', '❧'];
  chars.forEach((c, i) => {
    const el = document.createElement('div');
    el.className = 'lp-float'; el.textContent = c;
    const dx = (Math.random() - .5) * 200;
    const dur = (12 + Math.random() * 12).toFixed(1);
    const dl = (i * 2.2 + Math.random() * 3).toFixed(1);
    el.style.cssText = `left:${8 + Math.random() * 84}vw;top:-4vh;--dx:${dx}px;--d:${dur}s;--dl:${dl}s;color:rgba(228,160,176,${.3 + Math.random() * .3});font-size:${.7 + Math.random() * .5}rem`;
    document.body.appendChild(el);
  });
}

/* ─── Back to envelope ─── */
function voltarEnvelope() {
  heartTrailActive = false;
  document.getElementById('rpb').style.width = '0%';
  document.querySelectorAll('.lp-float').forEach(p => p.remove());

  fadeOverlay('in', () => {
    document.getElementById('t2').style.display = 'none';

    // Reset envelope state
    const flap = document.getElementById('envFlap');
    flap.style.transition = 'none';
    flap.classList.remove('open');
    const sw = document.getElementById('sealWrap');
    sw.classList.remove('crack');
    sw.style.cssText = '';
    document.getElementById('envInner').classList.remove('rise');
    // Force reflow so the transition-none takes effect
    void flap.offsetHeight;
    flap.style.transition = '';

    opened = false; tiltActive = true;
    document.getElementById('t1').style.display = 'flex';
    fadeOverlay('out');
  });
}
</script>
</body>
</html>

