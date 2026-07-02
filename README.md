# Шпаргалка по Git

## Настройка

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "you@example.com"
git config --list              # показать текущие настройки
```

## Создание и клон репозитория

```bash
git init                       # инициализировать новый репозиторий
git clone URL                  # клонировать удаленный репозиторий
```

## Статус и история

```bash
git status                     # состояние файлов
git log                        # история коммитов
git log --oneline --graph      # компактная история с графом
```

## Индексация и коммит

```bash
git add file                   # добавить файл в индекс
git add .                      # добавить все изменения
git commit -m "сообщение"      # зафиксировать изменения
git commit --amend             # переписать последний коммит
```

## Ветки

```bash
git branch                     # список веток
git branch new-branch          # создать ветку
git checkout branch            # перейти в ветку
git checkout -b new-branch     # создать и перейти
git branch -d branch           # удалить ветку
```

## Слияние и rebase

```bash
git merge branch               # слить ветку в текущую
git rebase branch              # переписать историю поверх branch
```

## Удаленный репозиторий

```bash
git remote -v                  # список remotes
git remote add origin URL      # добавить remote
git push -u origin branch      # первая отправка ветки
git push                       # отправить изменения
git pull                       # забрать изменения (fetch + merge)
git fetch                      # обновить ссылки без merge
```

## Откат и отмена

```bash
git diff                       # что изменилось
git restore file               # откатить изменения в файле
git restore --staged file      # убрать файл из индекса
git reset --hard HEAD          # откатить все к последнему коммиту
git revert COMMIT              # создать обратный коммит
```

## Работа с файлами

```bash
git rm file                    # удалить файл и проиндексировать удаление
git mv old new                 # переименовать/переместить файл
```

## Хеш коммита

Хеш коммита — это уникальный идентификатор коммита. По нему Git отличает один коммит от другого.

Хеш выглядит как длинная строка из цифр и букв:

```bash
e83c5163316f89bfbde7d9ab23ca2e25604af290
```

Обычно в командах достаточно использовать короткую версию хеша:

```bash
e83c516
```

Хеш можно увидеть в истории коммитов:

```bash
git log
git log --oneline
```

## История коммитов: git log

Команда `git log` показывает историю коммитов в репозитории.

```bash
git log
```

В полном выводе можно увидеть:

- хеш коммита;
- автора;
- дату;
- сообщение коммита.

Краткий формат истории:

```bash
git log --oneline
```

Этот вариант удобен, когда нужно быстро посмотреть список коммитов.

Также можно вывести историю в виде графа:

```bash
git log --oneline --graph
```