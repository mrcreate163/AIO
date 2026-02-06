
---

# Project AIO (All in One) — Design Document

**Статус:** 🏗 В разработке
**Архитектура:** Microservices + Server-Driven UI (SDUI)
**Роль:** Пет-проект / Платформа-конструктор

---

## 1. Концепция

**AIO** — это модульное веб-приложение (Super App).

* **Идея:** Создать единую точку входа для множества мелких бытовых утилит (Тренировки, Финансы, Заметки), не переписывая фронтенд для каждой из них.
* **Ключевая особенность:** Весь UI определяется на Бэкенде (Java). Фронтенд (Shell) является универсальным рендерером JSON-схем.

---

## 2. Архитектура системы

### Компоненты

1. **Frontend Shell (The Renderer):**
* "Глупое" SPA (React/Vue).
* Задача: Запросить JSON у Gateway, отрисовать компоненты рекурсивно, обрабатывать клики (Actions).
* Не содержит бизнес-логики конкретных сервисов.


2. **API Gateway:**
* Единая точка входа (`/api/v1/...`).
* Маршрутизирует запросы к нужному микросервису в зависимости от URL или заголовков.
* (В будущем) Агрегирует UI от разных сервисов (например, меню).


3. **Microservices (Plugins):**
* **Core Service:** Аутентификация, профиль пользователя, список доступных модулей.
* **Gym Service (Пример):** Логика тренировок. Возвращает SDUI-схемы экранов тренировки.
* **Other Services:** Любые будущие идеи.



---

## 3. SDUI Протокол (The Contract)

Это самое важное. Контракт общения между Бэком и Фронтом.

### Структура ответа (Screen Response)

Любой экран возвращается в таком формате:

```json
{
  "screen_id": "workout_details",
  "title": "Тренировка Спины",
  "layout": {
    "type": "CONTAINER",
    "orientation": "VERTICAL",
    "children": [ ...Array of Components... ]
  }
}

```

### Базовые компоненты (Component Library)

Каждый компонент имеет `type` и `props`.

1. **TEXT**
* Props: `text` (string), `size` (h1, h2, p), `color`.


2. **BUTTON**
* Props: `label` (string), `variant` (primary, secondary), `action` (Action Object).


3. **IMAGE**
* Props: `url` (string), `aspect_ratio`.


4. **INPUT**
* Props: `name` (key for submit), `placeholder`, `input_type`.



### Действия (Actions)

Что происходит при нажатии на кнопку.

```json
{
  "type": "NETWORK_REQUEST",
  "payload": {
    "method": "POST",
    "url": "/api/gym/finish",
    "body": { "id": 123 }
  },
  "on_success": { "type": "NAVIGATE", "url": "/gym/success" }
}

```

---

## 4. Технологический стек

**Backend:**

* **Language:** Java 17+
* **Framework:** Spring Boot 3
* **Build Tool:** Gradle/Maven
* **DB:** PostgreSQL (одна на всех или per-service)
* **Communication:** REST (для SDUI JSON)

**Frontend:**

* **Framework:** React + TypeScript (TypeScript критически важен для типизации схем SDUI).
* **UI Kit:** Material UI или Ant Design (чтобы не верстать базовые кнопки самому, а просто мапить JSON на готовые компоненты).

---

## 5. План разработки (Roadmap)

Отмечай галочками `[x]` то, что готово.

### Этап 1: Proof of Concept (Скелет)

* [ ] **Backend Core:** Создать Spring Boot проект. Описать Java-классы (DTO) для `Component`, `Button`, `Text`.
* [ ] **Backend Mock:** Сделать контроллер, возвращающий хардкод JSON с одним заголовком и кнопкой.
* [ ] **Frontend Shell:** Создать пустой React проект.
* [ ] **Frontend Engine:** Написать функцию `renderComponent(json)`, которая делает `switch(json.type)` и возвращает HTML.
* [ ] **Integration:** Фронт запрашивает JSON с Бэка и рисует его.

### Этап 2: Интерактивность (Движок)

* [ ] **Action Handler:** Научить фронт обрабатывать `Maps` (смена URL) и `NETWORK_REQUEST` (отправка данных).
* [ ] **Input Components:** Реализовать компонент формы/инпута.
* [ ] **State:** Сделать так, чтобы ответ от `NETWORK_REQUEST` мог обновлять экран (перерисовка).

### Этап 3: Первый сервис "Gym Tracker"

* [ ] **DB Schema:** Таблицы `Exercises`, `Workouts`.
* [ ] **Logic:** CRUD для создания тренировки.
* [ ] **UI Mapping:** Метод на бэке, который конвертирует объект `Workout` в список компонентов SDUI.

### Этап 4: Инфраструктура

* [ ] Добавить API Gateway (Spring Cloud Gateway или просто Nginx).
* [ ] Добавить Аутентификацию (JWT).

---

## 6. Заметки по реализации (Java SDK)

Примерная структура классов для "Конструктора UI" на бэкенде:

```java
// Base abstract class
public abstract class Component {
    String type;
}

// Concrete implementation
public class ButtonComponent extends Component {
    String label;
    Action action;

    public ButtonComponent(String label, Action action) {
        this.type = "BUTTON";
        this.label = label;
        this.action = action;
    }
}

// Layout builder
public class Screen {
    String title;
    List<Component> children = new ArrayList<>();

    public Screen add(Component component) {
        this.children.add(component);
        return this;
    }
}

```

---

### Что делать сейчас?
