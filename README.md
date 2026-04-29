<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vonvati World Academy – Escuela de Baile Premium | Guadalajara</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Rajdhani:wght@400;600;700&family=Orbitron:wght@700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --red: #e0000f;
    --red-bright: #ff1a2b;
    --red-glow: rgba(224,0,15,0.6);
    --red-dim: rgba(224,0,15,0.15);
    --gold: #d4a017;
    --gold-bright: #f0c040;
    --white: #f5f0f0;
    --grey: #b0a8a8;
    --dark: #0a0000;
    --darker: #050000;
    --card-bg: rgba(20,0,0,0.85);
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--darker);
    color: var(--white);
    font-family: 'Rajdhani', sans-serif;
    font-size: 17px;
    line-height: 1.6;
    overflow-x: hidden;
    cursor: default;
  }

  /* ——— NOISE OVERLAY ——— */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.035'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: .4;
  }

  /* ——— SCROLLBAR ——— */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: #050000; }
  ::-webkit-scrollbar-thumb { background: var(--red); border-radius: 3px; }

  /* ——— UTILITIES ——— */
  .glow-text { text-shadow: 0 0 18px var(--red-glow), 0 0 40px var(--red-glow); }
  .gold-text { color: var(--gold-bright); text-shadow: 0 0 14px rgba(212,160,23,.7); }
  .section-label {
    font-family: 'Orbitron', sans-serif;
    font-size: .72rem;
    letter-spacing: 4px;
    color: var(--red-bright);
    text-transform: uppercase;
    margin-bottom: .5rem;
  }
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.4rem, 5vw, 4rem);
    line-height: 1;
    letter-spacing: 1px;
  }
  .btn-primary {
    display: inline-block;
    padding: .8rem 2.2rem;
    background: var(--red);
    color: #fff;
    font-family: 'Orbitron', sans-serif;
    font-size: .85rem;
    letter-spacing: 2px;
    text-decoration: none;
    border: none;
    cursor: pointer;
    clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    box-shadow: 0 0 24px var(--red-glow), 0 0 48px rgba(224,0,15,.25);
    transition: box-shadow .25s, transform .2s;
  }
  .btn-primary:hover {
    box-shadow: 0 0 36px var(--red-glow), 0 0 80px rgba(224,0,15,.4);
    transform: translateY(-2px);
  }
  .btn-outline {
    display: inline-block;
    padding: .75rem 2rem;
    border: 1.5px solid var(--red);
    color: var(--red-bright);
    font-family: 'Orbitron', sans-serif;
    font-size: .8rem;
    letter-spacing: 2px;
    text-decoration: none;
    cursor: pointer;
    background: transparent;
    clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    transition: background .2s, color .2s, box-shadow .2s;
  }
  .btn-outline:hover {
    background: var(--red-dim);
    box-shadow: 0 0 20px var(--red-glow);
    color: #fff;
  }

  .container { max-width: 1180px; margin: 0 auto; padding: 0 1.5rem; }

  /* ——— REVEAL ANIMATION ——— */
  .reveal { opacity: 0; transform: translateY(36px); transition: opacity .7s ease, transform .7s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* ——— NAV ——— */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 999;
    padding: .8rem 1.5rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: rgba(5,0,0,.88);
    border-bottom: 1px solid rgba(224,0,15,.3);
    backdrop-filter: blur(12px);
  }
  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.7rem;
    letter-spacing: 3px;
    color: var(--white);
  }
  .nav-logo span { color: var(--red-bright); text-shadow: 0 0 12px var(--red-glow); }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a { color: var(--grey); text-decoration: none; font-size: .9rem; letter-spacing: 1px; transition: color .2s; }
  .nav-links a:hover { color: var(--red-bright); }
  @media(max-width:680px){ .nav-links { display: none; } }

  /* ——— HERO ——— */
  #hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    position: relative;
    overflow: hidden;
    padding-top: 80px;
  }
  .hero-bg {
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 80% 60% at 60% 40%, rgba(160,0,10,.45) 0%, transparent 70%),
                radial-gradient(ellipse 40% 40% at 20% 80%, rgba(100,0,5,.3) 0%, transparent 60%),
                #050000;
  }
  .hero-grid-lines {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(224,0,15,.07) 1px, transparent 1px),
      linear-gradient(90deg, rgba(224,0,15,.07) 1px, transparent 1px);
    background-size: 60px 60px;
    animation: gridMove 20s linear infinite;
  }
  @keyframes gridMove { from{background-position:0 0} to{background-position:60px 60px} }
  .hero-content { position: relative; z-index: 2; max-width: 700px; }
  .hero-eyebrow {
    font-family: 'Orbitron', sans-serif;
    font-size: .7rem;
    letter-spacing: 5px;
    color: var(--red-bright);
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: .7rem;
  }
  .hero-eyebrow::before {
    content: '';
    display: inline-block;
    width: 40px; height: 1px;
    background: var(--red-bright);
    box-shadow: 0 0 6px var(--red-glow);
  }
  .hero-headline {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3.5rem, 10vw, 7rem);
    line-height: .95;
    letter-spacing: 2px;
    margin-bottom: 1.5rem;
  }
  .hero-headline .line-red {
    color: var(--red-bright);
    text-shadow: 0 0 30px var(--red-glow), 0 0 70px rgba(224,0,15,.3);
  }
  .hero-sub {
    font-size: 1.15rem;
    color: var(--grey);
    max-width: 520px;
    margin-bottom: 2rem;
    font-weight: 600;
    line-height: 1.7;
  }
  .hero-cta { display: flex; gap: 1rem; flex-wrap: wrap; margin-bottom: 2.5rem; }
  .hero-stats { display: flex; gap: 2.5rem; flex-wrap: wrap; }
  .stat { display: flex; flex-direction: column; }
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.2rem;
    color: var(--red-bright);
    text-shadow: 0 0 12px var(--red-glow);
    line-height: 1;
  }
  .stat-label { font-size: .78rem; color: var(--grey); letter-spacing: 1px; }
  .hero-badge {
    position: absolute;
    right: 5%;
    top: 50%;
    transform: translateY(-50%);
    width: min(280px, 38vw);
    aspect-ratio: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 2;
  }
  .badge-ring {
    position: absolute;
    inset: 0;
    border-radius: 50%;
    border: 2px solid rgba(224,0,15,.4);
    box-shadow: 0 0 40px rgba(224,0,15,.3), inset 0 0 40px rgba(224,0,15,.1);
    animation: spin 20s linear infinite;
  }
  .badge-ring-2 {
    position: absolute;
    inset: 16px;
    border-radius: 50%;
    border: 1px solid rgba(212,160,23,.3);
    animation: spin 12s linear infinite reverse;
  }
  .badge-inner {
    text-align: center;
    padding: 1rem;
  }
  .badge-price {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.2rem, 6vw, 3.5rem);
    color: var(--gold-bright);
    text-shadow: 0 0 20px rgba(212,160,23,.7);
    line-height: 1;
  }
  .badge-label { font-size: .75rem; letter-spacing: 2px; color: var(--grey); }
  @keyframes spin { from{transform:rotate(0deg)} to{transform:rotate(360deg)} }
  @media(max-width:768px){ .hero-badge { display: none; } }

  /* ——— PROMO BANNER ——— */
  #promo {
    background: var(--red);
    padding: 1.2rem 0;
    overflow: hidden;
    position: relative;
  }
  #promo::before, #promo::after {
    content: '';
    position: absolute;
    top: 0; bottom: 0;
    width: 60px;
    z-index: 2;
  }
  #promo::before { left: 0; background: linear-gradient(90deg, var(--red), transparent); }
  #promo::after { right: 0; background: linear-gradient(-90deg, var(--red), transparent); }
  .promo-track {
    display: flex;
    gap: 3rem;
    white-space: nowrap;
    animation: marquee 18s linear infinite;
  }
  .promo-item {
    font-family: 'Orbitron', sans-serif;
    font-size: .75rem;
    letter-spacing: 3px;
    color: #fff;
    display: flex;
    align-items: center;
    gap: 1rem;
  }
  .promo-item::before { content: '✦'; color: rgba(255,255,255,.6); }
  @keyframes marquee { from{transform:translateX(0)} to{transform:translateX(-50%)} }

  /* ——— URGENCY SECTION ——— */
  #urgency {
    padding: 5rem 0;
    background: linear-gradient(180deg, #050000 0%, #0f0000 50%, #050000 100%);
    position: relative;
  }
  #urgency::before {
    content: '';
    position: absolute;
    left: 50%; top: 0;
    width: 1px; height: 100%;
    background: linear-gradient(180deg, transparent, var(--red), transparent);
    transform: translateX(-50%);
  }
  .urgency-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }
  @media(max-width:768px){ .urgency-inner { grid-template-columns: 1fr; gap: 2rem; } }
  .urgency-card {
    background: var(--card-bg);
    border: 1px solid rgba(224,0,15,.35);
    padding: 2.5rem;
    position: relative;
    clip-path: polygon(0 0, calc(100% - 20px) 0, 100% 20px, 100% 100%, 20px 100%, 0 calc(100% - 20px));
    box-shadow: 0 0 40px rgba(224,0,15,.12), inset 0 0 20px rgba(224,0,15,.04);
  }
  .urgency-card::after {
    content: '';
    position: absolute;
    inset: 0;
    border: 1px solid transparent;
    background: linear-gradient(135deg, var(--red-glow), transparent, transparent) border-box;
    -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
    -webkit-mask-composite: destination-out;
    mask-composite: exclude;
    clip-path: polygon(0 0, calc(100% - 20px) 0, 100% 20px, 100% 100%, 20px 100%, 0 calc(100% - 20px));
    pointer-events: none;
  }
  .urgency-big {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(4rem, 10vw, 6rem);
    color: var(--red-bright);
    text-shadow: 0 0 40px var(--red-glow);
    line-height: 1;
  }
  .urgency-sub { font-size: 1.1rem; color: var(--grey); margin: .5rem 0 1.5rem; }
  .urgency-badge {
    display: inline-block;
    background: var(--red);
    padding: .3rem 1rem;
    font-family: 'Orbitron', sans-serif;
    font-size: .65rem;
    letter-spacing: 2px;
    clip-path: polygon(6px 0%, 100% 0%, calc(100% - 6px) 100%, 0% 100%);
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%,100%{ box-shadow: 0 0 12px var(--red-glow); }
    50%{ box-shadow: 0 0 28px var(--red-glow), 0 0 50px rgba(224,0,15,.3); }
  }

  /* ——— PROBLEM / SOLUTION ——— */
  #problema {
    padding: 5rem 0;
    background: #050000;
  }
  .problem-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
    margin-top: 3rem;
  }
  @media(max-width:680px){ .problem-grid { grid-template-columns: 1fr; } }
  .prob-card {
    background: rgba(10,0,0,.9);
    border: 1px solid rgba(100,0,5,.5);
    padding: 1.8rem;
    display: flex;
    gap: 1rem;
    align-items: flex-start;
    transition: border-color .3s, box-shadow .3s;
  }
  .prob-card:hover { border-color: rgba(224,0,15,.6); box-shadow: 0 0 20px rgba(224,0,15,.08); }
  .prob-icon { font-size: 1.8rem; flex-shrink: 0; }
  .prob-text h3 { font-family: 'Rajdhani', sans-serif; font-size: 1.15rem; font-weight: 700; margin-bottom: .3rem; }
  .prob-text p { color: var(--grey); font-size: .95rem; }
  .sol-arrow {
    grid-column: 1 / -1;
    text-align: center;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    color: var(--red-bright);
    text-shadow: 0 0 20px var(--red-glow);
    letter-spacing: 3px;
  }
  .sol-card {
    background: linear-gradient(135deg, rgba(224,0,15,.12), rgba(20,0,0,.95));
    border: 1px solid rgba(224,0,15,.5);
    padding: 1.8rem;
    display: flex;
    gap: 1rem;
    align-items: flex-start;
    box-shadow: 0 0 24px rgba(224,0,15,.1);
  }
  .sol-card h3 { font-weight: 700; font-size: 1.15rem; color: var(--white); margin-bottom: .3rem; }
  .sol-card p { color: var(--grey); font-size: .95rem; }

  /* ——— CLASES ——— */
  #clases {
    padding: 5rem 0;
    background: linear-gradient(180deg, #050000 0%, #0a0000 100%);
  }
  .classes-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 1.2rem;
    margin-top: 3rem;
  }
  .class-card {
    background: var(--card-bg);
    border: 1px solid rgba(100,0,5,.5);
    padding: 1.5rem;
    cursor: default;
    position: relative;
    overflow: hidden;
    transition: transform .3s, border-color .3s, box-shadow .3s;
  }
  .class-card::before {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--red-bright), transparent);
    transform: scaleX(0);
    transition: transform .35s;
  }
  .class-card:hover { transform: translateY(-4px); border-color: var(--red-bright); box-shadow: 0 0 30px rgba(224,0,15,.15); }
  .class-card:hover::before { transform: scaleX(1); }
  .class-card.featured { border-color: var(--red-bright); box-shadow: 0 0 30px rgba(224,0,15,.2); }
  .class-card.featured::after {
    content: '★ DESTACADO';
    position: absolute;
    top: .7rem; right: .7rem;
    background: var(--red);
    font-family: 'Orbitron', sans-serif;
    font-size: .55rem;
    letter-spacing: 1.5px;
    padding: .2rem .5rem;
    clip-path: polygon(4px 0%, 100% 0%, calc(100% - 4px) 100%, 0% 100%);
  }
  .class-emoji { font-size: 2rem; margin-bottom: .8rem; }
  .class-name { font-family: 'Bebas Neue', sans-serif; font-size: 1.5rem; letter-spacing: 1px; color: var(--white); }
  .class-desc { color: var(--grey); font-size: .88rem; margin-top: .3rem; }

  /* ——— PRECIOS ——— */
  #precios {
    padding: 5rem 0;
    background: #050000;
  }
  .prices-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }
  .price-card {
    background: var(--card-bg);
    border: 1px solid rgba(100,0,5,.5);
    padding: 2rem 1.8rem;
    position: relative;
    clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 16px 100%, 0 calc(100% - 16px));
    transition: transform .3s, box-shadow .3s;
  }
  .price-card:hover { transform: translateY(-5px); box-shadow: 0 0 40px rgba(224,0,15,.15); }
  .price-card.popular {
    border-color: var(--red-bright);
    background: linear-gradient(160deg, rgba(224,0,15,.14), var(--card-bg));
    box-shadow: 0 0 50px rgba(224,0,15,.2);
    transform: scale(1.03);
  }
  .price-card.popular:hover { transform: scale(1.05) translateY(-5px); }
  .popular-badge {
    position: absolute;
    top: -1px; left: 50%;
    transform: translateX(-50%);
    background: var(--red);
    font-family: 'Orbitron', sans-serif;
    font-size: .6rem;
    letter-spacing: 2px;
    padding: .3rem 1.2rem;
    white-space: nowrap;
    clip-path: polygon(0 0, 100% 0, calc(100% - 6px) 100%, 6px 100%);
  }
  .price-label { font-family: 'Orbitron', sans-serif; font-size: .7rem; letter-spacing: 2px; color: var(--grey); margin-bottom: .8rem; }
  .price-amount {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.5rem, 6vw, 3.2rem);
    line-height: 1;
    margin-bottom: .3rem;
  }
  .price-amount .currency { font-size: 1.2rem; vertical-align: top; margin-top: .4rem; display: inline-block; color: var(--grey); font-family: 'Rajdhani', sans-serif; }
  .price-period { color: var(--grey); font-size: .85rem; margin-bottom: 1rem; }
  .price-divider { height: 1px; background: rgba(224,0,15,.2); margin: 1rem 0; }
  .price-features { list-style: none; }
  .price-features li { color: var(--grey); font-size: .9rem; padding: .3rem 0; display: flex; gap: .5rem; }
  .price-features li::before { content: '▸'; color: var(--red-bright); flex-shrink: 0; }
  .price-cta { margin-top: 1.5rem; display: block; text-align: center; }
  .prices-special {
    margin-top: 2.5rem;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 1.2rem;
  }
  .special-card {
    background: rgba(10,0,0,.9);
    border: 1px solid rgba(212,160,23,.3);
    padding: 1.5rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 12px, 100% 100%, 12px 100%, 0 calc(100% - 12px));
    transition: box-shadow .3s;
  }
  .special-card:hover { box-shadow: 0 0 20px rgba(212,160,23,.15); border-color: rgba(212,160,23,.6); }
  .special-icon { font-size: 1.8rem; }
  .special-info { }
  .special-name { font-weight: 700; font-size: 1rem; color: var(--gold-bright); }
  .special-price { font-family: 'Bebas Neue', sans-serif; font-size: 1.8rem; color: var(--white); line-height: 1; }
  .special-detail { font-size: .8rem; color: var(--grey); }

  /* ——— EXPERIENCIA ——— */
  #experiencia {
    padding: 5rem 0;
    background: linear-gradient(180deg, #050000, #0d0000, #050000);
  }
  .exp-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    margin-top: 3rem;
  }
  @media(max-width:768px){ .exp-grid { grid-template-columns: 1fr; } }
  .exp-card {
    text-align: center;
    padding: 2.5rem 1.5rem;
    background: rgba(10,0,0,.7);
    border: 1px solid rgba(100,0,5,.4);
    position: relative;
    overflow: hidden;
    transition: box-shadow .35s, border-color .35s;
  }
  .exp-card::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 80% 60% at 50% 110%, rgba(224,0,15,.1) 0%, transparent 70%);
    pointer-events: none;
  }
  .exp-card:hover { box-shadow: 0 0 40px rgba(224,0,15,.12); border-color: rgba(224,0,15,.45); }
  .exp-icon { font-size: 2.8rem; margin-bottom: 1rem; }
  .exp-title { font-family: 'Bebas Neue', sans-serif; font-size: 1.6rem; letter-spacing: 1px; margin-bottom: .6rem; }
  .exp-desc { color: var(--grey); font-size: .95rem; }

  /* ——— TESTIMONIOS ——— */
  #testimonios {
    padding: 5rem 0;
    background: #050000;
  }
  .testi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
    margin-top: 3rem;
  }
  .testi-card {
    background: var(--card-bg);
    border: 1px solid rgba(100,0,5,.4);
    padding: 2rem;
    position: relative;
  }
  .testi-card::before {
    content: '"';
    position: absolute;
    top: .8rem; left: 1.2rem;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 5rem;
    color: rgba(224,0,15,.15);
    line-height: 1;
  }
  .testi-stars { color: var(--gold-bright); font-size: .9rem; margin-bottom: .8rem; }
  .testi-text { color: var(--grey); font-size: .95rem; line-height: 1.7; margin-bottom: 1.2rem; font-style: italic; position: relative; z-index: 1; }
  .testi-author { display: flex; align-items: center; gap: .8rem; }
  .testi-avatar {
    width: 40px; height: 40px; border-radius: 50%;
    background: var(--red-dim);
    border: 2px solid rgba(224,0,15,.4);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.2rem;
    color: var(--red-bright);
  }
  .testi-name { font-weight: 700; font-size: .95rem; }
  .testi-role { color: var(--grey); font-size: .8rem; }

  /* ——— CTA SECTION ——— */
  #cta-section {
    padding: 6rem 0;
    background: linear-gradient(135deg, #080000, #120000, #050000);
    position: relative;
    overflow: hidden;
  }
  #cta-section::before {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(224,0,15,.15) 0%, transparent 70%);
    pointer-events: none;
  }
  .cta-inner { text-align: center; position: relative; z-index: 2; }
  .cta-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 8vw, 5.5rem);
    letter-spacing: 2px;
    line-height: 1;
    margin-bottom: 1rem;
  }
  .cta-sub { color: var(--grey); font-size: 1.1rem; max-width: 500px; margin: 0 auto 2rem; }
  .cta-buttons { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }
  .btn-whatsapp {
    display: inline-flex;
    align-items: center;
    gap: .6rem;
    padding: .9rem 2.2rem;
    background: #25D366;
    color: #fff;
    font-family: 'Orbitron', sans-serif;
    font-size: .82rem;
    letter-spacing: 1.5px;
    text-decoration: none;
    border: none;
    cursor: pointer;
    clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    box-shadow: 0 0 20px rgba(37,211,102,.3);
    transition: box-shadow .25s, transform .2s;
  }
  .btn-whatsapp:hover { box-shadow: 0 0 40px rgba(37,211,102,.5); transform: translateY(-2px); }

  /* ——— FORM ——— */
  #registro {
    padding: 5rem 0;
    background: #050000;
    border-top: 1px solid rgba(224,0,15,.15);
  }
  .form-wrapper {
    max-width: 560px;
    margin: 3rem auto 0;
    background: var(--card-bg);
    border: 1px solid rgba(224,0,15,.3);
    padding: 2.5rem;
    clip-path: polygon(0 0, calc(100% - 20px) 0, 100% 20px, 100% 100%, 20px 100%, 0 calc(100% - 20px));
  }
  .form-group { margin-bottom: 1.2rem; }
  .form-group label {
    display: block;
    font-family: 'Orbitron', sans-serif;
    font-size: .65rem;
    letter-spacing: 2px;
    color: var(--grey);
    margin-bottom: .4rem;
  }
  .form-group input,
  .form-group select {
    width: 100%;
    background: rgba(255,255,255,.04);
    border: 1px solid rgba(224,0,15,.25);
    color: var(--white);
    padding: .75rem 1rem;
    font-family: 'Rajdhani', sans-serif;
    font-size: 1rem;
    outline: none;
    transition: border-color .25s, box-shadow .25s;
  }
  .form-group input::placeholder { color: rgba(176,168,168,.4); }
  .form-group input:focus,
  .form-group select:focus { border-color: var(--red); box-shadow: 0 0 16px rgba(224,0,15,.15); }
  .form-group select option { background: #0a0000; }
  .form-submit { width: 100%; margin-top: .5rem; font-size: .85rem; padding: 1rem; clip-path: none; }
  .form-note { text-align: center; color: var(--grey); font-size: .8rem; margin-top: 1rem; }

  /* ——— FOOTER ——— */
  footer {
    background: #030000;
    border-top: 1px solid rgba(224,0,15,.2);
    padding: 3rem 0 2rem;
  }
  .footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 3rem;
    margin-bottom: 2rem;
  }
  @media(max-width:680px){ .footer-grid { grid-template-columns: 1fr; gap: 2rem; } }
  .footer-brand .logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    letter-spacing: 3px;
    margin-bottom: .5rem;
  }
  .footer-brand .logo span { color: var(--red-bright); text-shadow: 0 0 10px var(--red-glow); }
  .footer-brand p { color: var(--grey); font-size: .9rem; line-height: 1.6; max-width: 300px; }
  .footer-col h4 {
    font-family: 'Orbitron', sans-serif;
    font-size: .65rem;
    letter-spacing: 3px;
    color: var(--red-bright);
    margin-bottom: 1rem;
    text-transform: uppercase;
  }
  .footer-col ul { list-style: none; }
  .footer-col li { color: var(--grey); font-size: .9rem; padding: .25rem 0; }
  .footer-col a { color: var(--grey); text-decoration: none; transition: color .2s; }
  .footer-col a:hover { color: var(--red-bright); }
  .footer-bottom {
    border-top: 1px solid rgba(224,0,15,.1);
    padding-top: 1.5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
  }
  .footer-bottom p { color: rgba(176,168,168,.5); font-size: .8rem; }
  .social-links { display: flex; gap: 1rem; }
  .social-link {
    display: flex; align-items: center; justify-content: center;
    width: 36px; height: 36px;
    border: 1px solid rgba(224,0,15,.3);
    color: var(--grey);
    text-decoration: none;
    font-size: .9rem;
    transition: border-color .2s, color .2s, box-shadow .2s;
  }
  .social-link:hover { border-color: var(--red-bright); color: var(--red-bright); box-shadow: 0 0 12px var(--red-glow); }

  /* ——— FLOATING WHATSAPP ——— */
  #float-wa {
    position: fixed;
    bottom: 1.8rem;
    right: 1.8rem;
    z-index: 9000;
    display: flex;
    align-items: center;
    gap: .8rem;
    background: #25D366;
    color: #fff;
    text-decoration: none;
    padding: .85rem 1.4rem;
    font-family: 'Orbitron', sans-serif;
    font-size: .7rem;
    letter-spacing: 1.5px;
    clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    box-shadow: 0 0 24px rgba(37,211,102,.4);
    animation: floatBounce 3s ease-in-out infinite;
  }
  #float-wa:hover { box-shadow: 0 0 40px rgba(37,211,102,.6); }
  @keyframes floatBounce {
    0%,100%{ transform: translateY(0); }
    50%{ transform: translateY(-6px); }
  }
  .wa-icon { font-size: 1.2rem; }

  /* ——— KIDS ——— */
  #kids {
    padding: 4rem 0;
    background: #060000;
    border-top: 1px solid rgba(224,0,15,.1);
    border-bottom: 1px solid rgba(224,0,15,.1);
  }
  .kids-inner {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-items: center;
  }
  @media(max-width:680px){ .kids-inner { grid-template-columns: 1fr; } }
  .kids-highlight {
    background: linear-gradient(135deg, rgba(212,160,23,.1), rgba(10,0,0,.95));
    border: 1px solid rgba(212,160,23,.35);
    padding: 2.5rem;
    clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 16px 100%, 0 calc(100% - 16px));
    text-align: center;
  }
  .kids-emoji { font-size: 3.5rem; margin-bottom: 1rem; }
  .kids-price { font-family: 'Bebas Neue', sans-serif; font-size: 3.5rem; color: var(--gold-bright); text-shadow: 0 0 16px rgba(212,160,23,.6); }
  .kids-period { color: var(--grey); font-size: .9rem; }
  .kids-schedule { margin-top: 1rem; font-family: 'Orbitron', sans-serif; font-size: .7rem; letter-spacing: 2px; color: var(--red-bright); }

  /* ——— URGENCY COUNTDOWN (FAKE) ——— */
  .countdown-wrap { margin-top: 1rem; }
  .countdown-label {
    font-family: 'Orbitron', sans-serif;
    font-size: .6rem;
    letter-spacing: 3px;
    color: var(--grey);
    margin-bottom: .4rem;
    text-transform: uppercase;
  }
  .countdown { display: flex; gap: .5rem; }
  .count-unit {
    background: rgba(224,0,15,.12);
    border: 1px solid rgba(224,0,15,.3);
    padding: .5rem .8rem;
    text-align: center;
    min-width: 52px;
  }
  .count-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.8rem;
    color: var(--red-bright);
    text-shadow: 0 0 10px var(--red-glow);
    line-height: 1;
    display: block;
  }
  .count-lbl { font-size: .55rem; letter-spacing: 1px; color: var(--grey); text-transform: uppercase; }

  /* scrollbar hiding helper */
  @media(max-width:480px){
    .prices-grid { grid-template-columns: 1fr; }
    .price-card.popular { transform: scale(1); }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">VON<span>VATI</span></div>
  <ul class="nav-links">
    <li><a href="#clases">Clases</a></li>
    <li><a href="#precios">Precios</a></li>
    <li><a href="#testimonios">Alumnos</a></li>
    <li><a href="#registro" class="btn-primary" style="padding:.5rem 1.2rem;font-size:.7rem;">Inscríbete</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid-lines"></div>
  <div class="container">
    <div class="hero-content">
      <div class="hero-eyebrow">Guadalajara, México · Escuela Premium</div>
      <h1 class="hero-headline">
        APRENDE<br>
        A <span class="line-red">BAILAR</span><br>
        DESDE CERO
      </h1>
      <p class="hero-sub">Transforma tu cuerpo, tu confianza y tu vida social. Únete a la comunidad de baile más vibrante de Guadalajara.</p>
      <div class="hero-cta">
        <a href="#registro" class="btn-primary">Inscríbete Ahora</a>
        <a href="#clases" class="btn-outline">Ver Clases</a>
      </div>
      <div class="hero-stats">
        <div class="stat">
          <span class="stat-num">500+</span>
          <span class="stat-label">Alumnos activos</span>
        </div>
        <div class="stat">
          <span class="stat-num">7</span>
          <span class="stat-label">Estilos de baile</span>
        </div>
        <div class="stat">
          <span class="stat-num">5★</span>
          <span class="stat-label">Calificación</span>
        </div>
      </div>
    </div>
    <!-- Badge -->
    <div class="hero-badge">
      <div class="badge-ring"></div>
      <div class="badge-ring-2"></div>
      <div class="badge-inner">
        <div style="font-family:'Orbitron',sans-serif;font-size:.6rem;letter-spacing:3px;color:var(--grey);margin-bottom:.3rem;">DESDE</div>
        <div class="badge-price">$600</div>
        <div style="font-family:'Bebas Neue',sans-serif;font-size:1.4rem;color:var(--white);margin-top:.2rem;">AL MES</div>
        <div class="badge-label">MXN · UN CURSO</div>
        <div style="margin-top:.8rem;font-family:'Orbitron',sans-serif;font-size:.55rem;letter-spacing:2px;color:var(--red-bright);">⬣ CUPO LIMITADO</div>
      </div>
    </div>
  </div>
</section>

<!-- PROMO MARQUEE -->
<section id="promo">
  <div class="promo-track">
    <span class="promo-item">CLASES DE SALSA · BACHATA · CUMBIA · HOUSE · HEELS</span>
    <span class="promo-item">SOCIALES LOS SÁBADOS</span>
    <span class="promo-item">EVENTOS ESPECIALES</span>
    <span class="promo-item">COMUNIDAD VIBRANTE</span>
    <span class="promo-item">DESDE $600 AL MES</span>
    <span class="promo-item">CLASES DE SALSA · BACHATA · CUMBIA · HOUSE · HEELS</span>
    <span class="promo-item">SOCIALES LOS SÁBADOS</span>
    <span class="promo-item">EVENTOS ESPECIALES</span>
    <span class="promo-item">COMUNIDAD VIBRANTE</span>
    <span class="promo-item">DESDE $600 AL MES</span>
  </div>
</section>

<!-- URGENCIA -->
<section id="urgency">
  <div class="container">
    <div class="urgency-inner">
      <div class="urgency-card reveal">
        <p class="section-label">Oferta Especial</p>
        <div class="urgency-big">$600</div>
        <div style="font-family:'Bebas Neue',sans-serif;font-size:1.6rem;color:var(--white);letter-spacing:1px;">AL MES · UN CURSO</div>
        <p class="urgency-sub">Aprende salsa, bachata, cumbia o el ritmo de tu elección con los mejores instructores de GDL.</p>
        <span class="urgency-badge">⚡ Solo esta semana — cupos limitados</span>
        <a href="#registro" class="btn-primary" style="margin-top:1.8rem;display:inline-block;">Reserva Tu Lugar</a>
      </div>
      <div class="reveal" style="transition-delay:.15s;">
        <p class="section-label">Cuenta Regresiva</p>
        <h2 class="section-title" style="margin-bottom:1rem;">LA OFERTA<br>TERMINA<br><span style="color:var(--red-bright)">PRONTO</span></h2>
        <p style="color:var(--grey);margin-bottom:1.2rem;">Los cupos se llenan cada semana. No esperes más y asegura tu lugar hoy.</p>
        <div class="countdown-wrap">
          <div class="countdown-label">Tiempo restante</div>
          <div class="countdown">
            <div class="count-unit"><span class="count-num" id="cd-h">04</span><span class="count-lbl">Hrs</span></div>
            <div class="count-unit"><span class="count-num" id="cd-m">32</span><span class="count-lbl">Min</span></div>
            <div class="count-unit"><span class="count-num" id="cd-s">58</span><span class="count-lbl">Seg</span></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROBLEMA / SOLUCIÓN -->
<section id="problema">
  <div class="container">
    <div class="reveal" style="text-align:center;">
      <p class="section-label">¿Te identificas?</p>
      <h2 class="section-title">¿CUÁL ES TU<br><span class="glow-text" style="color:var(--red-bright)">EXCUSA</span>?</h2>
    </div>
    <div class="problem-grid">
      <div class="prob-card reveal">
        <div class="prob-icon">😬</div>
        <div class="prob-text">
          <h3>"No sé bailar nada"</h3>
          <p>Crees que el baile no es para ti. Que naciste sin ritmo. Que es demasiado tarde para aprender.</p>
        </div>
      </div>
      <div class="prob-card reveal" style="transition-delay:.1s;">
        <div class="prob-icon">😳</div>
        <div class="prob-text">
          <h3>"Me da pena hacerlo mal"</h3>
          <p>Miedo al ridículo, a equivocarte, a que te vean. Ese miedo te ha impedido siquiera intentarlo.</p>
        </div>
      </div>
      <div class="prob-card reveal" style="transition-delay:.2s;">
        <div class="prob-icon">🏠</div>
        <div class="prob-text">
          <h3>"No tengo vida social"</h3>
          <p>Fines de semana vacíos. Sin planes, sin comunidad, sin actividad que te llene de energía.</p>
        </div>
      </div>
      <div class="prob-card reveal" style="transition-delay:.3s;">
        <div class="prob-icon">💪</div>
        <div class="prob-text">
          <h3>"Quiero ejercitarme pero me aburre el gym"</h3>
          <p>Necesitas moverte, quemas calorías y sudar, pero el gimnasio tradicional no te motiva.</p>
        </div>
      </div>
      <div class="sol-arrow reveal" style="transition-delay:.4s;">↓ VONVATI LO SOLUCIONA ↓</div>
      <div class="sol-card reveal" style="transition-delay:.5s;">
        <div class="prob-icon">🔥</div>
        <div class="sol-card">
          <div class="prob-text" style="grid-column:1/-1;">
            <h3>Empiezas desde cero y bailas en semanas</h3>
            <p>Nuestro método está diseñado para principiantes absolutos. Con instructores pacientes, ambiente sin juicios y una comunidad que te impulsa.</p>
          </div>
        </div>
      </div>
      <div class="sol-card reveal" style="transition-delay:.6s;">
        <div class="prob-icon">🎉</div>
        <div class="sol-card">
          <div class="prob-text" style="grid-column:1/-1;">
            <h3>Sociales cada sábado + comunidad activa</h3>
            <p>No solo aprendes a bailar, te unes a una comunidad vibrante. Eventos, amigos nuevos y plan fijo cada semana.</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CLASES -->
<section id="clases">
  <div class="container">
    <div class="reveal" style="text-align:center;">
      <p class="section-label">Estilos de Baile</p>
      <h2 class="section-title">NUESTRAS<br><span class="glow-text" style="color:var(--red-bright)">CLASES</span></h2>
      <p style="color:var(--grey);max-width:540px;margin:.8rem auto 0;">Desde salsa hasta heels — elige tu ritmo y domínalo con los mejores.</p>
    </div>
    <div class="classes-grid">
      <div class="class-card featured reveal">
        <div class="class-emoji">💃</div>
        <div class="class-name">Salsa</div>
        <div class="class-desc">El ritmo que conquista. Aprende desde pasos básicos hasta giros y combinaciones sociales.</div>
      </div>
      <div class="class-card reveal" style="transition-delay:.08s">
        <div class="class-emoji">🌹</div>
        <div class="class-name">Bachata</div>
        <div class="class-desc">Sensual y fluida. Domina el ritmo que está de moda en todo el mundo.</div>
      </div>
      <div class="class-card reveal" style="transition-delay:.16s">
        <div class="class-emoji">🎺</div>
        <div class="class-name">Cumbia</div>
        <div class="class-desc">Raíces mexicanas con energía imparable. El ritmo que nunca falla en ninguna fiesta.</div>
      </div>
      <div class="class-card reveal" style="transition-delay:.24s">
        <div class="class-emoji">🎶</div>
        <div class="class-name">Salsa Cubana</div>
        <div class="class-desc">Movimiento circular, cuerpo libre y una conexión única con tu pareja y la música.</div>
      </div>
      <div class="class-card reveal" style="transition-delay:.32s">
        <div class="class-emoji">🎧</div>
        <div class="class-name">House</div>
        <div class="class-desc">Underground, urbano y libre. Técnica y freestyle se fusionan en el beat de la pista.</div>
      </div>
      <div class="class-card reveal" style="transition-delay:.4s">
        <div class="class-emoji">👠</div>
        <div class="class-name">Heels</div>
        <div class="class-desc">Poder, confianza y feminidad. Bailar en tacones como las pros de los mejores videos.</div>
      </div>
      <div class="class-card reveal" style="transition-delay:.48s;border-color:rgba(212,160,23,.35)">
        <div class="class-emoji">⭐</div>
        <div class="class-name" style="color:var(--gold-bright);">Salsa Kids</div>
        <div class="class-desc">Lunes y miércoles 7:00 PM. Para los más pequeños de la familia. Diversión garantizada.</div>
      </div>
    </div>
  </div>
</section>

<!-- PRECIOS -->
<section id="precios">
  <div class="container">
    <div class="reveal" style="text-align:center;">
      <p class="section-label">Planes y Precios</p>
      <h2 class="section-title">INVIERTE EN<br><span class="glow-text" style="color:var(--red-bright)">TU VERSIÓN</span><br>BAILADORA</h2>
      <p style="color:var(--grey);max-width:520px;margin:.8rem auto 0;">Sin contratos forzosos. Sin compromisos eternos. Solo tú y el baile.</p>
    </div>
    <div class="prices-grid">
      <!-- 1 CURSO -->
      <div class="price-card reveal">
        <div class="price-label">Un Curso</div>
        <div class="price-amount"><span class="currency">$</span>600</div>
        <div class="price-period">MXN / mes</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li>1 estilo de baile a elegir</li>
          <li>Clases grupales semanales</li>
          <li>Acceso a sociales sábados</li>
          <li>Comunidad Vonvati</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20del%20plan%201%20curso" target="_blank" class="btn-outline price-cta">Comenzar</a>
      </div>
      <!-- 2 CURSOS (POPULAR) -->
      <div class="price-card popular reveal" style="transition-delay:.12s">
        <div class="popular-badge">👉 MÁS POPULAR</div>
        <div class="price-label" style="margin-top:.8rem;">Dos Cursos</div>
        <div class="price-amount" style="color:var(--red-bright);text-shadow:0 0 20px var(--red-glow)"><span class="currency">$</span>1,000</div>
        <div class="price-period">MXN / mes</div>
        <div class="price-divider" style="border-color:rgba(224,0,15,.35)"></div>
        <ul class="price-features">
          <li>2 estilos de baile a elegir</li>
          <li>Clases grupales semanales</li>
          <li>Acceso a sociales sábados</li>
          <li>Comunidad Vonvati</li>
          <li style="color:var(--gold-bright)">Ahorro de $200 MXN</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20del%20plan%202%20cursos" target="_blank" class="btn-primary price-cta">¡Lo Quiero!</a>
      </div>
      <!-- 3 CURSOS -->
      <div class="price-card reveal" style="transition-delay:.24s">
        <div class="price-label">Tres Cursos</div>
        <div class="price-amount"><span class="currency">$</span>1,350</div>
        <div class="price-period">MXN / mes</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li>3 estilos de baile a elegir</li>
          <li>Clases grupales semanales</li>
          <li>Acceso a sociales sábados</li>
          <li>Comunidad Vonvati</li>
          <li style="color:var(--gold-bright)">Máximo aprendizaje</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20del%20plan%203%20cursos" target="_blank" class="btn-outline price-cta">Comenzar</a>
      </div>
      <!-- 4 CLASES -->
      <div class="price-card reveal" style="transition-delay:.36s">
        <div class="price-label">4 Clases al Mes</div>
        <div class="price-amount"><span class="currency">$</span>450</div>
        <div class="price-period">MXN / mes</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li>4 clases en el mes</li>
          <li>Horario flexible</li>
          <li>Ideal para agenda ocupada</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20del%20plan%204%20clases" target="_blank" class="btn-outline price-cta">Comenzar</a>
      </div>
      <!-- CLASE SUELTA -->
      <div class="price-card reveal" style="transition-delay:.44s">
        <div class="price-label">Clase Suelta</div>
        <div class="price-amount"><span class="currency">$</span>150</div>
        <div class="price-period">MXN / clase</div>
        <div class="price-divider"></div>
        <ul class="price-features">
          <li>Sin compromiso mensual</li>
          <li>Ideal para probar antes de inscribirte</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20tomar%20una%20clase%20suelta" target="_blank" class="btn-outline price-cta">Reservar Clase</a>
      </div>
      <!-- ANUALIDAD -->
      <div class="price-card reveal" style="transition-delay:.52s;border-color:rgba(212,160,23,.4)">
        <div class="price-label" style="color:var(--gold-bright)">Anualidad</div>
        <div class="price-amount" style="color:var(--gold-bright);text-shadow:0 0 16px rgba(212,160,23,.5)"><span class="currency" style="color:var(--gold)">$</span>6,000</div>
        <div class="price-period">MXN / año por género</div>
        <div class="price-divider" style="background:rgba(212,160,23,.2)"></div>
        <ul class="price-features">
          <li>Acceso todo el año</li>
          <li>Todos los eventos sociales</li>
          <li style="color:var(--gold-bright)">La mejor inversión</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20de%20la%20anualidad" target="_blank" class="btn-outline price-cta" style="border-color:rgba(212,160,23,.5);color:var(--gold-bright)">Info Anualidad</a>
      </div>
    </div>
    <!-- PLANES ESPECIALES -->
    <div class="reveal" style="margin-top:3rem;">
      <p class="section-label" style="text-align:center;">Planes Especiales</p>
      <div class="prices-special">
        <div class="special-card">
          <div class="special-icon">💑</div>
          <div class="special-info">
            <div class="special-name">En Pareja</div>
            <div class="special-price">$1,100 <span style="font-size:1rem;font-family:'Rajdhani';color:var(--grey)">MXN</span></div>
            <div class="special-detail">Ambos aprenden juntos · 1 curso c/u</div>
          </div>
        </div>
        <div class="special-card">
          <div class="special-icon">👥</div>
          <div class="special-info">
            <div class="special-name">Grupo de 3</div>
            <div class="special-price">$1,350 <span style="font-size:1rem;font-family:'Rajdhani';color:var(--grey)">MXN</span></div>
            <div class="special-detail">3 personas · 1 curso cada una</div>
          </div>
        </div>
        <div class="special-card" style="border-color:rgba(212,160,23,.3)">
          <div class="special-icon">🧒</div>
          <div class="special-info">
            <div class="special-name" style="color:var(--gold-bright)">Salsa Kids</div>
            <div class="special-price" style="color:var(--gold-bright)">$550 <span style="font-size:1rem;font-family:'Rajdhani';color:var(--grey)">MXN</span></div>
            <div class="special-detail">Mensual · Lun & Mié 7:00 PM</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- KIDS SPOTLIGHT -->
<section id="kids">
  <div class="container">
    <div class="kids-inner">
      <div class="reveal">
        <p class="section-label">Para los Pequeños</p>
        <h2 class="section-title">SALSA<br><span class="gold-text">KIDS</span></h2>
        <p style="color:var(--grey);margin:1rem 0;">El baile enseña disciplina, coordinación y confianza desde pequeño. Nuestro programa Kids es divertido, seguro y orientado al aprendizaje lúdico.</p>
        <ul style="list-style:none;color:var(--grey);display:flex;flex-direction:column;gap:.5rem;margin-bottom:1.5rem;">
          <li>⭐ &nbsp;Instructores especializados en niños</li>
          <li>⭐ &nbsp;Ambiente divertido y sin presión</li>
          <li>⭐ &nbsp;Grupos pequeños para mejor atención</li>
          <li>⭐ &nbsp;Lunes y Miércoles 7:00 PM</li>
        </ul>
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20de%20Salsa%20Kids" target="_blank" class="btn-primary">Info Salsa Kids</a>
      </div>
      <div class="kids-highlight reveal" style="transition-delay:.15s">
        <div class="kids-emoji">💫</div>
        <div style="font-family:'Orbitron',sans-serif;font-size:.65rem;letter-spacing:3px;color:var(--grey);margin-bottom:.5rem;">MENSUALIDAD</div>
        <div class="kids-price">$550</div>
        <div class="kids-period">MXN / mes</div>
        <div class="kids-schedule">Lunes · Miércoles · 7:00 PM</div>
        <div style="margin-top:1.5rem;padding-top:1rem;border-top:1px solid rgba(212,160,23,.2)">
          <div style="color:var(--grey);font-size:.85rem;line-height:1.6;">Clases diseñadas para niñas y niños<br>con ritmo, energía y mucha diversión.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCIA -->
<section id="experiencia">
  <div class="container">
    <div class="reveal" style="text-align:center">
      <p class="section-label">La Experiencia</p>
      <h2 class="section-title">MÁS QUE<br>CLASES DE BAILE<br><span class="glow-text" style="color:var(--red-bright)">ES UN ESTILO DE VIDA</span></h2>
    </div>
    <div class="exp-grid">
      <div class="exp-card reveal">
        <div class="exp-icon">🎉</div>
        <div class="exp-title">Sociales Sábado</div>
        <div class="exp-desc">Cada semana, los sábados se convierten en una noche de baile social donde pones en práctica todo lo aprendido con la comunidad.</div>
      </div>
      <div class="exp-card reveal" style="transition-delay:.12s">
        <div class="exp-icon">🤝</div>
        <div class="exp-title">Comunidad Real</div>
        <div class="exp-desc">No solo aprendes a bailar, haces amigos de verdad. La comunidad Vonvati es unida, activa y siempre lista para pasarla bien.</div>
      </div>
      <div class="exp-card reveal" style="transition-delay:.24s">
        <div class="exp-icon">⚡</div>
        <div class="exp-title">Energía Premium</div>
        <div class="exp-desc">Estudios profesionales, música top, instructores apasionados. Una atmósfera que te motiva a dar lo mejor de ti en cada clase.</div>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIOS -->
<section id="testimonios">
  <div class="container">
    <div class="reveal" style="text-align:center">
      <p class="section-label">Alumnos Reales</p>
      <h2 class="section-title">LO QUE DICEN<br><span class="glow-text" style="color:var(--red-bright)">NUESTROS</span><br>BAILARINES</h2>
    </div>
    <div class="testi-grid">
      <div class="testi-card reveal">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Llegué sin saber absolutamente nada de baile, con miedo de hacer el ridículo. Ahora bailo salsa en los sociales y hasta me invitan a bailar primero. Vonvati cambió mi vida social por completo.</p>
        <div class="testi-author">
          <div class="testi-avatar">A</div>
          <div><div class="testi-name">Alejandro R.</div><div class="testi-role">Alumno · 8 meses</div></div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.1s">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Empecé a la edad de 32 años pensando que era demasiado tarde. Los instructores son increíblemente pacientes. En 3 semanas ya podía hacer movimientos que nunca imaginé. Totalmente recomendado.</p>
        <div class="testi-author">
          <div class="testi-avatar">M</div>
          <div><div class="testi-name">Mariana V.</div><div class="testi-role">Alumna · 5 meses</div></div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.2s">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Mi novia y yo nos inscribimos juntos. Ha sido la mejor inversión de pareja que hemos hecho. Los sociales del sábado son increíbles, conoces gente y bailas toda la noche.</p>
        <div class="testi-author">
          <div class="testi-avatar">C</div>
          <div><div class="testi-name">Carlos + Diana</div><div class="testi-role">Pareja · 4 meses</div></div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.3s">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Las clases de heels me dieron la confianza que jamás tuve. Me siento más segura, más yo. El ambiente en Vonvati no tiene competencia: todos se apoyan y celebran tus avances.</p>
        <div class="testi-author">
          <div class="testi-avatar">S</div>
          <div><div class="testi-name">Sofía L.</div><div class="testi-role">Alumna Heels · 6 meses</div></div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.4s">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Inscribí a mi hijo en Salsa Kids y es el mejor plan de la semana para él. Llega emocionado los lunes y miércoles. Ha ganado coordinación, disciplina y muchos amigos.</p>
        <div class="testi-author">
          <div class="testi-avatar">P</div>
          <div><div class="testi-name">Patricia G.</div><div class="testi-role">Mamá · Salsa Kids</div></div>
        </div>
      </div>
      <div class="testi-card reveal" style="transition-delay:.5s">
        <div class="testi-stars">★★★★★</div>
        <p class="testi-text">Llevaba años con ganas de aprender bachata. Al final me animé y fue lo mejor que pude hacer. En un mes ya bailaba y tenía una nueva red social. Vonvati es comunidad real.</p>
        <div class="testi-author">
          <div class="testi-avatar">R</div>
          <div><div class="testi-name">Roberto M.</div><div class="testi-role">Alumno Bachata · 3 meses</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CTA FINAL -->
<section id="cta-section">
  <div class="container">
    <div class="cta-inner reveal">
      <p class="section-label">Únete Hoy</p>
      <h2 class="cta-title">
        <span class="glow-text" style="color:var(--red-bright)">TU MOMENTO</span><br>
        ES AHORA
      </h2>
      <p class="cta-sub">Cupos limitados por ciclo. No esperes que se llene — da el primer paso hoy y transforma tu vida.</p>
      <div class="cta-buttons">
        <a href="https://wa.me/5213311964499?text=Hola!%20Quiero%20inscribirme%20en%20Vonvati%20World%20Academy" target="_blank" class="btn-whatsapp">
          <span class="wa-icon">💬</span> Escríbenos por WhatsApp
        </a>
        <a href="#registro" class="btn-primary">Llenar Formulario</a>
      </div>
      <p style="margin-top:1.5rem;color:var(--grey);font-size:.85rem;">📍 Belisario Domínguez 1911, Guadalajara &nbsp;|&nbsp; 📞 33 1196 4499</p>
    </div>
  </div>
</section>

<!-- FORMULARIO -->
<section id="registro">
  <div class="container">
    <div class="reveal" style="text-align:center">
      <p class="section-label">Formulario de Inscripción</p>
      <h2 class="section-title">RESERVA TU<br><span class="glow-text" style="color:var(--red-bright)">LUGAR</span></h2>
      <p style="color:var(--grey);max-width:480px;margin:.8rem auto 0;">Llena el formulario y uno de nuestros coordinadores te contactará por WhatsApp en menos de 24 horas.</p>
    </div>
    <div class="form-wrapper reveal" style="transition-delay:.1s">
      <div class="form-group">
        <label>Nombre completo</label>
        <input type="text" id="f-name" placeholder="Tu nombre">
      </div>
      <div class="form-group">
        <label>WhatsApp</label>
        <input type="tel" id="f-phone" placeholder="33 1234 5678">
      </div>
      <div class="form-group">
        <label>Nivel de baile</label>
        <select id="f-level">
          <option value="" disabled selected>Selecciona tu nivel</option>
          <option>Principiante absoluto</option>
          <option>Conozco algunos pasos</option>
          <option>Nivel intermedio</option>
          <option>Avanzado</option>
        </select>
      </div>
      <div class="form-group">
        <label>Clase de interés</label>
        <select id="f-class">
          <option value="" disabled selected>¿Qué quieres aprender?</option>
          <option>Salsa</option>
          <option>Bachata</option>
          <option>Cumbia</option>
          <option>Salsa Cubana</option>
          <option>House</option>
          <option>Heels</option>
          <option>Salsa Kids</option>
          <option>Varios / No sé aún</option>
        </select>
      </div>
      <button class="btn-primary form-submit" onclick="sendForm()">🔥 Quiero Inscribirme</button>
      <p class="form-note">🔒 Tu información es privada. Solo la usamos para contactarte.</p>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="logo">VON<span>VATI</span> WORLD ACADEMY</div>
        <p>La escuela de baile más vibrante de Guadalajara. Transforma tu cuerpo, tu confianza y tu vida social.</p>
      </div>
      <div class="footer-col">
        <h4>Clases</h4>
        <ul>
          <li>Salsa</li>
          <li>Bachata</li>
          <li>Cumbia</li>
          <li>Salsa Cubana</li>
          <li>House</li>
          <li>Heels</li>
          <li>Salsa Kids</li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Contacto</h4>
        <ul>
          <li>📍 Belisario Domínguez 1911<br>Guadalajara, Jalisco</li>
          <li style="margin-top:.5rem">📞 <a href="tel:3311964499">33 1196 4499</a></li>
          <li style="margin-top:.3rem">📸 <a href="https://instagram.com/vonvati" target="_blank">@vonvati</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2024 Vonvati World Academy. Todos los derechos reservados.</p>
      <div class="social-links">
        <a href="https://instagram.com/vonvati" target="_blank" class="social-link" title="Instagram">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><circle cx="12" cy="12" r="3"/><circle cx="17.5" cy="6.5" r=".5" fill="currentColor"/></svg>
        </a>
        <a href="https://wa.me/5213311964499" target="_blank" class="social-link" title="WhatsApp">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        </a>
      </div>
    </div>
  </div>
</footer>

<!-- FLOATING WHATSAPP -->
<a id="float-wa" href="https://wa.me/5213311964499?text=Hola!%20Quiero%20info%20sobre%20Vonvati%20World%20Academy" target="_blank">
  <span class="wa-icon">💬</span>
  <span>WhatsApp</span>
</a>

<script>
  // REVEAL ON SCROLL
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) { e.target.classList.add('visible'); }
    });
  }, { threshold: 0.1 });
  reveals.forEach(r => observer.observe(r));

  // COUNTDOWN TIMER (counts down from 4 hrs 32 min)
  let totalSecs = 4 * 3600 + 32 * 60 + 58;
  const cdH = document.getElementById('cd-h');
  const cdM = document.getElementById('cd-m');
  const cdS = document.getElementById('cd-s');
  setInterval(() => {
    if (totalSecs <= 0) return;
    totalSecs--;
    const h = Math.floor(totalSecs / 3600);
    const m = Math.floor((totalSecs % 3600) / 60);
    const s = totalSecs % 60;
    cdH.textContent = String(h).padStart(2, '0');
    cdM.textContent = String(m).padStart(2, '0');
    cdS.textContent = String(s).padStart(2, '0');
  }, 1000);

  // FORM SUBMIT → WHATSAPP
  function sendForm() {
    const name = document.getElementById('f-name').value.trim();
    const phone = document.getElementById('f-phone').value.trim();
    const level = document.getElementById('f-level').value;
    const cls = document.getElementById('f-class').value;
    if (!name || !phone) { alert('Por favor llena nombre y WhatsApp.'); return; }
    const msg = `Hola Vonvati! 🎉 Me quiero inscribir.\n\n👤 Nombre: ${name}\n📱 WhatsApp: ${phone}\n💃 Nivel: ${level || 'No especificado'}\n🎵 Clase: ${cls || 'No especificada'}`;
    window.open(`https://wa.me/5213311964499?text=${encodeURIComponent(msg)}`, '_blank');
  }

  // NAV GLOW ON SCROLL
  window.addEventListener('scroll', () => {
    const nav = document.querySelector('nav');
    if (window.scrollY > 60) {
      nav.style.borderBottomColor = 'rgba(224,0,15,.5)';
      nav.style.boxShadow = '0 2px 20px rgba(224,0,15,.12)';
    } else {
      nav.style.borderBottomColor = 'rgba(224,0,15,.3)';
      nav.style.boxShadow = 'none';
    }
  });
</script>
</body>
</html># vonvati-web
