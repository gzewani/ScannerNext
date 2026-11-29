# ScannerNext

**Portable disk-space navigator for Windows.**

[Русский](#русский) · [English](#english) · [Latest release](https://github.com/gzewani/ScannerNext/releases/latest)

---

## Русский

**ScannerNext** — портативное приложение для Windows, которое показывает занятое и свободное место на дисках в виде интерактивной радиальной диаграммы. Это самостоятельный форк классического Scanner: привычная навигация сохранена, а к ней добавлены снимки и наглядное сравнение изменений.

Этот репозиторий содержит только готовые сборки. Исходный код здесь не публикуется.

### Почему стоит использовать

- Быстро понять, какие папки и файлы занимают место.
- Увидеть свободное место на диске и общую ёмкость накопителя.
- Сравнить текущее состояние с сохранённым снимком и заметить новые, выросшие, уменьшившиеся или удалённые данные.
- Работать без установки: распакованный ZIP можно переносить вместе с приложением.
- Не требовать .NET в автономной версии.
- Хранить сканирование и снимки локально на своём компьютере.

### Возможности

- Интерактивная диаграмма-солнце для дисков, папок и файлов.
- Переход по секторам, кнопки Back, Up и Refresh.
- Отображение полного пути, размера и количества файлов.
- Отдельный сектор свободного места в корне диска.
- Датированные снимки и цветовые отметки изменений.
- Потоковая обработка и компактное хранение дерева сканирования.
- Два переносимых дистрибутива: автономный и небольшой вариант на .NET Core 3.1.
- Добавление ScannerNext в контекстное меню папок, фона папок и дисков.

### Скачать и запустить

1. Откройте [страницу последнего Release](https://github.com/gzewani/ScannerNext/releases/latest).
2. Выберите один из архивов:

| Архив | Для кого | Требования |
| --- | --- | --- |
| `ScannerNext-autonomous.zip` | Рекомендуется для большинства пользователей | Windows 10/11 x64, .NET не нужен |
| `ScannerNext-netcore.zip` | Небольшой дистрибутив | Windows 10/11 x64 и .NET Core 3.1 WindowsDesktop Runtime |

3. Распакуйте архив. Внутри появится папка `ScannerNext`:
   - `ScannerNext.exe`;
   - `ScannerNext-Add-Context-Menu.cmd`;
   - `ScannerNext-Remove-Context-Menu.cmd`.
4. Запустите `ScannerNext.exe`.

Оригинальный `Scanner.exe` для работы ScannerNext не нужен.

### Контекстное меню

1. Дважды щёлкните `ScannerNext-Add-Context-Menu.cmd`.
2. Выберите в контекстном меню папки, фона папки или диска пункт **Show Usage with ScannerNext**.
3. Для удаления запустите `ScannerNext-Remove-Context-Menu.cmd`.

Установка выполняется только для текущего пользователя и не требует прав администратора. В Windows 11 пункт доступен через **Показать дополнительные параметры**, поскольку это классическое контекстное меню.

### Снимки и сравнение

Кнопка Save сохраняет датированный снимок рядом с `ScannerNext.exe`. Файлы имеют имена вида `scan_YYYYMMDD_HHMMSS_mmm.json`. Compare позволяет выбрать сохранённый снимок и показать, что изменилось с момента его создания.

Снимки необязательны. Если они не нужны, их можно удалить вместе с папкой приложения.

### Автор

Evgenii Ustik · gzewani
[ScannerNext и готовые сборки](https://github.com/gzewani/ScannerNext)

---

## English

**ScannerNext** is a portable Windows application that visualizes used and free disk space as an interactive radial sunburst diagram. It is a standalone fork of the classic Scanner: the familiar navigation is preserved, with dated snapshots and clear change comparison added.

This repository contains ready-to-use distributions only. Source code is not published here.

### Why use it

- Quickly find which folders and files consume disk space.
- See free space and total drive capacity at a glance.
- Compare the current state with a saved snapshot and spot new, grown, shrunk, or removed content.
- Run without installation: an extracted ZIP can be moved together with the app.
- Use the autonomous build without installing .NET.
- Keep scanning data and snapshots local to your computer.

### Features

- Interactive sunburst diagram for drives, folders, and files.
- Sector navigation with Back, Up, and Refresh controls.
- Full path, size, and file-count display.
- Dedicated free-space sector at the drive root.
- Dated snapshots and color-coded changes.
- Streaming processing and compact scan-tree storage.
- Two portable distributions: autonomous and a small .NET Core 3.1 build.
- Optional Explorer context-menu integration for folders, folder backgrounds, and drives.

### Download and run

1. Open the [latest Release page](https://github.com/gzewani/ScannerNext/releases/latest).
2. Choose one of the archives:

| Archive | Audience | Requirements |
| --- | --- | --- |
| `ScannerNext-autonomous.zip` | Recommended for most users | Windows 10/11 x64, no .NET installation required |
| `ScannerNext-netcore.zip` | Small distribution | Windows 10/11 x64 and .NET Core 3.1 WindowsDesktop Runtime |

3. Extract the archive. It contains a `ScannerNext` folder with:
   - `ScannerNext.exe`;
   - `ScannerNext-Add-Context-Menu.cmd`;
   - `ScannerNext-Remove-Context-Menu.cmd`.
4. Run `ScannerNext.exe`.

The original `Scanner.exe` is not required.

### Context menu

1. Double-click `ScannerNext-Add-Context-Menu.cmd`.
2. Choose **Show Usage with ScannerNext** from the context menu of a folder, folder background, or drive.
3. Run `ScannerNext-Remove-Context-Menu.cmd` to remove it.

The integration is installed for the current user only and does not require administrator rights. On Windows 11, the entry appears under **Show more options** because it uses the classic context menu.

### Snapshots and comparison

Save creates a dated snapshot next to `ScannerNext.exe`. Files are named like `scan_YYYYMMDD_HHMMSS_mmm.json`. Compare lets you select a saved snapshot and highlights what changed since it was created.

Snapshots are optional. If you do not need them, you can delete them together with the application folder.

### Author

Evgenii Ustik · gzewani
[ScannerNext and ready-to-use builds](https://github.com/gzewani/ScannerNext)
