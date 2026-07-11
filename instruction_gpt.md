# Документация по развёртыванию системы чат-интерфейса с БД ПИВ

## Пункт 1. Развёртывание базы данных PostgreSQL и веб-интерфейса pgAdmin 4

### Окружение

| Параметр | Значение |
|---|---|
| ОС | Ubuntu 24.04 (Noble) |
| PostgreSQL | 16.13 |
| pgAdmin 4 | 9.14 |
| Менеджер пакетов Python | uv |
| Python-окружение | `.venv` внутри проекта |


### 1.1 Установка PostgreSQL

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

После установки сервис запускается автоматически. Проверка статуса:

```bash
sudo systemctl status postgresql
```

Ожидаемый результат: `active (running)`.

Если сервис не запущен, то запустить вручную и добавить в автозагрузку:

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```


### 1.2 Параметры подключения к БД

В проекте уже существует база данных со следующими параметрами:

| Параметр | Значение |
|---|---|
| database | `pivdb` |
| user | `pivadmin` |
| host | `127.0.0.1` |
| port | `5432` |
| password | передаётся через переменную окружения `PIV_PASSWORD` |


### 1.3 Установка Python-зависимостей

Проект использует менеджер пакетов **uv** (файлы `uv.lock` и `pyproject.toml` в корне `src/`).

Установка зависимостей для работы с PostgreSQL:

```bash
uv add psycopg2-binary sqlalchemy
```


### 1.4 Проверка подключения к БД через SQLAlchemy

Создать файл `test_db.py`:

```python
from sqlalchemy import create_engine, text
import os

engine = create_engine(
    f"postgresql+psycopg2://admin:{os.environ['PASSWORD']}@127.0.0.1:5432/db"
)

with engine.connect() as conn:
    result = conn.execute(text("SELECT version();"))
    print(result.fetchone())
```

Запуск:

```bash
PASSWORD=your_password
uv run python test_db.py
```

Ожидаемый результат:

```
('PostgreSQL 16.13 (Ubuntu 16.13-0ubuntu0.24.04.1) on x86_64-pc-linux-gnu, compiled by gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0, 64-bit',)
```

### 1.5 Установка pgAdmin 4

pgAdmin 4 устанавливается из официального репозитория.

**Добавление репозитория:**

```bash
curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /usr/share/keyrings/packages-pgadmin-org.gpg

sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/packages-pgadmin-org.gpg] https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list'
```

**Установка:**

```bash
sudo apt update
sudo apt install -y pgadmin4-web
```

**Первоначальная настройка:**

```bash
sudo /usr/pgadmin4/bin/setup-web.sh
```

Скрипт запросит email и пароль

Затем предложит настроить Apache, нужно согласиться (`y`) на оба вопроса.


### 1.6 Решение проблемы с запуском Apache

> **Подводный камень:** Apache не запустился, так как порт 80 был уже занят процессом nginx.
>
> Диагностика:
> ```bash
> sudo lsof -i :80
> ```
>
> **Решение:** перевести Apache на порт 8080.

**Шаг 1.** Изменить порт в `ports.conf`:

```bash
sudo nano /etc/apache2/ports.conf
```

Найти строку `Listen 80` и заменить на:

```
Listen 8080
```

**Шаг 2.** Изменить порт в конфиге виртуального хоста:

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Найти строку `<VirtualHost *:80>` и заменить на:

```
<VirtualHost *:8080>
```

**Шаг 3.** Запустить Apache:

```bash
sudo systemctl start apache2
sudo systemctl status apache2
```

Ожидаемый результат: `active (running)`.


### 1.7 Доступ к pgAdmin 4

Открыть в браузере: `http://localhost:8080/pgadmin4`
 
Подключение к БД в pgAdmin: правая кнопка на **Servers** -> **Register** -> **Server** -> вкладка **Connection**:
 
| Поле | Значение |
|---|---|
| Host | `127.0.0.1` |
| Port | `5432` |
| Database | `pivdb` |
| Username | `pivadmin` |
| Password | `your_password` |


### Итог пункта 1

Установлено/Проверено:
* PostgreSQL 16.13
* Подключение через SQLAlchemy
* pgAdmin 4 (веб-интерфейс)
* Подключение БД в pgAdmin


## Пункт 2. Развёртывание Open WebUI

Open WebUI - это локальный веб-интерфейс для общения с LLM-моделями, аналог ChatGPT. Разворачивается в Docker-контейнере.

Обязательно проверяйте, что команды делают.

### 2.1 Установка Docker

```bash
# Удалить старые версии
sudo apt remove docker docker-engine docker.io containerd runc

# Установить зависимости
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# Добавить репозиторий Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Установить Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Проверка:

```bash
sudo docker --version
```

Добавить пользователя в группу docker (чтобы не писать sudo):

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### 2.2 Запуск Open WebUI

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

Проверка:

```bash
sudo docker ps
# Статус: Up (healthy)
```

### 2.3 Первый вход

Открыть `http://localhost:3000`, нажать **Sign up**, заполнить имя, email, пароль (локальный аккаунт, email не проверяется).

### Итог пункта 2


## Пункт 3. Подключение LLM-модели

### 3.1 Попытки подключения (подводные камни)

> **Подводный камень 1. OpenRouter:** бесплатные модели (помечены `:free`) требуют пополнения счёта минимум на $5. Без пополнения все запросы возвращают ошибку `Insufficient credits`.

