<!--ARCADELAB
title: Пинг-понг МЕГА v9
description: Пинг-понг со свободным режимом и исправленными бонусами
emoji: 🏓
color: green
-->
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Пинг-понг МЕГА v9</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { height: 100%; background: #0a0a12; overflow: hidden; font-family: Arial, sans-serif; touch-action: none; user-select: none; }
  #wrap { position: fixed; inset: 0; display: flex; align-items: center; justify-content: center; background: #0a0a12; }
  canvas { background: #111; border-radius: 8px; box-shadow: 0 0 40px rgba(0,255,150,0.25); width: 100%; height: auto; max-height: 100vh; max-width: 100vw; aspect-ratio: 16/9; touch-action: none; display: block; }
  #btnPause { position: absolute; top: 8px; right: 8px; padding: 8px 14px; background: rgba(0,255,150,0.15); border: 1px solid #0f0; color: #0f0; border-radius: 8px; font-size: 16px; cursor: pointer; z-index: 10; display: none; }
  #btnPause:active { background: rgba(0,255,150,0.35); }
  #pwdOverlay { position: fixed; inset: 0; background: rgba(0,0,0,0.85); display: none; flex-direction: column; align-items: center; justify-content: center; z-index: 100; padding: 20px; }
  #pwdOverlay.show { display: flex; }
  #pwdTitle { color: #ffd700; font-size: 24px; font-weight: bold; margin-bottom: 20px; text-align: center; }
  #pwdInput { width: 240px; padding: 15px; font-size: 24px; text-align: center; background: #111; border: 2px solid #ffd700; color: #ffd700; border-radius: 10px; outline: none; letter-spacing: 5px; }
  #pwdButtons { display: flex; gap: 15px; margin-top: 20px; }
  #pwdButtons button { padding: 12px 25px; font-size: 18px; border-radius: 10px; cursor: pointer; font-weight: bold; }
  #pwdOk { background: #00e676; color: #000; border: none; }
  #pwdCancel { background: transparent; color: #888; border: 2px solid #888; }
  #pwdError { color: #ff5252; margin-top: 15px; font-size: 16px; height: 20px; }
  #pwdHint { color: #666; margin-top: 20px; font-size: 13px; }
</style>
</head>
<body>

<div id="pwdOverlay">
  <div id="pwdTitle">🔒 Введите пароль</div>
  <input id="pwdInput" type="password" maxlength="8" inputmode="numeric" autocomplete="off">
  <div id="pwdButtons">
    <button id="pwdOk">ОК</button>
    <button id="pwdCancel">Отмена</button>
  </div>
  <div id="pwdError"></div>
  <div id="pwdHint">Подсказка: 6 цифр</div>
</div>

<div id="wrap">
  <canvas id="game" width="800" height="450"></canvas>
  <button id="btnPause">⏸</button>
</div>

<script>
const DEV_PASSWORD = "269797";
const pwdOverlay = document.getElementById("pwdOverlay");
const pwdInput = document.getElementById("pwdInput");
const pwdError = document.getElementById("pwdError");
const pwdOk = document.getElementById("pwdOk");
const pwdCancel = document.getElementById("pwdCancel");

function showPasswordDialog() {
  pwdOverlay.classList.add("show");
  pwdInput.value = "";
  pwdError.textContent = "";
  setTimeout(() => pwdInput.focus(), 100);
}
function hidePasswordDialog() {
  pwdOverlay.classList.remove("show");
  pwdInput.value = "";
  pwdError.textContent = "";
}
function tryPassword() {
  if (pwdInput.value === DEV_PASSWORD) {
    progress.coins += 100;
    saveProgress();
    sfxBuy();
    pwdError.style.color = "#00e676";
    pwdError.textContent = "+100 монет!";
    setTimeout(() => hidePasswordDialog(), 800);
  } else {
    pwdError.style.color = "#ff5252";
    pwdError.textContent = "❌ Неверный пароль";
    pwdInput.value = "";
    pwdInput.focus();
  }
}
pwdOk.addEventListener("click", tryPassword);
pwdCancel.addEventListener("click", hidePasswordDialog);
pwdInput.addEventListener("keydown", e => {
  if (e.key === "Enter") tryPassword();
  if (e.key === "Escape") hidePasswordDialog();
});

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const W = canvas.width, H = canvas.height;
const btnPause = document.getElementById("btnPause");

const BASE_PADDLE_W = 12, BASE_PADDLE_H = 90, BASE_SPEED = 4.5;
const FPS = 60;

const BONUS_TYPES = [
  { type: "grow",      name: "РОСТ",        icon: "⬆", color: "#ffd700", duration: 300 },
  { type: "slow",      name: "ЗАМЕДЛЕНИЕ",  icon: "⚡", color: "#00e5ff", duration: 240 },
  { type: "shrink",    name: "УМЕНЬШЕНИЕ",  icon: "⬇", color: "#ff5252", duration: 300 },
  { type: "magnet",    name: "МАГНИТ",      icon: "🧲", color: "#b06aff", duration: 300 },
  { type: "shield",    name: "ЩИТ",         icon: "🛡", color: "#00ff88", duration: 600 },
  { type: "fire",      name: "ОГОНЬ",       icon: "🔥", color: "#ff9900", duration: 240 },
  { type: "double",    name: "ДВОЙНОЙ МЯЧ", icon: "👥", color: "#00ffff", duration: 300 },
  { type: "slowEnemy", name: "ЗАМЕДЛЕНИЕ ВРАГА", icon: "⏱", color: "#ff69b4", duration: 240 }
];

const player = { x: 14, y: H/2 - BASE_PADDLE_H/2, score: 0, pw: BASE_PADDLE_W, ph: BASE_PADDLE_H, activeBonuses: [] };
const ai     = { x: W - 14 - BASE_PADDLE_W, y: H/2 - BASE_PADDLE_H/2, score: 0, pw: BASE_PADDLE_W, ph: BASE_PADDLE_H, activeBonuses: [] };
const ball   = { x: W/2, y: H/2, r: 9, dx: BASE_SPEED, dy: 3.5, color: "#0f0", trail: [], type: "normal", lastHitBy: "none" };
const ball2  = { active: false, x: 0, y: 0, r: 9, dx: 0, dy: 0, color: "#0ff", trail: [], lastHitBy: "none" };

let bonuses = [];

const BALL_TYPES = [
  { id: "normal", name: "ОБЫЧНЫЙ", color: "#0f0", desc: "Стандартный мяч" },
  { id: "fire",   name: "ОГНЕННЫЙ", color: "#ff5252", desc: "Ускоряется при ударе" },
  { id: "ice",    name: "ЛЕДЯНОЙ", color: "#4d9fff", desc: "Замедляет ракетку" },
  { id: "bouncy", name: "ПРЫГУЧИЙ", color: "#ffd700", desc: "Быстрый и упругий" },
  { id: "zigzag", name: "ЗИГЗАГ", color: "#b06aff", desc: "Летит по синусоиде" }
];

const GAME_MODES = [
  { id: "classic", name: "КЛАССИКА", desc: "Игра до N очков" },
  { id: "timed",   name: "НА ВРЕМЯ", desc: "60 секунд — кто больше" },
  { id: "sudden",  name: "СМЕРТЕЛЬНЫЙ", desc: "Одно очко — конец" },
  { id: "targets", name: "МИШЕНИ", desc: "Попадай по мишеням" },
  { id: "tournament", name: "ТУРНИР", desc: "4 раунда, 2 победы" }
];

const BACKGROUNDS = [
  { id: "dark",   name: "ТЁМНЫЙ",  field: "#111",    line: "#2a2a3a", anim: "particles", cost: 0 },
  { id: "space",  name: "КОСМОС",  field: "#0a0a2a", line: "#3a3a6a", anim: "stars", cost: 0 },
  { id: "field",  name: "ПОЛЕ",    field: "#0a2a0a", line: "#2a6a2a", anim: "grid", cost: 0 },
  { id: "neon",   name: "НЕОН",    field: "#1a0a2a", line: "#6a2a8a", anim: "neon", cost: 0 },
  { id: "neonGrid", name: "НЕОН-СЕТКА", field: "#0a0a1a", line: "#ff00ff", anim: "neonGrid", cost: 30 },
  { id: "sunset", name: "ЗАКАТ",   field: "#2a0a1a", line: "#ff6a3a", anim: "sunset", cost: 40 },
  { id: "ocean",  name: "ОКЕАН",   field: "#0a1a2a", line: "#00aaff", anim: "ocean", cost: 50 },
  { id: "matrix", name: "МАТРИЦА", field: "#000a00", line: "#00ff00", anim: "matrix", cost: 60 }
];

const PADDLE_COLORS = [
  { name: "ЗЕЛЁНЫЙ", color: "#00e676", cost: 0 },
  { name: "КРАСНЫЙ", color: "#ff5252", cost: 0 },
  { name: "СИНИЙ",   color: "#4d9fff", cost: 0 },
  { name: "ЖЁЛТЫЙ",  color: "#ffd700", cost: 10 },
  { name: "РОЗОВЫЙ", color: "#ff69b4", cost: 20 },
  { name: "ФИОЛЕТ",  color: "#b06aff", cost: 30 }
];

let settings = {
  difficulty: 1, winScore: 10, bonusesOn: true, paddleMode: "vertical",
  bgIndex: 0, colorIndex: 0, ballType: 0, gameMode: 0,
  musicOn: false, soundOn: true, effectsOn: true, vibrationOn: true, aimOn: false,
  collectBonusesByPaddle: false // ← НОВАЯ НАСТРОЙКА
};

const DIFF_NAMES = ["ЛЕГКО", "СРЕДНЕ", "СЛОЖНО"];
const DIFF_VALUES = [
  { aiSpeed: 2.5, aiErr: 30, aiStyle: "defensive", desc: "Медленный ИИ, много ошибок" },
  { aiSpeed: 4,   aiErr: 15, aiStyle: "balanced", desc: "Средний ИИ, играет ровно" },
  { aiSpeed: 6,   aiErr: 5,  aiStyle: "aggressive", desc: "Быстрый и точный ИИ" }
];

let state = "MENU";
let mode = "AI";
let winner = "";
let menuSelection = 0;
let bonusTimer = 0;
let gameTimer = 0;
let timerLeft = 60;
let matchTime = 0;

let tournamentRound = 0, tournamentWins = 0, tournamentTotal = 4;

const ACHIEVEMENTS_LIST = [
  { id: "firstWin", icon: "🥇", name: "Первая победа", desc: "Выиграй свой первый матч", reward: 20 },
  { id: "streak3",  icon: "🔥", name: "Серия из 3 побед", desc: "Выиграй 3 матча подряд", reward: 50 },
  { id: "speedWin", icon: "⚡", name: "Быстрая победа", desc: "Победи за 30 секунд", reward: 30 },
  { id: "collector",icon: "💎", name: "Коллекционер", desc: "Собери 20 бонусов", reward: 40 }
];

let progress = {
  coins: 0, level: 1, xp: 0,
  achievements: {
    firstWin: false, streak3: false, speedWin: false, collector: false,
    totalWins: 0, bestScore: 0, longestStreak: 0, totalBonuses: 0
  },
  unlockedColors: [0, 1, 2],
  unlockedBackgrounds: [0, 1, 2, 3],
  lastDaily: ""
};
let currentStreak = 0;
let gameStartTime = 0;

let screenShake = 0, flashAlpha = 0;
let confetti = [], particlesFx = [], targets = [];

let animTime = 0;
let settingsScroll = 0;
let shopScroll = 0;
const SETTINGS_CONTENT_H = 1000;
const SHOP_CONTENT_H = 650;
const VIEW_H = H - 100;

const activeTouches = new Map();

const stars = [], comets = [], particles = [], sparks = [], grass = [], matrixDrops = [], oceanBubbles = [];
for (let i = 0; i < 100; i++) stars.push({ x: Math.random()*W, y: Math.random()*H, r: Math.random()*1.8+0.5, speed: Math.random()*0.3+0.1, phase: Math.random()*Math.PI*2, twinkle: Math.random()*0.5+0.5 });
for (let i = 0; i < 3; i++) comets.push({ x: Math.random()*W, y: Math.random()*H*0.5, speed: Math.random()*2+1.5, len: Math.random()*40+30, delay: Math.random()*300 });
for (let i = 0; i < 50; i++) particles.push({ x: Math.random()*W, y: Math.random()*H, r: Math.random()*2+0.5, vx: (Math.random()-0.5)*0.4, vy: (Math.random()-0.5)*0.4, alpha: Math.random()*0.3+0.1 });
for (let i = 0; i < 40; i++) sparks.push({ x: Math.random()*W, y: Math.random()*H, r: Math.random()*2+1, speed: Math.random()*1.2+0.5, phase: Math.random()*Math.PI*2, hue: Math.random()*60+260 });
for (let i = 0; i < 80; i++) grass.push({ x: Math.random()*W, y: H-Math.random()*20, h: Math.random()*15+8, phase: Math.random()*Math.PI*2, speed: Math.random()*0.05+0.02 });
for (let i = 0; i < 40; i++) matrixDrops.push({ x: Math.random()*W, y: Math.random()*H, speed: Math.random()*4+2, len: Math.random()*20+10 });
for (let i = 0; i < 30; i++) oceanBubbles.push({ x: Math.random()*W, y: Math.random()*H, r: Math.random()*4+1, speed: Math.random()*1+0.5, phase: Math.random()*Math.PI*2 });

function loadProgress() {
  try {
    const saved = localStorage.getItem("pingpong_mega9");
    if (saved) {
      const p = JSON.parse(saved);
      progress = { ...progress, ...p };
      progress.achievements = { ...progress.achievements, ...(p.achievements || {}) };
      if (!progress.unlockedBackgrounds) progress.unlockedBackgrounds = [0, 1, 2, 3];
    }
  } catch (e) {}
}
function saveProgress() { try { localStorage.setItem("pingpong_mega9", JSON.stringify(progress)); } catch (e) {} }
function checkDailyBonus() {
  const today = new Date().toDateString();
  if (progress.lastDaily !== today) { progress.coins += 5; progress.lastDaily = today; saveProgress(); return true; }
  return false;
}

let audioCtx = null, musicInterval = null;
function initAudio() {
  if (!audioCtx) { try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch (e) {} }
  if (audioCtx && audioCtx.state === "suspended") audioCtx.resume();
  return audioCtx;
}
function beep(freq, duration, type = "square", volume = 0.08) {
  if (!settings.soundOn) return;
  const ac = initAudio(); if (!ac) return;
  try {
    const osc = ac.createOscillator(), gain = ac.createGain();
    osc.type = type; osc.frequency.value = freq; gain.gain.value = volume;
    osc.connect(gain); gain.connect(ac.destination);
    osc.start();
    gain.gain.exponentialRampToValueAtTime(0.0001, ac.currentTime + duration);
    osc.stop(ac.currentTime + duration);
  } catch (e) {}
}
const NOTES = [261.63, 329.63, 392.00, 523.25, 392.00, 329.63, 261.63, 196.00];
function startMusic() {
  const ac = initAudio(); if (!ac) return;
  stopMusic(); settings.musicOn = true;
  let i = 0;
  const playNote = () => {
    if (!settings.musicOn || !audioCtx) return;
    try {
      const osc = audioCtx.createOscillator(), g = audioCtx.createGain();
      osc.type = "triangle"; osc.frequency.value = NOTES[i % NOTES.length];
      g.gain.setValueAtTime(0.04, audioCtx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 0.35);
      osc.connect(g); g.connect(audioCtx.destination);
      osc.start(); osc.stop(audioCtx.currentTime + 0.4);
    } catch (e) {}
    i++;
  };
  playNote(); musicInterval = setInterval(playNote, 350);
}
function stopMusic() { settings.musicOn = false; if (musicInterval) { clearInterval(musicInterval); musicInterval = null; } }

const sfxHit    = () => { beep(420, 0.08); vibrate(15); };
const sfxWall   = () => beep(300, 0.05, "triangle");
const sfxScore  = () => beep(660, 0.18, "sine");
const sfxWin    = () => { beep(523,0.15); setTimeout(()=>beep(659,0.15),150); setTimeout(()=>beep(784,0.3),300); };
const sfxClick  = () => beep(500, 0.05, "square");
const sfxBonus  = () => { beep(880, 0.1, "sine"); setTimeout(()=>beep(1100,0.1,"sine"),80); vibrate(20); };
const sfxShield = () => { beep(300, 0.15, "sawtooth"); vibrate(30); };
const sfxExpire = () => beep(200, 0.1, "sawtooth");
const sfxBuy    = () => { beep(600, 0.1); setTimeout(()=>beep(900,0.15),100); setTimeout(()=>beep(1200,0.2),200); };
const sfxReward = () => { beep(880,0.1); setTimeout(()=>beep(1100,0.1),100); setTimeout(()=>beep(1320,0.15),200); setTimeout(()=>beep(1760,0.3),350); };

function vibrate(ms) { if (settings.vibrationOn && navigator.vibrate) navigator.vibrate(ms); }

const keys = {};
document.addEventListener("keydown", e => {
  if (pwdOverlay.classList.contains("show")) return;
  keys[e.key] = true;
  if (e.key === " ") { e.preventDefault(); handleSpace(); }
  if (e.key === "Escape") { if (state === "PLAY") setPause(true); else if (state === "PAUSE") setPause(false); }
  if (state === "MENU") {
    if (e.key === "ArrowUp" || e.key === "w" || e.key === "W") menuSelection = (menuSelection + 4) % 5;
    if (e.key === "ArrowDown" || e.key === "s" || e.key === "S") menuSelection = (menuSelection + 1) % 5;
    if (e.key === "Enter") menuAction();
  }
  if (state === "SETTINGS") {
    if (e.key === "ArrowDown") settingsScroll = Math.min(SETTINGS_CONTENT_H - VIEW_H, settingsScroll + 20);
    if (e.key === "ArrowUp") settingsScroll = Math.max(0, settingsScroll - 20);
  }
  if (state === "SHOP") {
    if (e.key === "ArrowDown") shopScroll = Math.min(SHOP_CONTENT_H - VIEW_H, shopScroll + 20);
    if (e.key === "ArrowUp") shopScroll = Math.max(0, shopScroll - 20);
  }
});
document.addEventListener("keyup", e => keys[e.key] = false);

canvas.addEventListener("wheel", e => {
  if (state === "SETTINGS") {
    e.preventDefault();
    settingsScroll = Math.max(0, Math.min(SETTINGS_CONTENT_H - VIEW_H, settingsScroll + (e.deltaY > 0 ? 20 : -20)));
  } else if (state === "SHOP") {
    e.preventDefault();
    shopScroll = Math.max(0, Math.min(SHOP_CONTENT_H - VIEW_H, shopScroll + (e.deltaY > 0 ? 20 : -20)));
  }
}, { passive: false });

function setPause(p) {
  if (p && state === "PLAY") { state = "PAUSE"; btnPause.style.display = "none"; }
  else if (!p && state === "PAUSE") { state = "PLAY"; btnPause.style.display = "block"; }
}

function menuAction() {
  if (menuSelection === 0) { mode = "AI"; state = "SETTINGS"; settingsScroll = 0; }
  else if (menuSelection === 1) { mode = "2P"; state = "SETTINGS"; settingsScroll = 0; }
  else if (menuSelection === 2) { state = "SETTINGS"; settingsScroll = 0; }
  else if (menuSelection === 3) { state = "ACHIEVEMENTS"; }
  else if (menuSelection === 4) { state = "SHOP"; shopScroll = 0; }
}

function getPos(e) {
  const rect = canvas.getBoundingClientRect();
  const scaleX = W / rect.width, scaleY = H / rect.height;
  const cx = e.touches ? e.touches[0].clientX : e.clientX;
  const cy = e.touches ? e.touches[0].clientY : e.clientY;
  return { x: (cx - rect.left) * scaleX, y: (cy - rect.top) * scaleY };
}

function movePaddle(p, tx, ty, side) {
  if (settings.paddleMode === "full") {
    p.x = tx - p.pw / 2; p.y = ty - p.ph / 2;
    if (side === "left") p.x = Math.max(0, Math.min(W/2 - p.pw - 4, p.x));
    else p.x = Math.max(W/2 + 4, Math.min(W - p.pw, p.x));
  } else {
    p.y = ty - p.ph / 2;
    if (side === "left") p.x = 14; else p.x = W - 14 - p.pw;
  }
  clampPaddle(p);
}
function clampPaddle(p) {
  p.ph = Math.max(40, Math.min(220, p.ph));
  p.y = Math.max(0, Math.min(H - p.ph, p.y));
  if (settings.paddleMode === "full") p.x = Math.max(0, Math.min(W - p.pw, p.x));
}

function touchStart(e) {
  if (pwdOverlay.classList.contains("show")) return;
  e.preventDefault(); initAudio();
  if (state === "SETTINGS" || state === "SHOP") {
    const rect = canvas.getBoundingClientRect();
    const scaleY = H / rect.height;
    const startY = (e.touches[0].clientY - rect.top) * scaleY;
    const isShop = state === "SHOP";
    let startScroll = isShop ? shopScroll : settingsScroll;
    const maxScroll = isShop ? SHOP_CONTENT_H - VIEW_H : SETTINGS_CONTENT_H - VIEW_H;
    const onMove = ev => {
      const y = (ev.touches[0].clientY - rect.top) * scaleY;
      const val = Math.max(0, Math.min(maxScroll, startScroll + (startY - y)));
      if (isShop) shopScroll = val; else settingsScroll = val;
    };
    const onEnd = () => { canvas.removeEventListener("touchmove", onMove); canvas.removeEventListener("touchend", onEnd); };
    canvas.addEventListener("touchmove", onMove, { passive: false });
    canvas.addEventListener("touchend", onEnd);
  }
  if (state !== "PLAY") { handleClick(e); return; }
  const rect = canvas.getBoundingClientRect();
  const scaleX = W / rect.width, scaleY = H / rect.height;
  for (const t of e.changedTouches) {
    const x = (t.clientX - rect.left) * scaleX;
    const y = (t.clientY - rect.top) * scaleY;
    const side = x < W/2 ? "left" : "right";
    if (mode === "AI") movePaddle(player, x, y, "left");
    else { activeTouches.set(t.identifier, side); if (side === "left") movePaddle(player, x, y, "left"); else movePaddle(ai, x, y, "right"); }
  }
}
function touchMove(e) {
  if (pwdOverlay.classList.contains("show")) return;
  e.preventDefault(); if (state !== "PLAY") return;
  const rect = canvas.getBoundingClientRect();
  const scaleX = W / rect.width, scaleY = H / rect.height;
  for (const t of e.changedTouches) {
    const x = (t.clientX - rect.left) * scaleX;
    const y = (t.clientY - rect.top) * scaleY;
    if (mode === "AI") movePaddle(player, x, y, "left");
    else { const side = x < W/2 ? "left" : "right"; activeTouches.set(t.identifier, side); if (side === "left") movePaddle(player, x, y, "left"); else movePaddle(ai, x, y, "right"); }
  }
}
function touchEnd(e) { if (pwdOverlay.classList.contains("show")) return; e.preventDefault(); for (const t of e.changedTouches) activeTouches.delete(t.identifier); }
function mouseMove(e) {
  if (pwdOverlay.classList.contains("show")) return;
  if (state !== "PLAY") return;
  const rect = canvas.getBoundingClientRect();
  const scaleX = W / rect.width, scaleY = H / rect.height;
  const x = (e.clientX - rect.left) * scaleX;
  const y = (e.clientY - rect.top) * scaleY;
  if (mode === "AI") movePaddle(player, x, y, "left");
  else { if (x < W/2) movePaddle(player, x, y, "left"); else movePaddle(ai, x, y, "right"); }
}

function handleClick(e) {
  if (pwdOverlay.classList.contains("show")) return;
  if (e.touches) e.preventDefault();
  initAudio();
  const pos = getPos(e);
  sfxClick();
  if (state === "PLAY") return;

  if (state === "MENU") {
    const bw = 260, bh = 40, bx = W/2 - bw/2;
    const items = [
      { y: H/2 - 100, action: () => { mode = "AI"; state = "SETTINGS"; settingsScroll = 0; } },
      { y: H/2 - 55, action: () => { mode = "2P"; state = "SETTINGS"; settingsScroll = 0; } },
      { y: H/2 - 10, action: () => { state = "SETTINGS"; settingsScroll = 0; } },
      { y: H/2 + 35, action: () => { state = "ACHIEVEMENTS"; } },
      { y: H/2 + 80, action: () => { state = "SHOP"; shopScroll = 0; } }
    ];
    items.forEach(it => { if (pos.x > bx && pos.x < bx + bw && pos.y > it.y && pos.y < it.y + bh) it.action(); });
    return;
  }

  if (state === "ACHIEVEMENTS") { if (pos.y > H - 50) state = "MENU"; return; }

  if (state === "SHOP") {
    if (pos.y > H - 50 && pos.y < H - 5) { state = "MENU"; return; }
    const sy = pos.y + shopScroll;
    if (pos.x > W/2 - 120 && pos.x < W/2 + 120 && sy > 100 && sy < 145) { showPasswordDialog(); return; }
    for (let i = 0; i < BACKGROUNDS.length; i++) {
      const col = i % 4, row = Math.floor(i / 4);
      const bx = 60 + col * 180, by = 180 + row * 100;
      if (pos.x > bx && pos.x < bx + 160 && sy > by && sy < by + 85) {
        const unlocked = progress.unlockedBackgrounds.includes(i);
        if (!unlocked && progress.coins >= BACKGROUNDS[i].cost) {
          progress.coins -= BACKGROUNDS[i].cost;
          progress.unlockedBackgrounds.push(i); saveProgress(); sfxBuy();
        } else if (unlocked) settings.bgIndex = i;
      }
    }
    const cols = [3, 4, 5];
    cols.forEach((idx, i) => {
      const bx = 60 + i * 180;
      if (pos.x > bx && pos.x < bx + 160 && sy > 400 && sy < 480) {
        if (!progress.unlockedColors.includes(idx) && progress.coins >= PADDLE_COLORS[idx].cost) {
          progress.coins -= PADDLE_COLORS[idx].cost;
          progress.unlockedColors.push(idx); saveProgress(); sfxBuy();
        } else if (progress.unlockedColors.includes(idx)) settings.colorIndex = idx;
      }
    });
    return;
  }

  if (state === "SETTINGS") {
    const cx = W/2;
    const sy = pos.y + settingsScroll;
    for (let i = 0; i < 3; i++) { const bx = cx - 170 + i * 115; if (pos.x > bx && pos.x < bx + 100 && sy > 108 && sy < 142) settings.difficulty = i; }
    if (pos.x > cx + 60 && pos.x < cx + 100 && sy > 175 && sy < 211) settings.winScore = Math.min(50, settings.winScore + 1);
    if (pos.x > cx - 100 && pos.x < cx - 60 && sy > 175 && sy < 211) settings.winScore = Math.max(3, settings.winScore - 1);
    if (pos.x > cx - 80 && pos.x < cx + 80 && sy > 260 && sy < 296) settings.bonusesOn = !settings.bonusesOn;
    if (pos.x > cx - 150 && pos.x < cx - 15 && sy > 325 && sy < 361) settings.paddleMode = "vertical";
    if (pos.x > cx + 15 && pos.x < cx + 150 && sy > 325 && sy < 361) settings.paddleMode = "full";
    for (let i = 0; i < GAME_MODES.length; i++) { const bx = cx - 200 + i * 80; if (pos.x > bx && pos.x < bx + 70 && sy > 390 && sy < 426) settings.gameMode = i; }
    for (let i = 0; i < BALL_TYPES.length; i++) { const bx = cx - 180 + i * 75; if (pos.x > bx && pos.x < bx + 65 && sy > 490 && sy < 526) settings.ballType = i; }
    if (pos.x > cx - 200 && pos.x < cx - 100 && sy > 590 && sy < 626) { if (settings.musicOn) stopMusic(); else startMusic(); }
    if (pos.x > cx - 80 && pos.x < cx + 20 && sy > 590 && sy < 626) settings.soundOn = !settings.soundOn;
    if (pos.x > cx + 40 && pos.x < cx + 160 && sy > 590 && sy < 626) settings.effectsOn = !settings.effectsOn;
    if (pos.x > cx - 200 && pos.x < cx - 100 && sy > 660 && sy < 696) settings.vibrationOn = !settings.vibrationOn;
    if (pos.x > cx - 80 && pos.x < cx + 20 && sy > 660 && sy < 696) settings.aimOn = !settings.aimOn;
    // ← НОВАЯ НАСТРОЙКА: собирать бонусы ракетой
    if (pos.x > cx - 80 && pos.x < cx + 80 && sy > 730 && sy < 766) settings.collectBonusesByPaddle = !settings.collectBonusesByPaddle;
    if (pos.x > cx - 110 && pos.x < cx + 110 && sy > 850 && sy < 895) startGame(mode);
    if (pos.x > cx - 110 && pos.x < cx + 110 && sy > 905 && sy < 940) state = "MENU";
    return;
  }

  if (state === "PAUSE") {
    const bw = 260, bh = 45, bx = W/2 - bw/2;
    if (pos.x > bx && pos.x < bx + bw) {
      if (pos.y > H/2 - 50 && pos.y < H/2 - 5) setPause(false);
      if (pos.y > H/2 + 5 && pos.y < H/2 + 50) restartGame();
      if (pos.y > H/2 + 60 && pos.y < H/2 + 105) { state = "MENU"; btnPause.style.display = "none"; }
    }
    return;
  }

  if (state === "WIN") {
    const bw = 240, bh = 45, bx = W/2 - bw/2;
    if (pos.x > bx && pos.x < bx + bw) {
      if (pos.y > H/2 + 30 && pos.y < H/2 + 75) restartGame();
      if (pos.y > H/2 + 85 && pos.y < H/2 + 130) { state = "MENU"; btnPause.style.display = "none"; }
    }
    return;
  }
}

canvas.addEventListener("touchstart", touchStart, { passive: false });
canvas.addEventListener("touchmove", touchMove, { passive: false });
canvas.addEventListener("touchend", touchEnd, { passive: false });
canvas.addEventListener("touchcancel", touchEnd, { passive: false });
canvas.addEventListener("mousemove", mouseMove);
canvas.addEventListener("click", handleClick);

btnPause.addEventListener("click", e => { e.stopPropagation(); if (state === "PLAY") setPause(true); });

function handleSpace() {
  if (state === "MENU") menuAction();
  else if (state === "SETTINGS") startGame(mode);
  else if (state === "PLAY") setPause(true);
  else if (state === "PAUSE") setPause(false);
  else if (state === "WIN") restartGame();
  else if (state === "ACHIEVEMENTS" || state === "SHOP") state = "MENU";
}

function getBallColor() { return BALL_TYPES[settings.ballType].color; }

function resetBall(dir) {
  ball.x = W/2; ball.y = H/2;
  const angle = (Math.random() * Math.PI/3) - Math.PI/6;
  const speed = BASE_SPEED + (player.score + ai.score) * 0.12;
  ball.dx = Math.cos(angle) * speed * dir;
  ball.dy = Math.sin(angle) * speed;
  ball.color = getBallColor();
  ball.trail = [];
  ball.lastHitBy = "none";
  ball2.active = false;
  if (BALL_TYPES[settings.ballType].id === "bouncy") { ball.dx *= 1.2; ball.dy *= 1.2; }
}

function startGame(m) {
  mode = m;
  player.score = 0; ai.score = 0;
  player.ph = BASE_PADDLE_H; ai.ph = BASE_PADDLE_H;
  player.pw = BASE_PADDLE_W; ai.pw = BASE_PADDLE_W;
  player.activeBonuses = []; ai.activeBonuses = [];
  player.y = H/2 - player.ph/2; ai.y = H/2 - ai.ph/2;
  player.x = 14; ai.x = W - 14 - ai.pw;
  winner = ""; bonuses = []; bonusTimer = 0;
  targets = []; confetti = []; particlesFx = [];
  screenShake = 0; flashAlpha = 0;
  activeTouches.clear();
  gameTimer = 0; timerLeft = 60;
  matchTime = 0;
  gameStartTime = Date.now();
  tournamentRound = 0; tournamentWins = 0;
  state = "PLAY";
  btnPause.style.display = "block";
  resetBall(Math.random() > 0.5 ? 1 : -1);
  if (settings.musicOn) startMusic();
}

function restartGame() { startGame(mode); }

function addXP(amount) {
  progress.xp += amount;
  const needed = progress.level * 100;
  if (progress.xp >= needed) { progress.xp -= needed; progress.level++; progress.coins += 10; }
  saveProgress();
}

function awardAchievement(id, name, reward) {
  progress.coins += reward;
  saveProgress();
  sfxReward();
  flashAlpha = 0.5;
  for (let i = 0; i < 40; i++) {
    confetti.push({
      x: Math.random()*W, y: -20,
      vx: (Math.random()-0.5)*4, vy: Math.random()*3+2,
      color: `hsl(${Math.random()*360},100%,60%)`,
      size: Math.random()*5+3, rot: Math.random()*Math.PI*2, rotV: (Math.random()-0.5)*0.3
    });
  }
}

function checkWin() {
  const isSudden = GAME_MODES[settings.gameMode].id === "sudden";
  const isTimed = GAME_MODES[settings.gameMode].id === "timed";
  const isTournament = GAME_MODES[settings.gameMode].id === "tournament";
  let ended = false;
  if (isSudden && (player.score > 0 || ai.score > 0)) ended = true;
  else if (isTimed && timerLeft <= 0) ended = true;
  else if (player.score >= settings.winScore || ai.score >= settings.winScore) ended = true;
  if (!ended) return;

  winner = player.score > ai.score ? (mode === "2P" ? "ИГРОК 1" : "ИГРОК") : (mode === "2P" ? "ИГРОК 2" : "ИИ");
  if (player.score === ai.score) winner = "НИЧЬЯ";

  if (isTournament) {
    if (player.score > ai.score) { tournamentWins++; progress.coins += 3; }
    tournamentRound++;
    if (tournamentRound < tournamentTotal && tournamentWins < 2) {
      settings.difficulty = Math.min(2, settings.difficulty + 1);
      startGame(mode);
      return;
    } else winner = tournamentWins >= 2 ? "ИГРОК (ТУРНИР)" : "ИИ (ТУРНИР)";
  }

  state = "WIN"; btnPause.style.display = "none"; sfxWin();
  if (winner.startsWith("ИГРОК")) {
    progress.achievements.totalWins++; currentStreak++;
    if (currentStreak > progress.achievements.longestStreak) progress.achievements.longestStreak = currentStreak;
    if (player.score > progress.achievements.bestScore) progress.achievements.bestScore = player.score;
    progress.coins += 5;
    addXP(20);

    if (!progress.achievements.firstWin) {
      progress.achievements.firstWin = true;
      awardAchievement("firstWin", "Первая победа", 20);
    }
    if (currentStreak >= 3 && !progress.achievements.streak3) {
      progress.achievements.streak3 = true;
      awardAchievement("streak3", "Серия из 3 побед", 50);
    }
    const gameTime = (Date.now() - gameStartTime) / 1000;
    if (gameTime < 30 && settings.winScore >= 5 && !progress.achievements.speedWin) {
      progress.achievements.speedWin = true;
      awardAchievement("speedWin", "Быстрая победа", 30);
    }
  } else currentStreak = 0;
  saveProgress();

  if (settings.effectsOn) {
    for (let i = 0; i < 80; i++) {
      confetti.push({ x: Math.random()*W, y: -20, vx: (Math.random()-0.5)*4, vy: Math.random()*4+2, color: `hsl(${Math.random()*360},100%,60%)`, size: Math.random()*6+3, rot: Math.random()*Math.PI*2, rotV: (Math.random()-0.5)*0.3 });
    }
  }
}

function spawnBonus() {
  if (!settings.bonusesOn) return;
  const type = BONUS_TYPES[Math.floor(Math.random() * BONUS_TYPES.length)];
  bonuses.push({
    x: 100 + Math.random()*(W-200), y: 50 + Math.random()*(H-100), r: 18,
    type: type.type, name: type.name, icon: type.icon, color: type.color,
    duration: type.duration, life: 500
  });
}

function applyBonus(bonus, who) {
  sfxBonus(); progress.achievements.totalBonuses++;
  const target = who === "player" ? player : ai;
  const enemy = who === "player" ? ai : player;
  target.activeBonuses = target.activeBonuses.filter(b => b.type !== bonus.type);
  target.activeBonuses.push({
    type: bonus.type, name: bonus.name, icon: bonus.icon, color: bonus.color,
    timeLeft: bonus.duration, duration: bonus.duration
  });
  if (bonus.type === "grow") target.ph = Math.min(220, target.ph + 30);
  else if (bonus.type === "shrink") enemy.ph = Math.max(40, enemy.ph - 25);
  else if (bonus.type === "slow") { ball.dx *= 0.7; ball.dy *= 0.7; }
  else if (bonus.type === "fire") { ball.dx *= 1.3; ball.dy *= 1.3; ball.color = "#ff5252"; }
  else if (bonus.type === "double") {
    // Второй мяч летит в сторону противника того, кто подобрал
    ball2.active = true;
    ball2.x = W/2; ball2.y = H/2; ball2.r = 9;
    ball2.color = "#00ffff";
    ball2.trail = [];
    if (who === "player") {
      ball2.dx = Math.abs(ball.dx) || BASE_SPEED;
      ball2.lastHitBy = "player";
    } else {
      ball2.dx = -Math.abs(ball.dx) || -BASE_SPEED;
      ball2.lastHitBy = "ai";
    }
    ball2.dy = (Math.random() - 0.5) * 4;
  }
  if (progress.achievements.totalBonuses >= 20 && !progress.achievements.collector) {
    progress.achievements.collector = true;
    awardAchievement("collector", "Коллекционер", 40);
  }
  saveProgress();
}

function updateActiveBonuses(p) {
  for (let i = p.activeBonuses.length - 1; i >= 0; i--) {
    const b = p.activeBonuses[i];
    b.timeLeft--;
    if (b.timeLeft <= 0) {
      if (b.type === "grow") p.ph = Math.max(BASE_PADDLE_H, p.ph - 30);
      if (b.type === "double") ball2.active = false;
      if (b.type === "fire") ball.color = getBallColor();
      p.activeBonuses.splice(i, 1);
      sfxExpire();
    }
  }
}

function updateBonuses() {
  bonusTimer++;
  if (settings.bonusesOn && bonusTimer > 180 && bonuses.length < 2) { spawnBonus(); bonusTimer = 0; }
  for (let i = bonuses.length - 1; i >= 0; i--) {
    const b = bonuses[i]; b.life--;

    // Сбор мячом (стандартно)
    const distBall = Math.hypot(ball.x - b.x, ball.y - b.y);
    if (distBall < ball.r + b.r) {
      applyBonus(b, ball.dx > 0 ? "player" : "ai");
      bonuses.splice(i, 1);
      continue;
    }

    // Сбор ракеткой (если включено)
    if (settings.collectBonusesByPaddle) {
      const dp = Math.hypot((player.x + player.pw/2) - b.x, (player.y + player.ph/2) - b.y);
      const da = Math.hypot((ai.x + ai.pw/2) - b.x, (ai.y + ai.ph/2) - b.y);
      if (dp < Math.max(player.pw, player.ph)/2 + b.r) {
        applyBonus(b, "player");
        bonuses.splice(i, 1);
        continue;
      }
      if (da < Math.max(ai.pw, ai.ph)/2 + b.r) {
        applyBonus(b, "ai");
        bonuses.splice(i, 1);
        continue;
      }
    }

    if (b.life <= 0) bonuses.splice(i, 1);
  }
  updateActiveBonuses(player);
  updateActiveBonuses(ai);
}

function updateAI() {
  const diff = DIFF_VALUES[settings.difficulty];
  const style = diff.aiStyle;
  const aiCenterY = ai.y + ai.ph/2;
  const aiCenterX = ai.x + ai.pw/2;
  let targetY = ball.y + (Math.random()-0.5) * diff.aiErr;
  let targetX = W - 14 - ai.pw;
  if (settings.paddleMode === "full") {
    let preferredX = W - 36 - ai.pw;
    if (style === "aggressive") preferredX = W - 100 - ai.pw;
    if (style === "defensive") preferredX = W - 20 - ai.pw;
    if (ball.x > W/2) { targetX = Math.min(W - ai.pw - 12, ball.x + 40); if (ball.x > W - 180) targetX = W - ai.pw - 24; }
    else targetX = preferredX;
    targetX += (Math.random()-0.5) * diff.aiErr * 1.5;
    targetX = Math.max(W/2 + 4, Math.min(W - ai.pw, targetX));
    const dx = targetX - aiCenterX;
    if (Math.abs(dx) > 4) ai.x += Math.sign(dx) * Math.min(diff.aiSpeed*0.8, Math.abs(dx));
    const dy = targetY - aiCenterY;
    if (Math.abs(dy) > 6) ai.y += Math.sign(dy) * Math.min(diff.aiSpeed, Math.abs(dy));
  } else {
    if (ball.x > W/2) { if (targetY > aiCenterY + 8) ai.y += diff.aiSpeed; else if (targetY < aiCenterY - 8) ai.y -= diff.aiSpeed; }
    ai.x = W - 14 - ai.pw;
  }
  clampPaddle(ai);
}

function updateTargets() {
  if (GAME_MODES[settings.gameMode].id !== "targets") { targets = []; return; }
  if (targets.length < 3 && Math.random() < 0.01) {
    targets.push({ x: 100 + Math.random()*(W-200), y: 80 + Math.random()*(H-160), r: 20, life: 600 });
  }
  for (let i = targets.length - 1; i >= 0; i--) {
    const t = targets[i]; t.life--;
    const d1 = Math.hypot(ball.x - t.x, ball.y - t.y);
    if (d1 < ball.r + t.r) { if (ball.dx > 0) player.score++; else ai.score++; sfxBonus(); targets.splice(i, 1); continue; }
    if (ball2.active) {
      const d2 = Math.hypot(ball2.x - t.x, ball2.y - t.y);
      if (d2 < ball2.r + t.r) { if (ball2.dx > 0) player.score++; else ai.score++; sfxBonus(); targets.splice(i, 1); continue; }
    }
    if (t.life <= 0) targets.splice(i, 1);
  }
}

// ---------- СВОБОДНЫЙ РЕЖИМ: пока мяч на твоей половине — отбивай сколько угодно ----------
function handlePaddleHit(b, p, side) {
  // b — мяч, p — ракетка, side — "left"/"right"
  const isPlayerHalf = side === "left" ? b.x < W/2 : b.x > W/2;
  const movingToPaddle = side === "left" ? b.dx < 0 : b.dx > 0;

  // Условие касания
  let touching = false;
  if (side === "left") {
    touching = b.dx < 0 && b.x - b.r < p.x + p.pw && b.x - b.r > p.x - 20 &&
               b.y > p.y - b.r && b.y < p.y + p.ph + b.r;
  } else {
    touching = b.dx > 0 && b.x + b.r > p.x && b.x + b.r < p.x + p.pw + 20 &&
               b.y > p.y - b.r && b.y < p.y + p.ph + b.r;
  }

  if (!touching) return false;

  // Свободный режим: если мяч на своей половине — отбиваем без ограничений
  const freeMode = settings.paddleMode === "full";

  if (side === "left") {
    b.x = p.x + p.pw + b.r;
    const hit = (b.y - (p.y + p.ph/2)) / (p.ph/2);
    const speed = Math.min(Math.hypot(b.dx, b.dy) * 1.05, 15);
    const angle = hit * (Math.PI/3);
    b.dx = Math.cos(angle) * speed;
    b.dy = Math.sin(angle) * speed;
    b.lastHitBy = "player";
    sfxHit();
    if (settings.effectsOn) {
      screenShake = 3;
      for (let i = 0; i < 5; i++) particlesFx.push({ x: p.x + p.pw, y: b.y, vx: Math.random()*3+1, vy: (Math.random()-0.5)*3, color: b.color, life: 20 });
    }
  } else {
    b.x = p.x - b.r;
    const hit = (b.y - (p.y + p.ph/2)) / (p.ph/2);
    const speed = Math.min(Math.hypot(b.dx, b.dy) * 1.05, 15);
    const angle = Math.PI - hit * (Math.PI/3);
    b.dx = Math.cos(angle) * speed;
    b.dy = Math.sin(angle) * speed;
    b.lastHitBy = "ai";
    sfxHit();
    if (settings.effectsOn) screenShake = 3;
  }
  return true;
}

function update() {
  animTime++;
  updateParticles();
  updateTargets();
  if (settings.effectsOn) {
    for (let i = confetti.length - 1; i >= 0; i--) {
      const c = confetti[i]; c.x += c.vx; c.y += c.vy; c.vy += 0.15; c.rot += c.rotV;
      if (c.y > H + 30) confetti.splice(i, 1);
    }
    for (let i = particlesFx.length - 1; i >= 0; i--) {
      const p = particlesFx[i]; p.x += p.vx; p.y += p.vy; p.vy += 0.1; p.life--;
      if (p.life <= 0) particlesFx.splice(i, 1);
    }
  }
  if (screenShake > 0) screenShake *= 0.9;
  if (flashAlpha > 0) flashAlpha -= 0.03;
  if (state !== "PLAY") return;

  matchTime++;

  if (GAME_MODES[settings.gameMode].id === "timed") {
    gameTimer++;
    if (gameTimer % 60 === 0) timerLeft--;
    if (timerLeft <= 0) { checkWin(); return; }
  }

  const pSpeed = 7;
  if (keys["w"] || keys["W"]) player.y -= pSpeed;
  if (keys["s"] || keys["S"]) player.y += pSpeed;
  if (settings.paddleMode === "full") {
    if (keys["a"] || keys["A"]) player.x -= pSpeed;
    if (keys["d"] || keys["D"]) player.x += pSpeed;
  }
  if (mode === "2P") {
    if (keys["ArrowUp"]) ai.y -= pSpeed;
    if (keys["ArrowDown"]) ai.y += pSpeed;
    if (settings.paddleMode === "full") {
      if (keys["ArrowLeft"]) ai.x -= pSpeed;
      if (keys["ArrowRight"]) ai.x += pSpeed;
    }
  }
  clampPaddle(player); clampPaddle(ai);
  if (mode === "AI") updateAI();

  if (BALL_TYPES[settings.ballType].id === "zigzag") ball.dy += Math.sin(animTime * 0.1) * 0.15;
  if (player.activeBonuses.some(b => b.type === "magnet") && ball.dx < 0) ball.dy += ((player.y + player.ph/2) - ball.y) * 0.002;
  if (ai.activeBonuses.some(b => b.type === "magnet") && ball.dx > 0) ball.dy += ((ai.y + ai.ph/2) - ball.y) * 0.002;

  ball.trail.push({ x: ball.x, y: ball.y });
  if (ball.trail.length > 8) ball.trail.shift();
  if (ball2.active) { ball2.trail.push({ x: ball2.x, y: ball2.y }); if (ball2.trail.length > 8) ball2.trail.shift(); }

  ball.x += ball.dx; ball.y += ball.dy;
  if (ball2.active) {
    ball2.x += ball2.dx; ball2.y += ball2.dy;
    if (ball2.y - ball2.r < 0) { ball2.y = ball2.r; ball2.dy *= -1; }
    if (ball2.y + ball2.r > H) { ball2.y = H - ball2.r; ball2.dy *= -1; }
    if (ball2.x + ball2.r < 0 || ball2.x - ball2.r > W) ball2.active = false;
  }
  if (ball.y - ball.r < 0) { ball.y = ball.r; ball.dy *= -1; sfxWall(); }
  if (ball.y + ball.r > H) { ball.y = H - ball.r; ball.dy *= -1; sfxWall(); }

  // Столкновение основного мяча
  handlePaddleHit(ball, player, "left");
  handlePaddleHit(ball, ai, "right");

  // Столкновение второго мяча (теперь отбивается!)
  if (ball2.active) {
    if (ball2.y - ball2.r < 0) { ball2.y = ball2.r; ball2.dy *= -1; }
    if (ball2.y + ball2.r > H) { ball2.y = H - ball2.r; ball2.dy *= -1; }

    // Второй мяч отбивается ракетками
    if (ball2.dx < 0 && ball2.x - ball2.r < player.x + player.pw && ball2.x - ball2.r > player.x - 20 &&
        ball2.y > player.y - ball2.r && ball2.y < player.y + player.ph + ball2.r) {
      ball2.x = player.x + player.pw + ball2.r;
      const hit = (ball2.y - (player.y + player.ph/2)) / (player.ph/2);
      const speed = Math.min(Math.hypot(ball2.dx, ball2.dy) * 1.05, 15);
      const angle = hit * (Math.PI/3);
      ball2.dx = Math.cos(angle) * speed;
      ball2.dy = Math.sin(angle) * speed;
      ball2.lastHitBy = "player";
      sfxHit();
    }
    if (ball2.dx > 0 && ball2.x + ball2.r > ai.x && ball2.x + ball2.r < ai.x + ai.pw + 20 &&
        ball2.y > ai.y - ball2.r && ball2.y < ai.y + ai.ph + ball2.r) {
      ball2.x = ai.x - ball2.r;
      const hit = (ball2.y - (ai.y + ai.ph/2)) / (ai.ph/2);
      const speed = Math.min(Math.hypot(ball2.dx, ball2.dy) * 1.05, 15);
      const angle = Math.PI - hit * (Math.PI/3);
      ball2.dx = Math.cos(angle) * speed;
      ball2.dy = Math.sin(angle) * speed;
      ball2.lastHitBy = "ai";
      sfxHit();
    }
    // Гол вторым мячом
    if (ball2.x + ball2.r < 0) { ai.score++; sfxScore(); ball2.active = false; }
    if (ball2.x - ball2.r > W) { player.score++; sfxScore(); ball2.active = false; }
  }

  // Голы основным мячом
  if (ball.x + ball.r < 0) {
    const shieldIdx = player.activeBonuses.findIndex(b => b.type === "shield");
    if (shieldIdx >= 0) { player.activeBonuses.splice(shieldIdx, 1); sfxShield(); resetBall(1); }
    else { ai.score++; sfxScore(); if (settings.effectsOn) flashAlpha = 0.3; checkWin(); if (state === "PLAY") resetBall(1); }
  }
  if (ball.x - ball.r > W) {
    const shieldIdx = ai.activeBonuses.findIndex(b => b.type === "shield");
    if (shieldIdx >= 0) { ai.activeBonuses.splice(shieldIdx, 1); sfxShield(); resetBall(-1); }
    else { player.score++; sfxScore(); if (settings.effectsOn) flashAlpha = 0.3; checkWin(); if (state === "PLAY") resetBall(-1); }
  }
  updateBonuses();
}

function updateParticles() {
  stars.forEach(s => { s.phase += 0.03; s.y += s.speed; if (s.y > H) { s.y = 0; s.x = Math.random()*W; } });
  comets.forEach(c => {
    if (c.delay > 0) { c.delay--; return; }
    c.x += c.speed; c.y += c.speed * 0.5;
    if (c.x > W + 50 || c.y > H + 50) { c.x = -50; c.y = Math.random()*H*0.4; c.speed = Math.random()*2+1.5; c.delay = Math.random()*200+100; }
  });
  particles.forEach(p => { p.x += p.vx; p.y += p.vy; if (p.x < 0) p.x = W; if (p.x > W) p.x = 0; if (p.y < 0) p.y = H; if (p.y > H) p.y = 0; });
  sparks.forEach(sp => { sp.y -= sp.speed; sp.phase += 0.05; if (sp.y < -10) { sp.y = H + 10; sp.x = Math.random()*W; } });
  grass.forEach(g => { g.phase += g.speed; });
  matrixDrops.forEach(d => { d.y += d.speed; if (d.y > H + d.len) { d.y = -d.len; d.x = Math.random()*W; } });
  oceanBubbles.forEach(b => { b.y -= b.speed; b.phase += 0.05; if (b.y < -10) { b.y = H + 10; b.x = Math.random()*W; } });
}

function drawAnimatedBackground() {
  const bg = BACKGROUNDS[settings.bgIndex];
  ctx.fillStyle = bg.field; ctx.fillRect(0, 0, W, H);

  if (bg.anim === "particles") {
    particles.forEach(p => { ctx.globalAlpha = p.alpha; ctx.fillStyle = "#0f0"; ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI*2); ctx.fill(); });
    ctx.globalAlpha = 1;
  }
  if (bg.anim === "stars") {
    stars.forEach(s => { const t = 0.4 + 0.6*Math.abs(Math.sin(s.phase)); ctx.globalAlpha = t*s.twinkle; ctx.fillStyle = "#fff"; ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, Math.PI*2); ctx.fill(); });
    ctx.globalAlpha = 1;
    comets.forEach(c => {
      if (c.delay > 0) return;
      const g = ctx.createLinearGradient(c.x, c.y, c.x - c.len, c.y - c.len*0.5);
      g.addColorStop(0, "rgba(200,220,255,0.9)"); g.addColorStop(1, "rgba(200,220,255,0)");
      ctx.strokeStyle = g; ctx.lineWidth = 2;
      ctx.beginPath(); ctx.moveTo(c.x, c.y); ctx.lineTo(c.x - c.len, c.y - c.len*0.5); ctx.stroke();
    });
  }
  if (bg.anim === "grid") {
    const offset = (animTime * 0.5) % 40;
    ctx.strokeStyle = "rgba(100,255,100,0.1)"; ctx.lineWidth = 1;
    for (let x = -offset; x < W; x += 40) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H); ctx.stroke(); }
    for (let y = -offset; y < H; y += 40) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke(); }
    grass.forEach(g => {
      const sway = Math.sin(g.phase) * 3;
      ctx.strokeStyle = "rgba(50,200,50,0.4)"; ctx.lineWidth = 1.5;
      ctx.beginPath(); ctx.moveTo(g.x, g.y); ctx.quadraticCurveTo(g.x+sway, g.y-g.h*0.5, g.x+sway*1.5, g.y-g.h); ctx.stroke();
    });
  }
  if (bg.anim === "neon") {
    const pulse = 0.5 + 0.5*Math.sin(animTime*0.03);
    const g = ctx.createRadialGradient(W/2, H/2, 0, W/2, H/2, W/2);
    g.addColorStop(0, `rgba(150,50,255,${0.15+pulse*0.15})`);
    g.addColorStop(0.5, `rgba(100,20,200,${0.1+pulse*0.1})`);
    g.addColorStop(1, "rgba(0,0,0,0)");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    sparks.forEach(sp => {
      const a = 0.4 + 0.6*Math.abs(Math.sin(sp.phase));
      ctx.globalAlpha = a; ctx.fillStyle = `hsl(${sp.hue},100%,70%)`;
      ctx.shadowColor = `hsl(${sp.hue},100%,60%)`; ctx.shadowBlur = 8;
      ctx.beginPath(); ctx.arc(sp.x, sp.y, sp.r, 0, Math.PI*2); ctx.fill();
    });
    ctx.shadowBlur = 0; ctx.globalAlpha = 1;
  }
  if (bg.anim === "neonGrid") {
    const offset = (animTime * 1.5) % 50;
    ctx.strokeStyle = "rgba(255,0,255,0.4)"; ctx.lineWidth = 1.5;
    ctx.shadowColor = "#ff00ff"; ctx.shadowBlur = 5;
    for (let x = -offset; x < W; x += 50) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H); ctx.stroke(); }
    for (let y = -offset; y < H; y += 50) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke(); }
    ctx.shadowBlur = 0;
  }
  if (bg.anim === "sunset") {
    const g = ctx.createLinearGradient(0, 0, 0, H);
    g.addColorStop(0, "#ff6a3a"); g.addColorStop(0.5, "#a02a5a"); g.addColorStop(1, "#2a0a1a");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "rgba(255,200,100,0.8)";
    ctx.shadowColor = "#ffcc66"; ctx.shadowBlur = 40;
    ctx.beginPath(); ctx.arc(W/2, H*0.6, 50 + Math.sin(animTime*0.02)*5, 0, Math.PI*2); ctx.fill();
    ctx.shadowBlur = 0;
    ctx.strokeStyle = "rgba(255,150,100,0.3)"; ctx.lineWidth = 2;
    for (let i = 0; i < 5; i++) {
      ctx.beginPath();
      for (let x = 0; x < W; x += 10) {
        const y = H*0.7 + i*20 + Math.sin((x + animTime*2) * 0.02 + i) * 8;
        if (x === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
      }
      ctx.stroke();
    }
  }
  if (bg.anim === "ocean") {
    const g = ctx.createLinearGradient(0, 0, 0, H);
    g.addColorStop(0, "#0a1a2a"); g.addColorStop(0.5, "#0a3a5a"); g.addColorStop(1, "#0a5a8a");
    ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
    oceanBubbles.forEach(b => {
      const a = 0.3 + 0.4*Math.abs(Math.sin(b.phase));
      ctx.globalAlpha = a;
      ctx.strokeStyle = "rgba(150,220,255,0.6)"; ctx.lineWidth = 1.5;
      ctx.beginPath(); ctx.arc(b.x, b.y, b.r, 0, Math.PI*2); ctx.stroke();
    });
    ctx.globalAlpha = 1;
    for (let i = 0; i < 3; i++) {
      const lx = W*0.2 + i*W*0.3 + Math.sin(animTime*0.01 + i)*30;
      const lg = ctx.createLinearGradient(lx, 0, lx + 40, H);
      lg.addColorStop(0, "rgba(150,220,255,0.1)"); lg.addColorStop(1, "rgba(150,220,255,0)");
      ctx.fillStyle = lg;
      ctx.beginPath();
      ctx.moveTo(lx - 20, 0); ctx.lineTo(lx + 20, 0);
      ctx.lineTo(lx + 60, H); ctx.lineTo(lx - 60, H); ctx.fill();
    }
  }
  if (bg.anim === "matrix") {
    matrixDrops.forEach(d => {
      const grad = ctx.createLinearGradient(d.x, d.y - d.len, d.x, d.y);
      grad.addColorStop(0, "rgba(0,255,0,0)"); grad.addColorStop(1, "rgba(0,255,0,0.8)");
      ctx.fillStyle = grad;
      ctx.font = "bold 14px monospace";
      for (let i = 0; i < d.len / 14; i++) {
        ctx.globalAlpha = (i / (d.len / 14)) * 0.8;
        ctx.fillText(String.fromCharCode(0x30A0 + Math.floor(Math.random() * 96)), d.x, d.y - i * 14);
      }
      ctx.globalAlpha = 1;
    });
  }

  ctx.strokeStyle = bg.line; ctx.setLineDash([12, 12]);
  ctx.beginPath(); ctx.moveTo(W/2, 0); ctx.lineTo(W/2, H); ctx.stroke(); ctx.setLineDash([]);
  if (state === "PLAY" && mode === "2P") {
    ctx.fillStyle = "rgba(0,255,150,0.05)"; ctx.fillRect(0, 0, W/2, H);
    ctx.fillStyle = "rgba(255,82,82,0.05)"; ctx.fillRect(W/2, 0, W/2, H);
  }
}

