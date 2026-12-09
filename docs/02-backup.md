
# 02 — Backup and Recovery

> Arch Linux · Hyprland · Caelestia Shell
>
> Data Protection & Disaster Recovery

[← Preparation](01-preparation.md) |
[Main README](../README.md) |
[Next: BIOS and UEFI →](03-bios-uefi.md)

---

## 1. Introduction

Резервное копирование является обязательным этапом
подготовки к чистой установке Arch Linux.

Цель данного раздела — обеспечить сохранность
пользовательских данных, проектов разработки,
конфигураций рабочего окружения и важных документов.

Текущая система:

- CachyOS.
- Hyprland.
- Caelestia Shell.
- Fish Shell.
- Lenovo V15 G2 ITL.
- Samsung NVMe SSD.

Целевая система:

- Arch Linux.
- Hyprland.
- Caelestia Shell.
- Восстановленное окружение разработчика.

> [!CAUTION]
> Чистая установка с полной переразметкой SSD
> уничтожит существующую операционную систему
> и находящиеся на накопителе данные.

---

## 2. Backup Strategy

Рекомендуется придерживаться принципа 3-2-1:

- Три копии важных данных.
- Два разных типа носителей.
- Одна копия вне основного устройства.

### Backup architecture

```text
Lenovo V15 G2 ITL
        |
        +-- External storage
        |       |
        |       +-- Personal files
        |       +-- Development projects
        |       +-- Desktop configurations
        |       +-- Package inventory
        |       +-- Recovery information
        |
        +-- Private cloud storage
        |
        +-- GitHub repositories
```

GitHub используется для хранения исходного кода
и документации, но не заменяет полноценную
резервную копию пользовательских данных.

---

## 3. Backup Priorities

| Data | Priority |
| :--- | :--- |
| Personal documents | Critical |
| Development projects | Critical |
| Local databases | Critical |
| Account recovery information | Critical |
| SSH and GPG keys | Critical |
| Desktop configurations | High |
| IDE settings | High |
| Browser data | High |
| Package inventory | High |
| Wallpapers and fonts | Medium |
| Application caches | Low |
| Build artifacts | Low |

Секретные данные должны храниться
в защищённом или зашифрованном хранилище.

---

## 4. Required Tools

| Tool | Purpose |
| :--- | :--- |
| rsync | File synchronization |
| tar | Configuration archives |
| zstd | Archive compression |
| sha256sum | Integrity verification |
| Git | Source code version control |
| GitHub CLI | Repository management |
| GnuPG | Encryption and verification |
| smartmontools | Storage diagnostics |

Установка недостающих инструментов:

```bash
sudo pacman -S --needed \
    rsync \
    tar \
    zstd \
    git \
    github-cli \
    gnupg \
    smartmontools
```

Перед выполнением необходимо проверить,
какие инструменты уже установлены.

---

## 5. Storage Preparation

Для резервного копирования используется
отдельный внешний накопитель.

### Identify external storage

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,FSTYPE,MOUNTPOINTS
```

### Check mounted filesystems

```bash
df -h
```

### Check home directory size

```bash
du -sh "$HOME"
```

### Check individual directories

```bash
du -sh ~/Documents ~/Downloads ~/Pictures
```

Отсутствующие директории можно пропустить.

> [!IMPORTANT]
> Резервная копия не должна находиться
> исключительно на внутреннем SSD,
> который планируется форматировать.

Для хранения Linux-конфигураций рекомендуется
файловая система с поддержкой Unix permissions
и символических ссылок либо использование архивов.

---

## 6. Backup Directory Structure

Рекомендуемая структура внешнего хранилища:

```text
arch-migration-backup/
├── personal/
│   ├── documents/
│   ├── pictures/
│   ├── downloads/
│   └── desktop/
├── development/
│   ├── python/
│   ├── javascript/
│   ├── presentations/
│   └── databases/
├── configs/
│   ├── hyprland/
│   ├── caelestia/
│   ├── quickshell/
│   ├── fish/
│   ├── foot/
│   ├── kitty/
│   └── applications/
├── assets/
│   ├── wallpapers/
│   ├── fonts/
│   └── icons/
├── inventory/
│   ├── packages/
│   ├── hardware/
│   └── services/
├── encrypted/
├── checksums/
└── recovery-notes.txt
```

Фактическая структура зависит от содержимого
домашней директории пользователя.

---

## 7. Backup Destination

Все последующие примеры используют переменную
BACKUP для обозначения внешнего хранилища.

### Fish Shell

```fish
set -gx BACKUP /path/to/external-drive/arch-migration-backup
```

### Bash

```bash
export BACKUP="/path/to/external-drive/arch-migration-backup"
```

Необходимо заменить пример пути
на фактическую точку монтирования накопителя.

### Verify destination

```bash
findmnt -T "$BACKUP"
```

Если директория ещё не существует,
проверьте её родительскую директорию.

Убедитесь, что путь относится именно
к внешнему накопителю, а не внутреннему SSD.

Только после проверки создаём структуру:

```bash
mkdir -p "$BACKUP"/personal
mkdir -p "$BACKUP"/development
mkdir -p "$BACKUP"/configs
mkdir -p "$BACKUP"/assets
mkdir -p "$BACKUP"/inventory
mkdir -p "$BACKUP"/encrypted
mkdir -p "$BACKUP"/checksums
```

---

## 8. Personal Files

Необходимо сохранить все важные пользовательские
документы и материалы.

### Documents

Предварительная проверка:

```bash
rsync -avn ~/Documents/ "$BACKUP/personal/documents/"
```

Копирование:

```bash
rsync -avh --progress \
    ~/Documents/ \
    "$BACKUP/personal/documents/"
