# Практическое занятие №3

## Расширение пользователя

---

## 1. Расширение пользовательской модели

В Django пользователь по умолчанию имеет ограниченный набор атрибутов. Почти в любом проекте возникает необходимость добавить новых атрибутов. Существует 4 способа сделать это.

| Способ | Новые поля в БД | Когда использовать |
|--------|-----------------|--------------------|
| **Proxy-модель** | Нет | Нужно изменить поведение (сортировку, методы), не затрагивая схему БД |
| **OneToOneField (user profile)** | Да, отдельная таблица | Нужны доп. поля, не связанные с аутентификацией (дата рождения, аватар и т.п.) |
| **AbstractBaseUser** | Да, замена таблицы users | Нужна нестандартная аутентификация (вход по email вместо username) |
| **AbstractUser** | Да, расширение таблицы users | Стандартная аутентификация устраивает, но нужны доп. поля прямо в модели пользователя |

**Документация:**

- [Подробное сравнение всех 4 способов (Habr)](https://habr.com/ru/post/313764/#AbstractUser)
- [Django — Customizing authentication](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/)
- [Django — Substituting a custom User model](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#substituting-a-custom-user-model)

---

### Простое расширение модели (proxy)

Прокси-модель не создаёт новых таблиц — используется, чтобы изменить поведение существующей модели (упорядочение по умолчанию, дополнительные методы, свой менеджер запросов), не трогая схему БД.

```python
from django.contrib.auth.models import User

class MyUser(User):
    class Meta:
        proxy = True  # (1)!
        ordering = ['username']  # (2)!

    def get_display_name(self):
        return self.get_full_name() or self.username
```

1. `proxy = True` — ключевая строка: без неё `MyUser(User)` создал бы новую таблицу через multi-table inheritance (со связью один-к-одному к `auth_user`), а не работал бы с той же таблицей.
2. `ordering` в `Meta` прокси-модели переопределяет сортировку по умолчанию только при обращении через `MyUser.objects` — запросы через исходный `User.objects` её не используют.

**Документация:** [Proxy models](https://docs.djangoproject.com/en/5.2/topics/db/models/#proxy-models)

---

### Связь один-к-одному (user profiles)

Отдельная модель со своей таблицей, связанная с пользователем через `OneToOneField` — «пользовательский профиль». Хранит информацию, не связанную с аутентификацией: дату рождения, аватар, телефон и т.п.

```python
from django.conf import settings
from django.db import models

class UserProfile(models.Model):
    user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)  # (1)!
    birth_date = models.DateField(null=True, blank=True)
    phone = models.CharField(max_length=20, blank=True)
    bio = models.TextField(blank=True)
```

1. `settings.AUTH_USER_MODEL` вместо прямого импорта `User` — модель пользователя в проекте может быть переопределена (см. раздел 2), и код профиля не должен зависеть от того, какая именно. `OneToOneField` — тот же `ForeignKey`, но с дополнительным ограничением уникальности: одному пользователю соответствует не более одной записи `UserProfile`.

**Документация:** [OneToOneField](https://docs.djangoproject.com/en/5.2/ref/models/fields/#onetoonefield)

---

### Расширение AbstractBaseUser

Совершенно новая модель пользователя, унаследованная от `AbstractBaseUser`, — нужна, когда требуется нестандартная аутентификация: вход по email вместо username, другая логика хэширования паролей и т.п. Требует изменений в `settings.py` и должна выполняться в начале проекта — существенно влияет на схему БД.

!!! warning "Сложный способ"
    `AbstractBaseUser` требует вручную определить поля, менеджер (`BaseUserManager`) и ряд обязательных атрибутов (`USERNAME_FIELD`, `REQUIRED_FIELDS`). Выбирать его стоит только при реальной необходимости изменить механизм аутентификации.

**Документация:** [AbstractBaseUser](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#django.contrib.auth.models.AbstractBaseUser)

---

### Расширение AbstractUser

Новая модель, унаследованная от `AbstractUser`, — подходит, когда стандартная аутентификация устраивает, но нужны дополнительные поля прямо в модели пользователя, без отдельной таблицы-профиля (как в варианте 2). Тоже требует изменений в `settings.py` и должна быть сделана в начале проекта.

!!! tip "Лучшая практика"
    Лучшая практика — расширять модель пользователя через `AbstractUser`.

---

## 2. Реализация через AbstractUser

### Шаг 1 — Создать модель в `models.py`

```python
from django.db import models
from django.contrib.auth.models import AbstractUser


class User(AbstractUser):  # (1)!
    name = models.CharField(max_length=100, blank=True, null=True)
```

1. `AbstractUser` — абстрактный класс: у него нет собственной таблицы в базе данных. Указанная здесь `User` становится конкретной моделью со своей таблицей, наследующей все поля стандартного пользователя (`username`, `email`, `password`, `is_staff` и т.д.) плюс `name`.

В этом примере добавлено одно поле `name`. По аналогии можно добавить любые другие поля — Django добавит их в таблицу пользователей при миграции.

### Шаг 2 — Подключить модель в `settings.py`

```python
AUTH_USER_MODEL = 'your_app.User'
```

Замените `your_app` на имя вашего приложения. Без этой строки Django продолжит использовать стандартную модель.

!!! warning
    `AUTH_USER_MODEL` нужно задать **до первой миграции**. Изменить его позже в уже работающем проекте крайне сложно — это влечёт пересоздание связанных таблиц.

### Шаг 3 — Ссылаться на модель пользователя в других моделях

Не используйте `User` напрямую через import — это сломается, если модель переопределена. Используйте одну из двух форм:

```python
# Вариант 1: через settings.AUTH_USER_MODEL (предпочтительно в ForeignKey)
from django.conf import settings
from django.db import models

class Car(models.Model):
    owner = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)  # (1)!


# Вариант 2: через get_user_model() (когда нужен сам класс модели)
from django.contrib.auth import get_user_model

User = get_user_model()  # (2)!

class Car(models.Model):
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
```

1. `settings.AUTH_USER_MODEL` — строка вида `'app_label.User'`. Django поддерживает отложенное разрешение `ForeignKey` по такой строке, поэтому связь корректно установится независимо от порядка загрузки приложений.
2. `get_user_model()` возвращает сам класс модели, и вызывать её можно только после того, как все приложения загружены, — на уровне модуля, вне функций и методов классов, такой вызов небезопасен. Поэтому в полях моделей предпочтителен вариант 1.

!!! info "Когда что использовать"
    `settings.AUTH_USER_MODEL` — строка, работает в момент объявления класса модели (безопаснее для `ForeignKey`).
    `get_user_model()` — возвращает сам класс, используется когда нужно обращаться к модели в коде (не в полях).

**Документация:**

- [AbstractUser](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#django.contrib.auth.models.AbstractUser)
- [get_user_model()](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#django.contrib.auth.get_user_model)
- [Referencing the User model](https://docs.djangoproject.com/en/5.2/topics/auth/customizing/#referencing-the-user-model)

---

#### Практическое задание

!!! task "Практическое задание"
    Сделайте «Владельца автомобиля» пользователем — расширьте модель пользователя его атрибутами. О пользователе должна храниться следующая информация:

    - номер паспорта;
    - домашний адрес;
    - национальность.

    Дополнительно:

    - Отобразите новые поля пользователя в Django Admin.
    - Отредактируйте код из предыдущих работ так, чтобы выводилась информация о пользователях.
    - Реализуйте интерфейс создания пользователя с новыми атрибутами.
