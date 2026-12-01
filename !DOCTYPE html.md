<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
<meta name="apple-mobile-web-app-capable" content="yes">  
<meta name="apple-mobile-web-app-title" content="منظومة صقر">  
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">  
<meta name="theme-color" content="#020617">  
<link rel="apple-touch-icon" sizes="180x180" href="data:image/svg+xml,%3Csvg xmlns='[http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3CradialGradient id='g' cx='50%25' cy='50%25' r='55%25'%3E%3Cstop offset='0%25' stop-color='%230c4a6e](http://www.w3.org/2000/svg'%20viewBox='0%200%20180%20180'%3E%3Cdefs%3E%3CradialGradient%20id='g'%20cx='50%25'%20cy='50%25'%20r='55%25'%3E%3Cstop%20offset='0%25'%20stop-color='%230c4a6e)'/%3E%3Cstop offset='100%25' stop-color='%23020617'/%3E%3C/radialGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='38' fill='url(%23g)'/%3E%3Ccircle cx='90' cy='90' r='64' fill='none' stroke='%2338bdf8' stroke-width='2.5' stroke-opacity='0.35'/%3E%3Ccircle cx='90' cy='90' r='42' fill='none' stroke='%2338bdf8' stroke-width='2' stroke-opacity='0.5'/%3E%3Cpath d='M90 90 L142 52' stroke='%2334d399' stroke-width='4' stroke-linecap='round'/%3E%3Cpath d='M90 46 L112 88 L90 78 L68 88 Z' fill='%2338bdf8'/%3E%3Cpath d='M90 82 L106 118 L90 110 L74 118 Z' fill='%23e0f2fe'/%3E%3Ccircle cx='126' cy='62' r='6' fill='%23ef4444'/%3E%3C/svg%3E">  
<title>منظومة صقر | HUD والرادار 2D</title>  
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.20.0"></script>  
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd@2.2.3"></script>  
<style>  
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }  
  :root {  
    --hud-accent: #38bdf8;  
    --hud-grid: rgba(56, 189, 248, 0.28);  
    --hud-text: #e0f2fe;  
    --video-filter: none;  
  }  
  body.theme-green {  
    --hud-accent: #34d399;  
    --hud-grid: rgba(52, 211, 153, 0.34);  
    --hud-text: #d1fae5;  
    --video-filter: grayscale(100%) sepia(100%) hue-rotate(85deg) saturate(260%) brightness(0.88) contrast(1.18);  
  }  
  body.theme-night {  
    --hud-accent: #f87171;  
    --hud-grid: rgba(248, 113, 113, 0.34);  
    --hud-text: #fee2e2;  
    --video-filter: grayscale(100%) sepia(100%) hue-rotate(318deg) saturate(310%) brightness(0.82) contrast(1.25);  
  }  
  body.theme-edge {  
    --hud-accent: #fbbf24;  
    --hud-grid: rgba(251, 191, 36, 0.38);  
    --hud-text: #fef3c7;  
    --video-filter: contrast(1.75) brightness(0.92) saturate(1.45);  
  }  
  
  body {  
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;  
    background: radial-gradient(circle at top, #0f172a, #020617);  
    color: #f8fafc;  
    margin: 0;  
    padding: 12px 14px 88px;  
    text-align: center;  
    min-height: 100vh;  
  }  
  
  .container { max-width: 820px; margin: auto; }  
  .header {  
    background: linear-gradient(135deg, #0f172a, #1e293b);  
    border: 1px solid #334155;  
    border-radius: 16px;  
    padding: 10px 16px;  
    margin-bottom: 10px;  
    user-select: none;  
  }  
  .header h1 {  
    margin: 0;  
    font-size: 1.38rem;  
    color: var(--hud-accent);  
    cursor: pointer;  
    transition: color 0.2s;  
  }  
  .header p {  
    margin: 3px 0 0;  
    font-size: 0.82rem;  
    color: #94a3b8;  
  }  
  
  .top-meta {  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    gap: 8px;  
    flex-wrap: wrap;  
    background: #0f172a;  
    border: 1px solid #1e293b;  
    border-radius: 12px;  
    padding: 8px 14px;  
    margin-bottom: 10px;  
    font-size: 0.83rem;  
    color: #cbd5e1;  
  }  
  .badge {  
    padding: 3px 10px;  
    border-radius: 999px;  
    font-weight: bold;  
    font-size: 0.77rem;  
    background: #1e293b;  
    color: var(--hud-accent);  
  }  
  .badge.warn-badge { background: #b45309; color: #fef3c7; }  
  .badge.crit-badge { background: #dc2626; color: #fee2e2; }  
  .badge.tg-badge { background: #0284c7; color: #e0f2fe; }  
  .badge.gps-ok { background: #166534; color: #dcfce7; }  
  .badge.gps-off { background: #334155; color: #cbd5e1; }  
  
  .tab-view { display: none; animation: fadeIn 0.18s ease; }  
  .tab-view.active { display: block; }  
  @keyframes fadeIn {  
    from { opacity: 0.5; transform: translateY(3px); }  
    to { opacity: 1; transform: translateY(0); }  
  }  
  
  /* HUD Video Frame */  
  .video-wrap {  
    position: relative;  
    border-radius: 16px;  
    overflow: hidden;  
    border: 2px solid #334155;  
    background: #000;  
    min-height: 230px;  
    transition: border-color 0.2s, box-shadow 0.2s;  
  }  
  .video-wrap.danger {  
    border-color: #ef4444;  
    box-shadow: 0 0 24px rgba(239, 68, 68, 0.55);  
  }  
  .video-wrap.warning {  
    border-color: #f59e0b;  
    box-shadow: 0 0 18px rgba(245, 158, 11, 0.38);  
  }  
  video {  
    width: 100%;  
    display: block;  
    filter: var(--video-filter);  
    transform-origin: center center;  
    transition: filter 0.25s ease, transform 0.2s ease;  
  }  
  canvas#canvas {  
    position: absolute;  
    top: 0;  
    left: 0;  
    width: 100%;  
    height: 100%;  
    pointer-events: none;  
    transform-origin: center center;  
    transition: transform 0.2s ease;  
  }  
  
  /* HUD Tactical Overlay Elements */  
  .hud-telemetry-top {  
    position: absolute;  
    top: 8px;  
    left: 10px;  
    right: 10px;  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    gap: 6px;  
    flex-wrap: wrap;  
    pointer-events: none;  
    z-index: 5;  
  }  
  .hud-top-actions {  
    display: flex;  
    gap: 6px;  
    pointer-events: auto;  
  }  
  .hud-pill {  
    background: rgba(2, 6, 23, 0.72);  
    border: 1px solid var(--hud-grid);  
    color: var(--hud-text);  
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;  
    font-size: 0.72rem;  
    font-weight: 700;  
    padding: 4px 8px;  
    border-radius: 7px;  
    backdrop-filter: blur(4px);  
    -webkit-backdrop-filter: blur(4px);  
  }  
  .hud-mode-btn {  
    pointer-events: auto;  
    background: rgba(2, 6, 23, 0.84);  
    border: 1px solid var(--hud-accent);  
    color: var(--hud-accent);  
    font-size: 0.73rem;  
    font-weight: bold;  
    padding: 5px 9px;  
    border-radius: 8px;  
    cursor: pointer;  
  }  
  
  .hud-telemetry-bottom {  
    position: absolute;  
    bottom: 8px;  
    left: 10px;  
    right: 10px;  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    gap: 6px;  
    flex-wrap: wrap;  
    pointer-events: none;  
    z-index: 5;  
  }  
  
  .status {  
    margin: 10px 0;  
    padding: 12px;  
    border-radius: 12px;  
    font-size: 1rem;  
    font-weight: bold;  
    background: #1e293b;  
    border: 1px solid #334155;  
  }  
  .status.alert {  
    background: #dc2626;  
    border-color: #fca5a5;  
    animation: pulse 0.65s infinite;  
  }  
  .status.warning {  
    background: #b45309;  
    border-color: #fcd34d;  
  }  
  @keyframes pulse {  
    0%, 100% { opacity: 1; }  
    50% { opacity: 0.68; }  
  }  
  
  .controls {  
    display: grid;  
    grid-template-columns: repeat(2, 1fr);  
    gap: 8px;  
    margin-bottom: 10px;  
  }  
  @media (min-width: 640px) {  
    .controls { grid-template-columns: repeat(4, 1fr); }  
  }  
  button {  
    padding: 13px 10px;  
    border: none;  
    border-radius: 11px;  
    font-size: 0.9rem;  
    font-weight: bold;  
    cursor: pointer;  
    background: #2563eb;  
    color: #fff;  
  }  
  button.stop-state { background: #dc2626; }  
  button.sec { background: #334155; }  
  button.warn { background: #b45309; }  
  button.export { background: #0f766e; }  
  button.tg-btn { background: #0284c7; }  
  
  /* Simulation View Styling */  
  .sim-stage {  
    background: radial-gradient(circle at top, #0c2238, #020617 78%);  
    border: 2px solid #1e3a5f;  
    border-radius: 16px;  
    padding: 12px;  
    margin-bottom: 10px;  
  }  
  .sim-stage-head {  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    gap: 8px;  
    flex-wrap: wrap;  
    margin-bottom: 8px;  
  }  
  .sim-stage-head strong {  
    color: var(--hud-accent);  
    font-size: 0.95rem;  
  }  
  canvas#simCanvas {  
    width: 100%;  
    max-width: 680px;  
    height: auto;  
    display: block;  
    margin: auto;  
    border-radius: 12px;  
    background: rgba(2, 6, 23, 0.65);  
    border: 1px solid rgba(56, 189, 248, 0.22);  
  }  
  .sim-readout-grid {  
    display: grid;  
    grid-template-columns: repeat(2, 1fr);  
    gap: 8px;  
    margin-top: 10px;  
  }  
  @media (min-width: 540px) {  
    .sim-readout-grid { grid-template-columns: repeat(4, 1fr); }  
  }  
  .sim-cell {  
    background: #0f172a;  
    border: 1px solid #1e293b;  
    border-radius: 10px;  
    padding: 8px 6px;  
    text-align: center;  
  }  
  .sim-cell span { display: block; font-size: 0.74rem; color: #94a3b8; }  
  .sim-cell strong { font-size: 0.96rem; color: var(--hud-accent); font-family: ui-monospace, SFMono-Regular, monospace; }  
  
  .sim-dpad-grid {  
    display: grid;  
    grid-template-columns: repeat(3, 1fr);  
    gap: 8px;  
    max-width: 340px;  
    margin: 10px auto;  
  }  
  .dpad-btn {  
    padding: 12px 10px;  
    font-size: 0.88rem;  
    background: #1e293b;  
    border: 1px solid #334155;  
    color: #f8fafc;  
    border-radius: 10px;  
  }  
  .dpad-btn:active {  
    background: #0284c7;  
  }  
  .dpad-center {  
    background: #0f766e;  
    border-color: #14b8a6;  
  }  
  .sim-actions-row {  
    display: flex;  
    justify-content: center;  
    gap: 8px;  
    flex-wrap: wrap;  
    margin-top: 8px;  
  }  
  .telemetry-out-box {  
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;  
    font-size: 0.78rem;  
    color: #34d399;  
    background: #020617;  
    border: 1px solid #1e293b;  
    border-radius: 9px;  
    padding: 9px 12px;  
    direction: ltr;  
    text-align: left;  
    margin-top: 10px;  
  }  
  
  .panel {  
    background: #0f172a;  
    border: 1px solid #1e293b;  
    border-radius: 14px;  
    padding: 13px 14px;  
    margin-bottom: 10px;  
    text-align: start;  
  }  
  .hidden-panel { display: none; }  
  .slider-row {  
    display: flex;  
    align-items: center;  
    justify-content: space-between;  
    gap: 10px;  
    font-size: 0.92rem;  
  }  
  input[type="range"] { flex: 1; accent-color: #38bdf8; }  
  
  .setting-row {  
    display: flex;  
    align-items: center;  
    justify-content: space-between;  
    gap: 12px;  
  }  
  .setting-info strong {  
    display: block;  
    font-size: 0.94rem;  
    color: #f8fafc;  
  }  
  .setting-info span {  
    display: block;  
    font-size: 0.8rem;  
    color: #94a3b8;  
    margin-top: 2px;  
  }  
  .toggle-pill {  
    min-width: 110px;  
    padding: 9px 14px;  
    border-radius: 999px;  
    font-size: 0.84rem;  
    background: #166534;  
    color: #dcfce7;  
  }  
  .toggle-pill.off {  
    background: #334155;  
    color: #cbd5e1;  
  }  
  .lang-pill {  
    min-width: 110px;  
    padding: 9px 14px;  
    border-radius: 999px;  
    font-size: 0.84rem;  
    background: #0284c7;  
    color: #e0f2fe;  
  }  
  
  /* Radar 2D Styling */  
  .radar-box {  
    background: radial-gradient(circle at bottom, #06281e, #020617 75%);  
    border: 2px solid #065f46;  
    border-radius: 16px;  
    padding: 12px;  
    margin-bottom: 10px;  
  }  
  canvas#radarCanvas {  
    width: 100%;  
    max-width: 560px;  
    height: auto;  
    display: block;  
    margin: auto;  
  }  
  .radar-readout {  
    display: grid;  
    grid-template-columns: repeat(2, 1fr);  
    gap: 8px;  
    margin-top: 10px;  
  }  
  @media (min-width: 540px) {  
    .radar-readout { grid-template-columns: repeat(4, 1fr); }  
  }  
  .radar-cell {  
    background: #0f172a;  
    border: 1px solid #1e293b;  
    border-radius: 10px;  
    padding: 8px 6px;  
    text-align: center;  
  }  
  .radar-cell span { display: block; font-size: 0.74rem; color: #94a3b8; }  
  .radar-cell strong { font-size: 0.96rem; color: #34d399; }  
  
  .tg-grid {  
    display: grid;  
    grid-template-columns: 1fr 1fr;  
    gap: 8px;  
    margin-top: 8px;  
  }  
  @media (max-width: 520px) {  
    .tg-grid { grid-template-columns: 1fr; }  
  }  
  .tg-input {  
    width: 100%;  
    padding: 9px 11px;  
    border-radius: 9px;  
    border: 1px solid #334155;  
    background: #020617;  
    color: #f8fafc;  
    font-size: 0.85rem;  
    direction: ltr;  
    text-align: left;  
  }  
  .tg-status {  
    margin-top: 8px;  
    font-size: 0.82rem;  
    color: #94a3b8;  
  }  
  .sub-divider {  
    border: 0;  
    border-top: 1px solid #1e293b;  
    margin: 12px 0;  
  }  
  
  .stats {  
    display: grid;  
    grid-template-columns: repeat(3, 1fr);  
    gap: 8px;  
    margin-bottom: 10px;  
  }  
  .stat-card {  
    background: #1e293b;  
    border: 1px solid #334155;  
    border-radius: 12px;  
    padding: 10px 8px;  
    text-align: center;  
  }  
  .stat-card span { display: block; font-size: 0.76rem; color: #94a3b8; }  
  .stat-card strong { font-size: 1.2rem; color: #f8fafc; }  
  
  .summary-brief {  
    font-size: 0.86rem;  
    color: #cbd5e1;  
    line-height: 1.65;  
  }  
  
  .section-head {  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    gap: 8px;  
    flex-wrap: wrap;  
    margin-bottom: 8px;  
    font-size: 0.92rem;  
    color: #e2e8f0;  
  }  
  .btn-group { display: flex; gap: 6px; flex-wrap: wrap; }  
  .btn-group button { padding: 7px 11px; font-size: 0.8rem; }  
  
  ul#logList {  
    list-style: none;  
    padding: 0;  
    margin: 0;  
    font-size: 0.85rem;  
    color: #cbd5e1;  
  }  
  ul#logList li {  
    display: flex;  
    align-items: center;  
    justify-content: space-between;  
    gap: 10px;  
    padding: 9px 0;  
    border-bottom: 1px solid #1e293b;  
  }  
  ul#logList li:last-child { border-bottom: none; }  
  .log-text { flex: 1; line-height: 1.5; }  
  
  /* Bottom Navigation Bar */  
  .bottom-nav {  
    position: fixed;  
    bottom: 0;  
    left: 0;  
    right: 0;  
    background: rgba(15, 23, 42, 0.97);  
    backdrop-filter: blur(10px);  
    -webkit-backdrop-filter: blur(10px);  
    border-top: 1px solid #334155;  
    display: grid;  
    grid-template-columns: repeat(5, 1fr);  
    padding: 6px 6px env(safe-area-inset-bottom, 8px);  
    z-index: 999;  
  }  
  .nav-item {  
    background: transparent;  
    color: #94a3b8;  
    border: none;  
    border-radius: 10px;  
    padding: 6px 2px;  
    font-size: 0.74rem;  
    font-weight: bold;  
    display: flex;  
    flex-direction: column;  
    align-items: center;  
    gap: 3px;  
    cursor: pointer;  
  }  
  .nav-item span.icon { font-size: 1.15rem; }  
  .nav-item.active {  
    color: var(--hud-accent);  
    background: rgba(56, 189, 248, 0.14);  
  }  
</style>  
</head>  
<body>  
<div class="container">  
  <div class="header">  
    <h1 id="brandTitle" onclick="handleTitleTap()">🦅 منظومة صقر</h1>  
    <p id="brandSubtitle">شاشة العمليات HUD والتتبع المستمر والرادار 2D</p>  
  </div>  
  
  <div class="top-meta">  
    <span><span id="lblSession">الجلسة:</span> <strong id="sessionTimer">00:00</strong></span>  
    <span><span id="lblLocation">الموقع:</span> <span id="gpsBadge" class="badge gps-off">غير مفعّل</span></span>  
    <span><span id="lblState">الحالة:</span> <span id="threatBadge" class="badge">آمن</span></span>  
  </div>  
  
  <!-- تبويب 1: الرصد الحي (HUD) -->  
  <section id="tab-live" class="tab-view active">  
    <div id="videoWrap" class="video-wrap">  
      <div class="hud-telemetry-top">  
        <span id="hudFpsPill" class="hud-pill" dir="ltr">FPS: -- | IDLE</span>  
        <span id="hudTracksPill" class="hud-pill" dir="ltr">TRACKS: 0 | SCAN: 0</span>  
        <div class="hud-top-actions">  
          <button id="hudZoomBtn" class="hud-mode-btn" onclick="cycleHudZoom()">ZOOM: 1x</button>  
          <button id="hudThemeBtn" class="hud-mode-btn" onclick="cycleHudTheme()">HUD: عادي</button>  
        </div>  
      </div>  
  
      <video id="video" autoplay playsinline muted></video>  
      <canvas id="canvas"></canvas>  
  
      <div class="hud-telemetry-bottom">  
        <span id="hudBearingPill" class="hud-pill" dir="ltr">AZ: 090° | EL: 00°</span>  
        <span id="hudGyroPill" class="hud-pill" dir="ltr">GYRO: OFF</span>  
        <span id="hudWakePill" class="hud-pill" dir="ltr">WAKE: OFF</span>  
      </div>  
    </div>  
  
    <div id="status" class="status">اضغط "تشغيل المنظومة" لبدء الرصد</div>  
  
    <div class="controls">  
      <button id="powerBtn" onclick="toggleSystem()">تشغيل المنظومة</button>  
      <button class="sec" onclick="toggleSound()"><span id="lblSound">الصوت:</span> <span id="soundState">مفعّل</span></button>  
      <button id="testAlarmBtn" class="warn" onclick="testAlarm()">اختبار الصوت</button>  
      <button id="switchCamBtn" class="sec" onclick="switchCamera()">تبديل الكاميرا</button>  
    </div>  
  </section>  
  
  <!-- تبويب 2: محاكاة المنصة الميكانيكية -->  
  <section id="tab-sim" class="tab-view">  
    <div class="sim-stage">  
      <div class="sim-stage-head">  
        <strong id="lblSimTitle">🎛️ محاكاة المنصة الميكانيكية (Pan / Tilt)</strong>  
        <div class="btn-group">  
          <button id="trackModeBtn" class="hud-mode-btn" onclick="toggleTrackMode()">التتبع: تلقائي</button>  
          <button id="backHudBtn" class="hud-mode-btn" onclick="backToHudView()">↩ العودة لـ HUD</button>  
        </div>  
      </div>  
  
      <canvas id="simCanvas" width="680" height="270"></canvas>  
  
      <div class="sim-readout-grid">  
        <div class="sim-cell">  
          <span id="lblSimAz">الزاوية الأفقية (AZ)</span>  
          <strong id="simAzVal">090°</strong>  
        </div>  
        <div class="sim-cell">  
          <span id="lblSimEl">زاوية الارتفاع (EL)</span>  
          <strong id="simElVal">00°</strong>  
        </div>  
        <div class="sim-cell">  
          <span id="lblSimMode">وضع القيادة</span>  
          <strong id="simModeVal">AUTO</strong>  
        </div>  
        <div class="sim-cell">  
          <span id="lblSimLock">حالة القفل</span>  
          <strong id="simLockVal">STANDBY</strong>  
        </div>  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblSimCtrlTitle">لوحة التوجيه واختبار الحركة</strong>  
        <span id="lblSimCtrlBadge" class="badge">محاكاة فورية</span>  
      </div>  
  
      <div class="sim-dpad-grid">  
        <div></div>  
        <button id="btnTiltUp" class="dpad-btn" onclick="nudgeTurret(0, 6)">▲ أعلى</button>  
        <div></div>  
        <button id="btnPanLeft" class="dpad-btn" onclick="nudgeTurret(-8, 0)">◀ يسار</button>  
        <button id="btnCenterTurret" class="dpad-btn dpad-center" onclick="centerTurret()">◎ وسط</button>  
        <button id="btnPanRight" class="dpad-btn" onclick="nudgeTurret(8, 0)">يمين ▶</button>  
        <div></div>  
        <button id="btnTiltDown" class="dpad-btn" onclick="nudgeTurret(0, -6)">▼ أسفل</button>  
        <div></div>  
      </div>  
  
      <div class="sim-actions-row">  
        <button id="btnDemoSweep" class="tg-btn" onclick="toggleDemoSweep()">🔄 اختبار مسح كامل</button>  
        <button id="btnSimAlertToggle" class="warn" onclick="toggleSimAlertTest()">🚨 محاكاة إنذار</button>  
      </div>  
  
      <div id="telemetryOutBox" class="telemetry-out-box">  
        OUT: {"mode":"AUTO","az":90,"el":0,"alert":0}  
      </div>  
    </div>  
  </section>  
  
  <!-- تبويب 3: الرادار 2D -->  
  <section id="tab-radar" class="tab-view">  
    <div class="radar-box">  
      <canvas id="radarCanvas" width="560" height="320"></canvas>  
      <div class="radar-readout">  
        <div class="radar-cell">  
          <span id="lblRadarAngle">زاوية المسح</span>  
          <strong id="radarAngleTxt">90°</strong>  
        </div>  
        <div class="radar-cell">  
          <span id="lblRadarRange">القرب النسبي</span>  
          <strong id="radarRangeTxt">—</strong>  
        </div>  
        <div class="radar-cell">  
          <span id="lblRadarSpeed">السرعة النسبية</span>  
          <strong id="radarSpeedTxt">—</strong>  
        </div>  
        <div class="radar-cell">  
          <span id="lblRadarDir">اتجاه العبور</span>  
          <strong id="radarDirTxt">مسح مستمر</strong>  
        </div>  
      </div>  
    </div>  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblRadarInfoTitle">المؤشرات الميدانية والتتبع المستمر</strong>  
        <span id="lblRadarLinkedBadge" class="badge">Target ID + Trail</span>  
      </div>  
      <div id="lblRadarInfoBody" style="font-size: 0.85rem; color: #94a3b8; line-height: 1.65;">  
        • <strong>تتبع الهوية (Target ID):</strong> يُمنح كل هدف معرّفاً ثابتاً (T-1, T-2...) مع خط مسار متدرج يوضح حركته.<br>  
        • <strong>التهدئة الذكية:</strong> يُرسل تنبيه فوري واحد لكل هدف مؤكد دون تكرار مزعج أثناء بقائه في المجال.  
      </div>  
    </div>  
  </section>  
  
  <!-- تبويب 4: ملخص السجل والتقارير -->  
  <section id="tab-logs" class="tab-view">  
    <div class="stats">  
      <div class="stat-card">  
        <span id="lblStatAlerts">⚠️ الأهداف المؤكدة</span>  
        <strong id="alertCount">0</strong>  
      </div>  
      <div class="stat-card">  
        <span id="lblStatPeak">🎯 أعلى ثقة</span>  
        <strong id="peakPctStat">0%</strong>  
      </div>  
      <div class="stat-card">  
        <span id="lblStatStart">🕒 بدء الجلسة</span>  
        <strong id="sessionStartStat">--:--</strong>  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblBriefTitle">ملخص ما حدث في الجلسة</strong>  
        <span id="lblBriefBadge" class="badge">محفوظ محلياً</span>  
      </div>  
      <div id="sessionBriefText" class="summary-brief">  
        لم تبدأ جلسة الرصد بعد. عند التشغيل سيتم تلخيص أهم الأحداث والأهداف هنا بشكل موجز.  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblEventsTitle">سجل الأهداف والأحداث</strong>  
        <div class="btn-group">  
          <button id="exportCsvBtn" class="export" onclick="exportCSV()">تصدير CSV</button>  
          <button id="clearLogsBtn" class="sec" onclick="clearLogs()">مسح السجل</button>  
        </div>  
      </div>  
      <ul id="logList">  
        <li><span class="log-text">بانتظار بدء الرصد...</span></li>  
      </ul>  
    </div>  
  </section>  
  
  <!-- تبويب 5: الإعدادات -->  
  <section id="tab-settings" class="tab-view">  
    <div class="panel">  
      <div class="setting-row">  
        <div class="setting-info">  
          <strong id="lblLangTitle">لغة التطبيق / Language</strong>  
          <span id="lblLangDesc">تبديل لغة الواجهة وشاشة HUD والمحاكاة والرادار بين العربية والإنجليزية</span>  
        </div>  
        <button id="langToggleBtn" class="lang-pill" onclick="toggleLanguage()">English</button>  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="setting-row">  
        <div class="setting-info">  
          <strong id="lblGyroSettingTitle">مستشعرات الحركة والبوصلة (Gyroscope)</strong>  
          <span id="lblGyroSettingDesc">تحديث خط الأفق وزاوية الاتجاه تلقائياً مع ميلان الآيباد</span>  
        </div>  
        <button id="gyroToggleBtn" class="toggle-pill" onclick="toggleGyroSensors()">مفعّل</button>  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="setting-row">  
        <div class="setting-info">  
          <strong id="lblGpsSettingTitle">تحديد الموقع الجغرافي (GPS)</strong>  
          <span id="lblGpsSettingDesc">خيار اختياري لإرفاق الإحداثيات مع الإنذارات وملخص الجلسة</span>  
        </div>  
        <button id="gpsToggleBtn" class="toggle-pill" onclick="toggleLocationSetting()">مفعّل</button>  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="slider-row">  
        <label for="thresholdSlider"><span id="lblSensitivity">حساسية الرصد:</span> <strong id="thresholdVal">45%</strong></label>  
        <input id="thresholdSlider" type="range" min="25" max="85" value="45" oninput="updateThreshold(this.value)">  
      </div>  
      <div id="lblSensitivityDesc" style="margin-top: 8px; font-size: 0.8rem; color: #94a3b8;">  
        يتم استبعاد الطيور والحمام تلقائياً، مع تكييف سرعة الفحص تلقائياً لتقليل حرارة الآيباد في الأوقات الهادئة.  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblAutoReportTitle">القنوات وتوزيع التقارير</strong>  
        <span id="lblAutoReportBadge" class="badge">مفعّل تلقائياً</span>  
      </div>  
      <div id="lblAutoReportDesc" style="font-size: 0.84rem; color: #cbd5e1; line-height: 1.65;">  
        • <strong>القناة السريعة:</strong> ترسل لقطة حية مع نص التنبيه أو الملخص عند تأكيد الهدف أو عند وجود تغيّر فعلي.<br>  
        • <strong>قناة ملخص الجلسة:</strong> ترسل نص الملخص فقط بدون صور عند المغادرة أو كل 5 دقائق دون تكرار لنفس الجلسة.  
      </div>  
    </div>  
  
    <div id="tgPanel" class="panel hidden-panel">  
      <div class="section-head">  
        <div>  
          <strong id="lblChannelTitle">📲 إعدادات القنوات والربط (وضع المالك)</strong>  
          <span id="tgBadge" class="badge tg-badge">مربوط</span>  
        </div>  
        <div class="btn-group">  
          <button id="testChannelBtn" class="tg-btn" onclick="sendAlertTest()">إرسال تجريبي</button>  
          <button class="sec" onclick="toggleAutoAlerts()"><span id="lblAutoSend">الإرسال التلقائي:</span> <span id="tgAutoState">مفعّل</span></button>  
          <button id="hideChannelBtn" class="sec" onclick="hideTgPanel()">إخفاء</button>  
        </div>  
      </div>  
      <div class="tg-grid">  
        <input id="tgToken" class="tg-input" type="password" placeholder="Primary Channel Key" oninput="saveTgConfig()">  
        <input id="tgChatId" class="tg-input" type="text" placeholder="Primary Target ID" oninput="saveTgConfig()">  
      </div>  
  
      <hr class="sub-divider">  
  
      <div class="setting-row" style="margin-bottom: 8px;">  
        <div class="setting-info">  
          <strong id="lblSummaryChannelTitle">📄 قناة ملخص الجلسة (نصي فقط)</strong>  
          <span id="lblSummaryChannelDesc">رابط الويب وعنوان الاستقبال المعتمد لملخصات الجلسة النصية</span>  
        </div>  
        <button id="summaryChannelToggleBtn" class="toggle-pill" onclick="toggleSummaryChannel()">مفعّل</button>  
      </div>  
      <div class="tg-grid">  
        <input id="summaryWebhookInput" class="tg-input" type="url" placeholder="https://..." oninput="saveSummaryConfig()">  
        <input id="summaryTargetInput" class="tg-input" type="text" placeholder="Recipient Address" oninput="saveSummaryConfig()">  
      </div>  
      <div style="margin-top: 8px; display: flex; justify-content: flex-end;">  
        <button id="testSummaryBtn" class="export" style="padding: 7px 12px; font-size: 0.8rem;" onclick="sendSummaryChannelTest()">اختبار ملخص الجلسة</button>  
      </div>  
  
      <hr class="sub-divider">  
  
      <div class="setting-row" style="margin-bottom: 8px;">  
        <div class="setting-info">  
          <strong id="lblHardwareBridgeTitle">🔌 رابط العتاد الخارجي (Wi-Fi / HTTP)</strong>  
          <span id="lblHardwareBridgeDesc">عنوان المتحكم المحلي لاستقبال حزم التوجيه (AZ / EL / Alert)</span>  
        </div>  
        <button id="hwBridgeToggleBtn" class="toggle-pill off" onclick="toggleHardwareBridge()">متوقف</button>  
      </div>  
      <div class="tg-grid">  
        <input id="hwEndpointInput" class="tg-input" type="url" placeholder="http://192.168.4.1/track" oninput="saveHardwareConfig()">  
        <input id="hwRateInput" class="tg-input" type="number" min="100" max="2000" value="250" placeholder="Interval ms (250)" oninput="saveHardwareConfig()">  
      </div>  
  
      <div id="tgStatus" class="tg-status">بيانات القنوات مثبتة (اضغط على العنوان 5 مرات لإظهار أو إخفاء اللوحة).</div>  
    </div>  
  </section>  
</div>  
  
<!-- شريط التنقل السفلي للتطبيق -->  
<nav class="bottom-nav">  
  <button class="nav-item active" data-tab="tab-live" onclick="switchTab('tab-live', this)">  
    <span class="icon">🎯</span>  
    <span id="navLive">HUD الرصد</span>  
  </button>  
  <button class="nav-item" data-tab="tab-sim" onclick="switchTab('tab-sim', this)">  
    <span class="icon">🎛️</span>  
    <span id="navSim">محاكاة</span>  
  </button>  
  <button class="nav-item" data-tab="tab-radar" onclick="switchTab('tab-radar', this)">  
    <span class="icon">📡</span>  
    <span id="navRadar">الرادار 2D</span>  
  </button>  
  <button class="nav-item" data-tab="tab-logs" onclick="switchTab('tab-logs', this)">  
    <span class="icon">📋</span>  
    <span id="navLogs">السجل</span>  
  </button>  
  <button class="nav-item" data-tab="tab-settings" onclick="switchTab('tab-settings', this)">  
    <span class="icon">⚙️</span>  
    <span id="navSettings">الإعدادات</span>  
  </button>  
</nav>  
  
<script>  
  const DEFAULT_CHANNEL_TOKEN = "9159411002:AAFDW33tpQjwZTi54KKjk6tWB-Zik9eWm5A";  
  const DEFAULT_CHANNEL_ID = "1502744090";  
  const DEFAULT_SUMMARY_WEBHOOK = "https://script.google.com/macros/s/AKfycbxpLErzVz06D4QlObOVqaeBkBXicYTNyfV8MOlT_EOx6cQHIlw5758_c8pZ4Aa_KPNCJQ/exec";  
  const DEFAULT_SUMMARY_TARGET = "turkysv25t@gmail.com";  
  
  const REQUIRED_CONFIRM_FRAMES = 3;  
  const MIN_SUMMARY_SECONDS = 15;  
  const PERIODIC_SUMMARY_SECONDS = 300;  
  const TRACK_LOST_TIMEOUT_MS = 1400;  
  const TARGET_ALERT_COOLDOWN_MS = 25000;  
  const STORAGE_KEY = "saqr_session_state_v6";  
  
  const I18N = {  
    ar: {  
      appTitle: "🦅 منظومة صقر",  
      appSubtitle: "شاشة العمليات HUD والتتبع المستمر والرادار 2D",  
      session: "الجلسة:",  
      location: "الموقع:",  
      state: "الحالة:",  
      gpsOff: "متوقف",  
      gpsDisabled: "غير مفعّل",  
      gpsLocating: "جاري التحديد...",  
      gpsActive: "مفعّل",  
      gpsUnavailable: "متعذّر",  
      gpsUnsupported: "غير مدعوم",  
      stateSafe: "آمن",  
      stateStopped: "متوقف",  
      stateWarn: "تحذير",  
      stateCrit: "إنذار مرتفع",  
      statusReady: 'اضغط "تشغيل المنظومة" لبدء الرصد',  
      statusInit: "جاري تهيئة منظومة صقر وتحميل النموذج...",  
      statusActive: "منظومة صقر نشطة — شاشة HUD قيد المراقبة",  
      statusClear: "المجال آمن — الأجواء خالية",  
      statusStopped: 'تم إيقاف المنظومة — اضغط «تشغيل المنظومة» للبدء من جديد',  
      statusVerifying: (id, s, t) => `تتبع الهدف ${id} — جاري تثبيت المسار (${s}/${t})...`,  
      statusCrit: (id, r, sp, p) => `🚨 إنذار مرتفع [${id}]: (${r} / ${sp}) — ثقة ${p}%`,  
      statusWarn: (id, r, sp, p) => `⚠️ تحذير [${id}]: عبور محتمل (${r} / ${sp}) — ثقة ${p}%`,  
      btnStart: "تشغيل المنظومة",  
      btnStop: "إيقاف المنظومة",  
      lblSound: "الصوت:",  
      soundOn: "مفعّل",  
      soundOff: "مكتوم",  
      btnTestAlarm: "اختبار الصوت",  
      btnSwitchCam: "تبديل الكاميرا",  
      hudThemeLabel: (mode) => `HUD: ${mode}`,  
      hudThemes: { normal: "عادي", green: "راداري", night: "ليلي", edge: "حواف" },  
      lblSimTitle: "🎛️ محاكاة المنصة الميكانيكية (Pan / Tilt)",  
      trackModeAuto: "التتبع: تلقائي",  
      trackModeManual: "التتبع: يدوي",  
      btnBackHud: "↩ العودة لـ HUD",  
      lblSimAz: "الزاوية الأفقية (AZ)",  
      lblSimEl: "زاوية الارتفاع (EL)",  
      lblSimMode: "وضع القيادة",  
      lblSimLock: "حالة القفل",  
      simLockStandby: "استعداد",  
      simLockActive: "قفل هدف",  
      simLockManual: "تحكم يدوي",  
      simLockDemo: "مسح استعراضي",  
      lblSimCtrlTitle: "لوحة التوجيه واختبار الحركة",  
      lblSimCtrlBadge: "محاكاة فورية",  
      btnTiltUp: "▲ أعلى",  
      btnPanLeft: "◀ يسار",  
      btnCenterTurret: "◎ وسط",  
      btnPanRight: "يمين ▶",  
      btnTiltDown: "▼ أسفل",  
      btnDemoSweepOn: "⏹ إيقاف المسح",  
      btnDemoSweepOff: "🔄 اختبار مسح كامل",  
      btnSimAlertOn: "🔕 إيقاف محاكاة الإنذار",  
      btnSimAlertOff: "🚨 محاكاة إنذار",  
      simTopLabel: "منظور علوي (PAN / AZ)",  
      simSideLabel: "منظور جانبي (TILT / EL)",  
      lblRadarAngle: "زاوية المسح",  
      lblRadarRange: "القرب النسبي",  
      lblRadarSpeed: "السرعة النسبية",  
      lblRadarDir: "اتجاه العبور",  
      dirScanning: "مسح مستمر",  
      dirR2L: "يمين ← يسار",  
      dirL2R: "يسار ← يمين",  
      dirHover: "ثابت / اقتراب",  
      rangeClose: "قريب جداً",  
      rangeMed: "متوسط",  
      rangeFar: "بعيد",  
      speedFast: "سريع",  
      speedMed: "متوسط",  
      speedSlow: "بطيء / ثابت",  
      lblRadarInfoTitle: "المؤشرات الميدانية والتتبع المستمر",  
      lblRadarLinkedBadge: "Target ID + Trail",  
      lblRadarInfoBody: "• <strong>تتبع الهوية (Target ID):</strong> يُمنح كل هدف معرّفاً ثابتاً (T-1, T-2...) مع خط مسار متدرج يوضح حركته.<br>• <strong>التهدئة الذكية:</strong> يُرسل تنبيه فوري واحد لكل هدف مؤكد دون تكرار مزعج أثناء بقائه في المجال.",  
      lblStatAlerts: "⚠️ الأهداف المؤكدة",  
      lblStatPeak: "🎯 أعلى ثقة",  
      lblStatStart: "🕒 بدء الجلسة",  
      lblBriefTitle: "ملخص ما حدث في الجلسة",  
      lblBriefBadge: "محفوظ محلياً",  
      briefEmpty: "لم تبدأ جلسة الرصد بعد. عند التشغيل سيتم تلخيص أهم الأحداث والأهداف هنا بشكل موجز.",  
      briefNoAlerts: (t, loc) => `بدأت الجلسة الساعة ${t} (${loc}). الأجواء مستقرة ولم يُسجّل أي هدف مؤكد حتى الآن.`,  
      briefWithAlerts: (t, loc, cnt, peak) => `بدأت الجلسة الساعة ${t} (${loc}). تم تتبع وتأكيد ${cnt} هدف طائر، وبلغت أعلى نسبة ثقة ${peak}%.`,  
      briefLocOn: (c) => `في الموقع (${c})`,  
      briefLocOff: "مع إيقاف تحديد الموقع",  
      lblEventsTitle: "سجل الأهداف والأحداث",  
      btnExportCsv: "تصدير CSV",  
      btnClearLogs: "مسح السجل",  
      logWaiting: "بانتظار بدء الرصد...",  
      logEmpty: "لا توجد أحداث مسجلة حالياً.",  
      logCleared: "تم تصفير الملخص والعدادات.",  
      noteStarted: "بدء جلسة الرصد والمراقبة (HUD)",  
      noteStopped: "إيقاف المنظومة وإنهاء المراقبة",  
      levelCrit: "إنذار مرتفع",  
      levelWarn: "تحذير عبور",  
      levelSys: "نظام",  
      summaryAlertTitle: (lvl, id) => `${lvl} [${id}]: هدف طائر مؤكد`,  
      lblLangTitle: "لغة التطبيق / Language",  
      lblLangDesc: "تبديل لغة الواجهة وشاشة HUD والمحاكاة والرادار بين العربية والإنجليزية",  
      langBtnText: "English",  
      lblGyroSettingTitle: "مستشعرات الحركة والبوصلة (Gyroscope)",  
      lblGyroSettingDesc: "تحديث خط الأفق وزاوية الاتجاه تلقائياً مع ميلان الآيباد وتصفية اهتزاز اليد",  
      lblGpsSettingTitle: "تحديد الموقع الجغرافي (GPS)",  
      lblGpsSettingDesc: "خيار اختياري لإرفاق الإحداثيات مع الإنذارات وملخص الجلسة",  
      gpsBtnOn: "مفعّل",  
      gpsBtnOff: "متوقف",  
      lblSensitivity: "حساسية الرصد:",  
      lblSensitivityDesc: "يتم استبعاد الطيور والحمام تلقائياً، مع استشعار الحركة الدقيقة وتكييف سرعة الفحص لتقليل حرارة الآيباد.",  
      lblAutoReportTitle: "القنوات وتوزيع التقارير",  
      lblAutoReportBadge: "مفعّل تلقائياً",  
      lblAutoReportDesc: "• <strong>القناة السريعة:</strong> ترسل لقطة حية مع نص التنبيه أو الملخص عند تأكيد الهدف أو عند وجود تغيّر فعلي.<br>• <strong>قناة ملخص الجلسة:</strong> ترسل نص الملخص فقط بدون صور عند المغادرة أو كل 5 دقائق دون تكرار لنفس الجلسة.",  
      lblChannelTitle: "📲 إعدادات القنوات والربط (وضع المالك)",  
      badgeLinked: "مربوط",  
      badgeIncomplete: "غير مكتمل",  
      badgeConnected: "متصل ويعمل",  
      btnTestChannel: "إرسال تجريبي",  
      lblAutoSend: "الإرسال التلقائي:",  
      btnHideChannel: "إخفاء",  
      lblSummaryChannelTitle: "📄 قناة ملخص الجلسة (نصي فقط)",  
      lblSummaryChannelDesc: "رابط الويب وعنوان الاستقبال المعتمد لملخصات الجلسة النصية",  
      btnTestSummary: "اختبار ملخص الجلسة",  
      lblHardwareBridgeTitle: "🔌 رابط العتاد الخارجي (Wi-Fi / HTTP)",  
      lblHardwareBridgeDesc: "عنوان المتحكم المحلي لاستقبال حزم التوجيه (AZ / EL / Alert)",  
      channelStatusDefault: "بيانات القنوات مثبتة (اضغط على العنوان 5 مرات لإظهار أو إخفاء اللوحة).",  
      channelSentMsg: (t) => `✅ تم الإرسال إلى القناة السريعة (${t})`,  
      summarySentMsg: (t) => `✅ تم إرسال ملخص الجلسة النصي (${t})`,  
      summaryMissingUrl: "⚠️ أدخل رابط الويب الخاص بقناة الملخص أولاً.",  
      channelErr: "❌ تعذّر الاتصال بالشبكة أثناء الإرسال.",  
      navLive: "HUD الرصد",  
      navSim: "محاكاة",  
      navRadar: "الرادار 2D",  
      navLogs: "السجل",  
      navSettings: "الإعدادات",  
      locNotAvailable: "غير مفعّل / غير متوفر",  
      mapLabel: "الخريطة:",  
      msgTest: (loc, t) => `🦅 منظومة صقر:\nتم ربط القناة السريعة بنجاح (لقطة + نص)!\nالموقع: ${loc}\nالوقت: ${t}`,  
      msgAlert: (id, pct, r, sp, loc, t) => `🚨 إنذار مرتفع [${id}] — منظومة صقر\n• معرّف الهدف: ${id}\n• نسبة الثقة: ${pct}%\n• التقدير الميداني: ${r} (${sp})\n• الموقع: ${loc}\n• الوقت: ${t}`,  
      msgSummary: (reason, dur, cnt, peak, loc, t) =>  
        `📊 ملخص جلسة (${reason}) — منظومة صقر\n• مدة الجلسة: ${dur}\n• الأهداف المؤكدة: ${cnt}\n• أعلى نسبة ثقة: ${peak}\n• الموقع: ${loc}\n• الوقت: ${t}`,  
      reasonExit: "إنهاء / مغادرة الجلسة",  
      reasonPeriodic: "ملخص دوري 5 دقائق",  
      noneText: "لا يوجد"  
    },  
    en: {  
      appTitle: "🦅 Saqr System",  
      appSubtitle: "Tactical HUD, Persistent Tracking & 2D Radar",  
      session: "Session:",  
      location: "Location:",  
      state: "Status:",  
      gpsOff: "Off",  
      gpsDisabled: "Disabled",  
      gpsLocating: "Locating...",  
      gpsActive: "Active",  
      gpsUnavailable: "Unavailable",  
      gpsUnsupported: "Unsupported",  
      stateSafe: "Clear",  
      stateStopped: "Stopped",  
      stateWarn: "Warning",  
      stateCrit: "High Alert",  
      statusReady: 'Tap "Start System" to begin monitoring',  
      statusInit: "Initializing Saqr System & loading detection model...",  
      statusActive: "Saqr System Active — Tactical HUD Surveillance",  
      statusClear: "Airspace Clear — No Threats Detected",  
      statusStopped: 'System Stopped — Tap "Start System" to resume',  
      statusVerifying: (id, s, t) => `Tracking ${id} — Locking trajectory (${s}/${t})...`,  
      statusCrit: (id, r, sp, p) => `🚨 HIGH ALERT [${id}]: (${r} / ${sp}) — Conf. ${p}%`,  
      statusWarn: (id, r, sp, p) => `⚠️ WARNING [${id}]: Possible Target (${r} / ${sp}) — Conf. ${p}%`,  
      btnStart: "Start System",  
      btnStop: "Stop System",  
      lblSound: "Audio:",  
      soundOn: "On",  
      soundOff: "Muted",  
      btnTestAlarm: "Test Tone",  
      btnSwitchCam: "Switch Camera",  
      hudThemeLabel: (mode) => `HUD: ${mode}`,  
      hudThemes: { normal: "STD", green: "NVG", night: "RED", edge: "EDGE" },  
      lblSimTitle: "🎛️ Mechanical Turret Simulation (Pan / Tilt)",  
      trackModeAuto: "Track: AUTO",  
      trackModeManual: "Track: MANUAL",  
      btnBackHud: "↩ Back to HUD",  
      lblSimAz: "Azimuth Angle (AZ)",  
      lblSimEl: "Elevation Angle (EL)",  
      lblSimMode: "Drive Mode",  
      lblSimLock: "Lock Status",  
      simLockStandby: "STANDBY",  
      simLockActive: "LOCKED",  
      simLockManual: "MANUAL",  
      simLockDemo: "DEMO SWEEP",  
      lblSimCtrlTitle: "Steering & Motion Test Console",  
      lblSimCtrlBadge: "Live Simulation",  
      btnTiltUp: "▲ Up",  
      btnPanLeft: "◀ Left",  
      btnCenterTurret: "◎ Center",  
      btnPanRight: "Right ▶",  
      btnTiltDown: "▼ Down",  
      btnDemoSweepOn: "⏹ Stop Sweep",  
      btnDemoSweepOff: "🔄 Test Full Sweep",  
      btnSimAlertOn: "🔕 Stop Alert Sim",  
      btnSimAlertOff: "🚨 Simulate Alert",  
      simTopLabel: "TOP VIEW (PAN / AZ)",  
      simSideLabel: "SIDE VIEW (TILT / EL)",  
      lblRadarAngle: "Sweep Angle",  
      lblRadarRange: "Est. Proximity",  
      lblRadarSpeed: "Rel. Speed",  
      lblRadarDir: "Crossing Dir",  
      dirScanning: "Scanning",  
      dirR2L: "Right → Left",  
      dirL2R: "Left → Right",  
      dirHover: "Hover / Approach",  
      rangeClose: "Very Close",  
      rangeMed: "Medium",  
      rangeFar: "Far",  
      speedFast: "Fast",  
      speedMed: "Moderate",  
      speedSlow: "Slow / Hover",  
      lblRadarInfoTitle: "Field Telemetry & Persistent Tracking",  
      lblRadarLinkedBadge: "Target ID + Trail",  
      lblRadarInfoBody: "• <strong>Target ID Tracking:</strong> Each target keeps a persistent ID (T-1, T-2...) with a fading trajectory trail.<br>• <strong>Smart Cooldown:</strong> Dispatches one instant alert per confirmed target without repetitive spam.",  
      lblStatAlerts: "⚠️ Confirmed Targets",  
      lblStatPeak: "🎯 Peak Conf.",  
      lblStatStart: "🕒 Start Time",  
      lblBriefTitle: "Session Summary",  
      lblBriefBadge: "Saved Locally",  
      briefEmpty: "Monitoring session has not started yet. Key events and targets will be summarized here once active.",  
      briefNoAlerts: (t, loc) => `Session started at ${t} (${loc}). Airspace remains clear with zero confirmed targets so far.`,  
      briefWithAlerts: (t, loc, cnt, peak) => `Session started at ${t} (${loc}). Tracked and confirmed ${cnt} aerial target(s), reaching a peak confidence of ${peak}%.`,  
      briefLocOn: (c) => `at (${c})`,  
      briefLocOff: "with GPS disabled",  
      lblEventsTitle: "Target & Event Log",  
      btnExportCsv: "Export CSV",  
      btnClearLogs: "Clear Log",  
      logWaiting: "Waiting to start monitoring...",  
      logEmpty: "No events recorded yet.",  
      logCleared: "Summary log and counters cleared.",  
      noteStarted: "Monitoring session started (HUD)",  
      noteStopped: "System stopped & surveillance ended",  
      levelCrit: "High Alert",  
      levelWarn: "Crossing Warning",  
      levelSys: "System",  
      summaryAlertTitle: (lvl, id) => `${lvl} [${id}]: Confirmed aerial target`,  
      lblLangTitle: "App Language / لغة التطبيق",  
      lblLangDesc: "Switch UI, HUD, simulation, and 2D radar between Arabic and English",  
      langBtnText: "العربية",  
      lblGyroSettingTitle: "Motion & Compass Sensors (Gyroscope)",  
      lblGyroSettingDesc: "Update artificial horizon, heading, and filter hand-shake motion",  
      lblGpsSettingTitle: "GPS Location Tracking",  
      lblGpsSettingDesc: "Optional toggle to attach coordinates to alerts and session summaries",  
      gpsBtnOn: "Enabled",  
      gpsBtnOff: "Disabled",  
      lblSensitivity: "Detection Sensitivity:",  
      lblSensitivityDesc: "Birds are automatically excluded, with fine motion sensing and adaptive FPS to reduce iPad heat.",  
      lblAutoReportTitle: "Channels & Report Routing",  
      lblAutoReportBadge: "Auto-Enabled",  
      lblAutoReportDesc: "• <strong>Fast Channel:</strong> Dispatches a live snapshot with alert or summary text upon target confirmation or real changes.<br>• <strong>Session Summary Channel:</strong> Dispatches text-only summaries on exit or every 5 minutes without redundant repeats.",  
      lblChannelTitle: "📲 Channel & Link Settings (Owner Mode)",  
      badgeLinked: "Linked",  
      badgeIncomplete: "Incomplete",  
      badgeConnected: "Connected",  
      btnTestChannel: "Send Test",  
      lblAutoSend: "Auto-Dispatch:",  
      btnHideChannel: "Hide",  
      lblSummaryChannelTitle: "📄 Session Summary Channel (Text Only)",  
      lblSummaryChannelDesc: "Configured webhook endpoint and recipient for text session summaries",  
      btnTestSummary: "Test Session Summary",  
      lblHardwareBridgeTitle: "🔌 External Hardware Link (Wi-Fi / HTTP)",  
      lblHardwareBridgeDesc: "Local controller endpoint to receive steering packets (AZ / EL / Alert)",  
      channelStatusDefault: "Channel credentials configured (tap title 5 times to show or hide panel).",  
      channelSentMsg: (t) => `✅ Dispatched to fast channel (${t})`,  
      summarySentMsg: (t) => `✅ Text summary dispatched (${t})`,  
      summaryMissingUrl: "⚠️ Enter the summary webhook URL first.",  
      channelErr: "❌ Network error while dispatching.",  
      navLive: "HUD Live",  
      navSim: "Simulate",  
      navRadar: "2D Radar",  
      navLogs: "Summary",  
      navSettings: "Settings",  
      locNotAvailable: "Disabled / Unavailable",  
      mapLabel: "Map:",  
      msgTest: (loc, t) => `🦅 Saqr System:\nFast channel linked successfully (Snapshot + Text)!\nLocation: ${loc}\nTime: ${t}`,  
      msgAlert: (id, pct, r, sp, loc, t) => `🚨 HIGH ALERT [${id}] — Saqr System\n• Target ID: ${id}\n• Confidence: ${pct}%\n• Field Estimate: ${r} (${sp})\n• Location: ${loc}\n• Time: ${t}`,  
      msgSummary: (reason, dur, cnt, peak, loc, t) =>  
        `📊 Session Summary (${reason}) — Saqr System\n• Duration: ${dur}\n• Confirmed Targets: ${cnt}\n• Peak Confidence: ${peak}\n• Location: ${loc}\n• Time: ${t}`,  
      reasonExit: "Session Exit",  
      reasonPeriodic: "5-Min Periodic Summary",  
      noneText: "None"  
    }  
  };  
  
  let currentLang = "ar";  
  let locationEnabled = true;  
  let gyroEnabled = true;  
  let hudTheme = "normal"; // normal | green | night | edge  
  let hudZoomLevel = 1; // 1 | 2 | 3  
  
  // متغيرات حساسات الحركة والبوصلة (Gyroscope & Compass)  
  let devicePitch = 0;  
  let deviceRoll = 0;  
  let deviceHeading = null;  
  let gyroActive = false;  
  let lastGyroMotionAt = 0;  
  let prevBeta = null;  
  let prevGamma = null;  
  
  // متغيرات التوجيه والمحاكاة وجاهزية الربط الخارجي (Pan / Tilt)  
  let turretMode = "AUTO"; // AUTO | MANUAL  
  let manualAz = 90;  
  let manualEl = 0;  
  let activeTurretAz = 90;  
  let activeTurretEl = 0;  
  let activeTurretAlert = false;  
  let demoSweepActive = false;  
  let demoSweepDir = 1;  
  let simManualAlert = false;  
  let hwBridgeEnabled = false;  
  let lastHwDispatchAt = 0;  
  
  let model, audioCtx, soundOn = true, facing = "environment", stream;  
  let isSystemRunning = false;  
  let minScore = 0.45;  
  let lastBeepTime = 0;  
  let alertTotal = 0;  
  let maxSessionPct = 0;  
  let sessionSeconds = 0;  
  let sessionStartTimeStr = "";  
  let lastPeriodicSummarySec = 0;  
  let exitSummarySentForSession = false;  
  let lastDispatchedSummarySig = "";  
  let timerIntervalId = null;  
  let tgAutoEnabled = true;  
  let summaryChannelEnabled = true;  
  let titleTapCount = 0;  
  let eventRecords = [];  
  let currentLocation = null;  
  let geoWatchId = null;  
  let wakeLockSentinel = null;  
  
  // محرك التتبع المستمر (Target ID + Trajectory Trail)  
  let trackedTargets = [];  
  let nextTargetSeq = 1;  
  
  // طبقة استشعار الحركة الدقيقة المبكرة (Early Fine-Motion Scan)  
  let fineMotionCandidates = [];  
  let prevMotionFrame = null;  
  const motionSampleCanvas = document.createElement("canvas");  
  motionSampleCanvas.width = 96;  
  motionSampleCanvas.height = 54;  
  const mctx = motionSampleCanvas.getContext("2d", { willReadFrequently: true });  
  
  // متغيرات الأداء التكيفي و Telemetry  
  let smoothedFps = 0;  
  let adaptiveMode = "IDLE";  
  let detectTimerId = null;  
  
  // متغيرات الرادار 2D  
  let radarAngle = 90;  
  let radarStep = 2;  
  
  const video = document.getElementById("video");  
  const canvas = document.getElementById("canvas");  
  const ctx = canvas.getContext("2d");  
  const radarCanvas = document.getElementById("radarCanvas");  
  const rctx = radarCanvas.getContext("2d");  
  const simCanvas = document.getElementById("simCanvas");  
  const sctxSim = simCanvas.getContext("2d");  
  const statusEl = document.getElementById("status");  
  const videoWrap = document.getElementById("videoWrap");  
  const threatBadge = document.getElementById("threatBadge");  
  const gpsBadge = document.getElementById("gpsBadge");  
  const logList = document.getElementById("logList");  
  const timerEl = document.getElementById("sessionTimer");  
  const tgPanel = document.getElementById("tgPanel");  
  const tgTokenInput = document.getElementById("tgToken");  
  const tgChatIdInput = document.getElementById("tgChatId");  
  const summaryWebhookInput = document.getElementById("summaryWebhookInput");  
  const summaryTargetInput = document.getElementById("summaryTargetInput");  
  const hwEndpointInput = document.getElementById("hwEndpointInput");  
  const hwRateInput = document.getElementById("hwRateInput");  
  const tgStatusEl = document.getElementById("tgStatus");  
  const tgBadge = document.getElementById("tgBadge");  
  
  function t() {  
    return I18N[currentLang];  
  }  
  
  function formatTimeNow(includeSeconds = false) {  
    const locale = currentLang === "ar" ? "ar-SA" : "en-US";  
    const opts = includeSeconds  
      ? { hour: "2-digit", minute: "2-digit", second: "2-digit" }  
      : { hour: "2-digit", minute: "2-digit" };  
    return new Date().toLocaleTimeString(locale, opts);  
  }  
  
  function getHudAccentColor() {  
    if (hudTheme === "green") return "#34d399";  
    if (hudTheme === "night") return "#f87171";  
    if (hudTheme === "edge") return "#fbbf24";  
    return "#38bdf8";  
  }  
  
  function backToHudView() {  
    const liveNavBtn = document.querySelector('.nav-item[data-tab="tab-live"]');  
    switchTab("tab-live", liveNavBtn);  
  }  
  
  function cycleHudTheme() {  
    const order = ["normal", "green", "night", "edge"];  
    const nextIdx = (order.indexOf(hudTheme) + 1) % order.length;  
    hudTheme = order[nextIdx];  
    document.body.classList.remove("theme-green", "theme-night", "theme-edge");  
    if (hudTheme === "green") document.body.classList.add("theme-green");  
    if (hudTheme === "night") document.body.classList.add("theme-night");  
    if (hudTheme === "edge") document.body.classList.add("theme-edge");  
    updateHudThemeButton();  
    if (!isSystemRunning) drawIdleHudOverlay();  
  }  
  
  function updateHudThemeButton() {  
    const modeName = t().hudThemes[hudTheme];  
    document.getElementById("hudThemeBtn").textContent = t().hudThemeLabel(modeName);  
  }  
  
  function cycleHudZoom() {  
    hudZoomLevel = hudZoomLevel === 1 ? 2 : (hudZoomLevel === 2 ? 3 : 1);  
    document.getElementById("hudZoomBtn").textContent = `ZOOM: ${hudZoomLevel}x`;  
    applyVideoTransform();  
  }  
  
  function applyVideoTransform() {  
    const mirrorScale = facing === "user" ? -1 : 1;  
    const transformStr = `scaleX(${mirrorScale * hudZoomLevel}) scaleY(${hudZoomLevel})`;  
    video.style.transform = transformStr;  
    canvas.style.transform = transformStr;  
  }  
  
  function handleDeviceOrientation(ev) {  
    if (!gyroEnabled) return;  
    gyroActive = true;  
    const now = Date.now();  
  
    if (typeof ev.beta === "number") {  
      if (prevBeta !== null && Math.abs(ev.beta - prevBeta) > 2.2) {  
        lastGyroMotionAt = now;  
      }  
      prevBeta = ev.beta;  
      devicePitch = Math.max(-45, Math.min(45, Math.round(ev.beta - 65)));  
    }  
    if (typeof ev.gamma === "number") {  
      if (prevGamma !== null && Math.abs(ev.gamma - prevGamma) > 2.2) {  
        lastGyroMotionAt = now;  
      }  
      prevGamma = ev.gamma;  
      deviceRoll = Math.max(-45, Math.min(45, Math.round(ev.gamma)));  
    }  
    if (typeof ev.webkitCompassHeading === "number") {  
      deviceHeading = Math.round(ev.webkitCompassHeading);  
    } else if (typeof ev.alpha === "number") {  
      deviceHeading = Math.round((360 - ev.alpha) % 360);  
    }  
  
    const hdgText = deviceHeading !== null ? `${String(deviceHeading).padStart(3, "0")}°` : "ON";  
    document.getElementById("hudGyroPill").textContent = `GYRO: ${hdgText}`;  
    if (!isSystemRunning) drawIdleHudOverlay();  
  }  
  
  async function initGyroSensors() {  
    if (!gyroEnabled) {  
      document.getElementById("hudGyroPill").textContent = "GYRO: OFF";  
      return;  
    }  
    try {  
      if (typeof DeviceOrientationEvent !== "undefined" && typeof DeviceOrientationEvent.requestPermission === "function") {  
        const perm = await DeviceOrientationEvent.requestPermission();  
        if (perm !== "granted") {  
          document.getElementById("hudGyroPill").textContent = "GYRO: DENIED";  
          return;  
        }  
      }  
      window.addEventListener("deviceorientation", handleDeviceOrientation, true);  
      document.getElementById("hudGyroPill").textContent = "GYRO: RDY";  
    } catch (e) {  
      document.getElementById("hudGyroPill").textContent = "GYRO: N/A";  
    }  
  }  
  
  function toggleGyroSensors() {  
    gyroEnabled = !gyroEnabled;  
    if (gyroEnabled) {  
      initGyroSensors();  
    } else {  
      window.removeEventListener("deviceorientation", handleDeviceOrientation, true);  
      gyroActive = false;  
      devicePitch = 0;  
      deviceRoll = 0;  
      deviceHeading = null;  
      prevBeta = null;  
      prevGamma = null;  
      document.getElementById("hudGyroPill").textContent = "GYRO: OFF";  
      if (!isSystemRunning) drawIdleHudOverlay();  
    }  
    updateGyroUI();  
    persistSessionState();  
  }  
  
  function updateGyroUI() {  
    const btn = document.getElementById("gyroToggleBtn");  
    if (gyroEnabled) {  
      btn.textContent = t().gpsBtnOn;  
      btn.classList.remove("off");  
    } else {  
      btn.textContent = t().gpsBtnOff;  
      btn.classList.add("off");  
    }  
  }  
  
  // استشعار الحركة الدقيقة المبكرة (Early Fine-Motion Scan)  
  function detectFineMotion(now) {  
    if (!video.videoWidth || !video.videoHeight || !canvas.width || !canvas.height) {  
      return [];  
    }  
    if (gyroActive && (now - lastGyroMotionAt < 450)) {  
      prevMotionFrame = null;  
      fineMotionCandidates = [];  
      return [];  
    }  
  
    const mw = motionSampleCanvas.width;  
    const mh = motionSampleCanvas.height;  
    mctx.drawImage(video, 0, 0, mw, mh);  
    const frame = mctx.getImageData(0, 0, mw, mh).data;  
  
    if (!prevMotionFrame) {  
      prevMotionFrame = new Uint8ClampedArray(frame);  
      return [];  
    }  
  
    const cols = 12;  
    const rows = 8;  
    const cellW = mw / cols;  
    const cellH = mh / rows;  
    const activeCells = [];  
  
    for (let r = 0; r < rows; r++) {  
      for (let c = 0; c < cols; c++) {  
        let diffSum = 0;  
        let samples = 0;  
        const x0 = Math.floor(c * cellW);  
        const y0 = Math.floor(r * cellH);  
        const x1 = Math.floor((c + 1) * cellW);  
        const y1 = Math.floor((r + 1) * cellH);  
  
        for (let y = y0; y < y1; y += 2) {  
          for (let x = x0; x < x1; x += 2) {  
            const idx = (y * mw + x) * 4;  
            const lumA = 0.299 * prevMotionFrame[idx] + 0.587 * prevMotionFrame[idx + 1] + 0.114 * prevMotionFrame[idx + 2];  
            const lumB = 0.299 * frame[idx] + 0.587 * frame[idx + 1] + 0.114 * frame[idx + 2];  
            diffSum += Math.abs(lumB - lumA);  
            samples++;  
          }  
        }  
  
        const avgDiff = samples > 0 ? diffSum / samples : 0;  
        if (avgDiff >= 11 && avgDiff <= 58) {  
          activeCells.push({  
            cx: ((c + 0.5) / cols) * canvas.width,  
            cy: ((r + 0.5) / rows) * canvas.height  
          });  
        }  
      }  
    }  
  
    prevMotionFrame.set(frame);  
  
    const updated = [];  
    activeCells.forEach(cell => {  
      let existing = fineMotionCandidates.find(  
        cand => Math.hypot(cell.cx - cand.cx, cell.cy - cand.cy) < Math.max(70, canvas.width * 0.14)  
      );  
      if (existing) {  
        existing.cx = cell.cx;  
        existing.cy = cell.cy;  
        existing.hits += 1;  
        existing.lastSeen = now;  
        updated.push(existing);  
      } else {  
        updated.push({  
          cx: cell.cx,  
          cy: cell.cy,  
          hits: 1,  
          lastSeen: now  
        });  
      }  
    });  
  
    fineMotionCandidates = updated.filter(c => c.hits >= 2 && (now - c.lastSeen < 700));  
    return fineMotionCandidates;  
  }  
  
  // التحكم اليدوي والتلقائي والمحاكاة وجاهزية العتاد الخارجي  
  function toggleTrackMode() {  
    demoSweepActive = false;  
    updateDemoSweepButton();  
    turretMode = turretMode === "AUTO" ? "MANUAL" : "AUTO";  
    updateTrackModeButton();  
    updateTelemetryOut(manualAz, manualEl, simManualAlert, turretMode === "MANUAL" ? "MANUAL" : null);  
  }  
  
  function updateTrackModeButton() {  
    document.getElementById("trackModeBtn").textContent =  
      turretMode === "AUTO" ? t().trackModeAuto : t().trackModeManual;  
  }  
  
  function nudgeTurret(dAz, dEl) {  
    demoSweepActive = false;  
    updateDemoSweepButton();  
    turretMode = "MANUAL";  
    updateTrackModeButton();  
    manualAz = Math.max(15, Math.min(165, manualAz + dAz));  
    manualEl = Math.max(-35, Math.min(35, manualEl + dEl));  
    updateTelemetryOut(manualAz, manualEl, simManualAlert, "MANUAL");  
  }  
  
  function centerTurret() {  
    demoSweepActive = false;  
    updateDemoSweepButton();  
    manualAz = 90;  
    manualEl = 0;  
    updateTelemetryOut(manualAz, manualEl, simManualAlert, turretMode === "AUTO" ? null : "MANUAL");  
  }  
  
  function toggleDemoSweep() {  
    demoSweepActive = !demoSweepActive;  
    if (demoSweepActive) {  
      turretMode = "MANUAL";  
      updateTrackModeButton();  
    }  
    updateDemoSweepButton();  
  }  
  
  function updateDemoSweepButton() {  
    const btn = document.getElementById("btnDemoSweep");  
    if (!btn) return;  
    btn.textContent = demoSweepActive ? t().btnDemoSweepOn : t().btnDemoSweepOff;  
  }  
  
  function toggleSimAlertTest() {  
    simManualAlert = !simManualAlert;  
    const btn = document.getElementById("btnSimAlertToggle");  
    if (btn) {  
      btn.textContent = simManualAlert ? t().btnSimAlertOn : t().btnSimAlertOff;  
    }  
    if (simManualAlert) playAlertTone();  
    updateTelemetryOut(activeTurretAz, activeTurretEl, simManualAlert, turretMode === "MANUAL" ? "MANUAL" : null);  
  }  
  
  function updateTelemetryOut(az, el, isAlert, targetId) {  
    activeTurretAz = Math.round(az);  
    activeTurretEl = Math.round(el);  
    activeTurretAlert = Boolean(isAlert || simManualAlert);  
  
    const payload = {  
      mode: demoSweepActive ? "SWEEP" : turretMode,  
      az: activeTurretAz,  
      el: activeTurretEl,  
      alert: activeTurretAlert ? 1 : 0  
    };  
    if (targetId) payload.id = targetId;  
  
    document.getElementById("telemetryOutBox").textContent = `OUT: ${JSON.stringify(payload)}`;  
    document.getElementById("simAzVal").textContent = `${String(activeTurretAz).padStart(3, "0")}°`;  
    document.getElementById("simElVal").textContent = `${(activeTurretEl >= 0 ? "+" : "")}${String(activeTurretEl).padStart(2, "0")}°`;  
    document.getElementById("simModeVal").textContent = demoSweepActive ? "SWEEP" : turretMode;  
  
    const lockEl = document.getElementById("simLockVal");  
    if (demoSweepActive) {  
      lockEl.textContent = t().simLockDemo;  
      lockEl.style.color = "#38bdf8";  
    } else if (activeTurretAlert) {  
      lockEl.textContent = t().simLockActive;  
      lockEl.style.color = "#ef4444";  
    } else if (turretMode === "MANUAL") {  
      lockEl.textContent = t().simLockManual;  
      lockEl.style.color = "#f59e0b";  
    } else {  
      lockEl.textContent = t().simLockStandby;  
      lockEl.style.color = "#34d399";  
    }  
  
    if (hwBridgeEnabled) {  
      const endpoint = hwEndpointInput.value.trim();  
      const intervalMs = Math.max(100, parseInt(hwRateInput.value, 10) || 250);  
      const now = Date.now();  
      if (endpoint && (now - lastHwDispatchAt >= intervalMs)) {  
        lastHwDispatchAt = now;  
        fetch(endpoint, {  
          method: "POST",  
          mode: "no-cors",  
          headers: { "Content-Type": "application/json" },  
          body: JSON.stringify(payload)  
        }).catch(() => {});  
      }  
    }  
  }  
  
  // رسم محاكي المنصة الميكانيكية (Top-Down Pan + Side Elevation Tilt)  
  function drawTurretSimulation() {  
    if (demoSweepActive) {  
      manualAz += demoSweepDir * 1.4;  
      if (manualAz >= 162) { manualAz = 162; demoSweepDir = -1; }  
      if (manualAz <= 18) { manualAz = 18; demoSweepDir = 1; }  
      manualEl = Math.round(Math.sin((manualAz - 90) * (Math.PI / 180)) * 24);  
      updateTelemetryOut(manualAz, manualEl, simManualAlert, "SWEEP");  
    }  
  
    const w = simCanvas.width;  
    const h = simCanvas.height;  
    sctxSim.clearRect(0, 0, w, h);  
  
    const primaryColor = activeTurretAlert ? "#ef4444" : getHudAccentColor();  
    const glowColor = activeTurretAlert ? "rgba(239, 68, 68, 0.25)" : "rgba(56, 189, 248, 0.18)";  
  
    sctxSim.strokeStyle = "rgba(148, 163, 184, 0.2)";  
    sctxSim.lineWidth = 1;  
    sctxSim.beginPath();  
    sctxSim.moveTo(w / 2, 16);  
    sctxSim.lineTo(w / 2, h - 16);  
    sctxSim.stroke();  
  
    const panCx = w * 0.25;  
    const panCy = h * 0.68;  
    const panR = Math.min(w * 0.21, h * 0.52);  
  
    sctxSim.fillStyle = "#94a3b8";  
    sctxSim.font = "bold 12px sans-serif";  
    sctxSim.textAlign = "center";  
    sctxSim.fillText(t().simTopLabel, panCx, 24);  
  
    sctxSim.strokeStyle = "rgba(148, 163, 184, 0.32)";  
    sctxSim.lineWidth = 2;  
    sctxSim.beginPath();  
    sctxSim.arc(panCx, panCy, panR, Math.PI + (15 * Math.PI / 180), 2 * Math.PI - (15 * Math.PI / 180));  
    sctxSim.stroke();  
  
    [15, 45, 90, 135, 165].forEach(deg => {  
      const rad = Math.PI + (deg * Math.PI / 180);  
      const tx = panCx + Math.cos(rad) * (panR + 12);  
      const ty = panCy + Math.sin(rad) * (panR + 12);  
      sctxSim.fillStyle = "rgba(148, 163, 184, 0.7)";  
      sctxSim.font = "10px monospace";  
      sctxSim.fillText(`${deg}°`, tx, ty);  
    });  
  
    const azRad = Math.PI + (activeTurretAz * Math.PI / 180);  
    sctxSim.fillStyle = glowColor;  
    sctxSim.beginPath();  
    sctxSim.moveTo(panCx, panCy);  
    sctxSim.arc(panCx, panCy, panR * 0.96, azRad - 0.16, azRad + 0.16);  
    sctxSim.closePath();  
    sctxSim.fill();  
  
    const headX = panCx + Math.cos(azRad) * (panR * 0.88);  
    const headY = panCy + Math.sin(azRad) * (panR * 0.88);  
    sctxSim.strokeStyle = primaryColor;  
    sctxSim.lineWidth = 5;  
    sctxSim.lineCap = "round";  
    sctxSim.beginPath();  
    sctxSim.moveTo(panCx, panCy);  
    sctxSim.lineTo(headX, headY);  
    sctxSim.stroke();  
  
    sctxSim.fillStyle = "#0f172a";  
    sctxSim.strokeStyle = primaryColor;  
    sctxSim.lineWidth = 2.5;  
    sctxSim.beginPath();  
    sctxSim.arc(panCx, panCy, 18, 0, Math.PI * 2);  
    sctxSim.fill();  
    sctxSim.stroke();  
  
    const tiltCx = w * 0.62;  
    const tiltCy = h * 0.58;  
    const tiltR = Math.min(w * 0.25, h * 0.44);  
  
    sctxSim.fillStyle = "#94a3b8";  
    sctxSim.font = "bold 12px sans-serif";  
    sctxSim.fillText(t().simSideLabel, w * 0.75, 24);  
  
    sctxSim.strokeStyle = "rgba(148, 163, 184, 0.28)";  
    sctxSim.setLineDash([4, 4]);  
    sctxSim.lineWidth = 1.2;  
    sctxSim.beginPath();  
    sctxSim.moveTo(tiltCx - 16, tiltCy);  
    sctxSim.lineTo(tiltCx + tiltR + 20, tiltCy);  
    sctxSim.stroke();  
    sctxSim.setLineDash([]);  
  
    sctxSim.strokeStyle = "rgba(148, 163, 184, 0.32)";  
    sctxSim.lineWidth = 2;  
    sctxSim.beginPath();  
    sctxSim.arc(tiltCx, tiltCy, tiltR, -35 * Math.PI / 180, 35 * Math.PI / 180);  
    sctxSim.stroke();  
  
    [-30, 0, 30].forEach(elDeg => {  
      const r = -elDeg * Math.PI / 180;  
      const lx = tiltCx + Math.cos(r) * (tiltR + 18);  
      const ly = tiltCy + Math.sin(r) * (tiltR + 18) + 3;  
      sctxSim.fillStyle = "rgba(148, 163, 184, 0.75)";  
      sctxSim.font = "10px monospace";  
      sctxSim.fillText(`${elDeg > 0 ? "+" : ""}${elDeg}°`, lx, ly);  
    });  
  
    const elRad = -activeTurretEl * Math.PI / 180;  
    sctxSim.fillStyle = glowColor;  
    sctxSim.beginPath();  
    sctxSim.moveTo(tiltCx, tiltCy);  
    sctxSim.arc(tiltCx, tiltCy, tiltR * 0.96, elRad - 0.14, elRad + 0.14);  
    sctxSim.closePath();  
    sctxSim.fill();  
  
    sctxSim.fillStyle = "#1e293b";  
    sctxSim.strokeStyle = "#475569";  
    sctxSim.lineWidth = 1.5;  
    sctxSim.fillRect(tiltCx - 22, tiltCy + 14, 44, 28);  
    sctxSim.strokeRect(tiltCx - 22, tiltCy + 14, 44, 28);  
  
    const tipX = tiltCx + Math.cos(elRad) * (tiltR * 0.88);  
    const tipY = tiltCy + Math.sin(elRad) * (tiltR * 0.88);  
    sctxSim.strokeStyle = primaryColor;  
    sctxSim.lineWidth = 6;  
    sctxSim.beginPath();  
    sctxSim.moveTo(tiltCx, tiltCy);  
    sctxSim.lineTo(tipX, tipY);  
    sctxSim.stroke();  
  
    sctxSim.fillStyle = "#0f172a";  
    sctxSim.strokeStyle = primaryColor;  
    sctxSim.lineWidth = 2.5;  
    sctxSim.beginPath();  
    sctxSim.arc(tiltCx, tiltCy, 14, 0, Math.PI * 2);  
    sctxSim.fill();  
    sctxSim.stroke();  
  
    requestAnimationFrame(drawTurretSimulation);  
  }  
  
  function persistSessionState() {  
    try {  
      const payload = {  
        alertTotal,  
        maxSessionPct,  
        sessionSeconds,  
        sessionStartTimeStr,  
        eventRecords: eventRecords.slice(0, 40),  
        currentLang,  
        locationEnabled,  
        gyroEnabled,  
        summaryChannelEnabled,  
        summaryWebhook: summaryWebhookInput.value.trim(),  
        summaryTarget: summaryTargetInput.value.trim(),  
        hwBridgeEnabled,  
        hwEndpoint: hwEndpointInput.value.trim(),  
        hwRate: hwRateInput.value.trim()  
      };  
      localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));  
    } catch (e) {}  
  }  
  
  function restoreSessionState() {  
    summaryWebhookInput.value = DEFAULT_SUMMARY_WEBHOOK;  
    summaryTargetInput.value = DEFAULT_SUMMARY_TARGET;  
    summaryChannelEnabled = true;  
  
    try {  
      const raw = localStorage.getItem(STORAGE_KEY);  
      if (!raw) return;  
      const data = JSON.parse(raw);  
      if (typeof data.alertTotal === "number") alertTotal = data.alertTotal;  
      if (typeof data.maxSessionPct === "number") maxSessionPct = data.maxSessionPct;  
      if (typeof data.sessionSeconds === "number") sessionSeconds = data.sessionSeconds;  
      if (typeof data.sessionStartTimeStr === "string") sessionStartTimeStr = data.sessionStartTimeStr;  
      if (Array.isArray(data.eventRecords)) eventRecords = data.eventRecords;  
      if (data.currentLang === "ar" || data.currentLang === "en") currentLang = data.currentLang;  
      if (typeof data.locationEnabled === "boolean") locationEnabled = data.locationEnabled;  
      if (typeof data.gyroEnabled === "boolean") gyroEnabled = data.gyroEnabled;  
      if (typeof data.summaryChannelEnabled === "boolean") summaryChannelEnabled = data.summaryChannelEnabled;  
      if (typeof data.summaryWebhook === "string" && data.summaryWebhook.trim()) {  
        summaryWebhookInput.value = data.summaryWebhook.trim();  
      }  
      if (typeof data.summaryTarget === "string" && data.summaryTarget.trim()) {  
        summaryTargetInput.value = data.summaryTarget.trim();  
      }  
      if (typeof data.hwBridgeEnabled === "boolean") hwBridgeEnabled = data.hwBridgeEnabled;  
      if (typeof data.hwEndpoint === "string") hwEndpointInput.value = data.hwEndpoint;  
      if (typeof data.hwRate === "string" && data.hwRate) hwRateInput.value = data.hwRate;  
  
      document.getElementById("alertCount").textContent = alertTotal;  
      document.getElementById("peakPctStat").textContent = `${maxSessionPct}%`;  
      if (sessionStartTimeStr) {  
        document.getElementById("sessionStartStat").textContent = sessionStartTimeStr;  
      }  
      const m = String(Math.floor(sessionSeconds / 60)).padStart(2, "0");  
      const s = String(sessionSeconds % 60).padStart(2, "0");  
      timerEl.textContent = `${m}:${s}`;  
    } catch (e) {}  
  }  
  
  async function requestScreenWakeLock() {  
    try {  
      if ("wakeLock" in navigator && !wakeLockSentinel) {  
        wakeLockSentinel = await navigator.wakeLock.request("screen");  
        document.getElementById("hudWakePill").textContent = "WAKE: ON";  
        wakeLockSentinel.addEventListener("release", () => {  
          wakeLockSentinel = null;  
          document.getElementById("hudWakePill").textContent = "WAKE: OFF";  
        });  
      }  
    } catch (e) {  
      document.getElementById("hudWakePill").textContent = "WAKE: N/A";  
    }  
  }  
  
  async function releaseScreenWakeLock() {  
    try {  
      if (wakeLockSentinel) {  
        await wakeLockSentinel.release();  
        wakeLockSentinel = null;  
      }  
    } catch (e) {}  
    document.getElementById("hudWakePill").textContent = "WAKE: OFF";  
  }  
  
  function updatePowerButtonUI() {  
    const btn = document.getElementById("powerBtn");  
    if (isSystemRunning) {  
      btn.textContent = t().btnStop;  
      btn.classList.add("stop-state");  
    } else {  
      btn.textContent = t().btnStart;  
      btn.classList.remove("stop-state");  
    }  
  }  
  
  function updateGpsUI() {  
    const gpsBtn = document.getElementById("gpsToggleBtn");  
    if (!locationEnabled) {  
      gpsBtn.textContent = t().gpsBtnOff;  
      gpsBtn.classList.add("off");  
      gpsBadge.textContent = t().gpsOff;  
      gpsBadge.className = "badge gps-off";  
    } else {  
      gpsBtn.textContent = t().gpsBtnOn;  
      gpsBtn.classList.remove("off");  
      if (currentLocation) {  
        gpsBadge.textContent = t().gpsActive;  
        gpsBadge.className = "badge gps-ok";  
      } else {  
        gpsBadge.textContent = isSystemRunning ? t().gpsLocating : t().gpsDisabled;  
        gpsBadge.className = "badge gps-off";  
      }  
    }  
  }  
  
  function updateSummaryChannelUI() {  
    const btn = document.getElementById("summaryChannelToggleBtn");  
    if (summaryChannelEnabled) {  
      btn.textContent = t().gpsBtnOn;  
      btn.classList.remove("off");  
    } else {  
      btn.textContent = t().gpsBtnOff;  
      btn.classList.add("off");  
    }  
  }  
  
  function updateHardwareBridgeUI() {  
    const btn = document.getElementById("hwBridgeToggleBtn");  
    if (hwBridgeEnabled) {  
      btn.textContent = t().gpsBtnOn;  
      btn.classList.remove("off");  
    } else {  
      btn.textContent = t().gpsBtnOff;  
      btn.classList.add("off");  
    }  
  }  
  
  function applyLanguage() {  
    const dict = t();  
    document.documentElement.lang = currentLang;  
    document.documentElement.dir = currentLang === "ar" ? "rtl" : "ltr";  
    document.title = currentLang === "ar"  
      ? "منظومة صقر | HUD والرادار 2D"  
      : "Saqr System | HUD & 2D Radar";  
  
    document.getElementById("brandTitle").textContent = dict.appTitle;  
    document.getElementById("brandSubtitle").textContent = dict.appSubtitle;  
    document.getElementById("lblSession").textContent = dict.session;  
    document.getElementById("lblLocation").textContent = dict.location;  
    document.getElementById("lblState").textContent = dict.state;  
  
    updatePowerButtonUI();  
    updateHudThemeButton();  
    updateTrackModeButton();  
    updateDemoSweepButton();  
  
    document.getElementById("lblSound").textContent = dict.lblSound;  
    document.getElementById("soundState").textContent = soundOn ? dict.soundOn : dict.soundOff;  
    document.getElementById("testAlarmBtn").textContent = dict.btnTestAlarm;  
    document.getElementById("switchCamBtn").textContent = dict.btnSwitchCam;  
  
    document.getElementById("lblSimTitle").textContent = dict.lblSimTitle;  
    document.getElementById("backHudBtn").textContent = dict.btnBackHud;  
    document.getElementById("lblSimAz").textContent = dict.lblSimAz;  
    document.getElementById("lblSimEl").textContent = dict.lblSimEl;  
    document.getElementById("lblSimMode").textContent = dict.lblSimMode;  
    document.getElementById("lblSimLock").textContent = dict.lblSimLock;  
    document.getElementById("lblSimCtrlTitle").textContent = dict.lblSimCtrlTitle;  
    document.getElementById("lblSimCtrlBadge").textContent = dict.lblSimCtrlBadge;  
    document.getElementById("btnTiltUp").textContent = dict.btnTiltUp;  
    document.getElementById("btnPanLeft").textContent = dict.btnPanLeft;  
    document.getElementById("btnCenterTurret").textContent = dict.btnCenterTurret;  
    document.getElementById("btnPanRight").textContent = dict.btnPanRight;  
    document.getElementById("btnTiltDown").textContent = dict.btnTiltDown;  
    document.getElementById("btnSimAlertToggle").textContent = simManualAlert ? dict.btnSimAlertOn : dict.btnSimAlertOff;  
  
    document.getElementById("lblRadarAngle").textContent = dict.lblRadarAngle;  
    document.getElementById("lblRadarRange").textContent = dict.lblRadarRange;  
    document.getElementById("lblRadarSpeed").textContent = dict.lblRadarSpeed;  
    document.getElementById("lblRadarDir").textContent = dict.lblRadarDir;  
    if (!isSystemRunning || trackedTargets.length === 0) {  
      document.getElementById("radarDirTxt").textContent = dict.dirScanning;  
    }  
    document.getElementById("lblRadarInfoTitle").textContent = dict.lblRadarInfoTitle;  
    document.getElementById("lblRadarLinkedBadge").textContent = dict.lblRadarLinkedBadge;  
    document.getElementById("lblRadarInfoBody").innerHTML = dict.lblRadarInfoBody;  
  
    document.getElementById("lblStatAlerts").textContent = dict.lblStatAlerts;  
    document.getElementById("lblStatPeak").textContent = dict.lblStatPeak;  
    document.getElementById("lblStatStart").textContent = dict.lblStatStart;  
    document.getElementById("lblBriefTitle").textContent = dict.lblBriefTitle;  
    document.getElementById("lblBriefBadge").textContent = dict.lblBriefBadge;  
    document.getElementById("lblEventsTitle").textContent = dict.lblEventsTitle;  
    document.getElementById("exportCsvBtn").textContent = dict.btnExportCsv;  
    document.getElementById("clearLogsBtn").textContent = dict.btnClearLogs;  
  
    document.getElementById("lblLangTitle").textContent = dict.lblLangTitle;  
    document.getElementById("lblLangDesc").textContent = dict.lblLangDesc;  
    document.getElementById("langToggleBtn").textContent = dict.langBtnText;  
    document.getElementById("lblGyroSettingTitle").textContent = dict.lblGyroSettingTitle;  
    document.getElementById("lblGyroSettingDesc").textContent = dict.lblGyroSettingDesc;  
    document.getElementById("lblGpsSettingTitle").textContent = dict.lblGpsSettingTitle;  
    document.getElementById("lblGpsSettingDesc").textContent = dict.lblGpsSettingDesc;  
    document.getElementById("lblSensitivity").textContent = dict.lblSensitivity;  
    document.getElementById("lblSensitivityDesc").textContent = dict.lblSensitivityDesc;  
    document.getElementById("lblAutoReportTitle").textContent = dict.lblAutoReportTitle;  
    document.getElementById("lblAutoReportBadge").textContent = dict.lblAutoReportBadge;  
    document.getElementById("lblAutoReportDesc").innerHTML = dict.lblAutoReportDesc;  
  
    document.getElementById("lblChannelTitle").textContent = dict.lblChannelTitle;  
    document.getElementById("testChannelBtn").textContent = dict.btnTestChannel;  
    document.getElementById("lblAutoSend").textContent = dict.lblAutoSend;  
    document.getElementById("tgAutoState").textContent = tgAutoEnabled ? dict.soundOn : dict.gpsBtnOff;  
    document.getElementById("hideChannelBtn").textContent = dict.btnHideChannel;  
    document.getElementById("lblSummaryChannelTitle").textContent = dict.lblSummaryChannelTitle;  
    document.getElementById("lblSummaryChannelDesc").textContent = dict.lblSummaryChannelDesc;  
    document.getElementById("testSummaryBtn").textContent = dict.btnTestSummary;  
    document.getElementById("lblHardwareBridgeTitle").textContent = dict.lblHardwareBridgeTitle;  
    document.getElementById("lblHardwareBridgeDesc").textContent = dict.lblHardwareBridgeDesc;  
    document.getElementById("tgStatus").textContent = dict.channelStatusDefault;  
    tgBadge.textContent = (tgTokenInput.value.trim() && tgChatIdInput.value.trim()) ? dict.badgeLinked : dict.badgeIncomplete;  
  
    document.getElementById("navLive").textContent = dict.navLive;  
    document.getElementById("navSim").textContent = dict.navSim;  
    document.getElementById("navRadar").textContent = dict.navRadar;  
    document.getElementById("navLogs").textContent = dict.navLogs;  
    document.getElementById("navSettings").textContent = dict.navSettings;  
  
    if (!isSystemRunning) {  
      setThreatLevel("safe", sessionStartTimeStr ? dict.stateStopped : dict.stateSafe, "");  
      statusEl.textContent = sessionStartTimeStr ? dict.statusStopped : dict.statusReady;  
      statusEl.className = "status";  
    }  
  
    updateGyroUI();  
    updateGpsUI();  
    updateSummaryChannelUI();  
    updateHardwareBridgeUI();  
    updateTelemetryOut(activeTurretAz, activeTurretEl, activeTurretAlert, null);  
    updateSessionBrief();  
    renderSummaryLogs();  
    persistSessionState();  
  }  
  
  function toggleLanguage() {  
    currentLang = currentLang === "ar" ? "en" : "ar";  
    applyLanguage();  
  }  
  
  function switchTab(tabId, btnEl) {  
    document.querySelectorAll(".tab-view").forEach(sec => sec.classList.remove("active"));  
    document.querySelectorAll(".nav-item").forEach(btn => btn.classList.remove("active"));  
    const target = document.getElementById(tabId);  
    if (target) target.classList.add("active");  
    if (btnEl) btnEl.classList.add("active");  
  }  
  
  function startLocationTracking() {  
    if (!locationEnabled) {  
      updateGpsUI();  
      return;  
    }  
    if (!("geolocation" in navigator)) {  
      gpsBadge.textContent = t().gpsUnsupported;  
      gpsBadge.className = "badge gps-off";  
      return;  
    }  
    if (geoWatchId !== null) return;  
  
    gpsBadge.textContent = t().gpsLocating;  
    gpsBadge.className = "badge gps-off";  
    geoWatchId = navigator.geolocation.watchPosition(  
      (pos) => {  
        if (!locationEnabled) return;  
        currentLocation = {  
          lat: pos.coords.latitude,  
          lng: pos.coords.longitude,  
          accuracy: Math.round(pos.coords.accuracy || 0)  
        };  
        updateGpsUI();  
        updateSessionBrief();  
      },  
      () => {  
        if (!currentLocation && locationEnabled) {  
          gpsBadge.textContent = t().gpsUnavailable;  
          gpsBadge.className = "badge gps-off";  
        }  
      },  
      { enableHighAccuracy: true, maximumAge: 10000, timeout: 12000 }  
    );  
  }  
  
  function stopLocationTracking() {  
    if (geoWatchId !== null && "geolocation" in navigator) {  
      navigator.geolocation.clearWatch(geoWatchId);  
      geoWatchId = null;  
    }  
    currentLocation = null;  
    updateGpsUI();  
    updateSessionBrief();  
  }  
  
  function toggleLocationSetting() {  
    locationEnabled = !locationEnabled;  
    if (locationEnabled) {  
      updateGpsUI();  
      if (isSystemRunning) startLocationTracking();  
    } else {  
      stopLocationTracking();  
    }  
    persistSessionState();  
  }  
  
  function getLocationText(withLink = true) {  
    if (!locationEnabled || !currentLocation) return t().locNotAvailable;  
    const coords = `${currentLocation.lat.toFixed(5)}, ${currentLocation.lng.toFixed(5)}`;  
    const unit = currentLang === "ar" ? "م" : "m";  
    const acc = currentLocation.accuracy ? ` (±${currentLocation.accuracy}${unit})` : "";  
    if (!withLink) return `${coords}${acc}`;  
    const mapUrl = `[https://maps.google.com/?q=${currentLocation.lat},${currentLocation.lng}`](https://maps.google.com/?q=$%7BcurrentLocation.lat%7D,$%7BcurrentLocation.lng%7D%60);  
    return `${coords}${acc}\n${t().mapLabel} ${mapUrl}`;  
  }  
  
  function updateSessionBrief() {  
    const briefEl = document.getElementById("sessionBriefText");  
    if (!sessionStartTimeStr) {  
      briefEl.textContent = t().briefEmpty;  
      return;  
    }  
    const locSummary = (locationEnabled && currentLocation)  
      ? t().briefLocOn(getLocationText(false))  
      : t().briefLocOff;  
  
    if (alertTotal === 0) {  
      briefEl.textContent = t().briefNoAlerts(sessionStartTimeStr, locSummary);  
    } else {  
      briefEl.textContent = t().briefWithAlerts(sessionStartTimeStr, locSummary, alertTotal, maxSessionPct);  
    }  
  }  
  
  function setTgPanelVisible(visible) {  
    tgPanel.classList.toggle("hidden-panel", !visible);  
  }  
  
  function hideTgPanel() {  
    setTgPanelVisible(false);  
  }  
  
  function handleTitleTap() {  
    titleTapCount++;  
    if (titleTapCount >= 5) {  
      titleTapCount = 0;  
      const isHidden = tgPanel.classList.contains("hidden-panel");  
      setTgPanelVisible(isHidden);  
      if (isHidden) {  
        const settingsBtn = document.querySelector('.nav-item[data-tab="tab-settings"]');  
        switchTab("tab-settings", settingsBtn);  
      }  
    }  
  }  
  
  try {  
    const params = new URLSearchParams(window.location.search);  
    if (params.get("owner") === "1") {  
      setTgPanelVisible(true);  
    }  
  } catch (e) {}  
  
  tgTokenInput.value = DEFAULT_CHANNEL_TOKEN;  
  tgChatIdInput.value = DEFAULT_CHANNEL_ID;  
  try {  
    localStorage.setItem("saqr_channel_token", DEFAULT_CHANNEL_TOKEN);  
    localStorage.setItem("saqr_channel_id", DEFAULT_CHANNEL_ID);  
  } catch (e) {}  
  
  function saveTgConfig() {  
    try {  
      localStorage.setItem("saqr_channel_token", tgTokenInput.value.trim());  
      localStorage.setItem("saqr_channel_id", tgChatIdInput.value.trim());  
    } catch (e) {}  
    tgBadge.textContent = (tgTokenInput.value.trim() && tgChatIdInput.value.trim()) ? t().badgeLinked : t().badgeIncomplete;  
  }  
  
  function saveSummaryConfig() {  
    persistSessionState();  
  }  
  
  function saveHardwareConfig() {  
    persistSessionState();  
  }  
  
  function toggleSummaryChannel() {  
    summaryChannelEnabled = !summaryChannelEnabled;  
    updateSummaryChannelUI();  
    persistSessionState();  
  }  
  
  function toggleHardwareBridge() {  
    hwBridgeEnabled = !hwBridgeEnabled;  
    updateHardwareBridgeUI();  
    persistSessionState();  
  }  
  
  function toggleAutoAlerts() {  
    tgAutoEnabled = !tgAutoEnabled;  
    document.getElementById("tgAutoState").textContent = tgAutoEnabled ? t().soundOn : t().gpsBtnOff;  
  }  
  
  function captureHudSnapshotBlob(callback) {  
    if (!video.videoWidth || !video.videoHeight) {  
      callback(null);  
      return;  
    }  
    const snapCanvas = document.createElement("canvas");  
    snapCanvas.width = video.videoWidth;  
    snapCanvas.height = video.videoHeight;  
    const sctx = snapCanvas.getContext("2d");  
  
    if (facing === "user") {  
      sctx.translate(snapCanvas.width, 0);  
      sctx.scale(-1, 1);  
    }  
    sctx.filter = hudTheme === "green"  
      ? "grayscale(100%) sepia(100%) hue-rotate(85deg) saturate(260%) brightness(0.88) contrast(1.18)"  
      : hudTheme === "night"  
        ? "grayscale(100%) sepia(100%) hue-rotate(318deg) saturate(310%) brightness(0.82) contrast(1.25)"  
        : hudTheme === "edge"  
          ? "contrast(1.75) brightness(0.92) saturate(1.45)"  
          : "none";  
    sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);  
  
    sctx.setTransform(1, 0, 0, 1, 0, 0);  
    sctx.filter = "none";  
    if (canvas.width && canvas.height) {  
      sctx.drawImage(canvas, 0, 0, snapCanvas.width, snapCanvas.height);  
    }  
  
    snapCanvas.toBlob((blob) => callback(blob), "image/jpeg", 0.78);  
  }  
  
  function sendFastChannelPhotoAndText(captionText) {  
    const token = tgTokenInput.value.trim() || DEFAULT_CHANNEL_TOKEN.trim();  
    const chatId = tgChatIdInput.value.trim() || DEFAULT_CHANNEL_ID.trim();  
    if (!token || !chatId) return;  
  
    captureHudSnapshotBlob(async (blob) => {  
      try {  
        let ok = false;  
        if (blob) {  
          const formData = new FormData();  
          formData.append("chat_id", chatId);  
          formData.append("caption", captionText);  
          formData.append("photo", blob, "saqr-hud.jpg");  
          const res = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {  
            method: "POST",  
            body: formData  
          });  
          const data = await res.json();  
          ok = Boolean(data.ok);  
        } else {  
          const res = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {  
            method: "POST",  
            headers: { "Content-Type": "application/json" },  
            body: JSON.stringify({ chat_id: chatId, text: captionText })  
          });  
          const data = await res.json();  
          ok = Boolean(data.ok);  
        }  
  
        if (ok) {  
          tgStatusEl.textContent = t().channelSentMsg(formatTimeNow(true));  
          tgBadge.textContent = t().badgeConnected;  
        }  
      } catch (err) {  
        tgStatusEl.textContent = t().channelErr;  
      }  
    });  
  }  
  
  function buildSummaryText(reasonLabel) {  
    const time = formatTimeNow(true);  
    const durationText = timerEl.textContent;  
    const peakText = maxSessionPct > 0 ? `${maxSessionPct}%` : t().noneText;  
    return t().msgSummary(reasonLabel, durationText, alertTotal, peakText, getLocationText(true), time);  
  }  
  
  async function sendTextSummaryReport(reasonLabel, useKeepalive = false) {  
    const webhookUrl = summaryWebhookInput.value.trim();  
    if (!webhookUrl) return;  
  
    const summaryText = buildSummaryText(reasonLabel);  
    const payload = {  
      source: "Saqr System",  
      type: "session_summary",  
      reason: reasonLabel,  
      to: (summaryTargetInput.value.trim() || DEFAULT_SUMMARY_TARGET),  
      subject: currentLang === "ar" ? "ملخص جلسة الرصد — منظومة صقر" : "Saqr System — Session Summary",  
      summary: summaryText,  
      stats: {  
        duration: timerEl.textContent,  
        confirmedTargets: alertTotal,  
        peakConfidence: maxSessionPct,  
        location: getLocationText(false),  
        timestamp: new Date().toISOString()  
      }  
    };  
  
    try {  
      await fetch(webhookUrl, {  
        method: "POST",  
        mode: "no-cors",  
        headers: { "Content-Type": "application/json" },  
        body: JSON.stringify(payload),  
        keepalive: useKeepalive  
      });  
      tgStatusEl.textContent = t().summarySentMsg(formatTimeNow(true));  
    } catch (err) {  
      tgStatusEl.textContent = t().channelErr;  
    }  
  }  
  
  function sendSummaryChannelTest() {  
    if (!summaryWebhookInput.value.trim()) {  
      tgStatusEl.textContent = t().summaryMissingUrl;  
      return;  
    }  
    sendTextSummaryReport(t().reasonPeriodic, false);  
  }  
  
  function triggerAutoExitSummary() {  
    if (!tgAutoEnabled && !summaryChannelEnabled) return;  
    if (sessionSeconds < MIN_SUMMARY_SECONDS) return;  
    if (exitSummarySentForSession) return;  
  
    const currentSig = `${alertTotal}|${maxSessionPct}|${Math.floor(sessionSeconds / 10)}`;  
    if (currentSig === lastDispatchedSummarySig) return;  
  
    exitSummarySentForSession = true;  
    lastDispatchedSummarySig = currentSig;  
  
    const summaryText = buildSummaryText(t().reasonExit);  
    if (tgAutoEnabled) {  
      sendFastChannelPhotoAndText(summaryText);  
    }  
    if (summaryChannelEnabled && summaryWebhookInput.value.trim()) {  
      sendTextSummaryReport(t().reasonExit, true);  
    }  
  }  
  
  document.addEventListener("visibilitychange", () => {  
    if (document.visibilityState === "hidden") {  
      triggerAutoExitSummary();  
    } else if (document.visibilityState === "visible" && isSystemRunning) {  
      requestScreenWakeLock();  
    }  
  });  
  
  window.addEventListener("pagehide", () => {  
    triggerAutoExitSummary();  
  });  
  
  function sendAlertTest() {  
    sendFastChannelPhotoAndText(t().msgTest(getLocationText(true), formatTimeNow(true)));  
  }  
  
  function startTimer() {  
    if (timerIntervalId !== null) return;  
    timerIntervalId = setInterval(() => {  
      if (!isSystemRunning) return;  
      sessionSeconds++;  
      const m = String(Math.floor(sessionSeconds / 60)).padStart(2, "0");  
      const s = String(sessionSeconds % 60).padStart(2, "0");  
      timerEl.textContent = `${m}:${s}`;  
      persistSessionState();  
  
      if (  
        sessionSeconds >= PERIODIC_SUMMARY_SECONDS &&  
        sessionSeconds - lastPeriodicSummarySec >= PERIODIC_SUMMARY_SECONDS  
      ) {  
        const sig = `${alertTotal}|${maxSessionPct}|${sessionSeconds}`;  
        if (sig !== lastDispatchedSummarySig) {  
          lastPeriodicSummarySec = sessionSeconds;  
          lastDispatchedSummarySig = sig;  
          if (tgAutoEnabled) {  
            sendFastChannelPhotoAndText(buildSummaryText(t().reasonPeriodic));  
          }  
          if (summaryChannelEnabled && summaryWebhookInput.value.trim()) {  
            sendTextSummaryReport(t().reasonPeriodic, false);  
          }  
        }  
      }  
    }, 1000);  
  }  
  
  function stopTimer() {  
    if (timerIntervalId !== null) {  
      clearInterval(timerIntervalId);  
      timerIntervalId = null;  
    }  
  }  
  
  function updateThreshold(val) {  
    minScore = val / 100;  
    document.getElementById("thresholdVal").textContent = val + "%";  
  }  
  
  function setThreatLevel(level, text, cls) {  
    threatBadge.textContent = text;  
    threatBadge.className = "badge " + cls;  
  }  
  
  function playLockConfirmTone() {  
    if (!soundOn) return;  
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
    if (audioCtx.state === "suspended") audioCtx.resume();  
  
    const now = audioCtx.currentTime;  
    const osc = audioCtx.createOscillator();  
    const gain = audioCtx.createGain();  
    osc.type = "sine";  
    osc.frequency.setValueAtTime(1480, now);  
    osc.frequency.exponentialRampToValueAtTime(1920, now + 0.09);  
    gain.gain.setValueAtTime(0.22, now);  
    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.11);  
    osc.connect(gain);  
    gain.connect(audioCtx.destination);  
    osc.start(now);  
    osc.stop(now + 0.12);  
  }  
  
  function playAlertTone() {  
    if (!soundOn) return;  
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
    if (audioCtx.state === "suspended") audioCtx.resume();  
  
    const now = audioCtx.currentTime;  
    [980, 1280].forEach((freq, idx) => {  
      const osc = audioCtx.createOscillator();  
      const gain = audioCtx.createGain();  
      osc.type = "sawtooth";  
      osc.frequency.setValueAtTime(freq, now + idx * 0.14);  
      gain.gain.setValueAtTime(0.28, now + idx * 0.14);  
      gain.gain.exponentialRampToValueAtTime(0.01, now + idx * 0.14 + 0.13);  
      osc.connect(gain);  
      gain.connect(audioCtx.destination);  
      osc.start(now + idx * 0.14);  
      osc.stop(now + idx * 0.14 + 0.14);  
    });  
  }  
  
  function testAlarm() {  
    playAlertTone();  
  }  
  
  function toggleSound() {  
    soundOn = !soundOn;  
    document.getElementById("soundState").textContent = soundOn ? t().soundOn : t().soundOff;  
  }  
  
  function getLocalizedRecordText(rec) {  
    if (rec.type === "start") return t().noteStarted;  
    if (rec.type === "stop") return t().noteStopped;  
    const lvl = rec.isCritical ? t().levelCrit : t().levelWarn;  
    return t().summaryAlertTitle(lvl, rec.targetId || "T-1");  
  }  
  
  function getLocalizedFieldMeta(rec) {  
    if (!rec.rangeKey || !rec.speedKey) return "";  
    return `${t()[rec.rangeKey]} / ${t()[rec.speedKey]}`;  
  }  
  
  function formatSummaryLine(record) {  
    const title = getLocalizedRecordText(record);  
    const meta = getLocalizedFieldMeta(record);  
    const locPart = record.location && record.location !== "OFF"  
      ? ` • <span dir="ltr">${record.location}</span>`  
      : "";  
    const metaPart = meta ? ` • ${meta}` : "";  
    const pctPart = record.peakPct > 0 ? ` (<span dir="ltr">${record.peakPct}%</span>)` : "";  
    return `[<span dir="ltr">${record.time}</span>] ${title}${pctPart}${metaPart}${locPart}`;  
  }  
  
  function renderSummaryLogs() {  
    if (!eventRecords.length) {  
      logList.innerHTML = `<li><span class="log-text">${sessionStartTimeStr ? t().logEmpty : t().logWaiting}</span></li>`;  
      return;  
    }  
    logList.innerHTML = "";  
    eventRecords.slice(0, 12).forEach(rec => {  
      const li = document.createElement("li");  
      const span = document.createElement("span");  
      span.className = "log-text";  
      span.innerHTML = formatSummaryLine(rec);  
      li.appendChild(span);  
      logList.appendChild(li);  
    });  
  }  
  
  function addSystemNote(type) {  
    eventRecords.unshift({  
      type,  
      targetId: "",  
      time: formatTimeNow(true),  
      isCritical: false,  
      peakPct: 0,  
      rangeKey: "",  
      speedKey: "",  
      location: (locationEnabled && currentLocation) ? getLocationText(false) : "OFF"  
    });  
    renderSummaryLogs();  
    persistSessionState();  
  }  
  
  function recordOrUpdateTrackSummary(track, isCritical, pct, rangeKey, speedKey) {  
    if (!track.summaryRecord) {  
      alertTotal++;  
      document.getElementById("alertCount").textContent = alertTotal;  
  
      track.summaryRecord = {  
        type: "alert",  
        targetId: track.id,  
        time: formatTimeNow(true),  
        isCritical,  
        peakPct: pct,  
        rangeKey,  
        speedKey,  
        location: (locationEnabled && currentLocation) ? getLocationText(false) : "OFF"  
      };  
      eventRecords.unshift(track.summaryRecord);  
    } else {  
      track.summaryRecord.rangeKey = rangeKey;  
      track.summaryRecord.speedKey = speedKey;  
      if (pct > track.summaryRecord.peakPct) {  
        track.summaryRecord.peakPct = pct;  
      }  
      if (isCritical) {  
        track.summaryRecord.isCritical = true;  
      }  
    }  
  
    updateSessionBrief();  
    renderSummaryLogs();  
    persistSessionState();  
  }  
  
  function exportCSV() {  
    if (!eventRecords.length) return;  
    const headers = currentLang === "ar"  
      ? ["الوقت", "معرّف الهدف", "التصنيف", "أعلى نسبة ثقة", "القرب والسرعة", "الموقع", "ملخص الحدث"]  
      : ["Time", "Target ID", "Category", "Peak Confidence", "Proximity & Speed", "Location", "Event Summary"];  
  
    const rows = [  
      headers,  
      ...eventRecords.map(r => {  
        const cat = r.type !== "alert" ? t().levelSys : (r.isCritical ? t().levelCrit : t().levelWarn);  
        return [  
          r.time,  
          r.targetId || "-",  
          cat,  
          r.peakPct ? r.peakPct + "%" : "-",  
          getLocalizedFieldMeta(r) || "-",  
          r.location === "OFF" ? t().locNotAvailable : r.location,  
          getLocalizedRecordText(r)  
        ];  
      })  
    ];  
    const csvContent = "\uFEFF" + rows.map(e => e.map(v => `"${String(v).replace(/"/g, '""')}"`).join(",")).join("\n");  
    const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });  
    const url = URL.createObjectURL(blob);  
    const a = document.createElement("a");  
    a.href = url;  
    a.download = "saqr-hud-log.csv";  
    a.click();  
    URL.revokeObjectURL(url);  
  }  
  
  function clearLogs() {  
    alertTotal = 0;  
    maxSessionPct = 0;  
    eventRecords = [];  
    trackedTargets = [];  
    fineMotionCandidates = [];  
    nextTargetSeq = 1;  
    lastDispatchedSummarySig = "";  
    document.getElementById("alertCount").textContent = "0";  
    document.getElementById("peakPctStat").textContent = "0%";  
    document.getElementById("radarRangeTxt").textContent = "—";  
    document.getElementById("radarSpeedTxt").textContent = "—";  
    document.getElementById("hudTracksPill").textContent = "TRACKS: 0 | SCAN: 0";  
    updateSessionBrief();  
    persistSessionState();  
    logList.innerHTML = `<li><span class="log-text">${t().logCleared}</span></li>`;  
  }  
  
  function drawHudReticleAndGrid(primaryTrack) {  
    const w = canvas.width;  
    const h = canvas.height;  
    if (!w || !h) return;  
  
    const accent = getHudAccentColor();  
    ctx.save();  
  
    const pad = 16;  
    const arm = Math.min(28, w * 0.06);  
    ctx.strokeStyle = accent;  
    ctx.lineWidth = 2;  
    ctx.globalAlpha = 0.7;  
  
    ctx.beginPath();  
    ctx.moveTo(pad, pad + arm); ctx.lineTo(pad, pad); ctx.lineTo(pad + arm, pad);  
    ctx.moveTo(w - pad - arm, pad); ctx.lineTo(w - pad, pad); ctx.lineTo(w - pad, pad + arm);  
    ctx.moveTo(pad, h - pad - arm); ctx.lineTo(pad, h - pad); ctx.lineTo(pad + arm, h - pad);  
    ctx.moveTo(w - pad - arm, h - pad); ctx.lineTo(w - pad, h - pad); ctx.lineTo(w - pad, h - pad - arm);  
    ctx.stroke();  
  
    const cx = w / 2;  
    const cy = h / 2;  
    const rollRad = gyroActive ? (deviceRoll * Math.PI) / 180 : 0;  
    const pitchOffset = gyroActive ? (devicePitch * 1.4) : 0;  
  
    ctx.save();  
    ctx.translate(cx, cy + pitchOffset);  
    ctx.rotate(-rollRad);  
    ctx.globalAlpha = 0.38;  
    ctx.lineWidth = 1.3;  
    ctx.beginPath();  
    ctx.moveTo(-85, 0); ctx.lineTo(-24, 0);  
    ctx.moveTo(24, 0); ctx.lineTo(85, 0);  
    ctx.moveTo(0, -42); ctx.lineTo(0, -14);  
    ctx.moveTo(0, 14); ctx.lineTo(0, 42);  
    ctx.stroke();  
  
    [-60, -30, 30, 60].forEach(offset => {  
      const tx = (offset / 75) * (w * 0.34);  
      ctx.beginPath();  
      ctx.moveTo(tx, -5);  
      ctx.lineTo(tx, 5);  
      ctx.stroke();  
    });  
    ctx.restore();  
  
    ctx.globalAlpha = 0.55;  
    ctx.beginPath();  
    ctx.arc(cx, cy, 4, 0, Math.PI * 2);  
    ctx.stroke();  
  
    // رسم مؤشرات المتابعة المبكرة للحركة الدقيقة (SCAN)  
    fineMotionCandidates.forEach(cand => {  
      ctx.save();  
      ctx.globalAlpha = 0.85;  
      ctx.strokeStyle = "#fbbf24";  
      ctx.lineWidth = 1.6;  
      ctx.setLineDash([4, 3]);  
      ctx.beginPath();  
      ctx.arc(cand.cx, cand.cy, 15, 0, Math.PI * 2);  
      ctx.stroke();  
      ctx.setLineDash([]);  
      ctx.fillStyle = "rgba(2, 6, 23, 0.72)";  
      ctx.font = "bold 11px monospace";  
      ctx.fillRect(cand.cx - 20, cand.cy - 28, 40, 14);  
      ctx.fillStyle = "#fbbf24";  
      ctx.textAlign = "center";  
      ctx.fillText("SCAN", cand.cx, cand.cy - 17);  
      ctx.restore();  
    });  
  
    trackedTargets.forEach(tr => {  
      const isPrimary = primaryTrack && tr.id === primaryTrack.id;  
      const isConfirmed = tr.frames >= REQUIRED_CONFIRM_FRAMES;  
      const color = isConfirmed ? "#ef4444" : "#f59e0b";  
  
      if (tr.trail.length > 1) {  
        for (let i = 1; i < tr.trail.length; i++) {  
          const p0 = tr.trail[i - 1];  
          const p1 = tr.trail[i];  
          const alpha = (i / tr.trail.length) * 0.85;  
          ctx.strokeStyle = isConfirmed  
            ? `rgba(239, 68, 68, ${alpha})`  
            : `rgba(245, 158, 11, ${alpha})`;  
          ctx.lineWidth = isPrimary ? 3 : 2;  
          ctx.beginPath();  
          ctx.moveTo(p0.x, p0.y);  
          ctx.lineTo(p1.x, p1.y);  
          ctx.stroke();  
        }  
      }  
  
      const [bx, by, bw, bh] = tr.bbox;  
      const tcx = bx + bw / 2;  
      const tcy = by + bh / 2;  
      const radius = Math.max(24, Math.min(bw, bh) * 0.56);  
  
      ctx.globalAlpha = 0.95;  
      ctx.strokeStyle = color;  
      ctx.lineWidth = isPrimary ? 2.6 : 1.8;  
  
      ctx.beginPath();  
      ctx.arc(tcx, tcy, radius, 0, Math.PI * 2);  
      ctx.stroke();  
  
      const tick = 9;  
      ctx.beginPath();  
      ctx.moveTo(tcx - radius - tick, tcy); ctx.lineTo(tcx - radius + 4, tcy);  
      ctx.moveTo(tcx + radius - 4, tcy); ctx.lineTo(tcx + radius + tick, tcy);  
      ctx.moveTo(tcx, tcy - radius - tick); ctx.lineTo(tcx, tcy - radius + 4);  
      ctx.moveTo(tcx, tcy + radius - 4); ctx.lineTo(tcx, tcy + radius + tick);  
      ctx.stroke();  
  
      ctx.fillStyle = "rgba(2, 6, 23, 0.8)";  
      const labelTxt = `${tr.id} • ${tr.pct}%`;  
      ctx.font = "bold 14px ui-monospace, SFMono-Regular, sans-serif";  
      const textW = ctx.measureText(labelTxt).width + 12;  
      const labelY = Math.max(22, tcy - radius - 12);  
      ctx.fillRect(tcx - textW / 2, labelY - 15, textW, 20);  
  
      ctx.fillStyle = color;  
      ctx.textAlign = "center";  
      ctx.fillText(labelTxt, tcx, labelY);  
    });  
  
    ctx.restore();  
  }  
  
  function drawIdleHudOverlay() {  
    if (!canvas.width || !canvas.height) {  
      canvas.width = 640;  
      canvas.height = 360;  
    }  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
    drawHudReticleAndGrid(null);  
  }  
  
  function updatePersistentTracks(detections, now) {  
    const matchedIds = new Set();  
  
    detections.forEach(det => {  
      const [x, y, w, h] = det.bbox;  
      const cx = x + w / 2;  
      const cy = y + h / 2;  
      const maxMatchDist = Math.max(95, (canvas.width || 640) * 0.16);  
  
      let bestTrack = null;  
      let bestDist = Infinity;  
  
      trackedTargets.forEach(tr => {  
        if (matchedIds.has(tr.id)) return;  
        const dist = Math.hypot(cx - tr.cx, cy - tr.cy);  
        if (dist < maxMatchDist && dist < bestDist) {  
          bestDist = dist;  
          bestTrack = tr;  
        }  
      });  
  
      const normX = canvas.width > 0 ? Math.max(0, Math.min(1, cx / canvas.width)) : 0.5;  
      const mappedAngle = 15 + normX * 150;  
      const frameArea = (canvas.width || 640) * (canvas.height || 360);  
      const boxAreaRatio = (w * h) / frameArea;  
      const verticalRatio = canvas.height > 0 ? (cy / canvas.height) : 0.5;  
  
      // تحسين تقدير القرب بدمج حجم الهدف وموقعه الرأسي ومعدل النمو  
      let proximityScore = boxAreaRatio * 100 + (verticalRatio > 0.65 ? 2.2 : 0);  
      if (bestTrack && typeof bestTrack.lastAreaRatio === "number") {  
        const growthDelta = boxAreaRatio - bestTrack.lastAreaRatio;  
        if (growthDelta > 0.004) proximityScore += 2.5;  
        else if (growthDelta < -0.004) proximityScore -= 1.8;  
      }  
  
      let rawDistRatio = 0.56;  
      if (proximityScore >= 8) {  
        rawDistRatio = 0.28;  
      } else if (proximityScore >= 2.6) {  
        rawDistRatio = 0.56;  
      } else {  
        rawDistRatio = 0.84;  
      }  
  
      const smoothedDistRatio = bestTrack  
        ? (bestTrack.distRatio * 0.65 + rawDistRatio * 0.35)  
        : rawDistRatio;  
  
      let rangeKey = "rangeMed";  
      if (smoothedDistRatio <= 0.38) rangeKey = "rangeClose";  
      else if (smoothedDistRatio <= 0.68) rangeKey = "rangeMed";  
      else rangeKey = "rangeFar";  
  
      if (bestTrack) {  
        matchedIds.add(bestTrack.id);  
        const dtSec = Math.max(0.05, (now - bestTrack.lastSeen) / 1000);  
        const angleDiff = mappedAngle - bestTrack.angle;  
        const degPerSec = Math.abs(angleDiff) / dtSec;  
  
        let speedKey = "speedSlow";  
        if (degPerSec >= 35) speedKey = "speedFast";  
        else if (degPerSec >= 10) speedKey = "speedMed";  
  
        let dirKey = "dirHover";  
        if (Math.abs(angleDiff) > 1.8) {  
          dirKey = angleDiff > 0 ? "dirR2L" : "dirL2R";  
        }  
  
        bestTrack.bbox = det.bbox;  
        bestTrack.cx = cx;  
        bestTrack.cy = cy;  
        bestTrack.pct = det.pct;  
        bestTrack.angle = mappedAngle;  
        bestTrack.lastAreaRatio = boxAreaRatio;  
        bestTrack.distRatio = smoothedDistRatio;  
        bestTrack.rangeKey = rangeKey;  
        bestTrack.speedKey = speedKey;  
        bestTrack.dirKey = dirKey;  
        bestTrack.frames += 1;  
        bestTrack.lastSeen = now;  
        bestTrack.trail.push({ x: cx, y: cy, angle: mappedAngle, distRatio: smoothedDistRatio, time: now });  
        if (bestTrack.trail.length > 18) bestTrack.trail.shift();  
      } else {  
        const newId = `T-${nextTargetSeq++}`;  
        matchedIds.add(newId);  
        trackedTargets.push({  
          id: newId,  
          bbox: det.bbox,  
          cx,  
          cy,  
          pct: det.pct,  
          angle: mappedAngle,  
          lastAreaRatio: boxAreaRatio,  
          distRatio: smoothedDistRatio,  
          rangeKey,  
          speedKey: "speedMed",  
          dirKey: "dirHover",  
          frames: 1,  
          lastSeen: now,  
          lockSoundPlayed: false,  
          lastAlertSentAt: 0,  
          summaryRecord: null,  
          trail: [{ x: cx, y: cy, angle: mappedAngle, distRatio: smoothedDistRatio, time: now }]  
        });  
      }  
    });  
  
    trackedTargets = trackedTargets.filter(tr => (now - tr.lastSeen) <= TRACK_LOST_TIMEOUT_MS);  
  }  
  
  function drawRadar2D() {  
    const w = radarCanvas.width;  
    const h = radarCanvas.height;  
    const cx = w / 2;  
    const cy = h - 18;  
    const maxR = Math.min(cx - 24, cy - 16);  
  
    rctx.clearRect(0, 0, w, h);  
  
    rctx.strokeStyle = "rgba(16, 185, 129, 0.28)";  
    rctx.lineWidth = 1.2;  
    [0.33, 0.66, 1].forEach(ratio => {  
      rctx.beginPath();  
      rctx.arc(cx, cy, maxR * ratio, Math.PI, 0, false);  
      rctx.stroke();  
    });  
  
    [30, 60, 90, 120, 150].forEach(deg => {  
      const rad = (deg * Math.PI) / 180;  
      const x = cx - Math.cos(rad) * maxR;  
      const y = cy - Math.sin(rad) * maxR;  
      rctx.beginPath();  
      rctx.moveTo(cx, cy);  
      rctx.lineTo(x, y);  
      rctx.stroke();  
  
      rctx.fillStyle = "rgba(148, 163, 184, 0.75)";  
      rctx.font = "11px sans-serif";  
      rctx.fillText(`${deg}°`, x - 10, y - 5);  
    });  
  
    rctx.beginPath();  
    rctx.moveTo(cx - maxR, cy);  
    rctx.lineTo(cx + maxR, cy);  
    rctx.stroke();  
  
    const sweepRad = (radarAngle * Math.PI) / 180;  
    const sx = cx - Math.cos(sweepRad) * maxR;  
    const sy = cy - Math.sin(sweepRad) * maxR;  
  
    const grad = rctx.createLinearGradient(cx, cy, sx, sy);  
    grad.addColorStop(0, "rgba(16, 185, 129, 0.15)");  
    grad.addColorStop(1, "rgba(52, 211, 153, 0.85)");  
  
    rctx.strokeStyle = grad;  
    rctx.lineWidth = 3;  
    rctx.beginPath();  
    rctx.moveTo(cx, cy);  
    rctx.lineTo(sx, sy);  
    rctx.stroke();  
  
    trackedTargets.forEach(tr => {  
      if (tr.trail.length > 1) {  
        for (let i = 1; i < tr.trail.length; i++) {  
          const p0 = tr.trail[i - 1];  
          const p1 = tr.trail[i];  
          const r0 = (p0.angle * Math.PI) / 180;  
          const r1 = (p1.angle * Math.PI) / 180;  
          const x0 = cx - Math.cos(r0) * (maxR * p0.distRatio);  
          const y0 = cy - Math.sin(r0) * (maxR * p0.distRatio);  
          const x1 = cx - Math.cos(r1) * (maxR * p1.distRatio);  
          const y1 = cy - Math.sin(r1) * (maxR * p1.distRatio);  
  
          rctx.strokeStyle = `rgba(248, 113, 113, ${(i / tr.trail.length) * 0.8})`;  
          rctx.lineWidth = 2;  
          rctx.beginPath();  
          rctx.moveTo(x0, y0);  
          rctx.lineTo(x1, y1);  
          rctx.stroke();  
        }  
      }  
  
      const tRad = (tr.angle * Math.PI) / 180;  
      const dist = maxR * tr.distRatio;  
      const tx = cx - Math.cos(tRad) * dist;  
      const ty = cy - Math.sin(tRad) * dist;  
  
      rctx.fillStyle = "rgba(239, 68, 68, 0.35)";  
      rctx.beginPath();  
      rctx.arc(tx, ty, 13, 0, Math.PI * 2);  
      rctx.fill();  
  
      rctx.fillStyle = tr.frames >= REQUIRED_CONFIRM_FRAMES ? "#ef4444" : "#f59e0b";  
      rctx.beginPath();  
      rctx.arc(tx, ty, 5.5, 0, Math.PI * 2);  
      rctx.fill();  
  
      rctx.fillStyle = "#fef2f2";  
      rctx.font = "bold 11px sans-serif";  
      rctx.fillText(`${tr.id} (${tr.pct}%)`, tx + 8, ty - 6);  
    });  
  
    if (isSystemRunning) {  
      radarAngle += radarStep;  
      if (radarAngle >= 175 || radarAngle <= 5) {  
        radarStep = -radarStep;  
      }  
    }  
  
    document.getElementById("radarAngleTxt").textContent = `${Math.round(radarAngle)}°`;  
    requestAnimationFrame(drawRadar2D);  
  }  
  drawRadar2D();  
  drawTurretSimulation();  
  
  async function switchCamera() {  
    facing = facing === "environment" ? "user" : "environment";  
    prevMotionFrame = null;  
    applyVideoTransform();  
    if (!isSystemRunning) return;  
    if (stream) stream.getTracks().forEach(tr => tr.stop());  
    await initCamera();  
  }  
  
  async function initCamera() {  
    applyVideoTransform();  
    stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: facing }, audio: false });  
    video.srcObject = stream;  
    await new Promise(r => video.onloadedmetadata = r);  
    canvas.width = video.videoWidth;  
    canvas.height = video.videoHeight;  
  }  
  
  function toggleSystem() {  
    if (isSystemRunning) {  
      stopSystem();  
    } else {  
      startSystem();  
    }  
  }  
  
  async function startSystem() {  
    statusEl.textContent = t().statusInit;  
    prevMotionFrame = null;  
    fineMotionCandidates = [];  
    if (gyroEnabled) initGyroSensors();  
    if (locationEnabled) {  
      startLocationTracking();  
    } else {  
      updateGpsUI();  
    }  
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
    if (audioCtx.state === "suspended") await audioCtx.resume();  
    await initCamera();  
    if (!model) model = await cocoSsd.load();  
  
    if (!sessionStartTimeStr) {  
      sessionStartTimeStr = formatTimeNow(false);  
      document.getElementById("sessionStartStat").textContent = sessionStartTimeStr;  
    }  
  
    exitSummarySentForSession = false;  
    isSystemRunning = true;  
    await requestScreenWakeLock();  
    updatePowerButtonUI();  
    startTimer();  
    statusEl.textContent = t().statusActive;  
    statusEl.className = "status";  
    updateSessionBrief();  
    addSystemNote("start");  
    scheduleNextDetection(10);  
  }  
  
  function stopSystem() {  
    triggerAutoExitSummary();  
  
    isSystemRunning = false;  
    if (detectTimerId) {  
      clearTimeout(detectTimerId);  
      detectTimerId = null;  
    }  
    stopTimer();  
    releaseScreenWakeLock();  
  
    if (stream) {  
      stream.getTracks().forEach(tr => tr.stop());  
      stream = null;  
    }  
    video.srcObject = null;  
    trackedTargets = [];  
    fineMotionCandidates = [];  
    prevMotionFrame = null;  
    drawIdleHudOverlay();  
  
    updatePowerButtonUI();  
    setThreatLevel("safe", t().stateStopped, "");  
    statusEl.textContent = t().statusStopped;  
    statusEl.className = "status";  
    videoWrap.className = "video-wrap";  
  
    document.getElementById("hudFpsPill").textContent = "FPS: -- | IDLE";  
    document.getElementById("hudTracksPill").textContent = "TRACKS: 0 | SCAN: 0";  
    document.getElementById("hudBearingPill").textContent = "AZ: 090° | EL: 00°";  
    document.getElementById("radarDirTxt").textContent = t().dirScanning;  
    document.getElementById("radarRangeTxt").textContent = "—";  
    document.getElementById("radarSpeedTxt").textContent = "—";  
  
    addSystemNote("stop");  
  }  
  
  function scheduleNextDetection(delayMs) {  
    if (!isSystemRunning) return;  
    detectTimerId = setTimeout(() => {  
      detectLoop();  
    }, delayMs);  
  }  
  
  async function detectLoop() {  
    if (!isSystemRunning) return;  
  
    const frameStart = performance.now();  
    const now = Date.now();  
    const scanCandidates = detectFineMotion(now);  
    const predictions = await model.detect(video);  
  
    const validDetections = [];  
    predictions.forEach(p => {  
      if (p.score < minScore) return;  
      const label = p.class;  
      const pct = Math.round(p.score * 100);  
      if (label === "bird") return;  
      const isFlyingOrTech = ["airplane", "kite", "frisbee", "remote"].includes(label);  
      if (!isFlyingOrTech || pct < 52) return;  
      validDetections.push({ bbox: p.bbox, pct });  
    });  
  
    updatePersistentTracks(validDetections, now);  
  
    let primaryTrack = null;  
    trackedTargets.forEach(tr => {  
      if (!primaryTrack) {  
        primaryTrack = tr;  
      } else {  
        const trConfirmed = tr.frames >= REQUIRED_CONFIRM_FRAMES ? 1 : 0;  
        const pConfirmed = primaryTrack.frames >= REQUIRED_CONFIRM_FRAMES ? 1 : 0;  
        if (trConfirmed > pConfirmed || (trConfirmed === pConfirmed && tr.pct > primaryTrack.pct)) {  
          primaryTrack = tr;  
        }  
      }  
    });  
  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
    drawHudReticleAndGrid(primaryTrack);  
  
    document.getElementById("hudTracksPill").textContent = `TRACKS: ${trackedTargets.length} | SCAN: ${scanCandidates.length}`;  
  
    let currentAz = manualAz;  
    let currentEl = manualEl;  
  
    if (primaryTrack && canvas.width > 0 && canvas.height > 0) {  
      const targetAz = Math.round(primaryTrack.angle);  
      const targetEl = Math.round(((0.5 - primaryTrack.cy / canvas.height) * 60));  
      if (turretMode === "AUTO") {  
        currentAz = targetAz;  
        currentEl = targetEl;  
      }  
      const azStr = String(currentAz).padStart(3, "0");  
      const elStr = (currentEl >= 0 ? "+" : "") + String(currentEl).padStart(2, "0");  
      document.getElementById("hudBearingPill").textContent = `AZ: ${azStr}° | EL: ${elStr}°`;  
    } else {  
      if (turretMode === "AUTO") {  
        currentAz = Math.round(radarAngle);  
        currentEl = gyroActive ? devicePitch : 0;  
      }  
      const azStr = String(currentAz).padStart(3, "0");  
      const elStr = (currentEl >= 0 ? "+" : "") + String(currentEl).padStart(2, "0");  
      document.getElementById("hudBearingPill").textContent = `AZ: ${azStr}° | EL: ${elStr}°`;  
    }  
  
    if (primaryTrack && primaryTrack.frames >= REQUIRED_CONFIRM_FRAMES) {  
      if (!primaryTrack.lockSoundPlayed) {  
        playLockConfirmTone();  
        primaryTrack.lockSoundPlayed = true;  
      }  
  
      if (primaryTrack.pct > maxSessionPct) {  
        maxSessionPct = primaryTrack.pct;  
        document.getElementById("peakPctStat").textContent = `${maxSessionPct}%`;  
      }  
  
      const rangeText = t()[primaryTrack.rangeKey];  
      const speedText = t()[primaryTrack.speedKey];  
      document.getElementById("radarRangeTxt").textContent = rangeText;  
      document.getElementById("radarSpeedTxt").textContent = speedText;  
      document.getElementById("radarDirTxt").textContent = t()[primaryTrack.dirKey];  
  
      const isCritical = primaryTrack.pct >= 68;  
      updateTelemetryOut(currentAz, currentEl, isCritical, primaryTrack.id);  
  
      if (isCritical) {  
        setThreatLevel("critical", t().stateCrit, "crit-badge");  
        statusEl.textContent = t().statusCrit(primaryTrack.id, rangeText, speedText, primaryTrack.pct);  
        statusEl.className = "status alert";  
        videoWrap.className = "video-wrap danger";  
      } else {  
        setThreatLevel("warning", t().stateWarn, "warn-badge");  
        statusEl.textContent = t().statusWarn(primaryTrack.id, rangeText, speedText, primaryTrack.pct);  
        statusEl.className = "status warning";  
        videoWrap.className = "video-wrap warning";  
      }  
  
      if (now - lastBeepTime > 1200) {  
        playAlertTone();  
        lastBeepTime = now;  
      }  
  
      if (tgAutoEnabled && isCritical && (now - primaryTrack.lastAlertSentAt > TARGET_ALERT_COOLDOWN_MS)) {  
        primaryTrack.lastAlertSentAt = now;  
        sendFastChannelPhotoAndText(  
          t().msgAlert(primaryTrack.id, primaryTrack.pct, rangeText, speedText, getLocationText(true), formatTimeNow(true))  
        );  
      }  
  
      recordOrUpdateTrackSummary(primaryTrack, isCritical, primaryTrack.pct, primaryTrack.rangeKey, primaryTrack.speedKey);  
    } else if (primaryTrack) {  
      updateTelemetryOut(currentAz, currentEl, false, primaryTrack.id);  
      setThreatLevel("safe", t().stateSafe, "");  
      statusEl.textContent = t().statusVerifying(primaryTrack.id, primaryTrack.frames, REQUIRED_CONFIRM_FRAMES);  
      statusEl.className = "status";  
      videoWrap.className = "video-wrap";  
    } else {  
      updateTelemetryOut(currentAz, currentEl, false, null);  
      setThreatLevel("safe", t().stateSafe, "");  
      statusEl.textContent = t().statusClear;  
      statusEl.className = "status";  
      videoWrap.className = "video-wrap";  
      document.getElementById("radarDirTxt").textContent = t().dirScanning;  
      document.getElementById("radarRangeTxt").textContent = "—";  
      document.getElementById("radarSpeedTxt").textContent = "—";  
    }  
  
    const hasActivity = trackedTargets.length > 0 || validDetections.length > 0 || scanCandidates.length > 0;  
    adaptiveMode = hasActivity ? "ACTIVE" : "ECO";  
    const nextDelay = hasActivity ? 25 : 220;  
  
    const totalCycleMs = Math.max(16, (performance.now() - frameStart) + nextDelay);  
    const instantFps = Math.min(60, 1000 / totalCycleMs);  
    smoothedFps = smoothedFps === 0 ? instantFps : (smoothedFps * 0.75 + instantFps * 0.25);  
    document.getElementById("hudFpsPill").textContent = `FPS: ${smoothedFps.toFixed(1)} | ${adaptiveMode}`;  
  
    scheduleNextDetection(nextDelay);  
  }  
  
  restoreSessionState();  
  applyLanguage();  
  drawIdleHudOverlay();  
</script>  
</body>  
</html>  
