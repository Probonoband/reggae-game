<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Beat game — Probono Christmas</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: #050510;
    display: flex; justify-content: center; align-items: center;
    min-height: 100vh;
    font-family: 'Segoe UI', sans-serif;
    overflow: hidden;
  }
  canvas {
    max-width: 100vw; max-height: 100vh;
    border-radius: 16px;
    box-shadow: 0 0 80px rgba(230, 57, 70, 0.35), 0 0 40px rgba(255, 214, 10, 0.2);
    cursor: pointer; touch-action: none; display: block;
  }
</style>
</head>
<body>
<canvas id="game"></canvas>
<script>
// ======================================================
//   CONSTANTS
// ======================================================
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const W = 900, H = 550;
canvas.width = W; canvas.height = H;

const BPM = 90;
const BEAT_SEC = 60 / BPM;
const BEAT_MS = BEAT_SEC * 1000;

const TOTAL_BARS = 24;                  // 3 цикла Dm(4) Am(4)
const TOTAL_NOTES = TOTAL_BARS * 2;     // 48 нот
const HITS_FOR_FULL_TREE = 24;          // 24 успешных полива = полная ёлка

const LEAD_IN = 4 * BEAT_MS;
const TRAVEL_TIME_MS = 1600;
const HIT_TOLERANCE = 150;
const PERFECT_TOL = 45;
const GOOD_TOL = 95;

const SPAWN_Y = 175;
const HIT_ZONE_Y = 445;
const GROUND_Y = 480;

// Layout
const TREE_X = 120;
const SNOWMAN_X = 270;
const RASTAMAN_X = 470;
const CAN_SPOUT_X = 360;   // куда смотрит носик лейки
const CAN_SPOUT_Y = 380;

const LANES = 2;
const LANE_WIDTH = 72;
const LANE_START_X = 600;
const LANE_COLORS = ['#22aa44', '#ffcc00'];
const LANE_GLOWS  = ['#44ff77', '#ffee55'];
const LANE_LABELS = ['D', 'F'];
const KEY_TO_LANE = {
  'KeyD': 0, 'ArrowLeft': 0, 'Digit1': 0,
  'KeyF': 1, 'ArrowRight': 1, 'Digit2': 1,
};

// Гармония — только звук, названия нигде не показываются
const CHORDS = [
  { color: '#22aa44', glow: '#44ff77', lane: 0,
    skankFreqs: [146.83, 174.61, 220.00], bassFreq: 73.42 },    // Dm
  { color: '#ffcc00', glow: '#ffee55', lane: 1,
    skankFreqs: [220.00, 261.63, 329.63], bassFreq: 110.00 },   // Am
];

// Тайминги дымовой тучи
const CLOUD_TRAVEL = 700;
const CLOUD_ONTREE = 1500;
const CLOUD_FADE   = 700;
const PUFF_FIRST   = 16 * BEAT_MS;
const PUFF_INTERVAL = 16 * BEAT_MS;

// ======================================================
//   STATE
// ======================================================
const game = {
  state: 'start',
  startTime: 0,
  notes: [],
  hits: 0, misses: 0,
  wateringHits: 0,
  perfect: 0, good: 0, ok: 0,
  combo: 0, maxCombo: 0,
  score: 0, processed: 0,
  pourTilt: 0,
  treeLightTransition: 0,   // 0 → 1 при достижении полной ёлки
  lit: false,
  snowmanPuff: 0,           // анимация надувания щёк снеговика при пуфе
};

const keyPressed = [false, false];
const laneFlash  = [0, 0];

const cloud = {
  active: false,
  startTime: 0,
  fromX: 0, fromY: 0,
  toX: 0, toY: 0,
  state: 'idle',
};
let nextPuffTime = PUFF_FIRST;

// ======================================================
//   AUDIO
// ======================================================
let audioCtx = null, masterGain = null, audioReady = false;
let audioStartAudioTime = 0;
let nextBeatToSchedule = 0;

function initAudio() {
  if (!audioCtx) {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    masterGain = audioCtx.createGain();
    masterGain.gain.value = 0.5;
    masterGain.connect(audioCtx.destination);
    audioReady = true;
  }
  if (audioCtx.state === 'suspended') audioCtx.resume();
}

function playKick(t) {
  const o = audioCtx.createOscillator(), g = audioCtx.createGain();
  o.frequency.setValueAtTime(120, t);
  o.frequency.exponentialRampToValueAtTime(40, t + 0.12);
  g.gain.setValueAtTime(0.85, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.35);
  o.connect(g).connect(masterGain);
  o.start(t); o.stop(t + 0.35);
}

function playSnare(t) {
  const buf = audioCtx.createBuffer(1, audioCtx.sampleRate * 0.2, audioCtx.sampleRate);
  const d = buf.getChannelData(0);
  for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
  const s = audioCtx.createBufferSource(); s.buffer = buf;
  const g = audioCtx.createGain();
  g.gain.setValueAtTime(0.28, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.16);
  const f = audioCtx.createBiquadFilter();
  f.type = 'bandpass'; f.frequency.value = 1600; f.Q.value = 0.8;
  s.connect(f).connect(g).connect(masterGain);
  s.start(t);
}

function playHiHat(t) {
  const buf = audioCtx.createBuffer(1, audioCtx.sampleRate * 0.04, audioCtx.sampleRate);
  const d = buf.getChannelData(0);
  for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
  const s = audioCtx.createBufferSource(); s.buffer = buf;
  const g = audioCtx.createGain();
  g.gain.setValueAtTime(0.05, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.03);
  const f = audioCtx.createBiquadFilter();
  f.type = 'highpass'; f.frequency.value = 8000;
  s.connect(f).connect(g).connect(masterGain);
  s.start(t);
}

function playBassNote(t, freq, dur) {
  const o = audioCtx.createOscillator(), g = audioCtx.createGain();
  o.type = 'square'; o.frequency.value = freq;
  g.gain.setValueAtTime(0.0001, t);
  g.gain.exponentialRampToValueAtTime(0.13, t + 0.02);
  g.gain.exponentialRampToValueAtTime(0.001, t + dur);
  const f = audioCtx.createBiquadFilter();
  f.type = 'lowpass'; f.frequency.value = 400;
  o.connect(f).connect(g).connect(masterGain);
  o.start(t); o.stop(t + dur + 0.05);
}

function playSkankChord(t, freqs) {
  for (const freq of freqs) {
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.type = 'sawtooth'; o.frequency.value = freq;
    g.gain.setValueAtTime(0.0001, t);
    g.gain.exponentialRampToValueAtTime(0.045, t + 0.01);
    g.gain.exponentialRampToValueAtTime(0.0001, t + 0.13);
    const f = audioCtx.createBiquadFilter();
    f.type = 'lowpass'; f.frequency.value = 2200;
    o.connect(f).connect(g).connect(masterGain);
    o.start(t); o.stop(t + 0.15);
  }
}

function playHitChord(chordIndex) {
  if (!audioCtx) return;
  const chord = CHORDS[chordIndex];
  const t = audioCtx.currentTime;
  for (const freq of chord.skankFreqs) {
    const o = audioCtx.createOscillator(), g = audioCtx.createGain();
    o.type = 'triangle'; o.frequency.value = freq;
    g.gain.setValueAtTime(0.0001, t);
    g.gain.exponentialRampToValueAtTime(0.10, t + 0.008);
    g.gain.exponentialRampToValueAtTime(0.0001, t + 0.28);
    o.connect(g).connect(masterGain);
    o.start(t); o.stop(t + 0.30);
  }
}

function playMissSound() {
  if (!audioCtx) return;
  const t = audioCtx.currentTime;
  const o = audioCtx.createOscillator(), g = audioCtx.createGain();
  o.type = 'square';
  o.frequency.setValueAtTime(150, t);
  o.frequency.exponentialRampToValueAtTime(60, t + 0.15);
  g.gain.setValueAtTime(0.08, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.2);
  o.connect(g).connect(masterGain);
  o.start(t); o.stop(t + 0.2);
}

