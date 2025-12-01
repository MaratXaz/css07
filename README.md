<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Марат | Разработчик</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            min-height: 100vh;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
        }
        header {
            text-align: center;
            margin-bottom: 60px;
            position: relative;
        }
        h1 {
            font-size: 3rem;
            font-weight: 300;
            color: white;
            margin-bottom: 10px;
            letter-spacing: 2px;
        }
        .subtitle {
            color: rgba(255,255,255,0.8);
            font-size: 1.2rem;
        }
        .card {
            background: white;
            border-radius: 20px;
            padding: 40px;
            margin: 30px 0;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        .card:hover {
            transform: translateY(-5px);
        }
        .profile-img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            margin: 0 auto 20px;
            display: block;
            border: 4px solid white;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        h2 {
            color: #667eea;
            margin-bottom: 20px;
            font-weight: 500;
        }
        .project {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 15px;
            margin: 15px 0;
            border-left: 4px solid #667eea;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        .project:hover {
            background: #e9ecef;
            transform: translateX(10px);
        }
        .contacts {
            text-align: center;
            color: white;
        }
        .contact-link {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            transition: opacity 0.3s;
        }
        .contact-link:hover {
            opacity: 0.8;
        }

        /* Интерактивная статистика */
        .skills {
            margin-top: 20px;
        }
        .skill {
            margin: 15px 0;
        }
        .skill-name {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
        }
        .skill-bar {
            height: 8px;
            background: #e9ecef;
            border-radius: 4px;
            overflow: hidden;
        }
        .skill-progress {
            height: 100%;
            background: linear-gradient(90deg, #667eea, #764ba2);
            border-radius: 4px;
            width: 0;
            transition: width 1.5s ease-in-out;
        }

        /* Анимированное меню */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
            position: absolute;
            top: 10px;
            right: 20px;
        }
        .nav-menu {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
        }
        .nav-item {
            color: white;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }
        .nav-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: rgba(255,255,255,0.1);
            transition: left 0.3s ease;
        }
        .nav-item:hover::before {
            left: 0;
        }

        /* Интерактивная галерея */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        .gallery-item {
            position: relative;
            border-radius: 10px;
            overflow: hidden;
            cursor: pointer;
            height: 150px;
        }
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s ease;
        }
        .gallery-item:hover img {
            transform: scale(1.1);
        }
        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 10px;
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }
        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            .card { padding: 30px 20px; }
            .menu-toggle { display: block; }
            .nav-menu {
                display: none;
                flex-direction: column;
                gap: 10px;
            }
            .nav-menu.active {
                display: flex;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Марат Хажироков</h1>
            <div class="subtitle">Веб-разработчик</div>
            
            <!-- Анимированное меню -->
            <button class="menu-toggle" id="menuToggle">☰</button>
            <nav class="nav-menu" id="navMenu">
                <a href="#about" class="nav-item">Обо мне</a>
                <a href="#skills" class="nav-item">Навыки</a>
                <a href="#projects" class="nav-item">Проекты</a>
                <a href="#gallery" class="nav-item">Галерея</a>
                <a href="#contacts" class="nav-item">Контакты</a>
            </nav>
        </header>

        <div class="card" id="about">
            <img src="https://avatars.mds.yandex.net/i?id=62356c77a91013c8e418e3a8c3bbc3b4c055c988-10202510-images-thumbs&n=13" 
                 alt="Фото" class="profile-img">
            <h2>Обо мне</h2>
            <p>Создаю адаптивные и интерактивные веб-сайты. Мой путь в IT начался с интереса к дизайну и превратился в страсть к разработке.</p>
            
            <!-- Интерактивная статистика -->
            <div class="skills" id="skills">
                <h3>Мои навыки</h3>
                <div class="skill">
                    <div class="skill-name">
                        <span>HTML/CSS</span>
                        <span>90%</span>
                    </div>
                    <div class="skill-bar">
                        <div class="skill-progress" data-width="90"></div>
                    </div>
                </div>
                <div class="skill">
                    <div class="skill-name">
                        <span>JavaScript</span>
                        <span>85%</span>
                    </div>
                    <div class="skill-bar">
                        <div class="skill-progress" data-width="85"></div>
                    </div>
                </div>
                <div class="skill">
                    <div class="skill-name">
                        <span>React</span>
                        <span>75%</span>
                    </div>
                    <div class="skill-bar">
                        <div class="skill-progress" data-width="75"></div>
                    </div>
                </div>
            </div>
        </div>

        <div class="card" id="projects">
            <h2>Проекты</h2>
            <div class="project" onclick="showProjectDetails(1)">
                <h3>Интернет-магазин одежды</h3>
                <p>HTML, CSS, JavaScript • Корзина • Фильтрация • Адаптивный дизайн</p>
                <a href="https://github.com/Ashad00998/Javascript/blob/main/html.zip">Смотреть проект →</a>
            </div>
            <div class="project" onclick="showProjectDetails(2)">
                <h3>Портфолио-дизайнер</h3>
                <p>Минимализм • UX/UI • Анимации • Современный дизайн</p>
            </div>
        </div>

        <!-- Интерактивная галерея -->
        <div class="card" id="gallery">
            <h2>Галерея проектов</h2>
            <div class="gallery">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1551650975-87deedd944c3?w=400" alt="Проект 1">
                    <div class="gallery-overlay">
                        <h4>Интернет-магазин</h4>
                        <p>Адаптивный дизайн</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1467232004584-a241de8bcf5d?w=400" alt="Проект 2">
                    <div class="gallery-overlay">
                        <h4>Корпоративный сайт</h4>
                        <p>Современный UI/UX</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=400" alt="Проект 3">
                    <div class="gallery-overlay">
                        <h4>Лендинг</h4>
                        <p>Высокая конверсия</p>
                    </div>
                </div>
            </div>
        </div>

        <div class="contacts" id="contacts">
            <h2>Контакты</h2>
            <p>
                <a href="mailto:xazirokovmarat@gmail.com" class="contact-link">Email</a>
                <a href="tel:+79633919569" class="contact-link">Телефон</a>
            </p>
            <p style="margin-top: 20px; opacity: 0.7;">&copy; 2025</p>
        </div>
    </div>

    <script>
        // Анимированное меню для мобильных
        const menuToggle = document.getElementById('menuToggle');
        const navMenu = document.getElementById('navMenu');

        menuToggle.addEventListener('click', () => {
            navMenu.classList.toggle('active');
        });

        // Анимация прогресс-баров
        const progressBars = document.querySelectorAll('.skill-progress');
        
        const animateProgressBars = () => {
            progressBars.forEach(bar => {
                const width = bar.getAttribute('data-width');
                bar.style.width = width + '%';
            });
        };

        // Запуск анимации при загрузке
        window.addEventListener('load', animateProgressBars);

        // Функция для показа деталей проекта
        function showProjectDetails(projectId) {
            const projects = [
                "Интернет-магазин одежды с полным функционалом корзины и системой фильтрации",
                "Минималистичное портфолио с анимированными переходами и современным дизайном"
            ];
            alert(projects[projectId - 1]);
        }

        // Плавная прокрутка для навигации
        document.querySelectorAll('.nav-item').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const targetId = link.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetElement.offsetTop - 50,
                    behavior: 'smooth'
                });

                // Закрытие меню на мобильных после клика
                if (window.innerWidth <= 768) {
                    navMenu.classList.remove('active');
                }
            });
        });
    </script>
</body>
</html>
