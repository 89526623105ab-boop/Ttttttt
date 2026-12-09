<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Пинг-понг</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    height: 100%;
    background: #0a0a12;
    overflow: hidden;
    font-family: Arial, sans-serif;
    touch-action: none;
    user-select: none;
  }
  #wrap {
    position: fixed;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  canvas {
    background: #111;
    border-radius: 12px;
    box-shadow: 0 0 40px rgba(0,255,150,0.25);
    max-width: 100vw;
    max-height: 100vh;
    touch-action: none;
  }
  #hint {
    position: absolute;
    bottom: 10px;
    color: #556;
    font-size: 13px;
    text-align: center;
    width: 100%;
    pointer-events: none;
  }
  #btnPause {
    position: absolute;
    top: 12px;
    right: 12px;
    padding: 10px 16px;
    background: rgba(0,255,150,0.15);
    border: 1px solid #0f0;
    color: #0f0;
    border-radius: 10px;
    font-size: 18px;
    cursor: pointer;
    z-index: 10;
  }
  #btnPause:active { background: rgba(0,255,150,0.35); }
</style>
</head>
<body>
<div id="wrap">
  <canvas id="game" width="600" height="400"></canvas>
  <button id="btnPause">⏸</button>
  <div id="hint">↑ ↓ / W S — клавиатура · мышь · палец</div>
</div>

<script>
/* ============================================================
   ПИНГ-ПОНГ — перезаписанная версия
   Управление: клавиатура / мышь / сенсор (палец)
   ============================================================ */

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const W = canvas.width;
const H = canvas.height;

// ---------- Настройки ----------
const paddleW = 10;
const paddleH = 80;
const WIN_SCORE = 10;
const BASE_SPEED = 4;

// ---------- Объекты ----------
const player = { x: 10, y: H / 2 - paddleH / 2, score: 0 };
const ai     = { x: W - 10 - paddleW, y: H / 2 - paddleH / 2, score: 0 };
const ball   = { x: W / 2, y: H / 2, r: 8, dx: BASE_SPEED, dy: 3, color: "#0f0" };

let paused = false;
let gameOver = false;
let winner = "";

// ---------- Звук (Web Audio API, без файлов) ----------
let audioCtx = null;
function beep(freq, duration, type = "square", volume = 0.08) {
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    if (audioCtx.state === "suspended") audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.value = freq;
    gain.gain.value = volume;
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration);
    osc.stop(audioCtx.currentTime + duration);
  } catch (e) {}
}
const sfxHit   = () => beep(420, 0.08, "square");
const sfxWall  = () => beep(300, 0.05, "triangle");
const sfxScore = () => beep(660, 0.18, "sine");
const sfxWin   = () => {
  beep(523, 0.15);
  setTimeout(() => beep(659, 0.15), 150);
  setTimeout(() => beep(784, 0.3), 300);
};

// ---------- Управление ----------
const keys = {};
document.addEventListener("keydown", e => {
  keys[e.key] = true;
  if (e.key === " ") { e.preventDefault(); togglePause(); }
});
document.addEventListener("keyup", e => keys[e.key] = false);

// Мышь
canvas.addEventListener("mousemove", e => {
  const rect = canvas.getBoundingClientRect();
  const scale = H / rect.height;
  const y = (e.clientY - rect.top) * scale;
  movePlayerTo(y);
});

// Сенсор / палец
canvas.addEventListener("touchstart", e => {
  e.preventDefault();
  handleTouch(e);
}, { passive: false });
canvas.addEventListener("touchmove", e => {
  e.preventDefault();
  handleTouch(e);
}, { passive: false });
canvas.addEventListener("touchend", e => {
  e.preventDefault();
}, { passive: false });

function handleTouch(e) {
  const rect = canvas.getBoundingClientRect();
  const scale = H / rect.height;
  const t = e.touches[0];
  if (!t) return;
  const y = (t.clientY - rect.top) * scale;
  movePlayerTo(y);
}

function movePlayerTo(y) {
  if (paused || gameOver) return;
  player.y = y - paddleH / 2;
  clampPaddle(player);
}

function clampPaddle(p) {
  p.y = Math.max(0, Math.min(H - paddleH, p.y));
}

// ---------- Пауза ----------
const btnPause = document.getElementById("btnPause");
btnPause.addEventListener("click", togglePause);

function togglePause() {
  if (gameOver) { restartGame(); return; }
  paused = !paused;
  btnPause.textContent = paused ? "▶" : "⏸";
}

// ---------- Игровая логика ----------
function resetBall(dir) {
  ball.x = W / 2;
  ball.y = H / 2;
  const angle = (Math.random() * Math.PI / 3) - Math.PI / 6;
  const speed = BASE_SPEED + (player.score + ai.score) * 0.15;
  ball.dx = Math.cos(angle) * speed * dir;
  ball.dy = Math.sin(angle) * speed;
  const hues = [120, 180, 280, 40, 320];
  ball.color = `hsl(${hues[Math.floor(Math.random() * hues.length)]}, 100%, 60%)`;
}

function restartGame() {
  player.score = 0;
  ai.score = 0;
  player.y = H / 2 - paddleH / 2;
  ai.y = H / 2 - paddleH / 2;
  gameOver = false;
  paused = false;
  winner = "";
  btnPause.textContent = "⏸";
  resetBall(Math.random() > 0.5 ? 1 : -1);
  ball.color = "#0f0";
}

