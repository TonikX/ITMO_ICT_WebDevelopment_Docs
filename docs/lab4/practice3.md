# Практика 4.3 — Настройка CORS

**Цель:** получить практические навыки настройки CORS (Cross-Origin Resource Sharing).

[Оригинальный текст практической работы 4.3](https://docs.google.com/document/d/1diaE5abmxSYEpLCwAp-or9c_h11-wR8ZSGQl3_b0nsc/edit?usp=sharing).

## Почему возникает ошибка CORS

Например, Vue работает на `http://localhost:5173`, а Django — на `http://localhost:8000`. Разные порты означают разные origin. Браузер проверяет, разрешает ли сервер доступ к ответу из origin клиента. Для некоторых запросов браузер предварительно отправляет OPTIONS (preflight).

## Настройка Django

Установите пакет в окружение серверной части ЛР3:

```bash
pip install django-cors-headers
```

В `settings.py` добавьте приложение:

```python
INSTALLED_APPS = [
    # ...
    "corsheaders",
]
```

В существующий список middleware добавьте CorsMiddleware как можно выше, в частности до CommonMiddleware:

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    # ... остальные существующие middleware ...
    "django.middleware.common.CommonMiddleware",
    # ...
]
```

Не удаляйте остальные middleware и не добавляйте CommonMiddleware повторно.

Разрешите origin клиента:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
]
```

Используйте фактический адрес из терминала Vite. Если клиент открывается через 127.0.0.1 вместо localhost, это другой origin.

!!! warning "Безопасность"
    Не включайте CORS_ALLOW_ALL_ORIGINS без необходимости. CORS не заменяет аутентификацию и проверку прав доступа. CSRF — отдельный механизм; при использовании сессионной аутентификации и cookies необходимо отдельно настроить CSRF и передачу credentials.

## Проверка

1. Запустите Django и Vue.
2. Откройте приложение Vue в браузере.
3. Выполните запрос к эндпоинту своего API.
4. В инструментах разработчика (Network) проверьте HTTP-статус, заголовок Access-Control-Allow-Origin и, если присутствует, ответ на OPTIONS.
5. Убедитесь, что приложение получает и отображает данные.

Если сервер возвращает 401 или 403, проверьте схему авторизации и права доступа. Если запрос не достигает сервера, проверьте URL и доступность Django.

## Полезные материалы

- [django-cors-headers](https://github.com/adamchainz/django-cors-headers)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