function drawBonusPanel(activeBonuses, x, y, align) {
  if (activeBonuses.length === 0) return;
  const panelW = 160, rowH = 38;
  activeBonuses.forEach((b, i) => {
    const by = y + i * (rowH + 5);
    const bx = align === "left" ? x : x - panelW;

    ctx.fillStyle = "rgba(0,0,0,0.75)";
    ctx.strokeStyle = b.color; ctx.lineWidth = 2;
    ctx.beginPath(); ctx.roundRect(bx, by, panelW, rowH, 10); ctx.fill(); ctx.stroke();

    const prog = b.timeLeft / b.duration;
    ctx.fillStyle = b.color; ctx.globalAlpha = 0.4;
    ctx.beginPath(); ctx.roundRect(bx + 2, by + 2, (panelW - 4) * prog, rowH - 4, 8); ctx.fill();
    ctx.globalAlpha = 1;

    ctx.font = "20px Arial"; ctx.textAlign = "left"; ctx.textBaseline = "middle";
    ctx.fillStyle = "#fff";
    ctx.fillText(b.icon, bx + 8, by + rowH/2);

    ctx.font = "bold 13px Arial";
    ctx.fillText(b.name, bx + 34, by + rowH/2 - 6);

    const secs = (b.timeLeft / FPS).toFixed(1);
    ctx.font = "11px Arial";
    ctx.fillStyle = b.timeLeft < 60 ? "#ff5252" : "#aaa";
    ctx.fillText(`${secs}с`, bx + 34, by + rowH/2 + 9);

    const cx2 = bx + panelW - 16, cy2 = by + rowH/2;
    ctx.beginPath(); ctx.arc(cx2, cy2, 10, 0, Math.PI*2);
    ctx.strokeStyle = "rgba(255,255,255,0.2)"; ctx.lineWidth = 2.5; ctx.stroke();
    ctx.beginPath();
    ctx.arc(cx2, cy2, 10, -Math.PI/2, -Math.PI/2 + Math.PI*2 * prog);
    ctx.strokeStyle = b.color; ctx.lineWidth = 2.5; ctx.stroke();
  });
  ctx.textBaseline = "alphabetic";
}

