<!DOCTYPE html>
<html lang="uz">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎴 Aylanuvchi Kartochkali Viktorina</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        h1 {
            text-align: center;
            color: white;
            font-size: 2.5em;
            margin-bottom: 30px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .stats {
            display: flex;
            justify-content: space-around;
            align-items: center;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 50px;
            padding: 20px;
            margin-bottom: 30px;
            color: white;
            font-size: 1.2em;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .score-box {
            background: rgba(255, 215, 0, 0.3);
            padding: 10px 25px;
            border-radius: 30px;
            border: 2px solid #2c3e50;
        }

        .sticker-box {
            background: rgba(255, 255, 255, 0.2);
            padding: 10px 25px;
            border-radius: 30px;
            display: flex;
            gap: 10px;
            font-size: 1.5em;
        }

        /* DARAJA TIZIMI STILLARI */
        .level-box {
            background: rgba(0, 0, 0, 0.3);
            padding: 10px 25px;
            border-radius: 30px;
            display: flex;
            align-items: center;
            gap: 15px;
            border: 2px solid rgba(255, 255, 255, 0.3);
        }

        .level-icon {
            font-size: 2em;
        }

        .level-info {
            display: flex;
            flex-direction: column;
        }

        .level-name {
            font-weight: bold;
            font-size: 1.1em;
        }

        .level-progress {
            font-size: 0.9em;
            opacity: 0.9;
        }

        .level-badge {
            padding: 5px 15px;
            border-radius: 30px;
            font-weight: bold;
            font-size: 0.9em;
        }

        .level-badge.beginner { background: #95a5a6; color: white; }
        .level-badge.intermediate { background: #3498db; color: white; }
        .level-badge.expert { background: #e67e22; color: white; }
        .level-badge.professor { background: gold; color: #333; }

        .button-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 30px;
        }

        .action-btn {
            padding: 12px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid white;
        }

        .action-btn:hover {
            transform: scale(1.05);
            background: linear-gradient(135deg, #764ba2 0%, #667eea 100%);
        }

        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 25px;
            margin-top: 30px;
            perspective: 1000px;
        }

        /* KARTOÇKA AYLANISH EFFEKTI */
        .card-container {
            aspect-ratio: 3/4;
            cursor: pointer;
            position: relative;
            transition: all 0.3s ease;
        }

        .card-container.answered {
            display: none;
        }

        .card {
            width: 100%;
            height: 100%;
            position: relative;
            transition: transform 0.8s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
            border-radius: 20px;
        }

        .card.flipped {
            transform: rotateY(180deg);
        }

        .card-front,
        .card-back {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            backface-visibility: hidden;
            border-radius: 20px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
        }

        /* ORQA TOMONI - TURLI STIKERLAR BILAN */
        .card-back {
            background: linear-gradient(145deg, #2c3e50, #3498db);
            transform: rotateY(0deg);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 3em;
            font-weight: bold;
            text-align: center;
            border: 3px solid rgba(255, 255, 255, 0.3);
            position: relative;
            overflow: hidden;
        }

        /* FLOATING STICKERS */
        .floating-stickers {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
        }

        .sticker {
            position: absolute;
            font-size: 1.5em;
            animation: float 3s ease-in-out infinite;
            opacity: 0.6;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(10deg); }
        }

        .sticker-1 { top: 10%; left: 10%; animation-delay: 0s; }
        .sticker-2 { top: 20%; right: 15%; animation-delay: 0.5s; }
        .sticker-3 { bottom: 15%; left: 20%; animation-delay: 1s; }
        .sticker-4 { bottom: 25%; right: 25%; animation-delay: 1.5s; }
        .sticker-5 { top: 40%; left: 30%; animation-delay: 2s; }

        .card-back-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            z-index: 2;
            background: rgba(0, 0, 0, 0.3);
            padding: 15px;
            border-radius: 50px;
            backdrop-filter: blur(5px);
        }

        .card-back-content span {
            font-size: 1.2em;
            background: rgba(255, 255, 255, 0.2);
            padding: 8px 15px;
            border-radius: 30px;
        }

        /* OLD TOMONI (Savol va javoblar) */
        .card-front {
            background: white;
            transform: rotateY(180deg);
            overflow-y: auto;
        }

        .card-front::-webkit-scrollbar {
            width: 5px;
        }

        .card-front::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 10px;
        }

        .card-front::-webkit-scrollbar-thumb {
            background: #888;
            border-radius: 10px;
        }

        .card.bonus .card-front {
            background: linear-gradient(135deg, #fffb00, #ffc400);
            border: 3px solid #888;
        }

        .card.bonus .card-back {
            background: linear-gradient(145deg, #3e6499, #416a93);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid #f0f0f0;
        }

        .card-number {
            font-weight: bold;
            color: #667eea;
            font-size: 1.2em;
        }

        .bonus-badge {
            background: gold;
            color: #333;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8em;
            font-weight: bold;
        }

        .card-status {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: #ff4757;
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9em;
        }

        .card-status.answered {
            background: #00b894;
        }

        .card-question {
            font-size: 1em;
            margin-bottom: 15px;
            font-weight: 500;
            line-height: 1.4;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: auto;
        }

        .option {
            background: #f8f9fa;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            padding: 8px 10px;
            cursor: pointer;
            transition: all 0.2s ease;
            font-size: 0.9em;
            text-align: left;
            width: 100%;
            display: flex;
            align-items: center;
        }

        .option:hover:not(:disabled) {
            background: #e9ecef;
            border-color: #667eea;
            transform: translateX(5px);
        }

        .option.correct {
            background: #00b894;
            color: white;
            border-color: #00b894;
        }

        .option.wrong {
            background: #ff4757;
            color: white;
            border-color: #ff4757;
        }

        .option:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .option-prefix {
            font-weight: bold;
            margin-right: 8px;
            min-width: 22px;
        }

        /* TO'G'RI JAVOB UCHUN STIKER ANIMATSIYASI */
        .correct-answer-stickers {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9999;
        }

        .correct-sticker {
            position: absolute;
            font-size: 3em;
            animation: correctFloat 2s ease-out forwards;
        }

        @keyframes correctFloat {
            0% {
                transform: translateY(0) scale(1);
                opacity: 1;
            }
            100% {
                transform: translateY(-100px) scale(2);
                opacity: 0;
            }
        }

        .reset-btn {
            display: block;
            margin: 40px auto;
            padding: 15px 40px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.2em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid white;
        }

        .reset-btn:hover {
            transform: scale(1.05);
            background: linear-gradient(135deg, #764ba2 0%, #667eea 100%);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(5px);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .modal-content {
            background: white;
            padding: 40px;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            text-align: center;
            animation: slideIn 0.5s ease;
            position: relative;
            overflow: hidden;
        }

        .modal-stickers {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
        }

        .modal-sticker {
            position: absolute;
            font-size: 2em;
            animation: modalStickerFloat 3s ease-in-out infinite;
        }

        @keyframes modalStickerFloat {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(20deg); }
        }

        @keyframes slideIn {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }

            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal h2 {
            color: #667eea;
            margin-bottom: 20px;
            font-size: 2em;
        }

        .modal p {
            margin-bottom: 30px;
            font-size: 1.2em;
            color: #555;
        }

        .modal button {
            padding: 12px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .modal button:hover {
            transform: scale(1.05);
        }

        footer {
            text-align: center;
            color: white;
            margin-top: 30px;
            opacity: 0.8;
        }
    </style>
</head>

<body>
    <div class="container">
        <h1>🎴 AYLANUVCHI KARTOCHKALAR</h1>

        <div class="stats">
            <div class="score-box">
                Ball: <span id="score">0</span>/<span id="totalQuestions">0</span>
            </div>
            
            <!-- DARAJA TIZIMI -->
            <div class="level-box" id="levelBox">
                <div class="level-icon" id="levelIcon">🌱</div>
                <div class="level-info">
                    <span class="level-name" id="levelName">Boshlang'ich</span>
                    <span class="level-progress" id="levelProgress">0/5 ball</span>
                </div>
                <div class="level-badge beginner" id="levelBadge">🌱 BOSHLANG'ICH</div>
            </div>

            <div class="sticker-box">
                <span>😊</span>
                <span>🌟</span>
                <span>🎯</span>
                <span>💫</span>
            </div>
        </div>

        <div class="button-group">
            <button class="action-btn" onclick="shuffleQuestions()">
                🔀 Savollarni aralashtirish
            </button>
        </div>

        <div class="cards-grid" id="cardsGrid">
            <!-- Kartochkalar JS orqali yaratiladi -->
        </div>

        <button class="reset-btn" onclick="resetGame()">
            🔄 Yangi o'yin
        </button>
    </div>

    <div class="modal" id="completionModal">
        <div class="modal-content">
            <div class="modal-stickers">
                <div class="modal-sticker" style="top: 10%; left: 10%;">🎉</div>
                <div class="modal-sticker" style="top: 20%; right: 15%;">🌟</div>
                <div class="modal-sticker" style="bottom: 15%; left: 20%;">🏆</div>
                <div class="modal-sticker" style="bottom: 25%; right: 25%;">⭐</div>
                <div class="modal-sticker" style="top: 40%; left: 30%;">🎊</div>
            </div>
            <h2>🎉 TABRIKLAYMIZ! 🎉</h2>
            <p>Barcha kartochkalarni ochdingiz!</p>
            <p>Natijangiz: <span id="finalScore">0</span>/<span id="finalTotal">0</span></p>
            <p>Darajangiz: <span id="finalLevel">Boshlang'ich</span> <span id="finalLevelIcon">🌱</span></p>
            <button onclick="closeModal()">Qayta boshlash</button>
        </div>
    </div>

    <div class="correct-answer-stickers" id="correctStickers"></div>

    <footer>
        Kartoçkalarni bosing - orqa tomoni bilan turadi, bosilganda aylanadi
    </footer>

    <script>
        // STIKERLAR TO'PLAMI
        const backStickers = [
            ['😊', '🌟', '🎯', '💫', '⭐'],
            ['🌈', '🦄', '🍀', '✨', '🎨'],
            ['🚀', '⭐', '🌙', '☀️', '💥'],
            ['🐼', '🐨', '🦊', '🐧', '🐝'],
            ['🍕', '🍔', '🌮', '🍣', '🍦'],
            ['⚽', '🏀', '🎾', '🏈', '⚾'],
            ['🎵', '🎸', '🎹', '🎺', '🎻'],
            ['📚', '✏️', '📏', '📐', '📓'],
            ['💻', '📱', '🖥️', '⌨️', '🖱️'],
            ['🌍', '🌎', '🌏', '🗺️', '🧭']
        ];

        const correctStickersList = ['🎉', '🌟', '⭐', '🏆', '🥇', '💫', '✨', '🎊', '🎈', '🎯'];

        // DARAJA TIZIMI
        const levels = [
            { name: "Boshlang'ich", icon: "🌱", min: 0, max: 5, color: "beginner", badge: "🌱 BOSHLANG'ICH" },
            { name: "O'rta", icon: "🌟", min: 6, max: 10, color: "intermediate", badge: "🌟 O'RTA" },
            { name: "Mutaxassis", icon: "👑", min: 11, max: 15, color: "expert", badge: "👑 MUTAXASSIS" },
            { name: "Professor", icon: "🎓", min: 16, max: 100, color: "professor", badge: "🎓 PROFESSOR" }
        ];

        // SAVOLLAR
        const questions = [
            {
                id: 1,
                question: "Times New Roman bu nima ?",
                options: [
                    "A) Gazeta turi",
                    "B) Shrift turi",
                    "C) Mashhur qo'shiq turi",
                    "D) Fudbol klubi"
                ],
                correct: 1,
                bonus: false
            },
            {
                id: 2,
                question: "Katta it,Kichik it, Chayon, Gidra kabi Yulduz turkimlari qaysi davlat bayrog'ida bo'lishi mumkin ?",
                options: [
                    "A) Avstraliya",
                    "B) Brazilya",
                    "C) Fiji",
                    "D) Yangi Zelandiya"
                ],
                correct: 1,
                bonus: false
            },
            {
                id: 3,
                question: "Ilk bot 1940-yilda yaratilgan2 qahramonning dastlabki Jasper va Jinks bo'lgan ?",
                options: [
                    "A) Chip va Deyl",
                    "B) Tom va Jerri",
                    "C) Lolo va Pepe",
                    "D) Sohimjamol va Maxluq"
                ],
                correct: 1,
                bonus: false
            },
            {
                id: 4,
                question: " Sharofiddin Ali Yazdiy Tomonidan Yozilgan Zafarnoma asari kimning hukumdorlik foaliyati Bag'ishlangan ?",
                options: [
                    "A) Amir Temur",
                    "B) Bobur",
                    "C) Husayn Boyqaro",
                    "D) Mirzo Ulug'bek"
                ],
                correct: 0,
                bonus: false
            },
            {
                id: 5,
                question: "Ispaniyaning Bunyol shahrida har yili qaysi mashhur tadbir bo'lib o'tadi ?",
                options: [
                    "A) Kiyim karnavali",
                    "B) Buqalar jangi",
                    "C) Pomidor festivali",
                    "D) Otlar festivali"
                ],
                correct: 2,
                bonus: false
            },
            {
                id: 6,
                question: "Adabiyotda agar asar boshida miltiq osilgan bo'lsa,u oxirida albatta otiladi degan tamoyilni kiritgan yozuvchi kim ?",
                options: [
                    "A) Chexov",
                    "B) Lermatov",
                    "C) Tolstoy",
                    "D) Gogol"
                ],
                correct: 0,
                bonus: false
            },
            {
                id: 7,
                question: "Mo'gulistonning poytaxti Ulan Bator nomidagi Ulan so'zining manosi nima ?",
                options: [
                    "A) Qora",
                    "B) Sariq",
                    "C) Qizil",
                    "D) Yashil"
                ],
                correct: 2,
                bonus: false
            },
            {
                id: 8,
                question: "O'zbekistondagi eng katta (maydoni bo'yicha) va eng kichik viloyat qaysi?",
                options: [
                    "A) Navoiy va Andijon",
                    "B) Buxoro va Xorazm",
                    "C) Navoiy va Sirdaryo",
                    "D) Qashqadaryo va Namangan"
                ],
                correct: 2,
                bonus: false
            },
            {
                id: 9,
                question: "O'zbekiston Respublikasi davlat gerbini chizgan Inson kim ?",
                options: [
                    "A) Bahodir Jalolov",
                    "B) Anvar Mamajanov",
                    "C) Ma'auma Ahmedova",
                    "D) Ilhom Jabborov"
                ],
                correct: 1,
                bonus: false
            },
            {
                id: 10,
                question: "Qaysi rang birlamchi rang hisoblanmaydi?",
                options: [
                    "A) Qizil",
                    "B) Ko'k",
                    "C) Sariq",
                    "D) Binafsha"
                ],
                correct: 3,
                bonus: false
            },
            {
                id: 11,
                question: "HTTP 404 xatosi nimani anglatadi?",
                options: [
                    "A) Server ishlamayapti",
                    "B) Sahifa topilmadi ",
                    "C) Ruxsat yo'q",
                    "D) So'rov juda uzoq"
                ],
                correct: 1,
                bonus: false
            },
            {
                id: 12,
                question: "Inson tanasidagi eng kichik suyak qayerda joylashgan?",
                options: [
                    "A) Burun bo'shlig'i",
                    "B) Bo'g'izda",
                    "C) Quloqda",
                    "D) Barmoq uchida"
                ],
                correct: 2,
                bonus: false
            },
            {
                id: 13,
                question: "7 kunda necha soat bor?",
                options: [
                    "A) 148",
                    "B) 158",
                    "C) 168",
                    "D) 178"
                ],
                correct: 2,
                bonus: false
            },
            {
                id: 14,
                question: "Inson tanasida necha suyak bor deb o'ylaysiz?",
                options: [
                    "A) 206",
                    "B) 201",
                    "C) 202",
                    "D) 195"
                ],
                correct: 0,
                bonus: false
            },
            {
                id: 15,
                question: "Alisher Navoiy qaysi asarni yozgan? ",
                options: [
                    "A) Boburnoma",
                    "B) Xamsa",
                    "C) Devonu lug'otit turk",
                    "D) Qutadg'u bilig"
                ],
                correct: 1,
                bonus: false
            }
        ];

        // O'ZGARTIRMANG - O'YIN KODLARI
        let currentScore = 0;
        let answeredQuestions = new Array(questions.length).fill(false);
        let gameCompleted = false;
        let flippedCards = new Array(questions.length).fill(false);
        let currentQuestions = [...questions];

        document.getElementById('totalQuestions').textContent = questions.length;

        // DARAJA TIZIMI FUNKSIYASI
        function updateLevel(score) {
            const levelBox = document.getElementById('levelBox');
            const levelIcon = document.getElementById('levelIcon');
            const levelName = document.getElementById('levelName');
            const levelProgress = document.getElementById('levelProgress');
            const levelBadge = document.getElementById('levelBadge');

            let currentLevel = levels[0];
            
            for (let level of levels) {
                if (score >= level.min && score <= level.max) {
                    currentLevel = level;
                    break;
                }
            }

            // Agar ballar maksimal darajadan oshib ketsa
            if (score > levels[levels.length - 1].max) {
                currentLevel = levels[levels.length - 1];
            }

            levelIcon.textContent = currentLevel.icon;
            levelName.textContent = currentLevel.name;
            levelProgress.textContent = `${score} ball`;
            
            // Badge ni yangilash
            levelBadge.textContent = currentLevel.badge;
            levelBadge.className = `level-badge ${currentLevel.color}`;
            
            // Box border rangini yangilash
            switch(currentLevel.name) {
                case "Boshlang'ich":
                    levelBox.style.borderColor = '#95a5a6';
                    break;
                case "O'rta":
                    levelBox.style.borderColor = '#3498db';
                    break;
                case "Mutaxassis":
                    levelBox.style.borderColor = '#e67e22';
                    break;
                case "Professor":
                    levelBox.style.borderColor = 'gold';
                    break;
            }
        }

        function showCorrectStickers() {
            const container = document.getElementById('correctStickers');
            container.innerHTML = '';
            
            for (let i = 0; i < 10; i++) {
                const sticker = document.createElement('div');
                sticker.className = 'correct-sticker';
                sticker.style.left = Math.random() * 100 + '%';
                sticker.style.top = Math.random() * 100 + '%';
                sticker.style.animationDelay = Math.random() * 0.5 + 's';
                sticker.textContent = correctStickersList[Math.floor(Math.random() * correctStickersList.length)];
                container.appendChild(sticker);
            }
            
            setTimeout(() => {
                container.innerHTML = '';
            }, 2000);
        }

        function createCards() {
            const grid = document.getElementById('cardsGrid');
            grid.innerHTML = '';

            currentQuestions.forEach((q, index) => {
                if (answeredQuestions[q.id - 1]) return;

                const cardContainer = document.createElement('div');
                cardContainer.className = 'card-container';
                cardContainer.setAttribute('onclick', `flipCard(${index})`);
                cardContainer.id = `container-${index}`;

                const card = document.createElement('div');
                card.className = `card ${q.bonus ? 'bonus' : ''}`;
                card.id = `card-${index}`;

                // Tasodifiy stikerlar to'plamini tanlash
                const stickerSet = backStickers[index % backStickers.length];

                // Variantlarni tayyorlash
                const optionsHtml = q.options.map((opt, optIndex) => {
                    const prefix = ['A', 'B', 'C', 'D'][optIndex];
                    return `
                        <button class="option" onclick="event.stopPropagation(); checkAnswer(${index}, ${optIndex})" id="opt-${index}-${optIndex}">
                            <span class="option-prefix">${prefix})</span> ${opt.substring(3)}
                        </button>
                    `;
                }).join('');

                // ORQA TOMON - STIKERLAR BILAN
                const backSide = `
                    <div class="card-back">
                        <div class="floating-stickers">
                            <div class="sticker sticker-1">${stickerSet[0]}</div>
                            <div class="sticker sticker-2">${stickerSet[1]}</div>
                            <div class="sticker sticker-3">${stickerSet[2]}</div>
                            <div class="sticker sticker-4">${stickerSet[3]}</div>
                            <div class="sticker sticker-5">${stickerSet[4]}</div>
                        </div>
                        <div class="card-back-content">
                            <div>🎴</div>
                            <span>Savol ${q.id}</span>
                        </div>
                    </div>
                `;

                // OLD TOMONI (savol va javoblar)
                const frontSide = `
                    <div class="card-front">
                        <div class="card-header">
                            <span class="card-number">#${q.id}</span>
                            ${q.bonus ? '<span class="bonus-badge">⭐ BONUS</span>' : ''}
                            <div class="card-status" id="status-${index}">?</div>
                        </div>
                        <div class="card-question">${q.question}</div>
                        <div class="options" id="options-${index}">
                            ${optionsHtml}
                        </div>
                    </div>
                `;

                card.innerHTML = backSide + frontSide;
                cardContainer.appendChild(card);
                grid.appendChild(cardContainer);
            });
        }

        function flipCard(index) {
            if (flippedCards[index]) return;

            const card = document.getElementById(`card-${index}`);
            card.classList.add('flipped');
            flippedCards[index] = true;
        }

        function checkAnswer(questionIndex, optionIndex) {
            const question = currentQuestions[questionIndex];
            const originalIndex = questions.findIndex(q => q.id === question.id);
            
            if (answeredQuestions[originalIndex] || gameCompleted) return;

            const isCorrect = optionIndex === question.correct;

            const options = document.querySelectorAll(`#options-${questionIndex} .option`);

            if (isCorrect) {
                options[optionIndex].classList.add('correct');
                currentScore += question.bonus ? 2 : 1;
                showCorrectStickers(); // To'g'ri javobda stikerlar chiqadi
                updateLevel(currentScore); // Darajani yangilash
            } else {
                options[optionIndex].classList.add('wrong');
                options[question.correct].classList.add('correct');
            }

            document.getElementById('score').textContent = currentScore;

            answeredQuestions[originalIndex] = true;
            
            // Kartochkani yashirish
            setTimeout(() => {
                const cardContainer = document.getElementById(`container-${questionIndex}`);
                if (cardContainer) {
                    cardContainer.classList.add('answered');
                }
                
                createCards();
                checkGameCompletion();
            }, 1500);
        }

        function checkGameCompletion() {
            const allAnswered = answeredQuestions.every(status => status === true);

            if (allAnswered && !gameCompleted) {
                gameCompleted = true;
                showCompletionModal();
            }
        }

        function showCompletionModal() {
            const modal = document.getElementById('completionModal');
            const currentLevel = levels.find(l => currentScore >= l.min && currentScore <= l.max) || levels[levels.length - 1];
            
            document.getElementById('finalScore').textContent = currentScore;
            document.getElementById('finalTotal').textContent = questions.length;
            document.getElementById('finalLevel').textContent = currentLevel.name;
            document.getElementById('finalLevelIcon').textContent = currentLevel.icon;
            
            modal.style.display = 'flex';
        }

        function closeModal() {
            document.getElementById('completionModal').style.display = 'none';
        }

        function shuffleQuestions() {
            for (let i = currentQuestions.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [currentQuestions[i], currentQuestions[j]] = [currentQuestions[j], currentQuestions[i]];
            }
            
            flippedCards = new Array(currentQuestions.length).fill(false);
            createCards();
        }

        function resetGame() {
            currentScore = 0;
            answeredQuestions = new Array(questions.length).fill(false);
            flippedCards = new Array(questions.length).fill(false);
            gameCompleted = false;
            currentQuestions = [...questions];

            document.getElementById('score').textContent = '0';
            updateLevel(0); // Darajani boshlang'ichga qaytarish
            closeModal();
            createCards();
        }

        // O'yinni boshlash
        createCards();
        updateLevel(0); // Boshlang'ich daraja

        window.onclick = function (event) {
            const modal = document.getElementById('completionModal');
            if (event.target === modal) {
                closeModal();
            }
        }
    </script>
</body>

</html>