function playSmokeSound() {
  if (!audioCtx) return;
  const t = audioCtx.currentTime;
  const buf = audioCtx.createBuffer(1, audioCtx.sampleRate * 0.5, audioCtx.sampleRate);
  const d = buf.getChannelData(0);
  for (let i = 0; i < d.length; i++) d[i] = (Math.random() * 2 - 1) * (1 - i / d.length);
  const s = audioCtx.createBufferSource(); s.buffer = buf;
  const g = audioCtx.createGain();
  g.gain.setValueAtTime(0.12, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.5);
  const f = audioCtx.createBiquadFilter();
  f.type = 'lowpass'; f.frequency.value = 800;
  s.connect(f).connect(g).connect(masterGain);
  s.start(t);
}

function scheduleBeat(time, beatIndex) {
  if (beatIndex < 4) {
    playHiHat(time);
    playHiHat(time + BEAT_SEC / 2);
    return;
  }
  const cycleBeat = beatIndex - 4;
  const blockIdx = Math.floor(cycleBeat / 16) % 2;
  const chord = CHORDS[blockIdx];
  const beatInBar = cycleBeat % 4;

  playHiHat(time);
  playHiHat(time + BEAT_SEC / 2);

  if (beatInBar === 2) { playKick(time); playSnare(time); }
  if (beatInBar === 1 || beatInBar === 3) playSkankChord(time, chord.skankFreqs);
  if (beatInBar === 0) playBassNote(time, chord.bassFreq, BEAT_SEC * 3.5);
}

function scheduler() {
  if (!audioReady || game.state !== 'playing') return;
  const ahead = 1.5;
  const audioNow = audioCtx.currentTime;
  while (nextBeatToSchedule < 120) {
    const beatAudioSec = audioStartAudioTime + nextBeatToSchedule * BEAT_SEC;
    if (beatAudioSec - audioNow > ahead) break;
    scheduleBeat(Math.max(beatAudioSec, audioNow), nextBeatToSchedule);
    nextBeatToSchedule++;
  }
}

// ======================================================
//   PARTICLES / FLOATERS / SMOKE / SNOW / WATER
// ======================================================
let particles = [];
let floaters = [];
let waterDrops = [];
const smokeParticles = [];
const snowmanAmbient = [];   // мелкие клубы дыма от сигареты

function burst(x, y, color, n = 12) {
  for (let i = 0; i < n; i++) {
    particles.push({
      x, y,
      vx: (Math.random() - 0.5) * 300,
      vy: -Math.random() * 240 - 40,
      life: 0.6 + Math.random() * 0.35,
      maxLife: 0.95, color,
      size: 2 + Math.random() * 3.5,
    });
  }
}

function floatText(x, y, text, color) {
  floaters.push({ x, y, text, color, life: 0.95, maxLife: 0.95, vy: -65 });
}

function emitProBonoSmoke() {
  if (smokeParticles.length >= 34) return;
  smokeParticles.push({
    x: 450 + (Math.random() - 0.5) * 160,
    y: 68 + (Math.random() - 0.5) * 20,
    vx: (Math.random() - 0.5) * 14,
    vy: -18 - Math.random() * 24,
    size: 20 + Math.random() * 16,
    alpha: 0.22 + Math.random() * 0.18,
    life: 0, maxLife: 2.4 + Math.random() * 1.4,
  });
}

function emitSnowmanAmbient() {
  if (snowmanAmbient.length >= 18) return;
  snowmanAmbient.push({
    x: SNOWMAN_X + 18 + (Math.random() - 0.5) * 6,
    y: 405 + (Math.random() - 0.5) * 6,
    vx: (Math.random() - 0.3) * 8,
    vy: -15 - Math.random() * 18,
    size: 6 + Math.random() * 6,
    alpha: 0.32 + Math.random() * 0.18,
    life: 0, maxLife: 1.5 + Math.random() * 0.8,
  });
}

function spawnWaterDrops(targetX, targetY, blocked) {
  const count = 5;
  const color = blocked ? 'rgba(140, 140, 155, 0.85)' : 'rgba(100, 200, 255, 0.9)';
  for (let i = 0; i < count; i++) {
    const dx = targetX - CAN_SPOUT_X;
    const dy = targetY - CAN_SPOUT_Y;
    const distance = Math.sqrt(dx * dx + dy * dy);
    const duration = 320 + distance * 0.5;
    waterDrops.push({
      startX: CAN_SPOUT_X + (Math.random() - 0.5) * 10,
      startY: CAN_SPOUT_Y + (Math.random() - 0.5) * 6,
      endX: targetX + (Math.random() - 0.5) * 26,
      endY: targetY + (Math.random() - 0.5) * 20,
      startTime: performance.now() + i * 40,
      duration,
      size: 4 + Math.random() * 3,
      arcHeight: 90 + Math.random() * 40,
      color,
    });
  }
}

const snow = [];
for (let i = 0; i < 90; i++) {
  snow.push({
    x: Math.random() * W, y: Math.random() * H,
    vy: 15 + Math.random() * 45, vx: -8 + Math.random() * 16,
    size: 1 + Math.random() * 2.5, alpha: 0.4 + Math.random() * 0.5,
  });
}

// ======================================================
//   TREE HELPERS
// ======================================================
function treeHeightPct() {
  return Math.min(1, game.wateringHits / HITS_FOR_FULL_TREE);
}

function treeTopY() {
  const pct = treeHeightPct();
  const maxH = 290;
  const height = 20 + pct * maxH;   // минимум 20px чтобы был росток
  return GROUND_Y - height;
}

function treeFoliageCenterY() {
  const top = treeTopY();
  return (top + GROUND_Y) / 2 - 20;
}

function isTreeSmoked() {
  return cloud.active && cloud.state === 'onTree';
}

// ======================================================
//   GAME LOGIC
// ======================================================
function startGame() {
  initAudio();
  game.state = 'playing';
  game.startTime = performance.now();
  audioStartAudioTime = audioCtx.currentTime;
  nextBeatToSchedule = 0;

  game.notes = [];
  game.hits = 0; game.misses = 0;
  game.wateringHits = 0;
  game.perfect = 0; game.good = 0; game.ok = 0;
  game.combo = 0; game.maxCombo = 0;
  game.score = 0; game.processed = 0;
  game.pourTilt = 0;
  game.treeLightTransition = 0;
  game.lit = false;
  game.snowmanPuff = 0;

  for (let i = 0; i < TOTAL_NOTES; i++) {
    const beatIndex = i * 2;
    const bar = Math.floor(i / 2);
    const blockIdx = Math.floor(bar / 4);
    const chordIdx = blockIdx % 2;
    const chord = CHORDS[chordIdx];
    game.notes.push({
      chord: chordIdx,
      lane: chord.lane,
      targetTime: LEAD_IN + beatIndex * BEAT_MS,
      hit: false, missed: false,
    });
  }

  particles = []; floaters = []; waterDrops = []; snowmanAmbient.length = 0;
  for (let i = 0; i < 2; i++) laneFlash[i] = 0;

  cloud.active = false; cloud.state = 'idle';
  nextPuffTime = PUFF_FIRST;
}

