<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Менің сүйікті кітабым</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            overflow: hidden;
        }

        .presentation {
            width: 100vw;
            height: 100vh;
            position: relative;
        }

        .slide {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            display: none;
            background: white;
            padding: 60px;
            opacity: 0;
            transition: opacity 0.5s ease;
        }

        .slide.active {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 1;
        }

        /* Титульный слайд */
        .slide-1 {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
        }

        .slide-1 h1 {
            font-size: 4em;
            margin-bottom: 30px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            animation: fadeInDown 1s ease;
        }

        .slide-1 .book-icon {
            font-size: 8em;
            margin: 30px 0;
            animation: bounceIn 1.5s ease;
        }

        .slide-1 .author {
            font-size: 1.8em;
            margin-top: 20px;
            opacity: 0.9;
        }

        /* Слайд 2 - О книге */
        .slide-2 {
            background: linear-gradient(to right, #f8f9fa 0%, #e9ecef 100%);
        }

        .slide-2 .content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            width: 100%;
            max-width: 1200px;
        }

        .book-cover {
            width: 100%;
            height: 500px;
            background: linear-gradient(135deg, #8B4513 0%, #D2691E 100%);
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3em;
            color: white;
            text-align: center;
            padding: 40px;
        }

        .book-info {
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .book-info h2 {
            font-size: 2.5em;
            color: #667eea;
            margin-bottom: 30px;
        }

        .info-item {
            background: white;
            padding: 20px;
            margin: 10px 0;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border-left: 5px solid #667eea;
        }

        .info-item strong {
            color: #764ba2;
            display: block;
            margin-bottom: 5px;
        }

        /* Слайд 3 - Сюжет */
        .slide-3 {
            background: linear-gradient(to bottom, #fff5e6 0%, #ffe6cc 100%);
        }

        .slide-3 .content {
            max-width: 1000px;
            text-align: center;
        }

        .slide-3 h2 {
            font-size: 3em;
            color: #d2691e;
            margin-bottom: 40px;
        }

        .plot-box {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            text-align: left;
            font-size: 1.3em;
            line-height: 1.8;
        }

        .characters {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 30px;
        }

        .character {
            background: linear-gradient(135deg, #ffd89b 0%, #19547b 100%);
            color: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            font-weight: bold;
        }

        /* Слайд 4 - Почему нравится */
        .slide-4 {
            background: linear-gradient(135deg, #e0c3fc 0%, #8ec5fc 100%);
        }

        .slide-4 .content {
            max-width: 1100px;
        }

        .slide-4 h2 {
            font-size: 3em;
            color: #4a148c;
            margin-bottom: 40px;
            text-align: center;
        }

        .reasons {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
        }

        .reason-card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            transition: transform 0.3s ease;
        }

        .reason-card:hover {
            transform: translateY(-10px);
        }

        .reason-card .emoji {
            font-size: 3em;
            margin-bottom: 15px;
        }

        .reason-card h3 {
            color: #667eea;
            margin-bottom: 15px;
            font-size: 1.5em;
        }

        .reason-card p {
            line-height: 1.6;
            color: #555;
        }

        /* Слайд 5 - Рекомендация */
        .slide-5 {
            background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
            color: white;
            text-align: center;
        }

        .slide-5 h2 {
            font-size: 3em;
            margin-bottom: 40px;
        }

        .rating {
            font-size: 4em;
            margin: 30px 0;
        }

        .recommendation {
            background: rgba(255,255,255,0.2);
            padding: 40px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            max-width: 800px;
            font-size: 1.4em;
            line-height: 1.8;
        }

        .quote {
            font-style: italic;
            margin-top: 30px;
            font-size: 1.2em;
            opacity: 0.9;
        }

        /* Навигация */
        .navigation {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 15px;
            z-index: 1000;
        }

        .nav-btn {
            background: rgba(255,255,255,0.9);
            border: none;
            padding: 15px 30px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 1em;
            font-weight: bold;
            color: #667eea;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
        }

        .nav-btn:hover {
            background: white;
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.3);
        }

        .slide-counter {
            position: fixed;
            top: 30px;
            right: 30px;
            background: rgba(255,255,255,0.9);
            padding: 15px 25px;
            border-radius: 50px;
            font-weight: bold;
            color: #667eea;
            z-index: 1000;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes bounceIn {
            0% {
                opacity: 0;
                transform: scale(0.3);
            }
            50% {
                transform: scale(1.05);
            }
            100% {
                opacity: 1;
                transform: scale(1);
            }
        }
    </style>
</head>
<body>
    <div class="presentation">
        <!-- Слайд 1: Титульный -->
        <div class="slide slide-1 active">
            <h1>Менің сүйікті кітабым</h1>
            <div class="book-icon">📚</div>
            <h2 style="font-size: 2.5em;">«Абай жолы»</h2>
            <p class="author">Мұхтар Әуезов</p>
        </div>

        <!-- Слайд 2: О книге -->
        <div class="slide slide-2">
            <div class="content">
                <div class="book-cover">
                    <div>АБАЙ<br>ЖОЛЫ</div>
                </div>
                <div class="book-info">
                    <h2>Кітап туралы</h2>
                    <div class="info-item">
                        <strong>Автор:</strong>
                        Мұхтар Омарханұлы Әуезов (1897-1961)
                    </div>
                    <div class="info-item">
                        <strong>Жанр:</strong>
                        Эпопеялық роман
                    </div>
                    <div class="info-item">
                        <strong>Жазылған жылдар:</strong>
                        1942-1956 жж.
                    </div>
                    <div class="info-item">
                        <strong>Томдар:</strong>
                        4 том, 1500+ бет
                    </div>
                    <div class="info-item">
                        <strong>Аударылған тілдер:</strong>
                        60+ тілге аударылған
                    </div>
                </div>
            </div>
        </div>

        <!-- Слайд 3: Сюжет -->
        <div class="slide slide-3">
            <div class="content">
                <h2>📖 Сюжет</h2>
                <div class="plot-box">
                    <p><strong>Роман XIX ғасырдағы қазақ халқының өмірі мен ұлы ақын Абай Құнанбаевтың өмір жолы туралы.</strong></p>
                    <br>
                    <p>Кітапта Абайдың балалық шағынан бастап, ақын, ойшыл ретінде қалыптасуы, қазақ даласындағы әділетсіздікке қарсы күресі және халқын ағартуға деген ұмтылысы суреттеледі.</p>
                    <br>
                    <p>Бұл тек өмірбаян емес - бұл бүкіл бір дәуір, халықтың тарихы мен мәдениеті!</p>
                </div>
                <div class="characters">
                    <div class="character">👨 Абай Құнанбаев</div>
                    <div class="character">👨‍👦 Құнанбай</div>
                    <div class="character">👩 Ұлжан</div>
                </div>
            </div>
        </div>

        <!-- Слайд 4: Почему нравится -->
        <div class="slide slide-4">
            <div class="content">
                <h2>💜 Неге бұл кітап маған ұнайды?</h2>
                <div class="reasons">
                    <div class="reason-card">
                        <div class="emoji">🎭</div>
                        <h3>Терең психологизм</h3>
                        <p>Кейіпкерлердің ішкі әлемі, олардың ойлары мен сезімдері өте шынайы және түсінікті жазылған</p>
                    </div>
                    <div class="reason-card">
                        <div class="emoji">🏛️</div>
                        <h3>Тарихи құндылық</h3>
                        <p>XIX ғасырдағы қазақ қоғамын, оның әдет-ғұрпын, мәдениетін біле аламын</p>
                    </div>
                    <div class="reason-card">
                        <div class="emoji">💡</div>
                        <h3>Философиялық ойлар</h3>
                        <p>Абайдың даналығы, өмір туралы толғаныстары әлі де өзекті және ойландырады</p>
                    </div>
                    <div class="reason-card">
                        <div class="emoji">📝</div>
                        <h3>Әдеби шеберлік</h3>
                        <p>Әуезовтің тамаша тілі, көркем суреттеулері - әр бет өнер туындысы!</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- Слайд 5: Рекомендация -->
        <div class="slide slide-5">
            <h2>🌟 Менің ұсынысым</h2>
            <div class="rating">⭐⭐⭐⭐⭐</div>
            <div class="recommendation">
                <p><strong>Бұл кітапты кімге ұсынамын?</strong></p>
                <br>
                <p>✓ Қазақ әдебиетін және тарихын жақсы көретіндерге</p>
                <p>✓ Терең, философиялық кітаптарды ұнататындарға</p>
                <p>✓ Өз халқының мәдениетін білгісі келетіндерге</p>
                <p>✓ Шынайы эпикалық шығармаларды бағалайтындарға</p>
                <br>
                <div class="quote">
                    "Адам бол! Адамдық қасиетіңді ұмытпа!"<br>
                    - Абай Құнанбаев
                </div>
            </div>
        </div>

        <!-- Навигация -->
        <div class="slide-counter">
            <span id="currentSlide">1</span> / 5
        </div>
        <div class="navigation">
            <button class="nav-btn" onclick="prevSlide()">← Артқа</button>
            <button class="nav-btn" onclick="nextSlide()">Алға →</button>
        </div>
    </div>

    <script>
        let currentSlide = 1;
        const totalSlides = 5;

        function showSlide(n) {
            const slides = document.querySelectorAll('.slide');
            slides.forEach(slide => slide.classList.remove('active'));
            
            if (n > totalSlides) currentSlide = 1;
            if (n < 1) currentSlide = totalSlides;
            
            slides[currentSlide - 1].classList.add('active');
            document.getElementById('currentSlide').textContent = currentSlide;
        }

        function nextSlide() {
            currentSlide++;
            showSlide(currentSlide);
        }

        function prevSlide() {
            currentSlide--;
            showSlide(currentSlide);
        }

        // Клавиатура навигациясы
        document.addEventListener('keydown', function(e) {
            if (e.key === 'ArrowRight') nextSlide();
            if (e.key === 'ArrowLeft') prevSlide();
        });

        showSlide(currentSlide);
    </script>
</body>
</html>
