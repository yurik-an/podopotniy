# Инструкция по настройке лендинга

## Шаг 1: Подготовка изображений

1. Подготовьте 2 фото:
   - `hero-photo.jpg` — портрет психолога (рекомендуемый размер: 800x1000px, формат WebP)
   - `about-photo.jpg` — фото кабинета или дипломы (800x1000px, WebP)

2. Положите файлы в папку `images/` (создайте её в корне проекта)

## Шаг 2: Редактирование контента

Откройте `index.html` в текстовом редакторе (VS Code, Sublime Text, Notepad++) и замените:

| Блок | Что менять |
|------|-----------|
| Строка 36 | Имя и квалификация психолога |
| Строки 35-37 | Текст в hero-секции |
| Строки 70-75 | Образование |
| Строки 104-135 | Услуги и цены |
| Строки 158-169 | Отзывы |
| Строки 243-246 | Контакты в подвале |

## Шаг 3: Настройка формы заявок

### Вариант А: Через Formcarry (простой, бесплатно)

1. Зарегистрируйтесь на https://formcarry.com
2. Создайте форму → получите endpoint
3. В `index.html` найдите строку 218:
   ```html
   <form class="contact-form" id="consultationForm">
   ```
   Замените на:
   ```html
   <form action="https://formcarry.com/s/ВАШ_ID_ФОРМЫ" method="POST" class="contact-form" id="consultationForm">
   ```
4. В настройках Formcarry добавьте webhook для отправки в Telegram

### Вариант Б: Через Telegram бот напрямую

Создайте бота @BotFather, получите токен. Для подключения обратитесь к разработчику.

## Шаг 4: Подключение аналитики

В `index.html` перед `</head>` добавьте код Яндекс.Метрики (получите на metrika.yandex.ru):

```html
<script>
    (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
    m[i].l=1*new Date();k=e.createElement(t),a=e.getElementsByTagName(t)[0],
    k.async=1,k.src=r,a.parentNode.insertBefore(k,a)})
    (window, document, "script", "https://mc.yandex.ru/metrika/tag.js", "ym");
    ym(XXXXXXXXX, "init", {clickmap:true, trackLinks:true, accurateTrackBounce:true});
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/XXXXXXXXX" style="position:absolute; left:-9999px;" alt=""></div></noscript>
```

Замените `XXXXXXXXX` на ваш номер счётчика.

## Шаг 5: Запуск

### Локально
Просто откройте `index.html` в браузере.

### Деплой на Vercel (бесплатно)

```bash
# Установите Vercel CLI
npm i -g vercel

# В папке проекта выполните
vercel
```

Следуйте инструкциям, получите ссылку.

### Деплой на GitHub Pages

1. Создайте репозиторий на GitHub
2. Загрузите файлы: `index.html`, `styles.css`, `script.js` и папку `images/`
3. Настройки → Pages → Branch: main
4. Сайт будет доступен по ссылке

---

## Проверка перед запуском

- [ ] Все тексты заменены на ваши
- [ ] Фото добавлены в папку images/
- [ ] Форма настроена (Formcarry или бот)
- [ ] Метрика подключена
- [ ] Проверено на мобильных (F12 → Device Mode)

## Поддержка

При вопросах обращайтесь к разработчику.