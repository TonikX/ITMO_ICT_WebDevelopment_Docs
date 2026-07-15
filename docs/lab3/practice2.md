# Практическое занятие №3.2

## Django REST Framework

---

## 1. RESTful и аналоги

REST — это акроним от Representational State Transfer (передача состояния представления).

Сервер может считаться RESTful, если он соответствует принципам REST.

### Принципы REST

**1. Независимость от состояния (Statelessness)**

Сервер не должен запоминать состояние пользователя между запросами — в каждом запросе передаётся информация, идентифицирующая пользователя (например, token, полученный через OAuth-авторизацию) и все параметры, необходимые для выполнения операции.

Независимость от состояния означает, что данные, возвращаемые определённым вызовом API, не должны зависеть от вызовов, сделанных ранее.

**2. Многоуровневая архитектура (Layered System)**

Многоуровневая архитектура означает, что клиенту всё равно, является ли отвечающий сервер конечным в цепочке или нет. Это даёт отличную возможность для кэширования и распределения нагрузки. Кроме того, многоуровневая архитектура говорит и о том, что внутри сервера всё делится на компоненты, которые не обязаны быть связаны напрямую друг с другом. Например, есть метод, который пишет какие-то данные в файл, и есть метод, который записывает что-то в базу данных. Они могут быть не связаны друг с другом, но при этом вызываются из третьего компонента, который и содержит в себе логику того, как они должны взаимодействовать.

**3. Единый унифицированный программный интерфейс**

Например, для получения списка фильмов вы используете URL вида `/videos.com/movies`, а для получения информации о конкретном фильме ваш URL будет `/videos.com/movies/1`.

**4. Кэшируемая архитектура (Cacheable)**

Ответ сервера может быть кэширован на определённый период времени и использоваться повторно без новых запросов к серверу. Это касается в основном GET-запросов, потому что POST-запросы кэшировать было бы довольно странно.

**5. Удобное представление данных**

В качестве представления данных объекта передаются данные в формате JSON или XML. Сейчас почти везде используется JSON, который де-факто уже стал стандартом для обмена данными между клиентом и сервером. XML, хотя и даёт возможность структурировать информацию лучше, чем JSON, но при этом является слишком «раздутым» на выходе. Обмен данными в формате XML является слишком медленным по сравнению с JSON.

### HTTP-методы и их обозначения

- `GET` — для получения (чтение)
- `POST` — для создания
- `PUT` — для изменения
- `PATCH` — для частичного изменения
- `DELETE` — для удаления

### Статус-коды HTTP

Статус-коды указывают на результат HTTP-запроса.

- `1XX` — информационный
- `2XX` — успешное выполнение
- `3XX` — перенаправление
- `4XX` — ошибка клиента
- `5XX` — ошибка сервера

### Аналоги REST

До REST использовался протокол SOAP (Simple Object Access Protocol — простой протокол доступа к объектам). По сути SOAP является расширением XML-RPC (RPC — Remote Procedure Call, удалённый вызов процедур). Обычно его используют поверх HTTP-протокола. Главный минус SOAP в том, что XML увеличивает объём передаваемых данных, а значит, снижает скорость их обработки.

Структура SOAP-сообщения выглядит так:

- **Envelope** — корневой элемент, который определяет сообщение и пространство имён, используемое в документе.
- **Header** — содержит атрибуты сообщения, например: информация о безопасности или о сетевой маршрутизации.
- **Body** — содержит сообщение, которым обмениваются приложения.
- **Fault** — необязательный элемент, который предоставляет информацию об ошибках, произошедших при обработке сообщений.

Пример SOAP-запроса:

```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <getProductDetails xmlns="http://warehouse.example.com/ws">
      <productID>12345</productID>
    </getProductDetails>
  </soap:Body>
</soap:Envelope>
```

Пример ответа:

