# Проект архитектуры информационной системы

Интернет-магазин с микросервисной архитектурой: React фронтенд и три Node.js микросервиса (Auth, Products, Orders).

## Структура проекта

```
.
├── frontend/              # React приложение
├── services/
│   ├── auth-service/      # Сервис аутентификации
│   ├── products-service/  # Сервис каталога товаров
│   └── orders-service/    # Сервис заказов
└── docs/                  # Документация
```

## Технологический стек

### Frontend
- React 18
- TypeScript
- Vite
- React Router
- Zustand (управление состоянием)
- Axios

### Backend
- Node.js
- Express
- TypeScript
- PostgreSQL
- JWT (аутентификация)
- Jest + Supertest (тестирование)

## Запуск проекта

### Предварительные требования

- Node.js 18+
- PostgreSQL 15+
- npm или yarn

### Локальная разработка

1. **Настройка базы данных**

   Создайте базу данных PostgreSQL:

   ```bash
   createdb dev
   ```

   Или используйте существующую базу данных и настройте подключение в `.env` файлах сервисов.

2. **Настройка сервисов**

   Для каждого сервиса скопируйте `.env.example` в `.env` и настройте переменные окружения:

   ```bash
   cd services/auth-service
   cp .env.example .env
   # Отредактируйте .env файл

   cd ../products-service
   cp .env.example .env

   cd ../orders-service
   cp .env.example .env
   ```

3. **Установка зависимостей и запуск сервисов**

   ```bash
   # Auth Service
   cd services/auth-service
   npm install
   npm run dev

   # Products Service (в новом терминале)
   cd services/products-service
   npm install
   npm run dev

   # Orders Service (в новом терминале)
   cd services/orders-service
   npm install
   npm run dev
   ```

4. **Запуск фронтенда**

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

   Фронтенд будет доступен по адресу http://localhost:3000

## Функциональность

1. **Пользовательская регистрация и аутентификация (JWT)**
   - Регистрация новых пользователей
   - Вход в систему
   - JWT токены (access + refresh)
   - Профиль пользователя

2. **Просмотр каталога товаров (Products)**
   - Список товаров с фильтрацией
   - Страница деталей товара

3. **Добавление в корзину и оформление заказа**
   - Корзина на фронтенде
   - Оформление заказа через Orders сервис
   - Просмотр истории заказов

4. **Административная операция**
   - Создание товара через Products-service (требует прав администратора)

## API Endpoints

### Auth Service (порт 4001)

- `POST /api/auth/register` - Регистрация
- `POST /api/auth/login` - Вход
- `POST /api/auth/refresh` - Обновление токена
- `GET /api/auth/profile` - Профиль пользователя (требует авторизации)
- `POST /api/auth/logout` - Выход (требует авторизации)

### Products Service (порт 4002)

- `GET /api/products` - Список товаров
- `GET /api/products/:id` - Детали товара
- `POST /api/products` - Создание товара (требует прав администратора)

### Orders Service (порт 4003)

- `POST /api/orders` - Создание заказа
- `GET /api/orders?userId=<id>` - Список заказов пользователя
- `GET /api/orders/:id` - Детали заказа

Подробная документация API доступна в README файлах каждого сервиса.

## Тестирование

### Backend

```bash
cd services/auth-service
npm test

cd ../products-service
npm test

cd ../orders-service
npm test
```

### Frontend

```bash
cd frontend
npm test
```

## Особенности реализации

- **Аутентификация**: JWT токены (access + refresh)
- **Хранение токенов**: Access token в localStorage (для упрощения проекта)
- **Авторизация**: Проверка роли через заголовки `x-user-role` и `x-user-id`
- **База данных**: Одна PostgreSQL база для всех сервисов (для упрощения)
- **CORS**: Настроен для работы фронтенда на localhost:3000

## Известные ограничения и планы улучшений

1. **Безопасность токенов**: В текущей реализации access token хранится в localStorage. В production рекомендуется использовать httpOnly cookies для refresh token и хранить access token в памяти.

2. **Масштабирование**: 
   - Разделение баз данных для каждого сервиса
   - Добавление API Gateway для единой точки входа
   - Внедрение очередей сообщений (RabbitMQ/Kafka) для асинхронной обработки

3. **Мониторинг и логирование**:
   - Централизованное логирование (ELK Stack)
   - Метрики и мониторинг (Prometheus + Grafana)
   - Трассировка запросов (Jaeger)

4. **Безопасность**:
   - Rate limiting
   - Валидация входных данных (Joi/Zod)
   - HTTPS в production
   - Защита от SQL инъекций (уже используется параметризованные запросы)

5. **Тестирование**:
   - E2E тесты (Cypress)
   - Увеличение покрытия тестами

6. **CI/CD**:
   - Автоматизация деплоя
   - Автоматические тесты в pipeline

## Лицензия

MIT