function drawBallWithTrail(b, rainbow) {
  if (settings.effectsOn && b.trail) {
    b.trail.forEach((t, i) => {
      ctx.globalAlpha = (i / b.trail.length) * 0.4;
      ctx.fillStyle = rainbow ? `hsl(${(animTime + i * 30) % 360}, 100%, 60%)` : b.color;
      ctx.beginPath(); ctx.arc(t.x, t.y, b.r * (i/b.trail.length), 0, Math.PI*2); ctx.fill();
    });
    ctx.globalAlpha = 1;
  }
  ctx.fillStyle = rainbow ? `hsl(${animTime % 360}, 100%, 60%)` : b.color;
  ctx.shadowColor = b.color; ctx.shadowBlur = 20;
  ctx.beginPath(); ctx.arc(b.x, b.y, b.r, 0, Math.PI*2); ctx.fill();
  ctx.shadowBlur = 0;
}

function drawGame() {
  let shakeX = 0, shakeY = 0;
  if (settings.effectsOn && screenShake > 0.5) { shakeX = (Math.random()-0.5)*screenShake; shakeY = (Math.random()-0.5)*screenShake; }
  ctx.save(); ctx.translate(shakeX, shakeY);
  drawAnimatedBackground();

  targets.forEach(t => {
    ctx.globalAlpha = t.life < 100 ? 0.3 + 0.7*Math.abs(Math.sin(t.life/10)) : 1;
    ctx.strokeStyle = "#ffd700"; ctx.lineWidth = 3;
    ctx.shadowColor = "#ffd700"; ctx.shadowBlur = 15;
    ctx.beginPath(); ctx.arc(t.x, t.y, t.r, 0, Math.PI*2); ctx.stroke();
    ctx.beginPath(); ctx.arc(t.x, t.y, t.r*0.5, 0, Math.PI*2); ctx.stroke();
    ctx.shadowBlur = 0; ctx.globalAlpha = 1;
  });

  bonuses.forEach(b => {
    ctx.globalAlpha = b.life < 60 ? 0.4 + 0.6*Math.abs(Math.sin(b.life/10)) : 1;
    ctx.fillStyle = b.color; ctx.shadowColor = b.color; ctx.shadowBlur = 15;
    ctx.beginPath(); ctx.arc(b.x, b.y, b.r, 0, Math.PI*2); ctx.fill();
    ctx.shadowBlur = 0;
    ctx.fillStyle = "#fff"; ctx.font = "bold 18px Arial"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
    ctx.fillText(b.icon, b.x, b.y);
    ctx.textBaseline = "alphabetic"; ctx.globalAlpha = 1;
  });

  const pc = PADDLE_COLORS[settings.colorIndex].color;
  ctx.shadowBlur = 15; ctx.shadowColor = pc; ctx.fillStyle = pc;
  ctx.fillRect(player.x, player.y, player.pw, player.ph);
  ctx.fillStyle = "#ff5252"; ctx.shadowColor = "#ff5252";
  ctx.fillRect(ai.x, ai.y, ai.pw, ai.ph);
  ctx.shadowBlur = 0;

  if (player.activeBonuses.some(b => b.type === "shield")) {
    ctx.strokeStyle = "#00e676"; ctx.lineWidth = 3; ctx.shadowColor = "#00e676"; ctx.shadowBlur = 20;
    ctx.strokeRect(player.x-4, player.y-4, player.pw+8, player.ph+8); ctx.shadowBlur = 0;
  }
  if (ai.activeBonuses.some(b => b.type === "shield")) {
    ctx.strokeStyle = "#ff5252"; ctx.lineWidth = 3; ctx.shadowColor = "#ff5252"; ctx.shadowBlur = 20;
    ctx.strokeRect(ai.x-4, ai.y-4, ai.pw+8, ai.ph+8); ctx.shadowBlur = 0;
  }

  if (settings.aimOn && state === "PLAY") {
    ctx.strokeStyle = "rgba(255,255,255,0.3)"; ctx.lineWidth = 1; ctx.setLineDash([5, 5]);
    ctx.beginPath(); ctx.moveTo(ball.x, ball.y); ctx.lineTo(ball.x + ball.dx*10, ball.y + ball.dy*10); ctx.stroke();
    ctx.setLineDash([]);
  }

  drawBallWithTrail(ball, false);
  if (ball2.active) drawBallWithTrail(ball2, true);

  particlesFx.forEach(p => { ctx.globalAlpha = p.life/20; ctx.fillStyle = p.color; ctx.beginPath(); ctx.arc(p.x, p.y, 3, 0, Math.PI*2); ctx.fill(); });
  ctx.globalAlpha = 1;

  ctx.fillStyle = "#fff"; ctx.font = "bold 40px Arial"; ctx.textAlign = "center";
  ctx.fillText(player.score, W/2 - 60, 55);
  ctx.fillText(ai.score, W/2 + 60, 55);

  const matchSecs = Math.floor(matchTime / FPS);
  const matchMin = Math.floor(matchSecs / 60);
  const matchSec = matchSecs % 60;
  ctx.fillStyle = "#888"; ctx.font = "bold 14px Arial";
  ctx.fillText(`⏱ ${matchMin}:${matchSec.toString().padStart(2,"0")}`, W/2, 30);

  if (GAME_MODES[settings.gameMode].id === "timed") {
    ctx.fillStyle = timerLeft <= 10 ? "#ff5252" : "#ffd700";
    ctx.font = "bold 24px Arial";
    ctx.fillText(`⏱ ${timerLeft}`, W/2, 90);
  }
  ctx.fillStyle = "#666"; ctx.font = "12px Arial";
  ctx.fillText(`${GAME_MODES[settings.gameMode].name} · ${BALL_TYPES[settings.ballType].name}`, W/2, 78);

  drawBonusPanel(player.activeBonuses, 14, 75, "left");
  drawBonusPanel(ai.activeBonuses, W - 14, 75, "right");

  if (settings.effectsOn && flashAlpha > 0) { ctx.fillStyle = `rgba(255,255,255,${flashAlpha})`; ctx.fillRect(0, 0, W, H); }
  ctx.restore();

  if (settings.effectsOn) {
    confetti.forEach(c => {
      ctx.save(); ctx.translate(c.x, c.y); ctx.rotate(c.rot);
      ctx.fillStyle = c.color; ctx.fillRect(-c.size/2, -c.size/2, c.size, c.size);
      ctx.restore();
    });
  }
}