```

### Pictures

```bash
rsync -avh --progress \
    ~/Pictures/ \
    "$BACKUP/personal/pictures/"
```

### Downloads

```bash
rsync -avh --progress \
    ~/Downloads/ \
    "$BACKUP/personal/downloads/"
```

### Desktop

```bash
rsync -avh --progress \
    ~/Desktop/ \
    "$BACKUP/personal/desktop/"
```

Если директория отсутствует, пропустите её.

Не используйте параметр --delete при создании
первичной резервной копии.

---

## 9. Development Projects

Особое внимание уделяется проектам разработки.

Примеры проектов:

| Project | Technology |
| :--- | :--- |
| quiz | Python / FastAPI / WebSocket |
| planner | Application development |
| project-2 | Reveal.js / Vite |
| project-3 | Reveal.js / Vite |
| gproject | Reveal.js / Vite |
| cryptography-presentation | JavaScript |
| transposition-cipher | JavaScript |
| internet-connection-safety | Reveal.js |
| it-industry-presentation | Reveal.js / Vite |
| arch-caelestia-guide | Markdown / Shell |

Наличие каждого проекта необходимо проверить.

### Locate Git repositories

```bash
find "$HOME" -maxdepth 4 -type d -name .git
```

### Check repository state

Выполняется внутри каждого проекта:

```bash
git status
git branch -vv
git remote -v
git log -1 --oneline
```

### Verify ignored files

```bash
git status --ignored --short
```

Игнорируемые файлы могут содержать:

- Локальные базы данных.
- Результаты тестирования.
- Конфигурации окружения.
- Пользовательские настройки.
- Незагруженные ресурсы.

Их необходимо сохранить отдельно,
если они важны для восстановления проекта.

### Backup example

```bash
rsync -avh --progress \
    --exclude='node_modules/' \
    --exclude='.venv/' \
    --exclude='__pycache__/' \
    --exclude='dist/' \
    ~/quiz/ \
    "$BACKUP/development/quiz/"
```

Перед исключением директорий убедитесь,
что в них нет уникальных пользовательских данных.

### GitHub synchronization

Перед отправкой изменений необходимо проверить
содержимое файлов и отсутствие секретов.

```bash
git status
git diff --check
git diff --stat
```

Публикуются только проверенные изменения.

> [!WARNING]
> Не добавляйте в публичные репозитории
> файлы .env, API-ключи, приватные базы данных,
> токены и личные результаты тестирования.

---

## 10. Python Environment

Виртуальные окружения рекомендуется
создавать заново после установки Arch Linux.

### Save dependencies

Внутри активированного окружения:

```bash
python -m pip freeze > requirements-backup.txt
```

### Fish activation

```fish
source .venv/bin/activate.fish
```

### Save Python version

```bash
python --version
```

### Restore environment

После установки новой системы:

```bash
python -m venv .venv
```

```fish
source .venv/bin/activate.fish
```

```bash
python -m pip install -r requirements-backup.txt
```

Версии зависимостей необходимо проверить
на совместимость с новой версией Python.

---

## 11. Node.js Environment

Для JavaScript-проектов необходимо сохранить:

- package.json.
- package-lock.json.
- vite.config.js.
- HTML, CSS и JavaScript.
- Assets.
- GitHub Actions workflows.
- Пользовательские конфигурации.

### Save versions

```bash
node --version
npm --version
```

### Restore dependencies

Внутри проекта:

```bash
npm ci
```

### Verify build

```bash
npm run build
```

Директорию node_modules обычно
не требуется переносить между системами.

---

## 12. Hyprland Configuration

Стандартная директория:

```text
~/.config/hypr/
```

### Backup

```bash
rsync -avh \
    ~/.config/hypr/ \
    "$BACKUP/configs/hyprland/"