```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:xsd="http://www.w3.org/2001/XMLSchema"
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <getProductDetailsResponse xmlns="http://warehouse.example.com/ws">
      <getProductDetailsResult>
        <productID>12345</productID>
        <productName>Стакан гранёный</productName>
        <description>Стакан гранёный. 250 мл.</description>
        <price>9.95</price>
        <currency>
          <code>840</code>
          <alpha3>USD</alpha3>
          <sign>$</sign>
          <name>US dollar</name>
          <accuracy>2</accuracy>
        </currency>
        <inStock>true</inStock>
      </getProductDetailsResult>
    </getProductDetailsResponse>
  </soap:Body>
</soap:Envelope>
```

У REST тоже есть свои болевые точки. Как правило, когда об этом говорят, упоминают обычно то, что приходится делать довольно большое количество запросов, чтобы добиться нужного эффекта. Например, API отдаёт список постов из социальной сети с лайками и комментариями, в которых нужно ещё вложить ссылки на аватарки пользователей, кроме самой информации о комментариях, но у разных клиентов разная скорость загрузки, поэтому в мобильном приложении, к примеру, такие ответы будут загружаться дольше, чем на десктопе, из чего следует потребность появления второго эндпоинта, который будет возвращать посты без лайков и комментариев, а те, в свою очередь, будут подгружаться по необходимости. Таким образом, клиенту придётся делать два запроса вместо одного. Для решения подобных проблем в Facebook был придуман синтаксис описания запросов GraphQL, который нужен для того, чтобы клиент сам говорил серверу о том, какие данные ему нужны, а сервер, в свою очередь, отдавал ему именно то, что нужно и в том формате, в котором нужно. Кроме того, GraphQL является типизированным, что позволяет исключить ошибки в непонимании типов данных, которые приходят с сервера.

Не стоит бояться, что GraphQL был придуман в большом и страшном Facebook, поскольку это просто формат, реализацию сервера же можно использовать какую угодно. В том числе и написать свою.

В общих чертах клиент-серверное взаимодействие в GraphQL строится так:

![Клиент-серверное взаимодействие в GraphQL](img/practice2/graphql_architecture.png)

Сам GraphQL-сервер состоит из трёх компонентов: запрос, распознаватель, схема. Схема отвечает за структуру данных, над которыми происходят операции, она является типизированной. Распознаватели отвечают за то, откуда нужно получать те или иные данные, а запрос — в каком виде эти данные хочет клиент.

Пример запроса:

![Пример GraphQL-запроса](img/practice2/graphql_query_example.png)

Пример распознавателя:

![Пример GraphQL-распознавателя](img/practice2/graphql_resolver_example.png)

Пример схемы:

![Пример GraphQL-схемы](img/practice2/graphql_schema_example.png)

---

## 2. Установка библиотеки Django REST Framework в фреймворк Django

В рамках выполнения лабораторной работы 2 были изучены основы работы с Django web framework.

Django — это высокоуровневый веб-фреймворк для языка Python, позволяющий быстро разрабатывать динамические веб-приложения.

Изначально Django был разработан для написания новостных сайтов, поэтому основным требованием было решение двух проблем:

- регулярное интенсивное наполнение сайта материалом по требованию редакции;
- соответствие высоким стандартам качества сайта.

В результате появился удобный фреймворк, который существенно ускоряет процесс разработки и даёт возможность разделить процессы программирования, вёрстки и дизайна. По сути, Django можно назвать каркасом веб-приложений.

### Для чего нужен Django REST Framework?

Как понятно из названия, Django REST Framework — это лёгкий фреймворк для Django, поддерживающий идеологию REST (Representational State Transfer) — репрезентативную передачу состояния. Использование этого фреймворка позволяет легко стандартизировать запросы к базе данных и одновременно создавать RESTful WEB API сайта.

Особенности:

- Отображение ресурсов с использованием новой функции Django — Class Based Views.
- Поддержка ModelResources и проверка входных данных.
- Наличие подключаемых парсеров, отображений, авторизации и прав доступа — всё легко настраивается.
- Указание типа материала с использованием Accept в заголовках HTTP-запросов.
- Поддержка форм с возможностью проверки.

Итак, переходим к созданию простейшего приложения для демонстрации скорости разработки с использованием Django REST Framework.

### Установка

Необходимо установить Django и Django REST Framework.

