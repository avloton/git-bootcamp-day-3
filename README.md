# taskmanager

Учебный CLI-менеджер задач на Python. Позволяет добавлять задачи, просматривать список и помечать их как выполненные.

Минимальный API в `tasks.py`: `add_task(title)`, `list_tasks()`.

## Содержание

- [Оглавление](#taskmanager)
- [Установка](#установка)
- [Запуск](#запуск)
- [TODO](#todo)
- [Лицензия](#лицензия)

## Установка

Зависимости: Python 3.11+. Виртуальное окружение по желанию.

<details>
<summary>Пример</summary>

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

</details>

## Запуск

```bash
python3 -c "import tasks; tasks.add_task('купить хлеб'); tasks.list_tasks()"
```

## TODO

- [ ] Добавить поддержку БД

## Лицензия

[The MIT License](https://mit-license.org/)