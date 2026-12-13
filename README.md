# New Year Decor Store

Учебный проект по информационной безопасности (неделя 10).

Стек: **Java 21 · Spring Boot 3.5 · Spring Security · Keycloak 26 · PostgreSQL · NGINX (mTLS) · Docker Compose**.

## О чём проект

Небольшой магазин новогодних украшений:

- лендинг, доступный без входа в аккаунт;
- регистрация и вход через Keycloak;
- личный кабинет с избранными украшениями;
- админ-панель с управлением каталогом (только роль `admin`).

## Архитектура (кратко)

```
app.example.com  ─┐
api.example.com  ─┼─► NGINX (TLS + mTLS) ─► frontend / backend
auth.example.com ─┘                                │
                                                   └─► Keycloak ─► PostgreSQL
```

## Статус

- [x] Этап 0 — каркас multi-module Maven проекта
- [ ] Этап 1 — PostgreSQL + Keycloak + импорт realm
- [ ] Этап 2 — вход через Keycloak, роли, страницы
- [ ] Этап 3 — backend API, JWT, JPA/Flyway
- [ ] Этап 4 — связка frontend ↔ backend
- [ ] Этап 5 — CSRF и безопасность
- [ ] Этап 6 — PKI (свой CA, серверный и клиентский сертификаты)
- [ ] Этап 7 — NGINX, mTLS, логирование DN
- [ ] Этап 8 — Docker Compose «одной командой»
- [ ] Этап 9 — E2E-проверка и отчёт со скриншотами
- [ ] Этап 10 — публикация

Подробный отчёт со скриншотами будет добавлен на этапе 9.
