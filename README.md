# MLStudyProject

Учебный проект по машинному обучению.

## Требования

- Python 3.10+
- [go-task](https://taskfile.dev/installation/) (`brew install go-task`)

## Быстрый старт

```bash
task setup     # создаёт .venv, ставит numpy/scikit-learn и проверяет tkinter
task download  # скачивает датасет в data/
```

Активировать окружение вручную:

```bash
source .venv/bin/activate
```

Проверка установки:

```bash
python -c "import numpy, sklearn, tkinter; print(numpy.__version__, sklearn.__version__, tkinter.TkVersion)"
```

## Задачи

| Команда | Что делает |
| --- | --- |
| `task` | список доступных задач |
| `task setup` | создаёт `.venv`, ставит зависимости из `requirements.txt` и Tk |
| `task venv` | создаёт только виртуальное окружение |
| `task tk` | доустанавливает Tk, если `import tkinter` не работает |
| `task download` | скачивает датасет Iris в `data/` |
| `task clean` | удаляет `.venv`, `data/` и `__pycache__` |

## Зависимости

- **NumPy** — работа с массивами.
- **scikit-learn** — алгоритмы машинного обучения.
- **Tkinter** — графический интерфейс (входит в Python, через pip не ставится; `task setup` установит системный пакет при необходимости).

## Структура

```
.
├── Taskfile.yml
├── requirements.txt
├── data/            # скачанные датасеты (не коммитится)
└── .venv/           # виртуальное окружение (не коммитится)
```
