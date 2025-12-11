[valeriya.html](https://github.com/user-attachments/files/24102883/valeriya.html)
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8" />
  <title>Валерія Заружко — цифрові продукти</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Стильні шрифти -->
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&family=Playfair+Display:wght@600;700&display=swap"
    rel="stylesheet"
  />

  <style>
    :root {
      --bg: linear-gradient(135deg, #ffb477, #ff8b3d);
      --card-bg: #ffffff;
      --accent: #ff7a1a;
      --accent-dark: #d96500;
      --accent-soft: #ffe3cc;
      --text-main: #2a2a2a;
      --text-muted: #666666;
      --border: #ffd8b3;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Inter", sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text-main);
      line-height: 1.6;
      padding: 24px 16px 40px;
    }

    .page {
      max-width: 900px;
      margin: 0 auto;
      background: var(--card-bg);
      border-radius: 24px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.12);
      padding: 32px 24px;
      border: 1px solid var(--border);
    }

    header {
      text-align: center;
      margin-bottom: 32px;
    }

    h1 {
      font-family: "Playfair Display", serif;
      font-size: 34px;
      font-weight: 700;
      color: var(--accent-dark);
      margin-bottom: 10px;
      letter-spacing: 0.5px;
    }

    .tagline {
      font-size: 14px;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--accent-dark);
      font-weight: 700;
      margin-bottom: 6px;
    }

    .subtitle {
      font-size: 15px;
      color: var(--text-muted);
      max-width: 480px;
      margin: 0 auto;
    }

    /* Кнопки продуктів */
    .products-nav {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: center;
      margin: 28px 0 12px;
    }

    .product-btn {
      border: none;
      text-decoration: none;
      padding: 12px 20px;
      border-radius: 14px;
      background: var(--accent-soft);
      color: var(--accent-dark);
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.25s ease;
      border: 1px solid transparent;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .product-btn:hover {
      background: var(--accent);
      color: #ffffff;
      border-color: var(--accent-dark);
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(255, 120, 20, 0.35);
    }

    .hint {
      text-align: center;
      font-size: 13px;
      color: var(--text-muted);
      margin-bottom: 22px;
    }

    main {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .course {
      border-radius: 18px;
      border: 1px solid var(--border);
      padding: 22px 20px;
      background: #ffffff;
      scroll-margin-top: 100px;
      box-shadow: 0 8px 20px rgba(255, 130, 20, 0.15);
    }

    .course-label {
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      color: var(--accent-dark);
      font-weight: 700;
      margin-bottom: 6px;
    }

    .course-title {
      font-family: "Playfair Display", serif;
      font-size: 22px;
      color: var(--accent-dark);
      margin-bottom: 12px;
    }

    .course-text {
      font-size: 15px;
      color: var(--text-main);
      margin-bottom: 12px;
    }

    .course-list {
      padding-left: 18px;
      margin: 4px 0 10px;
      font-size: 15px;
    }

    .course-list li + li {
      margin-top: 4px;
    }

    .course-link {
      font-size: 15px;
      margin-top: 6px;
    }

    .course-link a {
      color: var(--accent-dark);
      font-weight: 700;
      text-decoration: none;
      border-bottom: 1px dashed var(--accent-dark);
    }

    .course-link a:hover {
      border-bottom-style: solid;
    }

    hr {
      border: none;
      border-top: 1px dashed var(--border);
      margin: 28px 0 22px;
    }

    /* Контакти */
    .contacts h2 {
      font-size: 20px;
      font-family: "Playfair Display", serif;
      margin-bottom: 14px;
      color: var(--accent-dark);
    }

    .contacts-list {
      list-style: none;
      display: grid;
      gap: 10px;
      font-size: 15px;
    }

    .contacts-list a {
      color: var(--accent-dark);
      font-weight: 700;
      text-decoration: none;
    }

    .contacts-list a:hover {
      text-decoration: underline;
    }
  </style>
</head>

<body>
  <div class="page">
    <header>
      <div class="tagline">✨ Цифрові продукти та курси</div>
      <h1>ВАЛЕРІЯ ЗАРУЖКО</h1>
      <p class="subtitle">
        Підбірка програм про тіло, гормони, харчування, енергію та м’які зміни без насилля над собою.
      </p>
    </header>

    <!-- КНОПКИ-ПРОДУКТИ -->
    <nav class="products-nav">
      <a class="product-btn" href="#formula">💫 ЖІНОЧА ФОРМУЛА</a>
      <a class="product-btn" href="#body">❤️ ТІЛО МРІЇ</a>
      <a class="product-btn" href="#trilogy">❄️ НОВОРІЧНА ТРИЛОГІЯ</a>
      <a class="product-btn" href="#fasting">🍊 ЛІКУВАЛЬНЕ ГОЛОДУВАННЯ</a>
    </nav>

    <p class="hint">Натисни на назву продукту, щоб перейти до опису та посилання.</p>

    <main>
      <!-- ЖІНОЧА ФОРМУЛА -->
      <section class="course" id="formula">
        <div class="course-label">Курс</div>
        <h2 class="course-title">ЖІНОЧА ФОРМУЛА</h2>
        <div class="course-text">
          <p>
            Курс для жінок, які хочуть глибше зрозуміти своє тіло, гормони, емоції та природні цикли.
          </p>
          <p>
            Без суворих правил, без тиску — лише підтримка і науковий підхід.
          </p>
        </div>
        <p class="course-link">
          👉 Деталі та запис:
          <a href="https://landing.zaruzhko.com/" target="_blank" rel="noopener noreferrer">
            перейти на сторінку курсу
          </a>
        </p>
      </section>

      <!-- ТІЛО МРІЇ -->
      <section class="course" id="body">
        <div class="course-label">Мінікурс</div>
        <h2 class="course-title">ТІЛО МРІЇ</h2>
        <div class="course-text">
          <p>
            Короткий курс із практичними матеріалами, тестами, рекомендаціями та розумінням тіла.
          </p>
          <p>
            Фізіологія, емоційна складова та здоровий підхід до змін.
          </p>
        </div>
        <p class="course-link">
          👉 Деталі та запис:
          <a href="https://t.me/zaruzhko_h_bot" target="_blank" rel="noopener noreferrer">
            @zaruzhko_h_bot
          </a>
        </p>
      </section>

      <!-- НОВОРІЧНА ТРИЛОГІЯ -->
      <section class="course" id="trilogy">
        <div class="course-label">Гіди</div>
        <h2 class="course-title">НОВОРІЧНА ТРИЛОГІЯ</h2>
        <div class="course-text">
          <p>
            Новорічна трилогія — це три міні-гіди, які допомагають пройти святковий період без шкоди
            для тіла, травлення та енергії.
          </p>
          <ul class="course-list">
            <li>✨ Новорічне меню — правила застілля, вибір страв, підхід до алкоголю.</li>
            <li>✨ Як пережити новорічну ніч — поради нутриціолога, підготовка, підтримка тіла.</li>
            <li>✨ Як відновитися після свят — детокс, легкі дні, режим сну, енергія.</li>
          </ul>
        </div>
        <p class="course-link">
          👉 Деталі та оплата:
          <a href="https://t.me/zaruzhko_h_bot" target="_blank" rel="noopener noreferrer">
            @zaruzhko_h_bot
          </a>
        </p>
      </section>

      <!-- БЕЗПЕЧНЕ ЛІКУВАЛЬНЕ ГОЛОДУВАННЯ -->
      <section class="course" id="fasting">
        <div class="course-label">Практичний курс</div>
        <h2 class="course-title">БЕЗПЕЧНЕ ЛІКУВАЛЬНЕ ГОЛОДУВАННЯ</h2>
        <div class="course-text">
          <p>
            Практичний курс про перезапуск тіла, психіки та харчової поведінки через м’яке, природне голодування.
          </p>
        </div>
        <p class="course-link">
          👉 Деталі:
          <a href="https://drive.google.com/file/d/1dWyK7Ifu7eW9JhOXVpw0W_383tKWnPVM/view?usp=sharing"
             target="_blank"
             rel="noopener noreferrer">
            переглянути опис курсу
          </a>
        </p>
      </section>

      <hr />

      <!-- КОНТАКТИ -->
      <section class="contacts" id="contacts">
        <h2>📇 Контакти та соціальні мережі</h2>
        <ul class="contacts-list">
          <li>
            <a href="https://t.me/valeriazaruzhko" target="_blank" rel="noopener noreferrer">
              Telegram-канал Валерії
            </a>
          </li>
          <li>
            <a href="https://www.facebook.com/Valeria.Zaruzhko" target="_blank" rel="noopener noreferrer">
              Facebook
            </a>
          </li>
          <li>
            <a href="https://www.instagram.com/valeria_zaruzhko?igsh=MWlxdzNneTBlbDYydw=="
               target="_blank"
               rel="noopener noreferrer">
              Instagram
            </a>
          </li>
          <li>
            <a href="https://t.me/ZadvornaKateryna" target="_blank" rel="noopener noreferrer">
              Помічниця Катерина (з будь-яких питань)
            </a>
          </li>
        </ul>
      </section>
    </main>
  </div>
</body>
</html>
