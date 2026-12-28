<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Maskot Lab Arcade — Halo Fathan!</title>
  <style>
    /* =====================================================================
       RESET & DESIGN TOKENS
       Tema ceria ramah anak + motif batik Kawung SVG halus (low opacity)
    ===================================================================== */
    :root {
      --bg-outer: #0b1628;
      --bg-app: #f0fdfa;
      --bg-surface: #ffffff;
      --bg-soft: #e6fffa;
      --ink: #0f172a;
      --muted: #475569;
      --accent: #06b6d4;
      --accent-2: #10b981;
      --accent-glow: rgba(6, 182, 212, 0.32);
      --amber: #f59e0b;
      --pink: #ec4899;
      --danger: #ef4444;
      --purple: #8b5cf6;
      --border: rgba(15, 23, 42, 0.1);
      --shadow: 0 8px 22px rgba(15, 23, 42, 0.1);
      --radius-lg: 22px;
      --radius-md: 16px;
      --radius-sm: 12px;
      --font: "Trebuchet MS", "Comic Sans MS", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      font-family: var(--font);
      color: var(--ink);
      background:
        radial-gradient(circle at 18% 15%, rgba(6, 182, 212, 0.25), transparent 45%),
        radial-gradient(circle at 82% 85%, rgba(16, 185, 129, 0.22), transparent 45%),
        var(--bg-outer);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Motif batik Kawung Indonesia sangat halus (opacity rendah) */
    .kawung-bg {
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='56' height='56' viewBox='0 0 56 56'%3E%3Cg fill='none' stroke='%230d9488' stroke-opacity='0.06' stroke-width='1.5'%3E%3Cellipse cx='28' cy='14' rx='9' ry='13'/%3E%3Cellipse cx='28' cy='42' rx='9' ry='13'/%3E%3Cellipse cx='14' cy='28' rx='13' ry='9'/%3E%3Cellipse cx='42' cy='28' rx='13' ry='9'/%3E%3Ccircle cx='28' cy='28' r='2.5' fill='%230d9488' fill-opacity='0.06'/%3E%3C/g%3E%3C/svg%3E");
      background-size: 56px 56px;
    }

    /* Frame HP potret 9:16 di desktop, penuh 100dvh di HP */
    .phone-shell {
      position: relative;
      width: 100%;
      height: 100dvh;
      background: linear-gradient(180deg, #ecfeff 0%, #f0fdf4 55%, #fefce8 100%);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    @media (min-width: 500px) {
      .phone-shell {
        max-width: 430px;
        height: min(860px, 100dvh - 18px);
        border-radius: 34px;
        border: 7px solid #1e293b;
        box-shadow: 0 0 0 1px rgba(255,255,255,0.2), 0 28px 80px rgba(0, 0, 0, 0.72);
      }
    }

    /* =====================================================================
       WELCOME OVERLAY (MEMBUKA KUNCI AUDIO & MENYAPA FATHAN)
    ===================================================================== */
    .welcome-overlay {
      position: absolute;
      inset: 0;
      z-index: 120;
      background: linear-gradient(160deg, #06b6d4 0%, #10b981 55%, #f59e0b 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px 20px;
      text-align: center;
      transition: opacity 0.35s ease, transform 0.35s ease;
    }
    .welcome-overlay.hide {
      opacity: 0;
      pointer-events: none;
      transform: scale(1.06);
    }
    .welcome-card {
      width: 100%;
      max-width: 340px;
      background: rgba(255, 255, 255, 0.96);
      border-radius: 30px;
      padding: 24px 18px 22px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.28);
      border: 4px solid #fff;
    }
    .welcome-mascot {
      width: 170px;
      height: 170px;
      margin: 0 auto 6px;
      animation: floatGentle 2.4s ease-in-out infinite;
    }
    .welcome-title {
      font-size: 25px;
      font-weight: 900;
      color: #0f766e;
      margin: 4px 0 6px;
      line-height: 1.15;
    }
    .welcome-sub {
      font-size: 13.5px;
      font-weight: 700;
      color: #475569;
      margin: 0 0 18px;
      line-height: 1.4;
    }
    .btn-start-big {
      width: 100%;
      min-height: 56px;
      border: none;
      border-radius: 999px;
      background: linear-gradient(180deg, #10b981 0%, #059669 100%);
      color: #ffffff;
      font-family: inherit;
      font-size: 18px;
      font-weight: 900;
      letter-spacing: 0.3px;
      box-shadow: 0 6px 0 #047857, 0 12px 24px rgba(16, 185, 129, 0.45);
      cursor: pointer;
      transition: transform 0.08s ease;
    }
    .btn-start-big:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #047857;
    }

    /* =====================================================================
       HEADER ATAS KOMPAK
    ===================================================================== */
    .topbar {
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: max(9px, env(safe-area-inset-top)) 10px 8px;
      background: rgba(255, 255, 255, 0.92);
      border-bottom: 2px solid rgba(15, 23, 42, 0.06);
      z-index: 30;
    }
    .tb-left {
      display: flex;
      align-items: center;
      gap: 7px;
      min-width: 0;
    }
    .mini-badge-avatar {
      width: 36px;
      height: 36px;
      border-radius: 12px;
      background: var(--bg-soft);
      border: 2px solid var(--accent);
      padding: 1px;
      flex-shrink: 0;
    }
    .tb-title-wrap { min-width: 0; }
    .tb-name {
      font-size: 13.5px;
      font-weight: 900;
      color: var(--ink);
      display: flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
    }
    .edit-name-btn {
      border: none;
      background: #e2e8f0;
      color: #334155;
      width: 22px;
      height: 22px;
      border-radius: 7px;
      font-size: 11px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0;
    }
    .tb-sub {
      font-size: 10px;
      font-weight: 800;
      color: #0d9488;
    }
    .tb-right {
      display: flex;
      align-items: center;
      gap: 5px;
      flex-shrink: 0;
    }
    .coin-pill {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      background: #fef3c7;
      border: 2px solid #fbbf24;
      color: #92400e;
      font-size: 11.5px;
      font-weight: 900;
      padding: 4px 8px;
      border-radius: 999px;
      min-height: 34px;
    }
    .pill-btn {
      min-height: 34px;
      padding: 0 9px;
      border-radius: 999px;
      border: 2px solid #cbd5e1;
      background: #fff;
      color: var(--ink);
      font-family: inherit;
      font-size: 10.5px;
      font-weight: 900;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 3px;
    }
    .pill-btn:active { transform: scale(0.93); }
    .pill-btn.tts { border-color: #06b6d4; background: #ecfeff; color: #0e7490; }
    .pill-btn.blip { border-color: #10b981; background: #ecfdf5; color: #047857; }
    .pill-btn.off { border-color: #fca5a5; background: #fef2f2; color: #b91c1c; opacity: 0.85; }

    /* =====================================================================
       AREA UTAMA (TAB VIEWS)
    ===================================================================== */
    .main-area {
      position: relative;
      flex: 1;
      min-height: 0;
      overflow: hidden;
    }

    .tab-view {
      position: absolute;
      inset: 0;
      display: none;
      flex-direction: column;
      overflow-y: auto;
      overflow-x: hidden;
      -webkit-overflow-scrolling: touch;
      padding: 10px 12px 14px;
    }
    .tab-view.active { display: flex; }
    .tab-view.canvas-view { padding: 0; overflow: hidden; background: #0f172a; }

    /* =====================================================================
       TAB 1: MASKOT INTERAKTIF UTAMA
    ===================================================================== */
    .speech-bubble {
      position: relative;
      background: #ffffff;
      border: 3px solid var(--accent-2);
      border-radius: 20px;
      padding: 9px 14px;
      font-size: 13.5px;
      font-weight: 900;
      color: var(--ink);
      text-align: center;
      line-height: 1.3;
      min-height: 44px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 16px rgba(15, 23, 42, 0.08);
      transition: border-color 0.2s ease, background 0.2s ease;
      margin-bottom: 8px;
      flex-shrink: 0;
    }
    .speech-bubble::after {
      content: "";
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      border-width: 10px 10px 0;
      border-style: solid;
      border-color: var(--accent-2) transparent transparent;
    }
    .speech-bubble.mood-warn { border-color: #f59e0b; background: #fffbeb; }
    .speech-bubble.mood-warn::after { border-top-color: #f59e0b; }
    .speech-bubble.mood-angry { border-color: #ef4444; background: #fef2f2; color: #991b1b; }
    .speech-bubble.mood-angry::after { border-top-color: #ef4444; }

    /* Meter Amarah */
    .meter-card {
      background: rgba(255, 255, 255, 0.9);
      border-radius: 16px;
      padding: 7px 11px;
      border: 2px solid var(--border);
      margin-bottom: 8px;
      flex-shrink: 0;
    }
    .meter-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 11.5px;
      font-weight: 900;
      margin-bottom: 4px;
    }
    .meter-track {
      width: 100%;
      height: 12px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid rgba(15, 23, 42, 0.08);
    }
    .meter-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      background: linear-gradient(90deg, #10b981 0%, #f59e0b 55%, #ef4444 100%);
      transition: width 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    /* Panggung Maskot SVG Interaktif */
    .stage-box {
      position: relative;
      flex: 1;
      min-height: 220px;
      background: radial-gradient(circle at 50% 45%, rgba(255,255,255,0.95) 0%, rgba(207, 250, 254, 0.65) 100%);
      border-radius: 26px;
      border: 3px solid rgba(255, 255, 255, 0.9);
      box-shadow: inset 0 4px 18px rgba(6, 182, 212, 0.14), var(--shadow);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      margin-bottom: 9px;
      touch-action: none;
    }
    .stage-box.tint-angry {
      background: radial-gradient(circle at 50% 45%, #fee2e2 0%, #fecaca 100%);
    }
    .stage-box.flash-crack {
      animation: screenFlash 0.35s ease;
    }
    @keyframes screenFlash {
      0%, 100% { filter: brightness(1); }
      40% { filter: brightness(1.45); }
    }

    .stage-hint {
      position: absolute;
      top: 8px;
      left: 10px;
      right: 10px;
      display: flex;
      justify-content: space-between;
      font-size: 10px;
      font-weight: 800;
      color: #0f766e;
      pointer-events: none;
      opacity: 0.9;
    }

    .mascot-svg-wrap {
      width: min(230px, 64vw);
      height: min(230px, 64vw);
      position: relative;
      cursor: pointer;
      touch-action: none;
      animation: floatGentle 3s ease-in-out infinite;
    }
    .mascot-svg-wrap.anim-bounce { animation: bouncePop 0.38s cubic-bezier(0.28, 0.84, 0.42, 1); }
    .mascot-svg-wrap.anim-shake { animation: shakeMad 0.38s ease; }
    .mascot-svg-wrap.anim-jerk-left { animation: jerkLeft 0.36s ease; }
    .mascot-svg-wrap.anim-jerk-right { animation: jerkRight 0.36s ease; }
    .mascot-svg-wrap.anim-tantrum { animation: tantrumLoop 0.28s infinite ease-in-out; }
    .mascot-svg-wrap.anim-repair { animation: repairSpin 0.65s cubic-bezier(0.34, 1.56, 0.64, 1); }

    @keyframes floatGentle {
      0%, 100% { transform: translateY(0) scale(1, 1); }
      50% { transform: translateY(-7px) scale(1.02, 0.98); }
    }
    @keyframes bouncePop {
      0% { transform: scale(1, 1); }
      30% { transform: scale(1.16, 0.84) translateY(8px); }
      65% { transform: scale(0.92, 1.1) translateY(-10px); }
      100% { transform: scale(1, 1); }
    }
    @keyframes shakeMad {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-11px) rotate(-4deg); }
      40% { transform: translateX(11px) rotate(4deg); }
      60% { transform: translateX(-8px) rotate(-2deg); }
      80% { transform: translateX(8px) rotate(2deg); }
    }
    @keyframes jerkLeft {
      0% { transform: translate(0,0) rotate(0); }
      30% { transform: translate(-18px, 4px) rotate(-12deg) scale(0.95); }
      70% { transform: translate(6px, -4px) rotate(4deg); }
      100% { transform: translate(0,0) rotate(0); }
    }
    @keyframes jerkRight {
      0% { transform: translate(0,0) rotate(0); }
      30% { transform: translate(18px, 4px) rotate(12deg) scale(0.95); }
      70% { transform: translate(-6px, -4px) rotate(-4deg); }
      100% { transform: translate(0,0) rotate(0); }
    }
    @keyframes tantrumLoop {
      0%, 100% { transform: translate(-4px, 0) rotate(-3deg) scale(1.04, 0.96); }
      50% { transform: translate(4px, -9px) rotate(3deg) scale(0.96, 1.06); }
    }
    @keyframes repairSpin {
      0% { transform: scale(0.4) rotate(-25deg); opacity: 0.4; }
      60% { transform: scale(1.12) rotate(8deg); opacity: 1; }
      100% { transform: scale(1) rotate(0deg); }
    }

    /* Efek Partikel / Comic Burst */
    .fx-layer {
      position: absolute;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 15;
    }
    .comic-pop {
      position: absolute;
      font-weight: 900;
      font-size: 20px;
      color: #fff;
      padding: 4px 10px;
      border-radius: 12px;
      background: #ef4444;
      border: 2.5px solid #fef08a;
      box-shadow: 0 4px 0 #991b1b;
      transform: translate(-50%, -50%) rotate(-8deg);
      animation: comicBurst 0.72s ease-out forwards;
      white-space: nowrap;
    }
    @keyframes comicBurst {
      0% { opacity: 0; transform: translate(-50%, -50%) scale(0.4) rotate(-14deg); }
      25% { opacity: 1; transform: translate(-50%, -70%) scale(1.18) rotate(6deg); }
      100% { opacity: 0; transform: translate(-50%, -135%) scale(0.95) rotate(-4deg); }
    }
    .fx-particle {
      position: absolute;
      font-size: 22px;
      pointer-events: none;
      animation: particleFly 0.95s ease-out forwards;
    }
    @keyframes particleFly {
      0% { opacity: 1; transform: translate(0, 0) scale(1) rotate(0deg); }
      100% { opacity: 0; transform: translate(var(--dx), var(--dy)) scale(0.55) rotate(var(--rot)); }
    }

    /* Gelembung animasi labu */
    @keyframes bubbleUp {
      0% { transform: translateY(0); opacity: 0.95; }
      100% { transform: translateY(-28px); opacity: 0; }
    }
    .b-anim-1 { animation: bubbleUp 1.8s infinite ease-in; }
    .b-anim-2 { animation: bubbleUp 2.3s 0.5s infinite ease-in; }
    .b-anim-3 { animation: bubbleUp 2.0s 1.1s infinite ease-in; }

    /* Spiral mata pusing */
    @keyframes spinEye {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .eye-spin { transform-box: fill-box; transform-origin: center; animation: spinEye 0.9s linear infinite; }

    /* Hitbox mata transparan besar agar mudah disentuh jari anak */
    .eye-hit {
      cursor: pointer;
      fill: rgba(255, 255, 255, 0.001);
      stroke: none;
    }

    /* Tombol Aksi Utama */
    .action-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 7px;
      flex-shrink: 0;
    }
    .act-btn {
      min-height: 54px;
      border: none;
      border-radius: 16px;
      font-family: inherit;
      font-size: 11px;
      font-weight: 900;
      color: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      cursor: pointer;
      box-shadow: 0 4px 0 rgba(15, 23, 42, 0.2);
      transition: transform 0.08s ease;
    }
    .act-btn span.ico { font-size: 18px; line-height: 1; }
    .act-btn:active { transform: translateY(3px); box-shadow: none; }
    .act-sapa { background: linear-gradient(180deg, #38bdf8, #0284c7); }
    .act-elus { background: linear-gradient(180deg, #f472b6, #db2777); }
    .act-gelitik { background: linear-gradient(180deg, #fbbf24, #d97706); }
    .act-cemilan { background: linear-gradient(180deg, #34d399, #059669); }

    .special-cta {
      width: 100%;
      min-height: 52px;
      margin-bottom: 8px;
      border: 3px solid #fef08a;
      border-radius: 18px;
      font-family: inherit;
      font-size: 16px;
      font-weight: 900;
      color: #fff;
      cursor: pointer;
      display: none;
      align-items: center;
      justify-content: center;
      gap: 6px;
      box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4);
      animation: pulseGlow 1.1s ease-in-out infinite alternate;
      flex-shrink: 0;
    }
    .special-cta.show { display: flex; }
    .special-cta.repair { background: linear-gradient(180deg, #10b981, #047857); }
    .special-cta.calm { background: linear-gradient(180deg, #ec4899, #be185d); }
    @keyframes pulseGlow {
      from { transform: scale(1); }
      to { transform: scale(1.03); }
    }

    /* =====================================================================
       TAB 2: GARASI MASKOT 3×2 + TROFI
    ===================================================================== */
    .sec-title {
      font-size: 14px;
      font-weight: 900;
      color: #0f766e;
      margin: 2px 2px 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .garage-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }
    .m-card {
      position: relative;
      background: #fff;
      border: 2.5px solid #e2e8f0;
      border-radius: 18px;
      padding: 8px 5px 7px;
      text-align: center;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      box-shadow: 0 4px 10px rgba(15, 23, 42, 0.06);
      transition: transform 0.1s ease, border-color 0.2s ease;
    }
    .m-card:active { transform: scale(0.94); }
    .m-card.active {
      border-color: var(--c-main, #06b6d4);
      background: #ecfeff;
      box-shadow: 0 0 0 2px var(--c-main, #06b6d4);
    }
    .m-check {
      position: absolute;
      top: 5px;
      right: 5px;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: #10b981;
      color: #fff;
      font-size: 11px;
      font-weight: 900;
      display: none;
      align-items: center;
      justify-content: center;
    }
    .m-card.active .m-check { display: flex; }
    .m-badge {
      font-size: 8.5px;
      font-weight: 900;
      padding: 2px 5px;
      border-radius: 999px;
      background: #fef3c7;
      color: #b45309;
    }
    .m-badge.break { background: #fee2e2; color: #b91c1c; }
    .m-preview { width: 64px; height: 64px; }
    .m-name { font-size: 12.5px; font-weight: 900; }
    .m-trait { font-size: 9.5px; font-weight: 700; color: var(--muted); }

    .trophy-card {
      background: #fff;
      border: 2.5px solid #fde68a;
      border-radius: 18px;
      padding: 12px;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }
    .t-item {
      background: #fefce8;
      border-radius: 12px;
      padding: 8px;
      text-align: center;
    }
    .t-item small { display: block; font-size: 10px; font-weight: 800; color: #92400e; }
    .t-item strong { font-size: 15px; font-weight: 900; color: #78350f; }

    /* =====================================================================
       CANVAS MINI-GAMES (AIR FORCE, TANGKAP REAGEN, TERBANG LAB)
    ===================================================================== */
    .game-canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }
    .g-hud {
      position: absolute;
      top: 8px;
      left: 8px;
      right: 8px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 10;
      gap: 6px;
    }
    .g-chip {
      background: rgba(15, 23, 42, 0.78);
      color: #fff;
      border: 1.5px solid rgba(255, 255, 255, 0.25);
      border-radius: 12px;
      padding: 5px 9px;
      font-size: 11.5px;
      font-weight: 900;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }
    .g-corner-mascot {
      display: flex;
      align-items: center;
      gap: 5px;
      max-width: 210px;
    }
    .g-mini-av {
      width: 38px;
      height: 38px;
      border-radius: 11px;
      background: rgba(255, 255, 255, 0.92);
      border: 2px solid var(--accent);
      padding: 1px;
      flex-shrink: 0;
    }
    .g-mini-say {
      background: #fff;
      color: #0f172a;
      font-size: 10.5px;
      font-weight: 900;
      padding: 4px 8px;
      border-radius: 10px;
      line-height: 1.2;
      box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3);
    }
    .g-icon-btn {
      pointer-events: auto;
      width: 38px;
      height: 38px;
      border-radius: 11px;
      border: 2px solid rgba(255,255,255,0.3);
      background: rgba(15, 23, 42, 0.8);
      color: #fff;
      font-size: 15px;
      font-weight: 900;
      cursor: pointer;
    }
    .emp-btn {
      position: absolute;
      right: 12px;
      bottom: 14px;
      width: 62px;
      height: 62px;
      border-radius: 50%;
      border: 3px solid #fef08a;
      background: radial-gradient(circle, #fbbf24 0%, #d97706 100%);
      color: #451a03;
      font-family: inherit;
      font-size: 11px;
      font-weight: 900;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 20px rgba(245, 158, 11, 0.65);
      cursor: pointer;
      z-index: 12;
    }
    .emp-btn.off { opacity: 0.35; filter: grayscale(0.8); }
    .boss-bar-wrap {
      position: absolute;
      top: 56px;
      left: 16px;
      right: 16px;
      z-index: 10;
      display: none;
      pointer-events: none;
    }
    .boss-bar-wrap.show { display: block; }
    .boss-bar-label { font-size: 11px; font-weight: 900; color: #fda4af; text-align: center; text-shadow: 0 1px 4px #000; }
    .boss-bar-track { height: 10px; border-radius: 999px; background: rgba(0,0,0,0.65); border: 1.5px solid #fb7185; overflow: hidden; }
    .boss-bar-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #ef4444, #f59e0b); }

    .catcher-pads {
      position: absolute;
      bottom: 10px;
      left: 10px;
      right: 10px;
      display: flex;
      justify-content: space-between;
      pointer-events: none;
      z-index: 12;
    }
    .c-pad {
      pointer-events: auto;
      width: 66px;
      height: 50px;
      border-radius: 16px;
      border: 2px solid rgba(255,255,255,0.4);
      background: rgba(15, 23, 42, 0.62);
      color: #fff;
      font-size: 24px;
      font-weight: 900;
      cursor: pointer;
    }

    /* =====================================================================
       TAB 6: COCOKKAN IKON LAB (MEMORY MATCH)
    ===================================================================== */
    .mem-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      margin-bottom: 8px;
    }
    .mem-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      flex: 1;
      align-content: center;
    }
    .mem-card {
      aspect-ratio: 1 / 1.08;
      perspective: 700px;
      cursor: pointer;
    }
    .mem-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transform-style: preserve-3d;
      transition: transform 0.32s ease;
    }
    .mem-card.flipped .mem-inner, .mem-card.matched .mem-inner { transform: rotateY(180deg); }
    .mem-face {
      position: absolute;
      inset: 0;
      border-radius: 14px;
      backface-visibility: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 2.5px solid #cbd5e1;
      box-shadow: 0 4px 10px rgba(15, 23, 42, 0.08);
    }
    .mem-front {
      background: linear-gradient(145deg, #06b6d4, #0284c7);
      color: #fff;
      font-size: 22px;
      font-weight: 900;
    }
    .mem-back {
      transform: rotateY(180deg);
      background: #fff;
      border-color: #10b981;
      padding: 5px;
    }
    .mem-card.matched .mem-back {
      background: #fef9c3;
      border-color: #f59e0b;
    }
    .mem-btns {
      display: flex;
      gap: 8px;
      margin-top: 8px;
    }
    .mem-btn {
      flex: 1;
      min-height: 44px;
      border: none;
      border-radius: 14px;
      font-family: inherit;
      font-size: 12.5px;
      font-weight: 900;
      color: #fff;
      cursor: pointer;
    }

    /* =====================================================================
       NAVIGASI BAWAH (6 TAB BESAR & RAMAH JARI ANAK)
    ===================================================================== */
    .bottom-nav {
      flex-shrink: 0;
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 3px;
      padding: 6px 6px max(8px, env(safe-area-inset-bottom));
      background: rgba(255, 255, 255, 0.96);
      border-top: 2px solid rgba(15, 23, 42, 0.08);
      z-index: 30;
    }
    .nav-btn {
      min-height: 52px;
      border: none;
      background: transparent;
      border-radius: 14px;
      font-family: inherit;
      font-size: 9.5px;
      font-weight: 900;
      color: #64748b;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      cursor: pointer;
      padding: 3px 1px;
    }
    .nav-btn .ni { font-size: 20px; line-height: 1; }
    .nav-btn.active {
      background: #ccfbf1;
      color: #0f766e;
    }

    /* =====================================================================
       MODAL OVERLAY (GAME OVER / EDIT NAMA)
    ===================================================================== */
    .modal-overlay {
      position: absolute;
      inset: 0;
      background: rgba(15, 23, 42, 0.72);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 90;
    }
    .modal-overlay.show { display: flex; }
    .modal-box {
      width: 100%;
      max-width: 310px;
      background: #fff;
      border-radius: 26px;
      padding: 20px 16px;
      text-align: center;
      border: 4px solid #06b6d4;
      box-shadow: 0 22px 50px rgba(0, 0, 0, 0.45);
    }
    .modal-box h3 { margin: 0 0 6px; font-size: 20px; font-weight: 900; color: #0f766e; }
    .modal-box p { margin: 0 0 12px; font-size: 13px; font-weight: 700; color: #475569; }
    .m-stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
      margin-bottom: 12px;
    }
    .m-stat { background: #f1f5f9; border-radius: 12px; padding: 7px; }
    .m-stat small { display: block; font-size: 9.5px; font-weight: 800; color: #64748b; }
    .m-stat strong { font-size: 16px; font-weight: 900; color: #0f172a; }
    .m-input {
      width: 100%;
      padding: 10px 12px;
      border-radius: 12px;
      border: 2.5px solid #06b6d4;
      font-family: inherit;
      font-size: 15px;
      font-weight: 900;
      text-align: center;
      margin-bottom: 12px;
      color: #0f172a;
    }
    .m-actions { display: flex; flex-direction: column; gap: 7px; }
    .m-btn {
      width: 100%;
      min-height: 44px;
      border: none;
      border-radius: 14px;
      font-family: inherit;
      font-size: 14px;
      font-weight: 900;
      color: #fff;
      cursor: pointer;
    }
    .m-btn-main { background: linear-gradient(180deg, #10b981, #059669); }
    .m-btn-amber { background: linear-gradient(180deg, #f59e0b, #d97706); }
    .m-btn-ghost { background: #e2e8f0; color: #334155; }
  </style>
</head>
<body class="kawung-bg">
  <div class="phone-shell" id="phoneShell">

    <!-- 1. WELCOME OVERLAY (MENGAKTIFKAN SUARA & MENYAPA FATHAN) -->
    <div class="welcome-overlay" id="welcomeOverlay">
      <div class="welcome-card">
        <div class="welcome-mascot" id="welcomeMascotSvg"></div>
        <div class="welcome-title" id="welcomeTitle">Halo Fathan! Ayo Main!</div>
        <div class="welcome-sub">Sentuh, gelitik, atau colok mata maskot lucumu — awas Labu bisa <b>PECAH</b> kalau marah!</div>
        <button class="btn-start-big" id="btnStartWelcome">Mulai Main, Fathan! ▶</button>
      </div>
    </div>

    <!-- 2. HEADER KOMPAK -->
    <header class="topbar">
      <div class="tb-left">
        <div class="mini-badge-avatar" id="headerMiniAvatar"></div>
        <div class="tb-title-wrap">
          <div class="tb-name">
            <span id="headerPlayerName">Fathan</span>
            <button class="edit-name-btn" id="btnEditName" title="Ubah Nama">✏️</button>
          </div>
          <div class="tb-sub" id="headerMascotName">Labu • Sahabat Lab</div>
        </div>
      </div>
      <div class="tb-right">
        <div class="coin-pill"><span>🪙</span><span id="coinCount">60</span></div>
        <button class="pill-btn" id="btnSfx" title="Suara Efek">🔊</button>
        <button class="pill-btn tts" id="btnVoiceMode" title="Mode Suara Maskot">TTS</button>
      </div>
    </header>

    <!-- 3. AREA KONTEN UTAMA -->
    <main class="main-area">

      <!-- TAB 1: MASKOT INTERAKTIF -->
      <section class="tab-view active" id="tab-maskot">
        <div class="speech-bubble" id="speechBubble">Halo Fathan! Labu siap main bareng kamu!</div>

        <div class="meter-card">
          <div class="meter-row">
            <span id="moodLabel">😊 Senang</span>
            <span id="angerPct">Amarah: 0%</span>
          </div>
          <div class="meter-track">
            <div class="meter-fill" id="angerFill"></div>
          </div>
        </div>

        <div class="stage-box" id="stageBox">
          <div class="stage-hint">
            <span>👆 Colok mata kiri/kanan!</span>
            <span>🤚 Geser pelan untuk elus</span>
          </div>
          <div class="fx-layer" id="fxLayer"></div>
          <div class="mascot-svg-wrap" id="mascotStageWrap"></div>
        </div>

        <!-- Tombol Khusus saat Labu Pecah / Maskot Lain Ngamuk -->
        <button class="special-cta repair" id="btnSpecialAction">🔧 Perbaiki Labu ✨</button>

        <!-- Tombol Aksi Ramah Anak -->
        <div class="action-grid">
          <button class="act-btn act-sapa" id="btnSapa"><span class="ico">👋</span>Sapa</button>
          <button class="act-btn act-elus" id="btnElus"><span class="ico">💗</span>Elus</button>
          <button class="act-btn act-gelitik" id="btnGelitik"><span class="ico">🤭</span>Gelitik</button>
          <button class="act-btn act-cemilan" id="btnCemilan"><span class="ico">🍪</span>Cemilan</button>
        </div>
      </section>

      <!-- TAB 2: GARASI MASKOT 3×2 -->
      <section class="tab-view" id="tab-garasi">
        <div class="sec-title">
          <span>🎨 Pilih Sahabat Maskot</span>
          <span style="font-size:11px; color:#64748b;">Semua Gratis!</span>
        </div>
        <div class="garage-grid" id="garageGrid"></div>

        <div class="sec-title"><span>🏆 Trofi <span id="trophyOwner">Fathan</span></span></div>
        <div class="trophy-card">
          <div class="t-item"><small>🪙 Total Koin</small><strong id="tr-coins">60</strong></div>
          <div class="t-item"><small>✈️ Skor Air Force</small><strong id="tr-af">0</strong></div>
          <div class="t-item"><small>🧪 Skor Reagen</small><strong id="tr-ct">0</strong></div>
          <div class="t-item"><small>🚀 Skor Terbang</small><strong id="tr-fl">0</strong></div>
          <div class="t-item" style="grid-column: span 2;"><small>🧩 Waktu Terbaik Cocokkan Ikon</small><strong id="tr-mem">Belum ada</strong></div>
        </div>
      </section>

      <!-- TAB 3: AIR FORCE -->
      <section class="tab-view canvas-view" id="tab-airforce">
        <canvas class="game-canvas" id="canvasAirforce"></canvas>
        <div class="g-hud">
          <div style="display:flex; flex-direction:column; gap:5px;">
            <div class="g-corner-mascot">
              <div class="g-mini-av" id="afMiniAv"></div>
              <div class="g-mini-say" id="afMiniSay">Gas Fathan!</div>
            </div>
            <div class="g-chip">⭐ <span id="afScore">0</span> · W<span id="afWave">1</span> · <span id="afHp">❤️❤️❤️</span></div>
          </div>
          <button class="g-icon-btn" id="afRestartBtn" title="Ulang">↻</button>
        </div>
        <div class="boss-bar-wrap" id="afBossWrap">
          <div class="boss-bar-label" id="afBossLabel">BOSS KUMAN</div>
          <div class="boss-bar-track"><div class="boss-bar-fill" id="afBossFill"></div></div>
        </div>
        <button class="emp-btn" id="afEmpBtn"><span>EMP</span><span id="afEmpCount" style="font-size:15px;">2</span></button>
      </section>

      <!-- TAB 4: TANGKAP REAGEN -->
      <section class="tab-view canvas-view" id="tab-reagen">
        <canvas class="game-canvas" id="canvasCatcher"></canvas>
        <div class="g-hud">
          <div style="display:flex; flex-direction:column; gap:5px;">
            <div class="g-corner-mascot">
              <div class="g-mini-av" id="ctMiniAv"></div>
              <div class="g-mini-say" id="ctMiniSay">Tangkap bintang, Fathan!</div>
            </div>
            <div class="g-chip">⭐ <span id="ctScore">0</span> · x<span id="ctCombo">1</span> · <span id="ctHp">❤️❤️❤️</span></div>
          </div>
          <button class="g-icon-btn" id="ctRestartBtn" title="Ulang">↻</button>
        </div>
        <div class="catcher-pads">
          <button class="c-pad" id="ctLeft">‹</button>
          <button class="c-pad" id="ctRight">›</button>
        </div>
      </section>

      <!-- TAB 5: TERBANG LAB -->
      <section class="tab-view canvas-view" id="tab-terbang">
        <canvas class="game-canvas" id="canvasFlappy"></canvas>
        <div class="g-hud">
          <div class="g-corner-mascot">
            <div class="g-mini-av" id="flMiniAv"></div>
            <div class="g-mini-say" id="flMiniSay">Ketuk layar, Fathan!</div>
          </div>
          <div class="g-chip" style="font-size:14px;">⭐ <span id="flScore">0</span></div>
        </div>
      </section>

      <!-- TAB 6: COCOKKAN IKON LAB -->
      <section class="tab-view" id="tab-cocok">
        <div class="mem-top">
          <div class="g-corner-mascot">
            <div class="g-mini-av" id="memMiniAv" style="border-color:#10b981;"></div>
            <div class="g-mini-say" id="memMiniSay" style="border:2px solid #e2e8f0;">Cari pasangannya, Fathan!</div>
          </div>
          <div style="display:flex; gap:5px;">
            <div class="g-chip" style="background:#0f766e;">👣 <span id="memMoves">0</span></div>
            <div class="g-chip" style="background:#0284c7;">⏱ <span id="memTime">0</span>d</div>
          </div>
        </div>
        <div class="mem-grid" id="memGrid"></div>
        <div class="mem-btns">
          <button class="mem-btn" style="background:#10b981;" onclick="startMemory(1)">4×3 (Mudah)</button>
          <button class="mem-btn" style="background:#f59e0b;" onclick="startMemory(2)">4×4 (Seru)</button>
        </div>
      </section>

    </main>

    <!-- 4. NAVIGASI BAWAH (6 TAB) -->
    <nav class="bottom-nav">
      <button class="nav-btn active" data-tab="maskot"><span class="ni">🧪</span>Maskot</button>
      <button class="nav-btn" data-tab="garasi"><span class="ni">🎨</span>Garasi</button>
      <button class="nav-btn" data-tab="airforce"><span class="ni">✈️</span>AirForce</button>
      <button class="nav-btn" data-tab="reagen"><span class="ni">🧺</span>Reagen</button>
      <button class="nav-btn" data-tab="terbang"><span class="ni">🚀</span>Terbang</button>
      <button class="nav-btn" data-tab="cocok"><span class="ni">🧩</span>Cocok</button>
    </nav>

    <!-- 5. MODAL GLOBAL -->
    <div class="modal-overlay" id="modalOverlay">
      <div class="modal-box">
        <h3 id="modalTitle">Judul</h3>
        <p id="modalDesc">Pesan</p>
        <div class="m-stats" id="modalStats" style="display:none;"></div>
        <input class="m-input" id="modalInput" type="text" maxlength="16" style="display:none;" />
        <div class="m-actions" id="modalActions"></div>
      </div>
    </div>

  </div>

  <script>
    /* =====================================================================
       PENYIMPANAN LOKAL (localStorage: maskotLabArcade_fathan_v3)
    ===================================================================== */
    const STORE_KEY = "maskotLabArcade_fathan_v3";
    const defaultState = {
      playerName: "Fathan",
      activeMascot: "labu",
      coins: 60,
      sfx: true,
      voiceMode: "tts", // Default TTS agar Fathan langsung mendengar namanya disebut!
      best: { airforce: 0, catcher: 0, flappy: 0, memorySec: null }
    };
    let state = loadState();
    function loadState() {
      try {
        const raw = localStorage.getItem(STORE_KEY);
        if (!raw) return JSON.parse(JSON.stringify(defaultState));
        const p = JSON.parse(raw);
        return { ...defaultState, ...p, best: { ...defaultState.best, ...(p.best || {}) } };
      } catch (e) { return JSON.parse(JSON.stringify(defaultState)); }
    }
    function saveState() {
      try { localStorage.setItem(STORE_KEY, JSON.stringify(state)); } catch (e) {}
    }
    const pName = () => (state.playerName && state.playerName.trim()) ? state.playerName.trim() : "Fathan";
    const fmt = (txt) => String(txt || "").replace(/\{name\}/g, pName());

    /* =====================================================================
       // === MODUL MASKOT (MUDAH DIGANTI) ===
       Semua 6 maskot: Labu (default, bisa pecah!), Pipi, Budi, Kiko, Roka, Mikro.
       Seluruh dialog memakai placeholder {name} yang otomatis diganti "Fathan".
    ===================================================================== */
    const MASCOTS = [
      {
        id: "labu",
        name: "Labu",
        trait: "Bisa Pecah!",
        badge: "Bisa Pecah!",
        badgeClass: "break",
        color: "#06b6d4",
        color2: "#10b981",
        trailColors: ["#22d3ee", "#10b981", "#a7f3d0"],
        voice: { pitch: 1.24, rate: 1.06, blipFreq: 480, wave: "triangle" },
        dialogs: {
          sapa: ["Halo {name}! Labu siap main bareng kamu!", "Hai {name}! Gelembungku penuh semangat nih!"],
          senang: ["Yey {name}, berkilau banget!", "Makasih {name}, kamu baik sekali!"],
          gelitik: ["Hihihi geli tau, {name}!", "Hahaha stop {name}, cairanku tumpah nih!"],
          makan: ["Nyam nyam! Enak banget {name}!", "Mmm lezat, makasih cemilannya {name}!"],
          risih: ["Eits {name}, jangan digoyang terus dong!", "Pelan-pelan {name}, nanti aku tumpah!"],
          marah: ["Aduh {name}, kacaku mulai retak nih!", "Stop {name}! Aku jadi marah beneran loh!"],
          ngamuk: ["{name}! Kacaku hampir pecah banget nih!!", "Awas {name}, aku sudah di ujung tanduk!"],
          colokKiri: ["Aduh {name}! Mata kiriku jangan dicolok!", "Au! Perih nih mata kiriku, {name}!"],
          colokKanan: ["Aduh {name}! Mata kananku perih nih!", "Auw {name}, jangan colok mata kananku!"],
          colokDua: ["Hwaa {name}! Kedua mataku pusing semua! Aku marah nih!", "Aduh {name}, mataku berputar-putar semua!"],
          pecah: ["Yah! Pecah deh gara-gara {name}!", "PYAAR! Pecah deh {name}, ayo perbaiki aku!"],
          sembuh: ["Horeee! Labu utuh lagi berkat {name}!", "Makasih banyak {name}, aku sembuh dan senang!"],
          gameMulai: ["Gas terus {name}, ayo terbang!"],
          gameMenang: ["Hebat banget {name}! Kamu juara!"],
          gameKalah: ["Tenang {name}, kita coba lagi yuk!"]
        }
      },
      {
        id: "pipi",
        name: "Pipi",
        trait: "Ceria & Imut",
        badge: "Colok 2 Mata!",
        badgeClass: "",
        color: "#ec4899",
        color2: "#fb7185",
        trailColors: ["#f472b6", "#fda4af", "#fef08a"],
        voice: { pitch: 1.42, rate: 1.14, blipFreq: 600, wave: "sine" },
        dialogs: {
          sapa: ["Hai {name}! Pipi siap lompat bareng!", "Yey {name}! Ayo kita main seru!"],
          senang: ["Makasih {name}, pipiku jadi merah!", "Asyik! {name} sahabat terbaik Pipi!"],
          gelitik: ["Hihihi geli banget {name}!", "Hahaha Pipi ketawa terus nih {name}!"],
          makan: ["Yummy! Manis banget {name}!", "Nyam nyam, makasih {name}!"],
          risih: ["Eits {name}, jangan dipencet terus!", "Uuh {name}, topiku miring nih!"],
          marah: ["Hmph {name}, Pipi mulai kesal nih!", "Jangan ganggu Pipi terus dong {name}!"],
          ngamuk: ["HUWAA {name}! Pipi ngamuk nih!!", "Hmph! Pipi ngambek sama {name}!"],
          colokKiri: ["Aduh {name}! Mata kiriku pedih nih!", "Au {name}! Jangan colok mata kiriku!"],
          colokKanan: ["Aduh {name}! Mata kananku jangan dicolok!", "Hiks, mata kananku perih {name}!"],
          colokDua: ["Hwaa {name}! Kedua mataku pusing semua! Aku marah nih!", "Aduh {name}, mataku bintang semua!"],
          pecah: ["Hwaa Pipi ngamuk gara-gara {name}!"],
          sembuh: ["Yey! Pipi senang lagi sama {name}!", "Peluk hangat buat {name}!"],
          gameMulai: ["Ayo semangat {name}!"],
          gameMenang: ["Keren banget {name}!"],
          gameKalah: ["Yuk ulang lagi {name}!"]
        }
      },
      {
        id: "budi",
        name: "Budi",
        trait: "Riang & Busa",
        badge: "Colok 2 Mata!",
        badgeClass: "",
        color: "#f59e0b",
        color2: "#fbbf24",
        trailColors: ["#fbbf24", "#fde047", "#ffffff"],
        voice: { pitch: 0.96, rate: 1.0, blipFreq: 340, wave: "sine" },
        dialogs: {
          sapa: ["Halo {name}! Budi siap bereksperimen!", "Apa kabar {name}? Busa sudah siap!"],
          senang: ["Mantap {name}, bikin hati adem!", "Terima kasih {name}, kamu hebat!"],
          gelitik: ["Haha geli sekali, {name}!", "Busaku jadi goyang semua, {name}!"],
          makan: ["Mmm lezatnya cemilan dari {name}!", "Nyam nyam, energi penuh {name}!"],
          risih: ["Hati-hati {name}, busaku mau tumpah!", "Jangan diganggu terus ya {name}."],
          marah: ["Waduh {name}, airku mulai mendidih!", "Aku mulai kesal nih, {name}!"],
          ngamuk: ["BLUBUK! Budi ngamuk nih {name}!!", "Awas {name}, busa panas keluar!"],
          colokKiri: ["Aduh {name}! Mata kiriku jangan dicolok!", "Au! Perih banget mata kiriku, {name}!"],
          colokKanan: ["Aduh {name}! Mata kananku perih nih!", "Eits {name}, jangan colok mata kananku!"],
          colokDua: ["Hwaa {name}! Kedua mataku pusing semua! Aku marah nih!", "Aduh {name}, dunia berputar semua!"],
          pecah: ["Budi ngamuk gara-gara {name}!"],
          sembuh: ["Hore, Budi tenang lagi berkat {name}!", "Terima kasih {name}, sudah dielus!"],
          gameMulai: ["Fokus ya {name}, pasti bisa!"],
          gameMenang: ["Luar biasa {name}!"],
          gameKalah: ["Tidak apa-apa {name}, coba lagi!"]
        }
      },
      {
        id: "kiko",
        name: "Kiko",
        trait: "Lucu & Usil",
        badge: "Colok 2 Mata!",
        badgeClass: "",
        color: "#10b981",
        color2: "#84cc16",
        trailColors: ["#4ade80", "#a3e635", "#fef08a"],
        voice: { pitch: 1.32, rate: 1.12, blipFreq: 520, wave: "triangle" },
        dialogs: {
          sapa: ["Hehe halo {name}! Kiko siap bercanda!", "Hai {name}! Mau main apa hari ini?"],
          senang: ["Asyik! {name} memang paling seru!", "Hehe makasih {name}, senang banget!"],
          gelitik: ["Wkwk geli banget {name}!", "Hahaha antenaku goyang, {name}!"],
          makan: ["Nyam! Enak banget {name}, mau lagi!", "Makan terus bareng {name}!"],
          risih: ["Eits {name}, jangan disentuh terus!", "Ih {name}, Kiko lagi santai nih!"],
          marah: ["Hii {name}, Kiko mulai marah nih!", "Stop {name}! Jangan usilin Kiko!"],
          ngamuk: ["GRRR {name}! Kiko ngamuk beneran!!", "Hwaa Kiko jadi cemberut sama {name}!"],
          colokKiri: ["Aduh {name}! Mata kiriku jangan dicolok!", "Waduh {name}, mata kiriku pedih!"],
          colokKanan: ["Aduh {name}! Mata kananku perih nih!", "Auw {name}, jangan colok mata kanan!"],
          colokDua: ["Hwaa {name}! Kedua mataku pusing semua! Aku marah nih!", "Pusing tujuh keliling nih, {name}!"],
          pecah: ["Kiko ngambek gara-gara {name}!"],
          sembuh: ["Hehe baikan lagi sama {name}!", "Makasih {name}, Kiko senang lagi!"],
          gameMulai: ["Ayo kejar skor tinggi, {name}!"],
          gameMenang: ["Mantap jiwa {name}!"],
          gameKalah: ["Santai {name}, ayo main lagi!"]
        }
      },
      {
        id: "roka",
        name: "Roka",
        trait: "Roket Lincah",
        badge: "Colok 2 Mata!",
        badgeClass: "",
        color: "#8b5cf6",
        color2: "#ef4444",
        trailColors: ["#a78bfa", "#fb7185", "#fde047"],
        voice: { pitch: 0.88, rate: 1.08, blipFreq: 290, wave: "square" },
        dialogs: {
          sapa: ["Siap meluncur, {name}!", "Halo Kapten {name}! Roka siap!"],
          senang: ["Luar biasa, {name}! Semangat terus!", "Terima kasih {name}, turbo penuh!"],
          gelitik: ["Haha geli {name}, roketku goyang!", "Hihihi cukup {name}, geli!"],
          makan: ["Bahan bakar lezat dari {name}!", "Nyam nyam, siap terbang tinggi {name}!"],
          risih: ["Eits {name}, jangan tekan tombolnya!", "Pelan-pelan Kapten {name}!"],
          marah: ["Waspada {name}, mesin mulai panas!", "Jangan bikin Roka marah, {name}!"],
          ngamuk: ["WUUUSSH! Roka ngamuk nih {name}!!", "Turbo merah aktif gara-gara {name}!"],
          colokKiri: ["Aduh {name}! Mata kiriku jangan dicolok!", "Au! Radar kiriku perih, {name}!"],
          colokKanan: ["Aduh {name}! Mata kananku perih nih!", "Auw {name}, jangan colok mata kanan!"],
          colokDua: ["Hwaa {name}! Kedua mataku pusing semua! Aku marah nih!", "Semua sensor pusing gara-gara {name}!"],
          pecah: ["Roka ngamuk gara-gara {name}!"],
          sembuh: ["Mesin dingin lagi! Makasih {name}!", "Siap kembali berteman, {name}!"],
          gameMulai: ["Siap tempur, Kapten {name}!"],
          gameMenang: ["Misi sukses, {name}!"],
          gameKalah: ["Isi ulang lalu gas lagi, {name}!"]
        }
      },
      {
        id: "mikro",
        name: "Mikro",
        trait: "Pintar & Ramah",
        badge: "Colok 2 Mata!",
        badgeClass: "",
        color: "#0ea5e9",
        color2: "#38bdf8",
        trailColors: ["#38bdf8", "#7dd3fc", "#fef08a"],
        voice: { pitch: 1.12, rate: 1.04, blipFreq: 420, wave: "triangle" },
        dialogs: {
          sapa: ["Halo {name}! Mikro siap membantu!", "Hai {name}! Ayo lihat dunia lab!"],
          senang: ["Bagus sekali, {name}!", "Mikro senang sekali main sama {name}!"],
          gelitik: ["Haha geli {name}, lensaku goyang!", "Hihihi {name}, bikin ketawa terus!"],
          makan: ["Mmm enak banget {name}!", "Terima kasih cemilannya, {name}!"],
          risih: ["Hati-hati {name}, lensaku bisa goyang!", "Jangan ditekan terus ya {name}."],
          marah: ["Oh tidak {name}, aku mulai kesal!", "Tolong berhenti ya {name}!"],
          ngamuk: ["HUH! Mikro marah banget sama {name}!!", "Awas {name}, lampuku jadi merah!"],
          colokKiri: ["Aduh {name}! Mata kiriku jangan dicolok!", "Au {name}, lensa kiriku perih!"],
          colokKanan: ["Aduh {name}! Mata kananku perih nih!", "Auw {name}, jangan colok mata kanan!"],
          colokDua: ["Hwaa {name}! Kedua mataku pusing semua! Aku marah nih!", "Aduh {name}, kedua mataku pusing!"],
          pecah: ["Mikro ngambek gara-gara {name}!"],
          sembuh: ["Terima kasih {name}, aku sudah tenang!", "Senangnya baikan sama {name}!"],
          gameMulai: ["Ayo bermain dengan fokus, {name}!"],
          gameMenang: ["Pintar banget {name}!"],
          gameKalah: ["Coba lagi yuk {name}, pasti bisa!"]
        }
      }
    ];

    function getMascot(id) {
      return MASCOTS.find((m) => m.id === id) || MASCOTS[0];
    }

    /* Render mata dengan status: normal | happy | angry | poke | dizzy
       Termasuk hitbox sentuh besar transparan (class="eye-hit" data-eye="left|right" r="24") */
    function renderEyePair(lx, rx, y, leftState, rightState, opts = {}) {
      const interactive = opts.interactive !== false;
      const pupilColor = opts.pupilColor || "#0f172a";
      const oneEye = (cx, cy, st, side) => {
        let vis = "";
        if (st === "poke") {
          vis = `
            <circle cx="${cx}" cy="${cy}" r="14" fill="#fecaca" stroke="#ef4444" stroke-width="2.5"/>
            ${side === "left"
              ? `<path d="M${cx - 6} ${cy - 7} L${cx + 7} ${cy} L${cx - 6} ${cy + 7}" fill="none" stroke="#991b1b" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>`
              : `<path d="M${cx + 6} ${cy - 7} L${cx - 7} ${cy} L${cx + 6} ${cy + 7}" fill="none" stroke="#991b1b" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>`}
            <path d="M${cx + (side === "left" ? -10 : 10)} ${cy + 10} Q${cx + (side === "left" ? -14 : 14)} ${cy + 20} ${cx + (side === "left" ? -9 : 9)} ${cy + 24} Q${cx + (side === "left" ? -4 : 4)} ${cy + 20} ${cx + (side === "left" ? -10 : 10)} ${cy + 10} Z" fill="#38bdf8"/>`;
        } else if (st === "dizzy") {
          vis = `
            <circle cx="${cx}" cy="${cy}" r="14" fill="#fff7ed" stroke="#ef4444" stroke-width="2.5"/>
            <g class="eye-spin">
              <path d="M${cx} ${cy} m-1 0 a1 1 0 1 0 2 0 a3 3 0 1 0 -6 0 a6 6 0 1 0 12 0 a9 9 0 1 0 -18 0" fill="none" stroke="#dc2626" stroke-width="2.6" stroke-linecap="round"/>
            </g>`;
        } else if (st === "happy") {
          vis = `<path d="M${cx - 10} ${cy + 4} Q${cx} ${cy - 10} ${cx + 10} ${cy + 4}" fill="none" stroke="${pupilColor}" stroke-width="5" stroke-linecap="round"/>`;
        } else if (st === "angry") {
          vis = `
            <circle cx="${cx}" cy="${cy + 2}" r="11" fill="#ffffff" stroke="${pupilColor}" stroke-width="2.2"/>
            <circle cx="${cx}" cy="${cy + 3}" r="5.5" fill="#b91c1c"/>
            <circle cx="${cx - 2}" cy="${cy + 1}" r="2" fill="#ffffff"/>
            <line x1="${cx - 12}" y1="${cy + (side === "left" ? -11 : -5)}" x2="${cx + 12}" y2="${cy + (side === "left" ? -5 : -11)}" stroke="${pupilColor}" stroke-width="4.5" stroke-linecap="round"/>`;
        } else {
          vis = `
            <circle cx="${cx}" cy="${cy}" r="12" fill="#ffffff" stroke="${pupilColor}" stroke-width="2.2"/>
            <circle cx="${cx}" cy="${cy + 1}" r="6.5" fill="${pupilColor}"/>
            <circle cx="${cx - 2.6}" cy="${cy - 2.6}" r="2.7" fill="#ffffff"/>
            <circle cx="${cx + 3}" cy="${cy + 4}" r="1.4" fill="#ffffff" opacity="0.8"/>`;
        }
        const hit = interactive ? `<circle class="eye-hit" data-eye="${side}" cx="${cx}" cy="${cy}" r="24"/>` : "";
        return vis + hit;
      };
      return oneEye(lx, y, leftState, "left") + oneEye(rx, y, rightState, "right");
    }

    function renderMouth(mx, my, mood, color = "#0f172a") {
      if (mood === "happy") return `<path d="M${mx - 13} ${my} Q${mx} ${my + 16} ${mx + 13} ${my}" fill="#fb7185" stroke="${color}" stroke-width="3" stroke-linecap="round"/>`;
      if (mood === "angry" || mood === "dizzy") return `<path d="M${mx - 13} ${my + 9} Q${mx} ${my - 4} ${mx + 13} ${my + 9}" fill="none" stroke="${color}" stroke-width="3.5" stroke-linecap="round"/>`;
      if (mood === "poke") return `<ellipse cx="${mx}" cy="${my + 4}" rx="7" ry="9" fill="#991b1b" stroke="${color}" stroke-width="2.5"/>`;
      return `<path d="M${mx - 10} ${my + 1} Q${mx} ${my + 10} ${mx + 10} ${my + 1}" fill="none" stroke="${color}" stroke-width="3.2" stroke-linecap="round"/>`;
    }

    function renderAngerVein(show) {
      if (!show) return "";
      return `<g transform="translate(142,36)">
        <circle cx="12" cy="12" r="14" fill="#fee2e2" opacity="0.9"/>
        <path d="M4 9 Q10 10 9 4 M20 9 Q14 10 15 4 M4 15 Q10 14 9 20 M20 15 Q14 14 15 20" fill="none" stroke="#ef4444" stroke-width="3.5" stroke-linecap="round"/>
      </g>`;
    }

    /* SVG Lengkap 6 Maskot (viewBox="0 0 200 200") */
    function renderMascotSVG(id, stateObj = {}) {
      const anger = stateObj.anger || 0;
      const broken = !!stateObj.broken;
      const leftEye = stateObj.leftEye || (anger >= 70 ? "angry" : "normal");
      const rightEye = stateObj.rightEye || (anger >= 70 ? "angry" : "normal");
      const mouth = stateObj.mouth || (leftEye === "dizzy" && rightEye === "dizzy" ? "dizzy" : (leftEye === "poke" || rightEye === "poke" ? "poke" : (anger >= 65 ? "angry" : "normal")));
      const interactive = stateObj.interactive !== false;
      const uid = interactive ? "main" : ("mini-" + id + "-" + Math.floor(Math.random() * 9999));
      const redTint = anger >= 70 ? `<circle cx="100" cy="108" r="68" fill="#ef4444" opacity="${Math.min(0.28, (anger - 55) / 160)}"/>` : "";
      const vein = renderAngerVein(anger >= 65 || (leftEye === "dizzy" && rightEye === "dizzy"));

      if (id === "labu") {
        // State Pecah khusus untuk Labu!
        if (broken) {
          return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
            <ellipse cx="100" cy="176" rx="70" ry="12" fill="rgba(6,182,212,0.38)"/>
            <ellipse cx="44" cy="168" rx="18" ry="8" fill="#10b981" opacity="0.7"/>
            <ellipse cx="156" cy="166" rx="22" ry="9" fill="#06b6d4" opacity="0.7"/>
            <!-- Pecahan kaca di samping -->
            <polygon points="28,136 46,120 50,148" fill="#cffafe" stroke="#06b6d4" stroke-width="2.5"/>
            <polygon points="154,126 174,114 166,144" fill="#cffafe" stroke="#06b6d4" stroke-width="2.5"/>
            <polygon points="78,42 104,34 96,56" fill="#e0f2fe" stroke="#06b6d4" stroke-width="2"/>
            <!-- Sisa dasar labu pecah bergerigi -->
            <path d="M40 120 L58 106 L74 124 L94 102 L114 126 L134 104 L158 122 L168 158 Q170 174 148 176 L52 176 Q30 174 32 158 Z" fill="#cffafe" stroke="#0891b2" stroke-width="4" stroke-linejoin="round"/>
            <path d="M42 138 Q78 130 100 140 Q128 148 158 138 L166 158 Q168 170 148 172 L52 172 Q32 170 34 158 Z" fill="#22d3ee" opacity="0.88"/>
            <!-- Plester lucu -->
            <g transform="translate(118,128) rotate(-22)">
              <rect x="-16" y="-7" width="32" height="14" rx="5" fill="#fde68a" stroke="#d97706" stroke-width="2"/>
              <line x1="-5" y1="-7" x2="-5" y2="7" stroke="#d97706" stroke-width="1.5" stroke-dasharray="2 2"/>
              <line x1="5" y1="-7" x2="5" y2="7" stroke="#d97706" stroke-width="1.5" stroke-dasharray="2 2"/>
            </g>
            ${renderEyePair(76, 124, 148, "dizzy", "dizzy", { interactive: false, pupilColor: "#064e3b" })}
            <path d="M88 164 Q100 156 112 164" fill="none" stroke="#064e3b" stroke-width="3.2" stroke-linecap="round"/>
            <text x="100" y="90" text-anchor="middle" font-size="22" font-weight="900" fill="#ef4444" stroke="#fef08a" stroke-width="4" paint-order="stroke">PECAH!</text>
          </svg>`;
        }

        const c1 = anger >= 25 ? `<path d="M126 94 L112 112 L120 124" fill="none" stroke="#0f172a" stroke-width="3.2" stroke-linecap="round"/>` : "";
        const c2 = anger >= 55 ? `<path d="M62 110 L78 122 L70 138 L86 146" fill="none" stroke="#0f172a" stroke-width="3.5" stroke-linecap="round"/>` : "";
        const c3 = anger >= 80 ? `<path d="M98 70 L90 96 L108 112 L98 136 L114 156" fill="none" stroke="#7f1d1d" stroke-width="4" stroke-linecap="round"/>` : "";

        return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="liq-${uid}" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="${anger >= 70 ? "#f87171" : "#22d3ee"}"/>
              <stop offset="100%" stop-color="${anger >= 70 ? "#ef4444" : "#10b981"}"/>
            </linearGradient>
          </defs>
          <ellipse cx="100" cy="180" rx="58" ry="10" fill="rgba(15,23,42,0.16)"/>
          <!-- Tangan kecil melambai -->
          <path d="M50 134 Q20 116 26 90" fill="none" stroke="#0d9488" stroke-width="10" stroke-linecap="round"/>
          <path d="M150 134 Q180 116 174 90" fill="none" stroke="#06b6d4" stroke-width="10" stroke-linecap="round"/>
          <!-- Tutup gabus / karet -->
          <rect x="74" y="18" width="52" height="20" rx="7" fill="#334155" stroke="#0f172a" stroke-width="3"/>
          <!-- Kerah leher -->
          <rect x="70" y="34" width="60" height="10" rx="5" fill="#e0f2fe" stroke="#0891b2" stroke-width="3"/>
          <!-- Badan Erlenmeyer kaca -->
          <path d="M76 44 L76 76 L34 150 Q26 172 52 174 L148 174 Q174 172 166 150 L124 76 L124 44 Z" fill="rgba(224,242,254,0.68)" stroke="#0891b2" stroke-width="4.5" stroke-linejoin="round"/>
          <!-- Cairan berkilau -->
          <path d="M58 108 Q80 96 100 108 Q120 120 142 108 L161 148 Q166 167 146 169 L54 169 Q34 167 39 148 Z" fill="url(#liq-${uid})"/>
          <!-- Gelembung naik -->
          <circle class="b-anim-1" cx="72" cy="144" r="6" fill="#ecfeff" opacity="0.9"/>
          <circle class="b-anim-2" cx="104" cy="154" r="4.5" fill="#ecfeff" opacity="0.85"/>
          <circle class="b-anim-3" cx="132" cy="142" r="5.5" fill="#ecfeff" opacity="0.85"/>
          <!-- Kilau kaca -->
          <path d="M84 54 L84 78 L58 126" fill="none" stroke="#ffffff" stroke-width="6" stroke-linecap="round" opacity="0.75"/>
          ${redTint}
          <!-- Retakan progresif (crack-1, crack-2, crack-3) -->
          ${c1}${c2}${c3}
          <!-- Pipi merona -->
          <ellipse cx="60" cy="139" rx="9" ry="5" fill="#fb7185" opacity="0.65"/>
          <ellipse cx="140" cy="139" rx="9" ry="5" fill="#fb7185" opacity="0.65"/>
          ${renderEyePair(76, 124, 124, leftEye, rightEye, { interactive, pupilColor: "#064e3b" })}
          ${renderMouth(100, 146, mouth, "#064e3b")}
          ${vein}
        </svg>`;
      }

      if (id === "pipi") {
        return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <ellipse cx="100" cy="182" rx="44" ry="9" fill="rgba(15,23,42,0.14)"/>
          <!-- Bohlam pipet pink -->
          <ellipse cx="100" cy="68" rx="48" ry="40" fill="${anger >= 70 ? "#ef4444" : "#f472b6"}" stroke="#be185d" stroke-width="4.5"/>
          <rect x="64" y="96" width="72" height="16" rx="8" fill="#fb7185" stroke="#be185d" stroke-width="3.5"/>
          <!-- Tabung kaca pipet -->
          <path d="M74 112 L126 112 L114 156 L100 174 L86 156 Z" fill="#fce7f3" stroke="#db2777" stroke-width="4" stroke-linejoin="round"/>
          <path d="M100 176 Q110 188 100 194 Q90 188 100 176 Z" fill="#fbbf24"/>
          <ellipse cx="66" cy="82" rx="10" ry="6" fill="#fda4af"/>
          <ellipse cx="134" cy="82" rx="10" ry="6" fill="#fda4af"/>
          ${renderEyePair(78, 122, 66, leftEye, rightEye, { interactive, pupilColor: "#500724" })}
          ${renderMouth(100, 82, mouth, "#500724")}
          ${vein}
        </svg>`;
      }

      if (id === "budi") {
        return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <ellipse cx="100" cy="182" rx="54" ry="10" fill="rgba(15,23,42,0.15)"/>
          <!-- Busa atas -->
          <circle cx="70" cy="52" r="22" fill="#fef9c3" stroke="#d97706" stroke-width="3"/>
          <circle cx="100" cy="44" r="26" fill="#ffffff" stroke="#d97706" stroke-width="3"/>
          <circle cx="132" cy="54" r="21" fill="#fef9c3" stroke="#d97706" stroke-width="3"/>
          <!-- Beaker bulat -->
          <rect x="46" y="56" width="108" height="118" rx="28" fill="rgba(254,243,199,0.75)" stroke="#b45309" stroke-width="4.5"/>
          <rect x="52" y="96" width="96" height="72" rx="22" fill="${anger >= 70 ? "#ef4444" : "#f59e0b"}"/>
          <!-- Garis ukur -->
          <line x1="56" y1="112" x2="68" y2="112" stroke="#fff" stroke-width="3"/>
          <line x1="56" y1="128" x2="72" y2="128" stroke="#fff" stroke-width="3"/>
          <line x1="56" y1="144" x2="68" y2="144" stroke="#fff" stroke-width="3"/>
          ${renderEyePair(76, 124, 118, leftEye, rightEye, { interactive, pupilColor: "#451a03" })}
          ${renderMouth(100, 142, mouth, "#451a03")}
          ${vein}
        </svg>`;
      }

      if (id === "kiko") {
        return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <ellipse cx="100" cy="176" rx="64" ry="11" fill="rgba(15,23,42,0.16)"/>
          <!-- Antena lucu -->
          <line x1="68" y1="48" x2="54" y2="24" stroke="#15803d" stroke-width="6" stroke-linecap="round"/>
          <circle cx="52" cy="22" r="9" fill="#fbbf24"/>
          <line x1="132" y1="48" x2="146" y2="24" stroke="#15803d" stroke-width="6" stroke-linecap="round"/>
          <circle cx="148" cy="22" r="9" fill="#fbbf24"/>
          <!-- Cawan petri / kapsul hijau -->
          <ellipse cx="100" cy="112" rx="70" ry="56" fill="${anger >= 70 ? "#ef4444" : "#10b981"}" stroke="#065f46" stroke-width="4.5"/>
          <ellipse cx="100" cy="96" rx="58" ry="38" fill="${anger >= 70 ? "#fca5a5" : "#a3e635"}" opacity="0.55"/>
          <circle cx="52" cy="134" r="7" fill="#fef08a" opacity="0.8"/>
          <circle cx="148" cy="134" r="6" fill="#fef08a" opacity="0.8"/>
          ${renderEyePair(76, 124, 108, leftEye, rightEye, { interactive, pupilColor: "#064e3b" })}
          ${renderMouth(100, 132, mouth, "#064e3b")}
          ${vein}
        </svg>`;
      }

      if (id === "roka") {
        return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
          <ellipse cx="100" cy="182" rx="50" ry="9" fill="rgba(15,23,42,0.16)"/>
          <!-- Sayap roket merah -->
          <polygon points="48,118 18,158 50,158" fill="#ef4444" stroke="#991b1b" stroke-width="3.5" stroke-linejoin="round"/>
          <polygon points="152,118 182,158 150,158" fill="#ef4444" stroke="#991b1b" stroke-width="3.5" stroke-linejoin="round"/>
          <!-- Topi tutup botol -->
          <rect x="68" y="18" width="64" height="22" rx="8" fill="#ef4444" stroke="#7f1d1d" stroke-width="3.5"/>
          <!-- Badan roket ungu -->
          <rect x="48" y="38" width="104" height="132" rx="34" fill="${anger >= 70 ? "#dc2626" : "#8b5cf6"}" stroke="#4c1d95" stroke-width="4.5"/>
          <rect x="48" y="128" width="104" height="18" fill="#f59e0b"/>
          ${renderEyePair(76, 124, 92, leftEye, rightEye, { interactive, pupilColor: "#1e1b4b" })}
          ${renderMouth(100, 114, mouth, "#fef08a")}
          ${vein}
        </svg>`;
      }

      // Mikro
      return `<svg viewBox="0 0 200 200" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
        <ellipse cx="100" cy="182" rx="54" ry="9" fill="rgba(15,23,42,0.15)"/>
        <!-- Topi eyepiece -->
        <rect x="76" y="14" width="48" height="20" rx="8" fill="#0369a1" stroke="#0c4a6e" stroke-width="3.5"/>
        <!-- Badan biru langit -->
        <rect x="42" y="36" width="116" height="134" rx="42" fill="${anger >= 70 ? "#ef4444" : "#38bdf8"}" stroke="#0284c7" stroke-width="4.5"/>
        <!-- Layar wajah putih -->
        <rect x="54" y="64" width="92" height="72" rx="24" fill="#e0f2fe" stroke="#0369a1" stroke-width="3.5"/>
        <!-- Lampu aksen bawah -->
        <circle cx="100" cy="154" r="9" fill="#fde047" stroke="#ca8a04" stroke-width="3"/>
        ${renderEyePair(77, 123, 98, leftEye, rightEye, { interactive, pupilColor: "#0c4a6e" })}
        ${renderMouth(100, 118, mouth, "#0c4a6e")}
        ${vein}
      </svg>`;
    }

    function drawShip(ctx, id, x, y, tilt = 0) {
      const m = getMascot(id);
      ctx.save();
      ctx.translate(x, y);
      ctx.rotate(tilt);
      ctx.fillStyle = Math.random() > 0.5 ? m.color : "#fde047";
      ctx.beginPath(); ctx.moveTo(-7, 18); ctx.lineTo(7, 18); ctx.lineTo(0, 34 + Math.random() * 10); ctx.closePath(); ctx.fill();
      ctx.fillStyle = m.color; ctx.strokeStyle = "#ffffff"; ctx.lineWidth = 2.2;
      if (id === "kiko") {
        ctx.beginPath(); ctx.ellipse(0, 2, 26, 13, 0, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
        ctx.fillStyle = m.color2; ctx.beginPath(); ctx.arc(0, -4, 12, Math.PI, 0); ctx.fill();
      } else {
        ctx.beginPath(); ctx.moveTo(0, -24); ctx.lineTo(25, 14); ctx.lineTo(8, 12); ctx.lineTo(5, 22); ctx.lineTo(-5, 22); ctx.lineTo(-8, 12); ctx.lineTo(-25, 14); ctx.closePath(); ctx.fill(); ctx.stroke();
        ctx.fillStyle = "#fef08a"; ctx.beginPath(); ctx.arc(0, -3, 5.5, 0, Math.PI * 2); ctx.fill();
      }
      ctx.restore();
    }

    function drawMascotCanvas(ctx, id, x, y, size) {
      const m = getMascot(id);
      const r = size * 0.44;
      ctx.save(); ctx.translate(x, y);
      ctx.fillStyle = m.color; ctx.strokeStyle = "#ffffff"; ctx.lineWidth = 3;
      ctx.beginPath(); ctx.roundRect(-r, -r * 0.9, r * 2, r * 1.8, r * 0.6); ctx.fill(); ctx.stroke();
      ctx.fillStyle = "#0f172a";
      ctx.beginPath(); ctx.arc(-r * 0.34, -r * 0.1, r * 0.16, 0, Math.PI * 2); ctx.arc(r * 0.34, -r * 0.1, r * 0.16, 0, Math.PI * 2); ctx.fill();
      ctx.fillStyle = "#fff";
      ctx.beginPath(); ctx.arc(-r * 0.39, -r * 0.15, r * 0.06, 0, Math.PI * 2); ctx.arc(r * 0.29, -r * 0.15, r * 0.06, 0, Math.PI * 2); ctx.fill();
      ctx.restore();
    }

    /* =====================================================================
       ANTI-OVERLAP AUDIO ENGINE (SFX + 3 MODE SUARA: TTS / Blip / Senyap)
    ===================================================================== */
    const AudioFX = {
      ctx: null,
      unlock() {
        if (!this.ctx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) this.ctx = new AC();
        }
        if (this.ctx && this.ctx.state === "suspended") this.ctx.resume().catch(() => {});
      },
      tone(freq, dur, type = "sine", vol = 0.08, slide = null, delay = 0) {
        if (!state.sfx) return;
        try {
          this.unlock(); if (!this.ctx) return;
          const t = this.ctx.currentTime + delay;
          const o = this.ctx.createOscillator(), g = this.ctx.createGain();
          o.type = type; o.frequency.setValueAtTime(Math.max(40, freq), t);
          if (slide !== null) o.frequency.exponentialRampToValueAtTime(Math.max(40, slide), t + dur);
          g.gain.setValueAtTime(0.001, t); g.gain.linearRampToValueAtTime(vol, t + 0.01); g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
          o.connect(g); g.connect(this.ctx.destination); o.start(t); o.stop(t + dur + 0.03);
        } catch (e) {}
      },
      noise(dur = 0.25, vol = 0.12) {
        if (!state.sfx) return;
        try {
          this.unlock(); if (!this.ctx) return;
          const len = Math.floor(this.ctx.sampleRate * dur);
          const buf = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
          const data = buf.getChannelData(0);
          for (let i = 0; i < len; i++) data[i] = (Math.random() * 2 - 1) * (1 - i / len);
          const src = this.ctx.createBufferSource(); src.buffer = buf;
          const g = this.ctx.createGain(); g.gain.value = vol;
          src.connect(g); g.connect(this.ctx.destination); src.start();
        } catch (e) {}
      },
      pop() { this.tone(420, 0.06, "triangle", 0.08, 660); },
      chime() { this.tone(523, 0.09, "sine", 0.09, null, 0); this.tone(659, 0.09, "sine", 0.09, null, 0.07); this.tone(784, 0.16, "triangle", 0.09, null, 0.14); },
      boing() { this.tone(240, 0.14, "sine", 0.1, 480); },
      eyePoke() { this.tone(760, 0.07, "square", 0.07, 1180, 0); this.tone(580, 0.12, "triangle", 0.08, 260, 0.06); },
      crack() { this.noise(0.09, 0.11); this.tone(1800, 0.05, "square", 0.04, 600); },
      shatter() {
        this.noise(0.45, 0.18);
        [2400, 1900, 1450, 1100, 2900].forEach((f, i) => this.tone(f, 0.12, "triangle", 0.06, f * 0.55, i * 0.045));
      },
      repair() {
        [523, 659, 784, 1046, 1318].forEach((f, i) => this.tone(f, 0.14, "sine", 0.08, f * 1.05, i * 0.06));
      },
      coin() { this.tone(880, 0.07, "sine", 0.08, null, 0); this.tone(1320, 0.14, "sine", 0.09, null, 0.06); },
      laser() { this.tone(860, 0.05, "sawtooth", 0.03, 280); },
      boom() { this.tone(150, 0.18, "sawtooth", 0.1, 45); },
      fanfare() { [523, 659, 784, 1046].forEach((f, i) => this.tone(f, 0.18, "triangle", 0.1, null, i * 0.09)); }
    };

    const VoiceFX = {
      timer: null,
      speak(rawText, mascotId = state.activeMascot, isAngry = false) {
        const text = fmt(rawText);
        if (state.voiceMode === "off" || !text) return;
        const m = getMascot(mascotId);

        if (state.voiceMode === "blip") {
          const cnt = Math.min(7, Math.max(3, Math.floor(text.length / 6)));
          for (let i = 0; i < cnt; i++) {
            const base = m.voice.blipFreq + (isAngry ? 90 : 0);
            const f = base + (Math.random() - 0.35) * (isAngry ? 280 : 190);
            AudioFX.tone(f, 0.065, m.voice.wave, 0.06, isAngry ? f * 0.85 : f * 1.15, i * 0.07);
          }
          return;
        }

        // TTS bahasa Indonesia dengan cancel() + debounce 220ms
        if ("speechSynthesis" in window) {
          clearTimeout(this.timer);
          try { window.speechSynthesis.cancel(); } catch (e) {}
          this.timer = setTimeout(() => {
            try {
              const u = new SpeechSynthesisUtterance(text);
              u.lang = "id-ID";
              u.pitch = Math.min(1.8, m.voice.pitch + (isAngry ? 0.14 : 0));
              u.rate = Math.min(1.5, m.voice.rate + (isAngry ? 0.12 : 0));
              const vs = window.speechSynthesis.getVoices ? window.speechSynthesis.getVoices() : [];
              const idV = vs.find((v) => v.lang && v.lang.toLowerCase().startsWith("id"));
              if (idV) u.voice = idV;
              window.speechSynthesis.speak(u);
            } catch (e) {}
          }, 220);
        }
      },
      stop() {
        clearTimeout(this.timer);
        try { if ("speechSynthesis" in window) window.speechSynthesis.cancel(); } catch (e) {}
      }
    };

    /* =====================================================================
       STATE INTERAKSI MASKOT UTAMA (ANGER, EYE-POKE, SHATTER & REPAIR)
    ===================================================================== */
    const mState = {
      anger: 0,
      broken: false,
      leftEye: "normal",
      rightEye: "normal",
      mouth: "normal",
      lastLeftPoke: 0,
      lastRightPoke: 0,
      eyeResetTimer: null,
      lastActionAt: Date.now()
    };

    function pickDialog(key) {
      const m = getMascot(state.activeMascot);
      const arr = (m.dialogs && m.dialogs[key]) ? m.dialogs[key] : m.dialogs.sapa;
      return arr[Math.floor(Math.random() * arr.length)];
    }

    function spawnComic(text, xPct = 50, yPct = 28) {
      const layer = document.getElementById("fxLayer");
      const el = document.createElement("div");
      el.className = "comic-pop";
      el.textContent = text;
      el.style.left = xPct + "%";
      el.style.top = yPct + "%";
      layer.appendChild(el);
      setTimeout(() => el.remove(), 760);
    }

    function spawnParticles(emojis, count = 10) {
      const layer = document.getElementById("fxLayer");
      for (let i = 0; i < count; i++) {
        const p = document.createElement("div");
        p.className = "fx-particle";
        p.textContent = emojis[i % emojis.length];
        p.style.left = (42 + Math.random() * 16) + "%";
        p.style.top = (42 + Math.random() * 16) + "%";
        const a = Math.random() * Math.PI * 2;
        const dist = 55 + Math.random() * 75;
        p.style.setProperty("--dx", Math.cos(a) * dist + "px");
        p.style.setProperty("--dy", Math.sin(a) * dist - 20 + "px");
        p.style.setProperty("--rot", (Math.random() * 120 - 60) + "deg");
        layer.appendChild(p);
        setTimeout(() => p.remove(), 980);
      }
    }

    function playWrapAnim(cls) {
      const w = document.getElementById("mascotStageWrap");
      w.classList.remove("anim-bounce", "anim-shake", "anim-jerk-left", "anim-jerk-right", "anim-repair");
      void w.offsetWidth;
      w.classList.add(cls);
      if (cls !== "anim-tantrum") {
        setTimeout(() => w.classList.remove(cls), 520);
      }
    }

    function renderStage(speakText = null, isAngry = false) {
      const m = getMascot(state.activeMascot);
      document.documentElement.style.setProperty("--accent", m.color);
      document.documentElement.style.setProperty("--accent-2", m.color2);
      document.getElementById("headerMascotName").textContent = `${m.name} • ${m.trait}`;
      document.getElementById("headerMiniAvatar").innerHTML = renderMascotSVG(m.id, { interactive: false, anger: 0 });
      document.getElementById("mascotStageWrap").innerHTML = renderMascotSVG(m.id, {
        anger: mState.anger,
        broken: mState.broken,
        leftEye: mState.leftEye,
        rightEye: mState.rightEye,
        mouth: mState.mouth,
        interactive: true
      });
      document.getElementById("mascotStageWrap").classList.toggle("anim-tantrum", !mState.broken && mState.anger >= 100);

      // Update Mood / Amarah Bar
      const fill = document.getElementById("angerFill");
      fill.style.width = mState.anger + "%";
      document.getElementById("angerPct").textContent = `Amarah: ${Math.round(mState.anger)}%`;
      let moodTxt = "😊 Senang";
      let bubbleMood = "";
      if (mState.broken) { moodTxt = "💥 Pecah!"; bubbleMood = "mood-angry"; }
      else if (mState.anger >= 100) { moodTxt = "🤬 Ngamuk!"; bubbleMood = "mood-angry"; }
      else if (mState.anger >= 75) { moodTxt = "😡 Marah"; bubbleMood = "mood-angry"; }
      else if (mState.anger >= 50) { moodTxt = "😠 Kesal"; bubbleMood = "mood-warn"; }
      else if (mState.anger >= 25) { moodTxt = "😒 Risih"; bubbleMood = "mood-warn"; }
      else if (mState.leftEye === "poke" || mState.rightEye === "poke") { moodTxt = "😮 Kaget"; bubbleMood = "mood-warn"; }
      document.getElementById("moodLabel").textContent = moodTxt;
      document.getElementById("stageBox").classList.toggle("tint-angry", mState.anger >= 70 || mState.broken);

      const bb = document.getElementById("speechBubble");
      bb.className = "speech-bubble " + bubbleMood;
      if (speakText) {
        bb.textContent = fmt(speakText);
        VoiceFX.speak(speakText, m.id, isAngry);
      }

      // Tombol Khusus Pecah / Ngamuk
      const cta = document.getElementById("btnSpecialAction");
      if (mState.broken) {
        cta.className = "special-cta repair show";
        cta.textContent = "🔧 Perbaiki Labu ✨";
      } else if (mState.anger >= 100) {
        cta.className = "special-cta calm show";
        cta.textContent = "💗 Tenangkan Aku!";
      } else {
        cta.className = "special-cta";
      }
    }

    function addAnger(amount) {
      if (mState.broken) return;
      mState.lastActionAt = Date.now();
      const prev = mState.anger;
      mState.anger = Math.min(100, mState.anger + amount);
      if (state.activeMascot === "labu" && (prev < 25 && mState.anger >= 25 || prev < 55 && mState.anger >= 55 || prev < 80 && mState.anger >= 80)) {
        AudioFX.crack();
        const sb = document.getElementById("stageBox");
        sb.classList.add("flash-crack"); setTimeout(() => sb.classList.remove("flash-crack"), 360);
      }
      if (mState.anger >= 100) {
        if (state.activeMascot === "labu") {
          mState.broken = true;
          AudioFX.shatter();
          spawnComic("PYAAR! PECAH!", 50, 26);
          spawnParticles(["💎", "💧", "✨", "🫧", "💥", "🌈"], 14);
          renderStage(pickDialog("pecah"), true);
        } else {
          AudioFX.boing();
          spawnComic("NGAMUK!!", 50, 24);
          spawnParticles(["💢", "💨", "🔥", "⚡"], 10);
          mState.leftEye = "dizzy"; mState.rightEye = "dizzy"; mState.mouth = "angry";
          renderStage(pickDialog("ngamuk"), true);
        }
      }
    }

    function scheduleEyeReset() {
      clearTimeout(mState.eyeResetTimer);
      mState.eyeResetTimer = setTimeout(() => {
        if (!mState.broken && mState.anger < 100) {
          mState.leftEye = mState.anger >= 70 ? "angry" : "normal";
          mState.rightEye = mState.anger >= 70 ? "angry" : "normal";
          mState.mouth = mState.anger >= 65 ? "angry" : "normal";
          renderStage();
        }
      }, 2200);
    }

    function handleEyePoke(side) {
      if (mState.broken) {
        spawnComic("SUDAH PECAH!", 50, 32);
        AudioFX.boing();
        renderStage(pickDialog("pecah"), true);
        return;
      }
      const now = Date.now();
      mState.lastActionAt = now;
      AudioFX.eyePoke();
      if (side === "left") { mState.lastLeftPoke = now; mState.leftEye = "poke"; playWrapAnim("anim-jerk-left"); }
      else { mState.lastRightPoke = now; mState.rightEye = "poke"; playWrapAnim("anim-jerk-right"); }

      const bothRecent = Math.abs(mState.lastLeftPoke - mState.lastRightPoke) <= 4000 && mState.lastLeftPoke > 0 && mState.lastRightPoke > 0;
      if (bothRecent) {
        mState.leftEye = "dizzy"; mState.rightEye = "dizzy"; mState.mouth = "dizzy";
        spawnComic("POK! PUSING!!", 50, 24);
        spawnParticles(["💢", "💫", "💧", "✨"], 8);
        addAnger(26);
        if (!mState.broken && mState.anger < 100) renderStage(pickDialog("colokDua"), true);
      } else {
        mState.mouth = "poke";
        spawnComic("POK! ADUH!", side === "left" ? 32 : 68, 28);
        addAnger(18);
        if (!mState.broken && mState.anger < 100) renderStage(pickDialog(side === "left" ? "colokKiri" : "colokKanan"), true);
      }
      scheduleEyeReset();
    }

    /* Event Tap Badan & Colok Mata pada SVG */
    const stageWrap = document.getElementById("mascotStageWrap");
    stageWrap.addEventListener("pointerdown", (e) => {
      AudioFX.unlock();
      const eyeEl = e.target.closest ? e.target.closest(".eye-hit") : null;
      if (eyeEl) {
        e.stopPropagation();
        handleEyePoke(eyeEl.getAttribute("data-eye"));
        return;
      }
      if (mState.broken) {
        AudioFX.boing();
        spawnComic("HAHAHA!", 50, 32);
        renderStage(pickDialog("pecah"), true);
        return;
      }
      mState.lastActionAt = Date.now();
      AudioFX.boing();
      playWrapAnim(mState.anger >= 50 ? "anim-shake" : "anim-bounce");
      spawnComic(mState.anger >= 60 ? "STOP!" : "BOING!", 50 + (Math.random() * 20 - 10), 28);
      addAnger(14);
      if (!mState.broken && mState.anger < 100) {
        const key = mState.anger >= 75 ? "marah" : (mState.anger >= 30 ? "risih" : "sapa");
        renderStage(pickDialog(key), mState.anger >= 55);
      }
    });

    /* Usap / Geser Pelan untuk Mengelus */
    let rubStartX = null, rubDist = 0;
    stageWrap.addEventListener("pointermove", (e) => {
      if (e.buttons !== 1 && e.pointerType === "mouse") return;
      if (mState.broken) return;
      if (rubStartX !== null) {
        rubDist += Math.abs(e.clientX - rubStartX);
        if (rubDist > 90) {
          rubDist = 0;
          doElus();
        }
      }
      rubStartX = e.clientX;
    });
    stageWrap.addEventListener("pointerup", () => { rubStartX = null; rubDist = 0; });

    function doElus() {
      if (mState.broken) return;
      mState.lastActionAt = Date.now();
      mState.anger = Math.max(0, mState.anger - 35);
      mState.leftEye = "happy"; mState.rightEye = "happy"; mState.mouth = "happy";
      AudioFX.chime();
      playWrapAnim("anim-bounce");
      spawnParticles(["💗", "💖", "✨", "😊"], 7);
      renderStage(pickDialog("senang"), false);
      scheduleEyeReset();
    }

    document.getElementById("btnSapa").onclick = () => {
      if (mState.broken) { renderStage(pickDialog("pecah"), true); return; }
      mState.leftEye = "happy"; mState.rightEye = "happy"; mState.mouth = "happy";
      AudioFX.pop(); playWrapAnim("anim-bounce");
      spawnParticles(["👋", "✨", "🌟"], 5);
      renderStage(pickDialog("sapa"), false);
      scheduleEyeReset();
    };
    document.getElementById("btnElus").onclick = doElus;
    document.getElementById("btnGelitik").onclick = () => {
      if (mState.broken) return;
      mState.anger = Math.max(0, mState.anger - 12);
      mState.leftEye = "happy"; mState.rightEye = "happy"; mState.mouth = "happy";
      AudioFX.chime(); playWrapAnim("anim-shake");
      spawnParticles(["🤭", "😂", "✨"], 6);
      renderStage(pickDialog("gelitik"), false);
      scheduleEyeReset();
    };
    document.getElementById("btnCemilan").onclick = () => {
      if (mState.broken) return;
      mState.anger = Math.max(0, mState.anger - 24);
      mState.leftEye = "happy"; mState.rightEye = "happy"; mState.mouth = "happy";
      state.coins += 2; saveState(); syncTopUI();
      AudioFX.coin(); playWrapAnim("anim-bounce");
      spawnComic("+2 🪙", 50, 26);
      spawnParticles(["🍪", "⭐", "✨"], 6);
      renderStage(pickDialog("makan"), false);
      scheduleEyeReset();
    };
    document.getElementById("btnSpecialAction").onclick = () => {
      mState.broken = false; mState.anger = 0;
      mState.leftEye = "happy"; mState.rightEye = "happy"; mState.mouth = "happy";
      AudioFX.repair(); playWrapAnim("anim-repair");
      spawnParticles(["✨", "🌟", "💗", "🎉"], 12);
      renderStage(pickDialog("sembuh"), false);
      scheduleEyeReset();
    };

    /* Penurunan amarah perlahan jika tidak disentuh (kecuali Labu sedang pecah) */
    setInterval(() => {
      if (!mState.broken && mState.anger > 0 && Date.now() - mState.lastActionAt > 4500) {
        mState.anger = Math.max(0, mState.anger - 4);
        renderStage();
      }
    }, 2500);

    /* =====================================================================
       UI HEADER, WELCOME & GARASI 3×2
    ===================================================================== */
    function syncTopUI() {
      document.getElementById("headerPlayerName").textContent = pName();
      document.getElementById("trophyOwner").textContent = pName();
      document.getElementById("coinCount").textContent = state.coins;
      document.getElementById("tr-coins").textContent = state.coins;
      document.getElementById("tr-af").textContent = state.best.airforce;
      document.getElementById("tr-ct").textContent = state.best.catcher;
      document.getElementById("tr-fl").textContent = state.best.flappy;
      document.getElementById("tr-mem").textContent = state.best.memorySec ? state.best.memorySec + " detik" : "Belum ada";

      document.getElementById("btnSfx").textContent = state.sfx ? "🔊" : "🔇";
      document.getElementById("btnSfx").className = "pill-btn " + (state.sfx ? "" : "off");
      const vb = document.getElementById("btnVoiceMode");
      vb.className = "pill-btn " + state.voiceMode;
      vb.textContent = state.voiceMode === "tts" ? "TTS" : (state.voiceMode === "blip" ? "Blip" : "Senyap");
    }

    document.getElementById("btnSfx").onclick = () => {
      state.sfx = !state.sfx; saveState(); syncTopUI(); if (state.sfx) AudioFX.pop();
    };
    document.getElementById("btnVoiceMode").onclick = () => {
      const order = ["tts", "blip", "off"];
      state.voiceMode = order[(order.indexOf(state.voiceMode) + 1) % order.length];
      saveState(); syncTopUI();
      if (state.voiceMode === "off") VoiceFX.stop();
      else VoiceFX.speak(`Halo {name}, suara aktif!`, state.activeMascot, false);
    };
    document.getElementById("btnEditName").onclick = () => {
      openModal({
        title: "Ubah Nama Pemain",
        desc: "Maskot akan menyapa dengan nama ini:",
        inputVal: pName(),
        actions: [
          {
            label: "Simpan ✨", cls: "m-btn-main",
            onClick: () => {
              const val = document.getElementById("modalInput").value.trim();
              if (val) { state.playerName = val; saveState(); syncTopUI(); renderStage(pickDialog("sapa"), false); }
              closeModal();
            }
          },
          { label: "Batal", cls: "m-btn-ghost", onClick: closeModal }
        ]
      });
    };

    function renderGarage() {
      const grid = document.getElementById("garageGrid");
      grid.innerHTML = "";
      MASCOTS.forEach((m) => {
        const card = document.createElement("div");
        card.className = "m-card" + (state.activeMascot === m.id ? " active" : "");
        card.style.setProperty("--c-main", m.color);
        card.innerHTML = `
          <div class="m-check">✓</div>
          <span class="m-badge ${m.badgeClass}">${m.badge}</span>
          <div class="m-preview">${renderMascotSVG(m.id, { interactive: false })}</div>
          <div class="m-name">${m.name}</div>
          <div class="m-trait">${m.trait}</div>`;
        card.onclick = () => {
          state.activeMascot = m.id; saveState();
          mState.broken = false; mState.anger = 0; mState.leftEye = "happy"; mState.rightEye = "happy"; mState.mouth = "happy";
          AudioFX.chime();
          renderGarage();
          renderStage(pickDialog("sapa"), false);
          switchTab("maskot");
        };
        grid.appendChild(card);
      });
    }

    /* =====================================================================
       MODAL GLOBAL
    ===================================================================== */
    function openModal({ title, desc, stats = null, inputVal = null, actions = [] }) {
      document.getElementById("modalTitle").textContent = title;
      document.getElementById("modalDesc").textContent = fmt(desc);
      const st = document.getElementById("modalStats");
      if (stats) {
        st.style.display = "grid";
        st.innerHTML = stats.map((s) => `<div class="m-stat"><small>${s.label}</small><strong>${s.value}</strong></div>`).join("");
      } else st.style.display = "none";

      const inp = document.getElementById("modalInput");
      if (inputVal !== null) { inp.style.display = "block"; inp.value = inputVal; }
      else inp.style.display = "none";

      const act = document.getElementById("modalActions");
      act.innerHTML = "";
      actions.forEach((a) => {
        const b = document.createElement("button");
        b.className = "m-btn " + (a.cls || "m-btn-main");
        b.textContent = a.label;
        b.onclick = () => { AudioFX.pop(); a.onClick(); };
        act.appendChild(b);
      });
      document.getElementById("modalOverlay").classList.add("show");
    }
    function closeModal() { document.getElementById("modalOverlay").classList.remove("show"); }

    /* =====================================================================
       NAVIGASI TAB & CLEANUP LOOP
    ===================================================================== */
    let activeLoopId = null, activeCleanup = null;
    function stopActiveGame() {
      if (activeLoopId) { cancelAnimationFrame(activeLoopId); activeLoopId = null; }
      if (activeCleanup) { activeCleanup(); activeCleanup = null; }
    }
    function fitCanvas(canvas) {
      const r = canvas.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.max(1, Math.floor(r.width * dpr));
      canvas.height = Math.max(1, Math.floor(r.height * dpr));
      const ctx = canvas.getContext("2d");
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      return { ctx, w: r.width, h: r.height };
    }
    function switchTab(name) {
      stopActiveGame(); closeModal();
      document.querySelectorAll(".tab-view").forEach((t) => t.classList.remove("active"));
      document.querySelectorAll(".nav-btn").forEach((b) => b.classList.toggle("active", b.dataset.tab === name));
      document.getElementById("tab-" + name).classList.add("active");
      if (name === "garasi") { renderGarage(); syncTopUI(); }
      else if (name === "maskot") renderStage();
      else if (name === "airforce") startAirForce();
      else if (name === "reagen") startCatcher();
      else if (name === "terbang") startFlappy();
      else if (name === "cocok") startMemory(1);
    }
    document.querySelectorAll(".nav-btn").forEach((b) => b.onclick = () => { AudioFX.pop(); switchTab(b.dataset.tab); });

    /* =====================================================================
       GAME 1: AIR FORCE
    ===================================================================== */
    function startAirForce() {
      const canvas = document.getElementById("canvasAirforce");
      let { ctx, w, h } = fitCanvas(canvas);
      const onResize = () => { const r = fitCanvas(canvas); ctx = r.ctx; w = r.w; h = r.h; };
      window.addEventListener("resize", onResize);
      const m = getMascot(state.activeMascot);
      document.getElementById("afMiniAv").innerHTML = renderMascotSVG(m.id, { interactive: false });
      document.getElementById("afMiniSay").textContent = fmt(pickDialog("gameMulai"));
      VoiceFX.speak(pickDialog("gameMulai"), m.id, false);

      let score = 0, wave = 1, kills = 0, gameOver = false, last = performance.now();
      const p = { x: w / 2, y: h * 0.78, tx: w / 2, ty: h * 0.78, tilt: 0, hp: 3, wLvl: 1, rapid: 0, shield: 0, inv: 0, bombs: 2, fireCd: 0 };
      const bullets = [], eBullets = [], enemies = [], drops = [], parts = [];
      const stars = Array.from({ length: 26 }, () => ({ x: Math.random() * w, y: Math.random() * h, s: 1.5 + Math.random() * 2, sp: 35 + Math.random() * 55 }));
      let boss = null, spCd = 0.6;

      const hud = () => {
        document.getElementById("afScore").textContent = score;
        document.getElementById("afWave").textContent = wave;
        document.getElementById("afHp").textContent = "❤️".repeat(Math.max(0, p.hp)) + (p.shield ? " 🛡️" : "");
        document.getElementById("afEmpCount").textContent = p.bombs;
        document.getElementById("afEmpBtn").classList.toggle("off", p.bombs <= 0);
        document.getElementById("afBossWrap").classList.toggle("show", !!boss);
        if (boss) document.getElementById("afBossFill").style.width = Math.max(0, (boss.hp / boss.maxHp) * 100) + "%";
      };
      const boom = (x, y, c, n = 10) => {
        for (let i = 0; i < n; i++) {
          const a = Math.random() * Math.PI * 2, sp = 50 + Math.random() * 140;
          parts.push({ x, y, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp, life: 0.42, c, r: 2 + Math.random() * 3 });
        }
      };
      const emp = () => {
        if (gameOver || p.bombs <= 0) return;
        p.bombs--; AudioFX.boom(); eBullets.length = 0;
        enemies.forEach((e) => { e.hp -= 12; boom(e.x, e.y, m.color, 6); });
        if (boss) boss.hp -= 25;
        document.getElementById("afMiniSay").textContent = `EMP mantap, ${pName()}!`;
        hud();
      };
      const hurt = () => {
        if (p.inv > 0 || gameOver) return;
        if (p.shield) { p.shield = 0; p.inv = 1.1; hud(); return; }
        p.hp--; p.inv = 1.3; AudioFX.boing(); boom(p.x, p.y, "#ef4444", 12);
        document.getElementById("afMiniSay").textContent = `Awas peluru, ${pName()}!`;
        hud();
        if (p.hp <= 0) {
          gameOver = true;
          const coins = Math.max(5, Math.floor(score / 40)); state.coins += coins;
          if (score > state.best.airforce) state.best.airforce = score;
          saveState(); syncTopUI();
          VoiceFX.speak(pickDialog("gameKalah"), m.id, false);
          openModal({
            title: `Hebat, ${pName()}!`, desc: pickDialog("gameKalah"),
            stats: [{ label: "SKOR", value: score }, { label: "TERBAIK", value: state.best.airforce }, { label: "WAVE", value: wave }, { label: "KOIN", value: "+" + coins }],
            actions: [{ label: "Main Lagi 🚀", cls: "m-btn-amber", onClick: () => { closeModal(); startAirForce(); } }, { label: "Ke Maskot", cls: "m-btn-ghost", onClick: () => switchTab("maskot") }]
          });
        }
      };
      let drag = false;
      const setPtr = (cx, cy, t) => { const r = canvas.getBoundingClientRect(); p.tx = Math.max(24, Math.min(w - 24, cx - r.left)); p.ty = Math.max(70, Math.min(h - 32, cy - r.top + (t ? -48 : 0))); };
      const onPD = (e) => { drag = true; setPtr(e.clientX, e.clientY, e.pointerType === "touch"); };
      const onPM = (e) => { if (drag) setPtr(e.clientX, e.clientY, e.pointerType === "touch"); };
      const onPU = () => drag = false;
      canvas.addEventListener("pointerdown", onPD); window.addEventListener("pointermove", onPM); window.addEventListener("pointerup", onPU);
      document.getElementById("afEmpBtn").onclick = emp;
      document.getElementById("afRestartBtn").onclick = () => startAirForce();
      activeCleanup = () => { window.removeEventListener("resize", onResize); canvas.removeEventListener("pointerdown", onPD); window.removeEventListener("pointermove", onPM); window.removeEventListener("pointerup", onPU); document.getElementById("afBossWrap").classList.remove("show"); };

      function loop(now) {
        const dt = Math.min(0.05, (now - last) / 1000); last = now;
        if (!gameOver) {
          const dx = p.tx - p.x; p.x += dx * Math.min(1, dt * 15); p.y += (p.ty - p.y) * Math.min(1, dt * 15); p.tilt = Math.max(-0.38, Math.min(0.38, dx * 0.015));
          if (p.inv > 0) p.inv -= dt; if (p.rapid > 0) p.rapid -= dt;
          stars.forEach((s) => { s.y += s.sp * dt; if (s.y > h) { s.y = 0; s.x = Math.random() * w; } });
          if ((p.fireCd -= dt) <= 0) {
            p.fireCd = p.rapid > 0 ? 0.11 : 0.2; AudioFX.laser();
            if (p.wLvl === 1) bullets.push({ x: p.x, y: p.y - 20, vx: 0, vy: -540 });
            else if (p.wLvl === 2) { bullets.push({ x: p.x - 10, y: p.y - 16, vx: 0, vy: -540 }, { x: p.x + 10, y: p.y - 16, vx: 0, vy: -540 }); }
            else [-120, 0, 120].forEach((vx) => bullets.push({ x: p.x, y: p.y - 18, vx, vy: -550 }));
          }
          for (let i = bullets.length - 1; i >= 0; i--) { bullets[i].x += bullets[i].vx * dt; bullets[i].y += bullets[i].vy * dt; if (bullets[i].y < -20) bullets.splice(i, 1); }
          if (!boss && (spCd -= dt) <= 0) {
            spCd = Math.max(0.36, 0.9 - wave * 0.05);
            enemies.push({ x: 26 + Math.random() * (w - 52), y: -24, vy: 95 + wave * 7, hp: 2, r: 16 });
          }
          if (boss) {
            if (boss.y < 110) boss.y += 65 * dt; else boss.x += boss.dir * 90 * dt;
            if (boss.x < 64) boss.dir = 1; if (boss.x > w - 64) boss.dir = -1;
            if ((boss.fcd -= dt) <= 0) { boss.fcd = 1.05; [-90, 0, 90].forEach((vx) => eBullets.push({ x: boss.x, y: boss.y + 24, vx, vy: 210, r: 6 })); }
            for (let i = bullets.length - 1; i >= 0; i--) { if (Math.abs(bullets[i].x - boss.x) < 52 && Math.abs(bullets[i].y - boss.y) < 30) { boss.hp--; bullets.splice(i, 1); } }
            if (boss.hp <= 0) { AudioFX.boom(); boom(boss.x, boss.y, m.color, 30); score += 400; boss = null; wave++; kills = 0; document.getElementById("afMiniSay").textContent = `Mantap ${pName()}!`; }
            hud();
          }
          for (let i = enemies.length - 1; i >= 0; i--) {
            const e = enemies[i]; e.y += e.vy * dt;
            for (let j = bullets.length - 1; j >= 0; j--) { if (Math.hypot(bullets[j].x - e.x, bullets[j].y - e.y) < e.r + 8) { e.hp--; bullets.splice(j, 1); break; } }
            if (e.hp <= 0) {
              AudioFX.boom(); score += 40; boom(e.x, e.y, m.color2, 8);
              if (Math.random() < 0.22) drops.push({ x: e.x, y: e.y, type: ["W", "R", "S", "+", "B"][Math.floor(Math.random() * 5)], vy: 82 });
              enemies.splice(i, 1); kills++;
              if (!boss && kills >= 10 + wave * 3) {
                if (wave % 2 === 0) { boss = { x: w / 2, y: -50, hp: 50 + wave * 20, maxHp: 50 + wave * 20, dir: 1, fcd: 1.1 }; document.getElementById("afMiniSay").textContent = `Bos datang, ${pName()}!`; }
                else { wave++; kills = 0; document.getElementById("afMiniSay").textContent = `Wave ${wave}, gas ${pName()}!`; }
              }
              hud(); continue;
            }
            if (Math.hypot(p.x - e.x, p.y - e.y) < e.r + 14) { enemies.splice(i, 1); hurt(); continue; }
            if (e.y > h + 30) enemies.splice(i, 1);
          }
          for (let i = eBullets.length - 1; i >= 0; i--) { eBullets[i].x += eBullets[i].vx * dt; eBullets[i].y += eBullets[i].vy * dt; if (Math.hypot(eBullets[i].x - p.x, eBullets[i].y - p.y) < eBullets[i].r + 11) { eBullets.splice(i, 1); hurt(); } else if (eBullets[i].y > h + 20) eBullets.splice(i, 1); }
          for (let i = drops.length - 1; i >= 0; i--) {
            const d = drops[i]; d.y += d.vy * dt;
            if (Math.hypot(d.x - p.x, d.y - p.y) < 30) {
              AudioFX.coin();
              if (d.type === "W") p.wLvl = Math.min(3, p.wLvl + 1);
              else if (d.type === "R") p.rapid = 6;
              else if (d.type === "S") p.shield = 1;
              else if (d.type === "+") p.hp = Math.min(3, p.hp + 1);
              else p.bombs = Math.min(5, p.bombs + 1);
              drops.splice(i, 1); hud(); continue;
            }
            if (d.y > h + 20) drops.splice(i, 1);
          }
          for (let i = parts.length - 1; i >= 0; i--) { parts[i].x += parts[i].vx * dt; parts[i].y += parts[i].vy * dt; if ((parts[i].life -= dt) <= 0) parts.splice(i, 1); }
        }
        const bg = ctx.createLinearGradient(0, 0, 0, h); bg.addColorStop(0, "#082f49"); bg.addColorStop(1, "#0f172a");
        ctx.fillStyle = bg; ctx.fillRect(0, 0, w, h);
        ctx.fillStyle = "rgba(255,255,255,0.5)"; stars.forEach((s) => ctx.fillRect(s.x, s.y, s.s, s.s));
        drops.forEach((d) => { ctx.fillStyle = "#f59e0b"; ctx.beginPath(); ctx.arc(d.x, d.y, 13, 0, Math.PI * 2); ctx.fill(); ctx.fillStyle = "#fff"; ctx.font = "900 12px sans-serif"; ctx.textAlign = "center"; ctx.textBaseline = "middle"; ctx.fillText(d.type, d.x, d.y + 1); });
        ctx.fillStyle = "#fde047"; bullets.forEach((b) => ctx.fillRect(b.x - 2.5, b.y - 8, 5, 14));
        ctx.fillStyle = "#fb7185"; eBullets.forEach((eb) => { ctx.beginPath(); ctx.arc(eb.x, eb.y, eb.r, 0, Math.PI * 2); ctx.fill(); });
        enemies.forEach((e) => { ctx.fillStyle = "#be123c"; ctx.beginPath(); ctx.arc(e.x, e.y, e.r, 0, Math.PI * 2); ctx.fill(); ctx.strokeStyle = "#fff"; ctx.lineWidth = 1.5; ctx.stroke(); });
        if (boss) { ctx.fillStyle = "#9f1239"; ctx.strokeStyle = "#fda4af"; ctx.lineWidth = 3; ctx.beginPath(); ctx.roundRect(boss.x - 52, boss.y - 28, 104, 56, 16); ctx.fill(); ctx.stroke(); }
        if (!(p.inv > 0 && Math.floor(p.inv * 14) % 2 === 0)) drawShip(ctx, m.id, p.x, p.y, p.tilt);
        parts.forEach((pt) => { ctx.fillStyle = pt.c; ctx.beginPath(); ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2); ctx.fill(); });
        activeLoopId = requestAnimationFrame(loop);
      }
      hud(); activeLoopId = requestAnimationFrame(loop);
    }

    /* =====================================================================
       GAME 2: TANGKAP REAGEN
    ===================================================================== */
    function startCatcher() {
      const canvas = document.getElementById("canvasCatcher");
      let { ctx, w, h } = fitCanvas(canvas);
      const onResize = () => { const r = fitCanvas(canvas); ctx = r.ctx; w = r.w; h = r.h; };
      window.addEventListener("resize", onResize);
      const m = getMascot(state.activeMascot);
      document.getElementById("ctMiniAv").innerHTML = renderMascotSVG(m.id, { interactive: false });
      document.getElementById("ctMiniSay").textContent = `Tangkap bintang, ${pName()}!`;
      let score = 0, combo = 1, hp = 3, gameOver = false, last = performance.now(), px = w / 2, tx = w / 2, spCd = 0.5, hold = 0;
      const items = [];
      const hud = () => {
        document.getElementById("ctScore").textContent = score;
        document.getElementById("ctCombo").textContent = combo;
        document.getElementById("ctHp").textContent = "❤️".repeat(Math.max(0, hp));
      };
      const onP = (e) => { const r = canvas.getBoundingClientRect(); tx = Math.max(28, Math.min(w - 28, e.clientX - r.left)); };
      canvas.addEventListener("pointerdown", onP); canvas.addEventListener("pointermove", (e) => { if (e.buttons || e.pointerType === "touch") onP(e); });
      document.getElementById("ctLeft").onpointerdown = () => hold = -1; document.getElementById("ctLeft").onpointerup = () => hold = 0;
      document.getElementById("ctRight").onpointerdown = () => hold = 1; document.getElementById("ctRight").onpointerup = () => hold = 0;
      document.getElementById("ctRestartBtn").onclick = () => startCatcher();
      activeCleanup = () => { window.removeEventListener("resize", onResize); canvas.removeEventListener("pointerdown", onP); };

      function loop(now) {
        const dt = Math.min(0.05, (now - last) / 1000); last = now;
        if (!gameOver) {
          if (hold !== 0) tx = Math.max(28, Math.min(w - 28, tx + hold * 300 * dt));
          px += (tx - px) * Math.min(1, dt * 16);
          if ((spCd -= dt) <= 0) {
            spCd = Math.max(0.36, 0.88 - score / 600);
            const r = Math.random();
            items.push({ x: 28 + Math.random() * (w - 56), y: -24, type: r < 0.24 ? "bad" : (r < 0.44 ? "cookie" : "star"), vy: 145 + Math.min(140, score / 3) });
          }
          for (let i = items.length - 1; i >= 0; i--) {
            const it = items[i]; it.y += it.vy * dt;
            if (Math.hypot(it.x - px, it.y - (h - 90)) < 38) {
              if (it.type === "bad") {
                hp--; combo = 1; AudioFX.boing();
                document.getElementById("ctMiniSay").textContent = `Aduh kuman, ${pName()}!`;
                if (hp <= 0) {
                  gameOver = true;
                  const coins = Math.max(4, Math.floor(score / 25)); state.coins += coins;
                  if (score > state.best.catcher) state.best.catcher = score; saveState(); syncTopUI();
                  VoiceFX.speak(pickDialog("gameKalah"), m.id, false);
                  openModal({
                    title: `Seru Banget, ${pName()}!`, desc: pickDialog("gameKalah"),
                    stats: [{ label: "SKOR", value: score }, { label: "TERBAIK", value: state.best.catcher }, { label: "KOIN", value: "+" + coins }, { label: "MASKOT", value: m.name }],
                    actions: [{ label: "Main Lagi", cls: "m-btn-main", onClick: () => { closeModal(); startCatcher(); } }, { label: "Ke Maskot", cls: "m-btn-ghost", onClick: () => switchTab("maskot") }]
                  });
                }
              } else {
                AudioFX.coin(); combo = Math.min(5, combo + 1);
                score += (it.type === "cookie" ? 20 : 10) * combo;
                if (combo >= 3) document.getElementById("ctMiniSay").textContent = `Hebat ${pName()}!`;
              }
              items.splice(i, 1); hud(); continue;
            }
            if (it.y > h + 28) items.splice(i, 1);
          }
        }
        const bg = ctx.createLinearGradient(0, 0, 0, h); bg.addColorStop(0, "#134e4a"); bg.addColorStop(1, "#0f172a");
        ctx.fillStyle = bg; ctx.fillRect(0, 0, w, h);
        ctx.font = "30px sans-serif"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
        items.forEach((it) => ctx.fillText(it.type === "bad" ? "🦠" : (it.type === "cookie" ? "🍪" : "⭐"), it.x, it.y));
        drawMascotCanvas(ctx, m.id, px, h - 90, 62);
        activeLoopId = requestAnimationFrame(loop);
      }
      hud(); activeLoopId = requestAnimationFrame(loop);
    }

    /* =====================================================================
       GAME 3: TERBANG LAB
    ===================================================================== */
    function startFlappy() {
      const canvas = document.getElementById("canvasFlappy");
      let { ctx, w, h } = fitCanvas(canvas);
      const onResize = () => { const r = fitCanvas(canvas); ctx = r.ctx; w = r.w; h = r.h; };
      window.addEventListener("resize", onResize);
      const m = getMascot(state.activeMascot);
      document.getElementById("flMiniAv").innerHTML = renderMascotSVG(m.id, { interactive: false });
      document.getElementById("flMiniSay").textContent = `Ketuk layar, ${pName()}!`;
      let score = 0, started = false, gameOver = false, last = performance.now(), pipeCd = 0.2;
      const b = { x: w * 0.28, y: h * 0.45, vy: 0, r: 15 }, pipes = [], trails = [];
      const flap = () => { if (!gameOver) { started = true; b.vy = -295; AudioFX.pop(); } };
      canvas.addEventListener("pointerdown", (e) => { e.preventDefault(); flap(); });
      activeCleanup = () => window.removeEventListener("resize", onResize);
      const die = () => {
        if (gameOver) return; gameOver = true; AudioFX.boing();
        const coins = Math.max(3, score * 2); state.coins += coins;
        if (score > state.best.flappy) state.best.flappy = score; saveState(); syncTopUI();
        VoiceFX.speak(pickDialog("gameKalah"), m.id, false);
        openModal({
          title: `Ayo Lagi, ${pName()}!`, desc: pickDialog("gameKalah"),
          stats: [{ label: "SKOR", value: score }, { label: "TERBAIK", value: state.best.flappy }, { label: "KOIN", value: "+" + coins }, { label: "MASKOT", value: m.name }],
          actions: [{ label: "Terbang Lagi 🚀", cls: "m-btn-amber", onClick: () => { closeModal(); startFlappy(); } }, { label: "Ke Maskot", cls: "m-btn-ghost", onClick: () => switchTab("maskot") }]
        });
      };
      function loop(now) {
        const dt = Math.min(0.05, (now - last) / 1000); last = now;
        if (started && !gameOver) {
          b.vy += 720 * dt; b.y += b.vy * dt;
          if (b.y < 14 || b.y > h - 18) die();
          trails.push({ x: b.x - 16, y: b.y + (Math.random() - 0.5) * 14, r: 4 + Math.random() * 4, life: 0.5, c: m.trailColors[Math.floor(Math.random() * m.trailColors.length)] });
          for (let i = trails.length - 1; i >= 0; i--) { trails[i].x -= 125 * dt; if ((trails[i].life -= dt) <= 0) trails.splice(i, 1); }
          if ((pipeCd -= dt) <= 0) { pipeCd = 1.75; const gap = 175; pipes.push({ x: w + 40, topH: 80 + Math.random() * (h - gap - 180), gap, pass: false }); }
          for (let i = pipes.length - 1; i >= 0; i--) {
            const pp = pipes[i]; pp.x -= 145 * dt;
            if (!pp.pass && pp.x + 28 < b.x) { pp.pass = true; score++; AudioFX.coin(); document.getElementById("flScore").textContent = score; if (score % 5 === 0) document.getElementById("flMiniSay").textContent = `Keren ${pName()}!`; }
            if (b.x + b.r > pp.x && b.x - b.r < pp.x + 52 && (b.y - b.r < pp.topH || b.y + b.r > pp.topH + pp.gap)) die();
            if (pp.x < -70) pipes.splice(i, 1);
          }
        }
        const bg = ctx.createLinearGradient(0, 0, 0, h); bg.addColorStop(0, "#0c4a6e"); bg.addColorStop(1, "#0f172a");
        ctx.fillStyle = bg; ctx.fillRect(0, 0, w, h);
        trails.forEach((tr) => { ctx.globalAlpha = Math.max(0, tr.life * 2); ctx.fillStyle = tr.c; ctx.beginPath(); ctx.arc(tr.x, tr.y, tr.r, 0, Math.PI * 2); ctx.fill(); });
        ctx.globalAlpha = 1;
        pipes.forEach((pp) => { ctx.fillStyle = "#10b981"; ctx.fillRect(pp.x, 0, 52, pp.topH); ctx.fillRect(pp.x, pp.topH + pp.gap, 52, h); ctx.strokeStyle = "#a7f3d0"; ctx.lineWidth = 2; ctx.strokeRect(pp.x, 0, 52, pp.topH); ctx.strokeRect(pp.x, pp.topH + pp.gap, 52, h); });
        drawMascotCanvas(ctx, m.id, b.x, b.y, 44);
        activeLoopId = requestAnimationFrame(loop);
      }
      document.getElementById("flScore").textContent = "0";
      activeLoopId = requestAnimationFrame(loop);
    }

    /* =====================================================================
       GAME 4: COCOKKAN IKON LAB
    ===================================================================== */
    let memInt = null;
    function startMemory(level = 1) {
      if (memInt) clearInterval(memInt);
      const m = getMascot(state.activeMascot);
      document.getElementById("memMiniAv").innerHTML = renderMascotSVG(m.id, { interactive: false });
      document.getElementById("memMiniSay").textContent = `Cari pasangannya, ${pName()}!`;
      const items = [
        ...MASCOTS.map((x) => ({ k: x.id, h: renderMascotSVG(x.id, { interactive: false }) })),
        { k: "star", h: `<span style="font-size:32px;">⭐</span>` },
        { k: "heart", h: `<span style="font-size:32px;">💗</span>` }
      ];
      const pairs = level === 1 ? 6 : 8;
      const deck = [...items.slice(0, pairs), ...items.slice(0, pairs)].sort(() => Math.random() - 0.5);
      const grid = document.getElementById("memGrid"); grid.innerHTML = "";
      let flipped = [], matched = 0, moves = 0, secs = 0, lock = false;
      document.getElementById("memMoves").textContent = "0"; document.getElementById("memTime").textContent = "0";
      memInt = setInterval(() => { secs++; document.getElementById("memTime").textContent = secs; }, 1000);
      activeCleanup = () => clearInterval(memInt);

      deck.forEach((it) => {
        const c = document.createElement("div"); c.className = "mem-card";
        c.innerHTML = `<div class="mem-inner"><div class="mem-face mem-front">?</div><div class="mem-face mem-back">${it.h}</div></div>`;
        c.onclick = () => {
          if (lock || c.classList.contains("flipped") || c.classList.contains("matched")) return;
          AudioFX.pop(); c.classList.add("flipped"); flipped.push({ c, k: it.k });
          if (flipped.length === 2) {
            moves++; document.getElementById("memMoves").textContent = moves;
            const [a, b] = flipped;
            if (a.k === b.k) {
              a.c.classList.add("matched"); b.c.classList.add("matched"); matched++; flipped = []; AudioFX.coin();
              if (matched === pairs) {
                clearInterval(memInt); AudioFX.fanfare();
                const bonus = level === 1 ? 15 : 25; state.coins += bonus;
                if (!state.best.memorySec || secs < state.best.memorySec) state.best.memorySec = secs;
                saveState(); syncTopUI();
                VoiceFX.speak(pickDialog("gameMenang"), m.id, false);
                openModal({
                  title: `Juara, ${pName()}! 🎉`, desc: pickDialog("gameMenang"),
                  stats: [{ label: "LANGKAH", value: moves }, { label: "WAKTU", value: secs + " detik" }, { label: "TERBAIK", value: state.best.memorySec + "d" }, { label: "KOIN", value: "+" + bonus }],
                  actions: [{ label: level === 1 ? "Lanjut 4×4 Seru!" : "Main Lagi", cls: "m-btn-amber", onClick: () => { closeModal(); startMemory(level === 1 ? 2 : 1); } }, { label: "Ke Maskot", cls: "m-btn-ghost", onClick: () => switchTab("maskot") }]
                });
              }
            } else {
              lock = true;
              setTimeout(() => { a.c.classList.remove("flipped"); b.c.classList.remove("flipped"); flipped = []; lock = false; }, 650);
            }
          }
        };
        grid.appendChild(c);
      });
    }

    /* =====================================================================
       INISIALISASI AWAL
    ===================================================================== */
    window.addEventListener("load", () => {
      document.getElementById("welcomeMascotSvg").innerHTML = renderMascotSVG("labu", { interactive: false });
      document.getElementById("welcomeTitle").textContent = `Halo ${pName()}! Ayo Main!`;
      document.getElementById("btnStartWelcome").textContent = `Mulai Main, ${pName()}! ▶`;
      syncTopUI();
      renderStage();

      document.getElementById("btnStartWelcome").onclick = () => {
        AudioFX.unlock();
        AudioFX.chime();
        document.getElementById("welcomeOverlay").classList.add("hide");
        renderStage(pickDialog("sapa"), false);
      };
    });
  </script>
</body>
</html>