```

### Important configuration elements

- Monitor settings.
- Keybindings.
- Window rules.
- Animations.
- Decoration.
- Autostart.
- Environment variables.
- Custom scripts.
- Input configuration.

### Save current version

```bash
hyprctl version > "$BACKUP/inventory/hyprland-version.txt"
```

> [!NOTE]
> Конфигурации разных версий Hyprland
> могут быть несовместимы.
>
> Старые настройки следует переносить
> выборочно после проверки синтаксиса.

---

## 13. Caelestia Configuration

Возможные расположения конфигураций:

```text
~/.config/caelestia/
~/.config/quickshell/
~/.local/state/caelestia/
~/.local/share/caelestia/
```

Точное расположение зависит
от версии и способа установки.

### Inspect directories

```bash
ls -la ~/.config
ls -la ~/.local/share
ls -la ~/.local/state
```

### Backup Caelestia

Если директория существует:

```bash
rsync -avh \
    ~/.config/caelestia/ \
    "$BACKUP/configs/caelestia/"
```

### Backup Quickshell

```bash
rsync -avh \
    ~/.config/quickshell/ \
    "$BACKUP/configs/quickshell/"
```

### Configuration priorities

- Color schemes.
- Shell preferences.
- Launcher settings.
- Wallpaper configuration.
- Panel settings.
- Notifications.
- Dashboard settings.
- Custom QML components.

Не рекомендуется полностью заменять
новую конфигурацию старой без проверки.

---

## 14. Fish Shell

### Configuration directory

```text
~/.config/fish/
├── config.fish
├── conf.d/
├── functions/
└── completions/
```

### Backup

```bash
rsync -avh \
    ~/.config/fish/ \
    "$BACKUP/configs/fish/"
```

### Save version

```bash
fish --version
```

### Important settings

- Aliases.
- Functions.
- Prompt.
- Environment variables.
- PATH configuration.
- Completions.
- Custom scripts.

История команд и universal variables
могут содержать конфиденциальные данные.

Не публикуйте их без проверки.

---

## 15. Terminal Configuration

### Foot

```bash
rsync -avh \
    ~/.config/foot/ \
    "$BACKUP/configs/foot/"
```

### Kitty

```bash
rsync -avh \
    ~/.config/kitty/ \
    "$BACKUP/configs/kitty/"
```

Выполняйте копирование только
для существующих директорий.

### Configuration elements

- Fonts.
- Transparency.
- Color palettes.
- Keybindings.
- Cursor appearance.
- Scrollback settings.

---

## 16. IDE and Editor Settings

### Code - OSS

Возможные расположения:

```text
~/.config/Code - OSS/User/
~/.vscode-oss/extensions/
```

Необходимо сохранить:

- settings.json.
- keybindings.json.
- snippets.
- Список расширений.

### Export extensions

```bash
code --list-extensions > "$BACKUP/inventory/code-extensions.txt"
```

### PyCharm

Возможное расположение:

```text
~/.config/JetBrains/
```

Рекомендуется использовать встроенный
экспорт настроек IDE.

Дополнительно сохраняются:

- Code styles.
- Keymaps.
- Live templates.
- Inspection profiles.
- Project settings.

Не переносите кэши IDE без необходимости.

---

## 17. Browser Data

Для Firefox необходимо сохранить:

- Bookmarks.
- Important profiles.
- Extensions inventory.
- Browser preferences.

Для переноса закладок можно использовать
встроенную функцию экспорта Firefox.

Для резервного копирования профиля
необходимо полностью закрыть браузер.

Возможная директория:

```text
~/.mozilla/firefox/
```

Профили браузера могут содержать
cookies, активные сессии и сохранённые пароли.

Такие данные следует хранить
только в защищённом хранилище.

---

## 18. Fonts, Icons and Wallpapers

### User fonts

```text
~/.local/share/fonts/
```

### User icons

```text
~/.local/share/icons/
```

### User themes

```text
~/.local/share/themes/
```

### Wallpapers

Расположение зависит от конфигурации Caelestia.

Необходимо сохранить оригинальные изображения,
а не только ссылки на их расположение.

### Font inventory

```bash
fc-list : family | sort -u > "$BACKUP/inventory/fonts.txt"
```

После восстановления пользовательских шрифтов:

```bash
fc-cache -f
```

---

## 19. Package Inventory

### Explicit packages

```bash
pacman -Qqe > "$BACKUP/inventory/packages-explicit.txt"
```

### Native packages

```bash
pacman -Qqen > "$BACKUP/inventory/packages-native.txt"
```

### Foreign packages

```bash
pacman -Qqem > "$BACKUP/inventory/packages-foreign.txt"
```

### Complete package inventory

```bash
pacman -Q > "$BACKUP/inventory/packages-all.txt"
```

### Enabled system services

```bash
systemctl list-unit-files --state=enabled \
    > "$BACKUP/inventory/system-services.txt"
