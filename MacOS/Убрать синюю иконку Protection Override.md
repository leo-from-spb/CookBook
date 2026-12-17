Убрать синюю иконку Protection Override
=======================================

В macOS 27 в строке меню может появиться ярко-синяя иконка со счётчиком (например, «2»), шириной как две обычные. В её меню перечислены приложения вроде Karabiner-Core-Service и Logi Options+.

Проверено на macOS 27.3.

Что это такое
-------------

Это privacy-индикатор **System & App Protection Override** — так в macOS 27 называется прежнее разрешение Accessibility. Он того же рода, что оранжевая точка микрофона, только оформлен как Live Activity.

- Его показывает системный агент `AXVisualSupportAgent` («Accessibility Services»).
- Он появляется, когда какое-то приложение ставит перехват клавиатуры или мыши (event tap). В меню про такие приложения написано «Can control your Mac» или «Accessing keyboard and mouse».
- Число на иконке — количество таких приложений.
- Karabiner и Logi Options+ попадают туда штатно: первый переназначает клавиши, второй — кнопки мыши.

Что не помогает
---------------

- System Settings → Menu Bar → Live Activities: там список обычных Live Activities (Now Playing, Printing и т.п.), системный индикатор в него не входит.
- `sudo defaults write ...`: под `sudo` настройка пишется пользователю root, а не себе, и ни на что не влияет.
- `killall AXVisualSupportAgent`: система не даёт (`Operation not permitted`).

Как убрать
----------

У агента есть скрытая настройка — список приложений, которые в индикаторе не показываются: ключ `APIUsageLiveActivityHiddenClients` в домене `com.apple.universalaccess`.

1. Выдать терминалу Full Disk Access: System Settings → Privacy & Security → Full Disk Access, включить iTerm. Затем полностью закрыть iTerm (⌘Q) и запустить заново. Без этого будет ошибка `Could not write domain com.apple.universalaccess`.

2. Посмотреть, что в списке сейчас:

   ```shell
   defaults read com.apple.universalaccess APIUsageLiveActivityHiddenClients
   ```

3. Добавить приложения — без `sudo` и обязательно одной строкой:

   ```shell
   defaults write com.apple.universalaccess APIUsageLiveActivityHiddenClients -array-add "org.pqrs.Karabiner-Core-Service" "com.logi.cp-dev-mgr"
   ```

4. Перелогиниться (или перезагрузиться), чтобы агент перечитал настройку.

Идентификаторы других приложений
--------------------------------

В список пишется code signing identifier того процесса, который показан в меню иконки. Он не всегда совпадает с названием приложения: у Logi Options+ это `com.logi.cp-dev-mgr`.

Узнать его можно так:

```shell
codesign -dv "/Library/Application Support/Logitech.localized/LogiOptionsPlus/logioptionsplus_agent.app" 2>&1 | grep '^Identifier'
```

Путь к самому процессу можно найти через `ps -axo pid,comm | grep -i <имя>`.

Откат
-----

Убрать из списка всё добавленное — записать массив заново, оставив только то, что было раньше (у меня там был Wacom):

```shell
defaults write com.apple.universalaccess APIUsageLiveActivityHiddenClients -array "com.wacom.IOManager"
```

Важно
-----

Это индикатор безопасности: спрятанные приложения по-прежнему могут перехватывать клавиатуру и мышь, но система об этом больше не напоминает. Прятать стоит только те, которым доверяешь.

Настройка недокументированная, найдена в ресурсах `AXVisualSupportAgent`; в следующих версиях macOS может перестать работать.
