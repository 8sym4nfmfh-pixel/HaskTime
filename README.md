# Task Tracker CLI (`task-cli`)

Простой трекер задач для командной строки. Задачи хранятся в обычном JSON-файле,
внешних зависимостей нет — только стандартная библиотека Python.

Реализация учебного проекта **Task Tracker** с roadmap.sh:
https://roadmap.sh/projects/task-tracker

## Возможности

- Добавление, обновление и удаление задач
- Смена статуса: `todo`, `in-progress`, `done` (переходы свободные, есть откат в `todo`)
- Вывод всех задач или только задач с определённым статусом
- Автоматические `createdAt` / `updatedAt` в ISO 8601 (UTC)
- Атомарная запись файла — прерывание процесса не портит данные
- Хранение в UTF-8: кириллица и эмодзи в описаниях работают
- Понятные сообщения об ошибках и осмысленные коды возврата

## Требования

- Python 3.9 или новее
- Никаких сторонних пакетов для работы (`pytest` нужен только для тестов)

## Установка

### Linux / macOS

```bash
git clone <url-репозитория> task-tracker
cd task-tracker

chmod +x task_cli.py
mkdir -p ~/.local/bin
ln -s "$PWD/task_cli.py" ~/.local/bin/task-cli
```

Убедись, что `~/.local/bin` есть в `PATH`. Если нет — добавь в `~/.bashrc` / `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Проверка:

```bash
task-cli --help
```

### Windows

Создай рядом со скриптом файл `task-cli.bat`:

```bat
@echo off
python "%~dp0task_cli.py" %*
```

и добавь каталог со скриптом в `PATH`.

### Без установки

Все команды можно запускать напрямую:

```bash
python3 task_cli.py add "Buy groceries"
```

## Использование

```
task-cli [--file PATH] <команда> [аргументы]
```

### Команды

| Команда | Описание |
| --- | --- |
| `add "<описание>"` | Добавить задачу со статусом `todo` |
| `update <id> "<описание>"` | Изменить описание задачи |
| `delete <id>` | Удалить задачу |
| `mark-in-progress <id>` | Перевести задачу в `in-progress` |
| `mark-done <id>` | Перевести задачу в `done` |
| `mark-todo <id>` | Вернуть задачу в `todo` |
| `list` | Показать все задачи |
| `list <status>` | Показать задачи со статусом `todo`, `in-progress` или `done` |

Глобальная опция `--file` ставится **до** команды:

```bash
task-cli --file /tmp/work.json list
```

### Пример сессии

```console
$ task-cli add "Buy groceries"
Task added successfully (ID: 1)

$ task-cli add "Купить молоко"
Task added successfully (ID: 2)

$ task-cli mark-in-progress 1
Task 1 marked as in-progress.

$ task-cli update 1 "Buy groceries and cook dinner"
Task 1 updated successfully.

$ task-cli list
ID  STATUS       DESCRIPTION                    CREATED (UTC)     UPDATED (UTC)
--  -----------  -----------------------------  ----------------  ----------------
1   in-progress  Buy groceries and cook dinner  2026-12-19 12:40  2026-12-19 12:41
2   todo         Купить молоко                  2026-12-19 12:40  2026-12-19 12:40

$ task-cli list todo
ID  STATUS  DESCRIPTION    CREATED (UTC)     UPDATED (UTC)
--  ------  -------------  ----------------  ----------------
2   todo    Купить молоко  2026-12-19 12:40  2026-12-19 12:40

$ task-cli list done
No tasks found with status 'done'.

$ task-cli mark-done 1
Task 1 marked as done.

$ task-cli delete 2
Task 2 deleted successfully.
```

Задачи в выводе отсортированы по `id`. Даты показываются в UTC с точностью до минуты.

## Хранение данных

По умолчанию данные лежат в файле `tasks.json` в **текущем рабочем каталоге**.
Путь можно переопределить:

1. опцией `--file PATH`;
2. переменной окружения `TASK_CLI_FILE`.

```bash
export TASK_CLI_FILE="$HOME/.task-cli/tasks.json"
```

Приоритет: `--file` → `TASK_CLI_FILE` → `./tasks.json`.
Файл и родительские каталоги создаются автоматически при первой записи;
команда `list` на отсутствующем файле просто печатает `No tasks found.` и ничего не создаёт.

### Свойства задачи

| Свойство | Тип | Описание |
| --- | --- | --- |
| `id` | int | Уникальный идентификатор: `max(id) + 1`, начинается с 1 |
| `description` | string | Непустое описание (пробелы по краям обрезаются) |
| `status` | string | `todo`, `in-progress` или `done` |
| `createdAt` | string | Дата и время создания, ISO 8601 UTC |
| `updatedAt` | string | Дата и время последнего изменения, ISO 8601 UTC |

При создании `updatedAt` равен `createdAt`. `updatedAt` обновляется при `update`
и при любой команде `mark-*`; `createdAt` не меняется никогда.

### Пример `tasks.json`

```json
[
  {
    "id": 1,
    "description": "Buy groceries and cook dinner",
    "status": "in-progress",
    "createdAt": "2026-12-19T12:40:05Z",
    "updatedAt": "2026-12-19T12:41:12Z"
  },
  {
    "id": 2,
    "description": "Купить молоко",
    "status": "todo",
    "createdAt": "2026-12-19T12:40:31Z",
    "updatedAt": "2026-12-19T12:40:31Z"
  }
]
```

## Статусы

```
todo  ⇄  in-progress  ⇄  done
```

Переходы не ограничены: задачу можно перевести из любого статуса в любой,
в том числе вернуть из `done` в `todo` командой `mark-todo`.

## Коды возврата

| Код | Значение |
| --- | --- |
| `0` | Успех |
| `1` | Прикладная ошибка: нет такого ID, пустое описание, повреждённый или недоступный файл |
| `2` | Ошибка аргументов: неизвестная команда, невалидный статус или ID |
| `130` | Прервано пользователем (Ctrl+C) |

## Обработка ошибок

Все ошибки печатаются в `stderr`, данные при этом не изменяются.

```console
$ task-cli delete 42
Error: Task with ID 42 not found.

$ task-cli add "   "
Error: Description must not be empty.

$ task-cli list archived
usage: task-cli list [-h] [STATUS]
task-cli list: error: argument STATUS: invalid choice: 'archived' (choose from 'todo', 'in-progress', 'done')

$ task-cli list
Error: Storage file tasks.json is corrupted: Expecting property name enclosed in double quotes: line 1 column 2 (char 1). Fix or delete it.
```

## Тесты

```bash
python3 -m pip install pytest
python3 -m pytest -q
```

Тесты покрывают CRUD-операции, смену статусов, генерацию ID, фильтрацию и вывод,
формат дат, валидацию аргументов, повреждённое хранилище, кириллицу и отсутствие
мусорных временных файлов после записи.

## Структура проекта

```
.
├── task_cli.py        # вся логика: хранилище, команды, CLI
├── test_task_cli.py   # тесты на pytest
├── README.md
└── tasks.json         # создаётся автоматически при первом add
```

## Ограничения

- Нет блокировки файла: одновременный запуск двух процессов может привести к потере изменений.
- Файл перезаписывается целиком на каждое изменение — формат рассчитан на десятки/сотни задач, не на десятки тысяч.
- Освободившиеся ID переиспользуются: после удаления всех задач нумерация начинается с 1.
- Нет поиска, пагинации и сортировки по датам — только фильтр по статусу.

## Ссылки

- Задание проекта: https://roadmap.sh/projects/task-tracker
- Каталог проектов roadmap.sh: https://roadmap.sh/projects

## Лицензия

MIT.
