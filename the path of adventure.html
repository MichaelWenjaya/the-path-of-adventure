<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Path of Adventure</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700;900&family=Crimson+Pro:ital,wght@0,300;0,400;0,600;1,300;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #c9a227;
    --gold-light: #e8c76a;
    --gold-dark: #8a6e1a;
    --blood: #8b1a1a;
    --blood-light: #c23333;
    --parchment: #f5ead8;
    --parchment-dark: #e8d5b0;
    --ink: #1a1208;
    --ink-light: #2e2010;
    --shadow: #0a0704;
    --mist: rgba(200,160,80,0.08);
    --emerald: #1a6b3c;
    --sapphire: #1a3a6b;
    --amethyst: #4a1a6b;
    --obsidian: #0d0d0d;
    --warrior: #c0392b;
    --mage: #8e44ad;
    --assassin: #2c3e50;
    --archer: #27ae60;
    --knight: #2980b9;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Crimson Pro', Georgia, serif;
    background: var(--obsidian);
    color: var(--parchment);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* === BACKGROUND TEXTURE === */
  body::before {
    content: '';
    position: fixed; inset: 0; z-index: 0;
    background:
      radial-gradient(ellipse at 20% 20%, rgba(201,162,39,0.06) 0%, transparent 60%),
      radial-gradient(ellipse at 80% 80%, rgba(139,26,26,0.08) 0%, transparent 60%),
      repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(201,162,39,0.01) 2px, rgba(201,162,39,0.01) 4px);
    pointer-events: none;
  }

  .screen { display: none; position: relative; z-index: 1; }
  .screen.active { display: flex; flex-direction: column; min-height: 100vh; }

  /* === SHARED STYLES === */
  .ornament { color: var(--gold); font-size: 1.5rem; letter-spacing: 0.5rem; opacity: 0.7; }

  .btn {
    font-family: 'Cinzel', serif;
    font-size: 0.75rem;
    letter-spacing: 0.15rem;
    text-transform: uppercase;
    padding: 0.75rem 2rem;
    border: 1px solid var(--gold-dark);
    background: transparent;
    color: var(--gold-light);
    cursor: pointer;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }
  .btn::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(201,162,39,0.1), transparent);
    opacity: 0; transition: opacity 0.3s;
  }
  .btn:hover { border-color: var(--gold); color: var(--gold); }
  .btn:hover::before { opacity: 1; }
  .btn:active { transform: scale(0.98); }
  .btn.primary { background: rgba(201,162,39,0.15); border-color: var(--gold); color: var(--gold); }
  .btn.danger { border-color: var(--blood-light); color: #e05555; }
  .btn.danger:hover { border-color: #e05555; }

  /* === TITLE SCREEN === */
  #screen-title {
    align-items: center;
    justify-content: center;
    padding: 3rem 2rem;
    text-align: center;
    gap: 2rem;
  }

  .title-rune {
    font-size: 4rem;
    line-height: 1;
    filter: drop-shadow(0 0 20px rgba(201,162,39,0.3));
    animation: pulse-gold 3s ease-in-out infinite;
  }
  @keyframes pulse-gold {
    0%, 100% { opacity: 0.7; }
    50% { opacity: 1; }
  }

  .game-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(2.5rem, 6vw, 4.5rem);
    font-weight: 900;
    color: var(--gold);
    letter-spacing: 0.3rem;
    text-shadow: 0 0 40px rgba(201,162,39,0.4), 0 2px 0 rgba(0,0,0,0.5);
    line-height: 1.1;
  }

  .game-subtitle {
    font-family: 'Crimson Pro', serif;
    font-style: italic;
    color: var(--parchment-dark);
    font-size: 1.2rem;
    opacity: 0.8;
    letter-spacing: 0.1rem;
  }

  .divider {
    width: 200px;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--gold-dark), transparent);
    margin: 0 auto;
  }

  .title-desc {
    max-width: 480px;
    font-size: 1.05rem;
    line-height: 1.8;
    color: rgba(245,234,216,0.75);
    font-style: italic;
  }

  .title-btns { display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center; }

  /* === CHARACTER CREATION === */
  #screen-create {
    align-items: center;
    padding: 2.5rem 1.5rem;
    gap: 1.5rem;
  }

  .screen-header {
    text-align: center;
  }
  .screen-header h2 {
    font-family: 'Cinzel', serif;
    font-size: 1.6rem;
    color: var(--gold);
    letter-spacing: 0.2rem;
  }
  .screen-header p {
    color: rgba(245,234,216,0.6);
    font-style: italic;
    font-size: 0.95rem;
    margin-top: 0.25rem;
  }

  .name-input-wrap { width: 100%; max-width: 360px; }
  .name-input-wrap label {
    display: block;
    font-family: 'Cinzel', serif;
    font-size: 0.7rem;
    letter-spacing: 0.15rem;
    color: var(--gold-dark);
    margin-bottom: 0.5rem;
    text-transform: uppercase;
  }
  .name-input {
    width: 100%;
    background: rgba(201,162,39,0.05);
    border: 1px solid var(--gold-dark);
    color: var(--parchment);
    font-family: 'Crimson Pro', serif;
    font-size: 1.2rem;
    padding: 0.65rem 1rem;
    outline: none;
    transition: border-color 0.3s;
  }
  .name-input:focus { border-color: var(--gold); }
  .name-input::placeholder { color: rgba(201,162,39,0.3); }

  .class-label {
    font-family: 'Cinzel', serif;
    font-size: 0.7rem;
    letter-spacing: 0.15rem;
    color: var(--gold-dark);
    text-transform: uppercase;
    align-self: flex-start;
    max-width: 700px;
    width: 100%;
  }

  .class-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 0.75rem;
    width: 100%;
    max-width: 700px;
  }

  .class-card {
    border: 1px solid rgba(201,162,39,0.2);
    padding: 1rem 0.75rem;
    cursor: pointer;
    text-align: center;
    transition: all 0.3s;
    position: relative;
    background: rgba(0,0,0,0.3);
  }
  .class-card:hover { border-color: rgba(201,162,39,0.5); background: rgba(201,162,39,0.05); }
  .class-card.selected { border-color: var(--gold); background: rgba(201,162,39,0.12); }
  .class-card.selected::after {
    content: '✦';
    position: absolute; top: 4px; right: 6px;
    color: var(--gold); font-size: 0.6rem;
  }

  .class-icon { font-size: 2rem; margin-bottom: 0.4rem; line-height: 1; }
  .class-name {
    font-family: 'Cinzel', serif;
    font-size: 0.7rem;
    letter-spacing: 0.1rem;
    color: var(--gold-light);
    margin-bottom: 0.3rem;
  }
  .class-desc { font-size: 0.75rem; color: rgba(245,234,216,0.5); line-height: 1.4; }
  .class-stats { display: flex; gap: 0.3rem; justify-content: center; margin-top: 0.5rem; flex-wrap: wrap; }
  .stat-badge {
    font-size: 0.6rem;
    padding: 1px 6px;
    border: 1px solid;
    border-radius: 2px;
    font-family: 'Cinzel', serif;
    letter-spacing: 0.05rem;
  }

  /* === HUD === */
  #screen-game { gap: 0; }

  .hud {
    position: sticky; top: 0; z-index: 100;
    background: rgba(8,5,2,0.95);
    border-bottom: 1px solid rgba(201,162,39,0.2);
    padding: 0.65rem 1.25rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    flex-wrap: wrap;
    backdrop-filter: blur(4px);
  }

  .hud-name {
    font-family: 'Cinzel', serif;
    font-size: 0.85rem;
    color: var(--gold);
    letter-spacing: 0.1rem;
    flex: 1;
    min-width: 120px;
  }

  .hud-stat {
    display: flex;
    align-items: center;
    gap: 0.35rem;
    font-size: 0.8rem;
    color: rgba(245,234,216,0.6);
  }
  .hud-stat span { color: var(--parchment); font-weight: 600; }

  .lives-dots { display: flex; gap: 3px; }
  .life-dot {
    width: 10px; height: 10px;
    border-radius: 50%;
    border: 1px solid var(--blood-light);
    background: var(--blood);
    transition: all 0.3s;
  }
  .life-dot.empty { background: transparent; border-color: rgba(139,26,26,0.3); }

  .progress-bar-wrap { flex: 1; min-width: 120px; max-width: 200px; }
  .progress-label { font-size: 0.65rem; color: rgba(201,162,39,0.5); font-family: 'Cinzel', serif; letter-spacing: 0.05rem; margin-bottom: 3px; }
  .progress-bar { height: 3px; background: rgba(201,162,39,0.1); border-radius: 2px; }
  .progress-fill { height: 100%; background: linear-gradient(90deg, var(--gold-dark), var(--gold)); border-radius: 2px; transition: width 0.5s; }

  /* === GAME AREA === */
  .game-area { flex: 1; display: flex; flex-direction: column; max-width: 820px; width: 100%; margin: 0 auto; padding: 2rem 1.5rem; gap: 1.5rem; }

  .stage-label {
    text-align: center;
    font-family: 'Cinzel', serif;
    font-size: 0.65rem;
    letter-spacing: 0.3rem;
    color: rgba(201,162,39,0.4);
    text-transform: uppercase;
  }

  .epilog-panel {
    border: 1px solid rgba(201,162,39,0.15);
    background: rgba(20,12,5,0.6);
    padding: 2rem;
    position: relative;
  }
  .epilog-panel::before, .epilog-panel::after {
    content: '◆';
    position: absolute;
    color: rgba(201,162,39,0.3);
    font-size: 0.6rem;
  }
  .epilog-panel::before { top: 8px; left: 10px; }
  .epilog-panel::after { bottom: 8px; right: 10px; }

  .epilog-title {
    font-family: 'Cinzel', serif;
    font-size: 1.15rem;
    color: var(--gold-light);
    margin-bottom: 1.25rem;
    letter-spacing: 0.08rem;
  }

  .epilog-text {
    font-size: 1.05rem;
    line-height: 1.9;
    color: rgba(245,234,216,0.85);
    font-style: italic;
  }

  .epilog-text em { color: var(--gold-light); font-style: normal; font-weight: 600; }

  .choices-wrap { display: flex; flex-direction: column; gap: 0.75rem; }
  .choice-label {
    font-family: 'Cinzel', serif;
    font-size: 0.65rem;
    letter-spacing: 0.25rem;
    color: rgba(201,162,39,0.4);
    text-transform: uppercase;
  }

  .choice-btn {
    background: rgba(10,7,3,0.7);
    border: 1px solid rgba(201,162,39,0.2);
    color: var(--parchment);
    padding: 1rem 1.25rem;
    cursor: pointer;
    text-align: left;
    font-family: 'Crimson Pro', serif;
    font-size: 1rem;
    line-height: 1.5;
    transition: all 0.25s;
    display: flex;
    align-items: flex-start;
    gap: 0.75rem;
  }
  .choice-btn:hover { border-color: var(--gold); background: rgba(201,162,39,0.08); }
  .choice-btn:active { transform: scale(0.995); }
  .choice-tag {
    font-family: 'Cinzel', serif;
    font-size: 0.65rem;
    color: var(--gold);
    border: 1px solid var(--gold-dark);
    padding: 2px 7px;
    white-space: nowrap;
    margin-top: 3px;
    flex-shrink: 0;
    letter-spacing: 0.05rem;
  }
  .choice-text { flex: 1; }

  /* === BATTLE SCREEN === */
  .battle-overlay {
    display: none;
    position: fixed; inset: 0; z-index: 200;
    background: rgba(0,0,0,0.95);
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 2rem;
    gap: 1.5rem;
    overflow-y: auto;
  }
  .battle-overlay.active { display: flex; }

  .battle-title {
    font-family: 'Cinzel', serif;
    font-size: 2rem;
    color: var(--blood-light);
    letter-spacing: 0.3rem;
    text-align: center;
    text-shadow: 0 0 30px rgba(194,51,51,0.5);
    animation: flicker 2s ease-in-out infinite;
  }
  @keyframes flicker {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.85; }
  }

  .combatants {
    display: flex;
    gap: 3rem;
    align-items: center;
    flex-wrap: wrap;
    justify-content: center;
    width: 100%;
    max-width: 600px;
  }

  .combatant { text-align: center; flex: 1; min-width: 140px; }
  .combatant-icon { font-size: 3rem; margin-bottom: 0.5rem; }
  .combatant-name {
    font-family: 'Cinzel', serif;
    font-size: 0.8rem;
    letter-spacing: 0.15rem;
    color: var(--gold);
    margin-bottom: 0.5rem;
  }
  .hp-bar-wrap { width: 100%; }
  .hp-label { font-size: 0.7rem; color: rgba(245,234,216,0.5); margin-bottom: 3px; text-align: center; }
  .hp-bar { height: 6px; background: rgba(255,255,255,0.1); border-radius: 3px; }
  .hp-fill {
    height: 100%;
    border-radius: 3px;
    transition: width 0.5s;
    background: linear-gradient(90deg, var(--blood), var(--blood-light));
  }
  .hp-fill.player { background: linear-gradient(90deg, #1a6b3c, #27ae60); }

  .vs-text {
    font-family: 'Cinzel', serif;
    font-size: 1.5rem;
    color: rgba(201,162,39,0.5);
  }

  .dice-area { text-align: center; }
  .dice-display {
    font-size: 4rem;
    transition: transform 0.1s;
    cursor: pointer;
    display: inline-block;
    filter: drop-shadow(0 0 10px rgba(201,162,39,0.3));
  }
  .dice-display.rolling { animation: roll 0.5s ease-out; }
  @keyframes roll {
    0% { transform: rotate(0deg) scale(0.8); }
    50% { transform: rotate(180deg) scale(1.2); }
    100% { transform: rotate(360deg) scale(1); }
  }

  .dice-result {
    font-family: 'Cinzel', serif;
    font-size: 1.2rem;
    margin-top: 0.25rem;
  }
  .dice-result.good { color: #27ae60; }
  .dice-result.bad { color: var(--blood-light); }

  .battle-log {
    width: 100%;
    max-width: 500px;
    max-height: 150px;
    overflow-y: auto;
    border: 1px solid rgba(201,162,39,0.15);
    padding: 0.75rem;
    background: rgba(0,0,0,0.5);
    font-size: 0.85rem;
    line-height: 1.8;
    color: rgba(245,234,216,0.7);
  }
  .battle-log p { margin: 0; }
  .battle-log .log-good { color: #27ae60; }
  .battle-log .log-bad { color: var(--blood-light); }
  .battle-log .log-gold { color: var(--gold); }

  .battle-actions { display: flex; gap: 0.75rem; flex-wrap: wrap; justify-content: center; }

  /* === OUTCOME PANEL === */
  .outcome-panel {
    display: none;
    border: 1px solid rgba(201,162,39,0.2);
    background: rgba(15,10,5,0.7);
    padding: 1.5rem;
    font-size: 1rem;
    line-height: 1.8;
    color: rgba(245,234,216,0.8);
    font-style: italic;
  }
  .outcome-panel.visible { display: block; }
  .outcome-panel.success { border-color: rgba(27,107,60,0.5); }
  .outcome-panel.failure { border-color: rgba(139,26,26,0.5); }

  /* === ENDING SCREEN === */
  #screen-ending {
    align-items: center;
    justify-content: center;
    padding: 3rem 1.5rem;
    gap: 1.5rem;
    text-align: center;
  }

  .ending-icon { font-size: 5rem; animation: pulse-gold 2s ease-in-out infinite; }

  .ending-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(1.8rem, 5vw, 3rem);
    font-weight: 900;
    letter-spacing: 0.2rem;
  }
  .ending-title.good { color: var(--gold); text-shadow: 0 0 40px rgba(201,162,39,0.4); }
  .ending-title.bad { color: var(--blood-light); text-shadow: 0 0 40px rgba(194,51,51,0.4); }

  .ending-text { max-width: 500px; font-size: 1.1rem; line-height: 1.9; color: rgba(245,234,216,0.75); font-style: italic; }

  .recap-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 0.75rem;
    width: 100%;
    max-width: 500px;
  }
  .recap-item {
    border: 1px solid rgba(201,162,39,0.2);
    padding: 0.75rem;
    text-align: center;
    background: rgba(0,0,0,0.3);
  }
  .recap-value { font-family: 'Cinzel', serif; font-size: 1.4rem; color: var(--gold); }
  .recap-label { font-size: 0.75rem; color: rgba(245,234,216,0.5); margin-top: 0.2rem; }

  /* === NOTIFICATIONS === */
  .notif {
    position: fixed;
    top: 1rem; left: 50%; transform: translateX(-50%);
    z-index: 999;
    background: rgba(20,12,5,0.95);
    border: 1px solid var(--gold-dark);
    padding: 0.65rem 1.5rem;
    font-family: 'Cinzel', serif;
    font-size: 0.75rem;
    letter-spacing: 0.1rem;
    color: var(--gold-light);
    opacity: 0;
    transition: opacity 0.3s;
    pointer-events: none;
    white-space: nowrap;
    max-width: 90vw;
    text-align: center;
  }
  .notif.show { opacity: 1; }

  /* === DIFFICULTY BADGE === */
  .diff-badge {
    font-family: 'Cinzel', serif;
    font-size: 0.6rem;
    letter-spacing: 0.1rem;
    padding: 2px 8px;
    border: 1px solid;
    border-radius: 2px;
  }
  .diff-badge.d1 { color: #27ae60; border-color: rgba(39,174,96,0.5); }
  .diff-badge.d2 { color: var(--gold); border-color: rgba(201,162,39,0.5); }
  .diff-badge.d3 { color: var(--blood-light); border-color: rgba(194,51,51,0.5); }

  /* Mobile tweaks */
  @media(max-width: 480px) {
    .game-area { padding: 1.25rem 1rem; }
    .hud { gap: 0.5rem; }
    .combatants { gap: 1.5rem; }
    .battle-title { font-size: 1.4rem; }
  }
</style>
</head>
<body>

<!-- NOTIFICATION -->
<div class="notif" id="notif"></div>

<!-- ===================== TITLE SCREEN ===================== -->
<div class="screen active" id="screen-title">
  <div class="title-rune">⚔</div>
  <div class="game-title">THE PATH<br>OF ADVENTURE</div>
  <div class="game-subtitle">"Hanya yang berani berjalan, berhak menuliskan nasibnya sendiri."</div>
  <div class="divider"></div>
  <p class="title-desc">
    Sebuah perjalanan narasi interaktif. Setiap pilihan membentuk takdir.
    Sepuluh epilog menanti — apakah kau akan mencapai kemuliaan, atau terjatuh dalam kegelapan?
  </p>
  <div class="title-btns">
    <button class="btn primary" onclick="showCreate()">✦ Mulai Petualangan</button>
    <button class="btn" onclick="showCreate(true)" id="btn-ng-plus" style="display:none">⬆ New Game+</button>
  </div>
  <div class="ornament" style="margin-top:1rem;">· · ◆ · ·</div>
</div>

<!-- ===================== CHARACTER CREATION ===================== -->
<div class="screen" id="screen-create">
  <div class="screen-header">
    <div class="ornament" style="font-size:0.9rem; margin-bottom:0.5rem;">◆ — KARAKTER — ◆</div>
    <h2>Tentukan Identitasmu</h2>
    <p>Nama dan kelas akan menentukan nasibmu di dunia ini</p>
  </div>

  <div class="name-input-wrap">
    <label>Nama Petualang</label>
    <input class="name-input" id="player-name" type="text" placeholder="Masukkan namamu..." maxlength="24">
  </div>

  <div class="class-label">Pilih Kelas</div>

  <div class="class-grid" id="class-grid">
    <div class="class-card" onclick="selectClass(this,'warrior')" data-class="warrior">
      <div class="class-icon">⚔️</div>
      <div class="class-name">Warrior</div>
      <div class="class-desc">Kekuatan fisik yang menghancurkan</div>
      <div class="class-stats">
        <span class="stat-badge" style="color:#c0392b;border-color:rgba(192,57,43,0.4)">ATK ●●●</span>
        <span class="stat-badge" style="color:#2980b9;border-color:rgba(41,128,185,0.4)">DEF ●●○</span>
      </div>
    </div>
    <div class="class-card" onclick="selectClass(this,'mage')" data-class="mage">
      <div class="class-icon">🔮</div>
      <div class="class-name">Mage</div>
      <div class="class-desc">Mantra kuno untuk menghancurkan</div>
      <div class="class-stats">
        <span class="stat-badge" style="color:#8e44ad;border-color:rgba(142,68,173,0.4)">ATK ●●●</span>
        <span class="stat-badge" style="color:#2980b9;border-color:rgba(41,128,185,0.4)">DEF ●○○</span>
      </div>
    </div>
    <div class="class-card" onclick="selectClass(this,'assassin')" data-class="assassin">
      <div class="class-icon">🗡️</div>
      <div class="class-name">Assassin</div>
      <div class="class-desc">Bayangan yang mematikan</div>
      <div class="class-stats">
        <span class="stat-badge" style="color:#c0392b;border-color:rgba(192,57,43,0.4)">ATK ●●○</span>
        <span class="stat-badge" style="color:#27ae60;border-color:rgba(39,174,96,0.4)">LCK ●●●</span>
      </div>
    </div>
    <div class="class-card" onclick="selectClass(this,'archer')" data-class="archer">
      <div class="class-icon">🏹</div>
      <div class="class-name">Archer</div>
      <div class="class-desc">Presisi dari kejauhan</div>
      <div class="class-stats">
        <span class="stat-badge" style="color:#27ae60;border-color:rgba(39,174,96,0.4)">LCK ●●●</span>
        <span class="stat-badge" style="color:#c0392b;border-color:rgba(192,57,43,0.4)">ATK ●●○</span>
      </div>
    </div>
    <div class="class-card" onclick="selectClass(this,'knight')" data-class="knight">
      <div class="class-icon">🛡️</div>
      <div class="class-name">Knight</div>
      <div class="class-desc">Benteng tak tergoyahkan</div>
      <div class="class-stats">
        <span class="stat-badge" style="color:#2980b9;border-color:rgba(41,128,185,0.4)">DEF ●●●</span>
        <span class="stat-badge" style="color:#c0392b;border-color:rgba(192,57,43,0.4)">ATK ●○○</span>
      </div>
    </div>
  </div>

  <div style="display:flex;gap:0.75rem;flex-wrap:wrap;justify-content:center;margin-top:0.5rem;">
    <button class="btn" onclick="showTitle()">← Kembali</button>
    <button class="btn primary" onclick="startGame()">Mulai Perjalanan ✦</button>
  </div>
</div>

<!-- ===================== GAME SCREEN ===================== -->
<div class="screen" id="screen-game">
  <!-- HUD -->
  <div class="hud">
    <div class="hud-name" id="hud-name">Hero</div>
    <div class="hud-stat">
      <span style="font-size:0.85rem;">❤</span>
      <div class="lives-dots" id="lives-dots"></div>
    </div>
    <div class="hud-stat">📖 Epilog <span id="hud-stage">1</span>/10</div>
    <div class="hud-stat">⚔ Lv.<span id="hud-diff">1</span></div>
    <div class="progress-bar-wrap">
      <div class="progress-label">PROGRES</div>
      <div class="progress-bar"><div class="progress-fill" id="progress-fill" style="width:10%"></div></div>
    </div>
  </div>

  <!-- Main Game Content -->
  <div class="game-area">
    <div class="stage-label" id="stage-label">EPILOG 1 — BABAK 1</div>

    <div class="epilog-panel">
      <div class="epilog-title" id="epilog-title">Loading...</div>
      <div class="epilog-text" id="epilog-text">...</div>
    </div>

    <!-- Outcome Panel -->
    <div class="outcome-panel" id="outcome-panel"></div>

    <!-- Choices / Continue button -->
    <div id="choices-area">
      <div class="choice-label">— Pilihanmu —</div>
      <div class="choices-wrap" id="choices-wrap"></div>
    </div>
  </div>
</div>

<!-- ===================== BATTLE OVERLAY ===================== -->
<div class="battle-overlay" id="battle-overlay">
  <div class="battle-title">⚔ PERTEMPURAN ⚔</div>

  <div class="combatants">
    <div class="combatant">
      <div class="combatant-icon" id="player-battle-icon">⚔️</div>
      <div class="combatant-name" id="player-battle-name">Hero</div>
      <div class="hp-bar-wrap">
        <div class="hp-label" id="player-hp-label">HP: 100</div>
        <div class="hp-bar"><div class="hp-fill player" id="player-hp-bar" style="width:100%"></div></div>
      </div>
    </div>
    <div class="vs-text">VS</div>
    <div class="combatant">
      <div class="combatant-icon" id="enemy-icon">👹</div>
      <div class="combatant-name" id="enemy-name">Enemy</div>
      <div class="hp-bar-wrap">
        <div class="hp-label" id="enemy-hp-label">HP: 100</div>
        <div class="hp-bar"><div class="hp-fill" id="enemy-hp-bar" style="width:100%"></div></div>
      </div>
    </div>
  </div>

  <div class="dice-area">
    <div class="dice-display" id="dice-display" title="Klik untuk lempar dadu" onclick="rollDice()">🎲</div>
    <div class="dice-result" id="dice-result">Klik dadu untuk memulai!</div>
  </div>

  <div class="battle-log" id="battle-log">
    <p class="log-gold">Pertempuran dimulai! Lempar dadu D20 terlebih dahulu.</p>
  </div>

  <div class="battle-actions" id="battle-actions">
    <button class="btn primary" id="btn-attack" onclick="doAttack()" disabled>⚔ Serang</button>
    <button class="btn" id="btn-skill" onclick="doSkill()" disabled>✦ Skill Kelas</button>
    <button class="btn danger" id="btn-flee" onclick="doFlee()">↩ Lari</button>
  </div>
</div>

<!-- ===================== ENDING SCREEN ===================== -->
<div class="screen" id="screen-ending">
  <div class="ending-icon" id="ending-icon">🏆</div>
  <div class="ending-title" id="ending-title">THE END</div>
  <div class="divider" style="width:160px;"></div>
  <div class="ending-text" id="ending-text">...</div>
  <div class="recap-grid" id="recap-grid"></div>
  <div class="title-btns">
    <button class="btn primary" onclick="playAgain()">⟳ Main Lagi</button>
    <button class="btn" onclick="showTitle()">⌂ Menu Utama</button>
  </div>
</div>

<script>
// ===================== DATA =====================
const EPILOGS = [
  {
    id:0,
    title:"Penjaga Gerbang Cakrawala",
    text:"Kau berdiri di depan gerbang raksasa yang terbuat dari batu obsidian hitam. Di depannya, seorang Golem kuno setinggi lima meter terbangun dari tidurnya, debu berjatuhan dari bahunya saat ia menggenggam kapak raksasa. <em>\"Hanya mereka yang memiliki tujuan atau kekuatan yang boleh lewat,\"</em> suaranya berdentum seperti gempa bumi.",
    enemy:{name:"Golem Obsidian",icon:"🗿",hp:90,atk:18,def:14},
    choices:[
      {tag:"BERTARUNG",text:"Kau menghunuskan senjata, memilih untuk membuktikan bahwa kekuatanmu adalah kunci yang sah untuk membuka gerbang ini.",battle:true,outcome_win:"Golem tumbang. Gerbang terbuka, dan rune-rune kuno pada batu obsidian bersinar seolah memberi restu.",outcome_lose:"Kapak golem menghantam. Badanmu terlempar jauh, nyawamu berkurang satu.",bad:false},
      {tag:"HINDARI",text:"Kau berpura-pura mundur, lalu mencari celah di tebing curam di sisi gerbang, berharap ada jalan setapak yang terlupakan oleh waktu.",battle:false,outcome_win:"Kau menemukan jalan setapak sempit di balik semak-semak. Berhasil lewat tanpa pertumpahan darah!",outcome_lose:null,bad:false},
      {tag:"NEGOSIASI",text:"Kau menyimpan senjata dan menawarkan artefak kuno yang kau temukan sebelumnya sebagai tanda penghormatan bagi sang penjaga.",battle:false,outcome_win:"Mata golem bersinar biru. <em>\"Pewaris yang bijak...\"</em> Ia berlutut dan membuka gerbang dengan khidmat. Kau mendapat <em>Restu Golem</em>.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:1,
    title:"Pengemis di Persimpangan Takdir",
    text:"Di tengah hutan yang mulai gelap, seorang kakek tua dengan pakaian compang-camping duduk bersandar di pohon tua. Tangannya yang gemetar menyodorkan sebuah mangkuk kosong. <em>\"Nak, sudah tiga hari perut ini tidak melihat sebutir nasi pun,\"</em> rintihnya dengan suara serak yang memicu rasa iba sekaligus curiga.",
    enemy:null,
    choices:[
      {tag:"YA",text:"Kau memberikan jatah makanan terakhirmu.",battle:false,outcome_win:"Saat ia makan, luka-luka di tubuhmu tiba-tiba sembuh secara ajaib. Ia adalah pertapa suci yang menyamar!",outcome_lose:null,bad:false},
      {tag:"TIDAK",text:"Kau berjalan melewatinya karena persediaan sangat terbatas.",battle:false,outcome_win:"Suara tawanya yang dingin menggema. Jalan di depanmu tiba-tiba berputar — sebuah kutukan ringan menghantui langkahmu.",outcome_lose:null,bad:true},
      {tag:"TANYA",text:"Kau menawarkan setengah roti asalkan ia menunjukkan arah menuju desa terdekat yang tidak ada di peta.",battle:false,outcome_win:"Ia tersenyum bijak dan memberikan petunjuk berharga. Kau mendapat <em>Peta Kuno</em>.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:2,
    title:"Sidang di Balairung Kerajaan",
    text:"Raja duduk di singgasananya dengan wajah kaku. Para pengawal mengepung kamu dengan tombak terhunus. <em>\"Laporan intelijen mengatakan Anda terlihat di perbatasan musuh malam tadi. Apa alasanmu sebelum algojo melaksanakan tugasnya?\"</em>",
    enemy:{name:"Pengawal Raja",icon:"🛡️",hp:70,atk:15,def:12},
    choices:[
      {tag:"JUJUR",text:"Kau menjelaskan bahwa kau di sana untuk menyelidiki mata-mata musuh, mempertaruhkan reputasimu pada kejujuran.",battle:false,outcome_win:"Raja mengangguk pelan. Kepercayaannya pulih. Kau dibebaskan dan bahkan mendapat gelar <em>Mata-mata Kerajaan</em>.",outcome_lose:null,bad:false},
      {tag:"LARI",text:"Melihat celah di jendela balkon, kau melempar bom asap ke lantai dan melompat ke arah sungai di bawah istana.",battle:true,outcome_win:"Setelah pertarungan sengit melawan pengawal, kau berhasil kabur! Namun kau kini berstatus buron.",outcome_lose:"Pengawal berhasil menangkapmu. Satu nyawa melayang.",bad:false},
      {tag:"MENYERAH",text:"Kau menjatuhkan senjata dan membiarkan diri diborgol, berencana mencari informasi dari tahanan politik.",battle:false,outcome_win:"Di dalam sel, kau bertemu informan berharga yang membocorkan rencana musuh besar.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:3,
    title:"Ritual Desa Terlarang",
    text:"Kau tiba di sebuah desa terpencil tepat saat bulan purnama merah naik. Penduduk desa mengenakan topeng kayu hewan dan berdiri melingkari api unggun raksasa, merapal mantra dalam bahasa asing. Di tengah lingkaran, seorang pengelana malang sedang diikat.",
    enemy:{name:"Pemimpin Kultus",icon:"🎭",hp:75,atk:16,def:10},
    choices:[
      {tag:"HENTIKAN",text:"Kau melompat ke tengah lingkaran untuk memutus ritual, meski seluruh desa kini akan memburu kamu.",battle:true,outcome_win:"Sang pemimpin kultus dikalahkan. Pengelana itu bebas, dan memberikan <em>Amulet Perlindungan</em> sebagai tanda terima kasih.",outcome_lose:"Desa itu terlalu kuat. Kau terluka parah dan kehilangan nyawa.",bad:false},
      {tag:"IKUTI",text:"Kau mengambil topeng yang tergeletak dan ikut bergumam, mencoba memahami kekuatan gelap yang mereka sembah.",battle:false,outcome_win:"Dengan menyamar, kau mempelajari mantra kuno yang tersembunyi. Ini mungkin berguna di masa depan.",outcome_lose:null,bad:false},
      {tag:"AMATI",text:"Kau tetap berada di bayang-bayang, menunggu hingga entitas yang mereka panggil muncul sebelum memutuskan.",battle:false,outcome_win:"Entitas itu lemah dan pergi ketika ritual gagal. Kau mendapat waktu untuk menyelinap masuk dan membebaskan sang pengelana.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:4,
    title:"Diplomat yang Terpojok",
    text:"Seorang utusan dari negeri seberang menawarkan sebuah perjanjian rahasia di sebuah kedai gelap. <em>\"Bantu kami menjatuhkan rajamu, dan kau akan menjadi penguasa wilayah ini,\"</em> bisiknya sambil menyodorkan gulungan kertas berisi daftar nama pengkhianat.",
    enemy:{name:"Utusan Pengkhianat",icon:"🗂️",hp:60,atk:12,def:8},
    choices:[
      {tag:"TERIMA",text:"Kau menandatangani gulungan itu, memilih jalan kekuasaan meski harus mengkhianati tanah air.",battle:false,outcome_win:"Kekuasaan baru mengalir kepadamu — namun bayangan pengkhianatan selalu mengikuti setiap langkah.",outcome_lose:null,bad:true},
      {tag:"TOLAK",text:"Kau merobek kertas itu dan mengancam akan melaporkannya ke komandan penjaga kota.",battle:true,outcome_win:"Sang utusan mencoba melarikan diri namun berhasil kau tangkap. Kau menjadi pahlawan!",outcome_lose:"Ia melaporkanmu sebagai pengkhianat terlebih dahulu. Kepercayaan hilang.",bad:false},
      {tag:"LAPORKAN",text:"Kau berpura-pura setuju, namun segera membawa dokumen tersebut ke pihak berwenang sebagai bukti sabotase.",battle:false,outcome_win:"Taktik ganda berhasil! Kau mendapat penghargaan kerajaan atas kesetiaan dan kecerdikanmu.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:5,
    title:"Jembatan Gantung yang Rapuh",
    text:"Angin kencang bertiup di lembah sempit. Di depanmu, satu-satunya jalan menyeberang adalah jembatan tali tua yang papannya sudah mulai membusuk. Di bawah sana, sungai deras dengan batu-batu tajam menanti siapa pun yang terjatuh.",
    enemy:null,
    choices:[
      {tag:"LARI",text:"Kau memutuskan untuk berlari secepat mungkin, berharap momentum akan membawamu ke seberang sebelum tali putus.",battle:false,outcome_win:"Detak jantung berpacu kencang! Tepat saat kakimu menjejak tanah seberang, jembatan itu ambruk dengan gemuruh keras.",outcome_lose:null,bad:false},
      {tag:"PERBAIKI",text:"Kau menggunakan tali cadangan untuk memperkuat tumpuan sebelum melangkah, meski memakan banyak waktu.",battle:false,outcome_win:"Jembatan yang diperkuat berhasil membawamu menyeberang dengan selamat. Kau bahkan memberi tanda untuk pengelana berikutnya.",outcome_lose:null,bad:false},
      {tag:"CARI JALAN LAIN",text:"Kau memilih turun ke lembah, memilih jalur yang lebih melelahkan namun jauh lebih aman.",battle:false,outcome_win:"Perjalanan memakan waktu lebih lama, tetapi di bawah lembah kau menemukan gua tersembunyi berisi harta peninggalan.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:6,
    title:"Naga yang Terlelap",
    text:"Ruangan di dalam gua ini sangat panas. Di tengah-tengahnya, seekor naga merah raksasa melingkari tumpukan emas dan permata. Setiap hembusan nafasnya mengeluarkan percikan api. Di dekat cakarnya, terlihat sebuah pedang legendaris yang kau cari selama ini.",
    enemy:{name:"Naga Merah Kuno",icon:"🐉",hp:120,atk:25,def:18},
    choices:[
      {tag:"MENCURI",text:"Kau melepas sepatu dan perlengkapan berat, mencoba merayap di antara tumpukan koin tanpa suara.",battle:false,outcome_win:"Setiap langkah menahan napas... Kau berhasil mengambil pedang legendaris tanpa membangunkan sang naga!",outcome_lose:null,bad:false},
      {tag:"SERANG",text:"Kau menyiapkan sihir atau panah terkuatmu untuk melakukan serangan kejutan ke titik lemah di lehernya.",battle:true,outcome_win:"Pertarungan epik! Naga itu akhirnya tunduk. Kau tidak hanya mendapat pedang, tapi juga tumpukan emasnya.",outcome_lose:"Api naga menghanguskan separuh kekuatanmu. Nyawa berkurang.",bad:false},
      {tag:"BICARA",text:"Kau berdiri di tempat yang terlihat dan memanggil namanya dengan sopan, mencoba bernegosiasi.",battle:false,outcome_win:"Naga itu terbangun dengan tatapan penasaran. Ternyata ia bisa bicara! <em>\"Sungguh lama tidak ada yang memanggilku dengan hormat...\"</em> Ia memberikan pedang itu dengan sukarela.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:7,
    title:"Laboratorium Alkemis Gila",
    text:"Bau belerang menyengat hidungmu. Di dalam ruangan penuh tabung kaca ini, seorang pria dengan rambut acak-acakkan tertawa sendiri. <em>\"Sedikit lagi... esensi kehidupan akan tercipta!\"</em> teriaknya tanpa menyadari kehadiranmu di pintu.",
    enemy:{name:"Alkemis Gila",icon:"🧪",hp:65,atk:13,def:7},
    choices:[
      {tag:"SITA RAMUAN",text:"Kau bergegas mengambil botol berwarna ungu yang bersinar terang sebelum alkemis itu meminumnya.",battle:false,outcome_win:"Ramuan itu ternyata adalah Eliksir Kehidupan! Kau mendapatkan tambahan nyawa permanen.",outcome_lose:null,bad:false},
      {tag:"HANCURKAN",text:"Kau melempar obor ke arah tumpukan bahan kimia untuk menghentikan eksperimen berbahaya ini selamanya.",battle:false,outcome_win:"Ledakan besar! Alkemis itu pingsan, lab terbakar. Kau berhasil keluar sebelum gedung itu runtuh.",outcome_lose:null,bad:false},
      {tag:"BANTU",text:"Kau menawarkan pengetahuan herbal untuk menyempurnakan ramuannya, berharap mendapat bagian.",battle:false,outcome_win:"Ramuan berhasil! Alkemis yang puas memberikanmu <em>Potion Kesembuhan</em> sebagai tanda terima kasih.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:8,
    title:"Cermin Pembalik Waktu",
    text:"Di ujung lorong gelap, kau menemukan sebuah cermin besar dengan bingkai emas murni. Saat menatapnya, pantulan di dalam cermin menunjukkan dirimu sepuluh tahun yang lalu, memegang sebuah surat yang dulu pernah kau hilangkan.",
    enemy:null,
    choices:[
      {tag:"MASUK KE CERMIN",text:"Kau mencoba menembus permukaan kaca untuk kembali ke masa lalu dan memperbaiki kesalahan terbesar.",battle:false,outcome_win:"Dimensi waktu bergolak! Kau mendapat kilasan visi yang memberikan jawaban atas misteri besar dalam perjalananmu.",outcome_lose:null,bad:false},
      {tag:"HANCURKAN",text:"Merasa ini adalah ilusi iblis, kau menghantam cermin itu hingga berkeping-keping.",battle:false,outcome_win:"Cermin hancur. Dari dalam pecahan, sebuah kunci emas jatuh ke tanah — artefak yang kau butuhkan!",outcome_lose:null,bad:false},
      {tag:"AMATI",text:"Kau hanya berdiri diam, membaca isi surat di tangan pantulanmu untuk mendapatkan petunjuk.",battle:false,outcome_win:"Surat itu berisi peringatan tentang bahaya yang menanti di epilog terakhir. Kau mendapat <em>Pengetahuan Tersembunyi</em>.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:9,
    title:"Tawaran Sang Iblis Persimpangan",
    text:"Saat beristirahat di bawah pohon saat senja, seorang pria berpakaian rapi muncul entah dari mana. Ia menawarkan sebuah kotak hitam kecil. <em>\"Di dalamnya ada kunci menuju keinginan terdalammu. Harganya? Hanya bantuan kecil di masa depan.\"</em>",
    enemy:{name:"Iblis Persimpangan",icon:"😈",hp:80,atk:20,def:15},
    choices:[
      {tag:"TERIMA",text:"Kau mengambil kotak itu, merasakan kekuatan besar mengalir namun jiwamu terasa sedikit memberat.",battle:false,outcome_win:"Kotak itu berisi kekuatan yang luar biasa. Namun di malam hari, kau merasakan bayangan gelap mengikutimu.",outcome_lose:null,bad:true},
      {tag:"TOLAK",text:"Kau mengusirnya, lebih memilih meraih takdir dengan usaha sendiri.",battle:false,outcome_win:"Ia menghilang dengan senyum misterius. <em>\"Manusia yang teguh... kita akan bertemu lagi.\"</em>",outcome_lose:null,bad:false},
      {tag:"SERANG",text:"Kau merasa pria ini adalah ancaman bagi dunia dan mencoba menyerangnya sebelum ia menghilang.",battle:true,outcome_win:"Iblis itu ternyata bisa dikalahkan! Kotak hitam miliknya jatuh dan terbuka — berisi <em>Kristal Cahaya</em>.",outcome_lose:"Iblis itu jauh lebih kuat dari perkiraan. Kau terhempas dengan kehilangan satu nyawa.",bad:false}
    ]
  },
  {
    id:10,
    title:"Nyanyian Siren di Tepi Pantai",
    text:"Kau berjalan di pesisir pantai berkabut saat mendengar suara nyanyian indah. Di atas batu karang, sesosok makhluk menatapmu dengan mata biru menghanyutkan. Kesadaranmu mulai memudar.",
    enemy:{name:"Siren Laut",icon:"🧜",hp:65,atk:14,def:9},
    choices:[
      {tag:"IKUTI",text:"Kau berjalan menuju laut, membiarkan ombak membasahi kaki.",battle:false,outcome_win:"Di bawah permukaan laut, kau mendapati dirimu di istana bawah laut yang megah. Siren itu ternyata memanggilmu karena takdirmu terhubung dengan samudra.",outcome_lose:null,bad:false},
      {tag:"LAWAN",text:"Kau menutup telinga dan segera berlari menjauh.",battle:false,outcome_win:"Suara nyanyian memudar. Kau berhasil meloloskan diri dari pesona magis sang siren!",outcome_lose:null,bad:false},
      {tag:"MENYANYI BALIK",text:"Kau mencoba membalas nyanyiannya, menantang dominasi magis makhluk tersebut.",battle:true,outcome_win:"Duel magis! Suaramu ternyata memiliki kekuatan tersembunyi yang mematahkan mantra siren.",outcome_lose:"Siren berhasil memaksamu masuk ke lautan. Kau nyaris tenggelam dan kehilangan nyawa.",bad:false}
    ]
  },
  {
    id:11,
    title:"Makam Pahlawan yang Terlupakan",
    text:"Di makam batu tua, terletak sebuah perisai perak yang masih berkilau. Hawa dingin suci terpancar dari tempat ini, seolah roh pemiliknya masih berjaga.",
    enemy:null,
    choices:[
      {tag:"BERDOA",text:"Kau berlutut memohon restu untuk perjalanan yang berat ini.",battle:false,outcome_win:"Roh sang pahlawan merestuimu. Kau merasakan kekuatan baru mengalir, dan beberapa lukamu sembuh secara ajaib.",outcome_lose:null,bad:false},
      {tag:"AMBIL PERISAI",text:"Kau memutuskan barang ini lebih berguna di tangan orang hidup.",battle:false,outcome_win:"Perisai perak itu ternyata sakti — setiap pukulan musuh berkurang 20% selama pertempuran berikutnya.",outcome_lose:null,bad:false},
      {tag:"BERSIHKAN",text:"Kau merawat martabat sang pahlawan dengan membersihkan makamnya.",battle:false,outcome_win:"Tindakan muliamu memanggil roh sang pahlawan. Ia memberikan petunjuk rahasia tentang musuh terbesarmu.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:12,
    title:"Kota yang Terkena Wabah",
    text:"Jalanan sunyi, hanya terdengar suara batuk. Seorang tabib dengan topeng burung gagak berdiri di tengah jalan, menyemprotkan cairan berbau tajam.",
    enemy:{name:"Makhluk Wabah",icon:"🦠",hp:70,atk:12,def:6},
    choices:[
      {tag:"MASUK",text:"Kau masuk mencari informasi penting meski berisiko tertular.",battle:false,outcome_win:"Di dalam kota kau menemukan dokumen rahasia tentang asal-usul wabah — ternyata ini adalah rekayasa musuh!",outcome_lose:null,bad:false},
      {tag:"BANTU TABIB",text:"Kau menawarkan persediaan herbal untuk meramu obat.",battle:false,outcome_win:"Bersama sang tabib, ramuan penyembuh berhasil dibuat. Seluruh kota bersyukur dan memberikanmu perlengkapan terbaik mereka.",outcome_lose:null,bad:false},
      {tag:"PUTAR BALIK",text:"Kau memilih mencari jalan memutar yang lebih aman.",battle:false,outcome_win:"Kau menemukan jalan tersembunyi yang ternyata memotong waktu perjalanan secara signifikan.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:13,
    title:"Pertemuan dengan Pencuri Bayangan",
    text:"Sebuah pisau dingin menyentuh leher kamu. <em>\"Jangan bergerak,\"</em> bisik sebuah suara. <em>\"Aku hanya butuh peta itu. Berikan padaku, atau darahmu membasahi api unggun ini.\"</em>",
    enemy:{name:"Pencuri Bayangan",icon:"🗡️",hp:60,atk:18,def:12},
    choices:[
      {tag:"BERIKAN PETA",text:"Kau menyerah demi keselamatan nyawa.",battle:false,outcome_win:"Ia mengambil peta dan menghilang. Namun... kau sudah menghafal setiap jalurnya. Peta di kepalamu lebih berharga.",outcome_lose:null,bad:false},
      {tag:"LAWAN",text:"Kau melakukan gerakan memutar cepat untuk menjatuhkan lawan.",battle:true,outcome_win:"Pertarungan cepat dan mematikan — kau menang! Pencuri itu ternyata menyimpan informasi penting di sakunya.",outcome_lose:"Pisaunya lebih cepat dari refleksmu. Satu nyawa hilang.",bad:false},
      {tag:"TAWARKAN KERJASAMA",text:"Kau mengajaknya bergabung karena peta itu sulit dibaca sendiri.",battle:false,outcome_win:"Pencuri itu tertawa dan setuju! Ia ternyata tahu tempat-tempat rahasia yang tidak ada di peta manapun.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:14,
    title:"Pohon Kehidupan yang Sekarat",
    text:"Pohon raksasa suci mulai menguning. Di akarnya terdapat retakan gelap mengeluarkan cairan hitam pekat yang meracuni hutan.",
    enemy:{name:"Roh Kegelapan",icon:"🌑",hp:85,atk:17,def:11},
    choices:[
      {tag:"SIHIR SUCI",text:"Kau menguras energi magis untuk memurnikan retakan tersebut.",battle:true,outcome_win:"Cahaya putih memancar dari tanganmu! Roh kegelapan terusir dan pohon kehidupan kembali bersinar hijau.",outcome_lose:"Energi kegelapan terlalu kuat. Kau terluka berat dan kehilangan satu nyawa.",bad:false},
      {tag:"CARI SUMBER",text:"Kau masuk ke dalam retakan gelap di akar pohon mencari penyebabnya.",battle:false,outcome_win:"Di dalam akar, kau menemukan benih kutukan yang ditanam oleh musuh. Kau mencabutnya dan pohon mulai sembuh.",outcome_lose:null,bad:false},
      {tag:"BIARKAN",text:"Kau merasa ini adalah siklus alam yang tidak boleh diganggu.",battle:false,outcome_win:"Seorang penjaga hutan muncul, marah karena kau tidak bertindak. Namun ia kemudian menjelaskan bahwa ini memang ujian — kau lulus!",outcome_lose:null,bad:false}
    ]
  },
  {
    id:15,
    title:"Kereta Kencana Tanpa Kusir",
    text:"Angin kencang bertiup di lembah sempit. Kereta mewah meluncur kencang menuju jurang tanpa kendali. Dari dalam, terdengar suara teriakan minta tolong seorang wanita.",
    enemy:null,
    choices:[
      {tag:"KEJAR",text:"Kau memacu kuda sekuat tenaga untuk menaiki kereta dan menarik remnya.",battle:false,outcome_win:"Detik-detik menegangkan! Kau berhasil menghentikan kereta tepat di tepi jurang. Penumpangnya adalah Putri Kerajaan yang akan memberimu hadiah besar.",outcome_lose:null,bad:false},
      {tag:"SIHIR PENGHAMBAT",text:"Kau mengubah tanah di depan menjadi lumpur untuk memperlambat laju kereta.",battle:false,outcome_win:"Kereta melambat dan berhenti. Sihirmu bekerja sempurna! Sang putri kagum dengan kemampuanmu.",outcome_lose:null,bad:false},
      {tag:"ABAIKAN",text:"Kau merasa itu adalah jebakan ilusi para bandit.",battle:false,outcome_win:"Ternyata memang jebakan! Kau melihat para bandit kecewa saat jebakannya tidak berhasil. Insting tajam telah menyelamatkanmu.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:16,
    title:"Penjual Senjata di Padang Pasir",
    text:"Pria dengan unta menawarkan pedang api berkilau. <em>\"Harganya bukan emas, tapi sebagian dari ingatanmu,\"</em> katanya dengan tatapan misterius.",
    enemy:{name:"Penjual Bayangan",icon:"🏕️",hp:55,atk:14,def:8},
    choices:[
      {tag:"BELI",text:"Kau setuju, meski tahu akan melupakan wajah orang tercinta.",battle:false,outcome_win:"Pedang api di tanganmu kini terbakar dengan kekuatan luar biasa. Namun kadang kau merasa ada yang hilang dari hatimu...",outcome_lose:null,bad:true},
      {tag:"TOLAK",text:"Kau memilih bertarung dengan besi biasa yang jujur.",battle:false,outcome_win:"<em>\"Pilihan bijak,\"</em> katanya sambil menghilang. Sebuah batu rune jatuh dari jubahnya — hadiah bagi mereka yang teguh.",outcome_lose:null,bad:false},
      {tag:"RAMPOK",text:"Kau mencoba mengambil paksa pedang itu.",battle:true,outcome_win:"Pertarungan seru di padang pasir — kau menang! Pedang api kini milikmu, tanpa harga apa pun.",outcome_lose:"Penjual itu ternyata adalah pejuang ulung. Kau terluka dan kehilangan nyawa.",bad:false}
    ]
  },
  {
    id:17,
    title:"Perpustakaan Terlarang",
    text:"Buku besar berwarna merah mendarat tepat di depanmu, menampilkan mantra untuk mengendalikan pikiran orang lain.",
    enemy:null,
    choices:[
      {tag:"PELAJARI",text:"Kau membaca mantra itu dengan rakus untuk mendominasi musuh.",battle:false,outcome_win:"Mantra itu memberikan kekuatan mental yang luar biasa, namun kau merasakan pikiran-pikiran gelap mulai berbisik.",outcome_lose:null,bad:true},
      {tag:"TUTUP BUKU",text:"Kau menyadari pengetahuan ini hanya akan menghancurkan jiwamu.",battle:false,outcome_win:"Buku itu menghilang. Dari tempatnya berdiri muncul sebuah kristal cahaya — hadiah bagi jiwa yang murni.",outcome_lose:null,bad:false},
      {tag:"ROBEK",text:"Kau merobek halaman tersebut agar tidak disalahgunakan orang lain.",battle:false,outcome_win:"Perpustakaan berguncang! Sebuah portal terbuka menuju kamar harta yang tersembunyi di sudut dinding.",outcome_lose:null,bad:false}
    ]
  },
  {
    id:18,
    title:"Duel di Jembatan Sempit",
    text:"Seorang ksatria berbaju zirah menghalangi jalan. <em>\"Tidak ada yang boleh lewat sebelum mengalahkanku dalam duel terhormat,\"</em> tantangnya.",
    enemy:{name:"Ksatria Penjaga",icon:"⚔️",hp:80,atk:16,def:15},
    choices:[
      {tag:"DUEL FISIK",text:"Kau menghunus pedang bersiap untuk pertarungan jujur.",battle:true,outcome_win:"Duel berlangsung lama dan menegangkan. Pada akhirnya kau menang dengan hormat. Ksatria itu memberikan <em>Jubah Keberanian</em>.",outcome_lose:"Ksatria itu ternyata jauh lebih terlatih. Kau kalah dan kehilangan nyawa.",bad:false},
      {tag:"GUNAKAN TRIK",text:"Kau melemparkan pasir ke matanya untuk kemenangan cepat.",battle:false,outcome_win:"Ia terkejut dan tersungkur. Kau lewat dengan cepat — namun ada rasa tidak nyaman di dadamu karena tidak bertempur dengan jujur.",outcome_lose:null,bad:false},
      {tag:"BUJUK",text:"Kau meyakinkannya ada ancaman lebih besar yang butuh bantuan kalian berdua.",battle:false,outcome_win:"Ksatria itu tertegun, lalu mengangguk. <em>\"Baik. Aku akan ikut bersamamu.\"</em> Kau mendapat sekutu yang kuat!",outcome_lose:null,bad:false}
    ]
  },
  {
    id:19,
    title:"Desa Boneka yang Hidup",
    text:"Semua penduduknya adalah boneka kayu. Saat kamu masuk, semua kepala boneka berputar serentak menatapmu dengan mata kancing yang mati.",
    enemy:{name:"Boneka Raksasa",icon:"🪆",hp:90,atk:19,def:13},
    choices:[
      {tag:"SAPA",text:"Kau mencoba berbicara dengan sopan kepada pemimpin boneka.",battle:false,outcome_win:"Boneka-boneka itu terlihat lega. Pemimpinnya berkata: <em>\"Akhirnya... seseorang yang tidak takut.\"</em> Mereka memberimu artefak kuno.",outcome_lose:null,bad:false},
      {tag:"LARI",text:"Kau segera meninggalkan tempat mengerikan itu secepat mungkin.",battle:false,outcome_win:"Kau berlari keluar dan menoleh ke belakang — boneka-boneka itu hanya berdiri di ambang pintu, tidak mengejar. Selamat!",outcome_lose:null,bad:false},
      {tag:"SELIDIKI",text:"Kau masuk ke rumah-rumah mencari siapa penyihir di balik ini.",battle:true,outcome_win:"Penyihir tersembunyi ditemukan dan dikalahkan! Boneka-boneka itu ambruk, dan kau menemukan harta penyihir di ruang bawah tanah.",outcome_lose:"Boneka raksasa yang menghuni gudang menyerangmu. Kau kehilangan nyawa.",bad:false}
    ]
  }
];

const CLASS_DATA = {
  warrior:{icon:"⚔️",atkBonus:20,defBonus:10,luckBonus:0,skillName:"Tebasan Berapi",skillMult:2.2},
  mage:{icon:"🔮",atkBonus:22,defBonus:0,luckBonus:0,skillName:"Mantra Petir",skillMult:2.5},
  assassin:{icon:"🗡️",atkBonus:15,defBonus:5,luckBonus:5,skillName:"Pukulan Bayangan",skillMult:2.0},
  archer:{icon:"🏹",atkBonus:12,defBonus:5,luckBonus:8,skillName:"Hujan Panah",skillMult:1.8},
  knight:{icon:"🛡️",atkBonus:8,defBonus:20,luckBonus:0,skillName:"Perkasa Baja",skillMult:1.5}
};

// ===================== STATE =====================
let gs = {
  playerName:"Hero",
  playerClass:"warrior",
  lives:5,
  stage:0,
  difficulty:1,
  epilogQueue:[],
  currentEpilog:null,
  currentChoice:null,
  battleState:null,
  stats:{battles:0,wins:0,choices:0,badChoices:0}
};

// ===================== NAVIGATION =====================
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  const el = document.getElementById('screen-'+id);
  if(el) el.classList.add('active');
  window.scrollTo(0,0);
}
function showTitle(){
  const ng = localStorage.getItem('tpoa_difficulty');
  if(ng && parseInt(ng)>1) document.getElementById('btn-ng-plus').style.display='inline-block';
  showScreen('title');
}
function showCreate(ngPlus){
  showScreen('create');
}

// ===================== CLASS SELECTION =====================
let selectedClass = null;
function selectClass(el, cls){
  document.querySelectorAll('.class-card').forEach(c=>c.classList.remove('selected'));
  el.classList.add('selected');
  selectedClass = cls;
}

// ===================== START GAME =====================
function startGame(){
  const name = document.getElementById('player-name').value.trim();
  if(!name){ notify('Masukkan namamu terlebih dahulu!'); return; }
  if(!selectedClass){ notify('Pilih kelas karaktermu!'); return; }

  const savedDiff = parseInt(localStorage.getItem('tpoa_difficulty')||'1');

  gs = {
    playerName: name,
    playerClass: selectedClass,
    lives: 5,
    stage: 0,
    difficulty: savedDiff,
    epilogQueue: shuffleAndPick(EPILOGS, 10),
    currentEpilog: null,
    currentChoice: null,
    battleState: null,
    stats:{battles:0,wins:0,choices:0,badChoices:0}
  };

  updateHUD();
  loadNextEpilog();
  showScreen('game');
}

function shuffleAndPick(arr, n){
  const copy = [...arr];
  for(let i=copy.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [copy[i],copy[j]]=[copy[j],copy[i]];
  }
  return copy.slice(0,n);
}

// ===================== EPILOG LOADING =====================
function loadNextEpilog(){
  if(gs.stage >= 10){
    triggerGoodEnding();
    return;
  }

  // Life regeneration at stages 7 and 14 (here 7 and stage 5 as proxy)
  if(gs.stage === 3 || gs.stage === 7){
    if(gs.lives < 5){
      gs.lives = Math.min(5, gs.lives+1);
      notify('✦ Nyawa Terpulihkan! +1 Kehidupan');
    }
  }

  gs.currentEpilog = gs.epilogQueue[gs.stage];
  gs.stage++;

  updateHUD();
  renderEpilog();

  document.getElementById('outcome-panel').classList.remove('visible');
  document.getElementById('outcome-panel').textContent='';
}

function renderEpilog(){
  const ep = gs.currentEpilog;
  document.getElementById('stage-label').textContent = `EPILOG ${gs.stage} — BABAK ${Math.ceil(gs.stage/3)}`;
  document.getElementById('epilog-title').textContent = ep.title;
  document.getElementById('epilog-text').innerHTML = ep.text;

  const wrap = document.getElementById('choices-wrap');
  wrap.innerHTML='';
  document.getElementById('choices-area').querySelector('.choice-label').textContent = '— Pilihanmu —';

  ep.choices.forEach((ch,i) => {
    const btn = document.createElement('button');
    btn.className = 'choice-btn';
    btn.innerHTML = `<span class="choice-tag">${ch.tag}</span><span class="choice-text">${ch.text}</span>`;
    btn.onclick = ()=> makeChoice(i);
    wrap.appendChild(btn);
  });
}

// ===================== CHOICE MAKING =====================
function makeChoice(index){
  const ep = gs.currentEpilog;
  const choice = ep.choices[index];
  gs.currentChoice = choice;
  gs.stats.choices++;
  if(choice.bad) gs.stats.badChoices++;

  if(choice.battle){
    gs.stats.battles++;
    startBattle(ep.enemy, choice);
  } else {
    showOutcome(choice.outcome_win, choice.bad ? 'failure' : 'success');
  }
}

function showOutcome(text, type){
  const op = document.getElementById('outcome-panel');
  op.textContent = text;
  op.className = 'outcome-panel visible ' + (type||'success');

  const wrap = document.getElementById('choices-wrap');
  wrap.innerHTML = '';
  document.getElementById('choices-area').querySelector('.choice-label').textContent = '';

  const cont = document.createElement('button');
  cont.className = 'btn primary';
  cont.textContent = gs.stage >= 10 ? '✦ Menuju Akhir Cerita' : '→ Lanjutkan Perjalanan';
  cont.onclick = () => loadNextEpilog();
  wrap.appendChild(cont);
}

// ===================== BATTLE SYSTEM =====================
function startBattle(enemy, choice){
  const cd = CLASS_DATA[gs.playerClass];
  const diff = gs.difficulty;

  gs.battleState = {
    playerHp: 100,
    enemyHp: enemy.hp + (diff-1)*15,
    enemy: enemy,
    choice: choice,
    diceRolled: false,
    luck: 0,
    turn: 0,
    skillUsed: false
  };

  document.getElementById('player-battle-icon').textContent = cd.icon;
  document.getElementById('player-battle-name').textContent = gs.playerName + ' (' + gs.playerClass.charAt(0).toUpperCase()+gs.playerClass.slice(1)+')';
  document.getElementById('enemy-icon').textContent = enemy.icon;
  document.getElementById('enemy-name').textContent = enemy.name;
  updateBattleBars();

  document.getElementById('battle-log').innerHTML = '<p class="log-gold">Pertempuran dimulai! Lempar dadu D20 terlebih dahulu.</p>';
  document.getElementById('dice-result').textContent = 'Klik dadu untuk memulai!';
  document.getElementById('dice-result').className = 'dice-result';
  document.getElementById('dice-display').textContent = '🎲';

  document.getElementById('btn-attack').disabled = true;
  document.getElementById('btn-skill').disabled = true;
  document.getElementById('btn-skill').textContent = '✦ ' + CLASS_DATA[gs.playerClass].skillName;

  document.getElementById('battle-overlay').classList.add('active');
}

function rollDice(){
  if(gs.battleState.diceRolled) return;
  const dice = document.getElementById('dice-display');
  dice.classList.add('rolling');
  setTimeout(()=>{
    dice.classList.remove('rolling');
    const roll = Math.floor(Math.random()*20)+1;
    gs.battleState.luck = roll;
    gs.battleState.diceRolled = true;

    const faces = ['⚀','⚁','⚂','⚃','⚄','⚅'];
    dice.textContent = roll >= 15 ? '🎯' : roll >= 10 ? '🎲' : '💀';

    const result = document.getElementById('dice-result');
    if(roll >= 15){
      result.textContent = `D20: ${roll} — Keberuntungan Besar!`;
      result.className = 'dice-result good';
      logBattle(`Dadu menunjukkan ${roll}! <span class="log-good">Keberuntungan berpihak padamu!</span>`, false);
    } else if(roll >= 8){
      result.textContent = `D20: ${roll} — Cukup Baik`;
      result.className = 'dice-result';
      logBattle(`Dadu menunjukkan ${roll}. Pertarungan dimulai!`, false);
    } else {
      result.textContent = `D20: ${roll} — Nasib Buruk!`;
      result.className = 'dice-result bad';
      logBattle(`Dadu menunjukkan ${roll}... <span class="log-bad">Nasib tampak muram!</span>`, false);
    }

    document.getElementById('btn-attack').disabled = false;
    document.getElementById('btn-skill').disabled = gs.battleState.skillUsed;
  }, 600);
}

function doAttack(){
  const bs = gs.battleState;
  const cd = CLASS_DATA[gs.playerClass];
  const diff = gs.difficulty;

  const luckMult = bs.luck >= 15 ? 1.5 : bs.luck >= 8 ? 1.0 : 0.7;
  const playerAtk = Math.floor((10 + cd.atkBonus/3 + Math.random()*8) * luckMult);
  const enemyAtk = Math.floor((bs.enemy.atk - cd.defBonus/5 + Math.random()*6) * (1 + (diff-1)*0.2));

  bs.enemyHp = Math.max(0, bs.enemyHp - playerAtk);
  bs.playerHp = Math.max(0, bs.playerHp - enemyAtk);
  bs.turn++;

  logBattle(`<span class="log-gold">[Giliran ${bs.turn}]</span> Kau menyerang (${playerAtk} dmg). ${bs.enemy.name} menyerang balik (${enemyAtk} dmg).`, false);
  updateBattleBars();
  checkBattleEnd();
}

function doSkill(){
  const bs = gs.battleState;
  if(bs.skillUsed) return;
  const cd = CLASS_DATA[gs.playerClass];
  const luckMult = bs.luck >= 15 ? 1.8 : bs.luck >= 8 ? 1.3 : 0.9;
  const dmg = Math.floor((15 + cd.atkBonus/2) * cd.skillMult * luckMult);

  bs.skillUsed = true;
  bs.enemyHp = Math.max(0, bs.enemyHp - dmg);
  bs.turn++;

  logBattle(`⚡ <span class="log-good">${cd.skillName}!</span> Serangan dahsyat memberikan ${dmg} kerusakan!`, false);
  document.getElementById('btn-skill').disabled = true;
  updateBattleBars();
  checkBattleEnd();
}

function doFlee(){
  const bs = gs.battleState;
  closeBattle();
  gs.lives--;
  updateHUD();
  if(gs.lives <= 0){ triggerBadEnding('Kau melarikan diri terlalu banyak. Nyawamu habis.'); return; }
  notify('Kau melarikan diri! 1 nyawa berkurang.');
  showOutcome('Kau melarikan diri dari pertarungan dengan nyawa yang tersisa. Perjalanan berlanjut dengan luka di hati...', 'failure');
}

function checkBattleEnd(){
  const bs = gs.battleState;
  if(bs.enemyHp <= 0){
    gs.stats.wins++;
    logBattle(`<span class="log-good">✦ ${bs.enemy.name} dikalahkan! Kemenangan!</span>`, false);
    setTimeout(()=>{
      closeBattle();
      showOutcome(bs.choice.outcome_win, 'success');
    }, 1200);
  } else if(bs.playerHp <= 0){
    logBattle(`<span class="log-bad">💀 Kau dikalahkan...</span>`, false);
    gs.lives--;
    updateHUD();
    setTimeout(()=>{
      closeBattle();
      if(gs.lives <= 0){
        triggerBadEnding('Semua nyawamu telah habis. Perjalanan berakhir di sini.');
      } else {
        notify(`Kau kalah! ${gs.lives} nyawa tersisa.`);
        showOutcome(bs.choice.outcome_lose || 'Kau dikalahkan dan kehilangan satu nyawa. Perjalanan berlanjut dengan luka berat.', 'failure');
      }
    }, 1000);
  }
}

function closeBattle(){
  document.getElementById('battle-overlay').classList.remove('active');
}

function logBattle(msg){
  const log = document.getElementById('battle-log');
  const p = document.createElement('p');
  p.innerHTML = msg;
  log.appendChild(p);
  log.scrollTop = log.scrollHeight;
}

function updateBattleBars(){
  const bs = gs.battleState;
  document.getElementById('player-hp-label').textContent = `HP: ${bs.playerHp}`;
  document.getElementById('enemy-hp-label').textContent = `HP: ${bs.enemyHp}`;
  document.getElementById('player-hp-bar').style.width = bs.playerHp+'%';
  document.getElementById('enemy-hp-bar').style.width = Math.max(0,bs.enemyHp/bs.enemy.hp*100)+'%';
}

// ===================== HUD UPDATE =====================
function updateHUD(){
  document.getElementById('hud-name').textContent = gs.playerName + ' · ' + gs.playerClass.charAt(0).toUpperCase()+gs.playerClass.slice(1);
  document.getElementById('hud-stage').textContent = gs.stage;
  document.getElementById('hud-diff').textContent = gs.difficulty;

  const dots = document.getElementById('lives-dots');
  dots.innerHTML = '';
  for(let i=0;i<5;i++){
    const d = document.createElement('div');
    d.className = 'life-dot' + (i >= gs.lives ? ' empty' : '');
    dots.appendChild(d);
  }

  const prog = document.getElementById('progress-fill');
  prog.style.width = (gs.stage/10*100)+'%';
}

// ===================== ENDINGS =====================
function triggerGoodEnding(){
  const diff = gs.difficulty + 1;
  localStorage.setItem('tpoa_difficulty', diff);

  document.getElementById('ending-icon').textContent = '🏆';
  document.getElementById('ending-title').textContent = 'GOOD ENDING';
  document.getElementById('ending-title').className = 'ending-title good';
  document.getElementById('ending-text').innerHTML = `<em>${gs.playerName}</em>, petualangmu telah mencapai akhir yang gemilang. Dari sepuluh babak penuh bahaya dan pilihan sulit, kau bertahan dengan gagah berani. Namanya kini diukir dalam prasasti keabadian sebagai petualang terkemuka di eranya.`;

  const grid = document.getElementById('recap-grid');
  grid.innerHTML = `
    <div class="recap-item"><div class="recap-value">${gs.stage}</div><div class="recap-label">Epilog Dilewati</div></div>
    <div class="recap-item"><div class="recap-value">${gs.stats.battles}</div><div class="recap-label">Pertempuran</div></div>
    <div class="recap-item"><div class="recap-value">${gs.stats.wins}</div><div class="recap-label">Kemenangan</div></div>
    <div class="recap-item"><div class="recap-value">${gs.lives}</div><div class="recap-label">Nyawa Tersisa</div></div>
    <div class="recap-item"><div class="recap-value">${gs.stats.choices}</div><div class="recap-label">Total Pilihan</div></div>
    <div class="recap-item"><div class="recap-value">Lv.${diff}</div><div class="recap-label">Level Kesulitan Berikutnya</div></div>
  `;
  showScreen('ending');
}

function triggerBadEnding(reason){
  document.getElementById('ending-icon').textContent = '💀';
  document.getElementById('ending-title').textContent = 'BAD ENDING';
  document.getElementById('ending-title').className = 'ending-title bad';
  document.getElementById('ending-text').innerHTML = `<em>${gs.playerName}</em> terjatuh sebelum mencapai takdir yang sesungguhnya. ${reason} Namun setiap petualang besar pernah jatuh sebelum bisa bangkit kembali...`;

  const grid = document.getElementById('recap-grid');
  grid.innerHTML = `
    <div class="recap-item"><div class="recap-value">${gs.stage}</div><div class="recap-label">Epilog Dilewati</div></div>
    <div class="recap-item"><div class="recap-value">${gs.stats.battles}</div><div class="recap-label">Pertempuran</div></div>
    <div class="recap-item"><div class="recap-value">${gs.stats.wins}</div><div class="recap-label">Kemenangan</div></div>
    <div class="recap-item"><div class="recap-value">0</div><div class="recap-label">Nyawa Tersisa</div></div>
    <div class="recap-item"><div class="recap-value">${gs.stats.choices}</div><div class="recap-label">Total Pilihan</div></div>
    <div class="recap-item"><div class="recap-value">Lv.${gs.difficulty}</div><div class="recap-label">Kesulitan</div></div>
  `;
  showScreen('ending');
}

function playAgain(){
  document.querySelectorAll('.class-card').forEach(c=>c.classList.remove('selected'));
  selectedClass = null;
  document.getElementById('player-name').value = '';
  showCreate();
}

// ===================== NOTIFICATIONS =====================
function notify(msg){
  const n = document.getElementById('notif');
  n.textContent = msg;
  n.classList.add('show');
  setTimeout(()=>n.classList.remove('show'), 2800);
}

// ===================== INIT =====================
showTitle();
</script>
</body>
</html>
