# ☕ Coffee Backend

> Modern Go REST API с Clean Architecture + MinIO + PostgreSQL

---

## 🏗️ Архитектура

```
coffee-backend/
├── cmd/
│   └── api/
│       └── main.go              # Точка входа, graceful shutdown
│
├── internal/
│   ├── config/                  # Конфигурация (Viper + env)
│   │   ├── config.go
│   │   └── hooks.go
│   │
│   ├── domain/                  # 🎯 Доменные сущности и интерфейсы
│   │   ├── models.go            # User, File, RefreshToken
│   │   ├── repositories.go      # Контракты репозиториев и хранилища
│   │   └── errors.go            # Sentinel ошибки
│   │
│   ├── repository/              # 💾 Реализации репозиториев (PostgreSQL/GORM)
│   │   ├── user_repository.go
│   │   ├── file_repository.go
│   │   └── token_repository.go
│   │
│   ├── usecase/                 # ⚙️ Бизнес-логика (чистая, без HTTP)
│   │   ├── auth_usecase.go      # Регистрация, вход, refresh/rotation, logout
│   │   ├── user_usecase.go      # Профиль, смена пароля
│   │   └── file_usecase.go      # Загрузка/скачивание через MinIO
│   │
│   ├── handler/                 # 🌐 HTTP-обработчики (Gin)
│   │   ├── auth_handler.go
│   │   ├── user_handler.go
│   │   ├── file_handler.go
│   │   ├── health_handler.go
│   │   └── helpers.go
│   │
│   ├── middleware/              # 🔒 Middleware
│   │   ├── auth.go              # JWT + RBAC
│   │   ├── cors.go
│   │   ├── logger.go            # Structured request logging
│   │   └── recovery.go          # Panic recovery
│   │
│   ├── router/
│   │   └── router.go            # DI wiring + маршрутизация
│   │
│   ├── server/
│   │   └── server.go            # http.Server с таймаутами
│   │
│   ├── database/
│   │   └── postgres.go          # GORM подключение + AutoMigrate
│   │
│   └── storage/
│       └── minio.go             # MinIO адаптер (ObjectStorage interface)
│
├── pkg/
│   ├── logger/
│   │   └── logger.go            # Zap логгер
│   ├── token/
│   │   └── jwt.go               # JWT генерация/парсинг
│   └── response/
│       └── response.go          # Унифицированные HTTP-ответы
│
├── .env.example                 # Шаблон переменных окружения
├── .env                         # Локальный конфиг (не в git)
├── .air.toml                    # Live-reload (Air)
├── .gitignore
├── docker-compose.yml           # PostgreSQL + MinIO + API
├── Dockerfile                   # Multi-stage build
├── Makefile                     # Удобные команды
└── go.mod
```

## 🔄 Слои Clean Architecture

```
HTTP Request
     │
     ▼
┌─────────────┐
│   Handler   │  ← только HTTP: bind, validate, respond
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   UseCase   │  ← бизнес-логика, оркестрация
└──────┬──────┘
       │
  ┌────┴────┐
  │         │
  ▼         ▼
┌──────┐ ┌──────┐
│ Repo │ │ Stor │  ← Repository (DB) + Storage (MinIO)
└──────┘ └──────┘
  GORM    MinIO
```

> Каждый слой зависит только от **интерфейсов** уровня ниже (domain). Это обеспечивает тестируемость и заменяемость любого компонента.

---

## 🚀 Быстрый старт

### 1. Запустить инфраструктуру (Docker)

```bash
# Поднять PostgreSQL + MinIO
docker compose up -d postgres minio
# или через make:
make docker-up
```

**MinIO Console:** http://localhost:9001  
Логин: `minioadmin` / Пароль: `minioadmin`

### 2. Настроить `.env`

```bash
cp .env.example .env
# Отредактировать при необходимости
```

### 3. Запустить API

```bash
# Обычный запуск
make run

# Или live-reload для разработки
make dev
```

API будет доступен по адресу: **http://localhost:8080**

---

## 📡 API Endpoints

### System
| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check |
| GET | `/` | Service info + version |

### Auth
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/auth/register` | ❌ | Регистрация |
| POST | `/api/v1/auth/login` | ❌ | Вход |
| POST | `/api/v1/auth/refresh` | ❌ | Обновление токена |
| POST | `/api/v1/auth/logout` | ✅ | Выход (один девайс) |
| POST | `/api/v1/auth/logout-all` | ✅ | Выход со всех девайсов |

### Users
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/users/me` | ✅ | Мой профиль |
| PATCH | `/api/v1/users/me` | ✅ | Обновить профиль |
| PATCH | `/api/v1/users/me/password` | ✅ | Сменить пароль |

### Files (MinIO)
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/v1/files` | ✅ | Загрузить файл (multipart) |
| GET | `/api/v1/files` | ✅ | Список моих файлов |
| GET | `/api/v1/files/:id` | ✅ | Метаданные + presigned URL |
| GET | `/api/v1/files/:id/presign` | ✅ | Временная ссылка на скачивание |
| DELETE | `/api/v1/files/:id` | ✅ | Удалить файл |

### Admin (role=admin only)
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/v1/admin/users` | ✅ Admin | Список пользователей |
| GET | `/api/v1/admin/users/:id` | ✅ Admin | Пользователь по ID |
| DELETE | `/api/v1/admin/users/:id` | ✅ Admin | Удалить пользователя |

---

## 💡 Примеры запросов

### Регистрация
```bash
curl -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Алексей","email":"alex@example.com","password":"secret123"}'
```

### Вход
```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alex@example.com","password":"secret123"}'
```

### Загрузить файл
```bash
curl -X POST http://localhost:8080/api/v1/files \
  -H "Authorization: Bearer <access_token>" \
  -F "file=@/path/to/photo.jpg"
```

### Получить presigned URL
```bash
curl http://localhost:8080/api/v1/files/<uuid>/presign?expiry=60 \
  -H "Authorization: Bearer <access_token>"
```

---

## 🔐 Безопасность

- **JWT Access Token** — 15 минут (настраивается)
- **Refresh Token Rotation** — каждый refresh выдаёт новый токен и отзывает старый
- **bcrypt** для хэширования паролей
- **RBAC** — роли `user` / `admin`
- **Ownership check** — файл может удалять только его владелец

---

## 🛠️ Команды разработки

```bash
make build        # Собрать бинарник
make run          # Собрать и запустить
make dev          # Live-reload с Air
make test         # Запустить тесты
make test-cover   # Тесты + HTML coverage report
make tidy         # go mod tidy
make lint         # golangci-lint
make swagger      # Сгенерировать Swagger docs
make docker-up    # Запустить только DB + MinIO
make docker-down  # Остановить контейнеры
make clean        # Удалить артефакты
```

---

## ⚙️ Переменные окружения

| Переменная | По умолчанию | Описание |
|------------|-------------|----------|
| `APP_ENV` | `development` | `development` / `production` |
| `SERVER_PORT` | `8080` | Порт HTTP сервера |
| `DB_HOST` | `localhost` | PostgreSQL хост |
| `DB_NAME` | `coffee_db` | Имя БД |
| `MINIO_ENDPOINT` | `localhost:9000` | MinIO endpoint |
| `MINIO_BUCKET` | `coffee-files` | Bucket для файлов |
| `JWT_SECRET` | — | **Обязательно изменить в prod!** |
| `JWT_ACCESS_DURATION` | `15m` | Время жизни access token |
| `JWT_REFRESH_DURATION` | `168h` | Время жизни refresh token |
