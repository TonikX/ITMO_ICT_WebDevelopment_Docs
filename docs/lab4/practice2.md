# Практика 4.2 — Работа с Vue.js

**Цель:** получить представление о работе Vue.js.

[Оригинальный текст практической работы 4.2](https://docs.google.com/document/d/1kSXkW6Vcis8z-TunNALcapCVmMHps3jaDdIP4rZkV9E/edit?usp=sharing).

Ниже приведён дополнительный пример на Vue 3 с Composition API. Он помогает перейти от практики к реализации клиента ЛР4, но не заменяет задания оригинальной практической работы.

## Создание проекта

Установите Node.js версии, поддерживаемой используемой версией Vite.

```bash
npm create vue@latest
cd <имя-проекта>
npm install
npm run dev
```

При создании проекта можно выбрать Vue Router. Откройте адрес, который выводится в терминале.

## Пример компонента

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
const items = ref([])
let nextId = 1

function addItem() {
  if (!name.value.trim()) return
  items.value.push({ id: nextId++, name: name.value.trim() })
  name.value = ''
}
</script>

<template>
  <form @submit.prevent="addItem">
    <input v-model="name" placeholder="Название">
    <button type="submit">Добавить</button>
  </form>
  <ul>
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

## Подключение REST API

Установите Axios:

```bash
npm install axios
```

В файле `.env.local` задайте базовый адрес своего API:

```dotenv
VITE_API_URL=http://localhost:8000
```

Создайте `src/api.js`:

```js
import axios from 'axios'

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL
})
```

Пример получения списка (замените путь на эндпоинт своего API):

```vue
<script setup>
import { onMounted, ref } from 'vue'
import { api } from './api'

const items = ref([])
const loading = ref(false)
const error = ref('')

async function loadItems() {
  loading.value = true
  error.value = ''
  try {
    const { data } = await api.get('/api/items/')
    items.value = Array.isArray(data) ? data : data.results
  } catch {
    error.value = 'Не удалось загрузить данные'
  } finally {
    loading.value = false
  }
}

onMounted(loadItems)
</script>

<template>
  <p v-if="loading">Загрузка...</p>
  <p v-else-if="error">{{ error }}</p>
  <p v-else-if="!items.length">Нет данных</p>
  <ul v-else>
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

## Авторизация

Для стандартной токенной конфигурации Djoser с префиксом `/auth/` запрос входа может выглядеть так:

```js
const { data } = await api.post('/auth/token/login/', {
  username,
  password
})
const token = data.auth_token
const profile = await api.get('/auth/users/me/', {
  headers: { Authorization: `Token ${token}` }
})
```

Проверьте пути, поля и тип токена по документации своего API из ЛР3. Реализуйте также регистрацию и изменение учётных данных. Не записывайте пароль или токен в логи.

## Библиотека интерфейсов

Для ЛР4 необходимо подключить Vuetify или аналогичную библиотеку. Используйте её компоненты для форм, кнопок, таблиц и других элементов согласно согласованным интерфейсам.

- [Установка Vuetify](https://vuetifyjs.com/en/getting-started/installation/)
- [Vue Router](https://router.vuejs.org/)
- [Axios](https://axios-http.com/docs/intro)
- [Djoser](https://djoser.readthedocs.io/)

Следующий шаг — [настроить CORS](practice3.md), если клиент и сервер работают на разных origin.
