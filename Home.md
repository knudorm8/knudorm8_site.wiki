# Вітаємо в документації сайту СРГ №8!
## Структура проєкту

.\
├── 404.html\
├── Макети — макети сторінок сайту\
│    ├── article page.svg — макет сторінки перегляду статті\
│    └── main page.svg — макет головної сторінки\
├── articles — згенеровані тексти статей\
├── browserconfig.xml\
├── css — таблиці стилів для сайту\
│    ├── article.css — стилі для контейнеру «article» сторінки перегляду статті\
│    ├── base.css — стилі для тегів html\
│    ├── colors.css — кольори сайту\
│    ├── contentPanel.css — стилі для панелі «Зміст» на сторінці перегляду статті\
│    ├── media.css — стилі для адаптивного дизайну\
│    ├── navigationPanel.css — стилі для навігаційної панелі на сторінці перегляду статті\
│    └── styles-index.css — імпорт стилів для сторінки перегляду статті\
├── favicon.ico — іконка сайту\
├── humans.txt — список авторів сайту\
├── icon.png — іконка сайту\
├── img — зображення для сайту\
│    ├── оплата.svg\
│    ├── Основне про гуртожиток.png\
│    ├── Рекомендації та посилання.png\
│    └── logo.png\
├── index.html — сторінка для перегляду статтей\
├── js — JavaScript для сайту\
│    ├── main.js — Javascript для сторінки перегляду статтей\
│    └── plugins.js\
├── readme.md\
├── robots.txt\
└── site.webmanifest\


## Правила написання CSS

1. Спершу пиши дизайн для малих екранів, потім пиши для більших
2. Використовуй методологію CSS [BEM](https://getbem.com/introduction/)
3. Для кожного класу CSS порядок правил такий: розмір, позиція на сторінці, поведінка, форматування (кольори, розміри шрифтів, інше)
Наприклад:
```css
.element {

/*Розмір*/
height: 20px;
width: 100px;

/*Позиція*/
position: absolute;
margin: 0;

/*Відображення*/
display: flex;
visibility: visible;

/*Поведінка*/
user-select: none;

/*Позиціонування вмісту*/
padding: 0;
align-items: center;

/*Форматування: від більш головного до менш головного*/
color: var(--text-color);
background: var(--background-color);
border: 1px solid var(--text-color);
border-radius: 1000px;

}
```
