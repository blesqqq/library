# Требования лабораторной и соответствие проекта

## Тема проекта

Веб-приложение «Электронная библиотека» для ведения каталога книг, авторов, жанров, издательств, пользователей, ролей, отзывов и операций выдачи/возврата книг.

## Функциональные требования

| Требование | Реализация |
|---|---|
| Не менее 7 сущностей со связями | `Author`, `Book`, `Genre`, `Publisher`, `User`, `Role`, `Review`, `BorrowRecord` |
| CRUD-контроллеры | Реализованы контроллеры для основных сущностей в пакете `controller` |
| Авторизация и аутентификация | Реализованы через Spring Security, роли `ROLE_ADMIN` и `ROLE_USER` |
| Вход и регистрация | `AuthController`, `AuthService`, DTO `AuthRequest`, `RegisterRequest`, `AuthResponse` |

## Нефункциональные требования

| Требование | Реализация |
|---|---|
| Java 25 | В `pom.xml` указана версия Java 25 |
| Spring Boot 4.x | Используется Spring Boot 4.0.0 |
| Maven | Используется Maven Wrapper: `mvnw`, `mvnw.cmd` |
| Spring Web | Используется `spring-boot-starter-webmvc` |
| SQL + Spring Data JPA | Основная база PostgreSQL, репозитории Spring Data JPA |
| Spring Security / Session | Используются Spring Security и Spring Session JDBC |
| Тесты | Добавлены unit и integration тесты, подключён JaCoCo |
| Liquibase | Миграции лежат в `src/main/resources/db/changelog` |
| Логирование и Actuator | Настроены логирование запросов и endpoints Actuator |

## Основная база данных

Основная база проекта — PostgreSQL. Для локального запуска используется `docker-compose.yml`.

## Тестовая база данных

Для тестов используется H2 in-memory, чтобы команда `./mvnw test` работала без отдельного PostgreSQL.
