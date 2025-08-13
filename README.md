# 🌐 Telegram Bot Admin Web Dashboard

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Railway](https://img.shields.io/badge/Deploy%20on-Railway-blue.svg)](https://railway.app)

## 📋 Описание

Современное веб-приложение для полного администрирования Telegram бота-финансиста. Предоставляет удобный интерфейс для мониторинга, управления пользователями, настройки бота и просмотра логов.

**🚀 Готово к деплою на Railway и интеграции с Telegram Web Apps!**

## 🚀 Быстрый старт

### 1. Клонирование и запуск
```bash
git clone https://github.com/your-username/telegram-bot-admin-web.git
cd telegram-bot-admin-web
pip install -r requirements.txt
python web_app.py
```

### 2. Деплой на Railway
```bash
npm install -g @railway/cli
railway login
railway init
railway up
```

### 3. Настройка в Telegram
1. Отправьте `/newapp` боту @BotFather
2. Укажите URL: `https://your-app.railway.app`
3. Добавьте кнопку в вашего бота

## ✨ Возможности

### 📊 **Дашборд**
- Статистика пользователей в реальном времени
- Графики активности и распределения пользователей
- Статус системы и компонентов бота
- Быстрые действия для администрирования

### 👥 **Управление пользователями**
- Просмотр всех пользователей бота
- Фильтрация и поиск по различным критериям
- Управление подписками и алертами
- Массовые операции с пользователями
- Экспорт данных в CSV

### ⚙️ **Настройки бота**
- Основные настройки (название, язык, часовой пояс)
- Конфигурация уведомлений и алертов
- Управление API ключами
- Настройки производительности и безопасности
- Автосохранение изменений

### 📝 **Система логов**
- Просмотр всех логов бота
- Фильтрация по уровню, дате и содержимому
- Статистика по типам логов
- Экспорт логов в CSV
- Детальный просмотр записей

## 🚀 Быстрый старт

### 1. Клонирование репозитория
```bash
git clone https://github.com/your-username/telegram-bot-admin-web.git
cd telegram-bot-admin-web
```

### 2. Установка зависимостей
```bash
pip install -r requirements.txt
```

### 3. Настройка переменных окружения
```bash
cp env.example .env
# Отредактируйте .env файл с вашими настройками
```

### 4. Запуск приложения
```bash
python web_app.py
```

Веб-приложение будет доступно по адресу: **http://localhost:5001**

## 🔧 Настройка переменных окружения

Создайте файл `.env` со следующими переменными:

```env
# Обязательные
BOT_TOKEN=ваш_токен_бота
ADMIN_USER_ID=ваш_telegram_id

# Опциональные
WEB_SECRET_KEY=секретный_ключ_для_сессий
WEB_HOST=0.0.0.0
WEB_PORT=5001
WEB_DEBUG=False
```

## 🚀 Развертывание на Railway

### 1. Подключение к Railway
```bash
# Установка Railway CLI
npm install -g @railway/cli

# Логин в Railway
railway login

# Инициализация проекта
railway init
```

### 2. Настройка переменных окружения в Railway
```bash
railway variables set BOT_TOKEN=ваш_токен_бота
railway variables set ADMIN_USER_ID=ваш_telegram_id
railway variables set WEB_SECRET_KEY=секретный_ключ_для_сессий
```

### 3. Деплой
```bash
railway up
```

### 4. Получение URL
```bash
railway domain
```

## 📱 Настройка как веб-приложение в Telegram

### 1. Создание веб-приложения через @BotFather

1. Отправьте команду `/newapp` боту @BotFather
2. Выберите вашего бота
3. Укажите название веб-приложения
4. Добавьте краткое описание
5. Загрузите иконку (512x512px)
6. Укажите URL вашего веб-приложения (Railway URL)
7. Добавьте описание функциональности

### 2. Интеграция с ботом

Добавьте в вашего бота кнопку для открытия веб-приложения:

```python
from telegram import InlineKeyboardButton, InlineKeyboardMarkup

def show_web_app_button(update, context):
    keyboard = [
        [InlineKeyboardButton("🌐 Открыть веб-панель", web_app=WebAppInfo(url="https://your-railway-url.railway.app"))]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    update.message.reply_text("Откройте веб-панель для управления ботом:", reply_markup=reply_markup)
```

## 🔧 API Endpoints

### Статус и данные
- `GET /api/status` - статус бота
- `GET /api/users` - список пользователей
- `GET /api/settings` - настройки бота

### Управление пользователями
- `POST /api/user/{id}/toggle_subscription` - переключение подписки
- `DELETE /api/user/{id}` - удаление пользователя

### Настройки
- `POST /api/settings` - сохранение настроек

## 📁 Структура проекта

```
telegram-bot-admin-web/
├── web_app.py              # Основное приложение Flask
├── requirements.txt         # Зависимости Python
├── Procfile                # Конфигурация для Railway
├── .env.example            # Пример переменных окружения
├── .gitignore              # Исключения Git
├── README.md               # Документация
├── templates/              # HTML шаблоны
│   ├── base.html           # Базовый шаблон
│   ├── dashboard.html      # Страница дашборда
│   ├── users.html          # Управление пользователями
│   ├── settings.html       # Настройки бота
│   └── logs.html           # Система логов
└── static/                 # Статические файлы
    ├── css/                # Стили
    └── js/                 # JavaScript файлы
```

## 🛠️ Технологии

### Backend
- **Flask** - веб-фреймворк
- **Flask-SocketIO** - WebSocket поддержка
- **Python** - основной язык

### Frontend
- **Bootstrap 5** - CSS фреймворк
- **Font Awesome** - иконки
- **Chart.js** - графики
- **Socket.IO** - WebSocket клиент

## 🔒 Безопасность

### Защита данных
- API ключи хранятся в зашифрованном виде
- Валидация всех входных данных
- Защита от XSS и CSRF атак

### Доступ
- Рекомендуется настроить аутентификацию
- Ограничение доступа по IP (опционально)
- Логирование всех действий администратора

## 📈 Мониторинг

### Метрики
- Количество пользователей
- Активность подписчиков
- Статистика алертов
- Время работы бота

### Уведомления
- Статус системы в реальном времени
- Индикаторы ошибок
- Автоматические уведомления о проблемах

## 🤝 Вклад в проект

1. Форкните репозиторий
2. Создайте ветку для новой функции (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add amazing feature'`)
4. Отправьте в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл `LICENSE` для получения дополнительной информации.

## 📞 Поддержка

Если у вас есть вопросы или проблемы:

1. Создайте Issue в GitHub
2. Опишите проблему подробно
3. Приложите логи ошибок (если есть)

## 🔮 Планы развития

### Ближайшие обновления
- [ ] Система аутентификации
- [ ] Расширенная аналитика
- [ ] Интеграция с внешними сервисами
- [ ] Мобильное приложение

### Долгосрочные планы
- [ ] Многоязычная поддержка
- [ ] API для внешних интеграций
- [ ] Система резервного копирования
- [ ] Автоматические отчеты

## 📞 Поддержка

### Полезные ссылки
- 📖 [Railway Documentation](https://docs.railway.app)
- 🔧 [Flask Documentation](https://flask.palletsprojects.com/)
- 📱 [Telegram Web Apps](https://core.telegram.org/bots/webapps)
- 🎨 [Bootstrap Documentation](https://getbootstrap.com/)

### Полезные команды
```bash
# Локальный запуск
python web_app.py

# Просмотр логов Railway
railway logs

# Перезапуск приложения
railway restart
```

### Сообщить об ошибке
Если вы обнаружили ошибку или хотите предложить улучшение:
1. Создайте Issue в GitHub
2. Опишите проблему подробно
3. Приложите логи ошибок (если есть)

---

**Веб-приложение готово к использованию!** 🎉

Для начала работы запустите `python web_app.py` и откройте http://localhost:5001
