<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Sliding Image Puzzle — 3x3</title>
<style>
  :root {
    --size: 3;                 /* grid dimension */
    --tile-size: 120px;       /* single tile pixel size */
    --gap: 4px;
  }

  body {
    font-family: Inter, Roboto, Arial, sans-serif;
    background: #f3f6fb;
    color: #1f2937;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 28px;
    gap: 18px;
    min-height: 100vh;
    box-sizing: border-box;
  }

  h1 {
    margin: 0;
    font-size: 20px;
    display: flex;
    gap: 10px;
    align-items: center;
  }

  .controls {
    display: flex;
    gap: 10px;
    align-items: center;
    flex-wrap: wrap;
  }

  input[type="file"] {
    padding: 6px;
  }

  button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 8px 12px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
  }

  button.secondary {
    background: #64748b;
  }

  .status {
    display: flex;
    gap: 12px;
    align-items: center;
    margin-top: 6px;
    font-size: 14px;
  }

  #board {
    display: grid;
    grid-template-columns: repeat(var(--size), var(--tile-size));
    grid-template-rows: repeat(var(--size), var(--tile-size));
    gap: var(--gap);
    margin-top: 8px;
    background: #dbeafe;
    padding: 8px;
    border-radius: 10px;
    box-shadow: 0 6px 18px rgba(15,23,42,0.06);
  }

  .tile {
    width: var(--tile-size);
    height: var(--tile-size);
    border-radius: 6px;
    background-size: calc(var(--size) * var(--tile-size)) calc(var(--size) * var(--tile-size));
    background-repeat: no-repeat;
    display: flex;
    align-items: center;
    justify-content: center;
    user-select: none;
    cursor: pointer;
    transition: transform 140ms ease;
    box-shadow: 0 2px 6px rgba(2,6,23,0.06);
    font-weight: 700;
    color: rgba(255,255,255,0.9);
    text-shadow: 0 1px 2px rgba(0,0,0,0.35);
  }

  .tile:active { transform: scale(0.98); }

  .empty {
    background: linear-gradient(180deg,#eef2ff,#f8fafc);
    cursor: default;
    box-shadow: inset 0 0 0 1px rgba(2,6,23,0.03);
  }

  .message {
    font-size: 15px;
    color: #064e3b;
    background: #ecfdf5;
    padding: 8px 12px;
    border-radius: 8px;
    display: none;
    align-items: center;
    gap: 8px;
  }

  .message.show { display: flex; }

  .hint {
    font-size: 13px;
    color: #475569;
  }

  @media (max-width: 520px) {
    :root { --tile-size: 95px; }
  }
</style>
</head>
<body>

<h1>Sliding Image Puzzle 🧩</h1>

<div class="controls">
  <label>
    <input id="upload" type="file" accept="image/*" />
  </label>
  <button id="shuffleBtn">Shuffle</button>
  <button id="resetBtn" class="secondary">Reset</button>
  <div class="status">
    <div>Moves: <strong id="moves">0</strong></div>
    <div>Time: <strong id="time">00:00</strong></div>
  </div>
</div>

<div id="board" aria-label="Puzzle board" role="grid"></div>

<div id="message" class="message" role="status" aria-live="polite">
  <span id="messageText"></span>
  <button id="closeMsg" class="secondary" style="margin-left:8px;">Close</button>
</div>

<div class="hint">Tip: Click tiles next to the empty space or use arrow keys to move.</div>

<script>
(function () {
  const SIZE = 3;
  const TILE_COUNT = SIZE * SIZE;
  const BLANK = TILE_COUNT - 1; // index representing empty tile
  const boardEl = document.getElementById('board');
  const uploadEl = document.getElementById('upload');
  const shuffleBtn = document.getElementById('shuffleBtn');
  const resetBtn = document.getElementById('resetBtn');
  const movesEl = document.getElementById('moves');
  const timeEl = document.getElementById('time');
  const message = document.getElementById('message');
  const messageText = document.getElementById('messageText');
  const closeMsg = document.getElementById('closeMsg');

  let imageSrc = null;
  let positions = []; // positions[i] = originalTileIndex currently at cell i
  let moves = 0;
  let timer = null;
  let startTime = null;

  // Initialize to solved state
  function initPositionsSolved() {
    positions = Array.from({length: TILE_COUNT}, (_, i) => i);
  }

  function startTimer() {
    stopTimer();
    startTime = Date.now();
    timer = setInterval(() => {
      const elapsed = Math.floor((Date.now() - startTime) / 1000);
      timeEl.textContent = formatTime(elapsed);
    }, 500);
  }

  function stopTimer() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
  }

  function resetStats() {
    moves = 0;
    movesEl.textContent = moves;
    timeEl.textContent = "00:00";
    stopTimer();
  }

  function formatTime(sec) {
    const m = String(Math.floor(sec / 60)).padStart(2, '0');
    const s = String(sec % 60).padStart(2, '0');
    return `${m}:${s}`;
  }

  function render() {
    boardEl.innerHTML = '';
    positions.forEach((tileIndex, cellIdx) => {
      const tile = document.createElement('div');
      tile.className = 'tile';
      tile.setAttribute('role', 'button');
      tile.setAttribute('aria-label', tileIndex === BLANK ? 'Empty' : 'Tile ' + (tileIndex + 1));
      // Empty tile visual
      if (tileIndex === BLANK) {
        tile.classList.add('empty');
      } else {
        tile.style.backgroundImage = imageSrc ? `url(${imageSrc})` : '';
        const x = (tileIndex % SIZE) * -parseInt(getComputedStyle(document.documentElement).getPropertyValue('--tile-size'));
        const y = Math.floor(tileIndex / SIZE) * -parseInt(getComputedStyle(document.documentElement).getPropertyValue('--tile-size'));
        // background-position needs px values; compute using numeric tile-size
        // Fallback if CSS variable parsing fails: use calculated board pixel size
        const tileSize = parseInt(getComputedStyle(document.documentElement).getPropertyValue('--tile-size')) || 120;
        tile.style.backgroundSize = `${SIZE * tileSize}px ${SIZE * tileSize}px`;
        tile.style.backgroundPosition = `${(tileIndex % SIZE) * -tileSize}px ${(Math.floor(tileIndex / SIZE) * -tileSize)}px`;
      }

      tile.addEventListener('click', () => onTileClick(cellIdx));
      boardEl.appendChild(tile);
    });
  }

  function onTileClick(cellIdx) {
    const emptyIdx = positions.indexOf(BLANK);
    if (isAdjacent(cellIdx, emptyIdx)) {
      swapPositions(cellIdx, emptyIdx);
      moves++;
      movesEl.textContent = moves;
      if (!timer) startTimer();
      render();
      if (isSolved()) {
        stopTimer();
        showMessage(`Solved in ${moves} moves and ${timeEl.textContent}!`);
      }
    }
  }

  function isAdjacent(a, b) {
    const ax = a % SIZE, ay = Math.floor(a / SIZE);
    const bx = b % SIZE, by = Math.floor(b / SIZE);
    return Math.abs(ax - bx) + Math.abs(ay - by) === 1;
  }

  function swapPositions(a, b) {
    [positions[a], positions[b]] = [positions[b], positions[a]];
  }

  // Solvable shuffle for odd width (3): inversion count must be even
  function shufflePositions() {
    let arr;
    do {
      arr = Array.from({length: TILE_COUNT}, (_, i) => i);
      // Fisher-Yates shuffle
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      // continue until solvable and not already solved
    } while (!isSolvable(arr) || arr.every((v, i) => v === i));
    positions = arr;
  }

  function isSolvable(arr) {
    // For odd grid width (3), puzzle is solvable when inversion count is even.
    const list = arr.filter(v => v !== BLANK);
    let inversions = 0;
    for (let i = 0; i < list.length; i++) {
      for (let j = i + 1; j < list.length; j++) {
        if (list[i] > list[j]) inversions++;
      }
    }
    return inversions % 2 === 0;
  }

  function isSolved() {
    return positions.every((v, i) => v === i);
  }

  function shuffleHandler() {
    shufflePositions();
    moves = 0;
    movesEl.textContent = moves;
    startTimer();
    render();
    hideMessage();
  }

  function resetHandler() {
    initPositionsSolved();
    resetStats();
    render();
    hideMessage();
  }

  function showMessage(text) {
    messageText.textContent = text;
    message.classList.add('show');
  }

  function hideMessage() {
    message.classList.remove('show');
    messageText.textContent = '';
  }

  // Handle keyboard arrows to move blank tile (move the adjacent tile into blank)
  function onKey(e) {
    const emptyIdx = positions.indexOf(BLANK);
    const ex = emptyIdx % SIZE, ey = Math.floor(emptyIdx / SIZE);
    let target = null;
    if (e.key === 'ArrowUp') {
      // move tile below into blank => blank moves down (swap with below)
      if (ey + 1 < SIZE) target = (ey + 1) * SIZE + ex;
    } else if (e.key === 'ArrowDown') {
      if (ey - 1 >= 0) target = (ey - 1) * SIZE + ex;
    } else if (e.key === 'ArrowLeft') {
      if (ex + 1 < SIZE) target = ey * SIZE + (ex + 1);
    } else if (e.key === 'ArrowRight') {
      if (ex - 1 >= 0) target = ey * SIZE + (ex - 1);
    }
    if (target !== null) {
      onTileClick(target);
      e.preventDefault();
    }
  }

  // File upload handling: use object URL for performance
  uploadEl.addEventListener('change', (ev) => {
    const file = ev.target.files && ev.target.files[0];
    if (!file) return;
    const allowed = file.type.startsWith('image/');
    if (!allowed) {
      alert('Please upload an image file.');
      return;
    }
    const url = URL.createObjectURL(file);
    imageSrc = url;
    // Start in solved state with the uploaded image
    initPositionsSolved();
    resetStats();
    render();
    hideMessage();
  });

  shuffleBtn.addEventListener('click', shuffleHandler);
  resetBtn.addEventListener('click', resetHandler);
  closeMsg.addEventListener('click', hideMessage);
  window.addEventListener('keydown', onKey);

  // Initial render with placeholder blank board (no image)
  initPositionsSolved();
  render();

  // Clean up object URL on unload (if any)
  window.addEventListener('unload', () => {
    if (imageSrc && imageSrc.startsWith('blob:')) {
      URL.revokeObjectURL(imageSrc);
    }
  });
})();
</script>
</body>
</html>
