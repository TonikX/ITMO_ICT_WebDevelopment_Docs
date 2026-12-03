# Практика 4.1 — Базовые конструкции JavaScript

**Цель:** освоить конструкции JavaScript, необходимые для работы с Vue.js: переменные, условия, циклы, функции, объекты, массивы, события и асинхронную загрузку данных.

!!! note "Порядок выполнения"
    Практику можно пропустить, если вы уже владеете базовым JavaScript. Отдельно сдавать её не нужно. Упражнения и вопросы ниже предназначены для самостоятельной подготовки к [практике 4.2](practice2.md).

Это новая авторская редакция занятия. Она заменяет краткий справочник, размещённый ранее, и не является восстановлением недоступного Google Docs. Все примеры выполняются локально, без обращения к общему учебному серверу.

**Результат:** небольшая страница со списком воинов, поиском по имени, добавлением записи через форму и загрузкой начальных данных из JSON-файла.

## 1. Подготовка и первый запуск

JavaScript добавляет поведение HTML-странице: обрабатывает действия пользователя, изменяет содержимое документа и отправляет HTTP-запросы. В этой практике код выполняется в браузере. Node.js и библиотеки устанавливать не требуется.

Понадобятся редактор кода, современный браузер с инструментами разработчика и Python из предыдущих лабораторных работ для запуска локального HTTP-сервера.

Создайте отдельную папку `practice-4-1`, а в ней два файла:

```text
practice-4-1/
├── index.html
└── main.js
```

Содержимое `index.html`:

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Практика 4.1 — JavaScript</title>
  <script src="main.js" defer></script>
</head>
<body>
  <h1>Изучаем JavaScript</h1>
</body>
</html>
```

Содержимое `main.js`:

```js
console.log('JavaScript подключён')
```

Атрибут `defer` откладывает выполнение скрипта до завершения разбора HTML, поэтому элементы страницы будут доступны к моменту запуска кода.

В терминале перейдите в папку `practice-4-1` и запустите:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Если в вашей системе команда называется `python3`, используйте её вместо `python`. Откройте `http://127.0.0.1:8080/`, затем инструменты разработчика и вкладку **Console**. В ней должна появиться строка `JavaScript подключён`. На вкладке **Network** убедитесь, что `main.js` загружается со статусом 200. Сервер оставьте работать; остановить его можно сочетанием `Ctrl+C`.

!!! tip "Как выполнять примеры"
    Примеры в разделах 2–8 независимы: для каждого заменяйте содержимое `main.js`, сохраняйте файл и обновляйте страницу. Не объединяйте их без изменений — имена переменных повторяются. В разделе 11 приведён отдельный полный вариант приложения.

!!! warning "Открывайте страницу через HTTP"
    Не открывайте `index.html` двойным щелчком через `file://`: позднее браузеру потребуется загружать JSON через Fetch API. Если порт 8080 занят, выберите свободный порт и используйте его в адресе страницы.

## 2. Переменные и типы данных

Переменная связывает имя со значением. Используйте `const`, если не собираетесь присваивать переменной другое значение, и `let`, если переприсваивание потребуется.

```js
const warriorName = 'Анна'
let level = 1
level = level + 1

console.log(warriorName, level) // Анна 2
```

Объявления `let` и `const` имеют область видимости блока `{ ... }`. Обращение к ним до объявления приводит к ошибке. В новых примерах этой практики `var` не используется.

Основные типы, с которыми предстоит работать:

| Тип | Пример | Для чего используется |
|---|---|---|
| `string` | `'Анна'` | Текст |
| `number` | `10`, `2.5` | Числа |
| `boolean` | `true`, `false` | Логические значения |
| `undefined` | `let selected` | Значение ещё не задано |
| `null` | `const selected = null` | Явное отсутствие значения |
| `object` | `{ name: 'Анна' }` | Набор свойств |

Массив — специальный вид объекта. Проверять, является ли значение массивом, удобно через `Array.isArray(value)`. Кроме перечисленных типов, в языке существуют `bigint` и `symbol`; для этой практики они не нужны.

```js
const name = 'Анна'
const level = 10
const active = true
let selected

console.log(typeof name) // string
console.log(typeof level) // number
console.log(typeof active) // boolean
console.log(selected) // undefined
console.log(typeof null) // object — историческая особенность JavaScript
```

`const` запрещает переприсвоить переменную, но не делает объект неизменяемым:

```js
const warrior = { name: 'Анна', level: 1 }
warrior.level = 2
console.log(warrior.level) // 2

// warrior = {} // TypeError: переприсваивание const запрещено
```

