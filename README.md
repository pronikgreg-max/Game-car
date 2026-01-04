<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Retro Turbo Dash</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

        body {
            margin: 0;
            padding: 0;
            background-color: #222;
            color: white;
            font-family: 'Press Start 2P', cursive;
            overflow: hidden;
            touch-action: none; /* Prevent pull-to-refresh on mobile */
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        #game-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            height: 100%;
            max-height: 900px;
            background-color: #000;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
            border: 4px solid #444;
            display: flex;
            flex-direction: column;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
            image-rendering: pixelated;
        }

        #ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 10px;
            box-sizing: border-box;
        }

        .hud-text {
            text-shadow: 2px 2px 0 #000;
            font-size: 16px;
            color: #fff;
        }

        #screens {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: auto;
            background: rgba(0, 0, 0, 0.85);
            display: flex; /* Hidden via JS when playing */
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            z-index: 10;
        }

        .screen-content {
            display: none; /* Toggled via JS */
            width: 80%;
        }

        .title {
            font-size: 32px;
            color: #ffcc00;
            margin-bottom: 20px;
            text-shadow: 4px 4px 0 #880000;
            line-height: 1.5;
        }

        .subtitle {
            font-size: 14px;
            color: #ccc;
            margin-bottom: 40px;
            line-height: 1.6;
        }

        .btn {
            background: #e74c3c;
            border: 4px solid #c0392b;
            color: white;
            padding: 15px 20px;
            font-family: 'Press Start 2P', cursive;
            font-size: 16px;
            cursor: pointer;
            margin: 10px 0;
            width: 100%;
            text-transform: uppercase;
            box-shadow: 0 6px 0 #96281b;
            transition: transform 0.1s, box-shadow 0.1s;
        }

        .btn:active {
            transform: translateY(4px);
            box-shadow: 0 2px 0 #96281b;
        }

        .btn-green {
            background: #2ecc71;
            border-color: #27ae60;
            box-shadow: 0 6px 0 #1e8449;
        }
        .btn-green:active { box-shadow: 0 2px 0 #1e8449; }

        .btn-blue {
            background: #3498db;
            border-color: #2980b9;
            box-shadow: 0 6px 0 #21618c;
        }
        .btn-blue:active { box-shadow: 0 2px 0 #21618c; }

        .upgrade-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            background: rgba(255,255,255,0.1);
            padding: 10px;
            border: 2px solid #555;
        }

        .upgrade-info {
            text-align: left;
            font-size: 12px;
        }

        .stat-bar {
            width: 100px;
            height: 10px;
            background: #333;
            margin-top: 5px;
            position: relative;
        }

        .stat-fill {
            height: 100%;
            background: #f1c40f;
            width: 0%; /* JS sets this */
        }

        .price-tag {
            color: #f1c40f;
            font-size: 12px;
            margin-top: 5px;
        }

        .coin-display {
            color: #f1c40f;
            margin-bottom: 20px;
            font-size: 18px;
        }

        /* Mobile Controls Overlay */
        #mobile-controls {
            display: none; /* Shown on touch devices logic */
            position: absolute;
            bottom: 20px;
            width: 100%;
            justify-content: space-between;
            padding: 0 20px;
            box-sizing: border-box;
            pointer-events: none; /* Let clicks pass through to canvas if needed, but buttons catch them */
        }
        
        .touch-zone {
            position: absolute;
            top: 0; 
            bottom: 0;
            width: 50%;
            z-index: 5;
        }
        #left-zone { left: 0; }
        #right-zone { right: 0; }

        .scanline {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: linear-gradient(to bottom, rgba(255,255,255,0), rgba(255,255,255,0) 50%, rgba(0,0,0,0.1) 50%, rgba(0,0,0,0.1));
            background-size: 100% 4px;
            pointer-events: none;
            z-index: 100;
            opacity: 0.3;
        }

    </style>