```
pip install django
```

Далее необходимо установить Django REST Framework (DRF) для создания API.

```
pip install djangorestframework
```

Теперь всё готово для того, чтобы создать ваш первый DRF API.

Для этого нам нужно создать проект Django для работы. Для этого мы запустим следующую команду:

```
django-admin startproject warriors_project
```

Затем необходимо запустить миграцию базы данных. Таким образом будет создана база данных по умолчанию (на sqlite), со всеми требуемыми таблицами:

```
python manage.py migrate
```

Теперь можно запустить сервер, чтобы убедиться, что всё в порядке:

```
python manage.py runserver
```

Имеется проект Django, в который возможно интегрировать Django REST Framework.

Необходимо открыть файл `settings.py` и добавить в установленные приложения `INSTALLED_APPS = […]` строку `rest_framework`.

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework'
]
```

Далее необходимо создать приложение:

```
python manage.py startapp warriors_app
```

Потом необходимо включить созданное приложение в список установленных приложений:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'warriors_app'
]
```

### Описание модели данных для реализации примеров

```python
class Warrior(models.Model):
    """
    Описание война
    """
    race_types = (
        ('s', 'student'),
        ('d', 'developer'),
        ('t', 'teamlead'),
    )
    race = models.CharField(max_length=1, choices=race_types, verbose_name='Расса')
    name = models.CharField(max_length=120, verbose_name='Имя')
    level = models.IntegerField(verbose_name='Уровень', default=0)
    skill = models.ManyToManyField('Skill', verbose_name='Умения',
                                    through='SkillOfWarrior',
                                    related_name='warrior_skils')
    profession = models.ForeignKey('Profession',
                                    on_delete=models.CASCADE, verbose_name='Профессия',
                                    blank=True, null=True)


class Profession(models.Model):
    """
    Описание профессии
    """
    title = models.CharField(max_length=120, verbose_name='Название')
    description = models.TextField(verbose_name='Описание')


class Skill(models.Model):
    """
    Описание умений
    """
    title = models.CharField(max_length=120, verbose_name='Наименование')

    def __str__(self):
        return self.title


class SkillOfWarrior(models.Model):
    """
    Описание умений война
    """
    skill = models.ForeignKey('Skill', verbose_name='Умение',
                               on_delete=models.CASCADE)
    warrior = models.ForeignKey('Warrior', verbose_name='Воин',
                                 on_delete=models.CASCADE)
    level = models.IntegerField(verbose_name='Уровень освоения умения')
```

---

## 3. Представления на основе APIView

Далее рассмотрены примеры работы с APIView.

В первую очередь необходимо реализовать метод для просмотра всех воинов. Для этого в файле `warriors_app/views.py` необходимо реализовать следующий код:

```python
class WarriorAPIView(APIView):
    def get(self, request):
        warriors = Warrior.objects.all()
        serializer = WarriorSerializer(warriors, many=True)
        return Response({"Warriors": serializer.data})
```

Далее необходимо настроить сериализацию данных из Django к формату JSON. Для этого необходимо создать файл `serializers.py` и настроить в нём работу сериализаторов. Используемые в файле контроллеров сериализаторы необходимо импортировать в файл `views.py`.

```python
from rest_framework import serializers
from .models import *


class WarriorSerializer(serializers.ModelSerializer):
    class Meta:
        model = Warrior
        fields = "__all__"
```

Далее необходимо создать URL-адрес, с которого пользователь сможет получить доступ к этому методу.

Необходимо создать файл `warriors_app/urls.py` и вставить следующий код:

```python
from django.urls import path
from .views import *

app_name = "warriors_app"

urlpatterns = [
    path('/warriors/', WarriorAPIView.as_view()),
]
```

Необходимо импортировать url-файл приложения в проект. В папке проекта изменить файл `urls.py`:

```python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('war/', include('warriors_app.urls')),
]
```

В итоге по объявленному адресу будет доступна следующая страница.

![Просмотр списка воинов через браузерный интерфейс DRF](img/practice2/browsable_api_warriors.png)

