# Game Nexus

Веб-сайт о играх с каталогом оружия. Учебный проект: фронтенд на Angular, бэкенд на FastAPI.

![Страница Arsenal](docs/arsenal.png)

## Возможности

- Каталог оружия с карточками и страницей с подробностями
- Поиск по названию
- Страница игроков
- Игровые режимы
- Статистика

## Технологии

- **Фронтенд:** Angular, TypeScript, CSS
- **Бэкенд:** Python, FastAPI, SQLAlchemy
- **База данных:** SQLite

## Структура проекта

```
Game Nexus/
├── frontend/   # Angular-приложение
├── backend/    # FastAPI-сервер и база данных
└── README.md
```
## Запуск

Нужны Node.js, Angular CLI и Python 3.

### Бэкенд

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Сервер: http://127.0.0.1:8000, документация API: http://127.0.0.1:8000/docs

### Фронтенд

```bash
cd frontend
npm install
ng serve
```

Приложение: http://localhost:4200

Бэкенд нужно запустить раньше или параллельно с фронтендом.

## API

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/` | Проверка, что API работает |
| GET | `/api/weapons` | Список всего оружия |
| GET | `/api/weapons/{id}` | Оружие по id (404, если нет) |
| POST | `/api/weapons` | Добавить оружие (принимает список) |
| PATCH | `/api/weapons/{id}` | Частично обновить оружие |
| DELETE | `/api/weapons/{id}` | Удалить оружие |

Интерактивная документация: http://127.0.0.1:8000/docs

