# 🖼️ Meme Gallery

> **Учебный проект по дисциплине «Программная инженерия»**
> РТУ МИРЭА · Кафедра КБ-2 · 2024/25

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/tests-pytest-green.svg)](https://pytest.org/)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-black.svg)](https://github.com/features/actions)
[![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)

---

## 📖 О проекте

**Meme Gallery** — это консольное приложение на Python для хранения и управления коллекцией мемов.

Проект демонстрирует полный цикл разработки ПО:

- 📝 сбор требований;
- 🏗️ проектирование архитектуры;
- 💻 реализацию бизнес-логики;
- 🧪 unit-тестирование;
- ⚙️ непрерывную интеграцию (CI).

---

## ✨ Возможности

| № | Функция | Команда | Статус |
|---|---|---|---|
| 1 | Добавить мем | `add_meme(title, url)` | ✅ Готово |
| 2 | Показать все мемы | `list_memes()` | ✅ Готово |
| 3 | Удалить мем | `delete_meme(title)` | ✅ Готово |
| 4 | Найти мем | `find_meme(keyword)` | ✅ Готово |
| 5 | Очистить галерею | `clear()` | ✅ Готово |

---

## 🧱 Технологический стек

| Слой | Технология | Версия | Назначение |
|---|---|---|---|
| Язык | Python | 3.10+ | Бизнес-логика |
| Тесты | pytest | 8.x | Unit-тестирование |
| CI | GitHub Actions | — | Автосборка и тесты |
| Runner | Self-hosted | — | Локальная сборка |
| Документация | GitHub Wiki | — | Этот сайт |

---

## 🏗️ Архитектура (C4 — Level 1: Context)

```mermaid
flowchart TB
    User([👤 Пользователь])
    App[🖼️ Meme Gallery<br/>Python CLI]
    Storage[(📦 In-memory<br/>list of dicts)]
    CI[⚙️ GitHub Actions<br/>self-hosted runner]

    User -->|add / list / delete / find| App
    App -->|read / write| Storage
    CI -->|pytest| App
```

---

## 🔄 Жизненный цикл мема (Sequence Diagram)

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant A as memes.py
    participant S as memes[]

    U->>A: add_meme("Дрейк", "url")
    A->>S: append({"title": ..., "url": ...})
    S-->>A: OK
    A-->>U: {"title": "Дрейк", "url": "url"}

    U->>A: list_memes()
    A->>S: read all
    S-->>A: [meme1, meme2, ...]
    A-->>U: список мемов
```

---

## 🌿 Git-стратегия (Git Flow)

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "feat: add_meme"
    commit id: "feat: list_memes"
    branch feature/delete
    checkout feature/delete
    commit id: "feat: delete_meme"
    checkout develop
    merge feature/delete
    checkout main
    merge develop tag: "v1.0"
```

---

## 📊 Метрики качества

Покрытие тестами рассчитывается по формуле:

$$
Coverage = \frac{L_{covered}}{L_{total}} \times 100\%
$$

где $L_{covered}$ — строки, покрытые тестами, $L_{total}$ — общее число строк.

**Текущие метрики:**

| Метрика | Значение | Цель |
|---|---|---|
| Покрытие тестами | 100% | ≥ 80% |
| Кол-во тестов | 5 | ≥ 5 |
| Время CI | ~30 сек | < 2 мин |
| Сложность (Cyclomatic) | 2 | < 10 |

---

## 👥 Команда проекта

<table>
  <tr>
    <td align="center"><b>Тимлид</b><br/>GitHub, Wiki, CI<br/><code>@твой_ник</code></td>
    <td align="center"><b>Разработчик</b><br/>Python, тесты<br/><code>@ник2</code></td>
    <td align="center"><b>Тестировщик</b><br/>QA, документация<br/><code>@ник3</code></td>
  </tr>
</table>

---

## 🗓️ Дорожная карта

```mermaid
timeline
    title Хронология проекта
    section Октябрь
        Неделя 1 : Требования
        Неделя 2 : Архитектура
        Неделя 3 : Бизнес-логика
    section Ноябрь
        Неделя 1 : Тесты
        Неделя 2 : CI/CD
        Неделя 3 : Защита
```

---

## 📌 Статус проекта

- [x] Репозиторий создан
- [x] Wiki заполнена
- [x] Issues созданы
- [x] Бизнес-логика реализована
- [x] Тесты написаны
- [ ] CI настроен (в процессе)
- [ ] Защита проекта

---

## 🔗 Навигация по вики

- [📋 Требования](Requirements)
- [🏗️ Архитектура](Architecture)
- [🗺️ План разработки](Roadmap)

---

<sub>© 2024 Meme Gallery Team · Made with ❤️ and Python</sub>