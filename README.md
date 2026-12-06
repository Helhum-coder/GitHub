-- ====================================================
-- HybridOS by Helbss : ::root.By.Helbss©::
-- FUTURISTA + ORIGINAL + MULTIDIOMA
-- es / en / it / pt / fr / urdu
-- ====================================================

property helbssFolderName : "::root.By.Helbss©::"

set userHomePOSIX to POSIX path of (path to home folder)
set targetDirPOSIX to userHomePOSIX & helbssFolderName
set targetFilePOSIX to targetDirPOSIX & "/index-hybridos-futurista.html"

do shell script "mkdir -p " & quoted form of targetDirPOSIX

set htmlPayload to "<!DOCTYPE html>
<html lang=\"es\" data-helbss-root=\"::root.By.Helbss©::\">
<head>
  <meta charset=\"UTF-8\">
  <meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\">
  <meta name=\"author\" content=\"::root.By.Helbss©::\">
  <title>HybridOS by Helbss ::root.By.Helbss©::</title>
  <style>
    :root {
      --canvas: #050608;
      --surface: rgba(18,20,22,0.82);
      --ink: #e8e6e0;
      --ink-soft: #9a9a92;
      --line: #2a2e33;
      --line-bold: #e8e6e0;
      --stone: #1a1d20;
      --accent: #5eead4;
      --accent2: #22d3ee;
      --accent3: #a78bfa;
    }
    body[data-theme=\"light\"] {
      --canvas: #edece8;
      --surface: rgba(247,246,242,0.92);
      --ink: #1a1918;
      --ink-soft: #6e6c67;
      --line: #cfcdc6;
      --line-bold: #1a1918;
      --stone: #e3e1da;
      --accent: #0d9488;
      --accent2: #0369a1;
      --accent3: #7c3aed;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: var(--canvas);
      color: var(--ink);
      font-family: \"Courier New\", Courier, monospace;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 20px;
      overflow-x: hidden;
      transition: background 0.4s, color 0.4s;
    }
    /* AURA FUTURISTA */
    #helbss-stars { position: fixed; inset: 0; z-index: 0; pointer-events: none; }
    .helbss-aura { position: fixed; width: 520px; height: 520px; border-radius: 50%; filter: blur(90px); opacity: 0.35; z-index: 0; pointer-events: none; animation: float 9s ease-in-out infinite; }
    .aura-1 { background: var(--accent); top: -120px; left: -100px; }
    .aura-2 { background: var(--accent3); bottom: -140px; right: -100px; animation-delay: -4s; }
    @keyframes float { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(40px,30px) scale(1.15); } }
    .helbss-monolith {
      position: relative; z-index: 1;
      background: var(--surface);
      backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px);
      border: 1.5px solid var(--line-bold);
      width: 100%; max-width: 920px;
      display: grid; grid-template-columns: 56px 1fr;
      box-shadow: 0 0 0 1px var(--accent), 0 0 50px rgba(94,234,212,0.18);
    }
    .helbss-spine { border-right: 1.5px solid var(--line-bold); background: var(--stone); display: flex; flex-direction: column; justify-content: space-between; align-items: center; padding: 20px 0; }
    .helbss-spine-text { writing-mode: vertical-rl; transform: rotate(180deg); font-size: 0.72rem; letter-spacing: 3px; color: var(--accent); }
    .helbss-pulse { width: 10px; height: 10px; background: var(--accent); border-radius: 50%; box-shadow: 0 0 12px var(--accent); animation: pulse 1.6s infinite; }
    @keyframes pulse { 0%,100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.4; transform: scale(1.5); } }
    .helbss-core { display: flex; flex-direction: column; min-width: 0; }
    .helbss-topbar { padding: 22px 28px; border-bottom: 1.5px solid var(--line-bold); display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 12px; }
    .helbss-title { font-size: 1.45rem; font-weight: 700; line-height: 1.1; }
    .helbss-title span {
      display: block; font-size: 0.85rem; letter-spacing: 3px; margin-top: 4px;
      background: linear-gradient(90deg, var(--accent), var(--accent2), var(--accent3), var(--accent));
      background-size: 300% 100%; -webkit-background-clip: text; background-clip: text; color: transparent;
      animation: holo 5s linear infinite;
    }
    @keyframes holo { to { background-position: 300% 0; } }
    .helbss-live { text-align: right; font-size: 0.72rem; color: var(--ink-soft); line-height: 1.6; }
    .helbss-live b { color: var(--accent); font-size: 0.95rem; }
    .helbss-tag { font-size: 0.72rem; border: 1px solid var(--accent); color: var(--accent); padding: 3px 10px; }
    .helbss-bar { display: flex; gap: 8px; flex-wrap: wrap; padding: 12px 28px; border-bottom: 1px solid var(--line); background: var(--stone); align-items: center; justify-content: space-between; }
    .helbss-lang { display: flex; gap: 6px; flex-wrap: wrap; }
    .helbss-lang button, .helbss-theme-btn { font-family: inherit; font-size: 0.7rem; padding: 6px 10px; background: transparent; color: var(--ink); border: 1px solid var(--line); cursor: pointer; }
    .helbss-lang button.active, .helbss-lang button:hover, .helbss-theme-btn:hover { background: var(--accent); color: #050608; border-color: var(--accent); }
    .helbss-matrix { display: grid; grid-template-columns: 1fr 1fr 1fr; border-bottom: 1.5px solid var(--line-bold); }
    .helbss-cell { padding: 18px 22px; border-right: 1px solid var(--line); }
    .helbss-cell:last-child { border-right: none; }
    .helbss-cell-title { font-size: 0.65rem; text-transform: uppercase; letter-spacing: 2px; color: var(--ink-soft); margin-bottom: 8px; display: block; }
    .helbss-cell-data { font-size: 0.8rem; word-break: break-all; }
    .helbss-ring { width: 54px; height: 54px; border-radius: 50%; border: 3px solid var(--line); border-top-color: var(--accent); display: grid; place-items: center; font-size: 0.65rem; animation: spin 3s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
    .helbss-controls { padding: 18px 28px; border-bottom: 1.5px solid var(--line-bold); display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 10px; background: var(--canvas); }
    .helbss-btn { font-family: inherit; font-size: 0.72rem; padding: 12px 14px; border: 1.5px solid var(--line-bold); background: var(--surface); color: var(--ink); cursor: pointer; text-align: left; display: flex; flex-direction: column; gap: 4px; position: relative; overflow: hidden; transition: 0.2s; }
    .helbss-btn::after { content: \"\"; position: absolute; left: 0; top: 0; height: 100%; width: 0; background: linear-gradient(90deg, var(--accent), var(--accent2)); opacity: 0.25; transition: 0.25s; }
    .helbss-btn:hover::after { width: 100%; }
    .helbss-btn:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(0,0,0,0.35); }
    .helbss-btn strong, .helbss-btn span { position: relative; z-index: 1; }
    .helbss-terminal { background: var(--stone); padding: 18px 28px; display: flex; flex-direction: column; gap: 12px; }
    .helbss-log { height: 175px; overflow-y: auto; font-size: 0.78rem; border: 1px solid var(--line); background: var(--surface); padding: 12px 14px; }
    .helbss-footer { padding: 12px 28px; font-size: 0.65rem; letter-spacing: 1px; color: var(--ink-soft); text-align: center; }
    @media (max-width: 640px) { .helbss-monolith { grid-template-columns: 1fr; } .helbss-spine { display: none; } .helbss-matrix { grid-template-columns: 1fr; } .helbss-cell { border-right: none; border-bottom: 1px solid var(--line); } }
  </style>
</head>
<body data-theme=\"dark\">
  <canvas id=\"helbss-stars\"></canvas>
  <div class=\"helbss-aura aura-1\"></div>
  <div class=\"helbss-aura aura-2\"></div>
  <main class=\"helbss-monolith\">
    <aside class=\"helbss-spine\">
      <span class=\"helbss-pulse\"></span>
      <span class=\"helbss-spine-text\">HybridOS by Helbss // 2026</span>
      <span style=\"font-size: 0.7rem; color: var(--accent);\">03</span>
    </aside>
    <section class=\"helbss-core\">
      <header class=\"helbss-topbar\">
        <div>
          <h1 class=\"helbss-title\">::root.By.Helbss©::<span>HybridOS by Helbss</span></h1>
          <div style=\"margin-top: 10px;\"><span class=\"helbss-tag\" data-i18n=\"node\">NODO LOCAL</span></div>
        </div>
        <div class=\"helbss-live\">
          <div><b id=\"helbss-clock\">00:00:00</b></div>
          <div id=\"helbss-date\">—</div>
          <div><span data-i18n=\"battery\">BATERÍA</span>: <span id=\"helbss-battery\">—</span> | <span data-i18n=\"online\">RED</span>: <span id=\"helbss-online\">—</span></div>
        </div>
      </header>
      <div class=\"helbss-bar\">
        <div class=\"helbss-lang\">
          <button data-lang=\"es\" class=\"active\">ES</button>
          <button data-lang=\"en\">EN</button>
          <button data-lang=\"it\">IT</button>
          <button data-lang=\"pt\">PT</button>
          <button data-lang=\"fr\">FR</button>
          <button data-lang=\"ur\">URDU</button>
        </div>
        <button class=\"helbss-theme-btn\" onclick=\"HelbssCore.toggleTheme()\" data-i18n=\"theme\">◐ CLARO / OSCURO</button>
      </div>
      <div class=\"helbss-matrix\">
        <div class=\"helbss-cell\">
          <span class=\"helbss-cell-title\" data-i18n=\"origin\">01 / ORIGEN</span>
          <div class=\"helbss-cell-data\" id=\"helbss-origin-path\">—</div>
        </div>
        <div class=\"helbss-cell\">
          <span class=\"helbss-cell-title\" data-i18n=\"engine\">02 / MOTOR</span>
          <div class=\"helbss-cell-data\" id=\"helbss-engine-info\">—</div>
        </div>
        <div class=\"helbss-cell\" style=\"display:flex; gap:12px; align-items:center;\">
          <div class=\"helbss-ring\"><span id=\"helbss-cpu\">—</span></div>
          <div><span class=\"helbss-cell-title\" data-i18n=\"core\">03 / NÚCLEO</span><div class=\"helbss-cell-data\" id=\"helbss-cores\">—</div></div>
        </div>
      </div>
      <div class=\"helbss-controls\">
        <button class=\"helbss-btn\" onclick=\"HelbssCore.exec('audit')\"><strong data-i18n=\"audit\">AUDITAR WEBGL</strong><span>01 // GPU</span></button>
        <button class=\"helbss-btn\" onclick=\"HelbssCore.exec('specs')\"><strong data-i18n=\"inspect\">INSPECCIONAR</strong><span>02 // <span data-i18n=\"core2\">NÚCLEO</span></span></button>
        <button class=\"helbss-btn\" onclick=\"HelbssCore.exec('export')\"><strong data-i18n=\"export\">EXPORTAR</strong><span>03 // <span data-i18n=\"logLabel\">REGISTRO</span></span></button>
        <button class=\"helbss-btn\" onclick=\"HelbssCore.exec('clear')\"><strong data-i18n=\"clear\">LIMPIAR</strong><span>04 // <span data-i18n=\"console\">CONSOLA</span></span></button>
        <button class=\"helbss-btn\" onclick=\"HelbssCore.exec('future')\"><strong data-i18n=\"future\">MODO FUTURO</strong><span>05 // <span data-i18n=\"holo\">HOLO</span></span></button>
        <button class=\"helbss-btn\" onclick=\"HelbssCore.exec('copy')\"><strong data-i18n=\"copy\">COPIAR RUTA</strong><span>06 // <span data-i18n=\"path\">RUTA</span></span></button>
      </div>
      <div class=\"helbss-terminal\">
        <div class=\"helbss-log\" id=\"helbss-log\"></div>
      </div>
      <div class=\"helbss-footer\">rootByHelbss© | ElMayordomoAppByHelbss© | YoSoyHelbss© | HybridOS_Constellation | 2026UpGrade LOCKED</div>
    </section>
  </main>
  <script>
    document.getElementById('helbss-origin-path').textContent = window.location.pathname;
    document.getElementById('helbss-engine-info').textContent = navigator.platform + ' | ' + navigator.language;
    document.getElementById('helbss-cores').textContent = (navigator.hardwareConcurrency || 'N/A') + ' cores';
    document.getElementById('helbss-cpu').textContent = (navigator.hardwareConcurrency || '?');
    // Reloj vivo + red + bateria
    function tick() {
      var d = new Date();
      document.getElementById('helbss-clock').textContent = d.toLocaleTimeString();
      document.getElementById('helbss-date').textContent = d.toLocaleDateString();
      document.getElementById('helbss-online').textContent = navigator.onLine ? 'ONLINE' : 'OFFLINE';
    }
    setInterval(tick, 1000); tick();
    if (navigator.getBattery) { navigator.getBattery().then(function(b) { document.getElementById('helbss-battery').textContent = Math.round(b.level * 100) + '%'; }); }
    // Particulas
    var cv = document.getElementById('helbss-stars'), ctx = cv.getContext('2d'), pts = [];
    function resize() { cv.width = innerWidth; cv.height = innerHeight; pts = Array.from({length: 70}, function() { return { x: Math.random()*cv.width, y: Math.random()*cv.height, r: Math.random()*1.8+0.3, s: Math.random()*0.4+0.1 }; }); }
    resize(); addEventListener('resize', resize);
    (function draw() { ctx.clearRect(0,0,cv.width,cv.height); ctx.fillStyle = document.body.getAttribute('data-theme') === 'dark' ? 'rgba(94,234,212,0.7)' : 'rgba(13,148,136,0.6)'; pts.forEach(function(p) { p.y -= p.s; if (p.y < 0) p.y = cv.height; ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI*2); ctx.fill(); }); requestAnimationFrame(draw); })();
    const I18N = {
      es: { node:'NODO LOCAL', origin:'01 / ORIGEN', engine:'02 / MOTOR', core:'03 / NÚCLEO', core2:'NÚCLEO', audit:'AUDITAR WEBGL', inspect:'INSPECCIONAR', export:'EXPORTAR', clear:'LIMPIAR', future:'MODO FUTURO', copy:'COPIAR RUTA', logLabel:'REGISTRO', console:'CONSOLA', holo:'HOLO', path:'RUTA', theme:'◐ CLARO / OSCURO', battery:'BATERÍA', online:'RED', init:'HybridOS futurista inicializado.', cores:'Núcleos lógicos: ', webglOn:'WebGL activo: ', webglOff:'WebGL no disponible', exported:'Registro preparado en memoria local.', futureOn:'Modo FUTURO activado: holo + aura al máximo.', copied:'Ruta copiada al portapapeles.' },
      en: { node:'LOCAL NODE', origin:'01 / ORIGIN', engine:'02 / ENGINE', core:'03 / CORE', core2:'CORE', audit:'AUDIT WEBGL', inspect:'INSPECT', export:'EXPORT', clear:'CLEAR', future:'FUTURE MODE', copy:'COPY PATH', logLabel:'LOG', console:'CONSOLE', holo:'HOLO', path:'PATH', theme:'◐ LIGHT / DARK', battery:'BATTERY', online:'NET', init:'Futuristic HybridOS initialized.', cores:'Logical cores: ', webglOn:'WebGL active: ', webglOff:'WebGL not available', exported:'Log prepared in local memory.', futureOn:'FUTURE mode ON: holo + aura max.', copied:'Path copied to clipboard.' },
      it: { node:'NODO LOCALE', origin:'01 / ORIGINE', engine:'02 / MOTORE', core:'03 / NUCLEO', core2:'NUCLEO', audit:'VERIFICA WEBGL', inspect:'ISPEZIONA', export:'ESPORTA', clear:'PULISCI', future:'MODALITÀ FUTURO', copy:'COPIA PERCORSO', logLabel:'REGISTRO', console:'CONSOLE', holo:'HOLO', path:'PERCORSO', theme:'◐ CHIARO / SCURO', battery:'BATTERIA', online:'RETE', init:'HybridOS futuristico inizializzato.', cores:'Core logici: ', webglOn:'WebGL attivo: ', webglOff:'WebGL non disponibile', exported:'Registro preparato in memoria locale.', futureOn:'Modalità FUTURO attiva.', copied:'Percorso copiato.' },
      pt: { node:'NÓ LOCAL', origin:'01 / ORIGEM', engine:'02 / MOTOR', core:'03 / NÚCLEO', core2:'NÚCLEO', audit:'AUDITAR WEBGL', inspect:'INSPECIONAR', export:'EXPORTAR', clear:'LIMPAR', future:'MODO FUTURO', copy:'COPIAR CAMINHO', logLabel:'REGISTRO', console:'CONSOLE', holo:'HOLO', path:'CAMINHO', theme:'◐ CLARO / ESCURO', battery:'BATERIA', online:'REDE', init:'HybridOS futurista inicializado.', cores:'Núcleos lógicos: ', webglOn:'WebGL ativo: ', webglOff:'WebGL não disponível', exported:'Registro preparado na memória local.', futureOn:'Modo FUTURO ativado.', copied:'Caminho copiado.' },
      fr: { node:'NOEUD LOCAL', origin:'01 / ORIGINE', engine:'02 / MOTEUR', core:'03 / NOYAU', core2:'NOYAU', audit:'AUDITER WEBGL', inspect:'INSPECTER', export:'EXPORTER', clear:'EFFACER', future:'MODE FUTUR', copy:'COPIER CHEMIN', logLabel:'JOURNAL', console:'CONSOLE', holo:'HOLO', path:'CHEMIN', theme:'◐ CLAIR / SOMBRE', battery:'BATTERIE', online:'RÉSEAU', init:'HybridOS futuriste initialisé.', cores:'Coeurs logiques : ', webglOn:'WebGL actif : ', webglOff:'WebGL non disponible', exported:'Journal préparé en mémoire locale.', futureOn:'Mode FUTUR activé.', copied:'Chemin copié.' },
      ur: { node:'مقامی نوڈ', origin:'01 / ماخذ', engine:'02 / انجن', core:'03 / کور', core2:'کور', audit:'WEBGL آڈٹ', inspect:'معائنہ', export:'برآمد', clear:'صاف', future:'مستقبل موڈ', copy:'راستہ کاپی', logLabel:'ریکارڈ', console:'کنسول', holo:'ہولو', path:'راستہ', theme:'◐ روشن / تاریک', battery:'بیٹری', online:'نیٹ', init:'مستقبل کا HybridOS شروع ہو گیا۔', cores:'منطقی کورز: ', webglOn:'WebGL فعال: ', webglOff:'WebGL دستیاب نہیں', exported:'ریکارڈ مقامی میموری میں تیار ہے۔', futureOn:'مستقبل موڈ فعال۔', copied:'راستہ کاپی ہو گیا۔' }
    };
    let currentLang = 'es';
    function setLang(lang) {
      currentLang = lang;
      document.documentElement.lang = lang;
      document.querySelectorAll('[data-i18n]').forEach(function(el) {
        var key = el.getAttribute('data-i18n');
        if (I18N[lang][key]) el.textContent = I18N[lang][key];
      });
      document.querySelectorAll('.helbss-lang button').forEach(function(b) { b.classList.toggle('active', b.getAttribute('data-lang') === lang); });
      document.body.dir = (lang === 'ur') ? 'rtl' : 'ltr';
    }
    document.querySelectorAll('.helbss-lang button').forEach(function(btn) { btn.addEventListener('click', function() { setLang(btn.getAttribute('data-lang')); }); });
    const HelbssCore = {
      log(msg) { const box = document.getElementById('helbss-log'); box.innerHTML += '<div>> ' + msg + '</div>'; box.scrollTop = box.scrollHeight; },
      toggleTheme() {
        var b = document.body;
        var next = b.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
        b.setAttribute('data-theme', next);
        this.log(next === 'dark' ? 'Tema: OSCURO / HybridOS' : 'Tema: CLARO / Original');
      },
      exec(cmd) {
        const t = I18N[currentLang];
        if (cmd === 'clear') { document.getElementById('helbss-log').innerHTML = ''; return; }
        if (cmd === 'specs') { this.log(t.cores + (navigator.hardwareConcurrency || 'N/A')); }
        if (cmd === 'audit') { const c = document.createElement('canvas'); const gl = c.getContext('webgl'); this.log(gl ? t.webglOn + gl.getParameter(gl.VERSION) : t.webglOff); }
        if (cmd === 'export') { this.log(t.exported); }
        if (cmd === 'future') { document.querySelectorAll('.helbss-aura').forEach(function(a) { a.style.opacity = '0.6'; }); this.log(t.futureOn); }
        if (cmd === 'copy') { if (navigator.clipboard) { navigator.clipboard.writeText(window.location.pathname).then(function() { HelbssCore.log(t.copied); }); } else { HelbssCore.log(window.location.pathname); } }
      }
    };
    HelbssCore.log(I18N.es.init);
  </script>
</body>
</html>"

do shell script "cat << 'EOF' > " & quoted form of targetFilePOSIX & "
" & htmlPayload & "
EOF"

do shell script "open " & quoted form of targetFilePOSIX