!!! task "Самостоятельно"
    Создайте переменные с именем, уровнем и признаком активности персонажа. Увеличьте уровень на единицу и выведите результаты вместе с их типами.

## 3. Операторы и преобразование значений

Для арифметики используются `+`, `-`, `*`, `/`, `%` (остаток от деления), `**` (возведение в степень). Оператор `+` также соединяет строки.

```js
console.log(5 + 2) // 7
console.log('5' + 2) // '52'
console.log(Number('5') + 2) // 7
console.log(7 % 2) // 1

const name = 'Анна'
const level = 10
console.log(`${name}: уровень ${level}`) // Анна: уровень 10
```

Строка в обратных кавычках — шаблонная строка. Конструкция `${...}` вставляет в неё результат выражения.

Для сравнения используйте `===` и `!==`: они сравнивают без неявного преобразования типов. Операторы `>`, `<`, `>=`, `<=` сравнивают значения. `&&` означает логическое «и», `||` — «или», `!` — отрицание.

```js
console.log(5 === '5') // false
console.log(5 === Number('5')) // true
console.log(10 >= 5 && 10 < 20) // true
console.log(!true) // false

const rawLevel = '12'
const level = Number(rawLevel)
console.log(Number.isFinite(level)) // true
console.log(Number.isNaN(Number('воин'))) // true
```

Значения полей формы обычно являются строками, даже если пользователь вводит число. Преобразовывайте ввод явно и проверяйте результат. Учтите, что `Number('')` даёт `0`: проверка на пустой ввод должна предшествовать преобразованию.

В условиях `false`, `0`, `''`, `null`, `undefined` и `NaN` ведут себя как ложные значения; пустые массивы `[]` и объекты `{}` — как истинные. Операторы `&&` и `||` возвращают один из операндов, а не обязательно `boolean`.

## 4. Условия и циклы

Условный оператор выбирает ветку выполнения:

```js
const level = 12

if (level >= 10) {
  console.log('Доступ к заданию открыт')
} else {
  console.log('Нужно повысить уровень')
}

const status = level >= 10 ? 'Опытный' : 'Новичок'
console.log(status) // Опытный
```

Тернарный оператор `условие ? значение1 : значение2` удобен для короткого выбора значения. Для нескольких действий используйте `if`.

Для выбора по конкретным значениям подходит `switch`. `break` завершает выбранную ветку:

```js
const race = 'd'

switch (race) {
  case 's':
    console.log('student')
    break
  case 'd':
    console.log('developer')
    break
  default:
    console.log('Другая категория')
}
```

Цикл `for` задаёт начальное значение, условие продолжения и действие после каждой итерации. `for...of` перебирает значения массива:

```js
for (let i = 1; i <= 3; i += 1) {
  console.log(i) // 1, затем 2, затем 3
}

const names = ['Анна', 'Иван', 'Ольга']
for (const name of names) {
  console.log(name)
}
```

В циклах `break` прекращает перебор, а `continue` переходит к следующей итерации. Не путайте `for...of` со `for...in`: последний перебирает имена перечисляемых свойств, а не значения элементов.

Цикл `while` выполняется, пока условие истинно. Изменяйте данные, от которых зависит условие, иначе цикл может стать бесконечным:

```js
let attempts = 0
while (attempts < 3) {
  attempts += 1
  console.log(`Попытка ${attempts}`)
}
```

!!! task "Самостоятельно"
    Создайте массив уровней `[3, 10, 15, 7]`. Выведите только значения не меньше 10 и посчитайте, сколько таких значений встретилось.

## 5. Функции и область видимости

Функция объединяет действия под одним именем. Параметры принимают входные данные, `return` возвращает результат и завершает выполнение функции.

```js
function describeWarrior(name, level = 1) {
  return `${name}: уровень ${level}`
}

console.log(describeWarrior('Анна', 10)) // Анна: уровень 10
console.log(describeWarrior('Иван')) // Иван: уровень 1

const isExperienced = level => level >= 10
console.log(isExperienced(12)) // true
```

Стрелочная функция с одним выражением возвращает его результат автоматически. Если после `=>` стоит блок `{ ... }`, результат нужно вернуть через `return`. Чтобы кратко вернуть объект, заключите его в круглые скобки: `name => ({ name })`.

Переменная, объявленная внутри функции или блока, недоступна снаружи этого блока:

