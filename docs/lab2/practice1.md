# Практическое занятие №2.1

## Django Web framework. Установка. Реализация первого приложения.

---

## 1. Установка Django

Django — веб-фреймворк на Python. Перед установкой самого Django необходимо создать виртуальное окружение — изолированную среду Python, в которой зависимости проекта не пересекаются с системными пакетами.

Установка возможна двумя способами: через командную строку или средствами PyCharm Professional.

**Документация:**

- [Официальное руководство по установке Django](https://docs.djangoproject.com/en/5.2/topics/install/)
- [Python — документация по модулю venv](https://docs.python.org/3/library/venv.html)

### 1.1 Через командную строку

Создайте папку для проекта и перейдите в неё. Создайте виртуальное окружение:

```
py -m venv tutorial-env
```

В результате создаётся каталог `tutorial-env` с копией интерпретатора Python, стандартной библиотекой и вспомогательными файлами.

Активируйте окружение:

```
tutorial-env\Scripts\activate.bat
```

После активации приглашение оболочки изменится — это означает, что все команды `python` и `pip` теперь работают в изолированной среде. Выход из Python: `Ctrl+Z`.

Установите Django и создайте проект:

```
pip install django
django-admin startproject blogfspo
cd blogfspo
```

Создайте приложение:

```
python manage.py startapp blog
```

Папка приложения `blog` появится внутри папки проекта. Таких приложений в одном проекте может быть несколько — каждое отвечает за изолированную часть функциональности (авторизация, оплата и т.п.) и может переноситься между проектами.

### 1.2 Через PyCharm Professional

Запустите PyCharm, выберите `File → New Project`, тип проекта — Django, укажите папку. Виртуальное окружение `venv` создаётся автоматически.

Для открытия существующего проекта: запустить PyCharm и открыть папку проекта.

![Открытие проекта в PyCharm](img/practice1/image1.png)

Создание нового Django-проекта через `File → New Project`:

![Создание Django-проекта в PyCharm](img/practice1/image3.png)

Папка проекта (`blogfspo`) является контейнером всех файлов. Внутри неё — дочерняя папка с тем же именем, содержащая настройки проекта (`settings.py` и другие).

![Структура проекта](img/practice1/image7.png)

После создания приложения `blog` структура выглядит так:

![Структура приложения blog](img/practice1/image2.png)

#### Практическое задание 1

!!! task "Практическое задание 1"
    Установите Django любым доступным способом.

    - Имя проекта: `django_project_фамилия`
    - Имя приложения: `project_first_app`

---

## 2. Архитектура проекта Django

Django реализует паттерн MVT (Model – View – Template) — это вариант классического MVC, адаптированный под веб.

![Рисунок 1. Файловая архитектура Django (стандартная)](img/practice1/image4.png)

| Компонент | Файл | Роль |
|-----------|------|------|
| **URLs** | `urls.py` | Маршрутизация: перенаправляет HTTP-запрос в нужное представление по URL. Может извлекать параметры из URL и передавать их в функцию. |
| **View** | `views.py` | Обработчик запроса. Получает `HttpRequest`, обращается к модели за данными, возвращает `HttpResponse` (обычно рендеря шаблон). |
| **Model** | `models.py` | Описание структуры данных. Предоставляет ORM-механизмы для добавления, изменения, удаления и выборки из БД. |
| **Template** | `templates/` | HTML-шаблон с полями для подстановки данных. View заполняет его данными из модели и отдаёт клиенту. |

**Документация:**

- [Django overview — как работает Django изнутри](https://docs.djangoproject.com/en/5.2/intro/overview/)
- [Полный жизненный цикл запроса в Django](https://docs.djangoproject.com/en/5.2/topics/http/urls/)

---

## 3. Модели данных

### 3.1 Основы моделей

Модели отображают информацию о данных, с которыми работает приложение. Они содержат поля и поведение данных. Обычно одна модель соответствует одной таблице в базе данных.

Ключевые принципы:

- Каждая модель — это класс, унаследованный от `django.db.models.Model`.
- Атрибут модели — это поле в базе данных.
- Django автоматически генерирует SQL для создания таблиц.

Для описания моделей открывается файл `models.py` приложения. Пример простой модели:

```python
class Owner(models.Model):  # (1)!
    first_name = models.CharField(max_length=50)  # (2)!
    last_name = models.CharField(max_length=50)
```

1. Наследование от `models.Model` — единственное, что превращает обычный Python-класс в модель Django: оно подключает ORM (сохранение, выборку, удаление объектов) и механизм миграций.
2. `CharField` требует указания `max_length` всегда, даже на SQLite, где длина строки не проверяется на уровне базы данных — Django использует это значение для валидации форм и для генерации схемы в СУБД, где ограничение фактически соблюдается (например, в PostgreSQL, MySQL).

`first_name` и `last_name` — поля модели. Django создаст для неё такую таблицу (синтаксис PostgreSQL):

```sql
CREATE TABLE myapp_owner (
    "id"         serial NOT NULL PRIMARY KEY,
    "first_name" varchar(50) NOT NULL,
    "last_name"  varchar(50) NOT NULL
);
```

!!! info "Важно"
    - Имя таблицы `myapp_owner` формируется автоматически из имени приложения и модели. Его можно переопределить через `Meta.db_table`.
    - Поле первичного ключа `id` создаётся автоматически, но тоже может быть переопределено.

**Документация:**

- [Django Models — введение](https://docs.djangoproject.com/en/5.2/topics/db/models/)
- [Названия таблиц](https://docs.djangoproject.com/en/5.2/ref/models/options/#table-names)

### 3.2 Типы полей

Каждое поле модели должно быть экземпляром соответствующего класса поля (`Field`). Тип поля определяет:

- тип колонки в базе данных (`VARCHAR`, `INT`, `DATE` и т.п.);
- виджет формы по умолчанию;
- правила валидации.

Наиболее часто используемые типы:

| Тип поля | Описание |
|----------|----------|
| `CharField(max_length=N)` | Строка ограниченной длины |
| `TextField()` | Длинный текст |
| `IntegerField()` | Целое число |
| `FloatField()` | Число с плавающей точкой |
| `BooleanField()` | Булево значение |
| `DateField()` | Дата |
| `DateTimeField()` | Дата и время |
| `EmailField()` | Email (с валидацией) |

**Документация:**

- [Полный справочник типов полей](https://docs.djangoproject.com/en/5.2/ref/models/fields/#model-field-types)

#### Поле choices (поле выбора)

Если поле должно принимать только ограниченный набор значений, используется аргумент `choices`. Виджет формы при этом превращается в `<select>`.

```python
class Exhibition(models.Model):
    TYPE_EX = (  # (1)!
        ('C1', 'CACIB'),
        ('C2', 'CAC'),
        ('M',  'MONO'),
    )
    name_ex = models.CharField(max_length=100)
    date_b  = models.DateField()
    date_c  = models.DateField()
    type    = models.CharField(max_length=2, choices=TYPE_EX)  # (2)!
```

1. Кортеж пар `(значение_в_бд, отображаемое_значение)`. Хранится в столбце `type` только первый элемент каждой пары.
2. Аргумент `choices` не создаёт отдельный тип столбца — колонка остаётся обычным `CharField(max_length=2)`. Ограничение работает только на уровне валидации формы и админки: виджет превращается в `<select>`, а сохранить значение, не входящее в `TYPE_EX`, напрямую через ORM всё ещё технически возможно.

Первый элемент каждого кортежа — значение, которое хранится в базе данных; второй — то, что отображается пользователю.

**Документация:**

- [Field.choices](https://docs.djangoproject.com/en/5.2/ref/models/fields/#field-choices)

### 3.3 Отношения между моделями

#### Один-ко-многим (ForeignKey)

Для отношения 1:М используется `ForeignKey`. Пример: у собаки есть один владелец, у владельца — много собак.

```python
class Dog(models.Model):
    owner_dog = models.ForeignKey(Owner, on_delete=models.CASCADE)  # (1)!
    name      = models.CharField(max_length=30)
    age       = models.IntegerField()
    class_dog = models.CharField(max_length=30)
```

1. `ForeignKey` хранит в столбце `owner_dog_id` первичный ключ связанной записи `Owner` — так реализуется связь 1:М. Параметр `on_delete` обязателен и задаёт поведение при удалении родительской записи; `CASCADE` означает, что при удалении владельца все его собаки тоже удалятся.

**Документация:**

- [ForeignKey](https://docs.djangoproject.com/en/5.2/ref/models/fields/#foreignkey)
- [Отношения в Django](https://docs.djangoproject.com/en/5.2/topics/db/models/#relationships)

#### Многие-ко-многим (ManyToManyField)

Для отношения М:М используется `ManyToManyField`. Django автоматически создаёт промежуточную таблицу.

Если у промежуточной таблицы есть собственные атрибуты (например, дата регистрации на выставке), её нужно создать вручную через параметр `through`:

```python
class Exhibition(models.Model):
    TYPE_EX = (
        ('C1', 'CACIB'),
        ('C2', 'CAC'),
        ('M',  'MONO'),
    )
    name_ex = models.CharField(max_length=100)
    date_b  = models.DateField()
    date_c  = models.DateField()
    type    = models.CharField(max_length=2, choices=TYPE_EX)
    member  = models.ManyToManyField(Dog, through='Participate')  # (1)!

class Participate(models.Model):  # (2)!
    dog        = models.ForeignKey(Dog, on_delete=models.CASCADE)
    exhibition = models.ForeignKey(Exhibition, on_delete=models.CASCADE)
    date_reg   = models.DateField()  # (3)!
```

1. Параметр `through` отключает автогенерацию промежуточной таблицы: Django ожидает, что она уже описана отдельной моделью, и использует её вместо служебной.
2. Ассоциативная сущность — обычная модель с двумя `ForeignKey` на связываемые модели. Порядок объявления классов значения не имеет: хотя `Participate` объявлен здесь ниже `Exhibition`, параметр `through='Participate'` передан строкой, а не именем класса, и Django разрешает такую ссылку лениво, уже после того как все модели приложения загружены.
3. Именно ради этого поля и понадобилась явная промежуточная модель — при автоматическом создании связи М:М собственных атрибутов у неё быть не может.

**Документация:**

- [ManyToManyField](https://docs.djangoproject.com/en/5.2/ref/models/fields/#manytomanyfield)
- [Отношения многие-ко-многим](https://docs.djangoproject.com/en/5.2/topics/db/models/#many-to-many-relationships)
- [Примеры M2M](https://docs.djangoproject.com/en/5.2/topics/db/examples/many_to_many/)

### 3.4 Миграции

После описания моделей Django нужно сообщить, что их нужно использовать. Для этого:

1. Убедитесь, что приложение добавлено в `INSTALLED_APPS` в `settings.py`.
2. Создайте файлы миграций:

```
python manage.py makemigrations
```

Пример вывода:
```
Migrations for 'blog':
  blog\migrations\0001_initial.py
    - Create model Owner
    - Create model Dog
```

3. Примените миграции к базе данных:

```
python manage.py migrate
```

Пример вывода:
```
Operations to perform:
  Apply all migrations: admin, auth, blog, contenttypes, sessions
Running migrations:
  Applying blog.0001_initial... OK
```

По умолчанию Django работает с SQLite — при первом запуске `migrate` файл базы данных создаётся автоматически. Просматривать содержимое базы можно через [DB Browser for SQLite](https://sqlitebrowser.org/).

**Документация:**

- [Миграции — введение](https://docs.djangoproject.com/en/5.2/topics/migrations/)
- [Команды manage.py](https://docs.djangoproject.com/en/5.2/ref/django-admin/)

---

Для задания по этой практике используется модель данных об автовладельцах. Схема базы данных:

![Рисунок 2. Модель данных в проекте](img/practice1/image5.png)

Таблицы и атрибуты именуйте только на латинице. Обратите внимание на внешние ключи, поля выбора и правильное оформление ассоциативной сущности (промежуточной модели).

#### Практическое задание 2.1

!!! task "Практическое задание 2.1"
    В проекте создайте модель данных об автовладельцах в соответствии с рисунком 2.

После создания моделей необходимо выполнить миграции, чтобы Django синхронизировал схему базы данных с кодом.

#### Практическое задание 2.2

!!! task "Практическое задание 2.2"
    Создайте миграции и примените их к базе данных:
    ```
    python manage.py makemigrations
    python manage.py migrate
    ```

---

## 4. Админ-панель

Django Admin — встроенный интерфейс для управления данными: создание, просмотр, редактирование, удаление записей. Генерируется автоматически на основе моделей.

Чтобы модель появилась в панели, её нужно зарегистрировать в `admin.py` приложения:

```python
from django.contrib import admin
from .models import CarOwner

admin.site.register(CarOwner)  # (1)!
```

1. `admin.site` — единственный экземпляр админ-сайта проекта. Регистрация модели строит для неё интерфейс автоматически: список записей, форму добавления и редактирования, поиск — на основе полей модели, без единой строчки HTML.

Зарегистрировать можно любое количество моделей. После регистрации все CRUD-операции над записями будут доступны через веб-интерфейс без написания дополнительного кода.

Для входа в панель нужен суперпользователь:

```
python manage.py createsuperuser
```

!!! note
    При вводе пароля символы не отображаются — это нормально, они просто скрыты.

Запуск сервера:

```
python manage.py runserver
```

После запуска панель доступна по адресу [127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).

**Документация:**

- [Django Admin — официальная документация](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/)
- [Кастомизация Django Admin](https://docs.djangoproject.com/en/5.2/ref/contrib/admin/#modeladmin-objects)

#### Практическое задание 3

!!! task "Практическое задание 3"
    1. Зарегистрируйте все таблицы модели в `admin.py` приложения.
    2. Создайте суперпользователя.
    3. Запустите сервер и войдите в панель администратора.
    4. Добавьте двух владельцев автомобилей и 4 автомобиля. Свяжите каждого владельца минимум с тремя автомобилями так, чтобы не было пересечений по датам владения и продажи.

---

## 5. Контроллеры (Views)

Контроллер — центральный компонент архитектуры MVC. В Django логика обработки запросов хранится в файлах `views.py`.

View (представление) — это функция или класс, которые:
1. Получают HTTP-запрос (`HttpRequest`).
2. Обращаются к модели за данными.
3. Передают данные в HTML-шаблон.
4. Возвращают HTTP-ответ (`HttpResponse`).

Представление всегда обязано вернуть объект `HttpResponse` (или исключение, например `Http404`).

Пример минимального представления из документации:

```python
from django.http import HttpResponse

def my_view(request):
    return HttpResponse("Hello, world!")
```

Для передачи данных из модели в шаблон используется функция `render()`:

```python
from django.shortcuts import render, get_object_or_404
from .models import CarOwner

def owner_detail(request, owner_id):  # (1)!
    owner = get_object_or_404(CarOwner, pk=owner_id)  # (2)!
    return render(request, 'owner.html', {'owner': owner})  # (3)!
```

1. `owner_id` приходит из URL-паттерна (см. раздел 6) — Django сам извлекает его и передаёт функции именованным аргументом.
2. `get_object_or_404` эквивалентен вызову `CarOwner.objects.get(pk=owner_id)` с обработкой исключения `DoesNotExist`: если записи нет, клиент получит корректную страницу с кодом 404, а не необработанное исключение и `500 Internal Server Error`.
3. Третий аргумент `render()` — словарь контекста. Ключ `'owner'` становится именем переменной внутри шаблона `owner.html`.

В шаблоне `owner.html` данные доступны через переменную `owner`:

```html
<p>{{ owner.first_name }} {{ owner.last_name }}</p>
```

**Документация:**

- [Введение в представления (views)](https://docs.djangoproject.com/en/5.2/topics/http/views/)
- [Функция render()](https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/#render)
- [get_object_or_404()](https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/#get-object-or-404)
- [Обработка исключения Http404](https://docs.djangoproject.com/en/5.2/topics/http/views/#the-http404-exception)

#### Практическое задание 4

!!! task "Практическое задание 4"
    Создайте в `views.py` представление, которое выводит из базы данных информацию о владельце автомобиля по его идентификатору.

    Создайте шаблон `templates/owner.html`, который отображает поля, переданные из представления.

---

## 6. Адресация (URLs)

URL-маршрутизация в Django работает через файл `urls.py`. Каждый URL-паттерн связывает адрес с конкретным представлением.

Структура: в проекте есть главный `urls.py` (рядом с `settings.py`), который включает `urls.py` приложений:

```python
# urls.py проекта (blogfspo/urls.py)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('project_first_app.urls')),  # (1)!
]
```

1. `include()` подключает список маршрутов приложения по префиксу `''` (то есть без изменений). Если бы вместо `''` был указан `'app/'`, все адреса приложения оказались бы вложены под `/app/...` — сам `urls.py` приложения при этом менять не пришлось бы.

В `urls.py` приложения описываются конкретные маршруты:

```python
# urls.py приложения
from django.urls import path
from . import views

urlpatterns = [
    path('owner/<int:owner_id>/', views.owner_detail),  # (1)!
]
```

1. `<int:owner_id>` — конвертер типов. Django извлечёт из этой части URL целое число, отклонив запрос (вернёт 404) для нечислового значения, и передаст его функции `owner_detail` как именованный аргумент `owner_id`.

**Документация:**

- [URL dispatcher — полная документация](https://docs.djangoproject.com/en/5.2/topics/http/urls/)
- [Конвертеры типов в URL](https://docs.djangoproject.com/en/5.2/topics/http/urls/#path-converters)
- [include() и разбивка URL по приложениям](https://docs.djangoproject.com/en/5.2/topics/http/urls/#including-other-urlconfs)

#### Практическое задание 5

!!! task "Практическое задание 5"
    1. Создайте файл `urls.py` в папке приложения.
    2. Подключите его к главному `urls.py` проекта через `include()`.
    3. Опишите URL-маршрут, который принимает идентификатор владельца и вызывает представление из задания 4.

    Ожидаемый результат: страница `127.0.0.1:8000/owner/1` показывает информацию о первом владельце автомобилей.
