# Лендинг психолога

Готовый одностраничный сайт (лендинг) для психолога с адаптивной версткой, формами записи и плавной анимацией.

## Структура проекта

```
/home/louve/podopotniy/
├── index.html     # Основная HTML-страница
├── styles.css     # Стили (CSS)
├── script.js      # Интерактивность (JS)
└── README.md      # Документация
```

## Настройка

### 1. Редактирование контента

**Файл: `index.html`**

- **Hero-блок (стр. 33-45):** Замените имя, квалификацию, описание
- **Фото:** Замените `.placeholder-image` на реальное фото:
  ```html
  <img src="photo.jpg" alt="Елена Соколова" class="hero-photo">
  ```
- **Направления работы (стр. 47-63):** Измените теги в `.tags-cloud`
- **О специалисте (стр. 65-98):** Обновите образование и подходы
- **Услуги (стр. 100-138):** Измените цены и описание пакетов
- **Отзывы (стр. 156-171):** Добавьте реальные отзывы
- **Контакты в футере (стр. 240-248):** Замените телефон и email

### 2. Цветовая схема

**Файл: `styles.css`, строки 1-9**

```css
:root {
    --color-cream: #FBEEC1;    /* Основной фон */
    --color-olive: #8D8741;    /* Кнопки CTA */
    --color-muted-blue: #659DBD; /* Вторичные элементы */
    --color-sand: #DAAD86;     /* Фоны карточек */
    --color-tan: #BC986A;      /* Заголовки */
}
```

### 3. Шрифты

**Файл: `index.html`, строка 14**

Текущие шрифты:
- Заголовки: **Cormorant Garamond** (антиква)
- Текст: **Manrope** (гротеск)

Для смены шрифтов замените URL в строке 14 на другой из Google Fonts.

---

## Интеграции

### 1. Отправка формы в Telegram

**Вариант А: Без backend (простой)**

1. Создайте бота через @BotFather в Telegram
2. Получите токен бота
3. Узнайте ваш chat_id: отправьте сообщение боту, затем откройте:
   `https://api.telegram.org/bot<TOKEN>/getUpdates`

**Вариант Б: Использование сервисов**

Рекомендуемые сервисы (не требуют кода):
- **Formcarry** (formcarry.com) — бесплатно до 100 заявок
- **Formspree** (formspree.io) — бесплатно до 10 форм
- **Getform** (getform.io) — бесплатно

**Инструкция для Formcarry:**

1. Зарегистрируйтесь на formcarry.com
2. Создайте форму, получите endpoint URL
3. В `index.html` замените форму на:

```html
<form action="https://formcarry.com/s/YOUR_FORM_ID" method="POST">
```

4. В Formcarry настройте webhook для отправки в Telegram

### 2. Отправка email

При использовании Formcarry/Formspree — настройте email-уведомления в их панелях.

---

## Аналитика

### Яндекс.Метрика

1. Создайте счётчик на metrika.yandex.ru
2. Добавьте код в `index.html` перед `</head>`:

```html
<!-- Yandex.Metrika counter -->
<script>
    (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
    m[i].l=1*new Date();k=e.createElement(t),a=e.getElementsByTagName(t)[0],
    k.async=1,k.src=r,a.parentNode.insertBefore(k,a)})
    (window, document, "script", "https://mc.yandex.ru/metrika/tag.js", "ym");

    ym(XXXXXXXX, "init", {
        clickmap:true,
        trackLinks:true,
        accurateTrackBounce:true
    });
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/XXXXXXXX" style="position:absolute; left:-9999px;" alt=""></div></noscript>
<!-- /Yandex.Metrika counter -->
```

Замените `XXXXXXXX` на ваш номер счётчика.

### Цели Метрики

Добавьте в `script.js` после отправки формы:

```javascript
ym(XXXXXXXX, 'reachGoal', 'consultation_order');
```

---

## SEO

### Meta-теги

**Файл: `index.html`, строки 6-11**

```html
<meta name="description" content="Ваше описание (до 160 символов)">
<meta name="keywords" content="психолог, консультация, ...">
<meta property="og:title" content="Заголовок для соцсетей">
<meta property="og:description" content="Описание для соцсетей">
```

### Оптимизация изображений

1. Конвертируйте фото в WebP:
   - squoosh.app (онлайн)
   - или используйте плагин для Photoshop

2. Добавьте в HTML:
```html
<img src="photo.webp" alt="Описание фото" width="400" height="600">
```

---

## Деплой (размещение)

### Вариант 1: Vercel (бесплатно, рекомендуется)

1. Зарегистрируйтесь на vercel.com
2. Установите Vercel CLI:
   ```bash
   npm i -g vercel
   ```
3. В папке проекта:
   ```bash
   vercel
   ```
4. Следуйте инструкциям, получите URL

### Вариант 2: GitHub Pages

1. Создайте репозиторий на GitHub
2. Загрузите файлы (index.html, styles.css, script.js, images/)
3. Настройки → Pages → Branch: main
4. Получите URL вида `username.github.io/repo-name`

### Вариант 3: Beget / Reg.ru / Timeweb

1. Купите домен и хостинг
2. Загрузите файлы через FTP или файловый менеджер
3. Домен будет работать после настройки DNS

---

## Скорость загрузки (PageSpeed 90+)

- ✅ Используйте WebP изображения
- ✅ Минифицируйте CSS/JS (cssminifier.com, toptal.com/developers/javascript-minifier)
- ✅ Включите сжатие на хостинге (gzip)
- ✅ Используйте кэширование браузера

---

## Кастомизация

### Анимация появления при скролле

**Файл: `styles.css`, строки 619-628**

```css
.fade-in {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease;
}
.fade-in.visible {
    opacity: 1;
    transform: translateY(0);
}
```

### Мобильное меню

Для добавления мобильного меню (гамбургер) потребуется дополнительный JS код.

---

## Проверка

1. Откройте `index.html` в браузере
2. Проверьте все формы и ссылки
3. Тестируйте на разных размерах экрана (F12 → Device Mode)
4. Проверьте в Google PageSpeed Insights