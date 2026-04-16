# J.A.R.V.I.S. MK-IX — Server Setup

## Структура файлов

```
jarvis-server/
├── server.js          ← сервер
├── package.json       ← зависимости
├── README.md          ← эта инструкция
└── public/
    └── index.html     ← JARVIS_MK9.html (переименуй и положи сюда)
```

## Деплой на Railway (бесплатно)

### 1. Подготовь файлы
- Создай папку `jarvis-server`
- Положи туда `server.js` и `package.json`
- Создай папку `public` внутри
- Положи `JARVIS_MK9_SERVER.html` в папку `public` и переименуй в `index.html`

### 2. Загрузи на GitHub
- Зайди на github.com
- Нажми "New repository"
- Назови `jarvis-server`
- Нажми "uploading an existing file"
- Перетащи все файлы (включая папку public)
- Нажми "Commit changes"

### 3. Деплой на Railway
- Зайди на railway.app
- Нажми "New Project"
- Выбери "Deploy from GitHub repo"
- Выбери свой репозиторий `jarvis-server`
- Railway автоматически запустит сервер!

### 4. Добавь API ключ
- В Railway открой свой проект
- Нажми на сервис → Variables
- Нажми "New Variable"
- Name: `GROQ_API_KEY`
- Value: твой ключ `gsk_...`
- Нажми Add

### 5. Готово!
- Railway даст тебе ссылку типа `jarvis-xxxxx.railway.app`
- Открой её — Джарвис работает без ввода ключа!

## Цена
- Railway: бесплатно до $5/месяц (500-1000 запросов/день)
- Groq: бесплатно (лимит 14400 запросов/день)