function checkWin() {
  if (player.score >= WIN_SCORE) { gameOver = true; winner = "ИГРОК"; sfxWin(); }
  else if (ai.score >= WIN_SCORE) { gameOver = true; winner = "ИИ"; sfxWin(); }
}

function update() {
  if (paused || gameOver) return;

  // Игрок — клавиатура
  const pSpeed = 7;
  if (keys["ArrowUp"] || keys["w"] || keys["W"]) player.y -= pSpeed;
  if (keys["ArrowDown"] || keys["s"] || keys["S"]) player.y += pSpeed;
  clampPaddle(player);

  // ИИ
  const aiCenter = ai.y + paddleH / 2;
  const aiSpeed = 4 + (player.score + ai.score) * 0.1;
  if (ball.x > W / 2) {
    if (ball.y > aiCenter + 8) ai.y += aiSpeed;
    else if (ball.y < aiCenter - 8) ai.y -= aiSpeed;
  }
  clampPaddle(ai);

  // Мяч
  ball.x += ball.dx;
  ball.y += ball.dy;

  // Верх / низ
  if (ball.y - ball.r < 0) {
    ball.y = ball.r;
    ball.dy *= -1;
    sfxWall();
  }
  if (ball.y + ball.r > H) {
    ball.y = H - ball.r;
    ball.dy *= -1;
    sfxWall();
  }

  // Левая ракетка
  if (ball.dx < 0 &&
      ball.x - ball.r < player.x + paddleW &&
      ball.x - ball.r > player.x - 20 &&
      ball.y > player.y && ball.y < player.y + paddleH) {
    ball.x = player.x + paddleW + ball.r;
    const hit = (ball.y - (player.y + paddleH / 2)) / (paddleH / 2);
    const speed = Math.min(Math.hypot(ball.dx, ball.dy) * 1.05, 14);
    const angle = hit * (Math.PI / 3);
    ball.dx = Math.cos(angle) * speed;
    ball.dy = Math.sin(angle) * speed;
    sfxHit();
  }

  // Правая ракетка
  if (ball.dx > 0 &&
      ball.x + ball.r > ai.x &&
      ball.x + ball.r < ai.x + paddleW + 20 &&
      ball.y > ai.y && ball.y < ai.y + paddleH) {
    ball.x = ai.x - ball.r;
    const hit = (ball.y - (ai.y + paddleH / 2)) / (paddleH / 2);
    const speed = Math.min(Math.hypot(ball.dx, ball.dy) * 1.05, 14);
    const angle = Math.PI - hit * (Math.PI / 3);
    ball.dx = Math.cos(angle) * speed;
    ball.dy = Math.sin(angle) * speed;
    sfxHit();
  }

  // Голы
  if (ball.x + ball.r < 0) {
    ai.score++;
    sfxScore();
    checkWin();
    if (!gameOver) resetBall(1);
  }
  if (ball.x - ball.r > W) {
    player.score++;
    sfxScore();
    checkWin();
    if (!gameOver) resetBall(-1);
  }
}

// ---------- Отрисовка ----------
function draw() {
  ctx.fillStyle = "#111";
  ctx.fillRect(0, 0, W, H);

  // Центральная линия
  ctx.strokeStyle = "#2a2a3a";
  ctx.setLineDash([12, 12]);
  ctx.beginPath();
  ctx.moveTo(W / 2, 0);
  ctx.lineTo(W / 2, H);
  ctx.stroke();
  ctx.setLineDash([]);

  // Ракетки
  ctx.shadowBlur = 15;
  ctx.fillStyle = "#00e676";
  ctx.shadowColor = "#00e676";
  ctx.fillRect(player.x, player.y, paddleW, paddleH);
  ctx.fillStyle = "#ff5252";
  ctx.shadowColor = "#ff5252";
  ctx.fillRect(ai.x, ai.y, paddleW, paddleH);
  ctx.shadowBlur = 0;

  // Мяч
  ctx.fillStyle = ball.color;
  ctx.shadowColor = ball.color;
  ctx.shadowBlur = 20;
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2);
  ctx.fill();
  ctx.shadowBlur = 0;

  // Счёт
  ctx.fillStyle = "#fff";
  ctx.font = "bold 36px Arial";
  ctx.textAlign = "center";
  ctx.fillText(player.score, W / 2 - 50, 50);
  ctx.fillText(ai.score, W / 2 + 50, 50);

  // Пауза
  if (paused && !gameOver) {
    ctx.fillStyle = "rgba(0,0,0,0.6)";
    ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "#0f0";
    ctx.font = "bold 42px Arial";
    ctx.fillText("ПАУЗА", W / 2, H / 2);
    ctx.font = "18px Arial";
    ctx.fillStyle = "#aaa";
    ctx.fillText("Пробел или ⏸ — продолжить", W / 2, H / 2 + 40);
  }

  // Победа
  if (gameOver) {
    ctx.fillStyle = "rgba(0,0,0,0.75)";
    ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = winner === "ИГРОК" ? "#00e676" : "#ff5252";
    ctx.font = "bold 44px Arial";
    ctx.fillText(`ПОБЕДА: ${winner}`, W / 2, H / 2 - 30);
    ctx.fillStyle = "#fff";
    ctx.font = "bold 30px Arial";
    ctx.fillText(`${player.score} : ${ai.score}`, W / 2, H / 2 + 20);
    ctx.fillStyle = "#aaa";
    ctx.font = "18px Arial";
    ctx.fillText("Нажми ⏸ или пробел для рестарта", W / 2, H / 2 + 60);
  }
}

// ---------- Главный цикл ----------
function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

resetBall(-1);
loop();
</script>
</body>
</html>
