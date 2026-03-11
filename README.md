<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Neon Vector Arcade</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { margin: 0; overflow: hidden; background-color: #050505; font-family: sans-serif; touch-action: none; }
        canvas { display: block; }
        #ui-overlay { position: absolute; top: 20px; left: 20px; color: #00f2ff; pointer-events: none; text-shadow: 0 0 10px #00f2ff; z-index: 5; }
        #menu-overlay { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; background: rgba(0, 0, 0, 0.9); color: white; z-index: 10; padding: 20px; }
        .neon-button { background: transparent; border: 2px solid #00f2ff; color: #00f2ff; padding: 10px 25px; font-size: 1.2rem; text-transform: uppercase; cursor: pointer; transition: all 0.3s; box-shadow: 0 0 15px rgba(0, 242, 255, 0.3); border-radius: 8px; margin-top: 15px; pointer-events: auto; }
        .neon-button:hover { background: #00f2ff; color: black; box-shadow: 0 0 30px #00f2ff; }
        .leaderboard-container { margin-top: 25px; width: 100%; max-width: 300px; background: rgba(255, 255, 255, 0.05); border-radius: 12px; padding: 15px; border: 1px solid rgba(0, 242, 255, 0.2); }
        .leaderboard-row { display: flex; justify-content: space-between; padding: 4px 0; border-bottom: 1px solid rgba(255, 255, 255, 0.05); font-size: 0.9rem; }
        .hidden { display: none !important; }
        #name-modal { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; background: rgba(0,0,0,0.8); z-index: 20; }
    </style>
</head>
<body>

    <div id="ui-overlay">
        <div class="text-2xl font-bold">SCORE: <span id="score-val">0</span></div>
        <div class="text-sm opacity-70">HIGH SCORE: <span id="high-score-val">0</span></div>
        <div id="speed-indicator" class="text-xs text-pink-500 mt-1 font-mono uppercase tracking-widest">Speed: 1.0x</div>
    </div>

    <div id="name-modal" class="hidden">
        <div class="bg-gray-900 border-2 border-cyan-400 p-8 rounded-xl flex flex-col items-center">
            <h2 class="text-2xl text-cyan-400 mb-4 font-bold">NEW HIGH SCORE!</h2>
            <input type="text" id="player-name" maxlength="10" placeholder="Your Name" class="bg-black border border-gray-600 text-white p-2 rounded mb-4 text-center outline-none focus:border-cyan-400">
            <button id="save-score-btn" class="neon-button">Save & Close</button>
        </div>
    </div>

    <div id="menu-overlay">
        <h1 class="text-5xl md:text-6xl font-black italic tracking-tighter mb-2 text-cyan-400 drop-shadow-[0_0_15px_rgba(34,211,238,0.8)]">NEON VECTOR</h1>
        <div id="final-score" class="text-xl mb-2 hidden text-pink-500 font-bold">Final Score: <span id="last-score">0</span></div>
        <button id="start-btn" class="neon-button">Start Game</button>
        <div class="leaderboard-container">
            <h3 class="text-center text-cyan-400 font-bold mb-3 uppercase tracking-widest text-sm">Top Vectors</h3>
            <div id="leaderboard-list">
                <div class="text-center text-gray-500 text-xs italic py-2">Loading scores...</div>
            </div>
        </div>
        <p class="mt-6 text-[10px] text-gray-500 uppercase tracking-widest">Move mouse or drag to play</p>
    </div>

    <canvas id="gameCanvas"></canvas>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getFirestore, collection, onSnapshot, addDoc, serverTimestamp, doc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";

        // Environment variables
        const firebaseConfig = JSON.parse(__firebase_config);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        
        const publicCollectionPath = ['artifacts', appId, 'public', 'data', 'leaderboard'];

        let user = null;
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score-val');
        const highScoreEl = document.getElementById('high-score-val');
        const speedEl = document.getElementById('speed-indicator');
        const menuOverlay = document.getElementById('menu-overlay');
        const startBtn = document.getElementById('start-btn');
        const finalScoreEl = document.getElementById('final-score');
        const lastScoreVal = document.getElementById('last-score');
        const leaderboardList = document.getElementById('leaderboard-list');
        const nameModal = document.getElementById('name-modal');
        const playerNameInput = document.getElementById('player-name');
        const saveScoreBtn = document.getElementById('save-score-btn');

        let gameActive = false;
        let score = 0;
        let highScore = 0;
        let enemySpeedMultiplier = 1.0;
        let particles = [];
        let enemies = [];
        let powerups = [];
        const player = { x: 0, y: 0, radius: 8, targetX: 0, targetY: 0, color: '#00f2ff', trail: [] };

        const initAuth = async () => {
            try {
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }
            } catch (err) {
                console.error("Auth Error", err);
            }
        };

        onAuthStateChanged(auth, (u) => {
            user = u;
            if (user) syncLeaderboard();
        });

        initAuth();

        function syncLeaderboard() {
            if (!user) return;
            const scoresRef = collection(db, ...publicCollectionPath);
            onSnapshot(scoresRef, (snapshot) => {
                const allScores = [];
                snapshot.forEach(doc => allScores.push(doc.data()));
                const sorted = allScores.sort((a, b) => b.score - a.score).slice(0, 5);
                leaderboardList.innerHTML = '';
                if (sorted.length === 0) {
                    leaderboardList.innerHTML = '<div class="text-center text-gray-500 text-xs py-2">No scores yet!</div>';
                }
                sorted.forEach((entry, index) => {
                    const row = document.createElement('div');
                    row.className = 'leaderboard-row';
                    row.innerHTML = `<span>#${index+1} ${entry.name}</span><span class="text-cyan-400 font-mono">${entry.score}</span>`;
                    leaderboardList.appendChild(row);
                });
            }, (err) => console.error("Leaderboard Error", err));
        }

        async function submitScore(name, finalScore) {
            if (!user) return;
            try {
                const scoresRef = collection(db, ...publicCollectionPath);
                await addDoc(scoresRef, {
                    name: name || "Vector",
                    score: finalScore,
                    timestamp: serverTimestamp(),
                    userId: user.uid
                });
            } catch (err) { console.error("Save Error", err); }
        }

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            player.x = canvas.width / 2;
            player.y = canvas.height / 2;
        }
        window.addEventListener('resize', resize);
        resize();

        const handleMove = (e) => {
            if (!gameActive) return;
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            player.targetX = clientX;
            player.targetY = clientY;
        };
        window.addEventListener('mousemove', handleMove);
        window.addEventListener('touchmove', handleMove);

        class Particle {
            constructor(x, y, color) {
                this.x = x; this.y = y; this.color = color;
                this.vx = (Math.random()-0.5)*6; this.vy = (Math.random()-0.5)*6;
                this.life = 1.0; this.decay = 0.02;
            }
            update() { this.x += this.vx; this.y += this.vy; this.life -= this.decay; }
            draw() { ctx.globalAlpha = this.life; ctx.fillStyle = this.color; ctx.beginPath(); ctx.arc(this.x, this.y, 2, 0, Math.PI*2); ctx.fill(); ctx.globalAlpha = 1; }
        }

        class Enemy {
            constructor() {
                this.radius = 15;
                const side = Math.floor(Math.random()*4);
                if(side==0){this.x=Math.random()*canvas.width; this.y=-20;}
                else if(side==1){this.x=canvas.width+20; this.y=Math.random()*canvas.height;}
                else if(side==2){this.x=Math.random()*canvas.width; this.y=canvas.height+20;}
                else {this.x=-20; this.y=Math.random()*canvas.height;}
                const angle = Math.atan2(player.y-this.y, player.x-this.x);
                // Base speed increases with score, but now also multiplied by the Speed Multiplier
                const baseSpeed = 3 + (score/2000);
                const finalSpeed = baseSpeed * enemySpeedMultiplier;
                this.vx = Math.cos(angle)*finalSpeed; this.vy = Math.sin(angle)*finalSpeed;
            }
            update() { this.x += this.vx; this.y += this.vy; }
            draw() { 
                ctx.strokeStyle = '#ff3366'; 
                ctx.lineWidth = 2; 
                ctx.shadowBlur = 10;
                ctx.shadowColor = '#ff3366';
                ctx.strokeRect(this.x-10, this.y-10, 20, 20); 
                ctx.shadowBlur = 0;
            }
        }

        class PowerUp {
            constructor() {
                this.x = Math.random() * (canvas.width - 100) + 50;
                this.y = Math.random() * (canvas.height - 100) + 50;
                this.radius = 8;
                this.pulse = 0;
            }
            draw() {
                this.pulse += 0.05;
                const s = 1 + Math.sin(this.pulse) * 0.3;
                ctx.shadowBlur = 15;
                ctx.shadowColor = '#ffffff';
                ctx.fillStyle = '#ffffff';
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius * s, 0, Math.PI * 2);
                ctx.fill();
                ctx.shadowBlur = 0;
            }
        }

        function spawnEnemy() {
            if (!gameActive) return;
            enemies.push(new Enemy());
            // Enemies spawn faster as the Speed Multiplier increases
            const spawnRate = Math.max(100, (1000 - (score/15)) / enemySpeedMultiplier);
            setTimeout(spawnEnemy, spawnRate);
        }

        function startGame() {
            score = 0; scoreEl.innerText = 0;
            enemySpeedMultiplier = 1.0;
            speedEl.innerText = `Speed: ${enemySpeedMultiplier.toFixed(1)}x`;
            enemies = []; particles = []; powerups = [];
            gameActive = true;
            menuOverlay.classList.add('hidden');
            powerups.push(new PowerUp());
            spawnEnemy();
        }

        function gameOver() {
            gameActive = false;
            lastScoreVal.innerText = score;
            finalScoreEl.classList.remove('hidden');
            if (score > highScore) {
                highScore = score;
                highScoreEl.innerText = score;
                nameModal.classList.remove('hidden');
            } else {
                menuOverlay.classList.remove('hidden');
            }
        }

        saveScoreBtn.onclick = () => {
            const name = playerNameInput.value.trim() || "Vector";
            submitScore(name, score);
            nameModal.classList.add('hidden');
            menuOverlay.classList.remove('hidden');
        };

        function animate() {
            ctx.fillStyle = 'rgba(5, 5, 5, 0.3)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            if (gameActive) {
                player.x += (player.targetX - player.x) * 0.1;
                player.y += (player.targetY - player.y) * 0.1;
                player.trail.push({x: player.x, y: player.y});
                if(player.trail.length > 10) player.trail.shift();
                
                ctx.beginPath(); ctx.strokeStyle = player.color;
                player.trail.forEach((p, idx) => {
                    ctx.globalAlpha = idx / player.trail.length;
                    ctx.lineTo(p.x, p.y);
                }); 
                ctx.stroke();
                ctx.globalAlpha = 1;

                ctx.fillStyle = player.color; 
                ctx.shadowBlur = 15;
                ctx.shadowColor = player.color;
                ctx.beginPath(); ctx.arc(player.x, player.y, player.radius, 0, Math.PI*2); ctx.fill();
                ctx.shadowBlur = 0;

                enemies.forEach((e, i) => {
                    e.update(); e.draw();
                    if(Math.hypot(e.x-player.x, e.y-player.y) < 25) {
                        for(let k=0; k<15; k++) particles.push(new Particle(player.x, player.y, player.color));
                        gameOver();
                    }
                    if(e.x < -100 || e.x > canvas.width+100 || e.y < -100 || e.y > canvas.height+100) {
                        enemies.splice(i, 1); score += 10; scoreEl.innerText = score;
                    }
                });

                powerups.forEach((p, i) => {
                    p.draw();
                    if (Math.hypot(p.x - player.x, p.y - player.y) < p.radius + player.radius + 5) {
                        for(let k=0; k<10; k++) particles.push(new Particle(p.x, p.y, '#ffffff'));
                        powerups.splice(i, 1);
                        
                        // Increase speed multiplier on collection
                        score += 250;
                        enemySpeedMultiplier += 0.2; 
                        
                        scoreEl.innerText = score;
                        speedEl.innerText = `Speed: ${enemySpeedMultiplier.toFixed(1)}x`;
                        
                        setTimeout(() => { if(gameActive) powerups.push(new PowerUp()); }, 3000);
                    }
                });
            }
            particles.forEach((p, i) => {
                p.update(); p.draw();
                if(p.life <= 0) particles.splice(i, 1);
            });
            requestAnimationFrame(animate);
        }
        startBtn.onclick = startGame;
        animate();
    </script>
</body>
</html>
