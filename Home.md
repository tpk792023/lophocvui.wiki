<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Lớp Học Vui Nhộn - Gọi tên học sinh bằng cách tương tác thực tế trên Camera </title>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
    
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/control_utils/control_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1646424915/hands.js" crossorigin="anonymous"></script>

    <style>
        :root {
            /* Tông màu Cute - Khu Vườn Mùa Hè */
            --primary-color: #FF9A9E; 
            --secondary-color: #FECFEF;
            --accent-color: #84fab0;
            --text-color: #555555;
            --bg-gradient: linear-gradient(120deg, #84fab0 0%, #8fd3f4 100%);
            --glass-bg: rgba(255, 255, 255, 0.65);
            --card-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.15);
        }

        body {
            font-family: 'Quicksand', sans-serif;
            background: var(--bg-gradient);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            width: 100vw; height: 100vh;
            overflow: hidden; 
            display: flex; flex-direction: column;
            user-select: none; -webkit-user-select: none;
        }

        /* --- MÀN HÌNH BẮT ĐẦU --- */
        #start-screen {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(255, 255, 255, 0.98); z-index: 1000;
            display: flex; flex-direction: column;
            justify-content: center; align-items: center;
            text-align: center; overflow-y: auto; 
        }

        .start-content {
            background: white; padding: 25px; border-radius: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1);
            max-width: 800px; width: 90%;
            border: 4px solid var(--primary-color);
        }

        .eta-footer {
            margin-top: 20px; padding-top: 15px; border-top: 1px dashed #eee;
            display: flex; flex-direction: column; align-items: center; gap: 8px;
        }

        .eta-link {
            display: inline-block; color: #d35400; background: #ffeaa7;
            padding: 10px 20px; border-radius: 25px; text-decoration: none;
            font-weight: 800; font-size: 16px;
            box-shadow: 0 4px 10px rgba(211, 84, 0, 0.2); border: 2px solid #fdcb6e;
            animation: gentle-shake 3s infinite ease-in-out; transition: all 0.2s;
        }
        .eta-link:hover { transform: scale(1.05); background: #fdcb6e; color: #fff; }

        @keyframes gentle-shake {
            0%, 100% { transform: rotate(0deg); } 2% { transform: rotate(-2deg); }
            4% { transform: rotate(2deg); } 6% { transform: rotate(-2deg); } 8% { transform: rotate(0deg); }
        }

        .input-row { display: flex; gap: 20px; width: 100%; margin: 15px 0; text-align: left; }
        .input-group { flex: 1; display: flex; flex-direction: column; }
        .input-group label { font-weight: 700; color: var(--primary-color); margin-bottom: 8px; font-size: 16px; }
        .start-textarea {
            width: 100%; height: 150px; border: 2px dashed #8fd3f4; border-radius: 15px; padding: 15px;
            font-family: 'Quicksand', sans-serif; font-size: 14px; box-sizing: border-box; background: #f9ffff; color: #555; resize: none;
            user-select: text; -webkit-user-select: text;
        }
        .start-textarea:focus { outline: none; border-color: var(--primary-color); }

        @media (max-width: 600px) {
            .input-row { flex-direction: column; }
            .start-textarea { height: 100px; }
            .eta-link { font-size: 14px; padding: 8px 15px; }
            .start-content { padding: 20px; width: 95%; }
        }

        .cute-btn {
            background: linear-gradient(to right, #ff9a9e 0%, #fecfef 99%, #fecfef 100%);
            border: none; padding: 12px 40px; font-size: 20px; color: white;
            border-radius: 50px; cursor: pointer;
            box-shadow: 0 10px 20px rgba(255, 154, 158, 0.4);
            font-weight: 700; transition: transform 0.2s; margin-top: 10px; white-space: nowrap;
        }
        .cute-btn:active { transform: scale(0.95); }

        /* --- BỐ CỤC CHÍNH --- */
        .main-container {
            display: grid; width: 100%; height: 100%; padding: 15px; box-sizing: border-box; gap: 15px;
            grid-template-columns: 1fr 300px;
            grid-template-rows: 110px 1fr 70px; 
            grid-template-areas: "top top" "cam list" "bot bot";
            flex: 1; 
        }

        @media (max-width: 768px) {
            .main-container {
                grid-template-columns: 1fr;
                grid-template-rows: 80px 1fr auto 0px; 
                grid-template-areas: "top" "cam" "bot" "list";
                gap: 10px; padding: 10px;
                display: flex; flex-direction: column;
            }
            .sidebar { flex-grow: 0; height: 0; min-height: 0; overflow: hidden; padding: 0 !important; border: none !important; margin: 0 !important;}
        }

        .top-bar {
            grid-area: top; background: var(--glass-bg); border-radius: 20px;
            display: flex; align-items: center; backdrop-filter: blur(8px);
            border: 2px solid white; overflow: hidden; position: relative;
            box-shadow: var(--card-shadow); min-height: 80px;
        }

        .animal-carousel {
            display: flex; gap: 15px; transition: transform 0.1s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            align-items: center; position: absolute; left: 50%; padding-left: 0; 
        }

        .animal-avatar {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            position: relative; transition: all 0.3s; min-width: 80px; padding: 8px;
            opacity: 0.5; transform: scale(0.85); background: white;
            border-radius: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }
        .animal-avatar.active-card {
            opacity: 1; transform: scale(1.15); background: #fff;
            box-shadow: 0 5px 15px rgba(132, 250, 176, 0.6); z-index: 10;
            border: 3px solid var(--accent-color);
        }
        .animal-emoji { font-size: 35px; }
        .animal-name-tag {
            font-size: 14px; background: var(--primary-color); padding: 3px 10px;
            border-radius: 10px; color: #fff; margin-top: 5px; font-weight: 700; white-space: nowrap;
        }

        .camera-stage {
            grid-area: cam; position: relative; background: #000;
            border-radius: 25px; overflow: hidden;
            box-shadow: var(--card-shadow); border: 4px solid white;
            display: flex; justify-content: center; align-items: center;
            width: 100%; height: 100%;
            min-height: 400px;
        }
        @media (max-width: 768px) { .camera-stage { min-height: 50vh; } }

        /* Video ẩn đi, chỉ hiện Canvas để vẽ đè lên */
        .input_video { display: none; }
        
        canvas {
            position: absolute; width: 100%; height: 100%; object-fit: cover; transform: scaleX(-1);
        }

        #winner-overlay {
            position: absolute; top: 50%; left: 50%; width: 90%;
            transform: translate(-50%, -50%) scale(0); text-align: center;
            pointer-events: none; transition: transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            z-index: 50; display: flex; flex-direction: column; align-items: center;
        }
        #winner-overlay.show { transform: translate(-50%, -50%) scale(1); }
        .winner-animal { font-size: 100px; animation: bounce-happy 2s infinite; }
        .winner-name {
            font-size: 40px; font-weight: 800; color: #555; background: white;
            padding: 10px 30px; border-radius: 50px; margin-top: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1); border: 4px solid var(--primary-color);
            word-break: keep-all; 
        }
        .winner-question {
            margin-top: 20px; background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
            color: white; padding: 15px 20px; border-radius: 20px; font-size: 22px; font-weight: 700;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1); border: 4px solid white;
            animation: popIn 0.5s 0.3s backwards;
        }

        .sidebar {
            grid-area: list; background: rgba(255,255,255,0.85);
            border-radius: 25px; padding: 15px; border: 2px solid white;
            display: flex; flex-direction: column; box-shadow: var(--card-shadow);
            overflow: hidden;
        }
        .star-list { list-style: none; padding: 0; margin: 0; overflow-y: auto; flex-grow: 1; }
        .star-item {
            background: white; margin-bottom: 8px; padding: 10px; border-radius: 12px;
            display: flex; align-items: center; justify-content: space-between;
            font-weight: bold; color: #555; box-shadow: 0 2px 5px rgba(0,0,0,0.05); font-size: 14px;
        }

        .bottom-bar {
            grid-area: bot; display: flex; justify-content: space-between; align-items: center;
            background: white; border-radius: 50px; padding: 5px 20px;
            font-size: 16px; color: #555; box-shadow: var(--card-shadow); height: 60px;
        }
        .controls-group button {
            background: #f0f0f0; border: none; color: #555;
            border-radius: 50%; width: 45px; height: 45px;
            cursor: pointer; font-size: 20px; margin-left: 8px; transition: all 0.2s;
        }
        .controls-group button:hover { background: var(--secondary-color); color: white; }

        #settings-modal {
            display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(255,255,255,0.95); z-index: 2000;
            justify-content: center; align-items: center;
        }
        .modal-content {
            background: white; padding: 20px; border-radius: 25px;
            width: 90%; max-width: 700px; border: 3px solid var(--accent-color);
            display: flex; flex-direction: column; gap: 15px; height: 85vh; 
            box-shadow: 0 20px 50px rgba(0,0,0,0.1);
        }
        .settings-container { display: flex; gap: 15px; flex: 1; overflow: hidden; }
        @media (max-width: 600px) { .settings-container { flex-direction: column; overflow-y: auto; } }
        .settings-col { flex: 1; display: flex; flex-direction: column; }
        .settings-col h3 { margin: 0 0 5px 0; color: var(--primary-color); font-size: 18px; }
        textarea {
            flex-grow: 1; margin: 0; background: #f9ffff; color: #555;
            border: 2px solid #eee; padding: 10px; border-radius: 15px; resize: none;
            font-size: 14px; font-family: 'Quicksand'; min-height: 150px;
            user-select: text; -webkit-user-select: text;
        }

        @keyframes bounce-happy { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }
        @keyframes popIn { 0% { transform: scale(0); opacity: 0; } 80% { transform: scale(1.1); opacity: 1; } 100% { transform: scale(1); opacity: 1; } }
        .indicator-arrow {
            position: absolute; top: 5px; left: 50%; transform: translateX(-50%); 
            z-index: 20; color: var(--primary-color); font-size: 24px; animation: bounce-arrow 1s infinite;
        }
        @keyframes bounce-arrow { 0%, 100% {top: 5px;} 50% {top: 10px;} }
    </style>