На данный момент реализован API, через который можно просматривать информацию обо всех воинах в базе данных.

В примере выше был рассмотрен метод GET, позволяющий получить данные. Далее рассмотрен метод POST, позволяющий отправить данные на сервер.

Код файла `warriors_app/views.py`:

```python
class ProfessionCreateView(APIView):
    def post(self, request):
        profession = request.data.get("profession")
        serializer = ProfessionCreateSerializer(data=profession)

        if serializer.is_valid(raise_exception=True):
            profession_saved = serializer.save()

        return Response({"Success": "Profession '{}' created succesfully.".format(profession_saved.title)})
```

Код файла `urls.py`:

```python
path('profession/create/', ProfessionCreateView.as_view()),
```

Работоспособность можно проверить в браузере по указанному выше адресу:

![Создание профессии через POST-запрос в браузерном интерфейсе DRF](img/practice2/browsable_api_profession_create.png)

#### Практическое задание. Эндпоинты для скилов

!!! task "Практическое задание"
    Реализовать эндпоинты для добавления и просмотра скилов методом, описанным в пункте выше.

---

## 4. Сериализация

Сериализация — это процесс перевода какой-либо структуры данных в последовательность битов.

В зависимости от применяемого набора правил на выходе получается некая текстовая строка, которая будет оформлена по каким-то правилам. Этот набор правил называется форматом.

Обычно данные представляются в формате JSON (JavaScript Object Notation).

JSON — это удобный формат, потому что в большинстве ЯП имеется библиотека для парсинга JSON, а соответственно и для перевода его в структуры данных этого ЯП.

Соотношение типов данных из Python с типами из JSON:

| Python | JSON |
|--------|------|
| dict | Object |
| list | Array |
| tuple | Array |
| str | String |
| int | Number |
| float | Number |
| True | true |
| False | false |
| None | null |

Процесс сериализации данных необходим для того, чтобы представить данные в виде, который необходим конечному клиенту. Например, клиент приходит в магазин купить стул. Его не слишком волнуют габариты стула, он знает только примерно, что хочет высокий стул с мягкими подлокотниками тёмного цвета и не дороже 5000 рублей. Можно сказать, что клиент выполняет с помощью продавца запрос на выборку стульев по указанным параметрам. Продавец получает информацию от клиента и подготавливает список подходящих стульев. Продавец, опираясь на формат описания стульев, понятный обычным клиентам, а не продавцам стульев, подготавливает коммерческое предложение с характеристиками стульев. В данном примере перевод данных из формата продавца в формат клиента называется сериализацией.

### Сериализаторы в Django REST Framework

Самый простой и низкоуровневый класс для сериализации данных в DRF выглядит следующим образом:

```python
class ProfessionCreateSerializer(serializers.Serializer):
    title = serializers.CharField(max_length=120)
    description = serializers.CharField()

    def create(self, validated_data):
        profession = Profession(**validated_data)
        profession.save()
        return Profession(**validated_data)
```

В таком сериализаторе обязательно нужно указать те же поля, что и в описании модели, со всеми ограничениями. Далее можно задать различные методы, например, при попытке создания записи в БД через этот сериализатор данные сначала будут провалидированы (здесь уместна аналогия с формами).

Представление, которое позволит работать с этим сериализатором:

```python
class ProfessionCreateView(APIView):
    def post(self, request):
        profession = request.data.get("profession")

        serializer = ProfessionCreateSerializer(data=profession)

        if serializer.is_valid(raise_exception=True):
            profession_saved = serializer.save()

        return Response({"Success": "Profession '{}' created succesfully.".format(profession_saved.title)})
```

При получении данных из POST-запроса представление перенаправит их в сериализатор, который должен будет вернуть их в правильном виде, и при этом можно будет узнать, прошли ли они валидацию. В том случае, если валидация пройдена успешно, данные будут записаны в БД.

Более простой с точки зрения количества кода сериализатор, который наследуется от класса `ModelSerializer`:

```python
class ProfessionSerializer(serializers.ModelSerializer):
    class Meta:
        model = Profession
        fields = ["title", "description"]
```