```js
function getNextLevel(level) {
  const nextLevel = level + 1
  return nextLevel
}

console.log(getNextLevel(3)) // 4
// console.log(nextLevel) // ReferenceError: переменная локальна для функции
```

Функции можно передавать другим функциям как значения. Это используется в обработчиках событий и методах массивов. Вызов `handler()` выполняет функцию сразу, а передача `handler` позволяет вызвать её позже.

### Методы объектов и `this`

Свойство объекта, содержащее функцию, называют методом. При вызове `warrior.describe()` значение `this` внутри обычного метода указывает на объект `warrior`:

```js
const warrior = {
  name: 'Анна',
  level: 10,
  describe() {
    return `${this.name}: уровень ${this.level}`
  }
}

console.log(warrior.describe()) // Анна: уровень 10
```

Значение `this` у обычной функции зависит от способа вызова. У стрелочной функции собственного `this` нет: она использует его из окружающего контекста. Поэтому в [Options API практики 4.2](practice2.md) методы, обращающиеся к `this.warriors`, не следует объявлять стрелочными функциями. При этом стрелочные функции удобны внутри `map`, `filter` и других обработчиков, которым собственный `this` не нужен.

## 6. Объекты и массивы

Объект хранит связанные свойства, массив — упорядоченную коллекцию. Индексация массива начинается с нуля.

```js
const warriors = [
  { id: 1, name: 'Анна', race: 's', level: 12 },
  { id: 2, name: 'Иван', race: 'd', level: 5 },
  { id: 3, name: 'Ольга', race: 't', level: 20 }
]

console.log(warriors.length) // 3
console.log(warriors[0].name) // Анна

const experienced = warriors.filter(warrior => warrior.level >= 10)
const names = experienced.map(warrior => warrior.name)
const selected = warriors.find(warrior => warrior.id === 2)

console.log(names) // ['Анна', 'Ольга']
console.log(selected.name) // Иван
console.log(warriors.find(warrior => warrior.id === 99)) // undefined
```

| Метод | Результат |
|---|---|
| `filter(predicate)` | Новый массив элементов, для которых условие истинно |
| `map(transform)` | Новый массив результатов преобразования |
| `find(predicate)` | Первый подходящий элемент или `undefined` |
| `some(predicate)` | Есть ли хотя бы один подходящий элемент |
| `every(predicate)` | Подходят ли все элементы; для пустого массива — `true` |
| `push(value)` | Добавляет элемент в исходный массив, возвращает новую длину |

`map` и `filter` не изменяют сам исходный массив, но содержащиеся в нём объекты могут оставаться общими. Например, изменение свойства объекта из результата `filter` будет видно и в исходной коллекции.

Для сортировки чисел задавайте функцию сравнения. `sort` изменяет исходный массив, поэтому сначала сделайте его копию:

```js
const levels = [3, 20, 10]
const sorted = [...levels].sort((a, b) => a - b)

console.log(sorted) // [3, 10, 20]
console.log(levels) // [3, 20, 10]
```

!!! task "Самостоятельно"
    Создайте массив из трёх объектов своей предметной области. С помощью `filter` выберите объекты по условию, через `map` получите их названия, а через `find` найдите запись по идентификатору. Обработайте случай, когда запись не найдена.

## 7. Деструктуризация, spread и отсутствующие данные

Деструктуризация извлекает свойства объекта или элементы массива в переменные. Оператор spread `...` позволяет скопировать свойства или элементы:

```js
const warrior = { id: 1, name: 'Анна', level: 10 }
const { name, level } = warrior
const upgraded = { ...warrior, level: level + 1 }
const names = ['Анна', 'Иван']
const [firstName] = names

console.log(name, firstName) // Анна Анна
console.log(upgraded.level) // 11
console.log(warrior.level) // 10
```

Это поверхностное копирование: вложенные объекты не копируются рекурсивно.

Оператор `?.` останавливает обращение к свойствам, если слева `null` или `undefined`. Оператор `??` подставляет запасное значение только для `null` и `undefined`:

```js
const selected = undefined
console.log(selected?.name ?? 'Воин не найден') // Воин не найден
console.log(0 ?? 1) // 0
console.log(0 || 1) // 1
```

`?.` не заменяет проверку корректности данных целиком. Например, перед перебором ответа API нужно убедиться, что он действительно содержит массив.

### Модули: `import` и `export`

В Vue-проекте код разделяется на файлы-модули. `export` делает значение доступным за пределами файла, а `import` подключает его в другом модуле.

Для отдельного эксперимента создайте рядом с `main.js` файл `utils.js`:

