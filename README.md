
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My First Game</title>
<style>
  body {
    margin: 0;
    background: #172554;
    color: white;
    text-align: center;
    font-family: sans-serif;
  }
  h1 { margin: 18px 0 8px; }
  canvas {
    display: block;
    width: 94%;
    max-width: 600px;
    margin: 15px auto;
    background: #bae6fd;
    border: 4px solid white;
    border-radius: 12px;
    touch-action: none;
  }
  button {
    padding: 15px 30px;
    font-size: 20px;
    border: 0;
    border-radius: 12px;
    background: #facc15;
    font-weight: bold;
  }
</style>
</head>
<body>

<h1>🎮 COIN RUNNER</h1>
<p>คะแนน: <span id="score">0</span></p>
<canvas id="game" width="600" height="300"></canvas>
<button id="jump">กระโดด!</button>
<p>แตะหน้าจอเพื่อกระโดด หลบสิ่งกีดขวาง</p>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const scoreText = document.getElementById("score");

let player, obstacle, score, gameOver, frame;

function reset() {
  player = { x: 65, y: 220, vy: 0, size: 30 };
  obstacle = { x: 620, y: 235, w: 25, h: 35 };
  score = 0;
  frame = 0;
  gameOver = false;
  scoreText.textContent = score;
}

function jump() {
  if (gameOver) {
    reset();
    return;
  }
  if (player.y >= 219) player.vy = -12;
}

document.getElementById("jump").addEventListener("click", jump);
canvas.addEventListener("pointerdown", jump);

function draw() {
  ctx.clearRect(0, 0, 600, 300);

  // พื้นหลัง
  ctx.fillStyle = "#7dd3fc";
  ctx.fillRect(0, 0, 600, 300);

  // พื้น
  ctx.fillStyle = "#16a34a";
  ctx.fillRect(0, 260, 600, 40);

  // ตัวละคร
  ctx.fillStyle = "#2563eb";
  ctx.fillRect(player.x, player.y, 30, 30);

  // เหรียญ
  ctx.fillStyle = "#facc15";
  ctx.beginPath();
  ctx.arc(350, 210, 12, 0, Math.PI * 2);
  ctx.fill();

  // สิ่งกีดขวาง
  ctx.fillStyle = "#dc2626";
  ctx.fillRect(obstacle.x, obstacle.y, obstacle.w, obstacle.h);

  if (!gameOver) {
    player.vy += 0.6;
    player.y += player.vy;

    if (player.y > 220) {
      player.y = 220;
      player.vy = 0;
    }

    obstacle.x -= 5;

    if (obstacle.x < -30) {
      obstacle.x = 620;
      score++;
      scoreText.textContent = score;
    }

    // ตรวจจับการชน
    if (
      player.x + 30 > obstacle.x &&
      player.x < obstacle.x + obstacle.w &&
      player.y + 30 > obstacle.y
    ) {
      gameOver = true;
    }
  } else {
    ctx.fillStyle = "#111827";
    ctx.font = "bold 35px sans-serif";
    ctx.textAlign = "center";
    ctx.fillText("GAME OVER", 300, 130);
    ctx.font = "20px sans-serif";
    ctx.fillText("แตะกระโดดเพื่อเริ่มใหม่", 300, 165);
  }

  requestAnimationFrame(draw);
}

reset();
draw();
</script>
</body>
</html>