function handleHit(lane) {
  keyPressed[lane] = true;
  laneFlash[lane] = 1;
  if (game.state !== 'playing') return;

  const now = performance.now() - game.startTime;
  let best = null, bestDelta = Infinity;
  for (const n of game.notes) {
    if (n.hit || n.missed) continue;
    if (n.lane !== lane) continue;
    const d = Math.abs(n.targetTime - now);
    if (d < bestDelta && d < HIT_TOLERANCE) { bestDelta = d; best = n; }
  }
  if (!best) return;

  best.hit = true;
  game.processed++;
  game.combo++;
  game.maxCombo = Math.max(game.maxCombo, game.combo);

  const cx = LANE_START_X + best.lane * LANE_WIDTH + LANE_WIDTH / 2;
  const cy = HIT_ZONE_Y;
  const chord = CHORDS[best.chord];

  let pts = 50, label = 'OK', col = '#ffffff';
  if (bestDelta < PERFECT_TOL) { pts = 100; label = 'PERFECT!'; col = '#ffd60a'; game.perfect++; }
  else if (bestDelta < GOOD_TOL) { pts = 75; label = 'GOOD!'; col = '#06d6a0'; game.good++; }
  else game.ok++;

  game.hits++;
  const mult = 1 + Math.floor(game.combo / 8) * 0.5;
  game.score += Math.round(pts * Math.min(mult, 3.5));

  playHitChord(best.chord);
  burst(cx, cy, chord.glow, 14);
  floatText(cx, cy - 30, label, col);
  if (game.combo > 0 && game.combo % 4 === 0) {
    floatText(cx, cy - 62, `x${game.combo} COMBO`, '#ffd60a');
  }

  // === ПОЛИВ ===
  const blocked = isTreeSmoked();
  const targetX = TREE_X;
  const targetY = treeTopY() + 10;

  spawnWaterDrops(targetX, targetY, blocked);
  game.pourTilt = 0.28;

  if (!blocked) {
    const beforeLit = game.lit;
    game.wateringHits++;
    if (game.wateringHits >= HITS_FOR_FULL_TREE && !beforeLit) {
      game.lit = true;
      // Торжественная вспышка
      burst(TREE_X, treeFoliageCenterY(), '#ffd60a', 30);
      burst(TREE_X, treeFoliageCenterY(), '#e63946', 20);
      burst(TREE_X, treeFoliageCenterY(), '#06d6a0', 20);
      burst(TREE_X, treeFoliageCenterY(), '#4361ee', 20);
      floatText(TREE_X, treeTopY() - 30, '🎄 ЁЛКА ЗАЖГЛАСЬ! 🎄', '#ffd60a');
    } else {
      burst(targetX, targetY, '#66ccff', 6);
    }
  } else {
    // Вода уходит в дым
    floatText(targetX, targetY - 30, '💨 дым!', '#888');
  }
}

function handleTapInLane(lane) {
  const now = performance.now() - game.startTime;
  let best = null, bestDelta = Infinity;
  for (const n of game.notes) {
    if (n.hit || n.missed || n.lane !== lane) continue;
    const d = Math.abs(n.targetTime - now);
    if (d < bestDelta && d < HIT_TOLERANCE) { bestDelta = d; best = n; }
  }
  if (!best) return;
  handleHit(best.lane);
}

function releaseKey(lane) {
  keyPressed[lane] = false;
}

// ---------- SMOKE CLOUD ----------
function checkPuff(gameTime) {
  if (cloud.active) return;
  if (gameTime < nextPuffTime) return;
  if (nextPuffTime > LEAD_IN + TOTAL_NOTES * 2 * BEAT_MS) return;

  cloud.active = true;
  cloud.startTime = performance.now();
  cloud.state = 'travel';
  cloud.fromX = SNOWMAN_X + 18;
  cloud.fromY = 400;
  cloud.toX = TREE_X;
  cloud.toY = Math.max(180, treeTopY() + 80);
  game.snowmanPuff = 1;
  playSmokeSound();
  nextPuffTime += PUFF_INTERVAL;
}

function updateCloud() {
  if (!cloud.active) return;
  const elapsed = performance.now() - cloud.startTime;
  if (elapsed < CLOUD_TRAVEL) {
    cloud.state = 'travel';
  } else if (elapsed < CLOUD_TRAVEL + CLOUD_ONTREE) {
    cloud.state = 'onTree';
  } else if (elapsed < CLOUD_TRAVEL + CLOUD_ONTREE + CLOUD_FADE) {
    cloud.state = 'fade';
  } else {
    cloud.active = false;
    cloud.state = 'idle';
  }
}

// ======================================================
//   UPDATE
// ======================================================
function update(dt) {
  for (let i = 0; i < 2; i++) laneFlash[i] = Math.max(0, laneFlash[i] - dt * 5);
  game.pourTilt = Math.max(0, game.pourTilt - dt * 1.8);
  game.snowmanPuff = Math.max(0, game.snowmanPuff - dt * 2);
  if (game.lit) game.treeLightTransition = Math.min(1, game.treeLightTransition + dt * 2);

  for (const s of snow) {
    s.y += s.vy * dt; s.x += s.vx * dt;
    if (s.y > H) { s.y = -5; s.x = Math.random() * W; }
    if (s.x < -5) s.x = W + 5; if (s.x > W + 5) s.x = -5;
  }

  emitProBonoSmoke();
  for (let i = smokeParticles.length - 1; i >= 0; i--) {
    const p = smokeParticles[i];
    p.x += p.vx * dt; p.y += p.vy * dt; p.life += dt;
    if (p.life >= p.maxLife) smokeParticles.splice(i, 1);
  }

  // Дым от сигареты снеговика
  emitSnowmanAmbient();
  for (let i = snowmanAmbient.length - 1; i >= 0; i--) {
    const p = snowmanAmbient[i];
    p.x += p.vx * dt; p.y += p.vy * dt; p.life += dt;
    if (p.life >= p.maxLife) snowmanAmbient.splice(i, 1);
  }

  // Капли воды
  const nowP = performance.now();
  for (let i = waterDrops.length - 1; i >= 0; i--) {
    const d = waterDrops[i];
    if (nowP - d.startTime >= d.duration + 50) waterDrops.splice(i, 1);
  }

  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i];
    p.x += p.vx * dt; p.y += p.vy * dt; p.vy += 600 * dt; p.life -= dt;
    if (p.life <= 0) particles.splice(i, 1);
  }

  for (let i = floaters.length - 1; i >= 0; i--) {
    const f = floaters[i];
    f.y += f.vy * dt; f.life -= dt;
    if (f.life <= 0) floaters.splice(i, 1);
  }

  if (game.state !== 'playing') {
    updateCloud();
    return;
  }

  scheduler();
  checkPuff(performance.now() - game.startTime);
  updateCloud();

  const now = performance.now() - game.startTime;
  for (const n of game.notes) {
    if (n.hit || n.missed) continue;
    if (now - n.targetTime > HIT_TOLERANCE) {
      n.missed = true; game.misses++; game.processed++; game.combo = 0;
      playMissSound();
      const cx = LANE_START_X + n.lane * LANE_WIDTH + LANE_WIDTH / 2;
      floatText(cx, HIT_ZONE_Y, 'MISS', '#e63946');
    }
  }

  if (game.processed >= TOTAL_NOTES) {
    game.state = 'end';
  }
}

