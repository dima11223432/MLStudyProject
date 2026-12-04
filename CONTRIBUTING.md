# Contributing

## Ветки

- Всегда создавай ветку от **Dev**

### Именование

```
feature/<номер задачи>/<kebab-case-description>
fix/<номер задачи>/<kebab-case-description>
```

Примеры:

```
feature/X-1/Implement-Migrations
fix/X-12/Fixed-Auth-Credentials
```

Номер задачи берётся из GitLab Issue / Task.

## Коммиты

Формат — [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <english description>
```

### Типы

| type       | когда использовать               |
| ---------- | -------------------------------- |
| `feat`     | новый функционал                 |
| `fix`      | исправление бага                 |
| `docs`     | документация                     |
| `refactor` | рефакторинг без изменения логики |
| `test`     | тесты                            |
| `chore`    | сборка, CI, конфиги              |
| `perf`     | оптимизация                      |
| `style`    | форматирование (не CSS)          |

### Примеры

```
feat: add user login endpoint
fix: handle empty telegram_id in auth interceptor
docs: update README with API examples
refactor: extract JWT parsing into separate function
```

## Процесс

1. Внести изменения
2. Закоммитить с `feat:` / `fix:` / и т.д.
3. Запушить и открыть Merge Request в `Dev`
