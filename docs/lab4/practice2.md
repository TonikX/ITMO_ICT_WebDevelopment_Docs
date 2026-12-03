# Практика 4.2 — Введение во Vue.js

**Цель:** получить представление о работе Vue.js.

[Оригинал практической работы](https://docs.google.com/document/d/1kSXkW6Vcis8z-TunNALcapCVmMHps3jaDdIP4rZkV9E/edit?tab=t.0#heading=h.nwwskuvdwee).

!!! note "Версия материалов"
    Сохранены последовательность оригинала, учебные пояснения, семь оригинальных скриншотов и Options API. Команды и ошибки кода исправлены для Vue 3 и Vite. Скриншоты показывают исходную версию интерфейса: оформление и вопросы генератора могут отличаться.

## Подготовка к работе

Работа с Vue и зависимостями выполняется через npm (Node Package Manager). Установите [поддерживаемую LTS-версию Node.js](https://nodejs.org/en/download), npm входит в установку. Для приведённого сценария подходит Node.js 24 LTS версии 24.12 или новее. Точные ограничения нового шаблона проверяйте в `engines` его `package.json` и в [инструкции Vue](https://vuejs.org/guide/quick-start.html). Node.js 16 и 18 из старых материалов не подходят для актуального генератора.

```bash
node --version
npm --version
npm create vue@latest
```

`create-vue` создаёт проект Vue на Vite. Глобально устанавливать `@vue/cli` и запускать npm через `sudo` не требуется.

Далее необходимо следовать шагам, которые предлагает CLI-утилита:

```bash
Vue.js - The Progressive JavaScript Framework

? Project name: › vue-project
```

Дальше CLI-утилита спрашивает про опции базовой архитектуры проекта. Выберите имя `vue-project`, JavaScript (TypeScript — **No**) и Vue Router — **Yes**. Для остальных необязательных возможностей можно выбрать **No**. Ниже показан диалог из оригинала; формулировки и набор вопросов могут изменяться:

```bash
Vue.js - The Progressive JavaScript Framework

✔ Project name: … vue-project
✔ Add TypeScript? … No / Yes
✔ Add JSX Support? … No / Yes
✔ Add Vue Router for Single Page Application development? … No / Yes
✔ Add Pinia for state management? … No / Yes
✔ Add Vitest for Unit Testing? … No / Yes
✔ Add an End-to-End Testing Solution? › No
✔ Add ESLint for code quality? … No / Yes
✔ Add Prettier for code formatting? … No / Yes

Scaffolding project in /Users/kantegory/ITMO/edu/vue-project...

Done. Now run:

  cd vue-project
  npm install
  npm run dev
```

Для запуска проекта необходимо перейти в директорию проекта:

```bash
cd vue-project
```

Установить зависимости проекта и HTTP-клиент Axios:

```bash
npm install
npm install axios
```

Если при создании проекта Vue Router не был выбран, установите его командой `npm install vue-router` и создайте папку `src/router`. Шаблон `create-vue` настраивает псевдоним `@` для `src` в `vite.config.js`; сохраните эту настройку.

Далее необходимо запустить проект следующей командой:

```bash
npm run dev
```

В случае удачного запуска в консоли отобразится адрес, на котором запустился проект:

![Адрес запущенного проекта в терминале](images/vite-terminal.png)

После перехода по указанному в консоли URL-адресу, отобразится стартовая страница vue.js:

![Стартовая страница Vue.js](images/vue-start-page.png)

## Vue.js devtools

Для удобства работы рекомендуется установить [Vue Devtools](https://devtools.vuejs.org/guide/browser-extension). Выберите расширение для своего браузера по ссылке из официальной инструкции.

В случае выполнения данной практики, позволяет просматривать состав компонентов и данные в них.

![Панель Vue.js Devtools](images/vue-devtools.png)

## Компоненты, роутинг

Видео о том, как работает роутинг на фронтенде можно посмотреть [здесь](https://youtu.be/0jPwrj5f8no).

Почитать как это работает во vue можно [здесь](https://router.vuejs.org/guide/).

### Создание первого компонента

Необходимо создать отдельный компонент src/components/Hello.vue, чтобы разобраться с тем, как работает компонентный подход.

```vue
<template>
  <div>
    <h1>Привет, это твой первый компонент</h1>
  </div>
</template>

<script>
export default {
  name: 'Hello'
}
</script>

<style scoped>
</style>
```

Весь код компонента во Vue логически можно разделить на три части: template, script, style. Template отвечает за вёрстку, html-код. Script — за все скрипты, которые используются для добавления какой-либо логики (запросы к API, вывод информации и так далее). Style — за все стили компонентов.

### Создание роутера

В этом мануале будет разобран довольно простой пример работы с роутингом, которого, тем не менее, должно быть достаточно для выполнения лабораторной работы.

В файле конфигурации роутера (src/router/index.js) есть массив со всеми путями, которые используются в приложении:

```js
import Hello from '@/components/Hello.vue'
import { createRouter, createWebHistory } from 'vue-router'

const routes = [ // Массив маршрутов приложения.
  {
    path: '/hi', // URL-адрес маршрута.
    component: Hello // Компонент, который отобразит RouterView.
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes
})

export default router
```

Файл src/main.js должен выглядеть так:

```js
import { createApp } from 'vue'
import App from './App.vue'
import './assets/main.css'
import router from './router'
createApp(App).use(router).mount('#app')
```

Роутер необходимо встроить в файл App.vue (файл src/App.vue) (остальное содержимое файла рекомендуется удалить)

```vue
<template>
  <div class="app">
    <router-view />
  </div>
</template>
```

#### Запуск первого компонента

Для проверки работоспособности созданного компонента требуется перейти по ссылке [http://localhost:5173/hi](http://localhost:5173/hi) (порт может отличаться, его можно посмотреть при запуске сервера).

![Результат перехода на /hi](images/hello-route.png)

После создания первого компонента **настоятельно рекомендуется пройти 15 заданий, которые помогут понять, как осуществляется работа с данными внутри компонентов и передача данных между компонентами**. Начните с первого шага, выберите Options API и пройдите задания по порядку. Ссылка на задания: [https://vuejs.org/tutorial/#step-1](https://vuejs.org/tutorial/#step-1)

### Разделение компонентов на view и components

**Что такое представления Vue в Vue.js?**

**Представление в Vue.js** — это компонент, который ссылается на фактическую страницу, с которой работает пользователь. Vue.js — это технология, основанная на компонентах. Это означает, что все построено как компонент, а разница между представлением и компонентом заключается скорее в структуре папок в проекте.

Нет никакой разницы между представлением или компонентом в проекте Vue.js. Это скорее структура папок, которая означает, что **компонент представления Vue является страницей, а компонент относится к чему-то, что можно использовать повторно и можно использовать в представлении.**

Vue.js обычно использует маршрутизатор Vue, который является официальной библиотекой для навигации по страницам в приложениях Vue.js. Маршрутизатор Vue используется для создания одностраничного приложения (SPA). Маршрутизатор Vue помогает связать URL-адрес/историю с компонентами Vue.js, это означает, что определенные пути отображают определенный компонент представления Vue.js, связанный с ним.

**Что такое компонент в Vue.js?** Компонент — это и представление Vue, и компонент по техническому использованию. Компонент определяет часть интерфейса, которую можно использовать повторно и сохранить в `src/components`. Например, компонент может быть заголовком, нижним колонтитулом, рекламой, таблицей, текстовыми полями или кнопками. Затем можно получить доступ к одному или нескольким компонентам внутри представления, например, к верхнему и нижнему колонтитулу.

Можно добавить любой компонент в router.js и получить к нему доступ по URL-адресу. Если необходимо получить доступ к компоненту через URL-адрес, обычной практикой является его определение как представления и перемещение в src/views, а не размещение в src/components.

#### Структура папок компонентов Vue.js

На изображении показана стандартная структура папок при создании проекта Vue.js.

![Стандартная структура проекта Vue](images/project-structure.png)

Компоненты находятся в папке src/components. Это может быть рабочая структура папок для обработки компонентов в небольших проектах. Данная структура хорошо работает в небольших проектах.

Когда проекты становятся больше, нужно сортировать структуру папок компонентов, чтобы упростить навигацию по проекту. Рассмотрим несколько советов, которые помогут структурировать компоненты в более крупных проектах.

На изображении ниже представлен проект большего размера, на котором без разделения на компоненты и представления было бы сложно ориентироваться.

![Структура крупного проекта с views и components](images/views-components-structure.png)

Компоненты разбиты по разным папкам для представлений и компонентов, чтобы упростить работу с кодовой базой.

Компонент представлений Vue относится к страницам, на которые может переходить пользователь. Представления Vue также могут использовать компоненты из папки компонентов, такие как AppHeader.vue и AppFooter.vue.

Папка компонентов относится к компонентам, которые можно повторно использовать в проекте, а также можно использовать для создания компонентов представлений Vue.

Теперь, когда известно, что компонент представления может содержать другие компоненты, можно приступить к еще большему разделению проекта.

### Подготовка локального backend

Общий сервер из оригинала `http://62.109.28.95:8890` при проверке 03.12.2026 отказал в подключении. Примеры ниже используют локальный сервер `http://localhost:8000`. Не отправляйте тестовые изменяющие запросы в общий учебный сервер.

В новом терминале откройте **родительскую папку frontend-проекта** и склонируйте [репозиторий примеров](https://github.com/TonikX/ITMO_ICT_WebDevelopment_Examples) рядом с ним, затем перейдите в `example_2310`. Исходный `requirements.txt` содержит большой набор старых зависимостей. Для двух эндпоинтов этой практики достаточно отдельного минимального окружения: оно использует исходные модели, сериализатор и представления, но собственные настройки, URLconf и новую SQLite-базу. Остальные примеры backend этот профиль не запускает.

```bash
git clone https://github.com/TonikX/ITMO_ICT_WebDevelopment_Examples.git
cd ITMO_ICT_WebDevelopment_Examples/example_2310
python -m venv .venv
```

Активируйте окружение: в PowerShell — `.venv\Scripts\Activate.ps1`, в Linux/macOS — `source .venv/bin/activate`. Используйте Python 3.10 или новее, совместимый с Django 5.2; для новой установки выбирайте поддерживаемую версию Python.

```bash
python -m pip install "Django>=5.2,<5.3" djangorestframework django-cors-headers django-filter Pillow
```

Рядом с `manage.py` создайте `practice_settings.py`:

```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
SECRET_KEY = "local-practice-only"
DEBUG = True
ALLOWED_HOSTS = ["localhost", "127.0.0.1"]
INSTALLED_APPS = [
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "rest_framework",
    "corsheaders",
    "warriors_app",
]
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.common.CommonMiddleware",
]
ROOT_URLCONF = "practice_urls"
DATABASES = {"default": {
    "ENGINE": "django.db.backends.sqlite3",
    "NAME": BASE_DIR / "practice.sqlite3",
}}
AUTH_USER_MODEL = "warriors_app.User"
DEFAULT_AUTO_FIELD = "django.db.models.AutoField"
USE_TZ = True
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [],
    "DEFAULT_RENDERER_CLASSES": ["rest_framework.renderers.JSONRenderer"],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.LimitOffsetPagination",
    "PAGE_SIZE": 20,
}
CORS_ALLOWED_ORIGINS = ["http://localhost:5173"]
```

Создайте `practice_urls.py` рядом с ним:

```python
from django.urls import path
from warriors_app.views import WarriorListAPIView, WarriorCreateAPIView

urlpatterns = [
    path("warriors/list/", WarriorListAPIView.as_view()),
    path("warrior/create1", WarriorCreateAPIView.as_view()),
]
```

Такой URLconf не импортирует устаревший `django.conf.urls.url` из исходного проекта. Примените исходные миграции к новой базе и запустите сервер:

```bash
python manage.py migrate --settings=practice_settings
python manage.py runserver localhost:8000 --settings=practice_settings
```

Этот профиль предназначен только для локального упражнения; для ЛР4 используйте собственный сервер ЛР3, его аутентификацию и [настройку CORS](practice3.md). Если Vite выбрал другой порт или вы открыли frontend через `127.0.0.1`, измените `CORS_ALLOWED_ORIGINS` на фактический origin и перезапустите Django.

Проверьте `http://localhost:8000/warriors/list/` в браузере: ответ содержит `count`, `next`, `previous`, `results`. Изначально `results` пуст. GET `/warriors/list/` возвращает до 20 записей на страницу; это учебный пример первой страницы. POST `/warrior/create1` принимает `name` (непустая строка до 120 символов) и `race`: `s` (student), `d` (developer), `t` (teamlead). Завершающий слеш нужен в URL списка и отсутствует в URL создания — как в исходном backend.

### Создание компонентов и представления для получения и отображения данных

#### Создание представления

Весь код компонента или представления во Vue логически можно разделить на три части: template, script, style. Template отвечает за вёрстку, html-код. Script — за все скрипты, которые используются для добавления какой-либо логики (запросы к API, вывод информации и так далее). Style — за все стили компонента.

Ниже представлен код представления с комментариями (файл src/views/Warriors.vue).

```vue
<template>
  <div class="app">
    <h1>Портал информации о воинах в онлайн-РПГ</h1>
    <button @click="fetchWarriors">Получить список воинов</button>
    <p v-if="error" role="alert">{{ error }}</p>
    <warrior-form @created="fetchWarriors" />
    <!-- Родитель передаёт массив дочернему компоненту через props. -->
    <warrior-list :warriors="warriors" />
  </div>
</template>

<script>
import WarriorForm from '@/components/WarriorForm.vue'
import WarriorList from '@/components/WarriorList.vue'
import axios from 'axios'

export default {
  components: { WarriorForm, WarriorList },
  data() { // data() возвращает реактивное состояние компонента.
    return { warriors: [], error: '' }
  },
  methods: { // methods содержит обработчики действий пользователя.
    async fetchWarriors() {
      this.error = ''
      try {
        const response = await axios.get('http://localhost:8000/warriors/list/')
        this.warriors = response.data.results
      } catch (e) {
        this.error = 'Не удалось получить список воинов. Проверьте backend и CORS.'
      }
    }
  },
  mounted() {
    // mounted вызывается после добавления компонента в DOM.
    // Запрос асинхронный: сначала отображается пустой список, затем ответ API.
    this.fetchWarriors()
  }
}
</script>
```

#### Создание компонента получения данных

Ниже представлен код компонента получения данных с комментариями (файл src/components/WarriorList.vue).

```vue
<template>
  <!-- v-for отображает массив; key сохраняет идентичность элементов списка. -->
  <div v-for="warrior in warriors" :key="warrior.id" class="warrior">
    <div><strong>Имя:</strong> {{ warrior.name }}</div>
    <div><strong>Раса:</strong> {{ warrior.race }}</div>
  </div>
</template>

<script>
export default {
  props: { // Props передают данные от родителя дочернему компоненту.
    warriors: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
</style>
```

#### Создание формы в компоненте

Ниже представлен код компонента получения данных с комментариями (src/components/WarriorForm.vue).

```vue
<template>
  <!-- submit.prevent отменяет перезагрузку и обрабатывает также Enter. -->
  <form @submit.prevent="createWarrior">
    <h2>Создание воина</h2>
    <label>
      Имя
      <input v-model="warrior.name" class="input" type="text" required maxlength="120">
    </label>
    <label>
      Раса
      <select v-model="warrior.race" required>
        <option disabled value="">Выберите расу</option>
        <option value="s">student</option>
        <option value="d">developer</option>
        <option value="t">teamlead</option>
      </select>
    </label>
    <button class="btn" type="submit" :disabled="saving">Создать</button>
    <p v-if="error" role="alert">{{ error }}</p>
  </form>
</template>

<script>
import axios from 'axios'

export default {
  name: 'WarriorForm',
  emits: ['created'],
  data() {
    return { warrior: { name: '', race: '' }, saving: false, error: '' }
  },
  methods: {
    async createWarrior() {
      if (this.saving) return
      this.saving = true
      this.error = ''
      try {
        await axios.post('http://localhost:8000/warrior/create1', {
          name: this.warrior.name,
          race: this.warrior.race
        })
        this.warrior = { name: '', race: '' }
        this.$emit('created') // Родитель обновляет список только после успеха POST.
      } catch (e) {
        this.error = e.response
          ? `Ошибка ${e.response.status}: ${JSON.stringify(e.response.data)}`
          : 'Сервер недоступен. Проверьте backend и CORS.'
      } finally {
        this.saving = false
      }
    }
  }
}
</script>

<style scoped>
</style>
```

#### Запуск разработанного представления и компонентов

Перед запуском проекта обновите `src/router/index.js` целиком. В отличие от первого шага, теперь импортируется созданное представление `Warriors`:

```js
import { createRouter, createWebHistory } from 'vue-router'
import Hello from '@/components/Hello.vue'
import Warriors from '@/views/Warriors.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/hi', component: Hello },
    { path: '/warriors', component: Warriors }
  ]
})

export default router
```

Запустите backend и `npm run dev` в отдельных терминалах. Откройте `/hi`, затем `/warriors` на адресе Vite. Сначала список пуст. Введите имя, выберите расу и нажмите «Создать»: в Network должен появиться POST со статусом 201, затем GET со статусом 200; новый воин отобразится в списке. Повторный GET можно вызвать кнопкой «Получить список воинов». При 400 проверьте JSON с ошибками полей; при сетевой ошибке — адрес сервера и CORS. Проверьте также `npm run build`.

Оригинальный скриншот ниже показывает старый вид формы. В исправленном примере поле расы стало селектором, соответствующим ограничениям backend.

![Результат запуска представления Warriors](images/warriors-page.png)

## Что дальше?

Для более продуктивной работы с Vue.js рекомендуется изучить:

[https://vuetifyjs.com/en/](https://vuetifyjs.com/en/) - библиотека UI-компонентов для Vue.js.

[https://codingbeautydev.com/blog/vue-button-link/](https://codingbeautydev.com/blog/vue-button-link/) - инструкция о том, как сделать **гиперссылку**. Для навигации между маршрутами приложения используйте [RouterLink](https://router.vuejs.org/guide/).

[Селектор из массива объектов](https://sfc.vuejs.org/#eNp9UkFOwzAQ/MrKl4LUJPcoIBUewAFumENotjRVYlvrTVop6t/Z2HFUgUCKIo93djzj9aR2zuXjgKpUld9T6/hRG7w4SwwNHuqhY5i0AWhqru/u4xqAkAcyCQF47HDP2JSw2W22adc6bq3xJbynHYAJGC8svBeDmy2MdTdg6ILr2nfDejvbG9bTX6wj4a3as/AS7SMuApaffFWxJhXA2LuuZhQEUMUgMGa9bbB70Col0yoQhBJTCeVgSQgLbE2KqxWUwchazANcFcT4tJDzOQBcF7NVEXejlSIeHVxqrpp2fHxdr1kUkjNpr4q5Oidb06itavt5jFlfu/zkrZERh3nppSBGRSeerJW8gRlrdWR2viwKf9jPD+Pkc0tfhaxyGgy3Pebo++yT7NkjibBWy0SChpimESkjNA0S0n+aP6i/dNPE1PUbO4beKQ==) - Пример того, как сделать **селектор для формы из JSON** (к примеру с выбором юзера для внешнего ключа)

[Селектор из фиксированного списка](https://sfc.vuejs.org/#eNp9kd1qhDAQhV9lyM22sJr7xQrbvkCht7nJmtnWJX9Moi2I795RV+m2bEE05+TMZzIziGOMZd+hOIgqNdTGXCuPXzFQBoNn3dkMg/IARmf98LisAQhzR35VAAktNhnNAXa7xRunD7/4qeRGZpHRRaszsgKoUtS+hretfBg2FowjV077S3K2oS9cMGiflFhzSswBjoSY2+DBtEmfLAN6bTvkJCdeLeqEVzYEj5Vc0re19fGO/3zHf7nx+bzzD1hUcruo2IvWTR0tnI7lJQXP3Z5bp64bSQm++kJWgscxaSU+co7pIGU6N9OMLqkM9C55VVLnc+uwxOSKE4XPhMRgJfY/GHwW6pEKQm+QkP5j/or+4a7DFOM34ey/5g==) - Пример того, как сделать **селектор для формы** (к примеру с выбором типа номера)

Разобраться с тем, как работают стейт-менеджеры **(для лабы не обязательно)**.

[Лекция о менеджерах состояния из оригинала](https://alltalks.dev/talk/state-management-talks) — при проверке 03.12.2026 сервер вернул HTTP 503. Доступная альтернатива: [управление состоянием в документации Vue](https://vuejs.org/guide/scaling-up/state-management.html).

[https://pinia.vuejs.org/](https://pinia.vuejs.org/) - рекомендованный менеджер состояния

### Подключение Vuetify

Чтобы добавить UI-компоненты в уже созданный проект, установите пакет:

```bash
npm install vuetify
```

Затем дополните `src/main.js` (не удаляйте подключение роутера):

```js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import 'vuetify/styles'
import { createVuetify } from 'vuetify'
import * as components from 'vuetify/components'
import * as directives from 'vuetify/directives'

const vuetify = createVuetify({ components, directives })
createApp(App).use(router).use(vuetify).mount('#app')
```

В `src/App.vue` оберните содержимое в компоненты приложения Vuetify:

```vue
<template>
  <v-app>
    <v-main>
      <router-view />
    </v-main>
  </v-app>
</template>
```

После перезапуска Vite можно использовать, например, `<v-btn>Кнопка</v-btn>`. Здесь все компоненты зарегистрированы явно для простоты; варианты автоматического импорта описаны в [официальной инструкции установки Vuetify](https://vuetifyjs.com/en/getting-started/installation/). Сохраните `package-lock.json`: он фиксирует фактически установленные версии. Не применяйте инструкции `vue add vuetify` для Vue CLI к проекту Vite.
