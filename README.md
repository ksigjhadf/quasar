# 🕹️ QUARTZ — Retro Arcade для Telegram

Ретро-аркада по мотивам классической игры **Quarths** (Konami, 1989), адаптированная как Telegram Web App.

![QUARTZ](https://img.shields.io/badge/QUARTZ-Retro%20Arcade-ff00ff?style=for-the-badge)
![Telegram](https://img.shields.io/badge/Telegram-Web%20App-0088cc?style=for-the-badge)

## 🎮 Об игре

**QUARTZ** — это уникальная смесь механик Tetris и Breakout:
- Цветные блоки падают сверху
- Игрок управляет пушкой внизу экрана
- Стрельба меняет цвет блоков
- Нужно собирать линии из 4+ блоков одного цвета

### ✨ Особенности
- 🌈 **Ретро CRT-эффекты** — scanlines, glow, виньетка
- 💥 **Современные эффекты** — частицы, screen shake, combo system
- 📱 **Touch-friendly** — оптимизировано для мобильных устройств
- 🤖 **Telegram интеграция** — работает как Web App в Telegram
- 🏆 **Система рекордов** — сохраняется в localStorage
- 📈 **Прогрессия** — уровни с увеличением сложности

## 🚀 Быстрый старт

### 1. Создай бота в Telegram
1. Открой [@BotFather](https://t.me/BotFather) в Telegram
2. Отправь `/newbot`
3. Придумай имя и username для бота
4. Скопируй полученный **токен**

### 2. Настрой проект
```bash
# Установи зависимости
npm install

# Установи переменные окружения
export TELEGRAM_BOT_TOKEN="твой_токен_от_BotFather"
export GAME_URL="https://твой-домен.com"
```

### 3. Запусти
```bash
npm start
```

### 4. Захости игру
Тебе нужно захостить содержимое папки `public/` на HTTPS-сервере. Варианты:
- **Vercel** — `vercel deploy`
- **Netlify** — drag & drop папку `public/`
- **GitHub Pages** — push в репозиторий
- **VPS** — nginx + Let's Encrypt

> ⚠️ Telegram Web App требует **HTTPS**!

### 5. Настрой Web App URL для бота
В [@BotFather](https://t.me/BotFather):
1. `/mybots` → выбери бота
2. `Bot Settings` → `Menu Button` → `Configure menu button`
3. Отправь URL твоей игры

## 🎯 Управление

| Действие | Клавиатура | Тачскрин |
|----------|-----------|----------|
| Двигать пушку | ← → | Касание/перетаскивание |
| Стрелять | ↑ / Пробел | Тап |

## 🏗️ Структура проекта

```
quartz-telegram-game/
├── public/
│   └── index.html      # Игра (HTML5 Canvas)
├── bot.js              # Telegram бот
├── package.json        # Зависимости
└── README.md           # Этот файл
```

## 🎨 Стилистика

Игра выполнена в ретро-стиле с современными деталями:

**Ретро-элементы:**
- Пиксельная графика
- CRT scanlines
- Неоновое свечение
- Звуковые эффекты (8-bit стиль)
- Моноширинный шрифт

**Современные детали:**
- Система частиц
- Screen shake при комбо
- Плавные анимации
- Ghost piece (тень падающего блока)
- Динамическая сложность
- Haptic feedback (вибрация на мобильных)

## 🔧 Кастомизация

### Изменить цвета блоков
В `public/index.html`, массив `BLOCK_COLORS`:
```javascript
const BLOCK_COLORS = [
    '#ff00ff', // magenta
    '#00ffff', // cyan
    '#ffff00', // yellow
    '#00ff88', // green
    '#ff4444', // red
    '#ff8800', // orange
];
```

### Изменить скорость
```javascript
let fallSpeed = 60; // Начальная скорость (каждые N кадров)
// Минимум: 20 кадров
```

### Размер поля
```javascript
const COLS = 10;  // Столбцов
const ROWS = 16;  // Строк
```

## 📝 Лицензия

MIT — используй свободно!

---

*Сделано с ❤️ для любителей ретро-игр*
