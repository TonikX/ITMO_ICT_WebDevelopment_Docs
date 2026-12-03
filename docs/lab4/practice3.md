# Практика 4.3 — Настройка CORS (Cross-origin resource sharing)

**Цель:** получить практические навыки настройки CORS.

[Оригинальная практика 4.3](https://docs.google.com/document/d/1diaE5abmxSYEpLCwAp-or9c_h11-wR8ZSGQl3_b0nsc/edit).

!!! note "Актуализация оригинала"
    Восстановлены введение, теория, примеры HTTP и две оригинальные иллюстрации. В оригинале заголовок ошибочно содержит номер 4.1. Устаревшие `MIDDLEWARE_CLASSES`, `CORS_ORIGIN_ALLOW_ALL`, `CORS_ORIGIN_WHITELIST` и ошибочный `http//:` заменены актуальными настройками. Уточнены условия preflight и роль CORS.


## 1. Введение

Многие фронтенд-разработчики, впервые столкнувшиеся с подобной ошибкой, тратят много времени на ее исправление:

```text
Access to XMLHttpRequest at 'XXXX' from origin 'YYYY' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource..
```

![Ошибка CORS в консоли браузера](images/cors-1.png)

Далее рассказано, что это за ошибка, почему она возникает и как настроить Django REST framework, чтобы этой ошибки не было.

## 2. Cross-Origin Resource Sharing ([CORS](https://developer.mozilla.org/ru/docs/%D0%A1%D0%BB%D0%BE%D0%B2%D0%B0%D1%80%D1%8C/CORS))

Cross-Origin Resource Sharing (CORS) — механизм, использующий дополнительные HTTP-заголовки, чтобы дать возможность [агенту пользователя](https://developer.mozilla.org/ru/docs/%D0%A1%D0%BB%D0%BE%D0%B2%D0%B0%D1%80%D1%8C/User_agent) получать разрешения на доступ к выбранным ресурсам с сервера на источнике (домене), отличном от того, который сайт использует в данный момент. Говорят, что агент пользователя делает запрос с другого источника (cross-origin HTTP request), если источник текущего документа отличается от запрашиваемого ресурса схемой, хостом или портом.

Пример cross-origin запроса: HTML-страница, обслуживаемая сервером с `http://domain-a.com`, запрашивает `<img src="http://domain-b.com/image.jpg">`. Загрузка картинки в `<img>` обычно разрешена без CORS; чтение её пикселей через canvas требует разрешения сервера. Сегодня многие страницы загружают ресурсы вроде CSS-стилей, изображений и скриптов с разных доменов, соответствующих разным сетям доставки контента (Content delivery networks, CDNs).

В целях безопасности браузеры ограничивают cross-origin запросы, инициируемые скриптами. Например, [XMLHttpRequest](https://developer.mozilla.org/ru/docs/Web/API/XMLHttpRequest) и [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) следуют политике одного источника ([same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)). Это значит, что web-приложения, использующие такие API, могут запрашивать HTTP-ресурсы только с того домена, с которого были загружены, пока не будут использованы CORS-заголовки.

![Схема междоменных запросов](images/cors-2.png)

Механизм CORS позволяет браузеру читать разрешённые сервером ответы из другого источника. Он применяется, в частности, в XMLHttpRequest и Fetch. Сам CORS не шифрует соединение: защиту транспорта обеспечивает HTTPS. Ограничения браузера не заменяют аутентификацию и серверную проверку прав.

### 2.1 Обзор функциональности

Стандарт работает с помощью HTTP-заголовков, которыми сервер описывает источники, имеющие право читать ответ из браузера. Для запросов, выходящих за условия простого запроса, браузер сначала отправляет OPTIONS (preflight), проверяет разрешённые методы и заголовки и только затем выполняет основной запрос. Сервер также может разрешить передачу credentials (cookies и HTTP-аутентификации). Не каждый изменяющий запрос вызывает preflight: простой POST может быть отправлен сразу.

## 3. Обрабатываемые запросы

Стандарт различает запросы без предварительной проверки («простые») и запросы с preflight. Для простого запроса метод — HEAD, GET или POST. Заголовки, задаваемые приложением, должны удовлетворять условиям CORS-safelisted:

- `Accept`;
- `Accept-Language`;
- `Content-Language`;
- `Content-Type` с MIME-типом `application/x-www-form-urlencoded`, `multipart/form-data` или `text/plain`;
- `Range` с одним диапазоном байтов.

Для значений и длины заголовков также действуют [ограничения CORS-safelisted request headers](https://developer.mozilla.org/en-US/docs/Glossary/CORS-safelisted_request_header). Указанный в старом оригинале `Last-Event-ID` не входит в этот общий список. Автоматически добавляемые браузером заголовки рассматриваются отдельно.

Если запрос удовлетворяет этим критериям, можно отсылать Ajax-запрос к другому домену из любого современного браузера. При этом браузер добавит заголовок Origin с адресом страницы, откуда инициирован запрос. Подделать заголовок скриптом не удастся.

Сервер, получив на обработку подобный запрос, может проверить `Origin` и решить, разрешать ли браузеру чтение ответа. Заголовок ответа Access-Control-Allow-Origin регулирует, с какого домена разрешено запрашивать данные. Значение может быть конкретным origin или `*`, если разрешено всем. Для запросов с credentials нельзя использовать `*`: нужны конкретный origin и `Access-Control-Allow-Credentials: true`. Даже без разрешения CORS простой запрос может достичь сервера и изменить данные, поэтому необходимы обычные проверки прав и, при работе с cookies, защита от CSRF.

Пример CORS-запроса:

```http
POST /foo/bar HTTP/1.1
Origin: http://foreign.com
Host: test.com
Content-Type: text/plain

example
```

и ответа с разрешением на получение данных:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://foreign.com
Content-Type: text/html; charset=utf-8

<h1>Welldone</h1>
```

При взаимодействии с API часто используется JSON. Если **в запросе** задан `Content-Type: application/json`, он не удовлетворяет условиям простого запроса и требует preflight. Тип ответа `application/json` сам по себе preflight не вызывает: обычный GET может вернуть JSON без предварительного OPTIONS.

Сложные запросы проходят в два этапа. Сначала браузер делает запрос по тому же URL, но методом OPTIONS. Сервер должен ответить: какими другими методами и дополнительными заголовками (помимо стандартных) можно обращаться к этому урлу. И только получив разрешение, браузер сделает запрос на основной URL.

Браузер может кэшировать разрешение на время, заданное `Access-Control-Max-Age`. Для методов, требующих preflight, если разрешили только методы GET и POST, то PUT и DELETE не сработают. Аналогично с заголовками: `Access-Control-Allow-Headers` разрешает перечисленные дополнительные заголовки, но не обязывает отправлять каждый из них. Заголовки из safelist по-прежнему допускаются.

Пример сложного запроса:

```http
OPTIONS /cors HTTP/1.1
Origin: http://api.bob.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: X-Custom-Header
Host: api.alice.com
Accept-Language: en-US
Connection: keep-alive
User-Agent: Mozilla/5.0...
```

Клиент хотел отправить Ajax-запрос методом PUT на URL [http://api.alice.com/cors](http://api.alice.com/cors) с сайта [http://api.bob.com](http://api.bob.com/). Поскольку это сложный запрос, браузер запросил разрешение: “хочу сделать PUT на этот URL с особым заголовком X-Custom-Header”. Сервер ответил:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://api.bob.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: X-Custom-Header
Content-Type: text/html; charset=utf-8
```

Таким образом, разрешено использовать методы GET, POST, PUT с заголовком X-Custom-Header. Это подходит под критерии первоначального запроса. Браузер делает второй запрос по реальному URL-адресу.

Первая стадия, когда делается запрос OPTIONS, официально называется preflight request. Необходимо отметить, что такое взаимодействие весьма прозрачно отражается в браузере. Например, в консоли разработчика в Хроме видны оба запроса со всеми заголовками.

## 4. Настройка CORS в Django REST Framework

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

## 5. Проверка

1. Запустите Django и Vue.
2. Откройте приложение Vue в браузере.
3. Выполните запрос к эндпоинту своего API.
4. В инструментах разработчика (Network) проверьте HTTP-статус, заголовок Access-Control-Allow-Origin и, если присутствует, ответ на OPTIONS.
5. Убедитесь, что приложение получает и отображает данные.

Если сервер возвращает 401 или 403, проверьте схему авторизации и права доступа. Если запрос не достигает сервера, проверьте URL и доступность Django.

Для локального профиля из [практики 4.2](practice2.md) меняйте `practice_settings.py`; для собственного backend ЛР3 — его `settings.py`.

В Network проверьте отдельно GET списка и JSON POST создания: для последнего браузер отправляет OPTIONS, если разрешение ещё не кэшировано. После успешного preflight в ответе POST также должен присутствовать `Access-Control-Allow-Origin`.

Дополнительный вариант из оригинала — `CORS_ALLOW_ALL_ORIGINS = True`: он разрешает все источники и не нужен для приведённого локального сценария. Если в старом проекте уже есть `CORS_ORIGIN_ALLOW_ALL = True` или `CORS_ALLOW_ALL_ORIGINS = True`, удалите эту настройку либо установите `False`, прежде чем ограничивать доступ через `CORS_ALLOWED_ORIGINS`.

## Полезные материалы

- [django-cors-headers](https://github.com/adamchainz/django-cors-headers#configuration)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