```js
export function describeWarrior(name) {
  return `Воин: ${name}`
}
```

В `main.js` оставьте:

```js
import { describeWarrior } from './utils.js'

console.log(describeWarrior('Анна')) // Воин: Анна
```

В `index.html` замените тег подключения скрипта на `<script type="module" src="main.js"></script>`. Модуль выполняется после разбора HTML автоматически. Откройте страницу через HTTP-сервер: в консоли появится `Воин: Анна`.

Это именованный экспорт — имя при импорте должно соответствовать экспортированному. В практике 4.2 встретится также `export default`: это экспорт по умолчанию, который импортируют без фигурных скобок, например `import Hello from './Hello.vue'`. Для следующего независимого примера восстановите обычное подключение `<script src="main.js" defer></script>`; дополнительный файл `utils.js` в итоговом приложении не используется.

## 8. JSON и обработка ошибок

JSON — текстовый формат обмена данными. Объект JavaScript и JSON-строка — разные значения. `JSON.stringify` создаёт строку, `JSON.parse` разбирает её обратно:

```js
const warrior = { id: 1, name: 'Анна', race: 's' }
const text = JSON.stringify(warrior)
const restored = JSON.parse(text)

console.log(typeof text) // string
console.log(restored.name) // Анна
```

В JSON имена свойств и строки заключаются в двойные кавычки. Комментарии, функции, `undefined` и завершающие запятые форматом не поддерживаются.

Операция может завершиться исключением. `try` содержит проверяемые действия, `catch` обрабатывает ошибку, а необязательный `finally` выполняется после них независимо от результата:

```js
try {
  const value = JSON.parse('{broken json}')
  console.log(value)
} catch (error) {
  console.error('Не удалось разобрать JSON:', error.message)
} finally {
  console.log('Попытка разбора завершена')
}
```

Не скрывайте ошибки пустым `catch`: пользователь должен понимать, почему действие не выполнено, а разработчик — иметь возможность найти причину.

## 9. DOM и события

DOM (Document Object Model) представляет HTML-документ как дерево объектов. Через него JavaScript получает элементы страницы и изменяет их содержимое.

Добавьте в `index.html` перед `</body>`:

```html
<button id="greet" type="button">Поздороваться</button>
<p id="message" aria-live="polite"></p>
```

Замените `main.js`:

```js
const button = document.querySelector('#greet')
const message = document.querySelector('#message')

button.addEventListener('click', () => {
  message.textContent = 'Привет! Обработчик события работает.'
})
```

`querySelector` возвращает первый подходящий элемент или `null`, если он не найден. Здесь элементы гарантированы разметкой и загрузкой скрипта с `defer`. Если возникает ошибка обращения к `null`, проверьте селектор, наличие элемента и момент запуска кода.

`addEventListener` регистрирует функцию, которая будет вызвана при событии. Текст выводится через `textContent`: введённые пользователем HTML-теги не превращаются в разметку. Для создания новых элементов используйте `document.createElement` и `append`.

При обработке отправки формы событие `submit` позволяет поддержать и кнопку, и клавишу Enter. Метод `event.preventDefault()` отменяет стандартную отправку с переходом на другую страницу. Полный пример находится в разделе 11.

## 10. Асинхронная загрузка: Promise, `async` и `await`

HTTP-запрос не возвращает данные мгновенно. Promise представляет будущий результат операции: она может завершиться успешно или с ошибкой. `async` делает функцию асинхронной — её вызов возвращает Promise. `await` внутри такой функции ожидает результат Promise, позволяя остальному приложению продолжать работу.

Создайте рядом с `index.html` файл `warriors.json`:

```json
[
  { "id": 1, "name": "Анна", "race": "s" },
  { "id": 2, "name": "Иван", "race": "d" },
  { "id": 3, "name": "Ольга", "race": "t" }
]
```

Замените `main.js` следующим примером и обновите страницу через локальный HTTP-сервер:

```js
async function getWarriors() {
  const response = await fetch('./warriors.json', { cache: 'no-store' })
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`)
  }
  const data = await response.json()
  if (!Array.isArray(data)) {
    throw new Error('В ответе ожидался массив')
  }
  return data
}

async function main() {
  try {
    const warriors = await getWarriors()
    console.table(warriors)
  } catch (error) {
    console.error('Загрузка не выполнена:', error.message)
  }
}