function drawButton(x, y, w, h, text, color = "#0f0", active = false) {
  ctx.fillStyle = active ? "rgba(0,255,150,0.3)" : "rgba(0,255,150,0.12)";
  ctx.strokeStyle = color; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.roundRect(x, y, w, h, 10); ctx.fill(); ctx.stroke();
  ctx.fillStyle = color; ctx.font = "bold 15px Arial"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
  ctx.fillText(text, x + w/2, y + h/2);
  ctx.textBaseline = "alphabetic";
}

function drawMenu() {
  drawAnimatedBackground();
  ctx.fillStyle = "#00e676"; ctx.font = "bold 44px Arial"; ctx.textAlign = "center";
  ctx.shadowColor = "#00e676"; ctx.shadowBlur = 20;
  ctx.fillText("🏓 ПИНГ-ПОНГ МЕГА", W/2, 80);
  ctx.shadowBlur = 0;
  const bw = 280, bh = 40, bx = W/2 - bw/2;
  drawButton(bx, H/2 - 100, bw, bh, "1 ИГРОК", "#00e676", menuSelection === 0);
  drawButton(bx, H/2 - 55, bw, bh, "2 ИГРОКА", "#ff5252", menuSelection === 1);
  drawButton(bx, H/2 - 10, bw, bh, "НАСТРОЙКИ", "#00e5ff", menuSelection === 2);
  drawButton(bx, H/2 + 35, bw, bh, "🏆 ДОСТИЖЕНИЯ", "#ffd700", menuSelection === 3);
  drawButton(bx, H/2 + 80, bw, bh, "🛒 МАГАЗИН", "#b06aff", menuSelection === 4);
  ctx.fillStyle = "#ffd700"; ctx.font = "bold 16px Arial";
  ctx.fillText(`💰 ${progress.coins} монет · Уровень ${progress.level} (XP ${progress.xp})`, W/2, H - 50);
  ctx.fillStyle = "#888"; ctx.font = "14px Arial";
  ctx.fillText(`Побед: ${progress.achievements.totalWins} · Рекорд: ${progress.achievements.bestScore}`, W/2, H - 25);
}

