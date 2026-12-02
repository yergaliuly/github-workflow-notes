# Самостоятельная работа с pull request

Сценарий: у тебя уже есть локальная копия собственного репозитория, удалённый
репозиторий называется `origin`, а основная ветка — `main`.
Команды выполняются из папки репозитория. Для команд `gh` нужен вход в GitHub.

## 1. Проверь состояние

```powershell
git status --short
gh auth status
```

Если есть незавершённые изменения, сначала сохрани их отдельным коммитом
в подходящей ветке или отложи через `git stash`. Не начинай новую задачу
поверх чужих или несвязанных изменений.

## 2. Обнови основную ветку и создай рабочую

```powershell
git switch main
git pull --ff-only
git switch -c docs/update-quickstart
```

`--ff-only` обновляет ветку только при возможности быстрого перемещения вперёд.
Если Git отказался, разберись с расхождением истории перед продолжением.

Префиксы помогают понять назначение ветки:

| Префикс | Назначение |
| --- | --- |
| `feat/` | Новая функция |
| `fix/` | Исправление ошибки |
| `docs/` | Документация |
| `chore/` | Обслуживание проекта |

## 3. Внеси и проверь изменение

Например, уточни инструкцию запуска в `README.md`.

```powershell
git diff -- README.md
git diff --check
git add README.md
git diff --cached --check
git diff --cached
git commit -m "docs: clarify quickstart instructions"
```

Добавляй только относящиеся к задаче файлы. Для документации проверь примеры,
локальные ссылки и оформление. Для кода выполни предусмотренные проектом тесты.
`git diff --check` проверяет ошибки пробелов, но не правильность программы.

## 4. Отправь ветку и открой PR

```powershell
git push -u origin docs/update-quickstart
gh pr create --base main --head docs/update-quickstart --title "docs: clarify quickstart instructions" --body "Clarifies the README quickstart. Checked the diff, examples and local links."
```

В описании укажи, что изменилось, зачем и какие проверки действительно выполнены.
Текст выше — пример для уже проверенного изменения README, а не готовый отчёт
для любого проекта.

## 5. Проверь PR и объедини

```powershell
gh pr view --web
gh pr diff
gh pr checks
```

Если автоматические проверки настроены, дождись их успешного завершения.
В репозитории без CI команда `gh pr checks` может сообщить, что проверок нет;
это не подтверждение качества изменения. Если правила ветки требуют ревью,
сначала получи его.

Для собственного проверенного изменения, которое разрешено объединить:

```powershell
gh pr merge --squash
git switch main
git pull --ff-only
git status --short
```

При пустом выводе последней команды рабочая папка чистая. Сохрани ссылку на PR,
если нужно вернуться к обсуждению или понять причину изменения.

## Официальные источники

- [Что такое pull request](https://docs.github.com/en/pull-requests/reference/pull-requests)
- [Параметры gh pr create](https://cli.github.com/manual/gh_pr_create)
- [Параметры gh pr merge](https://cli.github.com/manual/gh_pr_merge)
- [git pull](https://git-scm.com/docs/git-pull)
- [git diff](https://git-scm.com/docs/git-diff)