Для его корректной работы нужно указать модель, к которой ему следует обратиться за данными, и поля, которые нужно вывести. Если есть необходимость вывести все поля, можно использовать ключевое слово `"__all__"`:

```python
class WarriorSerializer(serializers.ModelSerializer):
    class Meta:
        model = Warrior
        fields = "__all__"
```

Удобства на этом не заканчиваются, потому что сериализаторы позволяют возвращать данные и по связным таблицам, пример для `ManyToManyField`:

```python
class SkillRelatedSerializer(serializers.ModelSerializer):
    warrior_skils = WarriorSerializer(many=True)

    class Meta:
        model = Skill
        fields = ["title", "warrior_skils"]
```

Причём такой сериализатор может работать и в обратную сторону:

```python
class WarriorRelatedSerializer(serializers.ModelSerializer):
    skill = serializers.SlugRelatedField(read_only=True, many=True,
                                          slug_field='title')
    # skill = serializers.StringRelatedField(read_only=True, many=True)

    class Meta:
        model = Warrior
        fields = "__all__"
```

Необходимо отметить отличие. В этом сериализаторе используется `SlugRelatedField`, который позволяет обратиться к определённому полю из связной таблицы. Кроме этого, можно использовать и `StringRelatedField`: он будет ориентироваться на то, что возвращает функция `__str__` в модели.

Получение информации по связным таблицам будет работать и через указание глубины дерева данных, которое возвращает сериализатор:

```python
class WarriorDepthSerializer(serializers.ModelSerializer):
    class Meta:
        model = Warrior
        fields = "__all__"

        # добавляем глубину
        depth = 1
```

Такой подход плох тем, что нет возможности указать необходимые поля в связных таблицах, и глубина не всегда может быть точно определена.

Чтобы решить эти проблемы, следует обратиться к наследуемым сериализаторам:

```python
class WarriorNestedSerializer(serializers.ModelSerializer):
    # делаем наследование
    profession = ProfessionSerializer()
    skill = SkillSerializer(many=True)

    # уточняем поле
    race = serializers.CharField(source="get_race_display", read_only=True)

    class Meta:
        model = Warrior
        fields = "__all__"
```

Здесь сразу несколько интересных примеров: идёт обращение к сериализатору скиллов и сериализатору профессии, причём по скиллам будут получены все связные записи. Кроме того, внутри сериализатора есть возможность переопределения значения поля, что и было сделано с полем `race`, в котором в качестве аргумента `source` был передан метод `get_race_display`, необходимый для того, чтобы вытащить значение из `choices`, а не возвращать только ключ.

---

## 5. Generic-классы

Общие представления Django построены на основе базовых и были созданы для стандартных ситуаций, например получить объект и отрендерить его страницу. Они позволяют легко решить стандартные задачи. Generic-классы скрывают от разработчика часть бизнес-логики представления, позволяя писать меньше кода.

Можно сказать, что Generic API View позволяют быстро создавать REST API.

Это `views.py` из предыдущей части инструкции:

```python
class WarriorAPIView(APIView):
    def get(self, request):
        warriors = Warrior.objects.all()
        serializer = WarriorSerializer(warriors, many=True)
        return Response({"Warriors": serializer.data})


class ProfessionCreateView(APIView):
    def post(self, request):
        print("REQUEST DATA", request.data)
        profession = request.data.get("profession")
        print("PROF DATA", profession)

        serializer = ProfessionCreateSerializer(data=profession)

        if serializer.is_valid(raise_exception=True):
            profession_saved = serializer.save()

        return Response({"Success": "Profession '{}' created succesfully.".format(profession_saved.title)})
```

Это длинный сценарий для создания CRUD-системы. С помощью Generic API View можно написать более короткий сценарий с той же функциональностью. Далее переписаны классы `WarriorListAPIView` и `ProfessionCreateAPIView` в файле `views.py` приложения:

```python
class WarriorListAPIView(generics.ListAPIView):
    serializer_class = WarriorSerializer
    queryset = Warrior.objects.all()


class ProfessionCreateAPIView(generics.CreateAPIView):
    serializer_class = ProfessionCreateSerializer
    queryset = Profession.objects.all()
```