function drawAchievements() {
  drawAnimatedBackground();
  ctx.fillStyle = "#ffd700"; ctx.font = "bold 40px Arial"; ctx.textAlign = "center";
  ctx.shadowColor = "#ffd700"; ctx.shadowBlur = 20;
  ctx.fillText("🏆 ДОСТИЖЕНИЯ", W/2, 45);
  ctx.shadowBlur = 0;

  const a = progress.achievements;
  ACHIEVEMENTS_LIST.forEach((ach, i) => {
    const done = a[ach.id];
    const y = 85 + i * 65;
    const bx = 80, bw = W - 160;

    ctx.fillStyle = done ? "rgba(0,255,150,0.15)" : "rgba(100,100,100,0.1)";
    ctx.strokeStyle = done ? "#00e676" : "#444"; ctx.lineWidth = 2;
    ctx.beginPath(); ctx.roundRect(bx, y, bw, 58, 10); ctx.fill(); ctx.stroke();

    ctx.font = "28px Arial"; ctx.textAlign = "left"; ctx.textBaseline = "middle";
    ctx.fillStyle = done ? "#fff" : "#666";
    ctx.fillText(ach.icon, bx + 15, y + 29);

    ctx.fillStyle = done ? "#fff" : "#888"; ctx.font = "bold 16px Arial";
    ctx.fillText(ach.name, bx + 55, y + 18);

    ctx.fillStyle = done ? "#aaa" : "#666"; ctx.font = "12px Arial";
    ctx.fillText(ach.desc, bx + 55, y + 36);

    ctx.textAlign = "right";
    ctx.fillStyle = done ? "#ffd700" : "#888";
    ctx.font = "bold 14px Arial";
    ctx.fillText(`💰 ${ach.reward}`, bx + bw - 15, y + 22);

    ctx.font = "bold 12px Arial";
    ctx.fillStyle = done ? "#00e676" : "#666";
    ctx.fillText(done ? "✅ Получено" : "🔒 Не получено", bx + bw - 15, y + 42);
    ctx.textAlign = "center";
  });

  ctx.fillStyle = "#00e5ff"; ctx.font = "bold 18px Arial";
  ctx.fillText("📊 СТАТИСТИКА", W/2, 360);
  ctx.fillStyle = "#fff"; ctx.font = "14px Arial";
  ctx.fillText(`Побед: ${a.totalWins} · Рекорд: ${a.bestScore} · Бонусов: ${a.totalBonuses}`, W/2, 385);

  drawButton(W/2 - 110, H - 45, 220, 35, "← НАЗАД", "#888");
}

