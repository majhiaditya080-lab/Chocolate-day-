# Chocolate-day-
<!DOCTYPE JANKI HAPPY CHOCOLATE DAY>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Chocolate Day | Dark Romance 🍫</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&display=swap');
        body { background: #1a0f0f; color: #f3e5f5; font-family: 'Poppins', sans-serif; overflow: hidden; touch-action: none; }
        
        /* Maze Styles */
        .maze-container { display: grid; grid-template-columns: repeat(10, 1fr); gap: 1px; width: 90vw; max-width: 350px; background: #3d2525; border: 3px solid #b35d5d; margin: 10px auto; }
        .cell { aspect-ratio: 1/1; display: flex; align-items: center; justify-center; font-size: 1.2rem; background: #2b1b1b; position: relative; }
        .wall { background: #5d4037; box-shadow: inset 0 0 10px #000; }
        .player { font-size: 1.5rem; z-index: 10; transition: all 0.1s; }
        
        /* Controls */
        .d-pad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; width: 180px; margin: 20px auto; }
        .control-btn { background: #ff4d6d; color: white; padding: 15px; border-radius: 15px; text-align: center; font-weight: bold; box-shadow: 0 4px #a02030; active: transform: translateY(4px); active: box-shadow: 0 0 #a02030; }

        /* Popups */
        .popup { position: fixed; inset: 0; background: rgba(0,0,0,0.95); z-index: 100; display: none; flex-direction: column; align-items: center; justify-content: center; padding: 20px; text-align: center; }
        .glitch { font-size: 2rem; color: #ff0000; font-weight: bold; text-shadow: 2px 2px #00ffff; animation: glitch-anim 0.2s infinite; }
        @keyframes glitch-anim { 0% { transform: translate(2px, 2px); } 50% { transform: translate(-2px, -2px); } 100% { transform: translate(0); } }
    </style>
</head>
<body>

    <div class="pt-6 text-center">
        <h1 class="text-xl font-bold text-pink-500">Happy Chocolate Day, My Love 🍫</h1>
        <div class="text-2xl font-mono mt-2">Points: <span id="score" class="text-yellow-400">0</span>/1500</div>
    </div>

    <div id="maze" class="maze-container"></div>

    <div class="d-pad">
        <div></div><div class="control-btn" onclick="move('up')">UP</div><div></div>
        <div class="control-btn" onclick="move('left')">LEFT</div>
        <div class="control-btn" onclick="move('down')">DOWN</div>
        <div class="control-btn" onclick="move('right')">RIGHT</div>
    </div>

    <div id="itemPopup" class="popup">
        <div id="gifBox" class="text-8xl mb-4 animate-bounce">🎁</div>
        <h2 id="itemName" class="text-2xl font-bold text-pink-400"></h2>
        <p id="itemPoints" class="text-lg text-white"></p>
        <p class="mt-4 italic text-gray-400">"Adding this to our special night..."</p>
    </div>

    <div id="storyPopup" class="popup">
        <div id="storyEmoji" class="text-7xl mb-4">🐕</div>
        <p id="storyText" class="text-xl leading-relaxed mb-6"></p>
        <button onclick="closeStory()" class="bg-pink-600 px-10 py-3 rounded-full font-bold">I'M COMING!</button>
    </div>

    <div id="finalScene" class="popup">
        <h2 class="text-4xl font-['Dancing_Script'] text-pink-500 mb-6">"Shhh... Bas Main Aur Tum" 🔥</h2>
        <p class="text-xl italic leading-relaxed mb-6">
            "Chocolate se bhi zyada dark humari chahat hogi. <br>
            Aaj raat sirf tumhari saansein aur meri dhadkan sunayi degi."
        </p>
        <div class="glitch my-6">SYSTEM ERROR</div>
        <p class="text-white">BE READY FOR TEDDY DAY... 🧸</p>
        <div id="countdown" class="text-4xl font-mono text-pink-400 mt-4">00:00:00</div>
    </div>

    <script>
        const mazeData = [
            [0,0,1,0,0,0,1,0,0,0],
            [1,0,1,0,1,0,1,1,1,0],
            [0,0,0,0,1,0,0,0,0,0],
            [0,1,1,1,1,1,1,1,0,1],
            [0,0,0,0,0,0,0,1,0,0],
            [1,1,0,1,1,1,0,1,1,0],
            [0,0,0,0,0,1,0,0,0,0],
            [0,1,1,1,0,1,1,1,0,1],
            [0,1,0,0,0,0,0,0,0,0],
            [0,0,0,1,1,1,0,1,1,2] // 2 = Home
        ];

        const items = [
            { name: "Lindt Dark Chocolate", pts: 250, icon: "🍫", x: 1, y: 0 },
            { name: "Chocolate Condom", pts: 100, icon: "🍓", x: 9, y: 0, type: 'pro' },
            { name: "Massage Oil", pts: 200, icon: "🧴", x: 3, y: 2 },
            { name: "B-lunt Shampoo", pts: 100, icon: "🧼", x: 8, y: 2 },
            { name: "Dotted Condom", pts: 0, icon: "💎", x: 0, y: 4 },
            { name: "Godiva Expensive Chocolate", pts: 250, icon: "🍩", x: 6, y: 4 },
            { name: "Special Condom", pts: 250, icon: "📦", x: 2, y: 8, type: 'pro' },
            { name: "Pizza Food", pts: 100, icon: "🍕", x: 5, y: 8 },
            { name: "Dark Silk", pts: 250, icon: "🍫", x: 0, y: 9 }
        ];

        let playerPos = { x: 0, y: 0 };
        let score = 0;
        let hasProtection = false;

        function initMaze() {
            const mazeEl = document.getElementById('maze');
            for(let y=0; y<10; y++) {
                for(let x=0; x<10; x++) {
                    const cell = document.createElement('div');
                    cell.className = `cell ${mazeData[y][x] === 1 ? 'wall' : ''}`;
                    cell.id = `cell-${x}-${y}`;
                    if(mazeData[y][x] === 2) cell.innerText = "🏠";
                    mazeEl.appendChild(cell);
                }
            }
            updatePlayer();
            renderItems();
        }

        function renderItems() {
            items.forEach(item => {
                const cell = document.getElementById(`cell-${item.x}-${item.y}`);
                cell.innerText = item.icon;
            });
        }

        function updatePlayer() {
            document.querySelectorAll('.player').forEach(p => p.remove());
            const cell = document.getElementById(`cell-${playerPos.x}-${playerPos.y}`);
            const p = document.createElement('div');
            p.className = 'player';
            p.innerText = "🚶‍♀️";
            cell.appendChild(p);
        }

        function move(dir) {
            let next = { ...playerPos };
            if(dir === 'up') next.y--;
            if(dir === 'down') next.y++;
            if(dir === 'left') next.x--;
            if(dir === 'right') next.x++;

            if(next.x >= 0 && next.x < 10 && next.y >= 0 && next.y < 10 && mazeData[next.y][next.x] !== 1) {
                playerPos = next;
                updatePlayer();
                checkItem();
                if(mazeData[playerPos.y][playerPos.x] === 2) checkFinish();
            }
        }

        function checkItem() {
            items.forEach((item, index) => {
                if(!item.collected && item.x === playerPos.x && item.y === playerPos.y) {
                    item.collected = true;
                    score += item.pts;
                    if(item.type === 'pro' && item.pts > 0) hasProtection = true;
                    document.getElementById('score').innerText = score;
                    showItemPopup(item);
                }
            });
        }

        function showItemPopup(item) {
            const p = document.getElementById('itemPopup');
            document.getElementById('itemName').innerText = item.name;
            document.getElementById('itemPoints').innerText = `+${item.pts} Points Added to Cart`;
            document.getElementById('gifBox').innerText = item.icon;
            p.style.display = 'flex';
            setTimeout(() => p.style.display = 'none', 3000);
        }

        function checkFinish() {
            const s = document.getElementById('storyPopup');
            const t = document.getElementById('storyText');
            const e = document.getElementById('storyEmoji');

            if(score < 1500) {
                e.innerText = "🛒";
                t.innerText = "The door is locked! Aditya is waiting for a feast. Go back and collect at least 1500 points worth of dark chocolate and supplies!";
                s.style.display = 'flex';
            } else if (!hasProtection) {
                e.innerText = "🐕💨";
                t.innerText = "Suddenly a wild dog appears and attacks! You forgot the protection! Aditya jumps in with a powerful kick and saves you from the dog. But he says: 'Babe, go back and get the special condoms first!'";
                s.style.display = 'flex';
            } else {
                e.innerText = "💋";
                t.innerText = "Aditya opens the door, pulls you inside, and locks it. Everything is ready. Happy Chocolate Day...";
                s.style.display = 'flex';
                document.querySelector('#storyPopup button').onclick = () => {
                    s.style.display = 'none';
                    showFinal();
                };
            }
        }

        function closeStory() { document.getElementById('storyPopup').style.display = 'none'; }

        function showFinal() {
            document.getElementById('finalScene').style.display = 'flex';
            startCountdown();
        }

        function startCountdown() {
            const target = new Date('February 10, 2026 00:00:00').getTime();
            setInterval(() => {
                const now = new Date().getTime();
                const diff = target - now;
                const d = Math.floor(diff / (1000 * 60 * 60 * 24));
                const h = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                const s = Math.floor((diff % (1000 * 60)) / 1000);
                document.getElementById('countdown').innerText = `${d}d ${h}h ${m}m ${s}s`;
            }, 1000);
        }

        initMaze();
    </script>
</body>
</html>