</head>
<body>

    <div id="start-screen">
        <div class="start-content">
            <h1 style="font-size: 32px; color: var(--primary-color); margin-bottom: 5px;">🌻 Lớp Học Vui Nhộn 🌻</h1>
            <p style="color: #888; margin-bottom: 15px; font-size: 14px;">
                Dùng ngón trỏ ☝️ để quay số!<br>
                Hỗ trợ tốt trên cả điện thoại & máy tính.
            </p>
            
            <div class="input-row">
                <div class="input-group">
                    <label for="start-student-list">📝 Danh sách lớp:</label>
                    <textarea id="start-student-list" class="start-textarea">Phước Đạt
Thanh Huệ
Đ Nhật Lê
Điểu Linh
Tuyết My
Điểu Bích
Thủy
Tuyết
Trần Thanh Tùng
Trung Hậu
Đ Quỳnh Ngân
Nhật Lê</textarea>
                </div>
                <div class="input-group">
                    <label for="start-question-list">❓ Danh sách câu hỏi:</label>
                    <textarea id="start-question-list" class="start-textarea">1 giờ có bao nhiêu phút?
1 phút có bao nhiêu giây?
1 ngày có bao nhiêu giờ?
1 thế kỷ bằng bao nhiêu năm?
2 giờ bằng bao nhiêu phút?
1 năm thường có bao nhiêu ngày?
120 phút bằng mấy giờ?
1/4 giờ là bao nhiêu phút?
3 phút 10 giây bằng bao nhiêu giây?
Tháng Hai năm nhuận có bao nhiêu ngày?
1 tuần lễ có bao nhiêu ngày?
Một năm có bao nhiêu tháng?</textarea>
                </div>
            </div>

            <button class="cute-btn" onclick="saveAndStart()">LƯU & BẮT ĐẦU ▶️</button>
            <div class="loading-text" id="loading-status" style="margin-top:10px; color:#aaa; font-weight: bold; font-size: 14px;"></div>
            
            <div class="eta-footer">
                <span style="color: #888; font-weight: 600;">❤️ Tống Phước Khải!</span>
                <a href="https://zalo.me/0832325943" target="_blank" class="eta-link">
                    🚀 Bấm để kết bạn - trao đổi - chia sẻ
                </a>
            </div>
        </div>
    </div>

    <div id="settings-modal">
        <div class="modal-content">
            <div class="settings-container">
                <div class="settings-col">
                    <h3>Danh Sách Học Sinh</h3>
                    <textarea id="student-list-input"></textarea>
                </div>
                <div class="settings-col">
                    <h3 style="color: #84fab0;">Câu Hỏi</h3>
                    <textarea id="question-list-input"></textarea>
                </div>
            </div>
            <div style="width: 100%; text-align: center;">
                 <button class="cute-btn" style="font-size: 16px; padding: 10px 30px;" onclick="saveSettings()">Đóng Cài Đặt</button>
            </div>
        </div>
    </div>

    <div class="main-container">
        <div class="top-bar">
            <div class="indicator-arrow">▼</div>
            <div class="animal-carousel" id="animal-track"></div>
        </div>

        <div class="camera-stage">
            <video class="input_video" autoplay playsinline muted></video>
            <canvas id="output_canvas"></canvas>
            <div id="winner-overlay">
                <div class="winner-animal" id="winner-animal">🦁</div>
                <div class="winner-name" id="winner-name">Tên</div>
                <div class="winner-question" id="winner-question">Câu hỏi</div>
            </div>
        </div>

        <div class="sidebar">
            <h2 style="color: var(--primary-color); text-align: center; margin-top: 0; font-size: 20px;">🏆 Bảng Vàng</h2>
            <ul class="star-list" id="star-list"></ul>
        </div>

        <div class="bottom-bar">
            <div id="status-text" style="font-weight: 700; font-size: 14px;">🎥 Đợi camera...</div>
            <div class="controls-group">
                <button onclick="toggleMute()" id="mute-btn">🔊</button>
                <button onclick="openSettings()">⚙️</button>
            </div>
        </div>
    </div>

    <script>
        // --- 1. KHỞI TẠO BIẾN ---
        const ANIMALS = ['🐶', '🐱', '🐭', '🐹', '🐰', '🦊', '🐻', '🐼', '🐨', '🐯', '🦁', '🐮', '🐷', '🐸', '🐵', '🐔', '🐧', '🐤', '🦄', '🐝'];
        let students = [];
        let questions = [];
        let recentWinners = [];
        
        let isSpinning = false;
        let isShowingResult = false;
        let spinTimer = null;
        let spinIndex = 0;
        let candidatesForSpin = [];
        let missingHandFrames = 0;
        let magicParticles = [];

        // Smooth Wand Position
        let wandX = 0;
        let wandY = 0;

        // Audio
        let audioCtx;
        let isMuted = false;
        let bgmInterval = null;
        let bgmNoteIndex = 0;

        // Elements
        const videoElement = document.querySelector('.input_video');
        const canvasElement = document.getElementById('output_canvas');
        const canvasCtx = canvasElement.getContext('2d');
        const statusText = document.getElementById('status-text');
        const winnerOverlay = document.getElementById('winner-overlay');
        const track = document.getElementById('animal-track');

        // --- 2. XỬ LÝ ÂM THANH ---
        function initAudio() {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            audioCtx = new AudioContext();
        }

        function playTone(freq, type, duration, vol=0.1) {
            if (!audioCtx || isMuted || !freq) return;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
            gain.gain.setValueAtTime(0, audioCtx.currentTime);
            gain.gain.linearRampToValueAtTime(vol, audioCtx.currentTime + 0.05);
            gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + duration);
        }

        const melody = [523.25, 659.25, 783.99, 1046.50, 783.99, 659.25, 523.25, null]; 
        function startBGM() {
            if (bgmInterval) return;
            bgmInterval = setInterval(() => {
                if (isMuted) return;
                const note = melody[bgmNoteIndex];
                if (note) playTone(note, 'sine', 0.2, 0.03); 
                bgmNoteIndex = (bgmNoteIndex + 1) % melody.length;
            }, 400);
        }

        function toggleMute() {
            isMuted = !isMuted;
            document.getElementById('mute-btn').innerText = isMuted ? '🔇' : '🔊';
            if (isMuted && audioCtx) audioCtx.suspend();
            else if (audioCtx) audioCtx.resume();
        }

        function sfxSpin() { playTone(800, 'triangle', 0.05, 0.02); }
        function sfxWin() { 
            [523, 659, 784, 1046, 1318].forEach((f, i) => setTimeout(() => playTone(f, 'sine', 0.5, 0.1), i*100));
        }

        // --- 3. LOGIC APP ---
        function getListFromElement(id) {
            const raw = document.getElementById(id).value;
            return raw.split('\n').map(s => s.trim()).filter(s => s.length > 0);
        }

        function saveAndStart() {
            students = getListFromElement('start-student-list');
            document.getElementById('student-list-input').value = document.getElementById('start-student-list').value;
            questions = getListFromElement('start-question-list');
            document.getElementById('question-list-input').value = document.getElementById('start-question-list').value;

            if (students.length === 0) { alert("Vui lòng nhập ít nhất một học sinh!"); return; }
            startApp();
        }

        function saveSettings() {
            students = getListFromElement('student-list-input');
            questions = getListFromElement('question-list-input');
            document.getElementById('start-student-list').value = document.getElementById('student-list-input').value;
            document.getElementById('start-question-list').value = document.getElementById('question-list-input').value;
            document.getElementById('settings-modal').style.display = 'none';
        }

        function updateCarouselUI() {
            track.innerHTML = '';
            const list = isSpinning ? candidatesForSpin : students;
            if(list.length === 0) return;
            list.forEach((name, i) => {
                const div = document.createElement('div');
                div.className = 'animal-avatar';
                div.id = `avatar-${i}`;
                const animal = ANIMALS[(name.charCodeAt(0) + name.length) % ANIMALS.length];
                div.innerHTML = `<div class="animal-emoji">${animal}</div><div class="animal-name-tag">${name}</div>`;
                track.appendChild(div);
            });
            centerCarousel(spinIndex);
        }

        function centerCarousel(index) {
            const activeCard = document.getElementById(`avatar-${index}`);
            if (!activeCard) return;
            Array.from(track.children).forEach(c => c.classList.remove('active-card'));
            activeCard.classList.add('active-card');
            const cardCenter = activeCard.offsetLeft + (activeCard.offsetWidth / 2);
            track.style.transform = `translateX(${-cardCenter}px)`;
        }

        function startSpinning() {
            if (students.length === 0) return;
            isSpinning = true;
            statusText.innerText = "⚡ Đang tìm người may mắn...";
            statusText.style.color = "#FF9A9E";
            let candidates = students.filter(s => !recentWinners.includes(s));
            if (candidates.length === 0) { recentWinners = []; candidates = students; }
            candidatesForSpin = candidates.sort(() => Math.random() - 0.5);
            while (candidatesForSpin.length < 15) candidatesForSpin = candidatesForSpin.concat(candidates);
            spinIndex = 0;
            updateCarouselUI();
            spinTimer = setInterval(() => {
                spinIndex = (spinIndex + 1) % candidatesForSpin.length;
                centerCarousel(spinIndex);
                sfxSpin();
            }, 80);
        }

        function stopSpinning() {
            if (!isSpinning) return;
            isSpinning = false;
            clearInterval(spinTimer);
            const winner = candidatesForSpin[spinIndex];
            recentWinners.push(winner);
            if (recentWinners.length > 5) recentWinners.shift();
            showResult(winner);
        }

        function showResult(name) {
            isShowingResult = true;
            const animal = ANIMALS[(name.charCodeAt(0) + name.length) % ANIMALS.length];
            const quest = questions.length > 0 ? questions[Math.floor(Math.random() * questions.length)] : "Chúc mừng!";
            
            document.getElementById('winner-animal').innerText = animal;
            document.getElementById('winner-name').innerText = name;
            document.getElementById('winner-question').innerText = quest;
            winnerOverlay.classList.add('show');
            statusText.innerText = `Yeah! Là bạn ${name}!`;
            sfxWin();
            const li = document.createElement('li');
            li.className = 'star-item';
            li.innerHTML = `<span>${animal} ${name}</span><span style="color:#FFD700">⭐</span>`;
            document.getElementById('star-list').prepend(li);
            setTimeout(() => {
                winnerOverlay.classList.remove('show');
                isShowingResult = false;
                statusText.innerText = "Giơ ngón trỏ ☝️ để tiếp tục!";
                statusText.style.color = "#555";
            }, 5000);
        }

        // --- 4. HIỆU ỨNG HÌNH ẢNH ---
        class Bubble {
            constructor(x, y) {
                this.x = x; this.y = y;
                this.vx = (Math.random() - 0.5) * 4;
                this.vy = (Math.random() - 1) * 4;
                this.life = 1;
                this.size = Math.random() * 8 + 4;
                this.color = `hsla(${Math.random()*60 + 20}, 100%, 75%, 0.8)`; 
            }
            update() { this.x += this.vx; this.y += this.vy; this.life -= 0.04; }
            draw(ctx) {
                ctx.globalAlpha = this.life; ctx.fillStyle = this.color;
                ctx.beginPath(); ctx.arc(this.x, this.y, this.size, 0, Math.PI*2); ctx.fill();
            }
        }

        function drawStar(ctx, cx, cy, spikes, outerRadius, innerRadius) {
            let rot = Math.PI / 2 * 3;
            let x = cx; let y = cy;
            let step = Math.PI / spikes;
            ctx.beginPath();
            ctx.moveTo(cx, cy - outerRadius);
            for (let i = 0; i < spikes; i++) {
                x = cx + Math.cos(rot) * outerRadius;
                y = cy + Math.sin(rot) * outerRadius;
                ctx.lineTo(x, y);
                rot += step;
                x = cx + Math.cos(rot) * innerRadius;
                y = cy + Math.sin(rot) * innerRadius;
                ctx.lineTo(x, y);
                rot += step;
            }
            ctx.lineTo(cx, cy - outerRadius);
            ctx.closePath();
            ctx.fillStyle = "#FFD700"; 
            ctx.shadowColor = "#FFD700";
            ctx.shadowBlur = 15;
            ctx.fill();
            ctx.shadowBlur = 0; 
        }

        // --- 5. MEDIAPIPE LOGIC (ĐÃ SỬA LỖI) ---
        function onResults(results) {
            canvasElement.width = canvasElement.clientWidth;
            canvasElement.height = canvasElement.clientHeight;
            
            canvasCtx.save();
            canvasCtx.clearRect(0, 0, canvasElement.width, canvasElement.height);

            // Vẽ ảnh từ Camera lên Canvas
            canvasCtx.drawImage(results.image, 0, 0, canvasElement.width, canvasElement.height);

            let isIndexFingerUp = false;

            if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
                const lm = results.multiHandLandmarks[0];

                const idxTip = lm[8];  const idxPip = lm[6];
                const midTip = lm[12]; const ringTip = lm[16];

                const isIdxUp = idxTip.y < idxPip.y;
                const isOthersDown = (midTip.y > idxTip.y) && (ringTip.y > idxTip.y);

                const displayWidth = canvasElement.width;
                const displayHeight = canvasElement.height;

                const targetX = idxTip.x * displayWidth;
                const targetY = idxTip.y * displayHeight;

                if (wandX === 0 && wandY === 0) { wandX = targetX; wandY = targetY; }
                wandX = wandX + (targetX - wandX) * 0.2;
                wandY = wandY + (targetY - wandY) * 0.2;

                if (isIdxUp && isOthersDown) { 
                    isIndexFingerUp = true;
                    drawStar(canvasCtx, wandX, wandY, 5, 20, 10);
                    if(Math.random() > 0.3) magicParticles.push(new Bubble(wandX, wandY));
                }
            }
            
            for (let i = magicParticles.length - 1; i >= 0; i--) {
                let p = magicParticles[i]; p.update(); p.draw(canvasCtx);
                if (p.life <= 0) magicParticles.splice(i, 1);
            }
            canvasCtx.restore();

            if (isIndexFingerUp) {
                missingHandFrames = 0;
                if (!isSpinning && !isShowingResult) startSpinning();
            } else {
                if (isSpinning) {
                    missingHandFrames++;
                    if (missingHandFrames > 15) stopSpinning();
                }
            }
        }

        // Khởi tạo Hands
        const hands = new Hands({locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1646424915/${file}`});
        hands.setOptions({ 
            maxNumHands: 1, 
            modelComplexity: 1,
            minDetectionConfidence: 0.5, 
            minTrackingConfidence: 0.5 
        });
        hands.onResults(onResults);

        // Sử dụng Camera Utils thay vì gọi thủ công
        let camera = null;

        function startApp() {
            initAudio(); startBGM();
            document.getElementById('loading-status').innerText = "Đang khởi động Camera...";
            
            if(students.length > 0) updateCarouselUI();

            // Khởi tạo Camera Utils
            if (!camera) {
                camera = new Camera(videoElement, {
                    onFrame: async () => {
                        await hands.send({image: videoElement});
                    },
                    width: 1280, // Dùng độ phân giải HD cho nhẹ
                    height: 720
                });
            }

            camera.start()
            .then(() => {
                document.getElementById('start-screen').style.display = 'none';
                statusText.innerText = "Giơ ngón trỏ ☝️ để bắt đầu!";
            })
            .catch(err => {
                alert("Không thể mở Camera. \nHãy đảm bảo bạn đang chạy trên 'https' hoặc 'localhost'.\nLỗi: " + err);
                document.getElementById('loading-status').innerText = "Lỗi: " + err;
            });
        }

        function openSettings() { document.getElementById('settings-modal').style.display = 'flex'; }

        // --- BẢO MẬT: KHÓA CHUỘT PHẢI ---
        document.addEventListener('contextmenu', event => event.preventDefault());
    </script>
</body>
</html>