</head>
<body>

    <div class="scanline"></div>

    <div id="game-container">
        <canvas id="gameCanvas"></canvas>
        
        <!-- Touch Zones for steering -->
        <div id="left-zone" class="touch-zone"></div>
        <div id="right-zone" class="touch-zone"></div>

        <div id="ui-layer">
            <div id="score-hud" class="hud-text">SCORE: 0</div>
            <div id="speed-hud" class="hud-text" style="text-align:right">0 KM/H</div>
        </div>

        <div id="screens">
            <!-- Start Screen -->
            <div id="start-screen" class="screen-content" style="display: block;">
                <div class="title">RETRO<br>TURBO<br>DASH</div>
                <div class="subtitle">DODGE TRAFFIC. COLLECT COINS. UPGRADE.</div>
                <div class="coin-display">COINS: <span id="total-coins-display">0</span></div>
                <button class="btn btn-green" onclick="game.startGame()">START RACE</button>
                <button class="btn btn-blue" onclick="game.openShop()">GARAGE</button>
                <div style="margin-top:20px; font-size: 10px; color: #777;">CONTROLS: ARROWS / TOUCH SIDES</div>
            </div>

            <!-- Shop Screen -->
            <div id="shop-screen" class="screen-content">
                <div class="title">GARAGE</div>
                <div class="coin-display">COINS: <span id="shop-coins-display">0</span></div>

                <div class="upgrade-row">
                    <div class="upgrade-info">
                        <div>ENGINE (SPEED)</div>
                        <div class="stat-bar"><div id="stat-speed" class="stat-fill"></div></div>
                        <div id="price-speed" class="price-tag">50 COINS</div>
                    </div>
                    <button class="btn" style="width: auto; padding: 10px;" onclick="game.upgrade('speed')">+</button>
                </div>

                <div class="upgrade-row">
                    <div class="upgrade-info">
                        <div>TIRES (HANDLING)</div>
                        <div class="stat-bar"><div id="stat-handling" class="stat-fill"></div></div>
                        <div id="price-handling" class="price-tag">50 COINS</div>
                    </div>
                    <button class="btn" style="width: auto; padding: 10px;" onclick="game.upgrade('handling')">+</button>
                </div>

                 <div class="upgrade-row">
                    <div class="upgrade-info">
                        <div>PAINT JOB</div>
                        <div style="margin-top:5px; font-size:10px; color:#aaa;">RANDOM COLOR</div>
                        <div class="price-tag">100 COINS</div>
                    </div>
                    <button class="btn" style="width: auto; padding: 10px;" onclick="game.buyPaint()">BUY</button>
                </div>

                <button class="btn btn-blue" onclick="game.showStartScreen()">BACK</button>
            </div>

            <!-- Game Over Screen -->
            <div id="gameover-screen" class="screen-content">
                <div class="title" style="color: #e74c3c;">CRASHED!</div>
                <div class="subtitle">SCORE: <span id="final-score">0</span></div>
                <div class="subtitle" style="color:#f1c40f">COINS EARNED: <span id="earned-coins">0</span></div>
                <button class="btn btn-green" onclick="game.startGame()">RACE AGAIN</button>
                <button class="btn btn-blue" onclick="game.openShop()">GARAGE</button>
            </div>
        </div>
    </div>

<script>
/**
 * Game Logic
 */
class Game {
    constructor() {
        this.canvas = document.getElementById('gameCanvas');
        this.ctx = this.canvas.getContext('2d');
        
        // Screens
        this.screens = document.getElementById('screens');
        this.startScreen = document.getElementById('start-screen');
        this.shopScreen = document.getElementById('shop-screen');
        this.gameOverScreen = document.getElementById('gameover-screen');

        // State
        this.state = 'start'; // start, playing, shop, gameover
        this.lastTime = 0;
        this.score = 0;
        this.coinsCollectedRun = 0;
        this.speed = 0;
        
        // Persistent Data
        this.playerData = JSON.parse(localStorage.getItem('retroRacerData')) || {
            coins: 0,
            speedLevel: 1,
            handlingLevel: 1,
            color: '#e74c3c'
        };

        // Game Objects
        this.roadY = 0;
        this.player = {
            x: 0, 
            y: 0, 
            w: 50, 
            h: 80, 
            velX: 0
        };
        this.enemies = [];
        this.coins = [];
        this.particles = [];
        this.roadMarkers = [];

        // Constants
        this.laneCount = 4;
        this.baseSpeed = 400; // pixels per second
        this.enemySpawnTimer = 0;
        this.input = { left: false, right: false };

        this.resize();
        window.addEventListener('resize', () => this.resize());
        this.setupInputs();
        this.updateUI();

        // Start Loop
        requestAnimationFrame((t) => this.loop(t));
    }

    resize() {
        const container = document.getElementById('game-container');
        this.canvas.width = container.clientWidth;
        this.canvas.height = container.clientHeight;
        this.laneWidth = this.canvas.width / this.laneCount;
        
        // Reset player pos if running
        if(this.state === 'playing') {
            this.player.x = Math.max(0, Math.min(this.canvas.width - this.player.w, this.player.x));
            this.player.y = this.canvas.height - 150;
        }
    }