function drawShop() {
  drawAnimatedBackground();
  ctx.fillStyle = "#b06aff"; ctx.font = "bold 34px Arial"; ctx.textAlign = "center";
  ctx.shadowColor = "#b06aff"; ctx.shadowBlur = 20;
  ctx.fillText("🛒 МАГАЗИН", W/2, 38);
  ctx.shadowBlur = 0;
  ctx.fillStyle = "#ffd700"; ctx.font = "bold 18px Arial";
  ctx.fillText(`💰 ${progress.coins} монет`, W/2, 65);

  ctx.save();
  ctx.beginPath(); ctx.rect(0, 75, W, H - 130); ctx.clip();
  const sy = -shopScroll;

  const devBtnX = W/2 - 120, devBtnY = 100 + sy;
  ctx.fillStyle = "rgba(255,215,0,0.2)";
  ctx.strokeStyle = "#ffd700"; ctx.lineWidth = 3;
  ctx.beginPath(); ctx.roundRect(devBtnX, devBtnY, 240, 45, 10); ctx.fill(); ctx.stroke();
  ctx.fillStyle = "#ffd700"; ctx.font = "bold 16px Arial"; ctx.textAlign = "center"; ctx.textBaseline = "middle";
  ctx.fillText("👑 +100 МОНЕТ (ПАРОЛЬ)", W/2, devBtnY + 22);
  ctx.textBaseline = "alphabetic";

  ctx.fillStyle = "#fff"; ctx.font = "bold 18px Arial"; ctx.textAlign = "center";
  ctx.fillText("🎨 Фоны", W/2, 170 + sy);
  for (let i = 0; i < BACKGROUNDS.length; i++) {
    const col = i % 4, row = Math.floor(i / 4);
    const bx = 60 + col * 180, by = 180 + row * 100 + sy;
    const unlocked = progress.unlockedBackgrounds.includes(i);
    const selected = settings.bgIndex === i;

    ctx.fillStyle = selected ? "rgba(0,255,150,0.3)" : (unlocked ? "rgba(0,255,150,0.15)" : "rgba(100,100,100,0.1)");
    ctx.strokeStyle = selected ? "#00e676" : (unlocked ? "#00e676" : "#444");
    ctx.lineWidth = selected ? 3 : 2;
    ctx.beginPath(); ctx.roundRect(bx, by, 160, 85, 10); ctx.fill(); ctx.stroke();

    ctx.fillStyle = BACKGROUNDS[i].field;
    ctx.fillRect(bx + 6, by + 6, 148, 50);
    ctx.strokeStyle = BACKGROUNDS[i].line; ctx.lineWidth = 1;
    ctx.beginPath(); ctx.moveTo(bx + 80, by + 6); ctx.lineTo(bx + 80, by + 56); ctx.stroke();

    ctx.fillStyle = "#fff"; ctx.font = "bold 12px Arial"; ctx.textAlign = "center";
    ctx.fillText(BACKGROUNDS[i].name, bx + 80, by + 70);
    ctx.fillStyle = unlocked ? "#00e676" : "#ffd700"; ctx.font = "bold 11px Arial";
    ctx.fillText(unlocked ? (selected ? "✅ ВЫБРАН" : "✅ КУПЛЕНО") : `💰 ${BACKGROUNDS[i].cost}`, bx + 80, by + 82);
  }

  ctx.fillStyle = "#fff"; ctx.font = "bold 18px Arial"; ctx.textAlign = "center";
  ctx.fillText("🎨 Цвета ракетки", W/2, 390 + sy);
  const cols = [3, 4, 5];
  cols.forEach((idx, i) => {
    const bx = 60 + i * 180;
    const by = 400 + sy;
    const unlocked = progress.unlockedColors.includes(idx);
    const selected = settings.colorIndex === idx;

    ctx.fillStyle = selected ? "rgba(0,255,150,0.3)" : (unlocked ? "rgba(0,255,150,0.15)" : "rgba(100,100,100,0.1)");
    ctx.strokeStyle = selected ? "#00e676" : (unlocked ? "#00e676" : "#444");
    ctx.lineWidth = selected ? 3 : 2;
    ctx.beginPath(); ctx.roundRect(bx, by, 160, 75, 10); ctx.fill(); ctx.stroke();

    ctx.fillStyle = PADDLE_COLORS[idx].color;
    ctx.shadowColor = PADDLE_COLORS[idx].color; ctx.shadowBlur = 15;
    ctx.beginPath(); ctx.arc(bx + 80, by + 25, 15, 0, Math.PI*2); ctx.fill();
    ctx.shadowBlur = 0;

    ctx.fillStyle = "#fff"; ctx.font = "bold 12px Arial"; ctx.textAlign = "center";
    ctx.fillText(PADDLE_COLORS[idx].name, bx + 80, by + 52);
    ctx.fillStyle = unlocked ? "#00e676" : "#ffd700"; ctx.font = "bold 11px Arial";
    ctx.fillText(unlocked ? (selected ? "✅ ВЫБРАН" : "✅ КУПЛЕНО") : `💰 ${PADDLE_COLORS[idx].cost}`, bx + 80, by + 68);
  });

  ctx.restore();

  if (SHOP_CONTENT_H > VIEW_H) {
    const barH = (VIEW_H / SHOP_CONTENT_H) * VIEW_H;
    const barY = 75 + (shopScroll / (SHOP_CONTENT_H - VIEW_H)) * (H - 130 - barH);
    ctx.fillStyle = "rgba(176,106,255,0.4)";
    ctx.fillRect(W - 6, barY, 4, barH);
  }

  drawButton(W/2 - 110, H - 45, 220, 35, "← НАЗАД", "#888");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial"; ctx.textAlign = "center";
  ctx.fillText("прокрутка: колесо / свайп / ↑↓", W/2, H - 10);
}

