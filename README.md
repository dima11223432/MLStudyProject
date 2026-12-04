# MLStudyProject

## Требования

- Python 3.10+
- [go-task](https://taskfile.dev/installation/)

## Быстрый старт

```bash
task setup
task download
```

Активировать окружение вручную:

```bash
source .venv/bin/activate
```

## Задачи

| Команда      | Что делает                                                     |
| ------------ | -------------------------------------------------------------- |
| `task`       | список доступных задач                                         |
| `task setup` | создаёт `.venv`, ставит зависимости из `requirements.txt` и Tk |
| `task venv`  | создаёт только виртуальное окружение                           |
| `task clean` | удаляет `.venv`, `data/` и `__pycache__`                       |

## Зависимости

- **NumPy**
- **scikit-learn**
- **Tkinter**

## Структура

```
.
├── Taskfile.yml
├── requirements.txt
├── data/
└── .venv/
```