    saveData() {
        localStorage.setItem('retroRacerData', JSON.stringify(this.playerData));
        this.updateUI();
    }

    updateUI() {
        document.getElementById('total-coins-display').innerText = this.playerData.coins;
        document.getElementById('shop-coins-display').innerText = this.playerData.coins;
        
        // Update Shop Bars
        const maxLevel = 10;
        const speedPct = (this.playerData.speedLevel / maxLevel) * 100;
        const handlePct = (this.playerData.handlingLevel / maxLevel) * 100;
        
        document.getElementById('stat-speed').style.width = `${speedPct}%`;
        document.getElementById('stat-handling').style.width = `${handlePct}%`;

        // Update Prices
        const speedCost = this.getUpgradeCost(this.playerData.speedLevel);
        const handleCost = this.getUpgradeCost(this.playerData.handlingLevel);
        
        document.getElementById('price-speed').innerText = this.playerData.speedLevel >= 10 ? "MAXED" : speedCost + " COINS";
        document.getElementById('price-handling').innerText = this.playerData.handlingLevel >= 10 ? "MAXED" : handleCost + " COINS";
    }

    getUpgradeCost(level) {
        return Math.floor(50 * Math.pow(1.5, level - 1));
    }

    setupInputs() {
        // Keyboard
        window.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft') this.input.left = true;
            if (e.key === 'ArrowRight') this.input.right = true;
        });
        window.addEventListener('keyup', (e) => {
            if (e.key === 'ArrowLeft') this.input.left = false;
            if (e.key === 'ArrowRight') this.input.right = false;
        });

        // Touch
        const leftZone = document.getElementById('left-zone');
        const rightZone = document.getElementById('right-zone');

        const handleTouch = (zone, active) => {
            if(zone === 'left') this.input.left = active;
            if(zone === 'right') this.input.right = active;
        };

        leftZone.addEventListener('touchstart', (e) => { e.preventDefault(); handleTouch('left', true); });
        leftZone.addEventListener('touchend', (e) => { e.preventDefault(); handleTouch('left', false); });
        
        rightZone.addEventListener('touchstart', (e) => { e.preventDefault(); handleTouch('right', true); });
        rightZone.addEventListener('touchend', (e) => { e.preventDefault(); handleTouch('right', false); });
    }

    showStartScreen() {
        this.state = 'start';
        this.screens.style.display = 'flex';
        this.startScreen.style.display = 'block';
        this.shopScreen.style.display = 'none';
        this.gameOverScreen.style.display = 'none';
        this.updateUI();
    }

    openShop() {
        this.state = 'shop';
        this.startScreen.style.display = 'none';
        this.gameOverScreen.style.display = 'none';
        this.shopScreen.style.display = 'block';
        this.updateUI();
    }

    upgrade(type) {
        if (type === 'speed') {
            if (this.playerData.speedLevel >= 10) return;
            const cost = this.getUpgradeCost(this.playerData.speedLevel);
            if (this.playerData.coins >= cost) {
                this.playerData.coins -= cost;
                this.playerData.speedLevel++;
                this.createConfetti();
                this.saveData();
            }
        } else if (type === 'handling') {
            if (this.playerData.handlingLevel >= 10) return;
            const cost = this.getUpgradeCost(this.playerData.handlingLevel);
            if (this.playerData.coins >= cost) {
                this.playerData.coins -= cost;
                this.playerData.handlingLevel++;
                this.createConfetti();
                this.saveData();
            }
        }
    }

    buyPaint() {
        if(this.playerData.coins >= 100) {
            this.playerData.coins -= 100;
            const colors = ['#e74c3c', '#3498db', '#2ecc71', '#9b59b6', '#f1c40f', '#e67e22', '#1abc9c'];
            this.playerData.color = colors[Math.floor(Math.random() * colors.length)];
            this.createConfetti();
            this.saveData();
        }
    }

    startGame() {
        this.state = 'playing';
        this.screens.style.display = 'none';
        this.score = 0;
        this.coinsCollectedRun = 0;
        this.enemies = [];
        this.coins = [];
        this.particles = [];
        
        // Initial Player Setup
        this.player.w = this.canvas.width * 0.12; // Responsive width
        this.player.h = this.player.w * 1.6;
        this.player.x = this.canvas.width / 2 - this.player.w / 2;
        this.player.y = this.canvas.height - this.player.h - 50;
        this.player.velX = 0;

        // Difficulty scaling
        this.speed = this.baseSpeed + (this.playerData.speedLevel * 25);
    }

    gameOver() {
        this.state = 'gameover';
        this.screens.style.display = 'flex';
        this.startScreen.style.display = 'none';
        this.shopScreen.style.display = 'none';
        this.gameOverScreen.style.display = 'block';
        
        document.getElementById('final-score').innerText = Math.floor(this.score);
        document.getElementById('earned-coins').innerText = this.coinsCollectedRun;

        this.playerData.coins += this.coinsCollectedRun;
        this.saveData();
    }

    spawnEnemy() {
        const lane = Math.floor(Math.random() * this.laneCount);
        const x = (lane * this.laneWidth) + (this.laneWidth / 2) - (this.player.w / 2);
        
        // Enemy car
        this.enemies.push({
            x: x,
            y: -200,
            w: this.player.w,
            h: this.player.h,
            color: Math.random() > 0.5 ? '#95a5a6' : '#7f8c8d',
            speed: this.speed * 0.6 // Enemies move slower than road scroll (relative movement)
        });
    }

    spawnCoin() {
        const lane = Math.floor(Math.random() * this.laneCount);
        const x = (lane * this.laneWidth) + (this.laneWidth / 2) - 15;
        this.coins.push({
            x: x,
            y: -100,
            w: 30,
            h: 30,
            collected: false
        });
    }

    createParticles(x, y, color, count = 10) {
        for(let i=0; i<count; i++) {
            this.particles.push({
                x: x,
                y: y,
                vx: (Math.random() - 0.5) * 10,
                vy: (Math.random() - 0.5) * 10,
                life: 1.0,
                color: color
            });
        }
    }
    
    // Just for shop visual effect
    createConfetti() {
        // Not implemented in loop for UI, simple placeholder
    }

    update(dt) {
        if (this.state !== 'playing') return;

        // Increase Score
        this.score += (this.speed * dt) / 100;
        this.speed += dt * 5; // Gradually speed up

        // Player Movement (Steering)
        const accel = 2000 + (this.playerData.handlingLevel * 300);
        const drag = 10;
        
        if (this.input.left) this.player.velX -= accel * dt;
        if (this.input.right) this.player.velX += accel * dt;
        
        // Friction
        this.player.velX -= this.player.velX * drag * dt;
        this.player.x += this.player.velX * dt;

        // Boundaries
        if (this.player.x < 0) {
             this.player.x = 0; 
             this.player.velX = 0; // Bounce or stop? Stop is safer
        }
        if (this.player.x + this.player.w > this.canvas.width) {
            this.player.x = this.canvas.width - this.player.w;
            this.player.velX = 0;
        }

        // Road Scrolling
        this.roadY += this.speed * dt;
        if (this.roadY > 80) this.roadY = 0;

        // Spawning
        this.enemySpawnTimer -= dt;
        if (this.enemySpawnTimer <= 0) {
            this.spawnEnemy();
            if(Math.random() > 0.3) this.spawnCoin();
            this.enemySpawnTimer = 1.5 - (Math.min(this.speed / 2000, 1.0)); // Spawn faster as speed increases
        }

        // Update Enemies
        for (let i = this.enemies.length - 1; i >= 0; i--) {
            let e = this.enemies[i];
            // Move down relative to player speed
            e.y += (this.speed - e.speed + 150) * dt; 

            // Collision
            if (this.checkCollision(this.player, e)) {
                this.createParticles(this.player.x + this.player.w/2, this.player.y + this.player.h/2, '#e74c3c', 20);
                this.gameOver();
            }

            // Remove if off screen
            if (e.y > this.canvas.height) {
                this.enemies.splice(i, 1);
            }
        }

        // Update Coins
        for (let i = this.coins.length - 1; i >= 0; i--) {
            let c = this.coins[i];
            c.y += this.speed * dt;

            // Collision
            if (!c.collected && this.checkCollision(this.player, c)) {
                c.collected = true;
                this.coinsCollectedRun++;
                this.score += 50;
                this.coins.splice(i, 1);
                continue;
            }

            if (c.y > this.canvas.height) {
                this.coins.splice(i, 1);
            }
        }

        // Update Particles
        for (let i = this.particles.length - 1; i >= 0; i--) {
            let p = this.particles[i];
            p.x += p.vx;
            p.y += p.vy;
            p.life -= dt * 2;
            if (p.life <= 0) this.particles.splice(i, 1);
        }

        // UI Updates
        document.getElementById('score-hud').innerText = `SCORE: ${Math.floor(this.score)}`;
        document.getElementById('speed-hud').innerText = `${Math.floor(this.speed / 10)} KM/H`;
    }

    checkCollision(a, b) {
        return (
            a.x < b.x + b.w &&
            a.x + a.w > b.x &&
            a.y < b.y + b.h &&
            a.y + a.h > b.y
        );
    }

    draw() {
        // Clear
        this.ctx.fillStyle = '#34495e'; // Grass color
        this.ctx.fillRect(0, 0, this.canvas.width, this.canvas.height);

        // Draw Road
        this.ctx.fillStyle = '#2c3e50';
        const roadX = 0;
        const roadW = this.canvas.width;
        this.ctx.fillRect(roadX, 0, roadW, this.canvas.height);

        // Lane Markers
        this.ctx.fillStyle = '#ecf0f1';
        this.ctx.globalAlpha = 0.5;
        for (let i = 1; i < this.laneCount; i++) {
            let laneX = i * this.laneWidth;
            for (let j = -1; j < 10; j++) {
                let dashY = (j * 100) + (this.roadY % 100);
                this.ctx.fillRect(laneX - 2, dashY, 4, 40);
            }
        }
        this.ctx.globalAlpha = 1.0;

        // Draw Player
        this.drawCar(this.player.x, this.player.y, this.player.w, this.player.h, this.playerData.color, true);

        // Draw Enemies
        this.enemies.forEach(e => {
            this.drawCar(e.x, e.y, e.w, e.h, e.color, false);
        });

        // Draw Coins
        this.coins.forEach(c => {
            this.ctx.fillStyle = '#f1c40f';
            this.ctx.beginPath();
            this.ctx.arc(c.x + c.w/2, c.y + c.h/2, c.w/2, 0, Math.PI * 2);
            this.ctx.fill();
            
            // Shine
            this.ctx.fillStyle = '#fff';
            this.ctx.beginPath();
            this.ctx.arc(c.x + c.w/2 - 5, c.y + c.h/2 - 5, 4, 0, Math.PI * 2);
            this.ctx.fill();
        });

        // Draw Particles
        this.particles.forEach(p => {
            this.ctx.fillStyle = p.color;
            this.ctx.globalAlpha = p.life;
            this.ctx.fillRect(p.x, p.y, 4, 4);
        });
        this.ctx.globalAlpha = 1.0;
    }

    drawCar(x, y, w, h, color, isPlayer) {
        // Shadow
        this.ctx.fillStyle = 'rgba(0,0,0,0.4)';
        this.ctx.fillRect(x + 5, y + 5, w, h);

        // Body
        this.ctx.fillStyle = color;
        this.ctx.fillRect(x, y, w, h);

        // Roof
        this.ctx.fillStyle = 'rgba(0,0,0,0.2)';
        this.ctx.fillRect(x + 5, y + 10, w - 10, h - 20);

        // Windshield
        this.ctx.fillStyle = '#3498db';
        this.ctx.fillRect(x + 7, y + 15, w - 14, 10); // Front
        this.ctx.fillRect(x + 7, y + h - 20, w - 14, 8); // Rear

        // Lights
        if (isPlayer) {
            // Headlights
            this.ctx.fillStyle = '#f1c40f';
            this.ctx.fillRect(x + 2, y + 2, 8, 5);
            this.ctx.fillRect(x + w - 10, y + 2, 8, 5);
            
            // Taillights
            this.ctx.fillStyle = '#c0392b';
            this.ctx.fillRect(x + 2, y + h - 5, 6, 5);
            this.ctx.fillRect(x + w - 8, y + h - 5, 6, 5);
        } else {
             // Enemy Tail Lights (facing player)
            this.ctx.fillStyle = '#c0392b';
            this.ctx.fillRect(x + 2, y + h - 5, 6, 5);
            this.ctx.fillRect(x + w - 8, y + h - 5, 6, 5);
        }
    }

    loop(timestamp) {
        let dt = (timestamp - this.lastTime) / 1000;
        if (dt > 0.1) dt = 0.1; // Cap dt for lag prevention
        this.lastTime = timestamp;

        this.update(dt);
        this.draw();

        requestAnimationFrame((t) => this.loop(t));
    }
}

// Init
const game = new Game();

</script>
</body>
</html>

