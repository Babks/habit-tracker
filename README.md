# Habit Tracker

Backend-приложение на Java и Spring Boot для отслеживания привычек, ведения журнала выполнения и подсчёта прогресса. REST API предназначен для подключения клиентских приложений.

## Возможности

- Регистрация, вход и выход; аутентификация через Spring Security (HTTP Basic или сессия), хеширование паролей BCrypt.
- Создание, редактирование и удаление собственных привычек. Поддерживаются частоты `DAILY` и `WEEKLY`, а также статус активности.
- Поиск по названию и описанию, фильтры по частоте, статусу и дате создания, пагинация и сортировка.
- Журнал выполнения: отметка за текущий день, проверка повторной отметки и подсчёт серии (streak) последовательных дней.
- Геймификация: начисление 10 баллов за отметку ежедневной и 30 баллов за отметку еженедельной привычки.
- Роли `USER` и `ADMIN`: управление пользователями и привычками, рейтинг по баллам, статистика и общая сводка для администратора.

Streak считается в днях: если сегодня отметки ещё нет, серия проверяется начиная со вчерашнего дня.

## Технологии

| Компонент | Технологии |
| --- | --- |
| Язык и фреймворк | Java 21, Spring Boot 4.0.3 |
| HTTP API | Spring Web MVC, Jakarta Validation |
| Безопасность | Spring Security, BCrypt |
| Доступ к данным | Spring Data JPA, Hibernate, JPA Specifications |
| База данных | PostgreSQL 16, Flyway |
| Сборка и инфраструктура | Gradle Wrapper, Docker Compose, Lombok |

## Архитектура

Приложение реализовано по слоистой архитектуре:

```text
HTTP-клиент
    ↓
Controller → DTO / валидация
    ↓
Service → бизнес-логика
    ↓
Repository → Spring Data JPA
    ↓
PostgreSQL
```

Основные сущности: `AppUser` (пользователь, роль и баллы), `Habit` (привычка и её владелец), `HabitLog` (дата выполнения и начисленные баллы). Начальная схема БД описана в [миграции Flyway](src/main/resources/db/migration/V1__Init.sql).

## Локальный запуск

Понадобятся JDK 21, Git, Docker и Docker Compose. Compose запускает PostgreSQL; само приложение запускается через Gradle Wrapper.

В Git Bash, Linux или macOS:

```bash
git clone https://github.com/Babks/habit-tracker.git
cd habit-tracker

export HABIT_DB_HOST=localhost
export HABIT_DB_PORT=5432
export HABIT_DB_NAME=habit_tracker
export HABIT_DB_USER=habit_user
export HABIT_DB_PASSWORD=local_dev_password

docker compose up -d postgres
docker compose exec postgres pg_isready -U "$HABIT_DB_USER" -d "$HABIT_DB_NAME"
bash ./gradlew bootRun
```

В Windows PowerShell после клонирования репозитория:

```powershell
$env:HABIT_DB_HOST = "localhost"
$env:HABIT_DB_PORT = "5432"
$env:HABIT_DB_NAME = "habit_tracker"
$env:HABIT_DB_USER = "habit_user"
$env:HABIT_DB_PASSWORD = "local_dev_password"

docker compose up -d postgres
docker compose exec postgres pg_isready -U $env:HABIT_DB_USER -d $env:HABIT_DB_NAME
.\gradlew.bat bootRun
```

Дождитесь готовности БД перед запуском Gradle. API по умолчанию доступен по адресу `http://localhost:8080`. Значения выше предназначены только для локальной разработки; реальные пароли не следует сохранять в репозитории. Для остановки БД используйте `docker compose down` (именованный том сохраняется).

## REST API

| Метод | Путь | Назначение |
| --- | --- | --- |
| POST | `/register` | Регистрация |
| POST | `/login` | Вход через форму |
| POST | `/logout` | Выход из сессии |
| POST | `/habits` | Создание привычки |
| GET | `/habits` | Список собственных привычек |
| PUT | `/habits/{id}` | Редактирование |
| DELETE | `/habits/{id}` | Удаление |
| POST | `/logs/{habitId}` | Отметка выполнения за сегодня |
| GET | `/logs/{habitId}` | Журнал выполнения |
| GET | `/habits/{id}/streak` | Текущая серия |

Для списка доступны параметры `frequency`, `active`, `createdFrom`, `createdTo`, `search`, `page`, `size`, `sort`.

Для локальной настройки роли первого администратора предусмотрен `POST /admin/bootstrap` (только пока в БД нет администраторов).

Для администраторов предусмотрены маршруты `/admin/users`, `/admin/users/leaderboard`, `/admin/users/stats`, `/admin/summary` и `/admin/habits`, а также операции назначения и отзыва роли и удаления пользователей.

### Пример работы с API

После запуска приложения выполните следующие команды в отдельном терминале Bash (например, Git Bash). Используются тестовые учётные данные:

```bash
# Регистрация
curl -X POST http://localhost:8080/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo_user","password":"demo_password"}'

# Создание привычки с HTTP Basic
curl -X POST http://localhost:8080/habits \
  -u demo_user:demo_password \
  -H 'Content-Type: application/json' \
  -d '{"name":"Read books","frequency":"DAILY"}'

# Отметка выполнения (замените 1 на id из ответа)
curl -X POST http://localhost:8080/logs/1 -u demo_user:demo_password

# Получение серии и списка привычек
curl http://localhost:8080/habits/1/streak -u demo_user:demo_password
curl 'http://localhost:8080/habits?active=true&page=0&size=10' \
  -u demo_user:demo_password
```

После первой отметки новой привычки ожидаемая серия равна 1.

## Тестирование

В репозитории есть базовый тест загрузки контекста Spring Boot. Для запуска тестов с доступной PostgreSQL и настроенными переменными окружения:

```bash
bash ./gradlew test
```

В PowerShell: `.\gradlew.bat test`.

## Дальнейшее развитие

- Расширение набора модульных и интеграционных тестов.
- JWT-аутентификация и дополнительные настройки безопасности.
- Статистика выполнения за период и напоминания.
