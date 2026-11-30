<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
<meta name="apple-mobile-web-app-capable" content="yes">  
<meta name="apple-mobile-web-app-title" content="منظومة صقر">  
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">  
<meta name="theme-color" content="#020617">  
<link rel="apple-touch-icon" sizes="180x180" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3CradialGradient id='g' cx='50%25' cy='50%25' r='55%25'%3E%3Cstop offset='0%25' stop-color='%230c4a6e'/%3E%3Cstop offset='100%25' stop-color='%23020617'/%3E%3C/radialGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='38' fill='url(%23g)'/%3E%3Ccircle cx='90' cy='90' r='64' fill='none' stroke='%2338bdf8' stroke-width='2.5' stroke-opacity='0.35'/%3E%3Ccircle cx='90' cy='90' r='42' fill='none' stroke='%2338bdf8' stroke-width='2' stroke-opacity='0.5'/%3E%3Cpath d='M90 90 L142 52' stroke='%2334d399' stroke-width='4' stroke-linecap='round'/%3E%3Cpath d='M90 46 L112 88 L90 78 L68 88 Z' fill='%2338bdf8'/%3E%3Cpath d='M90 82 L106 118 L90 110 L74 118 Z' fill='%23e0f2fe'/%3E%3Ccircle cx='126' cy='62' r='6' fill='%23ef4444'/%3E%3C/svg%3E">  
<title>منظومة صقر | الرصد الذكي والرادار 2D</title>  
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.20.0"></script>  
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd@2.2.3"></script>  
<style>  
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }  
  body {  
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;  
    background: radial-gradient(circle at top, #0f172a, #020617);  
    color: #f8fafc;  
    margin: 0;  
    padding: 12px 14px 88px;  
    text-align: center;  
    min-height: 100vh;  
  }  
  
  .container { max-width: 760px; margin: auto; }  
  .header {  
    background: linear-gradient(135deg, #0f172a, #1e293b);  
    border: 1px solid #334155;  
    border-radius: 16px;  
    padding: 11px 16px;  
    margin-bottom: 10px;  
    user-select: none;  
  }  
  .header h1 {  
    margin: 0;  
    font-size: 1.4rem;  
    color: #38bdf8;  
    cursor: pointer;  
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
    font-size: 0.84rem;  
    color: #cbd5e1;  
  }  
  .badge {  
    padding: 3px 10px;  
    border-radius: 999px;  
    font-weight: bold;  
    font-size: 0.78rem;  
    background: #1e293b;  
    color: #38bdf8;  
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
  
  .video-wrap {  
    position: relative;  
    border-radius: 16px;  
    overflow: hidden;  
    border: 3px solid #334155;  
    background: #000;  
    transition: border-color 0.2s, box-shadow 0.2s;  
  }  
  .video-wrap.danger {  
    border-color: #ef4444;  
    box-shadow: 0 0 22px rgba(239, 68, 68, 0.55);  
  }  
  .video-wrap.warning {  
    border-color: #f59e0b;  
    box-shadow: 0 0 16px rgba(245, 158, 11, 0.35);  
  }  
  video, canvas#canvas { width: 100%; display: block; }  
  .mirrored { transform: scaleX(-1); }  
  canvas#canvas { position: absolute; top: 0; left: 0; }  
  
  .status {  
    margin: 10px 0;  
    padding: 12px;  
    border-radius: 12px;  
    font-size: 1.02rem;  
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
  @media (min-width: 560px) {  
    .controls { grid-template-columns: repeat(4, 1fr); }  
  }  
  button {  
    padding: 13px 12px;  
    border: none;  
    border-radius: 11px;  
    font-size: 0.92rem;  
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
    max-width: 540px;  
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
  .radar-cell strong { font-size: 0.98rem; color: #34d399; }  
  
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
  .snap-thumb {  
    width: 68px;  
    height: 46px;  
    object-fit: cover;  
    border-radius: 6px;  
    border: 1px solid #475569;  
  }  
  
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
    grid-template-columns: repeat(4, 1fr);  
    padding: 6px 8px env(safe-area-inset-bottom, 8px);  
    z-index: 999;  
  }  
  .nav-item {  
    background: transparent;  
    color: #94a3b8;  
    border: none;  
    border-radius: 10px;  
    padding: 6px 4px;  
    font-size: 0.78rem;  
    font-weight: bold;  
    display: flex;  
    flex-direction: column;  
    align-items: center;  
    gap: 3px;  
    cursor: pointer;  
  }  
  .nav-item span.icon { font-size: 1.2rem; }  
  .nav-item.active {  
    color: #38bdf8;  
    background: rgba(56, 189, 248, 0.14);  
  }  
</style>  
</head>  
<body>  
<div class="container">  
  <div class="header">  
    <h1 id="brandTitle" onclick="handleTitleTap()">🦅 منظومة صقر</h1>  
    <p id="brandSubtitle">منصة الرصد البصري والرادار 2D المتكاملة</p>  
  </div>  
  
  <div class="top-meta">  
    <span><span id="lblSession">الجلسة:</span> <strong id="sessionTimer">00:00</strong></span>  
    <span><span id="lblLocation">الموقع:</span> <span id="gpsBadge" class="badge gps-off">غير مفعّل</span></span>  
    <span><span id="lblState">الحالة:</span> <span id="threatBadge" class="badge">آمن</span></span>  
  </div>  
  
  <!-- تبويب 1: الرصد الحي -->  
  <section id="tab-live" class="tab-view active">  
    <div id="videoWrap" class="video-wrap">  
      <video id="video" autoplay playsinline muted></video>  
      <canvas id="canvas"></canvas>  
    </div>  
  
    <div id="status" class="status">اضغط "تشغيل المنظومة" لبدء الرصد</div>  
  
    <div class="controls">  
      <button id="powerBtn" onclick="toggleSystem()">تشغيل المنظومة</button>  
      <button class="sec" onclick="toggleSound()"><span id="lblSound">الصوت:</span> <span id="soundState">مفعّل</span></button>  
      <button id="testAlarmBtn" class="warn" onclick="testAlarm()">اختبار الصوت</button>  
      <button id="switchCamBtn" class="sec" onclick="switchCamera()">تبديل الكاميرا</button>  
    </div>  
  </section>  
  
  <!-- تبويب 2: الرادار 2D -->  
  <section id="tab-radar" class="tab-view">  
    <div class="radar-box">  
      <canvas id="radarCanvas" width="540" height="310"></canvas>  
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
        <strong id="lblRadarInfoTitle">المؤشرات الميدانية للرادار 2D</strong>  
        <span id="lblRadarLinkedBadge" class="badge">مربوط بالرصد البصري</span>  
      </div>  
      <div id="lblRadarInfoBody" style="font-size: 0.85rem; color: #94a3b8; line-height: 1.65;">  
        • <strong>القرب النسبي:</strong> يُقدّر حسب حجم الهدف في الكاميرا (بعيد / متوسط / قريب جداً).<br>  
        • <strong>السرعة النسبية:</strong> تُقاس من معدل تغير زاوية الهدف في المجال مع صوت تأكيد فوري عند قفل الهدف.  
      </div>  
    </div>  
  </section>  
  
  <!-- تبويب 3: ملخص السجل والتقارير -->  
  <section id="tab-logs" class="tab-view">  
    <div class="stats">  
      <div class="stat-card">  
        <span id="lblStatAlerts">⚠️ الإنذارات</span>  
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
        <span id="lblBriefBadge" class="badge">محدّث تلقائياً</span>  
      </div>  
      <div id="sessionBriefText" class="summary-brief">  
        لم تبدأ جلسة الرصد بعد. عند التشغيل سيتم تلخيص أهم الأحداث والإنذارات هنا بشكل موجز.  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblEventsTitle">أبرز الأحداث واللقطات</strong>  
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
  
  <!-- تبويب 4: الإعدادات -->  
  <section id="tab-settings" class="tab-view">  
    <div class="panel">  
      <div class="setting-row">  
        <div class="setting-info">  
          <strong id="lblLangTitle">لغة التطبيق / Language</strong>  
          <span id="lblLangDesc">تبديل لغة الواجهة والرادار والتنبيهات بين العربية والإنجليزية</span>  
        </div>  
        <button id="langToggleBtn" class="lang-pill" onclick="toggleLanguage()">English</button>  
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
        يتم استبعاد الطيور والحمام تلقائياً مع اشتراط تأكيد 3 إطارات متتالية قبل إطلاق الإنذار.  
      </div>  
    </div>  
  
    <div class="panel">  
      <div class="section-head">  
        <strong id="lblAutoReportTitle">الإشعارات الفورية وملخص الجلسة</strong>  
        <span id="lblAutoReportBadge" class="badge">تلقائي</span>  
      </div>  
      <div id="lblAutoReportDesc" style="font-size: 0.84rem; color: #cbd5e1; line-height: 1.65;">  
        • تُرسل التنبيهات الفورية عند رصد هدف مؤكد بنسب ثقة مرتفعة.<br>  
        • يُرسل ملخص الجلسة تلقائياً عند مغادرة التطبيق أو كل 5 دقائق.  
      </div>  
    </div>  
  
    <div id="tgPanel" class="panel hidden-panel">  
      <div class="section-head">  
        <div>  
          <strong id="lblChannelTitle">📲 إعدادات قناة التنبيه (وضع المالك)</strong>  
          <span id="tgBadge" class="badge tg-badge">مربوط</span>  
        </div>  
        <div class="btn-group">  
          <button id="testChannelBtn" class="tg-btn" onclick="sendAlertTest()">إرسال تجريبي</button>  
          <button class="sec" onclick="toggleAutoAlerts()"><span id="lblAutoSend">الإرسال التلقائي:</span> <span id="tgAutoState">مفعّل</span></button>  
          <button id="hideChannelBtn" class="sec" onclick="hideTgPanel()">إخفاء</button>  
        </div>  
      </div>  
      <div class="tg-grid">  
        <input id="tgToken" class="tg-input" type="password" placeholder="Access Token" oninput="saveTgConfig()">  
        <input id="tgChatId" class="tg-input" type="text" placeholder="Destination ID" oninput="saveTgConfig()">  
      </div>  
      <div id="tgStatus" class="tg-status">بيانات قناة التنبيه مثبتة مسبقاً (اضغط على العنوان 5 مرات لإظهار أو إخفاء اللوحة).</div>  
    </div>  
  </section>  
</div>  
  
<!-- شريط التنقل السفلي للتطبيق -->  
<nav class="bottom-nav">  
  <button class="nav-item active" data-tab="tab-live" onclick="switchTab('tab-live', this)">  
    <span class="icon">📷</span>  
    <span id="navLive">الرصد</span>  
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
  
  const REQUIRED_CONFIRM_FRAMES = 3;  
  const MIN_SUMMARY_SECONDS = 15;  
  const PERIODIC_SUMMARY_SECONDS = 300;  
  
  const I18N = {  
    ar: {  
      appTitle: "🦅 منظومة صقر",  
      appSubtitle: "منصة الرصد البصري والرادار 2D المتكاملة",  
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
      statusActive: "منظومة صقر نشطة - المجال تحت المراقبة",  
      statusClear: "المجال آمن — الأجواء خالية",  
      statusStopped: "تم إيقاف المنظومة — اضغط «تشغيل المنظومة» للبدء من جديد",  
      statusVerifying: (s, t) => `جاري التحقق من عبور الهدف (${s}/${t})...`,  
      statusCrit: (r, sp, p) => `🚨 إنذار مرتفع: هدف (${r} / ${sp}) — ثقة ${p}%`,  
      statusWarn: (r, sp, p) => `⚠️ تحذير: عبور محتمل (${r} / ${sp}) — ثقة ${p}%`,  
      btnStart: "تشغيل المنظومة",  
      btnStop: "إيقاف المنظومة",  
      lblSound: "الصوت:",  
      soundOn: "مفعّل",  
      soundOff: "مكتوم",  
      btnTestAlarm: "اختبار الصوت",  
      btnSwitchCam: "تبديل الكاميرا",  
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
      lblRadarInfoTitle: "المؤشرات الميدانية للرادار 2D",  
      lblRadarLinkedBadge: "مربوط بالرصد البصري",  
      lblRadarInfoBody: "• <strong>القرب النسبي:</strong> يُقدّر حسب حجم الهدف في الكاميرا (بعيد / متوسط / قريب جداً).<br>• <strong>السرعة النسبية:</strong> تُقاس من معدل تغير زاوية الهدف في المجال مع صوت تأكيد فوري عند قفل الهدف.",  
      lblStatAlerts: "⚠️ الإنذارات",  
      lblStatPeak: "🎯 أعلى ثقة",  
      lblStatStart: "🕒 بدء الجلسة",  
      lblBriefTitle: "ملخص ما حدث في الجلسة",  
      lblBriefBadge: "محدّث تلقائياً",  
      briefEmpty: "لم تبدأ جلسة الرصد بعد. عند التشغيل سيتم تلخيص أهم الأحداث والإنذارات هنا بشكل موجز.",  
      briefNoAlerts: (t, loc) => `بدأت الجلسة الساعة ${t} (${loc}). الأجواء مستقرة ولم يُسجّل أي عبور أو إنذار حتى الآن.`,  
      briefWithAlerts: (t, loc, cnt, peak) => `بدأت الجلسة الساعة ${t} (${loc}). تم رصد وتوثيق ${cnt} حالة عبور مؤكدة، وبلغت أعلى نسبة ثقة ${peak}%.`,  
      briefLocOn: (c) => `في الموقع (${c})`,  
      briefLocOff: "مع إيقاف تحديد الموقع",  
      lblEventsTitle: "أبرز الأحداث واللقطات",  
      btnExportCsv: "تصدير CSV",  
      btnClearLogs: "مسح السجل",  
      logWaiting: "بانتظار بدء الرصد...",  
      logEmpty: "لا توجد أحداث مسجلة حالياً.",  
      logCleared: "تم تصفير الملخص والعدادات.",  
      noteStarted: "بدء جلسة الرصد والمراقبة",  
      noteStopped: "إيقاف المنظومة وإنهاء المراقبة",  
      levelCrit: "إنذار مرتفع",  
      levelWarn: "تحذير عبور",  
      levelSys: "نظام",  
      summaryAlertTitle: (lvl) => `${lvl}: رصد عبور هدف طائر`,  
      boxLabel: (pct) => `هدف طائر / مسيّرة (${pct}%)`,  
      lblLangTitle: "لغة التطبيق / Language",  
      lblLangDesc: "تبديل لغة الواجهة والرادار والتنبيهات بين العربية والإنجليزية",  
      langBtnText: "English",  
      lblGpsSettingTitle: "تحديد الموقع الجغرافي (GPS)",  
      lblGpsSettingDesc: "خيار اختياري لإرفاق الإحداثيات مع الإنذارات وملخص الجلسة",  
      gpsBtnOn: "مفعّل",  
      gpsBtnOff: "متوقف",  
      lblSensitivity: "حساسية الرصد:",  
      lblSensitivityDesc: "يتم استبعاد الطيور والحمام تلقائياً مع اشتراط تأكيد 3 إطارات متتالية قبل إطلاق الإنذار.",  
      lblAutoReportTitle: "الإشعارات الفورية وملخص الجلسة",  
      lblAutoReportBadge: "تلقائي",  
      lblAutoReportDesc: "• تُرسل التنبيهات الفورية عند رصد هدف مؤكد بنسب ثقة مرتفعة.<br>• يُرسل ملخص الجلسة تلقائياً عند مغادرة التطبيق أو كل 5 دقائق.",  
      lblChannelTitle: "📲 إعدادات قناة التنبيه (وضع المالك)",  
      badgeLinked: "مربوط",  
      badgeIncomplete: "غير مكتمل",  
      badgeConnected: "متصل ويعمل",  
      btnTestChannel: "إرسال تجريبي",  
      lblAutoSend: "الإرسال التلقائي:",  
      btnHideChannel: "إخفاء",  
      channelStatusDefault: "بيانات قناة التنبيه مثبتة مسبقاً (اضغط على العنوان 5 مرات لإظهار أو إخفاء اللوحة).",  
      channelSentPhoto: (t) => `✅ تم إرسال الإنذار بالصورة (${t})`,  
      channelSentMsg: (t) => `✅ تم إرسال الرسالة (${t})`,  
      channelErr: "❌ تعذّر الاتصال بالشبكة أثناء إرسال التنبيه.",  
      navLive: "الرصد",  
      navRadar: "الرادار 2D",  
      navLogs: "السجل",  
      navSettings: "الإعدادات",  
      locNotAvailable: "غير مفعّل / غير متوفر",  
      mapLabel: "الخريطة:",  
      msgTest: (loc, t) => `🦅 منظومة صقر:\nتم ربط قناة التنبيه بنجاح! النظام جاهز لإرسال تنبيهات الرصد الفورية.\nالموقع: ${loc}\nالوقت: ${t}`,  
      msgAlert: (pct, r, sp, loc, t) => `🚨 إنذار مرتفع — منظومة صقر\n• نسبة الثقة: ${pct}%\n• التقدير الميداني: ${r} (${sp})\n• الموقع: ${loc}\n• الوقت: ${t}`,  
      msgSummary: (reason, dur, cnt, peak, loc, t) =>  
        `📊 ملخص جلسة (${reason}) — منظومة صقر\n• مدة الجلسة: ${dur}\n• إجمالي الإنذارات: ${cnt}\n• أعلى نسبة ثقة: ${peak}\n• الموقع: ${loc}\n• الوقت: ${t}`,  
      reasonExit: "إنهاء / مغادرة الجلسة",  
      reasonPeriodic: "ملخص دوري 5 دقائق",  
      noneText: "لا يوجد"  
    },  
    en: {  
      appTitle: "🦅 Saqr System",  
      appSubtitle: "Integrated Visual Detection & 2D Radar Platform",  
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
      statusActive: "Saqr System Active — Airspace Under Surveillance",  
      statusClear: "Airspace Clear — No Threats Detected",  
      statusStopped: 'System Stopped — Tap "Start System" to resume',  
      statusVerifying: (s, t) => `Verifying aerial target (${s}/${t})...`,  
      statusCrit: (r, sp, p) => `🚨 HIGH ALERT: Target (${r} / ${sp}) — Confidence ${p}%`,  
      statusWarn: (r, sp, p) => `⚠️ WARNING: Possible Target (${r} / ${sp}) — Confidence ${p}%`,  
      btnStart: "Start System",  
      btnStop: "Stop System",  
      lblSound: "Audio:",  
      soundOn: "On",  
      soundOff: "Muted",  
      btnTestAlarm: "Test Tone",  
      btnSwitchCam: "Switch Camera",  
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
      lblRadarInfoTitle: "2D Radar Field Indicators",  
      lblRadarLinkedBadge: "Linked to Optical Feed",  
      lblRadarInfoBody: "• <strong>Est. Proximity:</strong> Estimated from target bounding box scale (Far / Medium / Very Close).<br>• <strong>Rel. Speed:</strong> Measured from angular velocity across the sector with instant lock-on tone.",  
      lblStatAlerts: "⚠️ Alerts",  
      lblStatPeak: "🎯 Peak Conf.",  
      lblStatStart: "🕒 Start Time",  
      lblBriefTitle: "Session Summary",  
      lblBriefBadge: "Auto-Updated",  
      briefEmpty: "Monitoring session has not started yet. Key events and alerts will be summarized here once active.",  
      briefNoAlerts: (t, loc) => `Session started at ${t} (${loc}). Airspace remains clear with zero confirmed alerts so far.`,  
      briefWithAlerts: (t, loc, cnt, peak) => `Session started at ${t} (${loc}). Detected and logged ${cnt} confirmed crossing event(s), reaching a peak confidence of ${peak}%.`,  
      briefLocOn: (c) => `at (${c})`,  
      briefLocOff: "with GPS disabled",  
      lblEventsTitle: "Key Events & Snapshots",  
      btnExportCsv: "Export CSV",  
      btnClearLogs: "Clear Log",  
      logWaiting: "Waiting to start monitoring...",  
      logEmpty: "No events recorded yet.",  
      logCleared: "Summary log and counters cleared.",  
      noteStarted: "Monitoring session started",  
      noteStopped: "System stopped & surveillance ended",  
      levelCrit: "High Alert",  
      levelWarn: "Crossing Warning",  
      levelSys: "System",  
      summaryAlertTitle: (lvl) => `${lvl}: Aerial target crossing detected`,  
      boxLabel: (pct) => `Drone / Aerial Target (${pct}%)`,  
      lblLangTitle: "App Language / لغة التطبيق",  
      lblLangDesc: "Switch UI, 2D radar, and alert messages between Arabic and English",  
      langBtnText: "العربية",  
      lblGpsSettingTitle: "GPS Location Tracking",  
      lblGpsSettingDesc: "Optional toggle to attach coordinates to alerts and session summaries",  
      gpsBtnOn: "Enabled",  
      gpsBtnOff: "Disabled",  
      lblSensitivity: "Detection Sensitivity:",  
      lblSensitivityDesc: "Birds and pigeons are automatically filtered out, requiring 3 consecutive frames to confirm an alert.",  
      lblAutoReportTitle: "Instant Alerts & Session Summary",  
      lblAutoReportBadge: "Automatic",  
      lblAutoReportDesc: "• Instant alerts are dispatched automatically upon high-confidence target confirmation.<br>• Session summaries are sent automatically upon exit or every 5 minutes.",  
      lblChannelTitle: "📲 Alert Channel Settings (Owner Mode)",  
      badgeLinked: "Linked",  
      badgeIncomplete: "Incomplete",  
      badgeConnected: "Connected",  
      btnTestChannel: "Send Test",  
      lblAutoSend: "Auto-Dispatch:",  
      btnHideChannel: "Hide",  
      channelStatusDefault: "Alert channel credentials are pre-configured (tap title 5 times to show or hide panel).",  
      channelSentPhoto: (t) => `✅ Alert with snapshot dispatched (${t})`,  
      channelSentMsg: (t) => `✅ Message dispatched (${t})`,  
      channelErr: "❌ Network error while dispatching alert.",  
      navLive: "Live",  
      navRadar: "2D Radar",  
      navLogs: "Summary",  
      navSettings: "Settings",  
      locNotAvailable: "Disabled / Unavailable",  
      mapLabel: "Map:",  
      msgTest: (loc, t) => `🦅 Saqr System:\nAlert channel linked successfully! Ready for instant field notifications.\nLocation: ${loc}\nTime: ${t}`,  
      msgAlert: (pct, r, sp, loc, t) => `🚨 HIGH ALERT — Saqr System\n• Confidence: ${pct}%\n• Field Estimate: ${r} (${sp})\n• Location: ${loc}\n• Time: ${t}`,  
      msgSummary: (reason, dur, cnt, peak, loc, t) =>  
        `📊 Session Summary (${reason}) — Saqr System\n• Duration: ${dur}\n• Total Alerts: ${cnt}\n• Peak Confidence: ${peak}\n• Location: ${loc}\n• Time: ${t}`,  
      reasonExit: "Session Exit",  
      reasonPeriodic: "5-Min Periodic Summary",  
      noneText: "None"  
    }  
  };  
  
  let currentLang = "ar";  
  let locationEnabled = true;  
  
  let model, audioCtx, soundOn = true, facing = "environment", stream;  
  let isSystemRunning = false;  
  let minScore = 0.45;  
  let lastBeepTime = 0;  
  let lastTgSendTime = 0;  
  let alertStreak = 0;  
  let lockSoundPlayedForStreak = false;  
  let alertTotal = 0;  
  let maxSessionPct = 0;  
  let sessionSeconds = 0;  
  let sessionStartTimeStr = "";  
  let lastPeriodicSummarySec = 0;  
  let summarySentForCurrentExit = false;  
  let timerIntervalId = null;  
  let tgAutoEnabled = true;  
  let titleTapCount = 0;  
  let eventRecords = [];  
  let activeAlertSummaryItem = null;  
  let currentLocation = null;  
  let geoWatchId = null;  
  
  // متغيرات الرادار 2D والمؤشرات الميدانية  
  let radarAngle = 90;  
  let radarStep = 2;  
  let radarTargets = [];  
  let prevTargetAngle = null;  
  let prevTargetTime = 0;  
  
  const video = document.getElementById("video");  
  const canvas = document.getElementById("canvas");  
  const ctx = canvas.getContext("2d");  
  const radarCanvas = document.getElementById("radarCanvas");  
  const rctx = radarCanvas.getContext("2d");  
  const statusEl = document.getElementById("status");  
  const videoWrap = document.getElementById("videoWrap");  
  const threatBadge = document.getElementById("threatBadge");  
  const gpsBadge = document.getElementById("gpsBadge");  
  const logList = document.getElementById("logList");  
  const timerEl = document.getElementById("sessionTimer");  
  const tgPanel = document.getElementById("tgPanel");  
  const tgTokenInput = document.getElementById("tgToken");  
  const tgChatIdInput = document.getElementById("tgChatId");  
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
  
  function applyLanguage() {  
    const dict = t();  
    document.documentElement.lang = currentLang;  
    document.documentElement.dir = currentLang === "ar" ? "rtl" : "ltr";  
    document.title = currentLang === "ar"  
      ? "منظومة صقر | الرصد الذكي والرادار 2D"  
      : "Saqr System | Smart Detection & 2D Radar";  
  
    document.getElementById("brandTitle").textContent = dict.appTitle;  
    document.getElementById("brandSubtitle").textContent = dict.appSubtitle;  
    document.getElementById("lblSession").textContent = dict.session;  
    document.getElementById("lblLocation").textContent = dict.location;  
    document.getElementById("lblState").textContent = dict.state;  
  
    updatePowerButtonUI();  
    document.getElementById("lblSound").textContent = dict.lblSound;  
    document.getElementById("soundState").textContent = soundOn ? dict.soundOn : dict.soundOff;  
    document.getElementById("testAlarmBtn").textContent = dict.btnTestAlarm;  
    document.getElementById("switchCamBtn").textContent = dict.btnSwitchCam;  
  
    document.getElementById("lblRadarAngle").textContent = dict.lblRadarAngle;  
    document.getElementById("lblRadarRange").textContent = dict.lblRadarRange;  
    document.getElementById("lblRadarSpeed").textContent = dict.lblRadarSpeed;  
    document.getElementById("lblRadarDir").textContent = dict.lblRadarDir;  
    if (!isSystemRunning || alertStreak < REQUIRED_CONFIRM_FRAMES) {  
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
    document.getElementById("tgStatus").textContent = dict.channelStatusDefault;  
    tgBadge.textContent = (tgTokenInput.value.trim() && tgChatIdInput.value.trim()) ? dict.badgeLinked : dict.badgeIncomplete;  
  
    document.getElementById("navLive").textContent = dict.navLive;  
    document.getElementById("navRadar").textContent = dict.navRadar;  
    document.getElementById("navLogs").textContent = dict.navLogs;  
    document.getElementById("navSettings").textContent = dict.navSettings;  
  
    if (!isSystemRunning) {  
      setThreatLevel("safe", sessionStartTimeStr ? dict.stateStopped : dict.stateSafe, "");  
      statusEl.textContent = sessionStartTimeStr ? dict.statusStopped : dict.statusReady;  
      statusEl.className = "status";  
    }  
  
    updateGpsUI();  
    updateSessionBrief();  
    renderSummaryLogs();  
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
  }  
  
  function getLocationText(withLink = true) {  
    if (!locationEnabled || !currentLocation) return t().locNotAvailable;  
    const coords = `${currentLocation.lat.toFixed(5)}, ${currentLocation.lng.toFixed(5)}`;  
    const unit = currentLang === "ar" ? "م" : "m";  
    const acc = currentLocation.accuracy ? ` (±${currentLocation.accuracy}${unit})` : "";  
    if (!withLink) return `${coords}${acc}`;  
    const mapUrl = `https://maps.google.com/?q=${currentLocation.lat},${currentLocation.lng}`;  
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
  
  function toggleAutoAlerts() {  
    tgAutoEnabled = !tgAutoEnabled;  
    document.getElementById("tgAutoState").textContent = tgAutoEnabled ? t().soundOn : t().gpsBtnOff;  
  }  
  
  function buildSummaryText(reasonLabel) {  
    const time = formatTimeNow(true);  
    const durationText = timerEl.textContent;  
    const peakText = maxSessionPct > 0 ? `${maxSessionPct}%` : t().noneText;  
    return t().msgSummary(reasonLabel, durationText, alertTotal, peakText, getLocationText(true), time);  
  }  
  
  async function sendChannelAlert(captionText, includePhoto = true, useKeepalive = false) {  
    const token = tgTokenInput.value.trim() || DEFAULT_CHANNEL_TOKEN.trim();  
    const chatId = tgChatIdInput.value.trim() || DEFAULT_CHANNEL_ID.trim();  
    if (!token || !chatId) return;  
  
    try {  
      if (includePhoto && video.videoWidth > 0) {  
        const snapCanvas = document.createElement("canvas");  
        snapCanvas.width = 480;  
        snapCanvas.height = Math.round((video.videoHeight / video.videoWidth) * 480) || 320;  
        const sctx = snapCanvas.getContext("2d");  
        sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);  
        sctx.drawImage(canvas, 0, 0, snapCanvas.width, snapCanvas.height);  
  
        const blob = await new Promise(resolve => snapCanvas.toBlob(resolve, "image/jpeg", 0.82));  
        const formData = new FormData();  
        formData.append("chat_id", chatId);  
        formData.append("photo", blob, "saqr-alert.jpg");  
        formData.append("caption", captionText);  
  
        const res = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {  
          method: "POST",  
          body: formData,  
          keepalive: useKeepalive  
        });  
        const data = await res.json();  
        if (data.ok) {  
          tgStatusEl.textContent = t().channelSentPhoto(formatTimeNow(true));  
          tgBadge.textContent = t().badgeConnected;  
        }  
      } else {  
        const res = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {  
          method: "POST",  
          headers: { "Content-Type": "application/json" },  
          body: JSON.stringify({ chat_id: chatId, text: captionText }),  
          keepalive: useKeepalive  
        });  
        const data = await res.json();  
        if (data.ok) {  
          tgStatusEl.textContent = t().channelSentMsg(formatTimeNow(true));  
          tgBadge.textContent = t().badgeConnected;  
        }  
      }  
    } catch (err) {  
      tgStatusEl.textContent = t().channelErr;  
    }  
  }  
  
  function triggerAutoExitSummary() {  
    if (!tgAutoEnabled) return;  
    if (sessionSeconds < MIN_SUMMARY_SECONDS) return;  
    if (summarySentForCurrentExit) return;  
  
    summarySentForCurrentExit = true;  
    sendChannelAlert(buildSummaryText(t().reasonExit), false, true);  
  }  
  
  document.addEventListener("visibilitychange", () => {  
    if (document.visibilityState === "hidden") {  
      triggerAutoExitSummary();  
    } else if (document.visibilityState === "visible") {  
      summarySentForCurrentExit = false;  
    }  
  });  
  
  window.addEventListener("pagehide", () => {  
    triggerAutoExitSummary();  
  });  
  
  function sendAlertTest() {  
    sendChannelAlert(t().msgTest(getLocationText(true), formatTimeNow(true)), false);  
  }  
  
  function startTimer() {  
    if (timerIntervalId !== null) return;  
    timerIntervalId = setInterval(() => {  
      if (!isSystemRunning) return;  
      sessionSeconds++;  
      const m = String(Math.floor(sessionSeconds / 60)).padStart(2, "0");  
      const s = String(sessionSeconds % 60).padStart(2, "0");  
      timerEl.textContent = `${m}:${s}`;  
  
      if (  
        tgAutoEnabled &&  
        sessionSeconds >= PERIODIC_SUMMARY_SECONDS &&  
        sessionSeconds - lastPeriodicSummarySec >= PERIODIC_SUMMARY_SECONDS  
      ) {  
        lastPeriodicSummarySec = sessionSeconds;  
        sendChannelAlert(buildSummaryText(t().reasonPeriodic), false);  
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
  
  function captureSnapshot() {  
    const snapCanvas = document.createElement("canvas");  
    snapCanvas.width = 160;  
    snapCanvas.height = 110;  
    const sctx = snapCanvas.getContext("2d");  
    sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);  
    sctx.drawImage(canvas, 0, 0, snapCanvas.width, snapCanvas.height);  
    return snapCanvas.toDataURL("image/jpeg", 0.72);  
  }  
  
  function getLocalizedRecordText(rec) {  
    if (rec.type === "start") return t().noteStarted;  
    if (rec.type === "stop") return t().noteStopped;  
    const lvl = rec.isCritical ? t().levelCrit : t().levelWarn;  
    return t().summaryAlertTitle(lvl);  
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
    eventRecords.slice(0, 8).forEach(rec => {  
      const li = document.createElement("li");  
      const span = document.createElement("span");  
      span.className = "log-text";  
      span.innerHTML = formatSummaryLine(rec);  
      li.appendChild(span);  
  
      if (rec.imgSrc) {  
        const img = document.createElement("img");  
        img.src = rec.imgSrc;  
        img.className = "snap-thumb";  
        img.alt = "Snapshot";  
        li.appendChild(img);  
      }  
      logList.appendChild(li);  
    });  
  }  
  
  function addSystemNote(type) {  
    eventRecords.unshift({  
      type,  
      time: formatTimeNow(true),  
      isCritical: false,  
      peakPct: 0,  
      rangeKey: "",  
      speedKey: "",  
      location: (locationEnabled && currentLocation) ? getLocationText(false) : "OFF",  
      imgSrc: ""  
    });  
    renderSummaryLogs();  
  }  
  
  function recordOrUpdateAlertSummary(isCritical, pct, rangeKey, speedKey) {  
    if (!activeAlertSummaryItem) {  
      alertTotal++;  
      document.getElementById("alertCount").textContent = alertTotal;  
  
      activeAlertSummaryItem = {  
        type: "alert",  
        time: formatTimeNow(true),  
        isCritical,  
        peakPct: pct,  
        rangeKey,  
        speedKey,  
        location: (locationEnabled && currentLocation) ? getLocationText(false) : "OFF",  
        imgSrc: captureSnapshot()  
      };  
      eventRecords.unshift(activeAlertSummaryItem);  
    } else {  
      activeAlertSummaryItem.rangeKey = rangeKey;  
      activeAlertSummaryItem.speedKey = speedKey;  
      if (pct > activeAlertSummaryItem.peakPct) {  
        activeAlertSummaryItem.peakPct = pct;  
        activeAlertSummaryItem.imgSrc = captureSnapshot();  
      }  
      if (isCritical) {  
        activeAlertSummaryItem.isCritical = true;  
      }  
    }  
  
    updateSessionBrief();  
    renderSummaryLogs();  
  }  
  
  function exportCSV() {  
    if (!eventRecords.length) return;  
    const headers = currentLang === "ar"  
      ? ["الوقت", "التصنيف", "أعلى نسبة ثقة", "القرب والسرعة", "الموقع", "ملخص الحدث"]  
      : ["Time", "Category", "Peak Confidence", "Proximity & Speed", "Location", "Event Summary"];  
  
    const rows = [  
      headers,  
      ...eventRecords.map(r => {  
        const cat = r.type !== "alert" ? t().levelSys : (r.isCritical ? t().levelCrit : t().levelWarn);  
        return [  
          r.time,  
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
    a.download = "saqr-summary-log.csv";  
    a.click();  
    URL.revokeObjectURL(url);  
  }  
  
  function clearLogs() {  
    alertTotal = 0;  
    alertStreak = 0;  
    lockSoundPlayedForStreak = false;  
    maxSessionPct = 0;  
    eventRecords = [];  
    radarTargets = [];  
    activeAlertSummaryItem = null;  
    document.getElementById("alertCount").textContent = "0";  
    document.getElementById("peakPctStat").textContent = "0%";  
    document.getElementById("radarRangeTxt").textContent = "—";  
    document.getElementById("radarSpeedTxt").textContent = "—";  
    updateSessionBrief();  
    logList.innerHTML = `<li><span class="log-text">${t().logCleared}</span></li>`;  
  }  
  
  // رسم وتحديث الرادار 2D باستمرار  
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
  
    const now = Date.now();  
    radarTargets = radarTargets.filter(tItem => now - tItem.time < 3500);  
  
    radarTargets.forEach(tItem => {  
      const ageRatio = 1 - (now - tItem.time) / 3500;  
      const tRad = (tItem.angle * Math.PI) / 180;  
      const dist = maxR * tItem.distRatio;  
      const tx = cx - Math.cos(tRad) * dist;  
      const ty = cy - Math.sin(tRad) * dist;  
  
      rctx.fillStyle = `rgba(239, 68, 68, ${0.35 * ageRatio})`;  
      rctx.beginPath();  
      rctx.arc(tx, ty, 14, 0, Math.PI * 2);  
      rctx.fill();  
  
      rctx.fillStyle = `rgba(248, 113, 113, ${Math.max(0.35, ageRatio)})`;  
      rctx.beginPath();  
      rctx.arc(tx, ty, 5.5, 0, Math.PI * 2);  
      rctx.fill();  
  
      rctx.fillStyle = "#fef2f2";  
      rctx.font = "bold 11px sans-serif";  
      rctx.fillText(`${tItem.pct}% (${Math.round(tItem.angle)}°)`, tx + 8, ty - 6);  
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
  
  function applyMirrorStyle() {  
    const isFront = facing === "user";  
    video.classList.toggle("mirrored", isFront);  
    canvas.classList.toggle("mirrored", isFront);  
  }  
  
  async function switchCamera() {  
    facing = facing === "environment" ? "user" : "environment";  
    if (!isSystemRunning) return;  
    if (stream) stream.getTracks().forEach(tr => tr.stop());  
    await initCamera();  
  }  
  
  async function initCamera() {  
    applyMirrorStyle();  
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
  
    isSystemRunning = true;  
    updatePowerButtonUI();  
    startTimer();  
    statusEl.textContent = t().statusActive;  
    statusEl.className = "status";  
    updateSessionBrief();  
    addSystemNote("start");  
    detectLoop();  
  }  
  
  function stopSystem() {  
    isSystemRunning = false;  
    stopTimer();  
    if (stream) {  
      stream.getTracks().forEach(tr => tr.stop());  
      stream = null;  
    }  
    video.srcObject = null;  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
    alertStreak = 0;  
    lockSoundPlayedForStreak = false;  
    prevTargetAngle = null;  
    prevTargetTime = 0;  
    activeAlertSummaryItem = null;  
  
    updatePowerButtonUI();  
    setThreatLevel("safe", t().stateStopped, "");  
    statusEl.textContent = t().statusStopped;  
    statusEl.className = "status";  
    videoWrap.className = "video-wrap";  
  
    document.getElementById("radarDirTxt").textContent = t().dirScanning;  
    document.getElementById("radarRangeTxt").textContent = "—";  
    document.getElementById("radarSpeedTxt").textContent = "—";  
  
    addSystemNote("stop");  
  }  
  
  async function detectLoop() {  
    if (!isSystemRunning) return;  
  
    const predictions = await model.detect(video);  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
    let foundAlertObj = false;  
    let maxAlertPct = 0;  
    let primaryTargetBox = null;  
  
    predictions.forEach(p => {  
      if (p.score < minScore) return;  
      const [x, y, w, h] = p.bbox;  
      const label = p.class;  
      const pct = Math.round(p.score * 100);  
  
      if (label === "bird") return;  
  
      const isFlyingOrTech = ["airplane", "kite", "frisbee", "remote"].includes(label);  
      if (!isFlyingOrTech) return;  
  
      if (pct < 52) return;  
  
      foundAlertObj = true;  
      if (pct > maxAlertPct) {  
        maxAlertPct = pct;  
        primaryTargetBox = [x, y, w, h];  
      }  
  
      ctx.strokeStyle = "#ef4444";  
      ctx.lineWidth = 3;  
      ctx.strokeRect(x, y, w, h);  
      ctx.fillStyle = "#ef4444";  
      ctx.font = "bold 17px sans-serif";  
      ctx.fillText(t().boxLabel(pct), x, y > 24 ? y - 6 : y + 20);  
    });  
  
    const now = Date.now();  
    if (foundAlertObj) {  
      alertStreak++;  
    } else {  
      alertStreak = 0;  
      lockSoundPlayedForStreak = false;  
      prevTargetAngle = null;  
      prevTargetTime = 0;  
      activeAlertSummaryItem = null;  
      document.getElementById("radarDirTxt").textContent = t().dirScanning;  
      document.getElementById("radarRangeTxt").textContent = "—";  
      document.getElementById("radarSpeedTxt").textContent = "—";  
    }  
  
    if (foundAlertObj && alertStreak >= REQUIRED_CONFIRM_FRAMES) {  
      if (!lockSoundPlayedForStreak) {  
        playLockConfirmTone();  
        lockSoundPlayedForStreak = true;  
      }  
  
      if (maxAlertPct > maxSessionPct) {  
        maxSessionPct = maxAlertPct;  
        document.getElementById("peakPctStat").textContent = `${maxSessionPct}%`;  
      }  
  
      let rangeKey = "rangeMed";  
      let speedKey = "speedMed";  
  
      if (primaryTargetBox && canvas.width > 0 && canvas.height > 0) {  
        const [bx, by, bw, bh] = primaryTargetBox;  
        const centerX = bx + bw / 2;  
        const frameArea = canvas.width * canvas.height;  
        const boxAreaRatio = (bw * bh) / frameArea;  
  
        let distRatio = 0.78;  
        if (boxAreaRatio >= 0.08) {  
          rangeKey = "rangeClose";  
          distRatio = 0.28;  
        } else if (boxAreaRatio >= 0.025) {  
          rangeKey = "rangeMed";  
          distRatio = 0.56;  
        } else {  
          rangeKey = "rangeFar";  
          distRatio = 0.84;  
        }  
  
        const normX = Math.max(0, Math.min(1, centerX / canvas.width));  
        const mappedAngle = 15 + normX * 150;  
  
        if (prevTargetAngle !== null && prevTargetTime > 0) {  
          const dtSec = Math.max(0.05, (now - prevTargetTime) / 1000);  
          const diff = mappedAngle - prevTargetAngle;  
          const degPerSec = Math.abs(diff) / dtSec;  
  
          if (degPerSec >= 35) {  
            speedKey = "speedFast";  
          } else if (degPerSec >= 10) {  
            speedKey = "speedMed";  
          } else {  
            speedKey = "speedSlow";  
          }  
  
          if (Math.abs(diff) > 2) {  
            document.getElementById("radarDirTxt").textContent = diff > 0 ? t().dirR2L : t().dirL2R;  
          } else {  
            document.getElementById("radarDirTxt").textContent = t().dirHover;  
          }  
        }  
        prevTargetAngle = mappedAngle;  
        prevTargetTime = now;  
  
        document.getElementById("radarRangeTxt").textContent = t()[rangeKey];  
        document.getElementById("radarSpeedTxt").textContent = t()[speedKey];  
  
        radarTargets.push({  
          angle: mappedAngle,  
          distRatio,  
          pct: maxAlertPct,  
          time: now  
        });  
      }  
  
      const rangeText = t()[rangeKey];  
      const speedText = t()[speedKey];  
      const isCritical = maxAlertPct >= 68;  
  
      if (isCritical) {  
        setThreatLevel("critical", t().stateCrit, "crit-badge");  
        statusEl.textContent = t().statusCrit(rangeText, speedText, maxAlertPct);  
        statusEl.className = "status alert";  
        videoWrap.className = "video-wrap danger";  
      } else {  
        setThreatLevel("warning", t().stateWarn, "warn-badge");  
        statusEl.textContent = t().statusWarn(rangeText, speedText, maxAlertPct);  
        statusEl.className = "status warning";  
        videoWrap.className = "video-wrap warning";  
      }  
  
      if (now - lastBeepTime > 1200) {  
        playAlertTone();  
        lastBeepTime = now;  
      }  
  
      if (tgAutoEnabled && isCritical && (now - lastTgSendTime > 8000)) {  
        lastTgSendTime = now;  
        sendChannelAlert(  
          t().msgAlert(maxAlertPct, rangeText, speedText, getLocationText(true), formatTimeNow(true)),  
          true  
        );  
      }  
  
      recordOrUpdateAlertSummary(isCritical, maxAlertPct, rangeKey, speedKey);  
    } else {  
      setThreatLevel("safe", t().stateSafe, "");  
      statusEl.textContent = foundAlertObj  
        ? t().statusVerifying(alertStreak, REQUIRED_CONFIRM_FRAMES)  
        : t().statusClear;  
      statusEl.className = "status";  
      videoWrap.className = "video-wrap";  
    }  
  
    if (isSystemRunning) {  
      requestAnimationFrame(detectLoop);  
    }  
  }  
  
  applyLanguage();  
</script>  
</body>  
</html>  
