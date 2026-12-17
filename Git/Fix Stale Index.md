Fix Stale Index
===============

Иногда Git выдаёт ошибки такого вида:
```
warning: could not open directory 'path/to/an/unexistent/directory/': No such file or directory
warning: could not open directory 'path/to/an/unexistent/directory/': No such file or directory
```

Это возникает из-за того, что git index (это некоторый индекс, который отслеживает состояние рабочей директории) гниёт.

Исправить можно так:

```shell
rm .git/index
git reset
git status
```

Первая команда удаляет индекс, а вторая — пересобирает его заново, поэтому может потребовать некоторое время.

Если это не главное working tree — то индекс ищется по-другому. Путь к индексу можно увидеть так:

```shell
git rev-parse --git-path index
```

А исправить всё это вот так:

```shell
rm "$(git rev-parse --git-path index)"
git reset
git status
```