// ======================================================
//   RENDER
// ======================================================
function render() {
  // Небо
  const sky = ctx.createLinearGradient(0, 0, 0, H);
  sky.addColorStop(0, '#0a0a25');
  sky.addColorStop(0.5, '#1a1a4a');
  sky.addColorStop(1, '#2d1a4d');
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, W, H);

  const beatPhase = game.state === 'playing'
    ? (performance.now() - game.startTime) / BEAT_MS : 0;
  const pulse = 0.5 + 0.5 * Math.sin(beatPhase * Math.PI * 2);
  ctx.fillStyle = `rgba(255, 214, 10, ${0.05 * pulse})`;
  ctx.fillRect(0, 0, W, H);

  // Звёзды
  for (let i = 0; i < 80; i++) {
    const sx = (i * 137.5) % W, sy = (i * 73.3) % 340;
    const tw = 0.5 + Math.sin(performance.now() / 500 + i) * 0.5;
    ctx.globalAlpha = tw * 0.9;
    ctx.fillStyle = '#ffffff';
    const sz = (i % 3) * 0.4 + 0.6;
    ctx.fillRect(sx, sy, sz, sz);
  }
  ctx.globalAlpha = 1;

  // Снег
  for (const s of snow) {
    ctx.globalAlpha = s.alpha;
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2); ctx.fill();
  }
  ctx.globalAlpha = 1;

  // Земля
  const ground = ctx.createLinearGradient(0, GROUND_Y, 0, H);
  ground.addColorStop(0, '#d8e8ff');
  ground.addColorStop(1, '#8a9ac0');
  ctx.fillStyle = ground;
  ctx.beginPath();
  ctx.moveTo(0, GROUND_Y + 8);
  for (let x = 0; x <= W; x += 30) ctx.lineTo(x, GROUND_Y + Math.sin(x * 0.02) * 6);
  ctx.lineTo(W, H); ctx.lineTo(0, H); ctx.closePath();
  ctx.fill();

  // Задний план: ёлка (растёт)
  drawTree();

  // Снеговик с сигаретой
  drawSnowman();

  // Раста-Дед Мороз с лейкой
  drawRastaman();

  // Большая дымовая туча
  drawSmokeCloud();

  // Капли воды
  drawWaterDrops();

  // ProBono в дыму (вверху)
  drawProBono();

  // Дорожки
  drawLanes();

  // Ноты
  if (game.state === 'playing') drawNotes();

  // Зона удара
  drawHitZone();

  // Частицы
  for (const p of particles) {
    ctx.globalAlpha = Math.max(0, p.life / p.maxLife);
    ctx.fillStyle = p.color;
    ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2); ctx.fill();
  }
  ctx.globalAlpha = 1;

  // Летящие тексты
  for (const f of floaters) {
    ctx.globalAlpha = Math.max(0, f.life / f.maxLife);
    ctx.fillStyle = f.color;
    ctx.font = 'bold 22px sans-serif';
    ctx.textAlign = 'center';
    ctx.shadowColor = f.color; ctx.shadowBlur = 12;
    ctx.fillText(f.text, f.x, f.y);
    ctx.shadowBlur = 0;
  }
  ctx.globalAlpha = 1; ctx.textAlign = 'left';

  // Клавиши
  drawKeys();

  // Прогресс
  drawProgress();

  // HUD
  drawHUD();

  // Экраны
  if (game.state === 'start') drawStartScreen();
  else if (game.state === 'end') drawEndScreen();
}

// ---------- PROBONO ----------
function drawProBono() {
  for (const p of smokeParticles) {
    const t = p.life / p.maxLife;
    const alpha = p.alpha * Math.sin(t * Math.PI);
    if (alpha <= 0.01) continue;
    ctx.globalAlpha = alpha;
    const grd = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, p.size);
    grd.addColorStop(0, 'rgba(220, 220, 245, 0.9)');
    grd.addColorStop(1, 'rgba(220, 220, 245, 0)');
    ctx.fillStyle = grd;
    ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2); ctx.fill();
  }
  ctx.globalAlpha = 1;

  ctx.save();
  ctx.font = 'bold 42px "Segoe UI", sans-serif';
  ctx.textAlign = 'center';
  ctx.fillStyle = '#ffffff';
  ctx.shadowColor = '#ffd60a'; ctx.shadowBlur = 22;
  ctx.fillText('ProBono', 450, 74);
  ctx.shadowBlur = 12; ctx.shadowColor = '#ffffff';
  ctx.fillStyle = 'rgba(255,255,255,0.35)';
  ctx.fillText('ProBono', 450, 74);
  ctx.restore();
}

