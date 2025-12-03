# 🎨 Полная инструкция: Развёртывание AI Cover Generator

## 📋 Содержание
1. [Часть 1: Подготовка сервера](#часть-1-подготовка-сервера)
2. [Часть 2: Установка приложения](#часть-2-установка-приложения)
3. [Часть 3: Настройка Google OAuth](#часть-3-настройка-google-oauth)
4. [Часть 4: Настройка Nginx](#часть-4-настройка-nginx)
5. [Часть 5: Запуск и автозапуск](#часть-5-запуск-и-автозапуск)
6. [Часть 6: Решение ошибок](#часть-6-решение-ошибок)

---

# Часть 1: Подготовка сервера

## Требования:
- Ubuntu 20.04+ или Debian 11+
- Python 3.10+
- Nginx
- Домен с SSL (Let's Encrypt)

## Шаг 1.1: Обновление системы

```bash
sudo apt update && sudo apt upgrade -y
```

## Шаг 1.2: Установка зависимостей

```bash
sudo apt install -y python3 python3-pip python3-venv nginx certbot python3-certbot-nginx
```

---

# Часть 2: Установка приложения

## Шаг 2.1: Создание директории

```bash
sudo mkdir -p /var/www/cover-generator
cd /var/www/cover-generator
```

## Шаг 2.2: Создание виртуального окружения

```bash
python3 -m venv venv
source venv/bin/activate
```

## Шаг 2.3: Создание requirements.txt

```bash
cat > requirements.txt << 'EOF'
Flask==3.0.0
flask-cors==4.0.0
requests==2.31.0
gunicorn==21.2.0
Authlib==1.3.0
EOF
```

## Шаг 2.4: Установка зависимостей

```bash
pip install -r requirements.txt
```

## Шаг 2.5: Создание структуры папок

```bash
mkdir -p templates static uploads logs
```

## Шаг 2.6: Создание app.py

Создайте файл `/var/www/cover-generator/app.py` с содержимым из репозитория или используйте промпт для Cursor (см. ниже).

---

# Часть 3: Настройка Google OAuth

## Шаг 3.1: Создание проекта в Google Cloud Console

1. Откройте: https://console.cloud.google.com/
2. Нажмите **"Select a project"** → **"New Project"**
3. Название: `Cover Generator`
4. Нажмите **"Create"**

## Шаг 3.2: Настройка OAuth Consent Screen

1. Перейдите: **APIs & Services** → **OAuth consent screen**
2. Выберите **"External"** → **"Create"**
3. Заполните:
   - **App name**: `AI Cover Generator`
   - **User support email**: ваш email
   - **Developer contact**: ваш email
4. Нажмите **"Save and Continue"**
5. На странице **"Scopes"** — просто **"Save and Continue"**
6. На странице **"Test users"**:
   - Нажмите **"+ Add Users"**
   - Добавьте email всех пользователей, которые будут тестировать
7. **"Save and Continue"** → **"Back to Dashboard"**

## Шаг 3.3: Создание OAuth Client ID

1. Перейдите: **APIs & Services** → **Credentials**
2. Нажмите **"+ Create Credentials"** → **"OAuth client ID"**
3. **Application type**: `Web application`
4. **Name**: `Cover Generator Web`
5. **Authorized redirect URIs** — добавьте:
   ```
   https://YOUR_DOMAIN/covers/auth/google/callback
   ```
   Замените `YOUR_DOMAIN` на ваш домен!

6. Нажмите **"Create"**
7. **Скопируйте и сохраните**:
   - Client ID
   - Client Secret

## ⚠️ ВАЖНО: Частые ошибки Google OAuth

### Ошибка 1: redirect_uri_mismatch
**Решение**: URI в Google Console должен ТОЧНО совпадать:
```
https://your-domain.com/covers/auth/google/callback
```
Без слеша в конце!

### Ошибка 2: access_denied (403)
**Решение**: Добавьте email пользователя в Test Users:
1. OAuth consent screen → Audience → Test users
2. "+ Add Users" → введите email → Save

### Ошибка 3: Пустое окно авторизации
**Решение**: Добавьте `prompt='select_account'` в код авторизации

---

# Часть 4: Настройка Nginx

## Шаг 4.1: Создание конфигурации

```bash
sudo nano /etc/nginx/sites-available/cover-generator
```

Вставьте:

```nginx
server {
    listen 80;
    server_name YOUR_DOMAIN;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name YOUR_DOMAIN;

    ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN/privkey.pem;

    # Cover Generator
    location /covers {
        proxy_pass http://localhost:5002;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        proxy_send_timeout 300;
    }

    # Статические файлы
    location /covers/static {
        alias /var/www/cover-generator/static;
    }

    # Загруженные файлы
    location /covers/uploads {
        alias /var/www/cover-generator/uploads;
    }
}
```

Замените `YOUR_DOMAIN` на ваш домен!

## Шаг 4.2: Активация конфигурации

```bash
sudo ln -s /etc/nginx/sites-available/cover-generator /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## Шаг 4.3: Получение SSL сертификата (если нет)

```bash
sudo certbot --nginx -d YOUR_DOMAIN
```

---

# Часть 5: Запуск и автозапуск

## Шаг 5.1: Создание systemd сервиса

```bash
sudo nano /etc/systemd/system/cover-generator.service
```

Вставьте:

```ini
[Unit]
Description=AI Cover Generator - Social Media Cover Creator
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/var/www/cover-generator
Environment="PATH=/var/www/cover-generator/venv/bin:/usr/local/bin:/usr/bin:/bin"
Environment="GOOGLE_CLIENT_ID=YOUR_CLIENT_ID"
Environment="GOOGLE_CLIENT_SECRET=YOUR_CLIENT_SECRET"
Environment="SECRET_KEY=your-super-secret-key-change-me-12345"
ExecStart=/var/www/cover-generator/venv/bin/python3 /var/www/cover-generator/app.py
Restart=always
RestartSec=3

StandardOutput=append:/var/log/cover-generator.log
StandardError=append:/var/log/cover-generator-error.log

[Install]
WantedBy=multi-user.target
```

**Замените**:
- `YOUR_CLIENT_ID` — на ваш Google Client ID
- `YOUR_CLIENT_SECRET` — на ваш Google Client Secret
- `your-super-secret-key-change-me-12345` — на случайную строку

## Шаг 5.2: Запуск сервиса

```bash
sudo systemctl daemon-reload
sudo systemctl enable cover-generator
sudo systemctl start cover-generator
```

## Шаг 5.3: Проверка статуса

```bash
sudo systemctl status cover-generator
```

## Шаг 5.4: Просмотр логов

```bash
# Основные логи
tail -f /var/log/cover-generator.log

# Логи ошибок
tail -f /var/log/cover-generator-error.log
```

---

# Часть 6: Решение ошибок

## Ошибка: "Google OAuth: Disabled"

**Причина**: Не установлены переменные окружения

**Решение**: Проверьте systemd сервис:
```bash
cat /etc/systemd/system/cover-generator.service | grep GOOGLE
```

Должны быть строки:
```
Environment="GOOGLE_CLIENT_ID=..."
Environment="GOOGLE_CLIENT_SECRET=..."
```

## Ошибка: "NOT NULL constraint failed: users.password_hash"

**Причина**: База данных создана с обязательным полем password_hash

**Решение**: Пересоздайте таблицу users с nullable password_hash:
```bash
cd /var/www/cover-generator
source venv/bin/activate
python3 -c "
import sqlite3
conn = sqlite3.connect('users.db')
c = conn.cursor()
c.execute('DROP TABLE IF EXISTS users')
c.execute('''
    CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        email TEXT UNIQUE NOT NULL,
        password_hash TEXT,
        google_id TEXT,
        api_token TEXT,
        openai_token TEXT,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        generations_count INTEGER DEFAULT 0
    )
''')
conn.commit()
conn.close()
print('Table recreated!')
"
```

## Ошибка: "redirect_uri_mismatch"

**Причина**: URI в коде не совпадает с URI в Google Console

**Решение**:
1. Откройте Google Cloud Console → Credentials
2. Проверьте Authorized redirect URIs
3. Должен быть ТОЧНО: `https://your-domain.com/covers/auth/google/callback`
4. Без слеша в конце!
5. Подождите 5 минут после сохранения

## Ошибка: "access_denied" (403)

**Причина**: Пользователь не в списке тестовых

**Решение**:
1. Google Cloud Console → OAuth consent screen → Audience
2. Test users → + Add Users
3. Добавьте email пользователя
4. Сохраните

**Или опубликуйте приложение**:
1. OAuth consent screen → Publish App
2. Подтвердите публикацию

## Ошибка: Google не показывает выбор аккаунта

**Причина**: Нет параметра prompt

**Решение**: В коде должно быть:
```python
return google.authorize_redirect(redirect_uri, prompt='select_account')
```

---

# 📝 Промпт для Cursor: Создание app.py

```
Создай Flask приложение для генерации обложек социальных сетей с использованием Kie.ai API.

## ТРЕБОВАНИЯ:

### 1. Авторизация:
- Регистрация/вход по email + пароль
- Вход через Google OAuth (Authlib)
- При Google OAuth всегда показывать выбор аккаунта (prompt='select_account')
- Сессии с permanent=True для запоминания пользователя

### 2. База данных SQLite:
- Таблица users: id, username, email, password_hash (NULLABLE!), google_id, api_token, openai_token, created_at, generations_count
- Таблица generations: id, user_id, platform, style, prompt, image_url, created_at, status
- password_hash должен быть NULLABLE для пользователей через Google!

### 3. Генерация обложек:
- Интеграция с Kie.ai API (Nano Banana Pro)
- Поддержка платформ: YouTube (баннер, превью), Facebook, Instagram, Twitter, LinkedIn, TikTok, VK, Telegram
- Точные размеры для каждой платформы
- Стили: современный, неон, градиент, 3D, винтаж, природа, технологии, игровой, бизнес, креативный
- Форматы: реалистичный, мультяшный, аниме

### 4. Дополнительно:
- Загрузка референсных фото (до 6 шт)
- Генератор промптов
- История генераций
- Настройки пользователя (API токен Kie.ai, OpenAI токен)

### 5. Роуты:
- /covers/ - главная страница генератора
- /covers/login - вход
- /covers/register - регистрация
- /covers/logout - выход
- /covers/settings - настройки
- /covers/history - история
- /covers/auth/google - начало Google OAuth
- /covers/auth/google/callback - callback Google OAuth
- /covers/api/generate - API генерации
- /covers/api/upload - загрузка фото

### 6. Переменные окружения:
- GOOGLE_CLIENT_ID
- GOOGLE_CLIENT_SECRET
- SECRET_KEY

### 7. Порт: 5002

Создай полный рабочий код с учётом всех требований.
```

---

# ✅ Чек-лист развёртывания

- [ ] Сервер обновлён и установлены зависимости
- [ ] Создана директория /var/www/cover-generator
- [ ] Создано виртуальное окружение и установлены пакеты
- [ ] Создан app.py с кодом приложения
- [ ] Созданы HTML шаблоны в templates/
- [ ] Создан проект в Google Cloud Console
- [ ] Настроен OAuth Consent Screen
- [ ] Добавлены тестовые пользователи
- [ ] Создан OAuth Client ID с правильным redirect URI
- [ ] Настроен Nginx
- [ ] Получен SSL сертификат
- [ ] Создан systemd сервис с правильными переменными окружения
- [ ] Сервис запущен и работает
- [ ] Проверена регистрация по email
- [ ] Проверен вход через Google
- [ ] Проверена генерация обложек

---

# 🔗 Полезные ссылки

- Google Cloud Console: https://console.cloud.google.com/
- OAuth Consent Screen: https://console.cloud.google.com/apis/credentials/consent
- Credentials: https://console.cloud.google.com/apis/credentials
- Kie.ai (Nano Banana Pro): https://kie.ai/

---

**Дата создания**: 03.12.2025
**Версия**: 1.0
**Проект**: AI Cover Generator
**URL**: https://2msp.webversy.top/covers/