main()
```

На вкладке **Network** появится GET `warriors.json`, а в **Console** — таблица из трёх записей. Это настоящий HTTP-запрос к вашему локальному серверу, но данные пока хранятся в статическом файле.

`fetch` не считает HTTP 404 или 500 отклонением Promise: нужно отдельно проверять `response.ok`. Метод `response.json()` тоже асинхронный и может завершиться ошибкой, если сервер вернул невалидный JSON. Сетевая ошибка, HTTP-ошибка и ошибка формата данных — разные причины неудачной загрузки.

Для самопроверки временно переименуйте `warriors.json`: запрос должен вернуть 404, а обработчик — вывести сообщение об ошибке. Затем верните имя файла. Можно также временно испортить JSON и проверить обработку ошибки разбора.

## 11. Итоговый пример — каталог воинов

Соберите изученные конструкции в одном приложении. Полностью замените `index.html` и `main.js` кодом ниже; `warriors.json` оставьте из раздела 10. Не дописывайте итоговый скрипт к предыдущим примерам.

Итоговая структура:

```text
practice-4-1/
├── index.html
├── main.js
└── warriors.json
```

### Разметка `index.html`

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Каталог воинов</title>
  <script src="main.js" defer></script>
</head>
<body>
  <h1>Каталог воинов</h1>
  <button id="reload" type="button">Загрузить исходный список</button>
  <p id="status" role="status"></p>
  <p id="error" role="alert"></p>

  <label for="search">Поиск по имени</label>
  <input id="search" type="search">
  <p id="count"></p>
  <ul id="warriors"></ul>

  <form id="warrior-form">
    <fieldset id="form-fields">
      <legend>Добавить воина</legend>
      <label for="name">Имя</label>
      <input id="name" name="name" required maxlength="120">
      <label for="race">Раса</label>
      <select id="race" name="race" required>
        <option value="" disabled selected>Выберите расу</option>
        <option value="s">student</option>
        <option value="d">developer</option>
        <option value="t">teamlead</option>
      </select>
      <button type="submit">Добавить</button>
    </fieldset>
  </form>
</body>
</html>
```

### Поведение `main.js`

```js
const list = document.querySelector('#warriors')
const search = document.querySelector('#search')
const count = document.querySelector('#count')
const status = document.querySelector('#status')
const error = document.querySelector('#error')
const reload = document.querySelector('#reload')
const form = document.querySelector('#warrior-form')
const fields = document.querySelector('#form-fields')
const nameInput = document.querySelector('#name')
const raceInput = document.querySelector('#race')

const races = { s: 'student', d: 'developer', t: 'teamlead' }
let warriors = []
let nextId = 1

function renderWarriors() {
  const query = search.value.trim().toLocaleLowerCase('ru')
  const visible = warriors.filter(warrior =>
    warrior.name.toLocaleLowerCase('ru').includes(query)
  )

  list.replaceChildren()
  for (const warrior of visible) {
    const item = document.createElement('li')
    item.textContent = `${warrior.name} — ${races[warrior.race]}`
    list.append(item)
  }

  count.textContent = `Показано: ${visible.length} из ${warriors.length}`
}

function isWarrior(value) {
  return value !== null && typeof value === 'object' &&
    Number.isSafeInteger(value.id) && value.id > 0 &&
    typeof value.name === 'string' && value.name.trim().length > 0 &&
    ['s', 'd', 't'].includes(value.race)
}

async function loadWarriors() {
  reload.disabled = true
  fields.disabled = true
  status.textContent = 'Загрузка…'
  error.textContent = ''

  try {
    const response = await fetch('./warriors.json', { cache: 'no-store' })
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }
    const data = await response.json()
    if (!Array.isArray(data) || !data.every(isWarrior)) {
      throw new Error('Ожидался массив воинов с полями id, name и race')
    }

    warriors = data
    nextId = warriors.reduce((max, warrior) => Math.max(max, warrior.id), 0) + 1
    renderWarriors()
    status.textContent = 'Исходный список загружен'
  } catch (cause) {
    status.textContent = ''
    error.textContent = `Не удалось загрузить список: ${cause.message}`
  } finally {
    reload.disabled = false
    fields.disabled = false
  }
}

search.addEventListener('input', renderWarriors)
reload.addEventListener('click', loadWarriors)

form.addEventListener('submit', event => {
  event.preventDefault()
  const name = nameInput.value.trim()
  const race = raceInput.value

  if (!name || name.length > 120 || !['s', 'd', 't'].includes(race)) {
    error.textContent = 'Введите имя от 1 до 120 символов и выберите расу'
    return
  }

  warriors.push({ id: nextId, name, race })
  nextId += 1
  form.reset()
  error.textContent = ''
  status.textContent = 'Воин добавлен в локальный список'
  renderWarriors()
})

renderWarriors()
loadWarriors()
```

