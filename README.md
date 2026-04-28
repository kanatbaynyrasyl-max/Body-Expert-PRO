# Body-Expert-PRO
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BODY-EXPERT 3.0</title>
    <style>
        :root {
            --primary: #6366f1; 
            --primary-soft: rgba(99, 102, 241, 0.15);
            --card-bg: rgba(255, 255, 255, 0.85); /* Прозрачность для эффекта стекла */
            --text: #1e293b;
        }

        body { 
            font-family: 'Inter', sans-serif; 
            /* Добавляем фоновое изображение */
            background-image: url('https://unsplash.com/photos/crescent-earth-seen-from-the-moons-surface-4mjxogx6F0s'); 
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: var(--text); 
            display: flex; 
            justify-content: center; 
            padding: 20px; 
            margin: 0;
            min-height: 100vh;
            align-items: center;
        }

        .container { 
            background: var(--card-bg); 
            backdrop-filter: blur(15px); /* Размытие фона за карточкой */
            padding: 2.5rem; 
            border-radius: 32px; 
            box-shadow: 0 25px 50px rgba(0,0,0,0.3); 
            width: 100%; 
            max-width: 480px; 
            position: relative; 
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
        
        .header h1 { 
            margin: 0 0 10px 0; 
            font-size: 2rem; 
            background: linear-gradient(90deg, #4f46e5, #9333ea); 
            -webkit-background-clip: text; 
            -webkit-text-fill-color: transparent; 
            text-align: center; 
            font-weight: 800;
        }
        
        .input-section { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin: 25px 0; }
        .full-width { grid-column: span 2; }
        
        label { display: block; font-size: 0.75rem; font-weight: 800; text-transform: uppercase; margin-bottom: 6px; color: #475569; }
        input, select { 
            width: 100%; padding: 14px; border: 2px solid rgba(0,0,0,0.05); border-radius: 14px; 
            background: rgba(255, 255, 255, 0.5); color: inherit; box-sizing: border-box; outline: none; transition: 0.3s; 
        }
        input:focus { border-color: var(--primary); background: white; }

        button { 
            width: 100%; padding: 18px; background: var(--primary); color: white; border: none; 
            border-radius: 18px; font-weight: 800; cursor: pointer; transition: 0.4s; margin-top: 10px;
            box-shadow: 0 10px 20px rgba(99, 102, 241, 0.4);
        }
        button:hover { transform: translateY(-3px); box-shadow: 0 15px 30px rgba(99, 102, 241, 0.5); }

        #result { margin-top: 30px; display: none; animation: slideUp 0.6s cubic-bezier(0.23, 1, 0.32, 1); }
        .stat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 15px; }
        .stat-item { background: var(--primary-soft); padding: 18px; border-radius: 20px; text-align: center; border: 1px solid rgba(99, 102, 241, 0.1); }
        .stat-item span { display: block; font-size: 0.8rem; font-weight: 600; opacity: 0.7; margin-bottom: 5px; }
        .stat-item b { font-size: 1.2rem; color: var(--primary); }

        .calorie-card { background: linear-gradient(135deg, #6366f1 0%, #a855f7 100%); color: white; padding: 20px; border-radius: 22px; margin-top: 15px; box-shadow: 0 10px 20px rgba(168, 85, 247, 0.2); }
        
        #emoji-rain { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1000; }
        .emoji { position: absolute; top: -50px; font-size: 2.5rem; animation: fall linear forwards; filter: drop-shadow(0 5px 10px rgba(0,0,0,0.2)); }
        
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }
        @keyframes slideUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>

<div id="emoji-rain"></div>

<div class="container">
    <div class="header">
        <h1>BODY EXPERT PRO</h1>
    </div>

    <div class="input-section">
        <div class="input-group">
            <label>Пол</label>
            <select id="gender"><option value="male">Мужской</option><option value="female">Женский</option></select>
        </div>
        <div class="input-group">
            <label>Возраст</label>
            <input type="number" id="age" placeholder="лет">
        </div>
        <div class="input-group">
            <label>Рост (см)</label>
            <input type="number" id="height" placeholder="см">
        </div>
        <div class="input-group">
            <label>Вес (кг)</label>
            <input type="number" id="weight" placeholder="кг">
        </div>
        <div class="input-group full-width">
            <label>Запястье (см) — для типа кости</label>
            <input type="number" id="wrist" placeholder="Напр: 16">
        </div>
    </div>

    <button onclick="analyzeAll()">ПОЛНЫЙ АНАЛИЗ</button>

    <div id="result">
        <div class="stat-item full-width" style="margin-bottom:12px; background: white;">
            <span id="bmi-text">ИМТ: --</span>
            <b id="bmi-status" style="font-size: 1.4rem;">Норма</b>
        </div>
        
        <div class="stat-grid">
            <div class="stat-item"><span>Тип тела</span><b id="body-type">-</b></div>
            <div class="stat-item"><span>Идеал. вес</span><b id="ideal-w">-</b></div>
        </div>

        <div class="calorie-card">
            <b>Питание:</b> <span id="calories" style="font-size: 1.3rem; font-weight: 800;">0</span> ккал/день
            <div style="font-size: 0.8rem; margin-top:8px; opacity: 0.9;">Ваш базовый метаболизм для поддержания жизни.</div>
        </div>
        
        <p id="final-tip" style="text-align: center; font-size: 0.9rem; margin-top: 20px; color: #4f46e5; font-weight: 700; background: white; padding: 10px; border-radius: 12px;"></p>
    </div>
</div>

<script>
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    function playSound(isWin) {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain); gain.connect(audioCtx.destination);
        osc.type = 'sine';
        if(isWin) {
            osc.frequency.setValueAtTime(523, audioCtx.currentTime);
            osc.frequency.exponentialRampToValueAtTime(1046, audioCtx.currentTime + 0.3);
        } else {
            osc.frequency.setValueAtTime(200, audioCtx.currentTime);
            osc.frequency.linearRampToValueAtTime(120, audioCtx.currentTime + 0.4);
        }
        gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.4);
        osc.start(); osc.stop(audioCtx.currentTime + 0.4);
    }

    function createRain(type) {
        const rain = document.getElementById('emoji-rain');
        const ems = type === 'win' ? ['🔥', '⭐', '💎', '💪', '🏆'] : ['🍎', '🥦', '💧', '🏃', '🧘'];
        for(let i=0; i<40; i++) {
            setTimeout(() => {
                const e = document.createElement('div');
                e.className = 'emoji';
                e.innerText = ems[Math.floor(Math.random()*ems.length)];
                e.style.left = Math.random()*100 + 'vw';
                e.style.animationDuration = (Math.random()*2 + 1.2)+'s';
                rain.appendChild(e);
                setTimeout(() => e.remove(), 3000);
            }, i*60);
        }
    }

    function analyzeAll() {
        const g = document.getElementById('gender').value;
        const a = parseFloat(document.getElementById('age').value);
        const h = parseFloat(document.getElementById('height').value);
        const w = parseFloat(document.getElementById('weight').value);
        const wr = parseFloat(document.getElementById('wrist').value) || 16;

        if(!a || !h || !w) return alert("Пожалуйста, заполните все данные!");

        const bmi = (w / ((h/100)**2)).toFixed(1);
        const isNorm = bmi >= 18.5 && bmi < 25;
        
        let type = g === 'male' ? (wr < 18 ? "Астеник" : wr <= 20 ? "Нормостеник" : "Гиперстеник") : (wr < 15 ? "Астеник" : wr <= 17 ? "Нормостеник" : "Гиперстеник");
        const cal = (10 * w) + (6.25 * h) - (5 * a) + (g === 'male' ? 5 : -161);
        let ideal = (h - 100) * (type === "Астеник" ? 0.9 : type === "Гиперстеник" ? 1.1 : 1);

        document.getElementById('bmi-text').innerText = `Ваш ИМТ: ${bmi}`;
        document.getElementById('bmi-status').innerText = isNorm ? "ОТЛИЧНАЯ ФОРМА!" : "ЕСТЬ К ЧЕМУ СТРЕМИТЬСЯ";
        document.getElementById('body-type').innerText = type;
        document.getElementById('ideal-w').innerText = `${ideal.toFixed(1)} кг`;
        document.getElementById('calories').innerText = Math.round(cal);
        
        document.getElementById('final-tip').innerText = isNorm ? "Вы в отличной кондиции! Сохраняйте темп." : "Попробуйте сбалансировать КБЖУ для лучшего результата.";
        document.getElementById('result').style.display = 'block';
        
        playSound(isNorm);
        createRain(isNorm ? 'win' : 'diet');
        localStorage.setItem('body_data', JSON.stringify({h, w, a, wr}));
    }

    window.onload = () => {
        const s = JSON.parse(localStorage.getItem('body_data'));
        if(s) {
            document.getElementById('height').value = s.h;
            document.getElementById('weight').value = s.w;
            document.getElementById('age').value = s.a;
            document.getElementById('wrist').value = s.wr;
        }
    };
</script>
</body>
</html>

