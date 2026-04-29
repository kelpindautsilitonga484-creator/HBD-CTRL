<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday</title>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #1a0010 0%, #2d0030 40%, #1a0020 100%);
      overflow: hidden;
    }

    .container {
      text-align: center;
      padding: 2rem;
      position: relative;
    }

    /* ===== CSS DARI GAMBAR ===== */
    .Happy__Birthday {
      font-family: 'Dancing Script', cursive;
      content: "Happy Birthday!";
      color: #c2185b;
      font-size: 3.5em;
      font-weight: 700;
      text-shadow: 2px 2px 5px rgba(255, 255, 255, 0.7);
      display: inline-block;
      animation: pulse-glow 2s ease-in-out infinite,
      bounce-in 0.8s ease-out forwards;
    }
    /* ============================= */

    .subtitle {
      font-family: 'Dancing Script', cursive;
      color: #f48fb1;
      font-size: 1.3em;
      font-weight: 700;
      margin-top: 0.3rem;
      margin-bottom: 2rem;
      opacity: 0;
      animation: subtitle-fade 0.8s ease-out 0.6s forwards;
      text-shadow: 1px 1px 3px rgba(255, 255, 255, 0.4);
    }

    /* === BALON === */
    .balloons {
      display: flex;
      justify-content: center;
      gap: 24px;
      margin-bottom: 1.5rem;
    }

    .balloon svg { animation: float-balloon 3s ease-in-out infinite; }
    .balloon:nth-child(2) svg { animation-delay: 0.5s; }
    .balloon:nth-child(3) svg { animation-delay: 1s; }
    .balloon:nth-child(4) svg { animation-delay: 1.5s; }
    .balloon:nth-child(5) svg { animation-delay: 2s; }

    /* === API LILIN === */
    .flame { animation: flicker 0.70s ease-in-out infinite; transform-origin: bottom center; }
    .flame:nth-child(2) { animation-delay: 0.10s; }
    .flame:nth-child(3) { animation-delay: 0.3s; }

    /* === SPARKLE === */
    .sparkle { animation: sparkle 1.8s ease-in-out infinite; }
    .sparkle:nth-child(2) { animation-delay: 1s; }
    .sparkle:nth-child(3) { animation-delay: 1.5s; }

    /* === CONFETTI === */
    .confetti-piece { animation: confetti-fall linear infinite; }

    #confetti-container {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      pointer-events: none;
    }

    /*  TOMBOL BUTTON  */
    .btn-celebrate {
      margin-top: 1.5rem;
      padding: 10px 30px;
      font-size: 16px;
      font-family: 'Dancing Script', cursive;
      font-weight: 700;
      color: #c2185b;
      background: transparent;
      border: 1.5px solid #c2185b;
      border-radius: 30px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .btn-celebrate:hover {
      background: #c2185b;
      color: #fff;
      transform: scale(1.05);
    }

    /* === TITLE WRAPPER === */
    .title-wrap {
      position: relative;
      display: inline-block;
      margin-bottom: 0.3rem;
    }

    .sparkle-icon {
      position: absolute;
    }

    .sparkle-icon:nth-child(2) { top: -8px; right: -18px; }
    .sparkle-icon:nth-child(3) { top: 4px; left: -20px; animation-delay: 1s; }
    .sparkle-icon:nth-child(4) { bottom: -4px; right: 10px; animation-delay: 1.5s; }

    /*
      KEYFRAMES ANIMASI INI WAK
     */
    @keyframes float-balloon {
      0%, 100% { transform: translateY(0px) rotate(-3deg); }
      50%       { transform: translateY(-18px) rotate(3deg); }
    }

    @keyframes flicker {
      0%, 100% { transform: scaleY(1) translateX(0); opacity: 1; }
      25%       { transform: scaleY(1.2) translateX(-1px); opacity: 0.85; }
      75%       { transform: scaleY(0.88) translateX(1px); opacity: 0.95; }
    }

    @keyframes confetti-fall {
      0%   { transform: translateY(-20px) rotate(0deg); opacity: 1; }
      100% { transform: translateY(110vh) rotate(720deg); opacity: 0; }
    }

    @keyframes pulse-glow {
      0%, 100% {
        text-shadow: 2px 2px 5px rgba(255,255,255,0.7),
        0 0 20px #c2185b88;
      }
      50% {
        text-shadow: 2px 2px 5px rgba(255,255,255,0.7),
        0 0 40px #c2185bcc,
        0 0 60px #c2185b55;
      }
    }

    @keyframes sparkle {
      0%, 100% { opacity: 0; transform: scale(0.4) rotate(0deg); }
      50%       { opacity: 1; transform: scale(1.2) rotate(180deg); }
    }

    @keyframes bounce-in {
      0%   { transform: scale(0) translateY(40px); opacity: 0; }
      60%  { transform: scale(1.1) translateY(-8px); opacity: 1; }
      100% { transform: scale(1) translateY(0); opacity: 1; }
    }

    @keyframes subtitle-fade {
      0%   { opacity: 0; transform: translateY(10px); }
      100% { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <div id="confetti-container"></div>

  <div class="container">

    <!-- BALON -->
    <div class="balloons">
      <div class="balloon">
        <svg width="42" height="75" viewBox="0 0 44 80">
          <ellipse cx="22" cy="28" rx="18" ry="22" fill="#E24B4A"/>
          <path d="M22 50 Q20 58 22 66 Q24 58 22 50" fill="#A32D2D"/>
          <ellipse cx="15" cy="20" rx="5" ry="7" fill="#F09595" opacity=".45"/>
        </svg>
      </div>
      <div class="balloon">
        <svg width="42" height="75" viewBox="0 0 44 80">
          <ellipse cx="22" cy="28" rx="18" ry="22" fill="#c2185b"/>
          <path d="M22 50 Q20 58 22 66 Q24 58 22 50" fill="#880e4f"/>
          <ellipse cx="15" cy="20" rx="5" ry="7" fill="#f48fb1" opacity=".45"/>
        </svg>
      </div>
      <div class="balloon">
        <svg width="42" height="75" viewBox="0 0 44 80">
          <ellipse cx="22" cy="28" rx="18" ry="22" fill="#7B1FA2"/>
          <path d="M22 50 Q20 58 22 66 Q24 58 22 50" fill="#4A148C"/>
          <ellipse cx="15" cy="20" rx="5" ry="7" fill="#CE93D8" opacity=".45"/>
        </svg>
      </div>
      <div class="balloon">
        <svg width="42" height="75" viewBox="0 0 44 80">
          <ellipse cx="22" cy="28" rx="18" ry="22" fill="#c2185b"/>
          <path d="M22 50 Q20 58 22 66 Q24 58 22 50" fill="#880e4f"/>
          <ellipse cx="15" cy="20" rx="5" ry="7" fill="#f48fb1" opacity=".45"/>
        </svg>
      </div>
      <div class="balloon">
        <svg width="42" height="75" viewBox="0 0 44 80">
          <ellipse cx="22" cy="28" rx="18" ry="22" fill="#E24B4A"/>
          <path d="M22 50 Q20 58 22 66 Q24 58 22 50" fill="#A32D2D"/>
          <ellipse cx="15" cy="20" rx="5" ry="7" fill="#F09595" opacity=".45"/>
        </svg>
      </div>
    </div>

    <!-- TEKS UTAMA -->
    <div class="title-wrap">
      <span class="Happy__Birthday">Happy Birthday CTRLL!</span>

      <svg class="sparkle-icon sparkle" width="22" height="22" viewBox="0 0 20 20">
        <path d="M10 1L12 8L19 10L12 12L10 19L8 12L1 10L8 8Z" fill="#f48fb1"/>
      </svg>
      <svg class="sparkle-icon sparkle" width="16" height="16" viewBox="0 0 20 20">
        <path d="M10 1L12 8L19 10L12 12L10 19L8 12L1 10L8 8Z" fill="#CE93D8"/>
      </svg>
      <svg class="sparkle-icon sparkle" width="14" height="14" viewBox="0 0 20 20">
        <path d="M10 1L12 8L19 10L12 12L10 19L8 12L1 10L8 8Z" fill="#f48fb1"/>
      </svg>
    </div>

    <div class="subtitle">Semoga Sehat Selalu yah wakk ,, dan segala urusan di lancarin amin</div>

    <!-- KUE -->
    <svg width="210" height="195" viewBox="0 0 210 195">
      <rect x="35" y="115" width="140" height="48" rx="8" fill="#880e4f"/>
      <rect x="35" y="115" width="140" height="13" rx="4" fill="#c2185b"/>
      <rect x="25" y="143" width="160" height="52" rx="8" fill="#4A148C"/>
      <rect x="25" y="143" width="160" height="14" rx="4" fill="#7B1FA2"/>
      <rect x="25" y="182" width="160" height="13" rx="4" fill="#6A1B9A"/>

      <rect x="58" y="88" width="12" height="30" rx="3" fill="#f48fb1"/>
      <rect x="99" y="83" width="12" height="35" rx="3" fill="#CE93D8"/>
      <rect x="140" y="88" width="12" height="30" rx="3" fill="#f48fb1"/>

      <g class="flame">
        <ellipse cx="64" cy="81" rx="5" ry="9" fill="#EF9F27"/>
        <ellipse cx="64" cy="84" rx="3" ry="6" fill="#fff9c4"/>
      </g>
      <g class="flame">
        <ellipse cx="105" cy="76" rx="5" ry="9" fill="#EF9F27"/>
        <ellipse cx="105" cy="79" rx="3" ry="6" fill="#fff9c4"/>
      </g>
      <g class="flame">
        <ellipse cx="146" cy="81" rx="5" ry="9" fill="#EF9F27"/>
        <ellipse cx="146" cy="84" rx="3" ry="6" fill="#fff9c4"/>
      </g>

      <circle cx="55" cy="153" r="5" fill="#f48fb1"/>
      <circle cx="80" cy="148" r="4" fill="#CE93D8"/>
      <circle cx="105" cy="153" r="5" fill="#c2185b"/>
      <circle cx="130" cy="148" r="4" fill="#7B1FA2"/>
      <circle cx="155" cy="153" r="5" fill="#f48fb1"/>

      <circle cx="48" cy="168" r="3" fill="#CE93D8"/>
      <circle cx="75" cy="165" r="4" fill="#c2185b"/>
      <circle cx="105" cy="168" r="3" fill="#f48fb1"/>
      <circle cx="135" cy="165" r="4" fill="#7B1FA2"/>
      <circle cx="162" cy="168" r="3" fill="#CE93D8"/>
    </svg>

    <!-- TOMBOL -->
    <br>
    <button class="btn-celebrate" onclick="launchConfetti()">Rayakan lagi!</button>

  </div>

  <script>
    const colors = ['#c2185b','#880e4f','#f48fb1','#7B1FA2','#CE93D8','#E24B4A','#fff9c4'];

    function makeConfetti() {
      const container = document.getElementById('confetti-container');
      container.innerHTML = '';
      for (let i = 0; i < 70; i++) {
        const el = document.createElement('div');
        const size = Math.random() * 9 + 5;
        const isRect = Math.random() > 0.4;
        el.className = 'confetti-piece';
        el.style.cssText = `
          position: absolute;
          left: ${Math.random() * 100}%;
          top: -20px;
          width: ${isRect ? size : size * 0.6}px;
          height: ${isRect ? size * 0.5 : size}px;
          background: ${colors[Math.floor(Math.random() * colors.length)]};
          border-radius: ${isRect ? '2px' : '50%'};
          animation-duration: ${Math.random() * 2.5 + 2}s;
          animation-delay: ${Math.random() * 2.5}s;
        `;
        container.appendChild(el);
      }
    }

    function launchConfetti() { makeConfetti(); }

    makeConfetti();
  </script>

</body>
</html>