```

### Enabled user services

```bash
systemctl --user list-unit-files --state=enabled \
    > "$BACKUP/inventory/user-services.txt"
```

> [!IMPORTANT]
> Не устанавливайте автоматически все пакеты
> из CachyOS на чистый Arch Linux.
>
> Некоторые пакеты относятся исключительно
> к репозиториям CachyOS.

---

## 20. Hardware Inventory

```bash
lscpu > "$BACKUP/inventory/cpu.txt"
```

```bash
lspci -nnk > "$BACKUP/inventory/pci.txt"
```

```bash
lsusb > "$BACKUP/inventory/usb.txt"
```

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS \
    > "$BACKUP/inventory/storage.txt"
```

```bash
free -h > "$BACKUP/inventory/memory.txt"
```

```bash
swapon --show > "$BACKUP/inventory/swap.txt"
```

```bash
hyprctl monitors > "$BACKUP/inventory/monitors.txt"
```

Диагностические отчёты предназначены
для локального использования.

---

## 21. Credentials and Account Recovery

Перед переустановкой необходимо убедиться,
что доступ к важным аккаунтам можно восстановить.

### Account checklist

- [ ] GitHub.
- [ ] Email.
- [ ] Password manager.
- [ ] Cloud storage.
- [ ] Development platforms.
- [ ] Two-factor authentication.
- [ ] Recovery codes.

### Sensitive information

- SSH private keys.
- GPG private keys.
- API tokens.
- Password databases.
- Environment files.
- Authentication credentials.

Секретные данные необходимо сохранять
в зашифрованном хранилище.

Не используйте публичный GitHub
для хранения секретных данных.

Не сохраняйте пароли в recovery-notes.txt.

---

## 22. Encrypted Backup

Для конфиденциальных данных рекомендуется
использовать зашифрованный архив
или зашифрованный внешний накопитель.

Пример шифрования существующего файла:

```bash
gpg --symmetric \
    --cipher-algo AES256 \
    --output "$BACKUP/encrypted/private-backup.tar.zst.gpg" \
    private-backup.tar.zst
```

Пароль вводится через интерфейс GnuPG.

Не передавайте пароль непосредственно
в аргументах командной строки.

### Verify encrypted archive

```bash
gpg --decrypt \
    "$BACKUP/encrypted/private-backup.tar.zst.gpg" \
    | zstd -dc \
    | tar -tf -
```

Этот пример предполагает, что исходный файл
является корректным архивом tar.zst.

Перед установкой необходимо убедиться,
что пароль известен и архив расшифровывается.

---

## 23. Backup Integrity

Наличие резервной копии не гарантирует,
что все файлы были успешно сохранены.

### Check backup size

```bash
du -sh "$BACKUP"
```

### Check backup contents

```bash
ls -lah "$BACKUP"
```

### Compare source and destination

Пример проверки документов:

```bash
rsync -avnc \
    ~/Documents/ \
    "$BACKUP/personal/documents/"
```

Параметры:

| Option | Purpose |
| :--- | :--- |
| -a | Archive mode |
| -v | Verbose output |
| -n | Dry run |
| -c | Checksum comparison |

Неожиданные различия необходимо изучить
до начала установки.

### Generate archive checksum

```bash
sha256sum "$BACKUP/encrypted/private-backup.tar.zst.gpg" \
    > "$BACKUP/checksums/private-backup.sha256"
```