Здесь `renderWarriors` отделяет отображение от изменения данных, `filter` отбирает записи по строке поиска, а обработчик `submit` изменяет массив и повторно отображает список. Поля формы блокируются на время загрузки, чтобы ответ не перезаписал только что добавленную запись.

Метод `reduce` сводит массив к одному значению. В данном случае он находит максимальный `id`, начиная с `0`; следующий локальный идентификатор на единицу больше. Проверка `every(isWarrior)` не позволяет передать в отображение записи с неожиданной структурой. В реальном приложении сервер отвечает за идентификаторы и проверку входных данных.

!!! note "Где сохраняются изменения"
    Кнопка «Добавить» изменяет только массив в памяти страницы. Она не отправляет POST и не записывает данные в `warriors.json`. Перезагрузка страницы или успешная загрузка исходного списка удаляет локальные добавления. При ошибке загрузки уже отображаемые данные сохраняются. Если новый воин не виден, проверьте строку поиска.

### Проверка результата

1. Обновите страницу. Должны появиться три воина и сообщение `Показано: 3 из 3`.
2. Введите `АННА` в поиск. Должна остаться одна запись: поиск не зависит от регистра. Очистите поле.
3. Введите новое имя, выберите расу и отправьте форму. Запись должна появиться, а поля формы — очиститься. Проверьте отправку клавишей Enter в поле имени.
4. Попробуйте отправить пустую форму. Браузер должен остановить отправку. Имя из пробелов должно отклоняться обработчиком JavaScript.
5. Введите имя `<b>Тест</b>`. Оно должно отобразиться как обычный текст, без жирного шрифта и без создания HTML-тега.
6. Нажмите «Загрузить исходный список». После успешного GET должны снова остаться только три исходные записи.
7. Переименуйте JSON-файл и повторите загрузку. Должно появиться сообщение `HTTP 404`, существующие записи должны остаться, кнопка загрузки и форма — снова стать доступными. Верните файл на место.
8. Временно замените содержимое JSON на `{}`. Должна отображаться ошибка структуры ответа. Восстановите исходный массив.
9. Проверьте Console: при обычной работе не должно быть необработанных ошибок. На вкладке Network должны быть локальные GET-запросы, а не POST на учебный сервер.

## 12. Упражнения для самостоятельной работы

Упражнения не вводят дополнительных требований к сдаче лабораторной работы.

1. Добавьте отображение текста «Ничего не найдено», когда результат поиска пуст.
2. Добавьте фильтр по расе и совместите его с поиском по имени.
3. Добавьте кнопку удаления записи из локального массива по `id`. Для создания нового массива используйте `filter`.
4. Добавьте сортировку по имени. Объясните, почему сортировка не должна случайно изменять исходную коллекцию.
5. Добавьте поле `level` и проверку, что введено целое неотрицательное число. Обновите исходный JSON и проверку структуры ответа.
6. Замените воинов объектами своей предметной области, сохранив загрузку, поиск и добавление.

## 13. Самопроверка и переход к Vue.js

Перед переходом дальше убедитесь, что можете объяснить:

- чем `const` отличается от `let` и почему объект в `const` можно изменять;
- чем `===` отличается от `==` и зачем преобразовывать ввод из формы;
- что возвращают `map`, `filter`, `find` и `reduce`;
- чем функция отличается от её вызова и что происходит с `this` в стрелочной функции;
- чем объект JavaScript отличается от JSON-строки;
- почему для Fetch API нужны `await`, проверка `response.ok` и обработка ошибок;
- зачем отменять стандартную отправку формы и повторно отображать список;
- почему локальное изменение массива не создаёт запись в базе данных.

В [практике 4.2](practice2.md) эти же задачи решаются средствами Vue: данные хранятся в `data()`, функции — в `methods`, поля связываются через `v-model`, а списки отображаются через `v-for`. Вместо ручного обновления DOM используется реактивность. Для HTTP-запросов применяется Axios, а создание записи выполняется через реальный backend. В [практике 4.3](practice3.md) разбирается доступ к API из другого origin.

## Полезные материалы

- [MDN: руководство по JavaScript](https://developer.mozilla.org/ru/docs/Web/JavaScript/Guide)
- [MDN: методы массивов](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN: DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [MDN: использование Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN: async function](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Statements/async_function)
