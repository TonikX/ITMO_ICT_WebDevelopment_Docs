# Практика 4.1 — Базовые конструкции JavaScript

**Цель:** ознакомиться с базовыми конструкциями JavaScript.

!!! note
    Можно пропустить, если уже есть базовые знания JS. Сдавать не нужно.

[Оригинальный текст практической работы 4.1](https://docs.google.com/document/d/1lurVq_ddbKQ-rORvxF3T9PlPPy-sOgHwFazCI0yEqYY/edit?usp=sharing).

## Краткий справочник

```js
const users = [
  { id: 1, name: 'Анна', active: true },
  { id: 2, name: 'Иван', active: false }
]

const activeNames = users
  .filter(user => user.active)
  .map(user => user.name)

console.log(activeNames)
```

- `const` — объявление переменной без возможности переприсваивания; `let` — с возможностью переприсваивания.
- Массивы и объекты используются для представления коллекций и записей.
- `map`, `filter`, `find` позволяют преобразовывать и выбирать данные.
- Стрелочные функции удобны для обработки коллекций и событий.

## Асинхронные запросы

```js
async function getUsers() {
  const response = await fetch('/api/users/')
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`)
  }
  return response.json()
}
```

Адрес приведён для примера: используйте реально существующий эндпоинт своего API. `async/await` позволяет работать с Promise, а `try/catch` — обрабатывать ошибки.

## Дополнительные упражнения для самопроверки

1. Создать массив объектов своей предметной области.
2. Отфильтровать объекты по условию и получить массив их названий.
3. Написать функцию получения JSON по HTTP и обработки ошибки.

Эти упражнения дополняют исходную практику и не являются отдельной обязательной сдачей.

[MDN: руководство по JavaScript](https://developer.mozilla.org/ru/docs/Web/JavaScript/Guide).
