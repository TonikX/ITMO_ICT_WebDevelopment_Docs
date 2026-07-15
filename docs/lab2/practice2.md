# Практическое занятие №2.2

---

## 1. Связь «Многие ко многим»

Связь M2M в Django реализуется двумя способами.

**Автоматическое создание.** Django сам создаёт промежуточную таблицу. Достаточно объявить `ManyToManyField` в одной из моделей:

```python
class Car(models.Model):
    brand = models.CharField(max_length=50)
    owners = models.ManyToManyField('CarOwner')  # (1)!
```

1. Модель `CarOwner` передана строкой, а не именем класса — на момент чтения этой строки интерпретатором Python класс `CarOwner` ещё может быть не объявлен ниже по файлу. Django разрешает такие «ленивые» ссылки самостоятельно, уже после загрузки всех моделей приложения.

Django создаст таблицу `app_car_owners` (имя складывается из таблицы модели и имени поля `owners`) с колонками `car_id` и `carowner_id`. Этот вариант подходит, когда у связи нет своих атрибутов.

**Ассоциативная сущность.** Если отношение «многие ко многим» обладает собственными атрибутами, оно моделируется через явную ассоциативную сущность — отдельную модель с двумя внешними ключами и дополнительными полями. В Django она подключается через параметр `through`:

```python
class CarOwner(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)

    def __str__(self):
        return f'{self.first_name} {self.last_name}'


class Car(models.Model):
    brand = models.CharField(max_length=50)
    model_name = models.CharField(max_length=50)
    owners = models.ManyToManyField(CarOwner, through='Ownership')  # (1)!

    def __str__(self):
        return f'{self.brand} {self.model_name}'


class Ownership(models.Model):
    owner = models.ForeignKey(CarOwner, on_delete=models.CASCADE)
    car = models.ForeignKey(Car, on_delete=models.CASCADE)
    start_date = models.DateField()
    end_date = models.DateField(null=True, blank=True)  # (2)!
```

1. Здесь `CarOwner` указан классом напрямую, а не строкой — это допустимо, поскольку класс `CarOwner` уже объявлен выше по файлу к моменту объявления `Car`.
2. `null=True` разрешает базе данных хранить `NULL` в этом столбце. `blank=True` разрешает форме принимать пустое значение. Для необязательного поля требуются оба параметра одновременно: без `null=True` сохранение записи с пустым значением завершится ошибкой на уровне базы данных, а без `blank=True` форма будет считать поле обязательным и отклонит пустой ввод.

В данном случае Django не генерирует промежуточную таблицу автоматически — её роль выполняет модель `Ownership`. Навигация через `owners` по-прежнему доступна, однако добавление связей через `.add()` невозможно: экземпляр ассоциативной сущности создаётся явно с указанием всех её атрибутов.

**Источники:**

