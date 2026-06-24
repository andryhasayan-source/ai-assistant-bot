<div align="center">

<img src="screenshots/111.png" alt="AI Ассистент для бизнеса" width="600"/>

# AI-ассистент для бизнеса · AI Business Assistant Bot

### Корпоративный AI-ассистент для Telegram и MAX · Corporate AI assistant for Telegram and MAX

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3-2CA5E0?style=flat&logo=telegram&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Status](https://img.shields.io/badge/status-commercial-success?style=flat)
![Source](https://img.shields.io/badge/source-private-lightgrey?style=flat)

</div>

---

## 🇷🇺 Русский

Готовый корпоративный AI-ассистент, который берёт на себя рутину: переписку, поиск информации, напоминания, работу с почтой и календарём. Разворачивается под ключ в Telegram или MAX под нужды конкретного бизнеса.

**Это не просто чат-бот. Это цифровой сотрудник, который работает 24/7.**

### Для кого

Отделы продаж, производственные предприятия, строительные компании, сервисные организации, агентства, корпоративные команды.

### Что умеет бот

**🤖 AI-чат**
- Текстовый диалог на базе LLaMA 3.3 70B / DeepSeek V4
- Голосовые сообщения с распознаванием речи через Whisper (Telegram)
- Анализ фотографий и документов (Groq Vision / Llama 4)
- История диалога 20 сообщений, TTL 12 часов
- Переключение AI-модели без перезапуска сервера

**📧 Интеграции**
- Gmail — чтение, поиск, отправка писем прямо из чата
- Google Calendar — события на дату, поиск по названию, ежедневные уведомления
- Веб-поиск и чтение страниц по ссылке
- Погода для любого города

**⏰ Напоминания и записи**
- Разовые напоминалки — бот парсит текст или голос, ставит на время
- Повторяющиеся события — еженедельные, ежемесячные, ежегодные
- Выживают после перезапуска сервера (хранятся в БД)

**🔑 Менеджер паролей**
- Шифрование AES-256-GCM с мастер-ключом
- Пароль в сообщении автоудаляется через 30 секунд
- Смена мастер-ключа перешифровывает все записи

**📓 Блокнот**
- Личные заметки с редактированием и пагинацией

**📝 Приём заявок от клиентов**
- FSM-опрос по настраиваемым шагам
- Готовая заявка отправляется всем администраторам

**⚙️ Панель администратора**
- Управление пользователями (блокировка, роли)
- Настройка текстов (приветствие, контакты, кнопки) без перезапуска
- Настройка шагов заявки
- Выбор AI-модели
- Подключение/отключение Gmail и Calendar

---

## 📱 Telegram vs MAX — честное сравнение

| Функция | Telegram | MAX |
|---------|----------|-----|
| AI-чат (текст) | ✅ | ✅ |
| Голосовые сообщения | ✅ Whisper | ❌ платформа не передаёт боту |
| Анализ фото | ✅ | ✅ |
| Удаление сообщений (пароли) | ✅ автоматически | ❌ 403, бот предупреждает |
| Gmail + Calendar | ✅ | ✅ |
| Веб-поиск | DuckDuckGo | SearXNG self-hosted |
| Чтение страниц по URL | ✅ | ✅ |
| Погода | ✅ | ✅ |
| Напоминалки | ✅ | ✅ |
| Менеджер паролей | ✅ | ✅ |
| Блокнот | ✅ | ✅ |
| Приём заявок | ✅ | ✅ |
| Панель администратора | ✅ | ✅ |
| Переписка admin ↔ root | — | ✅ |
| Экосистема | Международная | Российская |

> **Вывод:** Telegram — максимальный функционал, включая голос и автоудаление. MAX — российская корпоративная среда, независимая инфраструктура, чуть меньше возможностей платформы.

---

## 🖥 Скриншоты · Screenshots

**Приветствие клиента и AI-чат:**

![Start and chat](screenshots/3.jpg)

**Чат активен — текст и голос:**

![Chat active](screenshots/5.jpg)

**Блокнот:**

![Notebook](screenshots/6.jpg)

**Менеджер паролей — мастер-ключ:**

![Passwords](screenshots/2.jpg)

**Напоминания и записи:**

![Reminders](screenshots/7.jpg)

**Шаги заявки — настройка вопросов:**

![Application steps](screenshots/12.jpg)

**Настройки — главное меню:**

![Settings](screenshots/9.jpg)

**Настройки текстов и времени уведомлений:**

![Text settings](screenshots/4.jpg)

**Выбор AI-модели:**

![AI model](screenshots/11.jpg)

**Интеграции — Gmail и Calendar:**

![Integrations](screenshots/10.jpg)

**Управление пользователями:**

![Users](screenshots/8.jpg)

---

## ⚙️ Стек · Stack

- **Python** 3.10, aiogram 3, maxapi (для MAX)
- **БД:** PostgreSQL + asyncpg + SQLAlchemy 2.0 + Alembic
- **Кэш:** Redis
- **AI:** Groq (LLaMA 3.3 70B, Whisper, Vision), DeepSeek V4 Flash/Pro
- **Поиск:** DuckDuckGo / SearXNG (self-hosted Docker)
- **Интеграции:** Gmail IMAP/SMTP, Google Calendar iCal
- **Безопасность:** AES-256-GCM, bcrypt, APScheduler
- **Сервер:** Ubuntu 22.04, systemd, VPS

---

## 🇺🇸 English

A ready-made corporate AI assistant bot deployed under your brand in **Telegram** or **MAX** messenger. Handles routine tasks: AI chat, email, calendar, reminders, password management, notes, and client request intake — 24/7, no human involvement needed.

**Delivered as a turnkey solution:** deployment on your VPS, configuration for your business, documentation, and post-launch support.

### Key features

- AI chat powered by LLaMA 3.3 70B or DeepSeek V4 — text, voice (Telegram), image analysis
- Gmail integration — read, search, send emails from chat
- Google Calendar — daily event notifications, on-demand queries
- Web search and URL reading
- Smart reminders — parsed from natural language text or voice
- AES-256-GCM password manager with master key
- Personal notepad
- Client request intake via configurable FSM questionnaire
- Full admin panel: users, texts, AI model, integrations — all without server restart

---

## 💼 Коммерческий продукт · Commercial product

Исходный код закрыт. Поставляется как готовое решение под ключ.  
Source code is not public. Delivered as a turnkey solution.

**Заказать · Order:**

- 🌐 [shashevpro.ru](https://www.shashevpro.ru)
- 🛒 [kwork.ru/user/andreysha256](https://kwork.ru/user/andreysha256)
- ✉️ programmer@shashevpro.ru
- 💬 [vk.com/andrey_shashev](https://vk.com/andrey_shashev)

---

<div align="center">

**© ShashevPro · Andrey Shashev** — commercial software, source not public.

</div>
