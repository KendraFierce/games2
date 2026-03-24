<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ADHD Alien Space Defense</title>
    <style>
        body { margin: 0; overflow: hidden; background: #0b0e14; font-family: 'Courier New', monospace; touch-action: none; }
        canvas { display: block; }
        #ui { position: absolute; top: 10px; left: 10px; color: #00ffcc; pointer-events: none; text-shadow: 2px 2px #000; font-size: 18px; }
        #timer { position: absolute; top: 10px; right: 10px; color: #ff3366; font-size: 24px; font-weight: bold; }
        #msg { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); color: white; text-align: center; display: none; background: rgba(0,0,0,0.9); padding: 30px; border: 2px solid #00ffcc; border-radius: 15px; width: 80%; max-width: 300px; }
        button { background: #00ffcc; border: none; padding: 12px 24px; font-size: 18px; cursor: pointer; border-radius: 5px; margin-top: 15px; font-weight: bold; }
    </style>
</head>
<body>
    <div id="ui">SCORE: <span id="score">0</span></div>
    <div id="timer">60s</div>
    <div id="msg">
        <h1 id="status">TIME'S UP!</h1>
        <p>You fought off the distractions!</p>
        <p>Final Score: <span id="finalScore">0</span></p>
        <button onclick="resetGame()">PLAY AGAIN</button>
    </div>
    <canvas id="gameCanvas"></canvas>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scoreEl = document.getElementById('score');
const timerEl = document.getElementById('timer');
const msgBox = document.getElementById('msg');

let score = 0;
let timeLeft = 60;
let gameActive = true;
let difficulty = 1;
let bullets = [];
let enemies = [];

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

const player = {
    x: canvas.width / 2,
    y: canvas.height - 100,
    w: 60,
    h: 60,
    color: '#00ffcc'
};

const enemyTypes = [
    { label: '☄️', points: 10, name: 'Asteroid' },
    { label: '📱', points: 20, name: 'Phone' },
    { label: '🔔', points: 15, name: 'Notification' },
    { label: '🎮', points: 25, name: 'Distraction' }
];

// Mouse & Touch Movement
function move(e) {
    const clientX = e.touches ? e.touches[0].clientX : e.clientX;
    player.x = clientX - player.w / 2;
    // Keep in bounds
    if (player.x < 0) player.x = 0;
    if (player.x > canvas.width - player.w) player.x = canvas.width - player.w;
}

window.addEventListener('mousemove', move);
window.addEventListener('touchstart', move);
window.addEventListener('touchmove', move);

// Shooting Logic
function shoot() {
    if(!gameActive) return;
    bullets.push({ x: player.x + player.w/2 - 3, y: player.y, w: 6, h: 20 });
}
setInterval(shoot, 250); // Fires 4 times per second

// Spawning Enemies
function spawnEnemy() {
    if(!gameActive) return;
    const type = enemyTypes[Math.floor(Math.random() * enemyTypes.length)];
    enemies.push({
        x: Math.random() * (canvas.width - 40),
        y: -50,
        speed: (2 + Math.random() * 2) * difficulty,
        type: type
    });
    
    // Difficulty: Spawns get faster over time
    let nextSpawn = Math.max(200, 1000 - (60 - timeLeft) * 15);
    setTimeout(spawnEnemy, nextSpawn);
}

function update() {
    if(!gameActive) return;

    // Bullets movement
    bullets.forEach((b, i) => {
        b.y -= 12;
        if(b.y < 0) bullets.splice(i, 1);
    });

    // Enemies movement & Collision
    enemies.forEach((e, ei) => {
        e.y += e.speed;
        
        // Despawn if off screen
        if(e.y > canvas.height) {
            enemies.splice(ei, 1);
        }

        // Bullet Collision
        bullets.forEach((b, bi) => {
            if(b.x < e.x + 40 && b.x + b.w > e.x && b.y < e.y + 40 && b.y + b.h > e.y) {
                score += e.type.points;
                scoreEl.innerText = score;
                enemies.splice(ei, 1);
                bullets.splice(bi, 1);
            }
        });
    });
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Player Ship (Triangle Shape)
    ctx.fillStyle = player.color;
    ctx.beginPath();
    ctx.moveTo(player.x + player.w/2, player.y);
    ctx.lineTo(player.x, player.y + player.h);
    ctx.lineTo(player.x + player.w, player.y + player.h);
    ctx.closePath();
    ctx.fill();

    // Bullets (Lasers)
    ctx.fillStyle = '#ff0';
    bullets.forEach(b => ctx.fillRect(b.x, b.y, b.w, b.h));

    // Enemies (Distractions)
    ctx.font = '40px Arial';
    enemies.forEach(e => {
        ctx.fillText(e.type.label, e.x, e.y);
    });

    update();
    if(gameActive) requestAnimationFrame(draw);
}

// 60 Second Countdown
const timerInterval = setInterval(() => {
    if(!gameActive) return;
    timeLeft--;
    timerEl.innerText = timeLeft + 's';
    
    // Difficulty ramp every 10 seconds
    if(timeLeft % 10 === 0) difficulty += 0.2;

    if(timeLeft <= 0) {
        gameActive = false;
        clearInterval(timerInterval);
        document.getElementById('finalScore').innerText = score;
        msgBox.style.display = 'block';
    }
}, 1000);

function resetGame() {
    location.reload();
}

// Start
spawnEnemy();
draw();
</script>
</body>
</html>
