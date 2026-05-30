# Лабораторна робота 8 - Mock API з використанням Prism

Mock API для бібліотеки, реалізований за допомогою [Stoplight Prism](https://docs.stoplight.io/docs/prism/83dbbd75532cf-http-mocking).

## Технології

- **Stoplight Prism 4** — mock сервер
- **OpenAPI 3.0** — специфікація API (`api.yaml`)
- **Docker / Docker Compose** — розгортання

## Структура проєкту

```
fastapi-library-lab-8/
├── api.yaml            # OpenAPI специфікація з прикладами відповідей
└── docker-compose.yml  # Конфігурація для запуску Prism
```

## Запуск

```bash
docker compose up -d
```

Мок сервер буде доступний на `http://localhost:4010`

## Ендпоінти

### Auth

| Метод | URL | Опис |
|-------|-----|------|
| POST | `/auth/register` | Реєстрація нового користувача |
| POST | `/auth/login` | Отримати access та refresh токени |
| POST | `/auth/refresh` | Оновити access token |

### Books

| Метод | URL | Опис |
|-------|-----|------|
| GET | `/books/` | Список книг з пагінацією |
| POST | `/books/` | Додати нову книгу |
| GET | `/books/{book_id}` | Отримати книгу за ID |
| DELETE | `/books/{book_id}` | Видалити книгу |

## Приклади запитів

### Отримати список книг

```bash
curl http://localhost:4010/books/
```

Відповідь:
```json
{
  "items": [
    {
      "_id": "6a18c0864b3fbaae694dbeec",
      "title": "Kobzar",
      "author": "Taras Shevchenko",
      "description": "Collection of poems",
      "status": "available",
      "year": 1840,
      "created_at": "2026-05-29T10:00:00Z"
    },
    {
      "_id": "6a18c0864b3fbaae694dbeed",
      "title": "Lisova Pisnia",
      "author": "Lesia Ukrainka",
      "description": "Drama-fairy tale",
      "status": "issued",
      "year": 1911,
      "created_at": "2026-05-29T11:00:00Z"
    }
  ],
  "limit": 10,
  "offset": 0,
  "total": 2
}
```

### Отримати книгу за ID

```bash
curl http://localhost:4010/books/6a18c0864b3fbaae694dbeec
```

Відповідь:
```json
{
  "_id": "6a18c0864b3fbaae694dbeec",
  "title": "Kobzar",
  "author": "Taras Shevchenko",
  "description": "Collection of poems",
  "status": "available",
  "year": 1840,
  "created_at": "2026-05-29T10:00:00Z"
}
```

### Реєстрація користувача

```bash
curl -X POST http://localhost:4010/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","full_name":"Test User","password":"password123"}'
```

Відповідь:
```json
{
  "id": "6a18b36acf8a55da0035249c",
  "username": "testuser",
  "email": "test@example.com",
  "full_name": "Test User",
  "is_active": true,
  "role": "user"
}
```

### Логін

```bash
curl -X POST http://localhost:4010/auth/login \
  -d "username=testuser&password=password123"
```

Відповідь:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

## Як працює Prism

Prism читає `api.yaml` і для кожного ендпоінту повертає відповідь з блоку `examples`. Наприклад, для `GET /books/` в специфікації описано приклад з двома книгами — саме їх і поверне мок сервер.

Це дозволяє frontend розробникам працювати з API ще до того, як backend реально написаний.
