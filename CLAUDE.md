# Локальная сборка Zed с патчами

`main` хранит базу Zed, инструкции и серию пронумерованных патчей `patches/0001-*.patch`, `patches/0002-*.patch` и далее. Изменения приложения хранятся в патчах. `origin` — личный форк, `upstream` — `https://github.com/zed-industries/zed.git`.

## Подготовка исходников

Из корня форка создайте отдельный worktree на нужном базовом коммите. Для текущей версии используйте `HEAD`.

```bash
base=HEAD
build_dir=../zed-local-build
(
  set -e
  git worktree add --detach "$build_dir" "$base"
  export LC_ALL=C
  shopt -s nullglob
  patches=("$PWD"/patches/[0-9][0-9][0-9][0-9]-*.patch)
  if (( ${#patches[@]} )); then
    git -C "$build_dir" am --3way -- "${patches[@]}"
  fi
)
```

Если `git am` остановится на конфликте, исправьте его в сборочном worktree, добавьте исправленные файлы в индекс и выполните `git am --continue`. К сборке переходите после применения всей серии. Пустая папка `patches/` означает сборку базовой версии.

Для нового патча закоммитьте изменение в сборочном worktree и экспортируйте его в форк. Для следующего патча укажите номер, следующий за последним в серии. После `--` перечислите файлы задачи, которые должны войти в патч.

```bash
mkdir -p patches
git -C "$build_dir" format-patch -1 --no-signature --stdout -- path/to/changed-file.rs \
  > patches/0001-short-description.patch
```

При обновлении базы добавьте удалённый репозиторий командой `git remote add upstream https://github.com/zed-industries/zed.git`, если его ещё нет. Выполните `git fetch upstream main`. Примените серию в новом worktree на `upstream/main`, разрешите конфликты и экспортируйте всю обновлённую серию через `git format-patch --no-signature -o <временный-каталог> upstream/main`. Замените патчи в форке после проверки их применения и сборки на новой базе.

## Сборка для Linux

Для проверки патча собирайте и тестируйте только затронутые крейты и цели. Используйте фильтры Cargo, например `cargo check -p <crate>`, и переиспользуйте результаты предыдущих сборок. Полную сборку рабочей области или приложения запускайте по явному запросу или если она необходима для проверки изменения.

Зависимости перечислены в `script/linux`. Версию Rust задаёт `rust-toolchain.toml` выбранной базы. Выполните в сборочном worktree:

```bash
export ZED_RELEASE_CHANNEL=stable
export ZED_UPDATE_EXPLANATION='Обновляется локальной сборкой Zed.'
export RELEASE_VERSION="$(script/get-crate-version zed)"
zed_build_cpus="$(python3 -c 'import os; print(",".join(map(str, sorted(os.sched_getaffinity(0))[:4])))')"
systemd-run --user --scope \
  -p CPUQuota=300% -p MemoryHigh=12G -p MemoryMax=16G -p MemorySwapMax=1G \
  taskset --cpu-list "$zed_build_cpus" nice -n 10 ionice -c 3 \
  cargo build --jobs 3 --locked --release -p zed -p cli
```

Для локальных сборок, проверок и тестов Cargo используйте привязку через `taskset` максимум к четырём логическим ядрам. Релизная сборка запускает до трёх заданий Cargo. Квота в 300% ограничивает суммарную нагрузку компилятора, линковщика и остальных дочерних процессов мощностью трёх логических ядер. При использовании 12 ГиБ памяти система начинает ограничивать сборку. Жёсткие пределы составляют 16 ГиБ памяти и 1 ГиБ подкачки.

В `.cargo/config.toml` также задано одно задание по умолчанию для фоновых проверок rust-analyzer.

Канал `stable` сохраняет идентификатор приложения `dev.zed.Zed` и использует состояние сеансов стабильной версии. `ZED_UPDATE_EXPLANATION` отключает встроенное обновление, чтобы сохранялась локальная сборка.

## Установка в Arch Linux с KDE Plasma

Установите `target/release/zed` как `~/.local/lib/zed/zed-editor`, а `target/release/cli` как `~/.local/bin/zeditor`. При необходимости добавьте ссылку `~/.local/bin/zed` на `zeditor`. Для уже установленных файлов сначала подготовьте замену рядом, затем переименуйте её поверх старого файла.

Создайте пользовательскую копию `/usr/share/applications/dev.zed.Zed.desktop` в `~/.local/share/applications/`. Сохраните имя файла, чтобы меню, ассоциации файлов и закреплённый значок Plasma ссылались на локальную версию. В `Exec` и `TryExec` укажите абсолютный путь к локальному `zeditor`, включая действие `NewWorkspace`. Скопируйте стабильные иконки `crates/zed/resources/app-icon.png` и `app-icon@2x.png` в пользовательскую тему `hicolor` под отдельным именем, укажите его в `Icon` и обновите кеш меню через `kbuildsycoca6`.

Локальная сборка использует прежние каталоги Zed в `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME` и `XDG_CACHE_HOME`. При стандартной конфигурации настройки и сочетания клавиш остаются в `~/.config/zed`, расширения и состояние рабочих областей — в `~/.local/share/zed`. Запускайте Zed без отдельного `--user-data-dir`, чтобы открыть прежний профиль. Установку можно выполнить при открытом Zed. После сохранения работы полностью закройте старый процесс и запустите Zed через прежний ярлык. Пока старый процесс работает, CLI стабильного канала передаёт ему команды через сокет.

Пакет Arch остаётся доступен для отката. Вернуть его в меню и на панель можно, убрав созданный пользовательский `dev.zed.Zed.desktop`, обновив кеш Plasma и убрав локальные команды `zeditor` и `zed` из `~/.local/bin`.
