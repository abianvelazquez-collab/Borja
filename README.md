# Borja<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Borja & Almudena</title>

  <!-- PWA -->
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#c9a24d">

  <style>
    :root {
      --gold:#c9a24d;
      --bg:#fafafa;
      --card:#ffffff;
      --text:#333;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg:#111;
        --card:#1c1c1c;
        --text:#eee;
      }
    }

    body {
      font-family: 'Georgia', serif;
      background: var(--bg);
      color: var(--text);
      margin: 0;
      text-align: center;
    }

    #envelope-container {
      position: fixed;
      inset: 0;
      background: var(--bg);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 999;
      animation: fadeOut 1s ease forwards;
      animation-delay: 3.2s;
    }

    #envelope {
      width: 260px;
      height: 180px;
      background: white;
      border: 2px solid var(--gold);
      border-radius: 6px;
      position: relative;
      overflow: hidden;
      animation: openEnvelope 3s ease forwards;
    }

    #envelope::before {
      content:"";
      position:absolute;
      inset:0;
      background: var(--gold);
      clip-path: polygon(0 0,100% 0,50% 50%);
      transform-origin: top;
      animation: flapOpen 2s ease forwards;
      animation-delay: 1s;
    }

    @keyframes flapOpen {
      to { transform: rotateX(180deg); }
    }

    @keyframes openEnvelope {
      to { transform: scale(1.05); }
    }

    @keyframes fadeOut {
      to { opacity:0; visibility:hidden; }
    }

    .container {
      max-width: 420px;
      margin: auto;
      padding: 30px 20px 60px;
      background: var(--card);
      opacity: 0;
      animation: fadeIn 1.2s ease forwards;
      animation-delay: 3.3s;
    }

    @keyframes fadeIn {
      from { opacity:0; transform: translateY(12px); }
      to { opacity:1; transform:none; }
    }

    h1 { font-size:32px; margin-bottom:5px; }
    h2 { font-size:18px; font-weight:normal; margin-top:0; }

    .divider {
      width:60px;
      height:2px;
      background: var(--gold);
      margin:20px auto;
    }

    .info { margin:12px 0; font-size:16px; }

    .countdown {
      font-size:18px;
      margin:20px 0;
      font-weight:bold;
    }

    .btn {
      display:block;
      margin:12px auto;
      padding:14px;
      max-width:320px;
      background: var(--gold);
      color:white;
      text-decoration:none;
      border-radius:8px;
      font-size:16px;
    }

    .btn.secondary { background:#444; }

    section { margin-top:35px; }

    .gallery img {
      width:100%;
      border-radius:10px;
      margin-bottom:12px;
    }

    .music-btn {
      background:none;
      border:1px solid var(--gold);
      color:var(--gold);
      padding:8px 16px;
      border-radius:20px;
      cursor:pointer;
      margin-top:10px;
    }

    .lang {
      font-size:14px;
      cursor:pointer;
      margin-top:10px;
      opacity:.7;
    }

    @media (max-width:360px) {
      #envelope { width:220px; height:150px; }
    }
  </style>
</head>

<body>
<div id="envelope-container"><div id="envelope"></div></div>

<div class="container" role="main">
  <h1>Borja & Almudena</h1>
  <h2 id="subtitle">Nos casamos</h2>

  <div class="divider"></div>

  <div class="info">📅 26 de septiembre de 2026</div>
  <div class="info">⏰ 16:30 h</div>
  <div class="info">⛪ Iglesia de Santiago Apóstol · Gáldar</div>

  <div class="countdown" id="countdown">Cargando…</div>

  <a class="btn" aria-label="Confirmar asistencia"
     href="https://wa.me/34647439458?text=Hola%2C%20confirmo%20mi%20asistencia%20a%20la%20boda%20de%20Borja%20y%20Almudena%20💍"
     target="_blank">💬 Confirmar asistencia</a>

  <a class="btn secondary"
     href="https://maps.app.goo.gl/AYxHBnSAveRQR9Aj8"
     target="_blank">📍 Ver ubicación</a>

  <!-- Música -->
  <section>
    <button class="music-btn" onclick="toggleMusic()">🎵 Música</button>
    <audio id="music" loop>
      <source src="music.mp3" type="audio/mpeg">
    </audio>
  </section>

  <!-- Galería -->
  <section class="gallery">
    <h3>📸 Nosotros</h3>
    <img src="foto1.jpg" alt="">
    <img src="foto2.jpg" alt="">
  </section>

  <!-- Dress code -->
  <section>
    <h3>👗 Dress code</h3>
    <p>Elegante · tonos neutros</p>
  </section>

  <!-- Regalo -->
  <section>
    <h3>🎁 Regalo</h3>
    <p>Lo más importante es vuestra presencia.<br>
       IBAN: <strong>ES00 0000 0000 0000</strong></p>
  </section>

  <!-- Idioma -->
  <div class="lang" onclick="toggleLang()">🇬🇧 English</div>
</div>

<script>
  const countdown = document.getElementById("countdown");
  const weddingDate = new Date("2026-09-26T15:30:00Z"); // 16:30 Canarias

  function updateCountdown() {
    const now = new Date();
    const diff = weddingDate - now;

    if (diff <= 0) {
      countdown.textContent = "¡Hoy es el gran día!";
      return;
    }

    const d = Math.floor(diff / 86400000);
    const h = Math.floor(diff / 3600000 % 24);
    const m = Math.floor(diff / 60000 % 60);

    countdown.textContent = `${d} días · ${h} h · ${m} min`;
  }

  setInterval(updateCountdown, 60000);
  updateCountdown();

  // Música
  const music = document.getElementById("music");
  function toggleMusic() {
    music.paused ? music.play() : music.pause();
  }

  // Idioma
  let es = true;
  function toggleLang() {
    es = !es;
    document.getElementById("subtitle").textContent =
      es ? "Nos casamos" : "We are getting married";
  }
</script>
</body>
</html>