> **Подводный камень 2. Groq:** API возвращает ошибку `403 Forbidden` для пользователей из России из-за американских экспортных ограничений (OFAC). Веб-интерфейс (playground) при этом работает нормально, блокируется только API.

> **Подводный камень 3. Together.ai:** API не отвечал на запросы из Docker-контейнера, несмотря на то что curl с хоста работал.

### 3.2 Рабочее решение - Cloud.ru Foundation Models

Cloud.ru - российский провайдер, без региональных ограничений, с бесплатным доступом к моделям.

**Получение токена:**
1. Зарегистрироваться на `https://cloud.ru`
2. Перейти в **Evolution -> Foundation Models**
3. Создать API-ключ


**Подключение к Open WebUI:**

1. **Admin Panel** -> **Settings** -> **Connections**
2. Нажать **+** рядом с **API OpenAI**
3. Заполнить:
   - **URL:** `https://foundation-models.api.cloud.ru/v1`
   - **Вход:** `Bearer`
   - **API Key:** токен от Cloud.ru
4. Сохранить

После сохранения в разделе **Модели** появится список доступных моделей.

### 3.3 Выбор модели

Для работы с SQL и инструментами лучше всего подходят крупные модели. В ходе тестирования наилучший результат показала модель `openai/gpt-oss-120b`, она корректно вызывает инструменты и генерирует SQL-запросы, при этом стоит недорого.


## Пункт 4. Развёртывание MCP-сервера и подключение к БД

MCP (Model Context Protocol) - это открытый стандарт от Anthropic для подключения LLM к внешним данным и инструментам. MCP-сервер работает как посредник между моделью и базой данных.

### 4.1 Установка Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

Проверка:

```bash
node --version  # v22.22.2
npm --version   # 10.9.7
```

### 4.2 Установка mcpo

**mcpo** (MCP to OpenAPI proxy) - это прокси-сервер, который конвертирует stdio MCP-сервер в HTTP/OpenAPI интерфейс, совместимый с Open WebUI.

```bash
pip install mcpo --break-system-packages
```

### 4.3 Запуск MCP-сервера

Команда запуска:

```bash
mcpo --port 8001 -- npx -y @modelcontextprotocol/server-postgres postgresql://pivadmin:password123@127.0.0.1:5432/pivdb
```

Ожидаемый результат:

```
INFO: Uvicorn running on http://0.0.0.0:8001 (Press CTRL+C to quit)
```

Проверка через curl:

```bash
curl -s -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT COUNT(*) FROM tid"}'
# Результат: [{"count":"1730878"}]
```

> **Подводный камень 1:** `@crystaldba/postgres-mcp` не найден в npm, пакет удалён. Использовать официальный `@modelcontextprotocol/server-postgres`.

> **Подводный камень 2:** MCP-сервер работает через stdio и не имеет HTTP. Open WebUI ожидает HTTP/OpenAPI. Прямое подключение через раздел «Интеграции» (MCP Streamable HTTP) не работает стабильно, сессия закрывается сразу после получения списка инструментов. Решение: использовать **mcpo** как прокси.

> **Подводный камень 3:** поле для передачи SQL-запроса называется `sql`, а не `query`. Модели часто используют неверное название поля и получают ошибку `Client was passed a null or undefined query`.

### 4.4 Подключение MCP-сервера к Open WebUI

1. **Admin Panel** -> **Settings** -> **Интеграции**
2. Нажать **+** в разделе **Управление серверами инструментов**
3. Заполнить:
   - **Тип:** OpenAPI (не MCP Streamable HTTP!)
   - **Имя:** `postgres-mcp`
   - **URL:** `http://host.docker.internal:8001`
   - **Вход:** `Bearer` (ключ пустой)
4. Сохранить

> **Подводный камень:** использовать `host.docker.internal` вместо `localhost`. Контейнер Open WebUI не видит `localhost` хоста.

### 4.5 Подключение документации к БД (системный промпт)

Чтобы модель понимала структуру БД и научную терминологию ПИВ, нужно задать системный промпт.

В чате нажать на название модели -> **Редактировать** -> поле **Системный промпт**:


### 4.6 Использование инструментов в чате

В окне чата нажать на раздел инструменты и включить `postgres-mcp`.

Далее в чате необходимо нажать на кнопку интергации, которая находится на поле ввода промпта, далее "инструменты", и включить `postgres-mcp`. Если в чате не появился нужный инструмент, проверьте в настройках модели, и запущен ли MCP-сервер в терминале.


### 4.7 Запуск MCP-сервера

MCP-сервер необходимо запускать каждый раз вручную перед началом работы с чатом. Без запущенного mcpo модель не сможет подключиться к БД.

Команда для ручного запуска:
```bash
mcpo --port 8001 -- npx -y @modelcontextprotocol/server-postgres postgresql://pivadmin:your_password@127.0.0.1:5432/pivdb
```

Терминал с этой командой должен оставаться открытым во время работы с чатом.


### 4.8 Готовые промпты для частых вопросов

В Open WebUI можно создать готовые подсказки, которые вызываются через / в чате.

Рабочее пространство -> Промпты -> заполнить форму:

| Поле | Значение |
| --- | --- |
| Имя | название подсказки |
| Команда | короткая команда без пробелов |
| Содержание | текст запроса |