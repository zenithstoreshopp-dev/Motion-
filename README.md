<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Motion Studio — Typographie Cinétique</title>
  <style>
    :root {
      --yellow: #FFFC00;
      --black: #000000;
      --white: #FFFFFF;
      --panel: #111111;
      --border: #262626;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--black);
      color: var(--white);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      padding: 14px;
      line-height: 1.4;
    }

    .app {
      max-width: 500px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    /* En-tête */
    .header {
      background: var(--yellow);
      color: var(--black);
      padding: 12px 16px;
      border-radius: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 900;
    }

    .header-title {
      font-size: 16px;
      letter-spacing: -0.3px;
    }

    .header-badge {
      background: var(--black);
      color: var(--yellow);
      font-size: 11px;
      padding: 4px 8px;
      border-radius: 6px;
      text-transform: uppercase;
    }

    /* Scène d'aperçu */
    .stage-container {
      background: #080808;
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
    }

    .stage-toolbar {
      width: 100%;
      display: flex;
      justify-content: space-between;
      gap: 6px;
    }

    .stage {
      position: relative;
      width: 100%;
      max-width: 310px;
      aspect-ratio: 9 / 16;
      background: var(--black);
      border: 2px solid var(--yellow);
      border-radius: 18px;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 18px;
      text-align: center;
      transition: all 0.25s ease;
    }

    .stage.format-wide {
      aspect-ratio: 16 / 9;
      max-width: 100%;
    }

    .stage.pos-top {
      align-items: flex-start;
      padding-top: 56px;
    }

    .stage.pos-bottom {
      align-items: flex-end;
      padding-bottom: 64px;
    }

    .stage.fullscreen-mode {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      max-width: none;
      border: none;
      border-radius: 0;
      z-index: 9999;
    }

    .exit-fs-btn {
      display: none;
      position: fixed;
      top: 16px;
      right: 16px;
      z-index: 10000;
      background: rgba(255, 252, 0, 0.9);
      color: var(--black);
      border: none;
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 12px;
      font-weight: 900;
      cursor: pointer;
    }

    .stage.fullscreen-mode + .exit-fs-btn {
      display: block;
    }

    /* Repères TikTok / Reels */
    .safe-guide {
      position: absolute;
      inset: 44px 14px 54px 14px;
      border: 1px dashed rgba(255, 255, 255, 0.14);
      border-radius: 10px;
      pointer-events: none;
    }

    .stage.fullscreen-mode .safe-guide {
      display: none;
    }

    /* Texte Cinétique */
    .kinetic-text {
      font-size: 32px;
      font-weight: 900;
      text-transform: uppercase;
      color: var(--yellow);
      line-height: 1.15;
      letter-spacing: -0.5px;
      word-break: break-word;
      will-change: transform, opacity;
    }

    .kinetic-text.color-white {
      color: var(--white);
    }

    .kinetic-text.color-badge-yellow {
      background: var(--yellow);
      color: var(--black);
      padding: 10px 16px;
      border-radius: 10px;
    }

    .kinetic-text.color-badge-white {
      background: var(--white);
      color: var(--black);
      padding: 10px 16px;
      border-radius: 10px;
    }

    /* Animations */
    .anim-impact {
      animation: animImpact var(--dur, 0.35s) var(--ease, cubic-bezier(0.2, 1.4, 0.4, 1)) var(--delay, 0s) both;
    }

    .anim-snap {
      animation: animSnap var(--dur, 0.4s) var(--ease, cubic-bezier(0.22, 1.25, 0.36, 1)) var(--delay, 0s) both;
    }

    .anim-slide {
      animation: animSlide var(--dur, 0.45s) var(--ease, ease-out) var(--delay, 0s) both;
    }

    .anim-pulse {
      animation: animPulse var(--dur, 0.5s) ease-in-out var(--delay, 0s) infinite alternate;
    }

    .anim-wave {
      animation: animWave var(--dur, 0.6s) ease-out var(--delay, 0s) both;
    }

    @keyframes animImpact {
      0% { opacity: 0; transform: scale(1.85); }
      100% { opacity: 1; transform: scale(1); }
    }

    @keyframes animSnap {
      0% { opacity: 0; transform: translateY(34px) scale(0.88); }
      70% { opacity: 1; transform: translateY(-6px) scale(1.03); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }

    @keyframes animSlide {
      0% { opacity: 0; transform: translateX(-48px); }
      100% { opacity: 1; transform: translateX(0); }
    }

    @keyframes animPulse {
      0% { transform: scale(1); }
      100% { transform: scale(1.08); }
    }

    @keyframes animWave {
      0% { opacity: 0; letter-spacing: 8px; transform: translateY(14px); }
      100% { opacity: 1; letter-spacing: -0.5px; transform: translateY(0); }
    }

    /* Panneaux de contrôle */
    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .section-label {
      font-size: 11px;
      font-weight: 800;
      color: var(--yellow);
      text-transform: uppercase;
      letter-spacing: 0.6px;
    }

    input[type="text"],
    select {
      width: 100%;
      background: var(--black);
      color: var(--white);
      border: 1px solid #383838;
      border-radius: 10px;
      padding: 11px 12px;
      font-size: 15px;
      font-weight: 700;
      outline: none;
    }

    input[type="text"]:focus,
    select:focus {
      border-color: var(--yellow);
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
    }

    .btn {
      border: none;
      border-radius: 9px;
      padding: 9px 12px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    .btn-yellow {
      background: var(--yellow);
      color: var(--black);
    }

    .btn-white {
      background: var(--white);
      color: var(--black);
    }

    .btn-dark {
      background: #1F1F1F;
      color: var(--white);
      border: 1px solid #333;
    }

    .btn-dark.active {
      background: var(--yellow);
      color: var(--black);
      border-color: var(--yellow);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .slider-box {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .slider-top {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      font-weight: 700;
    }

    .slider-val {
      color: var(--yellow);
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--yellow);
    }

    pre {
      background: #070707;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
      font-size: 11px;
      color: var(--yellow);
      overflow-x: auto;
      white-space: pre-wrap;
    }

    .copy-feedback {
      font-size: 12px;
      color: var(--yellow);
      font-weight: 700;
      min-height: 16px;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <div class="header-title">MOTION STUDIO</div>
      <div class="header-badge">9:16 • PRO</div>
    </div>

    <!-- Scène d'aperçu -->
    <div class="stage-container">
      <div class="stage-toolbar">
        <div class="btn-group">
          <button id="btn916" class="btn btn-dark active" type="button" onclick="setFormat('916')">9:16</button>
          <button id="btnWide" class="btn btn-dark" type="button" onclick="setFormat('wide')">Large</button>
        </div>
        <div class="btn-group">
          <button class="btn btn-white" type="button" onclick="replay()">Rejouer</button>
          <button class="btn btn-yellow" type="button" onclick="toggleFullscreen()">Plein Écran</button>
        </div>
      </div>

      <div id="stage" class="stage pos-center">
        <div class="safe-guide"></div>
        <div id="kineticText" class="kinetic-text anim-impact">UNE FAIM DE LOUP ?</div>
      </div>
      <button class="exit-fs-btn" type="button" onclick="toggleFullscreen()">Quitter</button>
    </div>

    <!-- Raccourcis Restaurant Sénégalais -->
    <div class="card">
      <div class="section-label">1. Textes rapides — Restaurant Sénégalais</div>
      <div class="btn-group">
        <button class="btn btn-yellow" type="button" onclick="loadQuick('UNE FAIM DE LOUP ?', 'anim-impact', 0.35)">1. Hook</button>
        <button class="btn btn-dark" type="button" onclick="loadQuick('RESTAURANT SÉNÉGALAIS', 'anim-snap', 0.40)">2. Nom</button>
        <button class="btn btn-dark" type="button" onclick="loadQuick('PLATS MAISON • BURGERS • PIZZA', 'anim-slide', 0.45)">3. Carte</button>
        <button class="btn btn-dark" type="button" onclick="loadQuick('COMMANDE SUR WHATSAPP', 'anim-pulse', 0.50)">4. Action</button>
        <button class="btn btn-white" type="button" onclick="loadQuick('+226 76 82 81 79', 'anim-impact', 0.35)">5. WhatsApp</button>
      </div>

      <div class="section-label">Texte personnalisé</div>
      <input id="textInput" type="text" value="UNE FAIM DE LOUP ?" oninput="updateText()" />
    </div>

    <!-- Préréglages & Réglages -->
    <div class="card">
      <div class="section-label">2. Style d'animation</div>
      <div class="btn-group" id="presetButtons">
        <button class="btn btn-dark active" data-anim="anim-impact" type="button" onclick="selectAnim('anim-impact', this)">Impact Brutal</button>
        <button class="btn btn-dark" data-anim="anim-snap" type="button" onclick="selectAnim('anim-snap', this)">Rebond Snap</button>
        <button class="btn btn-dark" data-anim="anim-slide" type="button" onclick="selectAnim('anim-slide', this)">Glissement</button>
        <button class="btn btn-dark" data-anim="anim-pulse" type="button" onclick="selectAnim('anim-pulse', this)">Pulsation</button>
        <button class="btn btn-dark" data-anim="anim-wave" type="button" onclick="selectAnim('anim-wave', this)">Onde</button>
      </div>

      <div class="grid-2">
        <div class="slider-box">
          <div class="slider-top">
            <span>Vitesse</span>
            <span id="durVal" class="slider-val">0.35s</span>
          </div>
          <input id="durSlider" type="range" min="0.2" max="1.2" step="0.05" value="0.35" oninput="updateTiming()" />
        </div>

        <div class="slider-box">
          <div class="slider-top">
            <span>Délai</span>
            <span id="delayVal" class="slider-val">0.00s</span>
          </div>
          <input id="delaySlider" type="range" min="0" max="1" step="0.05" value="0" oninput="updateTiming()" />
        </div>
      </div>

      <div class="grid-2">
        <div class="slider-box">
          <div class="slider-top">
            <span>Taille texte</span>
            <span id="sizeVal" class="slider-val">32px</span>
          </div>
          <input id="sizeSlider" type="range" min="20" max="52" step="2" value="32" oninput="updateSize()" />
        </div>

        <div class="slider-box">
          <div class="slider-top">
            <span>Position</span>
          </div>
          <select id="posSelect" onchange="updatePosition()">
            <option value="pos-center">Centre</option>
            <option value="pos-top">Haut</option>
            <option value="pos-bottom">Bas</option>
          </select>
        </div>
      </div>

      <div>
        <div class="section-label" style="margin-bottom:6px;">Couleur & Contraste</div>
        <select id="colorSelect" onchange="updateColor()">
          <option value="color-yellow">Jaune Vif (#FFFC00) sur Noir</option>
          <option value="color-white">Blanc Pur (#FFFFFF) sur Noir</option>
          <option value="color-badge-yellow">Badge Jaune / Texte Noir</option>
          <option value="color-badge-white">Badge Blanc / Texte Noir</option>
        </select>
      </div>
    </div>

    <!-- Export Code -->
    <div class="card">
      <div style="display:flex; justify-content:space-between; align-items:center;">
        <div class="section-label">3. Code HTML / CSS</div>
        <button class="btn btn-yellow" type="button" onclick="copyCode()">Copier le code</button>
      </div>
      <div id="copyFeedback" class="copy-feedback"></div>
      <pre id="codeOutput"></pre>
    </div>
  </div>

  <script>
    const stage = document.getElementById('stage');
    const kineticText = document.getElementById('kineticText');
    const textInput = document.getElementById('textInput');
    const durSlider = document.getElementById('durSlider');
    const delaySlider = document.getElementById('delaySlider');
    const sizeSlider = document.getElementById('sizeSlider');
    const durVal = document.getElementById('durVal');
    const delayVal = document.getElementById('delayVal');
    const sizeVal = document.getElementById('sizeVal');
    const posSelect = document.getElementById('posSelect');
    const colorSelect = document.getElementById('colorSelect');
    const codeOutput = document.getElementById('codeOutput');
    const copyFeedback = document.getElementById('copyFeedback');

    let currentAnim = 'anim-impact';

    function updateText() {
      kineticText.textContent = textInput.value.trim() || 'RESTAURANT SÉNÉGALAIS';
      updateSnippet();
    }

    function selectAnim(animName, btnEl) {
      currentAnim = animName;
      document.querySelectorAll('#presetButtons .btn').forEach(b => b.classList.remove('active'));
      if (btnEl) btnEl.classList.add('active');
      replay();
    }

    function loadQuick(txt, animName, dur) {
      textInput.value = txt;
      durSlider.value = dur;
      updateTiming();
      const targetBtn = document.querySelector(`#presetButtons .btn[data-anim="${animName}"]`);
      selectAnim(animName, targetBtn);
      updateText();
    }

    function replay() {
      kineticText.classList.remove('anim-impact', 'anim-snap', 'anim-slide', 'anim-pulse', 'anim-wave');
      void kineticText.offsetWidth;
      kineticText.classList.add(currentAnim);
      updateSnippet();
    }

    function updateTiming() {
      const d = parseFloat(durSlider.value).toFixed(2) + 's';
      const del = parseFloat(delaySlider.value).toFixed(2) + 's';
      durVal.textContent = d;
      delayVal.textContent = del;
      kineticText.style.setProperty('--dur', d);
      kineticText.style.setProperty('--delay', del);
      replay();
    }

    function updateSize() {
      const s = sizeSlider.value + 'px';
      sizeVal.textContent = s;
      kineticText.style.fontSize = s;
      updateSnippet();
    }

    function updatePosition() {
      stage.classList.remove('pos-center', 'pos-top', 'pos-bottom');
      stage.classList.add(posSelect.value);
    }

    function updateColor() {
      kineticText.classList.remove('color-yellow', 'color-white', 'color-badge-yellow', 'color-badge-white');
      if (colorSelect.value !== 'color-yellow') {
        kineticText.classList.add(colorSelect.value);
      }
      updateSnippet();
    }

    function setFormat(fmt) {
      document.getElementById('btn916').classList.toggle('active', fmt === '916');
      document.getElementById('btnWide').classList.toggle('active', fmt === 'wide');
      stage.classList.toggle('format-wide', fmt === 'wide');
    }

    function toggleFullscreen() {
      stage.classList.toggle('fullscreen-mode');
      replay();
    }

    function updateSnippet() {
      const txt = (textInput.value.trim() || 'RESTAURANT SÉNÉGALAIS').replace(/</g, '&lt;').replace(/>/g, '&gt;');
      const d = parseFloat(durSlider.value).toFixed(2) + 's';
      const s = sizeSlider.value + 'px';
      codeOutput.textContent = `<div style="background:#000;color:#FFFC00;font-weight:900;font-size:${s};text-transform:uppercase;text-align:center;padding:24px;animation:${currentAnim} ${d} both;">${txt}</div>`;
    }

    function copyCode() {
      if (navigator.clipboard) {
        navigator.clipboard.writeText(codeOutput.textContent);
        copyFeedback.textContent = 'Code copié dans le presse-papiers !';
        setTimeout(() => { copyFeedback.textContent = ''; }, 2500);
      }
    }

    updateSnippet();
  </script>
</body>
</html>