Теперь для описания каждого класса используется всего 3 строчки кода.

`ListAPIView` используется для эндпоинтов, доступных только для чтения, — представления коллекции экземпляров модели.

`CreateAPIView` используется для эндпоинтов на создание объектов.

Далее необходимо отредактировать настройки роутинга и URL-адреса в файле `urls.py` приложения:

```python
urlpatterns = [
    ...
    path('warriors/list/', WarriorListAPIView.as_view()),
    path('profession/generic_create/', ProfessionCreateAPIView.as_view()),
    ...
]
```

Затем необходимо проверить работоспособность написанного кода.

Интерфейс просмотра списка воинов:

![Список воинов через Generic ListAPIView](img/practice2/browsable_api_warriors_list.png)

Интерфейс для редактирования данных о профессиях:

![Форма создания профессии через Generic CreateAPIView](img/practice2/browsable_api_profession_edit.png)

### Другие generic-методы

- **CreateAPIView** — используется для создания объектов. Предоставляет `post`-обработчик метода. Расширяется: `GenericAPIView`, `CreateModelMixin`.
- **ListAPIView** — используется для эндпоинтов, доступных только для чтения, для представления коллекции экземпляров модели. Предоставляет `get`-обработчик метода. Расширяется: `GenericAPIView`, `ListModelMixin`.
- **GetAPIView** — используется для эндпоинтов, доступных только для чтения, для представления одного экземпляра модели. Предоставляет `get`-обработчик метода. Расширяется: `GenericAPIView`, `RetrieveModelMixin`.
- **DestroyAPIView** — используется для эндпоинтов только для удаления одного экземпляра модели. Предоставляет `delete`-обработчик метода. Расширяется: `GenericAPIView`, `DestroyModelMixin`.
- **UpdateAPIView** — используется для эндпоинтов только для обновления одного экземпляра модели. Предоставляет `put` и `patch` обработчики методов. Расширяется: `GenericAPIView`, `UpdateModelMixin`.
- **ListCreateAPIView** — используется для эндпоинтов чтения-записи для представления коллекции экземпляров модели. Предоставляет `get` и `post` обработчики методов. Расширяется: `GenericAPIView`, `ListModelMixin`, `CreateModelMixin`.
- **RetrieveUpdateAPIView** — используется для чтения или обновления одного экземпляра модели. Обеспечивает `get`, `put` и `patch` обработчики методов. Расширяется: `GenericAPIView`, `RetrieveModelMixin`, `UpdateModelMixin`.
- **RetrieveDestroyAPIView** — используется для чтения или удаления одного экземпляра модели. Предоставляет `get` и `delete` обработчики методов. Расширяется: `GenericAPIView`, `RetrieveModelMixin`, `DestroyModelMixin`.
- **RetrieveUpdateDestroyAPIView** — используется для чтения-записи-удаления одного экземпляра модели. Обеспечивает `get`, `put`, `patch` и `delete` обработчики методов. Расширяется: `GenericAPIView`, `RetrieveModelMixin`, `UpdateModelMixin`, `DestroyModelMixin`.

### Переопределение методов

Для каждого класса можно переопределить его методы.

Пример:

```python
class WarriorCreateAPIView(generics.CreateAPIView):
    serializer_class = WarriorCreateSerializer
    queryset = Warrior.objects.all()
    # permission_classes = [permissions.AllowAny]

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

В примере сверху переопределён метод создания одного объекта. При сохранении сериализованных данных в базу данных для нового объекта в поле `owner` проставляется ссылка на текущего пользователя.

#### Практическое задание. CRUD-эндпоинты для воинов

!!! task "Практическое задание"
    Реализовать эндпоинты:

    - Вывод полной информации о всех воинах и их профессиях (в одном запросе).
    - Вывод полной информации о всех воинах и их скилах (в одном запросе).
    - Вывод полной информации о воине (по id), его профессиях и скилах.
    - Удаление воина по id.
    - Редактирование информации о воине.
