# L



<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>الملكة ليونه - صالون الأظافر</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #ffe4f2 0%, #ffb8de 50%, #ffd6eb 100%);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 12px;
      overflow-x: hidden;
    }

    .bg-decor {
      position: fixed;
      inset: 0;
      pointer-events: none;
      opacity: 0.25;
      font-size: 26px;
      z-index: 0;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-around;
      align-content: space-around;
    }

    header {
      position: relative;
      z-index: 2;
      background: rgba(255, 255, 255, 0.92);
      border: 3px solid #ff69b4;
      border-radius: 30px;
      padding: 10px 20px;
      box-shadow: 0 6px 18px rgba(255, 105, 180, 0.25);
      text-align: center;
      margin-bottom: 8px;
      width: 100%;
      max-width: 520px;
    }

    .header-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    header h1 {
      color: #e60073;
      font-size: 1.35rem;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .music-btn {
      background: #fff0f7;
      border: 2px solid #ff69b4;
      color: #d6006c;
      border-radius: 20px;
      padding: 6px 12px;
      font-size: 0.85rem;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.15s, background 0.2s;
    }

    .music-btn.playing {
      background: #ff69b4;
      color: #fff;
    }

    .music-btn:active {
      transform: scale(0.94);
    }

    header p {
      color: #ff4da6;
      font-size: 0.88rem;
      font-weight: bold;
      margin-top: 4px;
    }

    .stage {
      position: relative;
      z-index: 2;
      background: rgba(255, 255, 255, 0.78);
      border: 3px dashed #ff85c2;
      border-radius: 28px;
      width: 100%;
      max-width: 520px;
      height: 310px;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      padding-bottom: 10px;
      box-shadow: 0 10px 25px rgba(230, 0, 115, 0.15);
      overflow: hidden;
    }

    .hand-container {
      position: relative;
      width: 340px;
      height: 280px;
    }

    .palm {
      position: absolute;
      bottom: -20px;
      left: 55px;
      width: 210px;
      height: 150px;
      background: linear-gradient(180deg, #ffe0d2 0%, #f7c5b1 100%);
      border-radius: 90px 90px 40px 40px;
      border: 3px solid #f0b199;
    }

    .bracelet {
      position: absolute;
      bottom: 18px;
      left: 65px;
      width: 190px;
      height: 18px;
      background: repeating-linear-gradient(90deg, #ff69b4 0 14px, #fff 14px 28px);
      border-radius: 20px;
      border: 2px solid #e60073;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
    }

    .finger {
      position: absolute;
      background: linear-gradient(180deg, #ffe3d6 0%, #f7c5b1 100%);
      border: 3px solid #f0b199;
      border-bottom: none;
      border-radius: 30px 30px 10px 10px;
      display: flex;
      justify-content: center;
      padding-top: 6px;
    }

    .f-thumb  { width: 44px; height: 95px;  left: 24px;  bottom: 45px; transform: rotate(-28deg); }
    .f-index  { width: 44px; height: 145px; left: 74px;  bottom: 105px; transform: rotate(-8deg); }
    .f-middle { width: 46px; height: 162px; left: 128px; bottom: 112px; }
    .f-ring   { width: 44px; height: 148px; left: 182px; bottom: 105px; transform: rotate(8deg); }
    .f-pinky  { width: 38px; height: 118px; left: 232px; bottom: 85px;  transform: rotate(18deg); }

    .nail {
      width: 30px;
      height: 40px;
      background: #fff5f8;
      border: 2.5px solid #ff99cc;
      border-radius: 15px 15px 10px 10px;
      cursor: pointer;
      position: relative;
      transition: transform 0.15s ease, box-shadow 0.2s ease;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .f-pinky .nail { width: 25px; height: 33px; }

    .nail.selected {
      transform: scale(1.12);
      box-shadow: 0 0 0 4px #ff1a8c;
    }

    .nail::after {
      content: "";
      position: absolute;
      top: 5px;
      left: 5px;
      width: 6px;
      height: 16px;
      background: rgba(255, 255, 255, 0.65);
      border-radius: 10px;
      pointer-events: none;
    }

    .nail.glitter {
      background-image: radial-gradient(circle, rgba(255,255,255,0.9) 1.5px, transparent 2px),
                        radial-gradient(circle, rgba(255,230,128,0.85) 1.5px, transparent 2px);
      background-size: 10px 10px;
      background-position: 0 0, 5px 5px;
    }

    .sticker-on-nail {
      font-size: 18px;
      z-index: 2;
      pointer-events: none;
      filter: drop-shadow(0 1px 1px rgba(0,0,0,0.2));
    }

    .tools {
      position: relative;
      z-index: 2;
      background: rgba(255, 255, 255, 0.94);
      border: 3px solid #ff85c2;
      border-radius: 26px;
      width: 100%;
      max-width: 520px;
      padding: 12px;
      box-shadow: 0 8px 20px rgba(255, 105, 180, 0.2);
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .section-title {
      font-size: 0.9rem;
      font-weight: bold;
      color: #d6006c;
      margin-bottom: 4px;
    }

    .row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .color-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      border: 3px solid #fff;
      box-shadow: 0 3px 8px rgba(0,0,0,0.18);
      cursor: pointer;
      transition: transform 0.15s;
    }

    .color-btn:active { transform: scale(0.9); }

    .sticker-btn {
      background: #fff0f7;
      border: 2px solid #ff99cc;
      border-radius: 14px;
      padding: 6px 10px;
      font-size: 1.25rem;
      cursor: pointer;
      transition: transform 0.15s;
    }

    .sticker-btn:active { transform: scale(0.9); }

    .actions {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
      margin-top: 2px;
    }

    .action-btn {
      border: none;
      border-radius: 20px;
      padding: 9px 14px;
      font-size: 0.88rem;
      font-weight: bold;
      cursor: pointer;
      color: #fff;
      box-shadow: 0 4px 10px rgba(0,0,0,0.12);
    }

    .btn-glitter { background: linear-gradient(45deg, #ff69b4, #ffb3d9); color: #7a003d; }
    .btn-all     { background: #ff4da6; }
    .btn-clear   { background: #a3a3c2; }
    .btn-done    { background: linear-gradient(45deg, #e60073, #ff4da6); }

    .modal {
      position: fixed;
      inset: 0;
      background: rgba(255, 182, 217, 0.85);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 20;
      padding: 20px;
    }

    .modal-card {
      background: #fff;
      border: 4px solid #ff4da6;
      border-radius: 30px;
      padding: 24px;
      max-width: 360px;
      text-align: center;
      box-shadow: 0 12px 30px rgba(230, 0, 115, 0.3);
      animation: pop 0.35s ease;
    }

    @keyframes pop {
      from { transform: scale(0.7); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    .modal-card h2 {
      color: #e60073;
      font-size: 1.5rem;
      margin: 8px 0;
    }

    .modal-card p {
      color: #555;
      margin-bottom: 16px;
      line-height: 1.5;
    }
  </style>
</head>
<body>

  <div class="bg-decor">🎀 🐱 💖 🌸 👑 🎀 🐱 💖 🌸 👑 🎀 🐱 💖 🌸 👑</div>

  <header>
    <div class="header-top">
      <h1>👑 صالون الملكة ليونه 🎀</h1>
      <button class="music-btn" id="musicToggle" onclick="toggleMusic()">🎵 موسيقى</button>
    </div>
    <p>اختاري الظفر وابدئي التلوين والتزيين!</p>
  </header>

  <div class="stage">
    <div class="hand-container">
      <div class="finger f-thumb"><div class="nail selected" data-id="0"></div></div>
      <div class="finger f-index"><div class="nail" data-id="1"></div></div>
      <div class="finger f-middle"><div class="nail" data-id="2"></div></div>
      <div class="finger f-ring"><div class="nail" data-id="3"></div></div>
      <div class="finger f-pinky"><div class="nail" data-id="4"></div></div>
      <div class="palm"></div>
      <div class="bracelet">🎀 🐱 🎀</div>
    </div>
  </div>

  <div class="tools">
    <div>
      <div class="section-title">💅 اختاري لون المناكير:</div>
      <div class="row" id="colorsRow"></div>
    </div>

    <div>
      <div class="section-title">🎀 اختاري ملصق لطيف:</div>
      <div class="row" id="stickersRow"></div>
    </div>

    <div class="actions">
      <button class="action-btn btn-glitter" onclick="toggleGlitter()">✨ لمعة قلتر</button>
      <button class="action-btn btn-all" onclick="paintAll()">💖 لوّني كل الأظافر</button>
      <button class="action-btn btn-clear" onclick="clearNail()">🧽 مسح الظفر</button>
      <button class="action-btn btn-done" onclick="finishGame()">👑 خلصت!</button>
    </div>
  </div>

  <div class="modal" id="winModal">
    <div class="modal-card">
      <div style="font-size: 48px;">👑🐱🎀</div>
      <h2>تجنن يا الملكة ليونه!</h2>
      <p>أحلى أظافر وردية في العالم! لمسة ملكية كلها كيوت وجمال 💖✨</p>
      <button class="action-btn btn-done" onclick="closeModal()">العب مرة ثانية 🎀</button>
    </div>
  </div>

  <script>
‎    // موسيقى هادئة ناعمة عبر Web Audio API
    let audioCtx = null;
    let musicTimer = null;
    let isPlaying = false;
    let noteIndex = 0;

‎    // نوتات هادئة (ترددات بالهرتز)
    const gentleMelody = [
      523.25, 659.25, 783.99, 659.25, // C5, E5, G5, E5
      587.33, 698.46, 880.00, 698.46, // D5, F5, A5, F5
      493.88, 659.25, 783.99, 659.25, // B4, E5, G5, E5
      523.25, 659.25, 783.99, 1046.50 // C5, E5, G5, C6
    ];

    function playSoftNote(freq) {
      if (!audioCtx) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      osc.type = "sine";
      osc.frequency.setValueAtTime(freq, now);

‎      // صوت ناعم جداً بدون حدة
      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.exponentialRampToValueAtTime(0.035, now + 0.08);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.75);

      osc.connect(gain);
      gain.connect(audioCtx.destination);

      osc.start(now);
      osc.stop(now + 0.8);
    }

    function startMusic() {
      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      if (!audioCtx) {
        audioCtx = new AudioContextClass();
      }
      if (audioCtx.state === "suspended") {
        audioCtx.resume();
      }
      if (isPlaying) return;

      isPlaying = true;
      const btn = document.getElementById("musicToggle");
      btn.textContent = "🔊 شغالة";
      btn.classList.add("playing");

      playSoftNote(gentleMelody[noteIndex % gentleMelody.length]);
      noteIndex++;

      musicTimer = setInterval(() => {
        playSoftNote(gentleMelody[noteIndex % gentleMelody.length]);
        noteIndex++;
      }, 650);
    }

    function stopMusic() {
      isPlaying = false;
      clearInterval(musicTimer);
      musicTimer = null;
      const btn = document.getElementById("musicToggle");
      btn.textContent = "🎵 موسيقى";
      btn.classList.remove("playing");
    }

    function toggleMusic() {
      if (isPlaying) {
        stopMusic();
      } else {
        startMusic();
      }
    }

‎    // تشغيل الموسيقى تلقائياً عند أول لمسة للشاشة إذا لم تكن شغالة
    document.addEventListener("pointerdown", () => {
      if (!isPlaying && document.getElementById("musicToggle").dataset.userMuted !== "true") {
        startMusic();
      }
    }, { once: true });

    const colors = [
      "#ff4da6",
      "#ff99cc",
      "#ffb3d9",
      "#ff1a75",
      "#e0b3ff",
      "#ffffff",
      "#ff80b3",
      "#ffccd5"
    ];

    const stickers = ["🎀", "🐱", "💖", "🌸", "👑", "🍓", "🦋", "✨"];

    let selectedNail = document.querySelector(".nail.selected");
    let currentColor = colors[0];

    const colorsRow = document.getElementById("colorsRow");
    const stickersRow = document.getElementById("stickersRow");
    const nails = document.querySelectorAll(".nail");

    colors.forEach(color => {
      const btn = document.createElement("button");
      btn.className = "color-btn";
      btn.style.backgroundColor = color;
      btn.onclick = () => {
        currentColor = color;
        if (selectedNail) {
          selectedNail.style.backgroundColor = color;
        }
      };
      colorsRow.appendChild(btn);
    });

    stickers.forEach(sticker => {
      const btn = document.createElement("button");
      btn.className = "sticker-btn";
      btn.textContent = sticker;
      btn.onclick = () => {
        if (selectedNail) {
          selectedNail.innerHTML = `<span class="sticker-on-nail">${sticker}</span>`;
        }
      };
      stickersRow.appendChild(btn);
    });

    nails.forEach(nail => {
      nail.addEventListener("click", () => {
        nails.forEach(n => n.classList.remove("selected"));
        nail.classList.add("selected");
        selectedNail = nail;
        nail.style.backgroundColor = currentColor;
      });
    });

    function toggleGlitter() {
      if (selectedNail) {
        selectedNail.classList.toggle("glitter");
      }
    }

    function paintAll() {
      nails.forEach(nail => {
        nail.style.backgroundColor = currentColor;
      });
    }

    function clearNail() {
      if (selectedNail) {
        selectedNail.style.backgroundColor = "#fff5f8";
        selectedNail.classList.remove("glitter");
        selectedNail.innerHTML = "";
      }
    }

    function finishGame() {
      document.getElementById("winModal").style.display = "flex";
    }

    function closeModal() {
      document.getElementById("winModal").style.display = "none";
    }
  </script>
</body>
</html>
