<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<title>HistoryCraft Online</title>
<style>
  body {
    background: #cce7ff;
    font-family: Arial, sans-serif;
    text-align: center;
  }
  canvas {
    background: #87ceeb;
    border: 3px solid #333;
    display: block;
    margin: 10px auto;
  }
  input {
    font-size: 18px;
    padding: 5px;
    width: 120px;
    text-align: center;
  }
</style>
</head>

<body>

<h2>🧱 HistoryCraft: Дати України</h2>

<p id="eventText"></p>
<p>⏱ Час: <span id="time">0</span> с | ⭐ Бали: <span id="score">0</span></p>

<input type="text" id="answer" placeholder="Введи дату">
<button onclick="checkAnswer()">OK</button>

<canvas id="game" width="800" height="300"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const events = [
  ["Поява Києва (легенда)", "482"],
  ["Утворення Київської Русі", "882"],
  ["Хрещення Русі", "988"],
  ["«Руська правда»", "1016"],
  ["Любецький з’їзд князів", "1097"],
  ["Перша згадка «Україна»", "1187"]
];

let level = 0;
let playerX = 50;
let score = 0;
let time = 0;
let timerStarted = false;

setInterval(() => {
  if (timerStarted && level < events.length) {
    time++;
    document.getElementById("time").innerText = time;
  }
}, 1000);

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  ctx.fillStyle = "#3cb371";
  ctx.fillRect(0, 250, 800, 50);

  ctx.fillStyle = "#0000ff";
  ctx.fillRect(playerX, 210, 30, 40);

  if (level < events.length) {
    ctx.fillStyle = "#8b4513";
    ctx.fillRect(600, 190, 50, 60);
    document.getElementById("eventText").innerText =
      "Подія: " + events[level][0];
  } else {
    document.getElementById("eventText").innerText =
      "🎉 Перемога! Час: " + time + " с | Бали: " + score;
  }
}

function checkAnswer() {
  if (!timerStarted) timerStarted = true;

  const input = document.getElementById("answer").value;
  if (input === events[level][1]) {
    score += 10;
    level++;
    playerX += 100;
    document.getElementById("score").innerText = score;
  } else {
    score -= 2;
    document.getElementById("score").innerText = score;
    alert("❌ Неправильно. Спробуй ще раз.");
  }
  document.getElementById("answer").value = "";
  draw();
}

document.addEventListener("keydown", e => {
  if (e.key === "ArrowRight") playerX += 10;
  if (e.key === "ArrowLeft") playerX -= 10;
  draw();
});

draw();
</script>

</body>
</html>