- [Django docs — ManyToManyField](https://docs.djangoproject.com/en/5.2/ref/models/fields/#manytomanyfield)
- [Django docs — промежуточные модели (through)](https://docs.djangoproject.com/en/5.2/topics/db/models/#extra-fields-on-many-to-many-relationships)
- [Django docs — примеры M2M-запросов](https://docs.djangoproject.com/en/5.2/topics/db/examples/many_to_many/)

#### Практическое задание 1

!!! task "Практическое задание 1"
    Правильно настройте связь между автомобилем, владением и владельцем. У владения есть дата начала и дата окончания — используйте промежуточную модель.

---

## 2. Представления

На практике 2.1 было написано первое представление — функция, принимающая `HttpRequest` и возвращающая HTML через шаблон. Здесь разберём оба типа представлений подробнее.

### Пример без шаблона

Представление не обязано рендерить шаблон — оно может вернуть данные напрямую через `HttpResponse`:

```python
# views.py
from django.http import HttpResponse
import datetime

def example_view(request):  # (1)!
    now = datetime.datetime.now()
    html = f'<p>Текущее время: {now}</p>'
    return HttpResponse(html)  # (2)!
```

1. Первый параметр любого FBV — объект `HttpRequest`, даже если функция им не пользуется: Django передаёт его при каждом вызове представления.
2. `HttpResponse` по умолчанию отправляет `Content-Type: text/html` — этого достаточно, чтобы браузер отрисовал переданную строку как HTML, без единого шаблона.

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('time/', views.example_view),
]
```

Отличие от практики 2.1 в том, что функция `render()` не вызывается — HTML формируется прямо в Python и отправляется клиенту.

Результат по адресу `http://127.0.0.1:8000/time/`:

![Результат вызова example_view](img/practice2/image14.png)


В Django представления бывают двух видов:

![Сравнение FBV и CBV](img/practice2/image13.jpg)

| | **FBV** (Function-Based Views) | **CBV** (Class-Based Views) |
|---|---|---|
| Синтаксис | Обычная функция Python | Класс, унаследованный от `View` или generic-класса |
| HTTP-методы | Ветвление через `if request.method` | Отдельные методы `get()`, `post()` |
| Повторное использование | Декораторы | Mixins и наследование |
| CRUD | Пишется вручную | Готовые generic views (`ListView`, `CreateView` и т.д.) |

**Документация:**

- [Function-based views](https://docs.djangoproject.com/en/5.2/topics/http/views/)
- [Class-based views — введение](https://docs.djangoproject.com/en/5.2/topics/class-based-views/intro/)

---

### Представления на основе функций (FBV)

FBV принимает `HttpRequest` и возвращает `HttpResponse`. Реализует все четыре операции CRUD: Create, Read, Update, Delete.

Разберём полный пример: модель → регистрация в admin → представление → шаблон → маршрут.

**`models.py`**

```python
from django.db import models

class ExampleModel(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()

    def __str__(self):
        return self.title
```

После создания модели выполните миграции:

```
python manage.py makemigrations
python manage.py migrate
```

**`admin.py`** — регистрация модели:

```python
from django.contrib import admin
from .models import ExampleModel

admin.site.register(ExampleModel)
```

Добавьте несколько записей через панель администратора (`/admin/`):

![Содержание таблицы в админ-панели](img/practice2/image2.png)

**`views.py`** — функция, возвращающая список объектов:

```python
from django.shortcuts import render
from .models import ExampleModel

def list_view(request):
    context = {}
    context['dataset'] = ExampleModel.objects.all()  # (1)!
    return render(request, 'list_view.html', context)
```

1. `objects.all()` возвращает `QuerySet`, а не список — запрос к базе данных ещё не выполнен. Он выполнится лениво, только когда шаблон начнёт перебирать `dataset` через `{% for %}`.

Функция `render()` принимает три аргумента: запрос, имя шаблона и словарь `context` с данными для шаблона.

---

#### Контекст и шаблонный язык Django

Контекст — это обычный Python-словарь. Каждый его ключ становится переменной в шаблоне. Всё, что нужно передать из Python в HTML, кладётся в этот словарь.

**Вывод переменных** — двойные фигурные скобки:

```django
{{ obj }}              {# строковое представление объекта (__str__) #}
{{ obj.name }}         {# атрибут объекта, ключ словаря или индекс списка #}
{{ obj.get_absolute_url }}  {# вызов метода без аргументов #}
```

**Фильтры** — трансформации значения через `|`:

```django
{{ name|upper }}            {# В ВЕРХНИЙ РЕГИСТР #}
{{ name|lower|title }}      {# цепочка фильтров #}
{{ objects|length }}        {# количество элементов #}
{{ date|date:"d.m.Y" }}     {# форматирование даты #}
{{ text|truncatewords:20 }} {# первые 20 слов #}
```

**Теги** — логика через `{% %}`:

```django
{% for obj in objects %}
  <li>{{ obj.name }}</li>
{% empty %}
  <li>Список пуст</li>
{% endfor %}

{% if user.is_authenticated %}
  <p>Привет, {{ user.username }}</p>
{% elif user.is_staff %}
  <p>Сотрудник</p>
{% else %}
  <p>Гость</p>
{% endif %}

<a href="{% url 'example_list' %}">К списку</a>
```

**Наследование шаблонов** — позволяет не дублировать общую структуру страницы:

```django
{# base.html — базовый шаблон #}
<html>
<body>
  <nav>...</nav>
  {% block content %}{% endblock %}
</body>
</html>

{# list_view.html — дочерний шаблон #}
{% extends 'base.html' %}

{% block content %}
  <ul>
    {% for obj in objects %}
      <li>{{ obj.name }}</li>
    {% endfor %}
  </ul>
{% endblock %}
```

!!! info "Важно про `{% url %}`"
    Тег `{% url 'name' %}` генерирует URL по имени маршрута, заданному в `urls.py` через параметр `name=`. Это надёжнее хардкода — при изменении URL-паттерна все ссылки обновятся автоматически.

**Источники:**

- [Django template language — полный справочник](https://docs.djangoproject.com/en/5.2/ref/templates/language/)
- [Built-in template tags and filters](https://docs.djangoproject.com/en/5.2/ref/templates/builtins/)
- [Real Python — Django Templates: Built-in Tags and Filters](https://realpython.com/django-templates-tags-filters/)

---

**`templates/list_view.html`**

```html
<!DOCTYPE html>
<html>
<body>
  <h1>Список объектов</h1>
  <div class="main">
    {% for data in dataset %}
      {{ data.title }}<br>
      {{ data.description }}<br>
      <hr>
    {% endfor %}
  </div>
</body>
</html>
```

**`urls.py`**

```python
from django.urls import path
from . import views

urlpatterns = [
    path('example_list/', views.list_view),
]
```

Результат по адресу `http://localhost:8000/example_list/`:

![Результат вывода списка объектов](img/practice2/image11.png)

Аналогично строятся FBV для создания, обновления и удаления — меняется только логика внутри функции и шаблон.

**Документация:**

- [render()](https://docs.djangoproject.com/en/5.2/topics/http/shortcuts/#render)
- [QuerySet API](https://docs.djangoproject.com/en/5.2/ref/models/querysets/)

---

### Представления на основе классов (CBV)

CBV реализуют те же операции, но через классы. Преимущества:

- разные HTTP-методы (GET, POST) реализуются отдельными методами класса, без ветвления;
- через миксины и наследование легко переиспользовать логику;
- generic views (`ListView`, `DetailView` и т.д.) берут на себя рутину — меньше кода.

Каждый generic view — это цепочка миксинов, каждый из которых отвечает за свою часть работы: выборку данных, формирование контекста, рендер шаблона. Понять, что именно делает конкретный класс, проще через [ccbv.co.uk](https://ccbv.co.uk/) — там любой CBV разложен по методам с объяснением каждого.

**Источники:**

- [Classy Class-Based Views — ccbv.co.uk](https://ccbv.co.uk/)
- [Simple is Better Than Complex — CBV vs FBV](https://simpleisbetterthancomplex.com/article/2017/03/21/class-based-views-vs-function-based-views.html)
- [LearnDjango — Django Best Practices: FBV vs CBV](https://learndjango.com/tutorials/django-best-practices-function-based-views-vs-clas)

#### Список объектов — `ListView`

`ListView` выбирает все объекты модели и передаёт их в шаблон под именем `object_list` (или `<modelname>_list`).

```python
# views.py
from django.views.generic.list import ListView
from .models import ExampleModel

class ExampleList(ListView):
    model = ExampleModel  # (1)!
    template_name = 'cvb_list_view.html'  # (2)!
```

1. Достаточно указать только модель: `ListView` сам построит запрос `ExampleModel.objects.all()` и передаст результат в шаблон.
2. Без явного `template_name` `ListView` искал бы шаблон по маске `<app_name>/examplemodel_list.html` — именно такое имя используется по умолчанию в примерах ниже с `Publisher` и `Book`.

```python
# urls.py
from django.urls import path
from .views import ExampleList

urlpatterns = [
    path('cvb_example/', ExampleList.as_view()),
]
```

```html
<!-- templates/cvb_list_view.html -->
<ul>
  {% for object in object_list %}
    <li>{{ object.title }}</li>
    <li>{{ object.description }}</li>
    <hr/>
  {% empty %}
    <li>No objects yet.</li>
  {% endfor %}
</ul>
```

Результат по адресу `http://localhost:8000/cvb_example/`:

![Результат ListView](img/practice2/image10.png)

**Документация:** [ListView](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-display/#listview)

Для следующих примеров понадобятся две связанные модели:

```python
# models.py
class Publisher(models.Model):
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)
    birthdate = models.DateField()

    def __str__(self):
        return '{} {}'.format(self.first_name, self.last_name)


class Book(models.Model):
    name = models.CharField(max_length=100)
    desc = models.CharField(max_length=200)
    publisher = models.ForeignKey(Publisher, on_delete=models.CASCADE)  # (1)!

    def __str__(self):
        return '{}, {}'.format(self.name, self.publisher)  # (2)!
```

1. Каждая книга ссылается ровно на одного издателя — связь 1:М, как `Owner`/`Dog` в практике 2.1.
2. `self.publisher` в f-строке вызывает `__str__` модели `Publisher`, а не выводит `Publisher object (1)`. Метод `__str__` поэтому определяется у каждой модели, которую предполагается представлять в виде текста — в шаблоне, в админке, в логах.

Ниже примеры для `Publisher` ссылаются на список издателей — заведите его сразу, чтобы ссылки `publisher_list` были рабочими:

```python
# views.py
from django.views.generic import ListView
from .models import Publisher

class PublisherListView(ListView):
    model = Publisher
```

```python
# urls.py
from .views import PublisherListView

urlpatterns = [
    path('publisher/list/', PublisherListView.as_view(), name='publisher_list'),
]
```

По умолчанию `ListView` ищет шаблон `<app_name>/publisher_list.html`.

**Документация:** [ListView](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-display/#listview)

#### Один объект — `DetailView`

`DetailView` находит объект по первичному ключу из URL и передаёт его в шаблон как `object`.

```python
# views.py
from django.views.generic import DetailView
from .models import Publisher

class PublisherDetailView(DetailView):
    model = Publisher
```

```python
# urls.py
from django.urls import path
from .views import PublisherDetailView

urlpatterns = [
    path('publisher/<int:pk>/', PublisherDetailView.as_view()),
]
```

По умолчанию generic view ищет шаблон по маске `<app_name>/<model_name>_detail.html`. Создайте папку с именем приложения внутри `templates/` и положите шаблон туда:

```html
<!-- templates/project_first_app/publisher_detail.html -->
<h1>{{ object }}</h1>
<p><strong>Дата рождения:</strong> {{ object.birthdate }}</p>
<a href="/publisher/list/">Назад</a>
```

Результат по адресу `http://127.0.0.1:8000/publisher/1/`:

![Результат DetailView](img/practice2/image7.png)

**Документация:** [DetailView](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-display/#detailview)

#### Переопределение `get_queryset()`

Иногда нужно не просто вернуть все объекты, а отфильтровать их по параметрам запроса. Для этого в CBV переопределяется метод `get_queryset()`.

Пример: список книг, отфильтрованных по id издателя из GET-параметра:

```python
# views.py
from django.views.generic import ListView
from .models import Book

class BookListView(ListView):
    model = Book
    template_name = 'book_list.html'
    queryset = Book.objects.all()  # (1)!

    def get_queryset(self):  # (2)!
        publisher = self.request.GET.get('publisher')  # (3)!
        if publisher:
            try:
                return self.queryset.filter(publisher=int(publisher))  # (4)!
            except ValueError:
                return Book.objects.none()  # (5)!
        return self.queryset
```

1. Атрибут `queryset` здесь избыточен рядом с `model = Book`: без переопределения `get_queryset()` ниже `ListView` построил бы тот же запрос самостоятельно. Он оставлен как объект, на который ссылается `self.queryset` внутри переопределённого метода.
2. `get_queryset()` вызывается при каждом GET-запросе и должен вернуть `QuerySet`, который попадёт в шаблон как `object_list`. Переопределение этого метода позволяет добавить фильтрацию, не изменяя остальную логику `ListView`.
3. `self.request` — доступен в любом методе CBV после диспетчеризации; `GET.get('publisher')` возвращает строку или `None`, если параметра нет в URL.
4. `filter(publisher=int(publisher))` — фильтр по `ForeignKey` принимает как объект `Publisher`, так и его `id`; здесь используется `id` из строки GET-параметра.
5. Если `publisher` не приводится к `int` (например, в URL передано нечисловое значение), `ValueError` перехватывается, и вместо ошибки 500 view вернёт пустой список — `Book.objects.none()` создаёт `QuerySet`, который ничего не запрашивает у базы данных.

```python
# urls.py
urlpatterns = [
    path('book/list/', BookListView.as_view()),
]
```

```html
<!-- templates/book_list.html -->
<h1>Книги</h1>
<a href="/book/create/">Добавить</a>
<ul>
  {% for book in object_list %}
    <li>
      <strong>{{ book.name }}</strong>
      — <a href="/book/{{ book.id }}/update/">Редактировать</a>
      | <a href="/book/{{ book.id }}/delete/">Удалить</a>
      <p>{{ book.desc }}</p>
      <p>Издатель: <a href="/publisher/{{ book.publisher.id }}/">{{ book.publisher }}</a></p>
    </li>
  {% empty %}
    <li>Книг пока нет.</li>
  {% endfor %}
</ul>
```

Результат без параметров:

![Результат без параметров](img/practice2/image12.png)

Результат с параметром `?publisher=1`:

![Результат с параметрами](img/practice2/image9.png)

**Документация:**

- [get_queryset()](https://docs.djangoproject.com/en/5.2/ref/class-based-views/mixins-multiple-object/#django.views.generic.list.MultipleObjectMixin.get_queryset)
- [Generic display views](https://docs.djangoproject.com/en/5.2/topics/class-based-views/generic-display/)
- [Репозиторий с примерами views](https://github.com/kantegory/mentoring/tree/master/01_views_examples)

#### Практическое задание 2

!!! task "Практическое задание 2"
    1. Реализуйте вывод всех владельцев **функционально** (FBV). Добавьте данные минимум о трёх владельцах. Нужны контроллер (views) и шаблоны (templates).
    2. Реализуйте вывод всех автомобилей, вывод автомобиля по id и обновление **на основе классов** (CBV). Добавьте данные минимум о трёх автомобилях. Нужны контроллер (views) и шаблоны (templates).

---

## 3. Формы

Форма — интерфейс для создания и редактирования данных. Django предоставляет класс `ModelForm`, который автоматически генерирует форму на основе модели: поля формы создаются из полей модели, валидация тоже берётся из модели.

Метод `is_valid()` делает три вещи: проверяет заполненность обязательных полей, запускает валидаторы и сохраняет очищенные данные в `form.cleaned_data`. Если валидация провалилась — форма с ошибками рендерится заново, Django сам подставляет сообщения об ошибках рядом с полями.

В шаблоне форму можно вывести тремя встроенными способами:

```django
{{ form.as_p }}      {# каждое поле в <p> #}
{{ form.as_ul }}     {# каждое поле в <li> #}
{{ form.as_table }}  {# каждое поле в <tr> #}
```

Или вручную — для полного контроля над вёрсткой:

```django
{% for field in form %}
  <div class="field">
    {{ field.label_tag }}
    {{ field }}
    {% if field.errors %}
      <p class="error">{{ field.errors }}</p>
    {% endif %}
  </div>
{% endfor %}
```

**Источники:**

- [Simple is Better Than Complex — A Complete Beginner's Guide to Django, Part 6 (Forms)](https://simpleisbetterthancomplex.com/series/2017/10/09/a-complete-beginners-guide-to-django-part-6.html)
- [LearnDjango — Forms](https://learndjango.com/courses/django-for-beginners/chapter-7-forms/)

### 3.1 Форма на основе функций (FBV)

Три части: `forms.py`, `views.py`, шаблон.

**`forms.py`**

```python
from django import forms
from .models import ExampleModel

class ExampleForm(forms.ModelForm):
    class Meta:
        model = ExampleModel  # (1)!
        fields = ['title', 'description']  # (2)!
```

1. `ModelForm` строит поля формы и правила валидации из полей указанной модели — отдельно описывать `title = forms.CharField(...)` не нужно.
2. Явный список полей обязателен: без него `ModelForm` выбросит исключение при определении класса. Перечислять все поля модели не обязательно — форма будет работать только с указанными.

**`views.py`** — обработка GET (показать пустую форму) и POST (сохранить данные):

```python
from django.shortcuts import render, redirect
from .forms import ExampleForm

def create_view(request):
    if request.method == 'POST':
        form = ExampleForm(request.POST)  # (1)!
        if form.is_valid():  # (2)!
            form.save()  # (3)!
            return redirect('example_list')  # (4)!
    else:
        form = ExampleForm()  # (5)!
    return render(request, 'create_view.html', {'form': form})
```

1. `request.POST`, переданный первым аргументом, делает форму «связанной» (bound) с данными — только в этом состоянии она способна их валидировать. Без аргументов, как в ветке `else`, форма остаётся несвязанной: набором полей для отрисовки, без значений.
2. `is_valid()` запускает валидаторы всех полей; при успешной валидации данные сохраняются в `form.cleaned_data`. Если валидация не пройдена, условный блок не выполняется, и функция доходит до заключительного `render()` с той же формой, уже содержащей описания ошибок.
3. `form.save()` у `ModelForm` создаёт (или обновляет) объект модели и сразу сохраняет его в базу данных — отдельно вызывать `ExampleModel.objects.create()` не требуется.
4. После успешного сохранения выполняется редирект, а не прямой `render()`. Это защита от повторной отправки формы: без редиректа повторная загрузка страницы браузером отправила бы тот же POST-запрос ещё раз и создала бы дубликат записи.
5. Пустая `ExampleForm()` — форма для GET-запроса, когда пользователь только открывает страницу и данные ещё не вводились.

**`templates/create_view.html`**

```html
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Сохранить</button>
</form>
```

`{% csrf_token %}` — обязательный тег защиты от CSRF-атак. Без него Django отклонит POST-запрос.

**`urls.py`**

```python
urlpatterns = [
    path('example_create/', views.create_view, name='example_create'),
]
```

Страница по адресу `http://localhost:8000/example_create/`:

![Форма создания объекта](img/practice2/image8.png)

После заполнения и отправки:

![Проверка формы](img/practice2/image4.png)

**Документация:**

- [ModelForm](https://docs.djangoproject.com/en/5.2/topics/forms/modelforms/)
- [Работа с формами в Django](https://docs.djangoproject.com/en/5.2/topics/forms/)
- [csrf_token](https://docs.djangoproject.com/en/5.2/ref/csrf/)

---

### 3.2 Формы на основе классов (CBV)

Generic views из `django.views.generic.edit` автоматически связывают модель с формой и обрабатывают GET/POST — не нужно писать это вручную.

#### 3.2.1 Обновление объекта — `UpdateView`

`UpdateView` находит объект по `pk` из URL, показывает форму с заполненными данными и сохраняет изменения.

```python
# views.py
from django.views.generic.edit import UpdateView
from .models import Publisher

class PublisherUpdateView(UpdateView):
    model = Publisher
    fields = ['first_name', 'last_name', 'birthdate']  # (1)!
    template_name = 'update_view.html'
    success_url = '/publisher/list/'  # (2)!
```

1. В отличие от `ModelForm`, где список полей задаётся в `Meta`, у `UpdateView` (и `CreateView`) он указывается прямо атрибутом класса — `UpdateView` строит форму сам, без отдельного `forms.py`.
2. `success_url` обязателен для `UpdateView`/`CreateView`/`DeleteView`, если модель не определяет `get_absolute_url()`: без него после сохранения Django не будет знать, куда перенаправить пользователя, и выбросит исключение.

В `fields` — список полей, которые подлежат редактированию. В `success_url` — куда перенаправить после успешного сохранения.

```python
# urls.py
urlpatterns = [
    path('publisher/<int:pk>/update/', PublisherUpdateView.as_view()),
]
```

`<int:pk>` — конвертер: Django извлечёт число из URL и передаст его в view для поиска нужной записи.

```html
<!-- templates/update_view.html -->
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Сохранить</button>
</form>
```

Результат по адресу `http://127.0.0.1:8000/1/update/`:

![Результат UpdateView](img/practice2/image3.png)

**Документация:** [UpdateView](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-editing/#updateview)

#### 3.2.2 Создание объекта — `CreateView`

`CreateView` автоматически показывает пустую форму и сохраняет новый объект. По умолчанию ищет шаблон `<app_name>/<model_name>_form.html`; можно указать явно через `template_name`.

**Пример 1 — модель `ExampleModel`:**

```python
# views.py
from django.views.generic.edit import CreateView
from django.urls import reverse_lazy
from .models import ExampleModel

class ExampleCreate(CreateView):
    model = ExampleModel
    fields = ['title', 'description']
    template_name = 'cvb_create_view.html'  # (1)!
    success_url = '/cvb_example/'
```

1. `CreateView` и `UpdateView` используют один и тот же шаблон и для GET (пустая/заполненная форма), и для повторного показа формы с ошибками после неудачного POST — отдельного представления для каждого случая писать не нужно.

```python
# urls.py
urlpatterns = [
    path('cvb_example_create/', ExampleCreate.as_view()),
]
```

```html
<!-- templates/cvb_create_view.html -->
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Создать</button>
</form>
```

Страница по адресу `http://localhost:8000/cvb_example_create`:

![Страница CreateView (ExampleModel)](img/practice2/image1.png)

**Пример 2 — модель `Publisher`:**

```python
# views.py
class PublisherCreateView(CreateView):
    model = Publisher
    fields = ['first_name', 'last_name', 'birthdate']
    success_url = '/publisher/list/'
```

```python
# urls.py
urlpatterns = [
    path('publisher/create/', PublisherCreateView.as_view()),
]
```

Результат по адресу `http://127.0.0.1:8000/publisher/create/`:

![Страница CreateView (Publisher)](img/practice2/image6.png)

**Документация:** [CreateView](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-editing/#createview)

#### 3.2.3 Удаление объекта — `DeleteView`

`DeleteView` показывает страницу подтверждения и удаляет объект по `pk`.

```python
# views.py
from django.views.generic.edit import DeleteView
from django.urls import reverse_lazy
from .models import Publisher

class PublisherDeleteView(DeleteView):
    model = Publisher
    success_url = reverse_lazy('publisher_list')  # (1)!
```

1. Здесь нужен именно `reverse_lazy()`, а не обычный `reverse()`: атрибуты класса вычисляются в момент импорта модуля `views.py`, когда `urls.py` ещё может быть не загружен и имя маршрута `publisher_list` не зарегистрировано. `reverse_lazy()` откладывает вычисление URL до первого реального обращения к нему — уже после того как все маршруты подключены.

```python
# urls.py
urlpatterns = [
    path('publisher/<int:pk>/delete/', PublisherDeleteView.as_view()),
]
```

По умолчанию `DeleteView` ищет шаблон `<app_name>/<model_name>_confirm_delete.html`. Шаблон должен содержать форму с POST-запросом:

```html
<!-- templates/project_first_app/publisher_confirm_delete.html -->
<p>Удалить «{{ object }}»?</p>
<form method="post">
  {% csrf_token %}
  <button type="submit">Да, удалить</button>
  <a href="{% url 'publisher_list' %}">Отмена</a>
</form>
```

Результат по адресу `http://127.0.0.1:8000/publisher/1/delete/`:

![Страница DeleteView](img/practice2/image5.png)

**Документация:**

- [DeleteView](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-editing/#deleteview)
- [Generic editing views — все три](https://docs.djangoproject.com/en/5.2/ref/class-based-views/generic-editing/)
- [reverse_lazy()](https://docs.djangoproject.com/en/5.2/ref/urlresolvers/#reverse-lazy)

#### Практическое задание 3

!!! task "Практическое задание 3"
    1. Реализуйте форму ввода владельца **функционально** (FBV). Добавьте минимум ещё трёх владельцев через форму. Нужны форма (Form), контроллер (views) и шаблоны (templates).
    2. Реализуйте форму создания, обновления и удаления автомобиля **на основе классов** (CBV). Добавьте минимум ещё три автомобиля. Нужны форма (Form), контроллер (views) и шаблоны (templates).
