# Flower Store

Небольшой full‑stack проект интернет‑магазина цветов: сервер на Node.js (Express + Sequelize + PostgreSQL) и клиент на React (CRA, MobX, React Router, Bootstrap).

## Требования
- Node.js 16+ и npm
- PostgreSQL 12+

## Структура
- `server/` — REST API (Express, JWT-аутентификация, Sequelize, загрузка файлов)
- `client/` — фронтенд (React, MobX, React Router)

## Переменные окружения
Создайте файл `.env` в папке `server/` со значениями для базы данных и сервера:
```
PORT=5000
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
SECRET_KEY=your_jwt_secret
```

Создайте файл `.env` в папке `client/` для указания адреса API:
```
REACT_APP_API_URL=http://localhost:5000/
```
Обратите внимание на завершающий слэш.

## Установка зависимостей
Выполните команды из корня проекта (`flower_store-main/flower_store-main`):

```bash
# сервер
cd server
npm install

# клиент (в отдельном терминале)
cd ../client
npm install
```

## Миграции/модели
Sequelize синхронизирует модели автоматически при запуске (`sequelize.sync()`), отдельные миграции не требуются.

## Запуск в разработке
Откройте два терминала.

1) Сервер:
```bash
cd server
npm run dev
```
Сервер поднимется на `http://localhost:5000`.

2) Клиент:
```bash
cd client
npm start
```
Клиент по умолчанию доступен на `http://localhost:3000` и будет обращаться к API по `REACT_APP_API_URL`.

## Основные возможности
- Регистрация/логин пользователей, JWT‑токены (`/api/user/*`)
- Управление товарами (типы, бренды, устройства/продукты)
- Корзина пользователя
- Загрузка изображений для товаров (через `express-fileupload`)

## Технические детали
- Бэкенд: Express, Sequelize (PostgreSQL), JWT, CORS, `express-fileupload`, `dotenv`, `bcrypt`
- Фронтенд: React 18, React Router v6, MobX, Axios, Bootstrap

## Типичные ошибки и решения
- 401/403 на защищённых эндпоинтах: убедитесь, что в `localStorage` есть корректный `token`, фронтенд отправляет заголовок `Authorization: Bearer <token>`.
- Нет соединения с БД: проверьте параметры в `server/.env`, наличие БД и учетной записи в PostgreSQL.
- Клиент не видит API: проверьте `client/.env` (`REACT_APP_API_URL`) и что сервер запущен на указанном порту.