// ---------- TREE ----------
function drawTree() {
  const pct = treeHeightPct();
  const topY = treeTopY();
  const X = TREE_X;

  // Земляной холмик
  ctx.fillStyle = '#5a3a1a';
  ctx.beginPath();
  ctx.ellipse(X, GROUND_Y + 2, 55, 9, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#7a5a2a';
  ctx.beginPath();
  ctx.ellipse(X, GROUND_Y, 45, 6, 0, 0, Math.PI * 2);
  ctx.fill();

  // Семя (0 hits)
  if (game.wateringHits === 0) {
    ctx.fillStyle = '#8b6a3a';
    ctx.beginPath();
    ctx.ellipse(X, GROUND_Y - 6, 5, 7, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = 'rgba(255,255,255,0.3)';
    ctx.beginPath();
    ctx.ellipse(X - 2, GROUND_Y - 8, 2, 2.5, 0, 0, Math.PI * 2);
    ctx.fill();
    return;
  }

  // Ствол
  const trunkH = 15 + pct * 55;
  const trunkW = 6 + pct * 12;
  ctx.fillStyle = '#5a3a1a';
  ctx.fillRect(X - trunkW / 2, GROUND_Y - trunkH, trunkW, trunkH);
  ctx.fillStyle = '#3a2a1a';
  ctx.fillRect(X - trunkW / 2, GROUND_Y - trunkH, trunkW, 3);

  // Ярусы ёлки
  const foliageBottom = GROUND_Y - trunkH + 5;
  const foliageTop = topY;
  const foliageH = foliageBottom - foliageTop;
  const tiers = 3;

  for (let i = 0; i < tiers; i++) {
    const tierTop = foliageTop + (foliageH * i / tiers) - foliageH * 0.15;
    const tierBot = foliageTop + (foliageH * (i + 1) / tiers);
    const halfW = (18 + i * 22) * (0.3 + pct * 0.7);

    ctx.fillStyle = i % 2 === 0 ? '#1a6b3a' : '#2a8b4a';
    ctx.beginPath();
    ctx.moveTo(X, tierTop);
    ctx.lineTo(X - halfW, tierBot);
    ctx.lineTo(X + halfW, tierBot);
    ctx.closePath();
    ctx.fill();

    // Тень на правой стороне
    ctx.fillStyle = 'rgba(0,0,0,0.15)';
    ctx.beginPath();
    ctx.moveTo(X, tierTop);
    ctx.lineTo(X + halfW, tierBot);
    ctx.lineTo(X, tierBot);
    ctx.closePath();
    ctx.fill();
  }

  // Маленькие листики-ростки на верхушке (пока маленькая)
  if (pct < 0.4) {
    ctx.fillStyle = '#3a9b5a';
    for (let i = 0; i < 2; i++) {
      const a = i === 0 ? -0.5 : 0.5;
      ctx.save();
      ctx.translate(X, foliageTop);
      ctx.rotate(a);
      ctx.beginPath();
      ctx.ellipse(10, 0, 10, 4, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
    }
  }

  // Звезда (появляется когда ёлка уже растёт)
  if (pct > 0.15) {
    const starSize = 6 + pct * 14;
    const starPulse = 0.75 + 0.25 * Math.sin(performance.now() / 250);
    ctx.save();
    ctx.translate(X, foliageTop - 6);
    ctx.rotate(performance.now() / 2000);
    ctx.fillStyle = `rgba(255, 214, 10, ${starPulse})`;
    ctx.shadowColor = '#ffd60a';
    ctx.shadowBlur = (10 + pct * 25) * starPulse;
    ctx.beginPath();
    for (let i = 0; i < 5; i++) {
      const a1 = i * Math.PI * 2 / 5 - Math.PI / 2;
      const x1 = Math.cos(a1) * starSize;
      const y1 = Math.sin(a1) * starSize;
      if (i === 0) ctx.moveTo(x1, y1); else ctx.lineTo(x1, y1);
      const a2 = a1 + Math.PI / 5;
      ctx.lineTo(Math.cos(a2) * starSize * 0.45, Math.sin(a2) * starSize * 0.45);
    }
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  // Огни и украшения (когда ёлка полностью выросла)
  if (game.lit) {
    const trans = game.treeLightTransition;
    const beatPhase = game.state === 'playing'
      ? (performance.now() - game.startTime) / BEAT_MS : 0;
    const beatPulse = 0.8 + 0.2 * Math.sin(beatPhase * Math.PI * 2);

    // Украшения
    const ornCount = 15;
    const ornColors = ['#e63946', '#ffd60a', '#06d6a0', '#4361ee', '#ff8800'];
    for (let i = 0; i < ornCount; i++) {
      const yFrac = 0.15 + (i % 5) / 5 * 0.75;
      const y = foliageTop + foliageH * yFrac;
      const rowWidth = (18 + Math.floor(yFrac * 3) * 22) * (0.3 + pct * 0.7) * 0.85;
      const xOff = ((i / ornCount) * 2 - 1) * rowWidth * 0.9;
      const x = X + xOff;

      const ornPulse = 0.85 + 0.15 * Math.sin(performance.now() / 300 + i) * beatPulse;
      ctx.shadowColor = ornColors[i % ornColors.length];
      ctx.shadowBlur = 15 * ornPulse * trans;
      ctx.fillStyle = ornColors[i % ornColors.length];
      ctx.beginPath();
      ctx.arc(x, y, 6 + trans * 2, 0, Math.PI * 2);
      ctx.fill();
      ctx.shadowBlur = 0;

      // Блик
      ctx.fillStyle = 'rgba(255,255,255,0.5)';
      ctx.beginPath();
      ctx.arc(x - 2, y - 2, 2, 0, Math.PI * 2);
      ctx.fill();
    }

    // Гало
    ctx.save();
    ctx.globalAlpha = 0.5 * trans;
    const glow = ctx.createRadialGradient(X, foliageTop + foliageH / 2, 40, X, foliageTop + foliageH / 2, 220);
    glow.addColorStop(0, 'rgba(255,214,10,0.5)');
    glow.addColorStop(1, 'rgba(255,214,10,0)');
    ctx.fillStyle = glow;
    ctx.fillRect(-100, foliageTop - 60, X * 2 + 200, foliageH + 140);
    ctx.restore();

    // Дополнительные лучистые блики
    if (trans > 0.5) {
      ctx.save();
      ctx.globalAlpha = 0.35 * (trans - 0.5) * 2;
      for (let i = 0; i < 12; i++) {
        const a = (i / 12) * Math.PI * 2 + performance.now() / 4000;
        const r1 = 100;
        const r2 = 160 + Math.sin(performance.now() / 500 + i) * 20;
        ctx.strokeStyle = '#ffd60a';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(X + Math.cos(a) * r1, foliageTop + foliageH / 2 + Math.sin(a) * r1 * 0.7);
        ctx.lineTo(X + Math.cos(a) * r2, foliageTop + foliageH / 2 + Math.sin(a) * r2 * 0.7);
        ctx.stroke();
      }
      ctx.restore();
    }
  }
}

// ---------- SNOWMAN with CIGARETTE ----------
function drawSnowman() {
  const beatPhase = game.state === 'playing'
    ? (performance.now() - game.startTime) / BEAT_MS * Math.PI * 2
    : performance.now() / 500;
  const bounce = Math.abs(Math.sin(beatPhase)) * 5;
  // "Надувание" снеговика при пуфе
  const puffScale = 1 + game.snowmanPuff * 0.08;
  const puffRot = game.snowmanPuff * 0.1;

  const x = SNOWMAN_X;
  const y = GROUND_Y - bounce;

  // Фоновый дым от сигареты
  for (const p of snowmanAmbient) {
    const t = p.life / p.maxLife;
    const a = p.alpha * Math.sin(t * Math.PI);
    if (a <= 0.01) continue;
    ctx.globalAlpha = a;
    const grd = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, p.size);
    grd.addColorStop(0, 'rgba(200, 200, 210, 0.85)');
    grd.addColorStop(1, 'rgba(200, 200, 210, 0)');
    ctx.fillStyle = grd;
    ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2); ctx.fill();
  }
  ctx.globalAlpha = 1;

  ctx.save();
  ctx.translate(x, y);
  ctx.rotate(puffRot);
  ctx.scale(puffScale, puffScale);

  // Тень
  ctx.fillStyle = 'rgba(0,0,0,0.15)';
  ctx.beginPath();
  ctx.ellipse(0, bounce + 5, 35, 8, 0, 0, Math.PI * 2);
  ctx.fill();

  // 3 шара
  ctx.fillStyle = '#f0f5ff';
  ctx.strokeStyle = '#aab8cc'; ctx.lineWidth = 1.5;
  ctx.beginPath(); ctx.arc(0, -25, 30, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  ctx.beginPath(); ctx.arc(0, -65, 22, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
  ctx.beginPath(); ctx.arc(0, -95, 16, 0, Math.PI * 2); ctx.fill(); ctx.stroke();

  // Глаза
  ctx.fillStyle = '#111';
  ctx.beginPath();
  ctx.arc(-5, -99, 2.5, 0, Math.PI * 2);
  ctx.arc(5, -99, 2.5, 0, Math.PI * 2);
  ctx.fill();

  // Морковь
  ctx.fillStyle = '#ff8800';
  ctx.beginPath();
  ctx.moveTo(0, -96); ctx.lineTo(0, -91); ctx.lineTo(13, -93);
  ctx.closePath(); ctx.fill();

  // Рот
  ctx.strokeStyle = '#111'; ctx.lineWidth = 1.5;
  ctx.beginPath(); ctx.arc(0, -88, 5, 0.2, Math.PI - 0.2); ctx.stroke();

  // СИГАРЕТА ВО РТУ
  ctx.save();
  ctx.translate(11, -90);
  ctx.rotate(0.25);
  // Белая палочка
  ctx.fillStyle = '#f5f5f5';
  ctx.fillRect(0, -2, 22, 4);
  ctx.strokeStyle = '#ccc'; ctx.lineWidth = 0.8;
  ctx.strokeRect(0, -2, 22, 4);
  // Оранжевый фильтр
  ctx.fillStyle = '#dd8833';
  ctx.fillRect(0, -2, 6, 4);
  // Тлеющий кончик
  const emberPulse = 0.7 + 0.3 * Math.sin(performance.now() / 150);
  ctx.shadowColor = '#ff6600';
  ctx.shadowBlur = 12 * emberPulse;
  ctx.fillStyle = '#ff4400';
  ctx.beginPath();
  ctx.arc(23, 0, 2.5, 0, Math.PI * 2);
  ctx.fill();
  ctx.shadowBlur = 0;
  ctx.fillStyle = '#ffff00';
  ctx.beginPath();
  ctx.arc(23, 0, 1.2, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // Пуговицы
  ctx.fillStyle = '#111';
  for (let i = 0; i < 3; i++) {
    ctx.beginPath(); ctx.arc(0, -30 - i * 10, 2.2, 0, Math.PI * 2); ctx.fill();
  }

  // Цилиндр
  ctx.fillStyle = '#111';
  ctx.fillRect(-14, -110, 28, 4);
  ctx.fillRect(-10, -125, 20, 15);

  // Шарф
  ctx.fillStyle = '#e63946';
  ctx.fillRect(-16, -82, 32, 6);
  ctx.fillRect(10, -80, 6, 15);

  // Руки-палки
  ctx.strokeStyle = '#5a3a1a'; ctx.lineWidth = 2.5;
  ctx.beginPath();
  ctx.moveTo(-22, -60); ctx.lineTo(-42, -70);
  ctx.moveTo(22, -60); ctx.lineTo(42, -70);
  ctx.stroke();

  ctx.restore();
}

// ---------- RASTAMAN with WATERING CAN ----------
function drawRastaman() {
  const beatPhase = game.state === 'playing'
    ? (performance.now() - game.startTime) / BEAT_MS * Math.PI * 2 : 0;
  const bob = Math.sin(beatPhase) * 6;
  const headBob = Math.sin(beatPhase + 1) * 3;
  const canTilt = Math.sin(beatPhase + Math.PI / 2) * 0.06 + game.pourTilt;

  const x = RASTAMAN_X, y = GROUND_Y + bob * 0.4;

  ctx.save();
  ctx.translate(x, y);

  // Тень
  ctx.fillStyle = 'rgba(0,0,0,0.25)';
  ctx.beginPath(); ctx.ellipse(0, 5, 55, 12, 0, 0, Math.PI * 2); ctx.fill();

  // ГОЛЫЕ НОГИ
  ctx.fillStyle = '#8b5a3c';
  ctx.fillRect(-24, -32, 20, 34);
  ctx.fillRect(4, -32, 20, 34);
  ctx.fillStyle = '#3a2a1a';
  ctx.fillRect(-26, -6, 22, 6);
  ctx.fillRect(2, -6, 22, 6);
  ctx.fillStyle = 'rgba(0,0,0,0.1)';
  ctx.beginPath(); ctx.arc(-14, -16, 5, 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.arc(14, -16, 5, 0, Math.PI * 2); ctx.fill();
  ctx.fillStyle = '#e63946';
  ctx.fillRect(-28, -42, 26, 14);
  ctx.fillRect(2, -42, 26, 14);

  // Тело
  ctx.fillStyle = '#2a9d8f';
  ctx.fillRect(-40, -125, 80, 86);
  ctx.fillStyle = '#e63946'; ctx.fillRect(-40, -125, 80, 13);
  ctx.fillStyle = '#ffd60a'; ctx.fillRect(-40, -112, 80, 11);
  ctx.fillStyle = '#06d6a0'; ctx.fillRect(-40, -101, 80, 6);
  ctx.fillStyle = '#3a2a1a'; ctx.fillRect(-40, -58, 80, 7);

  // Голова
  ctx.save();
  ctx.translate(0, -152);
  ctx.rotate(Math.sin(beatPhase) * 0.08 + headBob * 0.02);

  ctx.fillStyle = '#8b5a3c';
  ctx.fillRect(-9, 5, 18, 14);
  ctx.beginPath(); ctx.arc(0, -20, 30, 0, Math.PI * 2); ctx.fill();

  // Дреды
  ctx.fillStyle = '#2a1a0a';
  for (let i = 0; i < 9; i++) {
    const dx = -24 + i * 6;
    const len = 50 + Math.sin(i * 1.3 + beatPhase) * 6;
    ctx.beginPath();
    ctx.ellipse(dx, -44 - len / 2, 5, len / 2, 0, 0, Math.PI * 2);
    ctx.fill();
  }

  // Раста-шапка
  ctx.fillStyle = '#e63946';
  ctx.beginPath(); ctx.arc(0, -38, 33, Math.PI, 0); ctx.fill();
  ctx.fillStyle = '#ffd60a'; ctx.fillRect(-33, -38, 66, 9);
  ctx.fillStyle = '#06d6a0'; ctx.fillRect(-33, -29, 66, 7);
  ctx.fillStyle = '#4361ee'; ctx.fillRect(-33, -22, 66, 5);

  // Очки
  ctx.fillStyle = '#111';
  ctx.beginPath();
  ctx.arc(-11, -20, 10, 0, Math.PI * 2);
  ctx.arc(11, -20, 10, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillRect(-11, -22, 22, 3);

  // Борода
  ctx.fillStyle = '#f0f0f5';
  ctx.beginPath();
  ctx.moveTo(-24, -6);
  ctx.quadraticCurveTo(-27, 22, 0, 35);
  ctx.quadraticCurveTo(27, 22, 24, -6);
  ctx.quadraticCurveTo(16, 6, 0, 9);
  ctx.quadraticCurveTo(-16, 6, -24, -6);
  ctx.closePath(); ctx.fill();

  ctx.beginPath(); ctx.ellipse(-9, -2, 11, 5, -0.3, 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.ellipse(9, -2, 11, 5, 0.3, 0, Math.PI * 2); ctx.fill();

  ctx.restore();

  // РУКИ, ДЕРЖАЩИЕ ЛЕЙКУ
  ctx.fillStyle = '#2a9d8f';
  ctx.fillRect(-40, -118 + bob * 0.3, 45, 20);
  ctx.fillRect(-90, -100 + bob * 0.3, 55, 22);
  ctx.fillStyle = '#8b5a3c';
  ctx.beginPath(); ctx.arc(-80, -80 + bob * 0.3, 9, 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.arc(-70, -90 + bob * 0.3, 9, 0, Math.PI * 2); ctx.fill();

  // ЛЕЙКА
  ctx.save();
  ctx.translate(-80, -82 + bob * 0.3);
  ctx.rotate(canTilt);

  // Корпус
  ctx.fillStyle = '#5a8aaa';
  ctx.strokeStyle = '#3a5a7a'; ctx.lineWidth = 2;
  ctx.beginPath(); ctx.roundRect(-32, -22, 64, 44, 6); ctx.fill(); ctx.stroke();

  // Полосы
  ctx.strokeStyle = 'rgba(255,255,255,0.35)'; ctx.lineWidth = 1.5;
  ctx.beginPath();
  ctx.moveTo(-32, -10); ctx.lineTo(32, -10);
  ctx.moveTo(-32, 12); ctx.lineTo(32, 12);
  ctx.stroke();

  // Ручка
  ctx.strokeStyle = '#3a5a7a'; ctx.lineWidth = 5; ctx.lineCap = 'round';
  ctx.beginPath(); ctx.arc(15, -22, 20, Math.PI, Math.PI * 1.75); ctx.stroke();

  // Носик
  ctx.strokeStyle = '#5a8aaa'; ctx.lineWidth = 9;
  ctx.beginPath(); ctx.moveTo(-32, -8); ctx.lineTo(-52, -34); ctx.stroke();

  // Распылитель
  ctx.fillStyle = '#3a5a7a';
  ctx.save();
  ctx.translate(-55, -37);
  ctx.rotate(-0.7);
  ctx.beginPath(); ctx.ellipse(0, 0, 11, 7, 0, 0, Math.PI * 2); ctx.fill();
  ctx.fillStyle = '#1a2a3a';
  for (let i = -1; i <= 1; i++) {
    ctx.beginPath(); ctx.arc(i * 4, 0, 1.5, 0, Math.PI * 2); ctx.fill();
  }
  ctx.restore();

  ctx.restore();
  ctx.restore();
}

// ---------- SMOKE CLOUD ----------
function drawSmokeCloud() {
  if (!cloud.active) return;

  const elapsed = performance.now() - cloud.startTime;
  let x, y, radius, alpha;

  if (elapsed < CLOUD_TRAVEL) {
    const t = elapsed / CLOUD_TRAVEL;
    x = cloud.fromX + (cloud.toX - cloud.fromX) * t;
    y = cloud.fromY + (cloud.toY - cloud.fromY) * t - Math.sin(t * Math.PI) * 40;
    radius = 30 + t * 70;
    alpha = 0.55 + t * 0.25;
  } else if (elapsed < CLOUD_TRAVEL + CLOUD_ONTREE) {
    x = cloud.toX;
    y = cloud.toY;
    radius = 100;
    alpha = 0.8;
  } else if (elapsed < CLOUD_TRAVEL + CLOUD_ONTREE + CLOUD_FADE) {
    const t = (elapsed - CLOUD_TRAVEL - CLOUD_ONTREE) / CLOUD_FADE;
    x = cloud.toX;
    y = cloud.toY - t * 40;
    radius = 100 + t * 40;
    alpha = 0.8 * (1 - t);
  } else {
    return;
  }

  // Множество перекрывающихся кругов для органичной формы
  const puffs = 9;
  for (let i = 0; i < puffs; i++) {
    const angle = (i / puffs) * Math.PI * 2 + performance.now() / 2000;
    const px = x + Math.cos(angle) * radius * 0.55;
    const py = y + Math.sin(angle) * radius * 0.5;
    const pr = radius * 0.62 + Math.sin(performance.now() / 500 + i) * 6;

    ctx.globalAlpha = alpha * 0.65;
    ctx.fillStyle = '#666677';
    ctx.beginPath(); ctx.arc(px, py, pr, 0, Math.PI * 2); ctx.fill();
  }
  // Центральная часть
  ctx.globalAlpha = alpha * 0.85;
  ctx.fillStyle = '#8899aa';
  ctx.beginPath(); ctx.arc(x, y, radius * 0.7, 0, Math.PI * 2); ctx.fill();

  // Если облако на дереве — эффект "блокировки"
  if (cloud.state === 'onTree') {
    ctx.globalAlpha = alpha * 0.9;
    ctx.fillStyle = '#444455';
    ctx.font = 'bold 22px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('💨 ДЫМ!', x, y - radius - 10);
    ctx.textAlign = 'left';
  }

  ctx.globalAlpha = 1;
}

// ---------- WATER DROPS ----------
function drawWaterDrops() {
  const now = performance.now();
  for (const d of waterDrops) {
    if (now < d.startTime) continue;
    const t = (now - d.startTime) / d.duration;
    if (t >= 1) continue;
    const x = d.startX + (d.endX - d.startX) * t;
    const y = d.startY + (d.endY - d.startY) * t - Math.sin(t * Math.PI) * d.arcHeight;

    ctx.shadowColor = '#66ccff';
    ctx.shadowBlur = 8;
    ctx.fillStyle = d.color;
    ctx.beginPath();
    ctx.arc(x, y, d.size, 0, Math.PI * 2);
    ctx.fill();
    ctx.shadowBlur = 0;

    ctx.fillStyle = 'rgba(255, 255, 255, 0.75)';
    ctx.beginPath();
    ctx.arc(x - d.size * 0.3, y - d.size * 0.3, d.size * 0.4, 0, Math.PI * 2);
    ctx.fill();
  }
}

// ---------- LANES ----------
function drawLanes() {
  for (let i = 0; i < LANES; i++) {
    const x = LANE_START_X + i * LANE_WIDTH;
    const color = LANE_COLORS[i];

    const laneGrad = ctx.createLinearGradient(0, SPAWN_Y, 0, HIT_ZONE_Y);
    laneGrad.addColorStop(0, 'rgba(255,255,255,0.02)');
    laneGrad.addColorStop(1, 'rgba(255,255,255,0.08)');
    ctx.fillStyle = laneGrad;
    ctx.fillRect(x, SPAWN_Y, LANE_WIDTH, HIT_ZONE_Y - SPAWN_Y);

    ctx.strokeStyle = 'rgba(255,255,255,0.08)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(x, SPAWN_Y); ctx.lineTo(x, HIT_ZONE_Y);
    ctx.stroke();

    if (laneFlash[i] > 0) {
      ctx.fillStyle = color;
      ctx.globalAlpha = laneFlash[i] * 0.4;
      ctx.fillRect(x, SPAWN_Y, LANE_WIDTH, HIT_ZONE_Y - SPAWN_Y);
      ctx.globalAlpha = 1;
    }

    // Цветная шапка без названия
    ctx.fillStyle = color;
    ctx.globalAlpha = 0.9;
    ctx.fillRect(x, SPAWN_Y - 14, LANE_WIDTH, 14);
    ctx.globalAlpha = 1;
  }

  ctx.strokeStyle = 'rgba(255,255,255,0.08)';
  ctx.beginPath();
  ctx.moveTo(LANE_START_X + LANES * LANE_WIDTH, SPAWN_Y);
  ctx.lineTo(LANE_START_X + LANES * LANE_WIDTH, HIT_ZONE_Y);
  ctx.stroke();
}

// ---------- NOTES ----------
function drawNotes() {
  const now = performance.now() - game.startTime;

  for (const n of game.notes) {
    if (n.hit || n.missed) continue;
    const timeUntil = n.targetTime - now;
    if (timeUntil > TRAVEL_TIME_MS + 100) continue;
    if (timeUntil < -HIT_TOLERANCE) continue;

    const progress = 1 - timeUntil / TRAVEL_TIME_MS;
    const y = SPAWN_Y + progress * (HIT_ZONE_Y - SPAWN_Y);
    const cx = LANE_START_X + n.lane * LANE_WIDTH + LANE_WIDTH / 2;
    const chord = CHORDS[n.chord];

    const alpha = progress < 0.15 ? progress / 0.15 : 1;
    ctx.globalAlpha = alpha;

    ctx.shadowColor = chord.glow;
    ctx.shadowBlur = 22;

    ctx.fillStyle = chord.color;
    ctx.beginPath(); ctx.arc(cx, y, 23, 0, Math.PI * 2); ctx.fill();
    ctx.shadowBlur = 0;

    ctx.fillStyle = 'rgba(255,255,255,0.55)';
    ctx.beginPath(); ctx.arc(cx - 6, y - 6, 6.5, 0, Math.PI * 2); ctx.fill();

    ctx.strokeStyle = 'rgba(255,255,255,0.75)';
    ctx.lineWidth = 2;
    ctx.beginPath(); ctx.arc(cx, y, 23, 0, Math.PI * 2); ctx.stroke();

    // Белая точка в центре (без названия аккорда)
    ctx.fillStyle = 'rgba(255,255,255,0.9)';
    ctx.beginPath(); ctx.arc(cx, y, 4, 0, Math.PI * 2); ctx.fill();

    ctx.globalAlpha = 1;
  }
}

// ---------- HIT ZONE ----------
function drawHitZone() {
  const beatPhase = game.state === 'playing'
    ? (performance.now() - game.startTime) / BEAT_MS : 0;
  const pulse = 0.5 + 0.5 * Math.sin(beatPhase * Math.PI * 2);

  ctx.strokeStyle = `rgba(255, 214, 10, ${0.5 + 0.4 * pulse})`;
  ctx.lineWidth = 3;
  ctx.shadowColor = '#ffd60a'; ctx.shadowBlur = 15;
  ctx.beginPath();
  ctx.moveTo(LANE_START_X - 5, HIT_ZONE_Y);
  ctx.lineTo(LANE_START_X + LANES * LANE_WIDTH + 5, HIT_ZONE_Y);
  ctx.stroke();
  ctx.shadowBlur = 0;

  for (let i = 0; i < LANES; i++) {
    const cx = LANE_START_X + i * LANE_WIDTH + LANE_WIDTH / 2;
    ctx.fillStyle = LANE_COLORS[i];
    ctx.globalAlpha = 0.3 + 0.25 * pulse;
    ctx.beginPath(); ctx.arc(cx, HIT_ZONE_Y, 26, 0, Math.PI * 2); ctx.fill();
    ctx.globalAlpha = 1;
  }
}

// ---------- KEYS ----------
function drawKeys() {
  const keyY = 492;
  const w = 140, gap = 16;
  const totalW = 2 * w + gap;
  const startX = W / 2 - totalW / 2;

  for (let i = 0; i < 2; i++) {
    const x = startX + i * (w + gap);
    const pressed = keyPressed[i];
    const color = LANE_COLORS[i];

    ctx.fillStyle = pressed ? color : 'rgba(255,255,255,0.08)';
    ctx.beginPath(); ctx.roundRect(x, keyY, w, 34, 6); ctx.fill();

    ctx.strokeStyle = color;
    ctx.lineWidth = pressed ? 3 : 1.5;
    ctx.beginPath(); ctx.roundRect(x, keyY, w, 34, 6); ctx.stroke();

    ctx.fillStyle = pressed ? '#000' : color;
    ctx.font = 'bold 18px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(`[${LANE_LABELS[i]}]`, x + w / 2, keyY + 23);
    ctx.textAlign = 'left';
  }
}

// ---------- PROGRESS ----------
function drawProgress() {
  const prog = Math.min(1, game.wateringHits / HITS_FOR_FULL_TREE);
  const barX = LANE_START_X;
  const barY = 540;
  const barW = LANES * LANE_WIDTH;
  const barH = 6;

  ctx.fillStyle = 'rgba(255,255,255,0.15)';
  ctx.beginPath(); ctx.roundRect(barX, barY, barW, barH, 3); ctx.fill();

  const grd = ctx.createLinearGradient(barX, 0, barX + barW, 0);
  grd.addColorStop(0, '#22aa44');
  grd.addColorStop(1, '#ffcc00');
  ctx.fillStyle = grd;
  ctx.beginPath(); ctx.roundRect(barX, barY, barW * prog, barH, 3); ctx.fill();

  ctx.fillStyle = game.lit ? '#ffd60a' : '#fff';
  ctx.font = 'bold 12px sans-serif';
  ctx.textAlign = 'center';
  ctx.fillText(`🌲 ${game.wateringHits}/${HITS_FOR_FULL_TREE}`, barX + barW / 2, barY - 6);
  ctx.textAlign = 'left';
}

// ---------- HUD ----------
function drawHUD() {
  ctx.fillStyle = 'rgba(0,0,0,0.55)';
  ctx.beginPath(); ctx.roundRect(12, 495, 130, 48, 8); ctx.fill();
  ctx.fillStyle = '#ffd60a';
  ctx.font = 'bold 22px sans-serif';
  ctx.fillText(`${game.score}`, 22, 516);
  ctx.fillStyle = '#fff';
  ctx.font = '11px sans-serif';
  ctx.fillText('ОЧКИ', 22, 534);

  ctx.fillStyle = 'rgba(0,0,0,0.55)';
  ctx.beginPath(); ctx.roundRect(W - 142, 495, 130, 48, 8); ctx.fill();
  ctx.fillStyle = '#06d6a0';
  ctx.font = 'bold 22px sans-serif';
  ctx.textAlign = 'right';
  ctx.fillText(`${game.combo}x`, W - 22, 516);
  ctx.fillStyle = '#fff';
  ctx.font = '11px sans-serif';
  ctx.fillText('КОМБО', W - 22, 534);
  ctx.textAlign = 'left';
}

// ---------- START SCREEN ----------
function drawStartScreen() {
  ctx.fillStyle = 'rgba(0,0,0,0.85)';
  ctx.fillRect(0, 0, W, H);
  ctx.textAlign = 'center';

  ctx.fillStyle = '#ffd60a';
  ctx.font = 'bold 64px sans-serif';
  ctx.shadowColor = '#ffd60a'; ctx.shadowBlur = 30;
  ctx.fillText('Beat game', W / 2, H / 2 - 30);
  ctx.shadowBlur = 0;

  ctx.fillStyle = '#06d6a0';
  ctx.font = 'bold 34px sans-serif';
  ctx.shadowColor = '#06d6a0'; ctx.shadowBlur = 18;
  ctx.fillText('Probono Christmas', W / 2, H / 2 + 25);
  ctx.shadowBlur = 0;

  ctx.fillStyle = '#e63946';
  ctx.font = 'bold 22px sans-serif';
  const pulse = 0.6 + 0.4 * Math.sin(Date.now() / 350);
  ctx.globalAlpha = pulse;
  ctx.fillText('Нажми ПРОБЕЛ или кликни', W / 2, H - 60);
  ctx.globalAlpha = 1;

  ctx.textAlign = 'left';
}

// ---------- END SCREEN ----------
function drawEndScreen() {
  ctx.fillStyle = 'rgba(0,0,0,0.85)';
  ctx.fillRect(0, 0, W, H);
  ctx.textAlign = 'center';

  let title, subtitle, titleColor;
  if (game.lit) {
    title = '🎄 ЁЛКА ЗАЖГЛАСЬ! 🎄';
    subtitle = 'Jah bless! Дым побеждён, ёлка сияет!';
    titleColor = '#ffd60a';
  } else if (game.wateringHits >= 16) {
    title = '🌲 ЁЛКА ВЫРОСЛА! 🌲';
    subtitle = 'Хороший вайб, но дым снеговика помешал!';
    titleColor = '#06d6a0';
  } else {
    title = '🌱 ЁЛКА НЕ ВЫРОСЛА... 🌱';
    subtitle = 'Снеговик закурил слишком сильно! Попробуй ещё!';
    titleColor = '#e63946';
  }

  ctx.fillStyle = titleColor;
  ctx.font = 'bold 50px sans-serif';
  ctx.shadowColor = titleColor; ctx.shadowBlur = 25;
  ctx.fillText(title, W / 2, 130);
  ctx.shadowBlur = 0;

  ctx.fillStyle = '#fff';
  ctx.font = '22px sans-serif';
  ctx.fillText(subtitle, W / 2, 175);

  const statY = 235;
  const stats = [
    ['ОЧКИ',        game.score,                    '#ffd60a'],
    ['ПОПАДАНИЙ',   `${game.hits}/${TOTAL_NOTES}`, '#06d6a0'],
    ['ПОЛИВОВ',     `${game.wateringHits}/${HITS_FOR_FULL_TREE}`, '#4361ee'],
    ['PERFECT',     game.perfect,                  '#ffd60a'],
    ['GOOD',        game.good,                     '#06d6a0'],
    ['MISS',        game.misses,                   '#e63946'],
  ];
  for (let i = 0; i < stats.length; i++) {
    const col = i % 3;
    const row = Math.floor(i / 3);
    const x = W / 2 - 220 + col * 220;
    const y = statY + row * 88;
    ctx.fillStyle = 'rgba(255,255,255,0.85)';
    ctx.font = '13px sans-serif';
    ctx.fillText(stats[i][0], x, y);
    ctx.fillStyle = stats[i][2];
    ctx.font = 'bold 34px sans-serif';
    ctx.fillText(String(stats[i][1]), x, y + 38);
  }

  ctx.fillStyle = '#fff';
  ctx.font = 'bold 22px sans-serif';
  const pulse = 0.6 + 0.4 * Math.sin(Date.now() / 350);
  ctx.globalAlpha = pulse;
  ctx.fillText('Нажми ПРОБЕЛ или кликни для рестарта', W / 2, H - 30);
  ctx.globalAlpha = 1;
  ctx.textAlign = 'left';
}

// polyfill
if (!CanvasRenderingContext2D.prototype.roundRect) {
  CanvasRenderingContext2D.prototype.roundRect = function(x, y, w, h, r) {
    if (w < 2 * r) r = w / 2;
    if (h < 2 * r) r = h / 2;
    this.beginPath();
    this.moveTo(x + r, y);
    this.arcTo(x + w, y, x + w, y + h, r);
    this.arcTo(x + w, y + h, x, y + h, r);
    this.arcTo(x, y + h, x, y, r);
    this.arcTo(x, y, x + w, y, r);
    this.closePath();
    return this;
  };
}

// ======================================================
//   INPUT
// ======================================================
window.addEventListener('keydown', e => {
  if (e.repeat) return;

  if (game.state !== 'playing' && (e.code === 'Space' || e.code === 'Enter')) {
    e.preventDefault();
    startGame();
    return;
  }
  const lane = KEY_TO_LANE[e.code];
  if (lane !== undefined) {
    e.preventDefault();
    handleHit(lane);
  }
});

window.addEventListener('keyup', e => {
  const lane = KEY_TO_LANE[e.code];
  if (lane !== undefined) releaseKey(lane);
});

canvas.addEventListener('click', () => {
  if (game.state !== 'playing') startGame();
});

canvas.addEventListener('touchstart', e => {
  e.preventDefault();
  if (game.state !== 'playing') { startGame(); return; }

  const rect = canvas.getBoundingClientRect();
  for (const touch of e.touches) {
    const x = (touch.clientX - rect.left) * (W / rect.width);
    const y = (touch.clientY - rect.top) * (H / rect.height);

    if (y > SPAWN_Y - 10 && y < HIT_ZONE_Y + 60) {
      const lane = Math.floor((x - LANE_START_X) / LANE_WIDTH);
      if (lane >= 0 && lane < LANES) handleTapInLane(lane);
    }
  }
}, { passive: false });

canvas.addEventListener('touchend', e => {
  e.preventDefault();
  if (game.state !== 'playing') return;
  for (let i = 0; i < 2; i++) releaseKey(i);
}, { passive: false });

// ======================================================
//   MAIN LOOP
// ======================================================
let lastT = performance.now();
function loop(now) {
  const dt = Math.min((now - lastT) / 1000, 0.05);
  lastT = now;
  update(dt);
  render();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