### Verify checksum

```bash
sha256sum -c "$BACKUP/checksums/private-backup.sha256"
```

При изменении пути к архиву необходимо
учесть путь, записанный в checksum-файле.

---

## 24. Recovery Testing

Перед форматированием внутреннего SSD
необходимо выполнить пробное восстановление.

### Test directory

```bash
mkdir -p ~/backup-restore-test
```

### Restore sample documents

```bash
rsync -avh \
    "$BACKUP/personal/documents/" \
    ~/backup-restore-test/documents/
```

### Verification

- Открыть несколько документов.
- Проверить изображения.
- Проверить исходный код проектов.
- Проверить локальные базы данных.
- Проверить конфигурационные файлы.
- Проверить зашифрованные архивы.

Не перезаписывайте рабочие конфигурации
во время пробного восстановления.

---

## 25. Full System Recovery Strategy

Файловая резервная копия не является
полным образом операционной системы.

Для возможности возврата к CachyOS
можно дополнительно подготовить:

- Проверенный установочный носитель CachyOS.
- Список пакетов.
- Копии пользовательских конфигураций.
- Резервные копии проектов.
- Полный образ накопителя при необходимости.

Полное создание и восстановление образа SSD
требует отдельной процедуры и проверки
исходного и целевого накопителей.

Автоматическое восстановление разделов
в рамках данного руководства не предусмотрено.

---

## 26. Restoration Order

После успешной установки Arch Linux
рекомендуется следующий порядок восстановления:

```text
01. Base system
02. Network connection
03. System updates
04. Hardware drivers
05. User directories
06. Account access
07. Development tools
08. Git repositories
09. Hyprland
10. Caelestia Shell
11. Selective configuration restoration
12. IDE settings
13. Personal files
14. Functional testing
```

Не рекомендуется переносить целиком
системные директории /etc, /usr и /var
из CachyOS в новую систему Arch Linux.

---

## 27. Backup Checklist

### Personal data

- [ ] Documents saved.
- [ ] Pictures saved.
- [ ] Important downloads saved.
- [ ] Personal files verified.

### Development

- [ ] Python projects saved.
- [ ] JavaScript projects saved.
- [ ] Presentation projects saved.
- [ ] Local databases saved.
- [ ] Git repositories checked.
- [ ] Uncommitted changes saved.
- [ ] Dependencies recorded.

### Desktop

- [ ] Hyprland configuration saved.
- [ ] Caelestia configuration saved.
- [ ] Quickshell configuration saved.
- [ ] Fish configuration saved.
- [ ] Terminal configuration saved.
- [ ] Wallpapers saved.
- [ ] Fonts saved.

### Applications

- [ ] Code - OSS settings saved.
- [ ] PyCharm settings saved.
- [ ] Browser bookmarks saved.
- [ ] Package inventory saved.

### Security

- [ ] Account access verified.
- [ ] Recovery codes available.
- [ ] Sensitive files encrypted.
- [ ] Private keys protected.

### Verification

- [ ] External backup storage verified.
- [ ] Backup files readable.
- [ ] Archive integrity verified.
- [ ] Test restoration completed.
- [ ] External backup safely disconnected.

---

## 28. Installation Readiness Gate

Переход к установке разрешается только после
успешного выполнения следующих условий:

1. Все критически важные данные сохранены.
2. Резервная копия находится вне внутреннего SSD.
3. Проверена читаемость файлов.
4. Проверена целостность архивов.
5. Проверен доступ к важным аккаунтам.
6. Выполнено пробное восстановление.
7. Подтверждён целевой накопитель.
8. Пользователь согласен с выбранной схемой установки.

> [!CAUTION]
> Если хотя бы один критический пункт
> не выполнен, форматирование SSD
> необходимо отложить.

---

## 29. Official References

- [ArchWiki — System Backup](https://wiki.archlinux.org/title/System_backup)
- [ArchWiki — Rsync](https://wiki.archlinux.org/title/Rsync)
- [ArchWiki — GnuPG](https://wiki.archlinux.org/title/GnuPG)
- [ArchWiki — Pacman](https://wiki.archlinux.org/title/Pacman)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [Python Documentation](https://docs.python.org/)
- [npm Documentation](https://docs.npmjs.com/)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Backup and Recovery · Chapter 02

Data Safety First.

[← Preparation](01-preparation.md) |
[Main README](../README.md) |
[Next: BIOS and UEFI →](03-bios-uefi.md)

</div>
