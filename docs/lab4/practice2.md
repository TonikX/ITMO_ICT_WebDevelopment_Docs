# Практическая работа 4.2. Введение во Vue.js

**Цель:** получить представление о работе Vue.js.

[Оригинал практической работы](https://docs.google.com/document/d/1kSXkW6Vcis8z-TunNALcapCVmMHps3jaDdIP4rZkV9E/edit?tab=t.0#heading=h.nwwskuvdwee).

!!! note "Версия материалов"
    Ниже перенесён исходный текст практики с примерами Options API. Указанные версии Node.js и команды установки относятся к моменту написания оригинала. Для нового проекта используйте поддерживаемую LTS-версию Node.js и `npm create vue@latest`; глобальная установка Vue CLI и запуск npm через sudo не требуются. Доступность указанного в примерах учебного backend не проверена. При необходимости используйте локальный backend и замените адреса API. Иллюстрации пока доступны в оригинале.

## Подготовка к работе

Вся работа с Vue и зависимостями будет происходить через NPM (Node Package Manager). Для начала необходимо установить node.js и npm. Инструкции для установки можно найти [здесь](https://nodejs.org/en/).

После успешной установки node и npm (ориентироваться следует на последние LTS-версии, который на момент написания соответствуют 16.18.0 и 8.19.2, соответственно) можно переходить к установке vue.

Для установки vue требуется выполнить следующую команду в терминале (важное уточнение: в unix-системах нужно вызывать эту команду с правами суперпользователя):

```bash
$ npm install -g @vue/cli
```

После выполнения этой команды на компьютере будет установлен vue и vue-cli (инструмент, необходимый для того, чтобы облегчить работу с инициализацией проекта на vue).

Теперь, когда vue и vue-cli глобально установлены, можно приступать к инициализации проекта:

```bash
$ npm init vue@latest
```

Далее необходимо следовать шагам, которые предлагает CLI-утилита:

```bash
Vue.js - The Progressive JavaScript Framework

? Project name: › vue-project
```

Дальше CLI-утилита спрашивает про различные опции, которые помогают определить базовую архитектуру проекта:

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
$ cd vue-project
```

Установить зависимости:

```bash
$ npm install
```

Далее необходимо запустить проект следующей командой:

```bash
$ npm run dev
```

В случае удачного запуска в консоли отобразится адрес, на котором запустился проект:

*Иллюстрация 1: Адрес запущенного проекта в терминале. См. оригинальный документ.*

После перехода по указанному в консоли url-адресу, отобразится стартовая страница vue.js:

*Иллюстрация 2: Стартовая страница Vue.js. См. оригинальный документ.*

## Vue.js devtools

Для удобства работы рекомендуется установить Vue.js devtools. Скачать можно по ссылке [https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=RU](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=RU)

В случае выполнения данной практики, позволяет просматривать состав компонентов и данные в них.

*Иллюстрация 3: Панель Vue.js Devtools. См. оригинальный документ.*

## Компоненты, роутинг

Видео о том, как работает роутинг на фронтенде можно посмотреть [здесь](https://youtu.be/0jPwrj5f8no).

Почитать как это работает во vue можно [здесь](https://vuejs.org/v2/guide/routing.html).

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
 name: "Hello"
}
</script>

<style scoped>

</style>
```

Весь код компоненты во Vue логически можно разделить на три части: template, script, style. Template отвечает за вёрстку, html-код. Script — за все скрипты, которые используются для добавления какой-либо логики (запросы к API, вывод информации и так далее). Style — за все стили компонентов.

### Создание роутера

В этом мануале будет разобран довольно простой пример работы с роутингом, которого, тем не менее, должно быть достаточно для выполнения лабораторной работы.

В файле конфигурации роутера (src/router/index.js) есть массив со всеми путями, которые используются в приложении:

```js
import Hello from "@/components/Hello.vue";
import {createRouter, createWebHistory} from "vue-router";

const routes = [  // массив с роутами
   // отдельный роут:   
   {
       path: '/hi', // конкретный url-адрес
       component: Hello // Ссылка на компонент
   },
]

const router = createRouter({
   history: createWebHistory(), routes
})

export default router // экспортируем сконфигурированный роутер
```

Файл src/main.js должен выглядеть так:

```js
import { createApp } from 'vue'
import App from './App.vue'
import './assets/main.css'
import router from "./router";
createApp(App).use(router).mount('#app')
```

Роутер необходимо встроить в файл App.vue (файл src/App.vue) (остальное содержимое файла рекомендуется удалить)

```vue
<template>
 <div class="app">
   <router-view/>
 </div>
</template>
```

#### Запуск первого компонента

Для проверки работоспособности созданного компонента требуется перейти по ссылке [http://localhost:5173/hi](http://localhost:5173/hi) (порт может отличаться, его можно посмотреть при запуске сервера).

*Иллюстрация 4: Результат перехода на /hi. См. оригинальный документ.*

После создания первого компонента **настоятельно рекомендуется пройти 15 заданий, которые помогут понять, как осуществляется работа с данными внутри компонентов и передача данных между компонентами**. Ссылка на задания: [https://vuejs.org/tutorial/#step-15](https://vuejs.org/tutorial/#step-15)

### Разделение компонентов на view и components

**Что такое представления Vue в Vue.js?**

**Представление в Vue.js** — это компонент, который ссылается на фактическую страницу, с которой работает пользователь. Vue.js — это технология, основанная на компонентах. Это означает, что все построено как компонент, а разница между представлением и компонентом заключается скорее в структуре папок в проекте.

Нет никакой разницы между представлением или компонентом в проекте Vue.js. Это скорее структура папок, которая означает, что **компонент представления Vue является страницей, а компонент относится к чему-то, что можно использовать повторно и можно использовать в представлении.**

Vue.js обычно использует маршрутизатор Vue, который является официальной библиотекой для навигации по страницам в приложениях Vue.js. Маршрутизатор Vue используется для создания одностраничного приложения (SPA). Маршрутизатор Vue помогает связать URL-адрес/историю с компонентами Vue.js, это означает, что определенные пути отображают определенный компонент представления Vue.js, связанный с ним.

**Что такое компонент в Vue.js?** Компонент — это и представление Vue, и компонент по техническому использованию. Компонент определяет что-то, что можно использовать повторно быть и может сохранено в src/components. Например, компонент может быть заголовком, нижним колонтитулом, рекламой, таблицей, текстовыми полями или кнопками. Затем можно получить доступ к одному или нескольким компонентам внутри представления, например, к верхнему и нижнему колонтитулу.

Можно добавить любой компонент в router.js и получить к нему доступ по URL-адресу. Если необходимо получить доступ к компоненту через URL-адрес, обычной практикой является его определение как представления и перемещение в src/views, а не размещение в src/components.

#### Структура папок компонентов Vue.js

На изображении показана стандартная структура папок при создании проекта Vue.js.

*Иллюстрация 5: Стандартная структура проекта Vue. См. оригинальный документ.*

Компоненты находятся в папке src/components. Это может быть рабочая структура папок для обработки компонентов в небольших проектах. Данная структура хорошо работает в небольших проектах.

Когда проекты становятся больше, нужно сортировать структуру папок компонентов, чтобы упростить навигацию по проекту. Рассмотрим несколько советов, которые помогут структурировать компоненты в более крупных проектах.

На изображении ниже представлен проект большего размера, на котором без разделении на компоненты и представления было бы сложно ориентироваться.

*Иллюстрация 6: Структура крупного проекта с views и components. См. оригинальный документ.*

Компоненты разбиты по разным папкам для представлений и компонентов, чтобы упростить работу с кодовой базой.

Компонент представлений Vue относится к страницам, на которые может переходить пользователь. Представления Vue также могут использовать компоненты из папки компонентов, такие как AppHeader.vue и AppFooter.vue.

Папка компонентов относится к компонентам, которые можно повторно использовать в проекте, а также можно использовать для создания компонентов представлений Vue.

Теперь, когда известно, что компонент представления может содержать другие компоненты, можно приступить к еще большему разделению проекта.

### Создание компонентов и представления для получения и отображения данных

#### Создание представления

Весь код компоненты или представления во Vue логически можно разделить на три части: template, script, style. Template отвечает за вёрстку, html-код. Script — за все скрипты, которые используются для добавления какой-либо логики (запросы к API, вывод информации и так далее). Style — за все стили компоненты.

Ниже представлен код представления с комментариями (файл src/views/Warriors.vue).

```vue
<template>
   <div class="app">
     <h1>Портал информации о войнах в онлайн РПГ</h1>
     <button v-on:click="fetchWarriors">Получить список войнов</button> <!-- Кнопка вызывает функцию получения списка данных (функция fetchWarriors объявлена в блоке "methods") -->
     <warrior-form/> <!-- Встраивание компонента формы -->
     <warrior-list
         v-bind:warriors="warriors"
     /> <!-- Встраивание компонента вызывающего список объектов. v-bind - директива служит для так называемой data binding -- привязки данных (данные объявляются в блоке данных data() (см. код ниже)). -->
   </div>
</template>

<script>
import WarriorForm from "@/components/WarriorForm.vue";
import WarriorList from "@/components/WarriorList.vue";
import axios from "axios";

export default {
 components: {
   WarriorForm, WarriorList
 },

 data() { // data - это функция, которая возвращает объект с данными
   return {
     warriors: [], // Массив данных (передается в компонент WarriorList, получает данные средствами функции fetchWarriors
   }
 },
 methods: { // methods. Это объект, который содержит список Javascript функций, которые должны выполняться в зависимости от того, какие действия производит пользователь.
   async fetchWarriors () { // асинхронная функция для получения данных
     try {
       const response = await axios.get('http://62.109.28.95:8890/warriors/list/') // Выполнение GET-запроса Backend-серверу. Запрос вернет JSON.
       console.log(response.data.results)
       this.warriors = response.data.results // Массив данных warriors из блока(функции) data() получает значением результат только-что выполненного запроса
     } catch (e) {
       alert('Ошибка')
     }
   }

 },
 mounted() {
   this.fetchWarriors() // Vue вызывает хук mount(), когда компонент добавляется в DOM.  В данном примере это позволяет вызвать fetchWarriors для получения списка воинов до отрисовки страницы в браузере, благодаря этому страница загружается с уже полученными ранее данными.

 }
}
</script>
```

#### Создание компонента получения данных

Ниже представлен код компоненты получения данных с комментариями (файл src/components/WarriorList.vue).

```vue
<template>
 <div class="warrior" v-for="warrior in warriors"> <!-- v-for - директива для отображения списка элементов на основе массива. -->
   <div><strong>Имя:</strong> {{ warrior.name }}</div> 
   <div><strong>Расса:</strong> {{ warrior.race }}</div>
 </div>
</template>

<script>
export default {
 props: { // «Props» -- это специальное ключевое слово, обозначающее свойства . Его можно зарегистрировать в дочернем компоненте для передачи данных от родительского компонента к одному из его дочерних компонентов.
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

#### Создания формы в компоненте

Ниже представлен код компоненты получения данных с комментариями (src/components/WarriorForm.vue).

```vue
<template>
 <form @submit.prevent> <!-- @submit.prevent позволяет остановить перезагрузку страницы после нажатия кнопки -->
   <h1>Создание война</h1>
   <input
       v-model="warrior.name"
       class="input"
       type="text"
       placeholder="Имя"> <!-- Вызывает форму, при нажатии кнопки "Создать", "warrior.name" получит значение из формы -->
   <input
       v-model="warrior.race"
       class="input"
       type="text"
       placeholder="Расса">
   <button class="btn" v-on:click="createWarrior">Cоздать</button> <!-- Нажатие кнопки "Создать" вызывает метод "createWarrior" и записывает данные в объект "warrior" -->
 </form>
</template>

<script>
import axios from "axios";

export default {
 name: "WarriorForm",
 data () {
   return {
     warrior: {
       name: '',
       race: ''
     }
   }
 },
 methods: {
   createWarrior() {
     axios.post('http://62.109.28.95:8890/warrior/create1', {
       race: this.warrior.race,
       name: this.warrior.name,
     })
 }
}
</script>

<style scoped>

</style>
```

#### Запуск разработанного представления и компонент

Перед запуском проекта необходимо обновить роутер (src/router/index.js). Добавить ссылку на новое представление.

```js
{
   path: '/warriors',
   component: Warriors
}
```

Для выполнения практических развернут общий Backend-сервер. При желании, бэкенд можно развернуть локально  [https://github.com/TonikX/ITMO_ICT_WebDevelopment_Examples](https://github.com/TonikX/ITMO_ICT_WebDevelopment_Examples).

Запуск версии для разработки осуществляется командой npm run dev

*Иллюстрация 7: Результат запуска представления Warriors. См. оригинальный документ.*

## Что дальше?

Для более продуктивной работы с vue.js рекомендуется изучить:

[https://vuetifyjs.com/en/](https://vuetifyjs.com/en/) - библиотека стилей для vue.js.

[https://codingbeautydev.com/blog/vue-button-link/](https://codingbeautydev.com/blog/vue-button-link/) - интрукция о том, как сделать** гиперссылку**.

[https://sfc.vuejs.org/#eNp9UkFOwzAQ/MrKl4LUJPcoIBUewAFumENotjRVYlvrTVop6t/Z2HFUgUCKIo93djzj9aR2zuXjgKpUld9T6/hRG7w4SwwNHuqhY5i0AWhqru/u4xqAkAcyCQF47HDP2JSw2W22adc6bq3xJbynHYAJGC8svBeDmy2MdTdg6ILr2nfDejvbG9bTX6wj4a3as/AS7SMuApaffFWxJhXA2LuuZhQEUMUgMGa9bbB70Col0yoQhBJTCeVgSQgLbE2KqxWUwchazANcFcT4tJDzOQBcF7NVEXejlSIeHVxqrpp2fHxdr1kUkjNpr4q5Oidb06itavt5jFlfu/zkrZERh3nppSBGRSeerJW8gRlrdWR2viwKf9jPD+Pkc0tfhaxyGgy3Pebo++yT7NkjibBWy0SChpimESkjNA0S0n+aP6i/dNPE1PUbO4beKQ==](https://sfc.vuejs.org/#eNp9UkFOwzAQ/MrKl4LUJPcoIBUewAFumENotjRVYlvrTVop6t/Z2HFUgUCKIo93djzj9aR2zuXjgKpUld9T6/hRG7w4SwwNHuqhY5i0AWhqru/u4xqAkAcyCQF47HDP2JSw2W22adc6bq3xJbynHYAJGC8svBeDmy2MdTdg6ILr2nfDejvbG9bTX6wj4a3as/AS7SMuApaffFWxJhXA2LuuZhQEUMUgMGa9bbB70Col0yoQhBJTCeVgSQgLbE2KqxWUwchazANcFcT4tJDzOQBcF7NVEXejlSIeHVxqrpp2fHxdr1kUkjNpr4q5Oidb06itavt5jFlfu/zkrZERh3nppSBGRSeerJW8gRlrdWR2viwKf9jPD+Pkc0tfhaxyGgy3Pebo++yT7NkjibBWy0SChpimESkjNA0S0n+aP6i/dNPE1PUbO4beKQ==) - Пример того, как сделать **селектор для формы из JSON** (к примеру с выбором юзера для внешнего ключа)

[https://sfc.vuejs.org/#eNp9kd1qhDAQhV9lyM22sJr7xQrbvkCht7nJmtnWJX9Moi2I795RV+m2bEE05+TMZzIziGOMZd+hOIgqNdTGXCuPXzFQBoNn3dkMg/IARmf98LisAQhzR35VAAktNhnNAXa7xRunD7/4qeRGZpHRRaszsgKoUtS+hretfBg2FowjV077S3K2oS9cMGiflFhzSswBjoSY2+DBtEmfLAN6bTvkJCdeLeqEVzYEj5Vc0re19fGO/3zHf7nx+bzzD1hUcruo2IvWTR0tnI7lJQXP3Z5bp64bSQm++kJWgscxaSU+co7pIGU6N9OMLqkM9C55VVLnc+uwxOSKE4XPhMRgJfY/GHwW6pEKQm+QkP5j/or+4a7DFOM34ey/5g==](https://sfc.vuejs.org/#eNp9kd1qhDAQhV9lyM22sJr7xQrbvkCht7nJmtnWJX9Moi2I795RV+m2bEE05+TMZzIziGOMZd+hOIgqNdTGXCuPXzFQBoNn3dkMg/IARmf98LisAQhzR35VAAktNhnNAXa7xRunD7/4qeRGZpHRRaszsgKoUtS+hretfBg2FowjV077S3K2oS9cMGiflFhzSswBjoSY2+DBtEmfLAN6bTvkJCdeLeqEVzYEj5Vc0re19fGO/3zHf7nx+bzzD1hUcruo2IvWTR0tnI7lJQXP3Z5bp64bSQm++kJWgscxaSU+co7pIGU6N9OMLqkM9C55VVLnc+uwxOSKE4XPhMRgJfY/GHwW6pEKQm+QkP5j/or+4a7DFOM34ey/5g==) - Пример того, как сделать **селектор для формы** (к примеру с выбором типа номера)

Разобраться с тем, как работают стейт-менеджеры **(для лабы не обязательно)**.

[https://alltalks.dev/talk/state-management-talks](https://alltalks.dev/talk/state-management-talks) - в целом о стейт мененджерах

[https://pinia.vuejs.org/](https://pinia.vuejs.org/) - рекомендованный стейт-мененджер
