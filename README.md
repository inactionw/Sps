# ФОРУМ endway.org | endway.su
# БОЛЬШЕ СКРИПТОВ НА endway.org
# Shelby Shop Telegram Bot

## Инструкция по запуску

### 1. Установите Python 3.10+
Скачать: https://www.python.org/downloads/


### 2. Установите зависимости
Откройте терминал/PowerShell в папке проекта и выполните:
```
pip install -r requirements.txt
```

### 3. Создайте файл .env на основе env.example
Скопируйте файл `env.example` → `.env` и заполните переменные:
```
BOT_TOKEN=ваш_токен_бота
MONGODB_URI=mongodb://localhost:27017/shelby
SUPPORT_USERNAME=юзернейм_поддержки_без_@
ADMIN_ID=ваш_telegram_id
```
- Токен бота получите у @BotFather.
- `MONGODB_URI` — строка подключения к вашей MongoDB (можно локально или облако).
- `ADMIN_ID` — ваш Telegram user ID (узнать можно через @userinfobot).

### 5. Запустите MongoDB
- Если локально: убедитесь, что MongoDB запущена (порт 27017).
- Если в облаке — используйте свою строку подключения.

### 6. Запустите бота
В терминале:
```
python bot.py
```