function drawSettings() {
  drawAnimatedBackground();
  ctx.fillStyle = "#00e5ff"; ctx.font = "bold 28px Arial"; ctx.textAlign = "center";
  ctx.fillText("⚙ НАСТРОЙКИ", W/2, 35);
  ctx.save();
  ctx.beginPath(); ctx.rect(0, 50, W, H - 50); ctx.clip();
  const cx = W/2;
  const sy = -settingsScroll;

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial"; ctx.textAlign = "center";
  ctx.fillText("Сложность ИИ:", cx, 100 + sy);
  for (let i = 0; i < 3; i++) { const bx = cx - 170 + i * 115; drawButton(bx, 108 + sy, 100, 34, DIFF_NAMES[i], "#00e676", settings.difficulty === i); }
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText(DIFF_VALUES[settings.difficulty].desc, cx, 158 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Очков до победы:", cx, 185 + sy);
  drawButton(cx - 100, 180 + sy, 40, 36, "−", "#ff5252");
  ctx.fillStyle = "#fff"; ctx.font = "bold 28px Arial";
  ctx.fillText(settings.winScore, cx, 207 + sy);
  drawButton(cx + 60, 180 + sy, 40, 36, "+", "#00e676");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Сколько очков нужно для победы", cx, 230 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Бонусы:", cx, 260 + sy);
  drawButton(cx - 80, 255 + sy, 160, 36, settings.bonusesOn ? "ВКЛ ✓" : "ВЫКЛ ✗", settings.bonusesOn ? "#00e676" : "#888");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Появление бонусов на поле", cx, 305 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Ракетка:", cx, 335 + sy);
  drawButton(cx - 150, 330 + sy, 135, 36, "ВЕРТИКАЛЬНО", "#00e676", settings.paddleMode === "vertical");
  drawButton(cx + 15, 330 + sy, 135, 36, "СВОБОДНО", "#ffd700", settings.paddleMode === "full");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Свободно — отбивай мяч сколько угодно на своей половине", cx, 380 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Режим игры:", cx, 410 + sy);
  for (let i = 0; i < GAME_MODES.length; i++) { const bx = cx - 200 + i * 80; drawButton(bx, 405 + sy, 70, 36, GAME_MODES[i].name, "#00e5ff", settings.gameMode === i); }
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText(GAME_MODES[settings.gameMode].desc, cx, 455 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Тип мяча:", cx, 490 + sy);
  for (let i = 0; i < BALL_TYPES.length; i++) { const bx = cx - 180 + i * 75; drawButton(bx, 485 + sy, 65, 36, BALL_TYPES[i].name, BALL_TYPES[i].color, settings.ballType === i); }
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText(BALL_TYPES[settings.ballType].desc, cx, 535 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Настройки:", cx, 570 + sy);
  drawButton(cx - 200, 565 + sy, 100, 36, settings.musicOn ? "🎵 ВКЛ" : "🎵 ВЫКЛ", "#ff69b4", settings.musicOn);
  drawButton(cx - 80, 565 + sy, 100, 36, settings.soundOn ? "🔊 ВКЛ" : "🔇 ВЫКЛ", "#4d9fff", settings.soundOn);
  drawButton(cx + 40, 565 + sy, 120, 36, settings.effectsOn ? "✨ ВКЛ" : "✨ ВЫКЛ", "#ffd700", settings.effectsOn);
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Музыка · Звуки · Визуальные эффекты", cx, 615 + sy);

  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Дополнительно:", cx, 645 + sy);
  drawButton(cx - 200, 640 + sy, 100, 36, settings.vibrationOn ? "📳 ВКЛ" : "📳 ВЫКЛ", "#00e5ff", settings.vibrationOn);
  drawButton(cx - 80, 640 + sy, 100, 36, settings.aimOn ? "🎯 ВКЛ" : "🎯 ВЫКЛ", "#ffd700", settings.aimOn);
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Вибрация · Прицел", cx, 690 + sy);

  // ← НОВАЯ НАСТРОЙКА
  ctx.fillStyle = "#fff"; ctx.font = "bold 15px Arial";
  ctx.fillText("Собирать бонусы ракетой:", cx, 730 + sy);
  drawButton(cx - 80, 730 + sy, 160, 36, settings.collectBonusesByPaddle ? "ВКЛ ✓" : "ВЫКЛ ✗", settings.collectBonusesByPaddle ? "#00e676" : "#888");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Для свободного режима — ракетка подбирает бонусы", cx, 780 + sy);

  ctx.fillStyle = "#ffd700"; ctx.font = "bold 13px Arial";
  ctx.fillText("🎨 Фон и цвет ракетки — в МАГАЗИНЕ", cx, 810 + sy);

  drawButton(cx - 110, 850 + sy, 220, 45, "▶ НАЧАТЬ", "#00e676");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Начать игру с текущими настройками", cx, 908 + sy);
  drawButton(cx - 110, 905 + sy, 220, 35, "← НАЗАД", "#888");
  ctx.fillStyle = "#666"; ctx.font = "11px Arial";
  ctx.fillText("Вернуться в меню", cx, 955 + sy);

  ctx.restore();

  if (SETTINGS_CONTENT_H > VIEW_H) {
    const barH = (VIEW_H / SETTINGS_CONTENT_H) * VIEW_H;
    const barY = 50 + (settingsScroll / (SETTINGS_CONTENT_H - VIEW_H)) * (VIEW_H - barH);
    ctx.fillStyle = "rgba(0,255,150,0.3)"; ctx.fillRect(W - 6, barY, 4, barH);
  }
  ctx.fillStyle = "#666"; ctx.font = "12px Arial"; ctx.textAlign = "center";
  ctx.fillText("прокрутка: колесо / свайп / ↑↓", W/2, H - 8);
}

function drawPause() {
  drawGame();
  ctx.fillStyle = "rgba(0,0,0,0.8)"; ctx.fillRect(0, 0, W, H);
  ctx.fillStyle = "#0f0"; ctx.font = "bold 46px Arial"; ctx.textAlign = "center";
  ctx.fillText("⏸ ПАУЗА", W/2, H/2 - 100);
  const bw = 260, bh = 48, bx = W/2 - bw/2;
  drawButton(bx, H/2 - 50, bw, bh, "▶ ПРОДОЛЖИТЬ", "#00e676");
  drawButton(bx, H/2 + 8, bw, bh, "🔄 РЕСТАРТ", "#ffd700");
  drawButton(bx, H/2 + 66, bw, bh, "🏠 В МЕНЮ", "#888");
}

function drawWin() {
  drawGame();
  ctx.fillStyle = "rgba(0,0,0,0.85)"; ctx.fillRect(0, 0, W, H);
  ctx.fillStyle = winner.startsWith("ИГРОК") ? "#00e676" : "#ff5252";
  ctx.font = "bold 46px Arial"; ctx.textAlign = "center";
  ctx.fillText(`🏆 ПОБЕДА: ${winner}`, W/2, H/2 - 80);
  ctx.fillStyle = "#fff"; ctx.font = "bold 34px Arial";
  ctx.fillText(`${player.score} : ${ai.score}`, W/2, H/2 - 30);
  ctx.fillStyle = "#ffd700"; ctx.font = "bold 18px Arial";
  ctx.fillText(`💰 +${winner.startsWith("ИГРОК") ? 5 : 0} монет`, W/2, H/2 + 5);
  const bw = 240, bh = 48, bx = W/2 - bw/2;
  drawButton(bx, H/2 + 30, bw, bh, "🔄 ИГРАТЬ СНОВА", "#00e676");
  drawButton(bx, H/2 + 88, bw, bh, "🏠 В МЕНЮ", "#888");
}

function draw() {
  if (state === "MENU") drawMenu();
  else if (state === "ACHIEVEMENTS") drawAchievements();
  else if (state === "SHOP") drawShop();
  else if (state === "SETTINGS") drawSettings();
  else if (state === "PLAY") drawGame();
  else if (state === "PAUSE") drawPause();
  else if (state === "WIN") drawWin();
}

loadProgress(); checkDailyBonus();
function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
