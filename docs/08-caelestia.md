
# 08 — Caelestia Shell

> Arch Linux · Hyprland · Caelestia
>
> Complete Desktop Experience
>
> Target device: Lenovo V15 G2 ITL

[← Hyprland](07-hyprland.md) |
[Main README](../README.md) |
[Next: Audio and Network →](09-audio-network.md)

---

## 1. Introduction

Caelestia представляет собой комплекс компонентов
для создания современного рабочего окружения
на основе Hyprland и Quickshell.

В отличие от традиционных desktop environments,
Caelestia использует модульный подход.

Основные цели данной главы:

- Установка официальных компонентов Caelestia.
- Интеграция с современным Hyprland.
- Настройка пользовательского интерфейса.
- Управление динамической цветовой системой.
- Настройка приложений.
- Настройка рабочих пространств.
- Управление уведомлениями.
- Настройка обоев.
- Поддержка внешних дисплеев.
- Сохранение производительности.
- Безопасное обновление.
- Возможность восстановления.

> [!IMPORTANT]
> Руководство предназначено для новой установки
> Arch Linux.
>
> Не запускайте установщик поверх существующей
> конфигурации CachyOS без резервной копии.

---

## 2. Documentation Status

| Parameter | Value |
| :--- | :--- |
| Documentation date | 2026-12-29 |
| Distribution | Arch Linux |
| Compositor | Hyprland |
| Target Hyprland branch | 0.57.x |
| Hyprland configuration | Lua |
| Desktop shell | Caelestia |
| Shell runtime | Quickshell |
| UI technologies | Qt 6 / QML |
| Installation source | AUR / upstream dotfiles |
| Package versions | Verify during installation |
| Hardware testing | Pending |
| Integration testing | Pending |

Документация сверена с upstream README.

Точные версии AUR-пакетов необходимо
определить перед фактической установкой.

---

## 3. Hardware Profile

| Component | Specification |
| :--- | :--- |
| Laptop | Lenovo V15 G2 ITL |
| Processor | Intel Core i3-1115G4 |
| CPU cores | 2 |
| CPU threads | 4 |
| GPU | Intel UHD Graphics G4 |
| RAM | 8 GB |
| Physical memory | Approximately 7.5 GiB |
| Storage | Samsung NVMe SSD |
| Display | 1920x1080 |
| Refresh rate | Approximately 60 Hz |
| Graphics driver | i915 on existing system |

Для данной аппаратной платформы
приоритетами являются:

- Умеренное потребление памяти.
- Стабильное аппаратное ускорение.
- Плавный интерфейс.
- Отсутствие дублирующих служб.
- Эффективная работа от аккумулятора.
- Комфортная среда разработки.

---

## 4. Caelestia Ecosystem

Экосистема состоит из нескольких проектов.

| Project | Responsibility |
| :--- | :--- |
| Caelestia dotfiles | Application and Hyprland configuration |
| Caelestia Shell | Desktop interface |
| Caelestia CLI | Commands, theming and management |
| Caelestia libraries | Shared functionality |
| Quickshell | Desktop widget runtime |
| Hyprland | Wayland compositor |

Основные репозитории:

- https://github.com/caelestia-dots/caelestia
- https://github.com/caelestia-dots/shell
- https://github.com/caelestia-dots/cli

Не следует рассматривать все компоненты
как одну независимую программу.

Они имеют отдельные версии,
зависимости и конфигурации.

---

## 5. Desktop Architecture

```text
Applications
    |
    +-- Firefox
    +-- Code - OSS
    +-- PyCharm
    +-- Foot / Kitty
    +-- Thunar
    |
Caelestia Desktop
    |
    +-- Launcher
    +-- Bar
    +-- Dashboard
    +-- Notifications
    +-- Wallpaper
    +-- Session controls
    |
Quickshell / Qt 6 / QML
    |
Hyprland
    |
Mesa / DRM / KMS
    |
Intel UHD Graphics G4
```

Системные функции обеспечивают:

```text
NetworkManager
PipeWire
WirePlumber
Polkit
systemd
UPower
Power Profiles Daemon
XDG Desktop Portal
```

Доступность отдельных возможностей
зависит от установленных компонентов.

---

## 6. Installation Methods

Предусматриваются два основных варианта.

### Method A — Full Caelestia dotfiles

Устанавливает выбранные компоненты
полной конфигурации Caelestia.

Преимущества:

- Согласованная архитектура.
- Готовая интеграция с Hyprland.
- Предусмотренные upstream горячие клавиши.
- Интеграция приложений и цветовой системы.
- Штатный механизм обновления.

Недостатки:

- Может изменять пользовательские конфигурации.
- Требует резервной копии.
- Необходимо внимательно выбирать компоненты.

### Method B — Shell only

Устанавливает Caelestia Shell
без полной замены dotfiles.

Преимущества:

- Контроль собственной конфигурации.
- Возможность постепенной интеграции.
- Удобно для экспериментальной среды.

Недостатки:

- Необходима ручная интеграция.
- Не все горячие клавиши доступны автоматически.
- Требуется самостоятельная настройка служб.

### Project decision

Основной вариант данного руководства:

Method A — Full Caelestia dotfiles.

Method B сохраняется в качестве
альтернативного сценария.

Не нужно последовательно выполнять
оба способа установки.

---

## 7. Compatibility Policy

Перед установкой проверяем:

- Версию Hyprland.
- Версию Qt.
- Требования Caelestia Shell.
- Требования Caelestia CLI.
- Требуемую версию Quickshell.
- Состояние AUR-пакетов.
- Совместимость Lua-конфигурации.

Не следует предполагать, что одинаковые
номера версий разных компонентов
обеспечивают совместимость.

Предпочтительно использовать стабильные
версии Caelestia Shell и CLI.

Зависимости Quickshell необходимо
выбирать согласно PKGBUILD.

---

## 8. Pre-installation Verification

Проверяем базовую систему:

```bash
cat /etc/os-release
uname -r
```

Проверяем Hyprland:

```bash
Hyprland --version
```

Внутри графической сессии:

```bash
hyprctl version
hyprctl configerrors
hyprctl monitors
```

Проверяем память и накопитель:

```bash
free -h
swapon --show
df -h
```

Проверяем сеть:

```bash
nmcli device status
curl -I https://github.com
```

Проверяем пакетный менеджер:

```bash
pacman --version
paru --version
```

Если Paru отсутствует,
необходимо завершить главу 05.

---

## 9. Backup Strategy

Перед установкой полной конфигурации
необходимо сохранить рабочий Hyprland.

Следующие команды предназначены для Bash.

```bash
backup="$HOME/system-backup/pre-caelestia-$(date +%Y%m%d-%H%M%S)"

mkdir -p "$backup"
chmod 700 "$backup"

for item in hypr caelestia quickshell fish foot kitty \
    gtk-3.0 gtk-4.0 qt5ct qt6ct fuzzel waybar mako; do
    if [ -e "$HOME/.config/$item" ]; then
        cp -a "$HOME/.config/$item" "$backup/"
    fi
done

pacman -Qqe > "$backup/packages-explicit.txt"

printf '%s\n' "$backup"
```

При использовании Fish предварительно
запустите Bash.

```fish
bash
```

После резервного копирования:

```bash
ls -lah "$backup"
```

Если пользовательские настройки
представлены символическими ссылками,
необходимо отдельно проверить их цели.

Данная копия не заменяет
внешнюю резервную копию данных.

---

## 10. Standalone Hyprland Recovery

Перед установкой Caelestia необходимо
иметь рабочую резервную сессию.

Минимальные компоненты:

- Hyprland.
- Foot.
- Fuzzel.
- Nano.
- NetworkManager.
- Рабочая конфигурация.
- Доступ к TTY.

Проверяем:

```bash
command -v Hyprland
command -v foot
command -v fuzzel
command -v nano
```

Резервная конфигурация не должна
зависеть от Caelestia Shell.

Не удаляйте её после установки
основного окружения.

---

## 11. System Update

Перед установкой компонентов:

```bash
sudo pacman -Syu
```

При обновлении ядра необходимо
завершить обновление и перезагрузиться.

Не выполняйте частичные обновления.

Особенно важно соблюдать совместимость
Qt и собранных для него библиотек.

---

## 12. Essential Infrastructure

Базовые компоненты:

```bash
sudo pacman -S --needed \
    hyprland \
    xorg-xwayland \
    qt6-wayland \
    git \
    base-devel \
    fish \
    foot \
    kitty \
    firefox \
    thunar \
    fuzzel \
    jq
```

Системные компоненты:

```bash
sudo pacman -S --needed \
    networkmanager \
    pipewire \
    pipewire-audio \
    pipewire-pulse \
    wireplumber \
    brightnessctl \
    lm_sensors \
    polkit \
    hyprpolkitagent
```

Если компоненты уже установлены,
Pacman пропустит актуальные пакеты.

Изучите предлагаемые изменения
при наличии конфликтующих пакетов.

---

## 13. Desktop Portal Infrastructure

```bash
sudo pacman -S --needed \
    xdg-desktop-portal \
    xdg-desktop-portal-hyprland \
    xdg-desktop-portal-gtk
```

Проверяем в графической сессии:

```bash
systemctl --user status \
    xdg-desktop-portal \
    xdg-desktop-portal-hyprland
```

Порталы необходимы для интеграции
приложений с рабочим окружением.

Подробная диагностика описана
в предыдущей главе.

---

## 14. AUR Package Review

Проверяем доступные пакеты:

```bash
paru -Si caelestia-cli
paru -Si caelestia-shell
```

Обращаем внимание на:

- Version.
- Dependencies.
- Make dependencies.
- Conflicts.
- Provides.
- Upstream URL.
- Maintainer information.

Перед сборкой необходимо
изучить PKGBUILD.

Не используйте sudo для запуска
Paru или makepkg целиком.

Не отключайте проверки исходников
и подписей для обхода ошибок.

---

## 15. Method A — CLI Installation

Устанавливаем стабильный пакет:

```bash
paru -S caelestia-cli
```

Проверяем:

```bash
caelestia --version
caelestia --help
```

Проверяем доступные параметры установки:

```bash
caelestia install --help
```

Если подкоманда install отсутствует,
установленная версия CLI может быть
несовместима с данным руководством.

В таком случае необходимо сверить
актуальную документацию.

---

## 16. Full Caelestia Installation

После резервного копирования
и проверки совместимости запускаем:

```bash
caelestia install
```

Это рекомендуемый upstream способ
установки полного набора dotfiles.

Следует внимательно изучить:

- Выбираемые компоненты.
- Необходимые зависимости.
- Предлагаемые изменения.
- Конфигурационные файлы.
- Дополнительные приложения.

Не подтверждайте изменения,
назначение которых неизвестно.

Старый сценарий install.fish
больше не является основным
способом установки.

---

## 17. Component Selection

Для целевого ноутбука рекомендуется
устанавливать только необходимые компоненты.

| Component category | Recommendation |
| :--- | :--- |
| Hyprland integration | Required |
| Caelestia Shell | Required |
| Terminal integration | Recommended |
| GTK theming | Recommended |
| Qt theming | Recommended |
| Fish configuration | Optional |
| Browser theming | Optional |
| Editor integration | Optional |
| Music application integration | Optional |
| Third-party application themes | Optional |

Названия компонентов приведены
как логические категории.

Фактические имена и состав
необходимо сверить с manifest.toml
текущей версии Caelestia.

Не требуется устанавливать
все предлагаемые компоненты.

---

## 18. Upstream Manifest

Caelestia использует манифест
для описания компонентов установки.

Источник:

https://github.com/caelestia-dots/caelestia/blob/main/manifest.toml

Для изучения манифеста можно
создать отдельную локальную копию.

```bash
mkdir -p ~/builds
cd ~/builds

git clone https://github.com/caelestia-dots/caelestia.git \
    caelestia-upstream
```

```bash
cd ~/builds/caelestia-upstream
less manifest.toml
```

Эта копия предназначена для изучения.

Не следует вручную копировать весь
репозиторий в домашнюю директорию.

Не запускайте неизвестные post-install
команды без изучения их назначения.

---

## 19. Method B — Shell-only Installation

Альтернативный сценарий предназначен
для пользователей, сохраняющих
собственную конфигурацию Hyprland.

```bash
paru -S caelestia-shell caelestia-cli
```

Пакетный менеджер должен установить
соответствующие зависимости.

Не требуется отдельно устанавливать
все зависимости вручную,
если они уже описаны в PKGBUILD.

Проверяем установку:

```bash
pacman -Q caelestia-shell caelestia-cli
```

```bash
caelestia --version
```

Для Shell-only необходимо самостоятельно
настроить интеграцию Hyprland.

Не выполняйте Method B поверх
уже завершённого Method A без причины.

---

## 20. Stable and Development Packages

| Package | Purpose |
| :--- | :--- |
| caelestia-shell | Stable release package |
| caelestia-cli | Stable CLI package |
| caelestia-shell-git | Development shell |
| caelestia-cli-git | Development CLI |

Для повседневной работы
предпочтительны стабильные пакеты.

Development-пакеты могут содержать:

- Новые функции.
- Незавершённые изменения.
- Изменённые API.
- Регрессии.
- Несовместимые конфигурации.

Не устанавливайте одновременно
конфликтующие стабильные и git-версии
одного компонента.

---

## 21. Quickshell Runtime

Quickshell предоставляет среду
для создания desktop-компонентов
с использованием Qt и QML.

Его функции могут включать:

- Отображение desktop surfaces.
- Взаимодействие с Wayland.
- Работа с системными данными.
- Управление виджетами.
- Интеграция с Hyprland.
- IPC.

Проверяем установленные пакеты:

```bash
pacman -Q | grep -E '^quickshell'
```

Проверяем команду:

```bash
command -v qs
qs --help
```

Upstream инструкция ручной сборки
Caelestia может требовать quickshell-git.

Для установки через AUR необходимо
следовать требованиям выбранного пакета.

Не заменяйте Quickshell произвольной
версией ради устранения ошибки.

---

## 22. Qt and QML Infrastructure

Основные технологические компоненты:

```text
Qt 6
Qt Declarative
QML
Qt Wayland
Qt Multimedia
Qt Image Formats
```

Проверяем установленные библиотеки:

```bash
pacman -Q | grep -E '^qt6-'
```

Qt и Quickshell могут иметь
требования к бинарной совместимости.

При ошибках после обновления
необходимо проверить полный набор
установленных пакетов.

Не создавайте символические ссылки
между несовместимыми версиями библиотек.

---

## 23. Shell Dependencies

Конкретный список зависит
от версии Caelestia Shell.

Основные категории зависимостей:

| Category | Components |
| :--- | :--- |
| Runtime | Quickshell, Qt |
| Networking | NetworkManager |
| Audio | PipeWire |
| Brightness | brightnessctl, ddcutil |
| Monitoring | lm_sensors |
| Calculator | libqalculate |
| Visualisation | libcava, aubio |
| Power profiles | power-profiles-daemon |
| Fonts | Material Symbols and UI fonts |
| Screenshots | swappy and related tools |
| CLI | caelestia-cli |

Используйте актуальный PKGBUILD
как источник пакетных зависимостей.

---

## 24. First Session Launch

При полной установке dotfiles
Caelestia должна запускаться
вместе с настроенной сессией Hyprland.

Сохраняем открытые документы.

Завершаем текущую графическую сессию
обычным способом.

После повторного входа
запускаем Hyprland согласно главе 07:

```bash
start-hyprland
```

Команда выполняется из TTY
под обычным пользователем.

Не запускайте второй Hyprland
поверх работающей графической сессии.

---

## 25. Shell Manual Launch

Если используется Shell-only
или выполняется диагностика:

```bash
caelestia shell -d
```

Для запуска с выводом сообщений
в текущий терминал:

```bash
caelestia shell
```

Альтернативный способ,
если установленная версия поддерживает
соответствующие параметры Quickshell:

```bash
qs -c caelestia -n -d
```

Перед запуском убедитесь,
что другой экземпляр Shell не работает.

Не запускайте Shell через sudo.

---

## 26. Process Verification

Проверяем процессы:

```bash
pgrep -a -f 'quickshell|caelestia'
```

Проверяем графическую сессию:

```bash
hyprctl version
hyprctl configerrors
```

Проверяем доступность IPC:

```bash
caelestia shell -s
```

Успешное отображение интерфейса
не является полной проверкой.

Необходимо протестировать
системные функции отдельно.

---

## 27. Autostart Architecture

Полные dotfiles предусматривают
запуск Shell из конфигурации Hyprland.

Не следует добавлять второй
автоматический запуск.

При самостоятельной интеграции
может использоваться следующий
Lua-подход:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("caelestia shell -d")
end)
```

Данный пример предназначен
только для собственной конфигурации.

При использовании upstream dotfiles
следует сохранить их штатную
архитектуру запуска.

---

## 28. Configuration Ownership

Необходимо определить,
какие файлы принадлежат upstream,
а какие — пользователю.

```text
~/.config/
├── hypr/
│   └── Upstream managed files
│
└── caelestia/
    ├── hypr-vars.lua
    ├── hypr-user.lua
    ├── shell.json
    ├── cli.json
    └── monitors/
```

| File | Responsibility |
| :--- | :--- |
| hypr-vars.lua | Upstream variable overrides |
| hypr-user.lua | Custom Hyprland configuration |
| shell.json | Desktop interface |
| cli.json | CLI and theming |
| monitors/*/shell.json | Per-monitor overrides |

Не редактируйте напрямую upstream
файлы в ~/.config/hypr при использовании
управляемых Caelestia dotfiles.

Это может создавать конфликты обновления.

---

## 29. Lua Migration

Современная конфигурация Caelestia
использует Lua для Hyprland.

Старые пользовательские файлы:

```text
hypr-user.conf
hypr-vars.conf
```

Современные файлы:

```text
hypr-user.lua
hypr-vars.lua
```

Миграция требует изменения синтаксиса.

Необходимо проверить:

- Variable definitions.
- Keybindings.
- Dispatcher API.
- Monitor rules.
- Window rules.
- Environment variables.
- Autostart.

Простое переименование расширения
не выполняет миграцию.

---

## 30. User Configuration Directory

Создаём директорию при необходимости:

```bash
mkdir -p ~/.config/caelestia
```

Проверяем содержимое:

```bash
ls -lah ~/.config/caelestia
```

Существующие конфигурации
необходимо сохранять перед изменением.

Не следует заменять весь каталог
ради настройки одного параметра.

---

## 31. Hyprland Variable Overrides

Файл:

```text
~/.config/caelestia/hypr-vars.lua
```

Предлагаемый небольшой набор overrides:

```lua
return {
    browser = "firefox",
    editor = "code",

    blurEnabled = false,
    windowBorderSize = 2,

    kbTerminal = "SUPER + Return",
}
```

Параметры необходимо сверять
с variables.lua установленной версии.

Официальный справочник:

https://github.com/caelestia-dots/caelestia/blob/main/hypr/variables.lua

Параметр editor предполагает,
что Code - OSS уже установлен.

До его установки можно использовать
текущий доступный редактор.

---

## 32. Custom Hyprland Configuration

Файл:

```text
~/.config/caelestia/hypr-user.lua
```

Пример конфигурации встроенного дисплея:

```lua
hl.monitor({
    output = "eDP-1",
    mode = "preferred",
    position = "0x0",
    scale = 1,
})
```

Пример дополнительных настроек:

```lua
hl.config({
    input = {
        kb_layout = "us,ru",
        kb_options = "grp:alt_shift_toggle",

        touchpad = {
            natural_scroll = true,
            tap_to_click = true,
        },
    },
})
```

Для параметров, которые уже управляются
через hypr-vars.lua, предпочтительнее
использовать механизм переменных.

Дублирование настроек может
затруднять последующее обслуживание.

---

## 33. Lua Validation

Проверяем синтаксис:

```bash
luac -p ~/.config/caelestia/hypr-vars.lua
```

```bash
luac -p ~/.config/caelestia/hypr-user.lua
```

Команды выполняются только
для существующих файлов.

Внутри графической сессии:

```bash
hyprctl reload
hyprctl configerrors
```

Lua-синтаксис и совместимость
с Hyprland API — разные проверки.

Обе должны завершиться успешно.

---

## 34. Shell Configuration

Основной пользовательский файл:

```text
~/.config/caelestia/shell.json
```

Используется формат JSON.

Рекомендуется записывать только
изменяемые параметры.

Не следует копировать весь пример
конфигурации из upstream README.

Неуказанные параметры будут
использовать значения по умолчанию.

Это упрощает обновление Caelestia.

---

## 35. Balanced Shell Profile

Для целевого ноутбука предлагается
небольшой набор настроек.

Пример shell.json:

```json
{
    "appearance": {
        "deformScale": 1,
        "rounding": {
            "scale": 1
        },
        "font": {
            "scale": 1
        }
    },

    "general": {
        "apps": {
            "terminal": ["kitty"],
            "explorer": ["thunar"]
        }
    },

    "background": {
        "visualiser": {
            "enabled": false
        }
    },

    "bar": {
        "persistent": true,
        "clock": {
            "showDate": true
        }
    },

    "dashboard": {
        "resourceUpdateInterval": 2000,
        "mediaUpdateInterval": 1000
    },

    "launcher": {
        "favouriteApps": [
            "firefox",
            "kitty",
            "thunar"
        ]
    },

    "lock": {
        "enableFprint": false,
        "enableFaceAuth": false,
        "hideNotifs": true
    }
}
```

Это предлагаемый профиль проекта,
а не официальная конфигурация Caelestia.

Идентификаторы приложений необходимо
проверить по desktop-файлам.

Пароль пользователя сохраняется
как основной способ разблокирования.

Биометрические возможности
не проверены на данном ноутбуке.

---

## 36. JSON Configuration Validation

Для проверки синтаксиса:

```bash
jq empty ~/.config/caelestia/shell.json
```

Проверяем CLI-конфигурацию:

```bash
jq empty ~/.config/caelestia/cli.json
```

Если jq ничего не выводит
и завершается успешно,
JSON является синтаксически корректным.

Это не гарантирует поддержку
всех указанных параметров.

Необходимо дополнительно проверить
поведение Shell.

---

## 37. CLI Configuration

Файл:

```text
~/.config/caelestia/cli.json
```

CLI может управлять:

- Цветовой схемой.
- Интеграцией приложений.
- Обоями.
- Скриншотами.
- Записью экрана.
- Буфером обмена.
- Специальными рабочими пространствами.

Пример небольшого override:

```json
{
    "theme": {
        "enableTerm": true,
        "enableHypr": true,
        "enableGtk": true,
        "enableQt": true,
        "iconTheme": "Papirus-Dark"
    }
}
```

Перед использованием необходимо
проверить наличие соответствующих тем.

Не активируйте интеграции
для приложений, которые отсутствуют,
без изучения их поведения.

---

## 38. Command Line Interface

Основные команды:

```bash
caelestia --help
caelestia --version
```

Справка отдельных компонентов:

```bash
caelestia shell --help
caelestia scheme --help
caelestia wallpaper --help
caelestia screenshot --help
caelestia record --help
caelestia clipboard --help
```

Для установки и управления dotfiles:

```bash
caelestia install --help
caelestia update --help
caelestia edit --help
```

Не следует использовать параметры
из старых версий CLI без проверки.

---

## 39. Shell IPC

IPC позволяет взаимодействовать
с работающим Caelestia Shell.

Просматриваем доступные команды:

```bash
caelestia shell -s
```

Пример запроса данных медиаплеера:

```bash
caelestia shell mpris getActive trackTitle
```

Команда предполагает наличие
активного медиаплеера.

IPC можно использовать для:

- Пользовательских горячих клавиш.
- Desktop scripts.
- Интеграции приложений.
- Автоматизации.
- Диагностики.

Необходимо учитывать изменения IPC
между версиями Shell.

---

## 40. Wallpaper Architecture

Рекомендуемая директория:

```text
~/Pictures/Wallpapers/
```

Создаём:

```bash
mkdir -p ~/Pictures/Wallpapers
```

Предлагаемая организация:

```text
Wallpapers/
├── Abstract/
├── Nature/
├── Minimal/
├── Dark/
└── Light/
```

Следует использовать изображения,
которые разрешено сохранять
и распространять.

Для личных обоев не требуется
публикация в GitHub.

---

## 41. Wallpaper Management

В лаунчере Caelestia можно
использовать команду:

```text
>wallpaper
```

Через CLI:

```bash
caelestia wallpaper --help
```

Пример выбора изображения:

```bash
caelestia wallpaper -f "$HOME/Pictures/Wallpapers/aurora.jpg"
```

Указанный файл должен существовать.

Для первоначальной настройки
рекомендуются статические изображения.

Видеообои могут создавать
дополнительную нагрузку.

---

## 42. Dynamic Color Architecture

Цветовая система может
адаптироваться к выбранным обоям.

```text
Wallpaper
    |
Color extraction
    |
Color scheme
    |
Theme generation
    |
    +-- Caelestia Shell
    +-- Terminal
    +-- Hyprland
    +-- GTK applications
    +-- Qt applications
```

Глубина интеграции зависит
от включённых компонентов.

Не каждое приложение
поддерживает динамическое оформление.

---

## 43. Color Scheme Management

Проверяем справку:

```bash
caelestia scheme --help
caelestia scheme set --help
```

Включение динамической схемы:

```bash
caelestia scheme set -n dynamic
```

Выбор схемы Caelestia:

```bash
caelestia scheme set -n caelestia
```

Также можно использовать лаунчер:

```text
>scheme
```

Перед изменением необходимо проверить,
какие приложения будут затронуты
настройками CLI.

---

## 44. Project Visual Identity

Предлагаемая визуальная концепция:

| Role | Example color |
| :--- | :--- |
| Background | #11121A |
| Surface | #1C1E2B |
| Primary | #A78BFA |
| Secondary | #818CF8 |
| Accent | #38BDF8 |
| Text | #E2E8F0 |
| Muted text | #94A3B8 |

Основное направление:

- Dark desktop.
- Violet accents.
- Blue secondary colors.
- Moderate transparency.
- Clear typography.
- Consistent spacing.

Данная палитра является
дизайн-концепцией проекта.

Она не представляет готовый
файл цветовой схемы Caelestia.

---

## 45. Font Infrastructure

Сначала необходимо установить
базовые системные шрифты.

```bash
sudo pacman -S --needed \
    fontconfig \
    noto-fonts \
    noto-fonts-emoji \
    ttf-jetbrains-mono-nerd
```

Caelestia может требовать
дополнительные специализированные шрифты.

Необходимо проверять зависимости
выбранной версии Shell.

Проверка установленных шрифтов:

```bash
fc-list : family | sort -u
```

Проверка конкретных семейств:

```bash
fc-match "Rubik"
fc-match "GoogleSansFlex"
fc-match "CaskaydiaCove NF"
fc-match "Material Symbols Rounded"
```

Если fc-match возвращает другое семейство,
запрошенный шрифт может отсутствовать.

---

## 46. Icon Themes

Предлагаемая тема:

```text
Papirus-Dark
```

Установка:

```bash
sudo pacman -S --needed papirus-icon-theme
```

Проверяем:

```bash
ls /usr/share/icons/
```

Динамическая перекраска иконок
может требовать дополнительных компонентов.

Не предоставляйте приложениям
неограниченный passwordless sudo
для автоматизации оформления.

---

## 47. GTK Integration

GTK-приложения включают:

- Thunar.
- Многие системные инструменты.
- Приложения на GTK 3.
- Приложения на GTK 4.

При необходимости используем
инструмент настройки:

```bash
sudo pacman -S --needed nwg-look
```

Настройки должны согласовываться
с цветовой системой Caelestia.

Не следует одновременно
использовать несколько автоматических
theme managers для одной конфигурации.

Некоторые приложения GTK 4
могут ограничивать стороннее оформление.

---

## 48. Qt Integration

Qt-приложения должны использовать
совместимые плагины и темы.

Проверяем:

```bash
pacman -Q qt6-base qt6-wayland
```

При необходимости устанавливаем
Qt configuration tools.

Конкретный backend оформления
следует выбирать согласно
текущему манифесту Caelestia.

Не задавайте несколько конфликтующих
значений QT_QPA_PLATFORMTHEME.

---

## 49. Terminal Architecture

Предусматривается два терминала.

| Terminal | Role |
| :--- | :--- |
| Kitty | Main interactive terminal |
| Foot | Lightweight recovery terminal |

Оба терминала используют
собственные конфигурационные файлы.

```text
~/.config/kitty/kitty.conf
~/.config/foot/foot.ini
```

Динамическую цветовую схему
необходимо интегрировать отдельно
для каждого терминала.

Не копируйте автоматически
синтаксис одного терминала в другой.

---

## 50. Fish Integration

Проверяем:

```bash
fish --version
```

Конфигурация:

```text
~/.config/fish/config.fish
```

Перед установкой Fish-компонента
Caelestia необходимо сохранить
собственные aliases и functions.

После установки проверяем:

```bash
fish -n ~/.config/fish/config.fish
```

При проблемах используем
резервную оболочку Bash.

```bash
bash
```

Не следует повторно инициализировать
одни и те же shell integrations
в нескольких конфигурационных файлах.

---

## 51. Application Launcher

При полной установке Caelestia
лаунчер интегрирован с Hyprland.

Основные функции:

- Поиск приложений.
- Запуск программ.
- Действия рабочего окружения.
- Выбор цветовой схемы.
- Выбор обоев.
- Калькулятор.

Проверяем запуск:

- Firefox.
- Kitty.
- Foot.
- Thunar.
- Текстовый редактор.

Для резервного запуска приложений
сохраняем Fuzzel.

---

## 52. Desktop Application Identifiers

Для избранных приложений могут
использоваться desktop identifiers.

Проверяем системные файлы:

```bash
ls /usr/share/applications/
```

Пользовательские файлы:

```bash
ls ~/.local/share/applications/
```

Пример поиска:

```bash
find /usr/share/applications \
    -iname '*firefox*' \
    -o -iname '*kitty*' \
    -o -iname '*thunar*'
```

Не следует предполагать,
что имя бинарного файла
всегда совпадает с desktop identifier.

---

## 53. Dashboard

Dashboard может отображать:

- Системную информацию.
- Состояние аккумулятора.
- Загрузку CPU.
- Использование GPU.
- Оперативную память.
- Состояние накопителей.
- Медиаплеер.
- Дополнительные виджеты.

Фактическая доступность метрик
зависит от оборудования
и используемых backend.

Пример уменьшения частоты обновления:

```json
{
    "dashboard": {
        "resourceUpdateInterval": 2000,
        "mediaUpdateInterval": 1000
    }
}
```

Пример необходимо объединить
с существующим shell.json,
а не создавать второй корневой объект.

---

## 54. Network Integration

Caelestia отображает и управляет
сетевыми подключениями через
доступную системную инфраструктуру.

Основной менеджер сети:

```text
NetworkManager
```

Проверяем:

```bash
systemctl is-active NetworkManager
nmcli device status
```

Проверяем доступность сети
из пользовательского интерфейса.

Если меню Caelestia не работает,
можно использовать nmcli.

Не устанавливайте второй менеджер сети
только из-за проблемы интерфейса.

---

## 55. Audio Integration

Основная звуковая архитектура:

```text
Applications
    |
PipeWire
    |
WirePlumber
    |
ALSA
    |
Intel audio controller
```

Проверяем:

```bash
wpctl status
```

Проверяем пользовательские службы:

```bash
systemctl --user status pipewire wireplumber
```

Проверяем в Caelestia:

- Изменение громкости.
- Отключение звука.
- Выбор устройства вывода.
- Выбор микрофона.
- Отображение состояния медиаплеера.

Подробная настройка звука
рассматривается в следующей главе.

---

## 56. Brightness Integration

Проверяем устройства:

```bash
brightnessctl --list
```

Проверяем яркость:

```bash
brightnessctl get
brightnessctl max
```

Проверяем управление яркостью
через интерфейс Caelestia.

Для внешних мониторов
могут потребоваться другие механизмы,
например DDC/CI.

Поддержка DDC/CI не гарантируется.

Не изменяйте права устройств
для обхода ошибок доступа.

---

## 57. Notification Ownership

В финальной конфигурации
основным notification daemon
должен быть Caelestia Shell,
если соответствующая функция активна.

Проверяем возможные конфликты:

```bash
pgrep -a mako
pgrep -a dunst
```

Тест уведомления:

```bash
sudo pacman -S --needed libnotify
```

```bash
notify-send "Caelestia Test" "Notification integration works"
```

Если уведомление не отображается,
проверяем работающие процессы
и владельца D-Bus notification service.

```bash
busctl --user status org.freedesktop.Notifications
```

Не запускайте несколько
notification daemons одновременно.

---

## 58. Wallpaper Service Ownership

В самостоятельном Hyprland
могут использоваться:

```text
hyprpaper
swww
awww
```

Финальный вариант зависит
от установленной конфигурации.

Необходимо исключить конфликт
между управлением обоями Caelestia
и самостоятельным wallpaper daemon.

Удалять пакет необязательно.

Достаточно исключить
ненужный автоматический запуск.

---

## 59. Status Bar Ownership

Caelestia предоставляет собственную
панель рабочего окружения.

Waybar можно сохранить
для автономного Hyprland.

Проверяем:

```bash
pgrep -a waybar
```

Не должно быть непреднамеренного
одновременного запуска двух панелей.

Основная панель:

```text
Caelestia
```

Резервная панель:

```text
Waybar, optional
```

---

## 60. Screen Lock Architecture

Caelestia может предоставлять
собственную функцию блокировки.

Hyprlock сохраняется
как резервный компонент
самостоятельной сессии.

Необходимо определить,
какой компонент отвечает за lock screen.

Проверяем настройки и горячие клавиши.

Тестируем блокировку
через интерфейс Caelestia.

Подтверждаем:

- Корректное отображение.
- Возможность ввода пароля.
- Успешное разблокирование.
- Блокировку всех активных дисплеев.
- Отсутствие личных уведомлений
  на экране блокировки.

Не включайте автоматическую
блокировку до успешного тестирования.

---

## 61. Idle Management

Idle management отвечает
за реакцию системы на бездействие.

Необходимо исключить конфликты
между Caelestia и Hypridle.

Проектная политика:

| Event | Target behavior |
| :--- | :--- |
| Short inactivity | No immediate action |
| 5 minutes inactivity | Lock screen |
| 10 minutes inactivity | Display power saving |
| Extended inactivity | Decide after suspend testing |
| Active presentation | Respect idle inhibitors |
| Audio playback | Respect selected policy |

Это целевые настройки,
а не подтверждённые upstream defaults.

Автоматическую гибернацию
нельзя считать настроенной
при наличии только ZRAM.

Перед включением действий сна
необходимо завершить главу 10.

---

## 62. Conservative Idle Profile

После проверки блокировки
можно рассмотреть следующий override:

```json
{
    "general": {
        "idle": {
            "lockBeforeSleep": true,
            "timeouts": [
                {
                    "timeout": 300,
                    "idleAction": "lock",
                    "respectInhibitors": true
                },
                {
                    "timeout": 600,
                    "idleAction": "dpms off",
                    "returnAction": "dpms on",
                    "respectInhibitors": true
                }
            ]
        }
    }
}
```

Пример не включает автоматическую
приостановку или гибернацию.

Перед использованием необходимо
подтвердить семантику параметров
в установленной версии Shell.

Проверяем работу idle inhibitors
при просмотре видео и презентаций.

---

## 63. Default Keybindings

Основные сочетания upstream dotfiles:

| Shortcut | Action |
| :--- | :--- |
| Super | Launcher |
| Super + T | Terminal |
| Super + W | Browser |
| Super + C | Editor |
| Super + E | File manager |
| Super + Q | Close window |
| Super + F | Fullscreen |
| Super + 1–0 | Workspaces |
| Super + N | Sidebar |
| Super + L | Lock screen |
| Super + V | Clipboard history |
| Ctrl + Alt + Delete | Session menu |

Проверяем фактическую конфигурацию:

```bash
hyprctl binds
```

Горячие клавиши самостоятельного
Hyprland могут отличаться.

---

## 64. Shell Recovery Shortcuts

В upstream dotfiles предусмотрены
сочетания для управления Shell.

| Shortcut | Action |
| :--- | :--- |
| Ctrl + Super + Alt + R | Restart Shell |
| Ctrl + Super + Shift + R | Stop Shell |

Перед использованием необходимо
проверить соответствие текущей версии.

Остановка Shell может отключить
панель, уведомления и другие функции.

Она не предназначена
для остановки всего Hyprland.

После диагностики необходимо
восстановить рабочую оболочку.

---

## 65. Display Switch Conflict

В upstream Caelestia сочетание:

```text
Super + P
```

может использоваться для
закрепления окна.

В нашем проекте эта комбинация
зарезервирована для Display Switch.

Перед интеграцией необходимо:

1. Определить действующий bind.
2. Найти соответствующий upstream variable.
3. Переназначить закрепление окна.
4. Добавить Display Switch.
5. Проверить отсутствие конфликтов.

Не следует добавлять второй bind
на ту же комбинацию клавиш.

Display Switch рассматривается
как отдельный проект интеграции.

---

## 66. Display Switch Requirements

Предлагаемые режимы:

```text
Laptop only
Duplicate
Extend
External only
```

Ключевое требование:

Изменение дисплеев не должно
принудительно останавливать
Caelestia Shell.

Необходимо сохранять:

- Открытые приложения.
- Рабочие пространства,
  насколько это позволяет compositor.
- Пользовательскую сессию.
- Панель рабочего окружения.
- Настройки оформления.

Не отключайте внутренний дисплей,
пока внешний не проверен.

---

## 67. Per-monitor Configuration

Caelestia поддерживает
конфигурации отдельных мониторов.

Структура:

```text
~/.config/caelestia/
├── shell.json
└── monitors/
    ├── eDP-1/
    │   └── shell.json
    └── HDMI-A-1/
        └── shell.json
```

Имена внешних мониторов
являются примерами.

Определяем фактические имена:

```bash
hyprctl -j monitors all | jq -r '.[].name'
```

Не все параметры Shell
поддерживают per-monitor overrides.

Следует сверяться с документацией.

---

## 68. External Display Policy

Для университетских презентаций
предлагается сохранять
полноценный рабочий интерфейс.

Требования:

- Не отключать Caelestia.
- Не завершать пользовательские приложения.
- Не скрывать все элементы рабочего стола.
- Не изменять глобальное оформление.
- Не переключать цветовую схему.
- Не отключать уведомления без согласия.

Режим fullscreen приложения
должен использоваться отдельно
от режима конфигурации мониторов.

Панель внешнего дисплея
можно настраивать индивидуально
при необходимости.

---

## 69. Interactive Whiteboard

После подключения доски проверяем:

```bash
hyprctl monitors all
hyprctl devices
lsusb
```

Отдельно тестируем:

- HDMI image output.
- Audio output.
- USB touch input.
- Browser fullscreen.
- Reveal.js navigation.
- Touch gestures.

Для сенсорного ввода
может требоваться USB-подключение.

Caelestia не заменяет
драйвер сенсорного устройства.

---

## 70. Clipboard History

Caelestia может предоставлять
интерфейс истории буфера обмена.

Основные требования:

- Корректное копирование текста.
- Корректное копирование изображений.
- Интеграция с Wayland.
- Отсутствие дублирующих watcher processes.

Необходимо учитывать,
что история может содержать
конфиденциальные сведения.

Не публикуйте clipboard database
или её резервные копии.

Для проверки используйте
безопасные тестовые данные.

---

## 71. Screenshot Integration

Проверяем доступные команды:

```bash
caelestia screenshot --help
```

При полной установке
могут быть доступны:

- Print Screen.
- Super + Shift + S.
- Super + Shift + Alt + S.

Проверяем:

- Fullscreen capture.
- Region capture.
- Clipboard integration.
- File saving.
- Screenshot notification.

Не публикуйте снимки экрана,
содержащие личные документы
или данные авторизации.

---

## 72. Screen Recording

Проверяем справку:

```bash
caelestia record --help
```

Запись экрана может использоваться
для демонстрации учебных проектов.

Необходимо отдельно проверить:

- Доступность recorder backend.
- Поддержку Intel GPU.
- Запись системного звука.
- Запись выбранного экрана.
- Размер выходного файла.
- Нагрузку на систему.

Запись других людей и их данных
требует соответствующего согласия.

---

## 73. Power Profile Integration

Caelestia может отображать
доступные системные профили питания.

Проверяем:

```bash
powerprofilesctl list
powerprofilesctl get
```

Если команды отсутствуют,
проверяем наличие соответствующего
пакета и системной службы.

Не устанавливайте несколько
конфликтующих менеджеров питания.

Окончательная политика управления
питанием описана в главе 10.

---

## 74. Performance Strategy

Для Intel UHD Graphics G4
предлагаются три профиля.

### Efficient

- Static wallpaper.
- Disabled background visualiser.
- Disabled window blur.
- Reduced visual effects.
- Moderate monitoring frequency.

### Balanced

- Static wallpaper.
- Moderate animations.
- Dynamic color scheme.
- Standard dashboard.
- Persistent desktop bar.

### Visual

- Extended visual effects.
- More complex animations.
- Blur.
- Additional desktop widgets.

Основной профиль проекта:

Balanced.

Однако окончательное решение
принимается после измерений.

---

## 75. Memory Management

Проверяем оперативную память:

```bash
free -h
```

Проверяем ZRAM:

```bash
swapon --show
zramctl
```

Проверяем процессы:

```bash
ps -eo pid,comm,rss,%cpu,%mem \
    --sort=-rss | head -n 20
```

Для более точного измерения
можно использовать инструменты,
учитывающие proportional set size.

RSS нескольких процессов нельзя
безоговорочно суммировать:
часть памяти может быть общей.

---

## 76. GPU Monitoring

Проверяем Intel GPU:

```bash
sudo intel_gpu_top
```

Сравниваем следующие сценарии:

- Hyprland without Caelestia.
- Caelestia idle desktop.
- Launcher opened.
- Dashboard opened.
- Browser video playback.
- External display connected.

Оценивать необходимо не только
среднюю загрузку GPU,
но и плавность взаимодействия.

---

## 77. Benchmark Methodology

Перед каждым измерением фиксируем:

- Версию ядра.
- Версию Hyprland.
- Версию Caelestia Shell.
- Версию Quickshell.
- Разрешение экрана.
- Профиль питания.
- Источник питания.
- Набор активных приложений.
- Состояние внешних дисплеев.

Рекомендуется выполнить
несколько одинаковых измерений.

Не сравнивайте пустой рабочий стол
с окружением, где запущены IDE,
браузер и другие тяжёлые приложения.

---

## 78. Benchmark Results

| Metric | Standalone | Efficient | Balanced |
| :--- | :--- | :--- | :--- |
| Available RAM | Pending | Pending | Pending |
| Shell memory | N/A | Pending | Pending |
| Idle CPU | Pending | Pending | Pending |
| Idle GPU | Pending | Pending | Pending |
| CPU temperature | Pending | Pending | Pending |
| Video playback | Pending | Pending | Pending |
| Battery discharge | Pending | Pending | Pending |
| Launcher responsiveness | Pending | Pending | Pending |

Результаты должны быть получены
на реальном оборудовании.

Не указывайте предполагаемые значения
как измеренные показатели.

---

## 79. Update Strategy

При использовании полного набора
Caelestia dotfiles предусмотрена команда:

```bash
caelestia update
```

Перед обновлением необходимо:

- Проверить новости Arch Linux.
- Сохранить пользовательские настройки.
- Проверить свободное место.
- Изучить предлагаемые изменения.
- Проверить совместимость компонентов.

Данная команда может обновлять
не только Caelestia,
но и системные пакеты.

Не прерывайте пакетные операции
без необходимости.

---

## 80. Shell-only Updates

Если используется самостоятельный
Shell без полного набора dotfiles:

```bash
paru -Syu
```

Проверяем изменения:

```bash
pacman -Q | grep -E '^(caelestia|quickshell|hyprland|qt6-base)'
```

После обновления необходимо
перезапустить графическую сессию,
если это требуется изменениями.

При проблемах изучаем
совместимость обновлённых библиотек.

---

## 81. Component Management

Для изменения выбранных компонентов
полных dotfiles используется CLI.

Проверяем:

```bash
caelestia edit --help
```

Изменение компонентов может
затрагивать пользовательские файлы.

Перед выполнением операции
необходимо проверить план изменений.

Не удаляйте вручную файлы
управляемой конфигурации,
если существует штатный механизм.

---

## 82. Troubleshooting — Shell Does Not Start

Проверяем:

```bash
caelestia --version
```

```bash
pacman -Q caelestia-shell caelestia-cli
```

```bash
pacman -Q | grep -E '^quickshell'
```

```bash
hyprctl configerrors
```

Проверяем пользовательские журналы:

```bash
journalctl --user -b -p warning
```

Если другой экземпляр Shell
не работает, запускаем в терминале:

```bash
caelestia shell
```

Изучаем сообщения об ошибках.

Не переустанавливаем всю систему.

---

## 83. Troubleshooting — QML Import Error

Возможные причины:

- Отсутствующая QML-библиотека.
- Несовместимая версия Qt.
- Несовместимая версия Quickshell.
- Незавершённое обновление.
- Ошибка сборки AUR-пакета.

Проверяем:

```bash
pacman -Q | grep -E '^(qt6-|quickshell|caelestia)'
```

Сверяем зависимости:

```bash
paru -Si caelestia-shell
```

Проверяем целостность файлов:

```bash
pacman -Qkk caelestia-shell
```

Не копируйте неизвестные библиотеки
из сторонних системных каталогов.

---

## 84. Troubleshooting — Broken Shell Configuration

Проверяем JSON:

```bash
jq empty ~/.config/caelestia/shell.json
```

Сравниваем с резервной копией.

Проверяем недавно изменённые параметры.

Если требуется временно проверить
поведение со штатными настройками,
можно переименовать пользовательский
shell.json, сохранив его содержимое.

После изменения перезапускаем Shell
штатным способом.

Не удаляйте весь каталог Caelestia.

---

## 85. Troubleshooting — Hyprland Configuration Errors

Проверяем:

```bash
hyprctl configerrors
```

Проверяем пользовательские Lua-файлы:

```bash
luac -p ~/.config/caelestia/hypr-vars.lua
luac -p ~/.config/caelestia/hypr-user.lua
```

Возможные причины:

- Устаревший синтаксис.
- Неизвестная переменная.
- Изменённый dispatcher.
- Конфликт горячих клавиш.
- Дублирующиеся параметры.

Исправляем пользовательские overrides.

Не редактируем upstream файлы
без отдельного обоснования.

---

## 86. Troubleshooting — Missing Icons

Проверяем:

```bash
fc-match "Material Symbols Rounded"
```

```bash
fc-list : family | sort -u
```

Проверяем тему иконок:

```bash
pacman -Q papirus-icon-theme
```

Возможные причины:

- Отсутствующий шрифт.
- Несовместимое семейство.
- Неверное название темы.
- Устаревшая конфигурация.

Не заменяйте все системные шрифты
ради исправления одного виджета.

---

## 87. Troubleshooting — Wrong Colors

Проверяем:

```bash
jq empty ~/.config/caelestia/cli.json
```

Проверяем доступные параметры:

```bash
caelestia scheme --help
```

Проверяем выбранную схему
через интерфейс Caelestia.

Возможные причины:

- Несогласованная цветовая схема.
- Отсутствующие theme integrations.
- Конфликт GTK/Qt theme managers.
- Неверные пользовательские overrides.

Изменения необходимо тестировать
по одному компоненту.

---

## 88. Troubleshooting — High Resource Usage

Проверяем:

```bash
btop
free -h
swapon --show
```

Проверяем GPU:

```bash
sudo intel_gpu_top
```

Возможные причины:

- Несколько экземпляров Shell.
- Дублирующие desktop services.
- Видеообои.
- Слишком частое обновление мониторинга.
- Тяжёлые визуальные эффекты.
- Программный рендеринг.
- Ошибки QML.

Сначала определяем конкретный процесс.

Не отключаем системные механизмы
безопасности и управления питанием
ради экономии памяти.

---

## 89. Troubleshooting — Network Controls

Проверяем:

```bash
systemctl status NetworkManager
nmcli device status
```

Если nmcli работает,
но интерфейс Caelestia не отображает сеть,
необходимо диагностировать
интеграцию Shell.

Не следует переустанавливать
сетевой драйвер без признаков
неисправности драйвера.

---

## 90. Troubleshooting — Audio Controls

Проверяем:

```bash
wpctl status
```

```bash
systemctl --user status pipewire wireplumber
```

Если звук работает,
но не отображается в Caelestia,
проблема может относиться
к интерфейсу или IPC.

Не устанавливайте второй
звуковой сервер для исправления UI.

---

## 91. Troubleshooting — External Display

Проверяем:

```bash
hyprctl monitors all
```

```bash
hyprctl configerrors
```

Проверяем:

- Monitor names.
- Display modes.
- Scale.
- Mirror configuration.
- Per-monitor Shell overrides.
- Работоспособность панели.
- Открытые рабочие пространства.

Не завершайте Shell автоматически
при подключении монитора.

Не отключайте все активные экраны.

---

## 92. Troubleshooting — Broken Desktop After Update

Рекомендуемый порядок:

1. Проверить TTY access.
2. Проверить версии пакетов.
3. Проверить Lua-конфигурацию.
4. Проверить JSON.
5. Изучить системные журналы.
6. Изучить upstream changes.
7. Временно использовать резервный Hyprland.
8. Восстановить совместимые настройки.

Не выполняйте повторную установку Arch
без диагностики причины.

---

## 93. Recovery Configuration

Если Caelestia не запускается,
но Hyprland работает,
можно использовать резервные приложения.

```bash
foot
```

```bash
fuzzel
```

Для полной резервной сессии
необходимо выйти из текущего Hyprland.

Затем используется заранее сохранённая
самостоятельная конфигурация
из главы 07.

Перед восстановлением следует
сохранить неисправную конфигурацию
для последующей диагностики.

---

## 94. Repository Configuration Layout

Предлагаемая структура проекта:

```text
configs/
├── caelestia/
│   ├── README.md
│   ├── shell.json
│   ├── cli.json
│   ├── hypr-vars.lua
│   ├── hypr-user.lua
│   └── profiles/
│       ├── efficient.json
│       └── balanced.json
│
├── hyprland/
│   └── Standalone recovery configuration
│
├── fish/
├── foot/
├── kitty/
└── system/
```

Профили являются будущими
конфигурационными артефактами.

Они должны пройти тестирование
до публикации как готовые настройки.

---

## 95. Installation Script Policy

В репозитории предусмотрен файл:

```text
scripts/install-caelestia.sh
```

Будущая реализация должна:

- Проверять Arch Linux.
- Проверять текущего пользователя.
- Проверять зависимости.
- Проверять доступ к интернету.
- Создавать резервные копии.
- Проверять совместимость.
- Запрашивать подтверждение.
- Использовать официальный CLI.
- Проверять результат.
- Предоставлять инструкции восстановления.

Скрипт не должен автоматически
заменять все пользовательские файлы.

Необходимо отдельно протестировать
его в безопасной среде.

---

## 96. Package Inventory

Предполагаемые основные AUR-пакеты:

```text
caelestia-cli
caelestia-shell
```

Дополнительные зависимости
определяются согласно PKGBUILD.

Официальные пакеты размещаются в:

```text
packages/official.txt
```

AUR-пакеты размещаются в:

```text
packages/aur.txt
```

Не следует вручную включать
в основной список все транзитивные
зависимости без необходимости.

---

## 97. Desktop Security Policy

Основные принципы:

- Запуск Shell под обычным пользователем.
- Сохранение парольной аутентификации.
- Проверка AUR-пакетов.
- Использование официальных исходников.
- Защита clipboard history.
- Защита личных уведомлений.
- Отсутствие конфиденциальных данных
  в публичных конфигурациях.
- Отсутствие необоснованного
  passwordless sudo.

Перед публикацией dotfiles
необходимо проверить все файлы.

---

## 98. License and Attribution

Документация данного проекта
публикуется согласно LICENSE репозитория.

При использовании сторонних
конфигураций и программ необходимо
соблюдать их собственные лицензии.

Не следует автоматически считать,
что MIT-лицензия данного руководства
распространяется на upstream Caelestia.

При заимствовании исходного кода
необходимо проверять условия
соответствующей лицензии.

Предпочтительно публиковать
собственные небольшие overrides
и ссылки на upstream.

---

## 99. Acceptance Criteria

| Component | Requirement |
| :--- | :--- |
| Caelestia CLI | Operational |
| Caelestia Shell | Starts successfully |
| Quickshell | Compatible runtime |
| Hyprland | No configuration errors |
| Launcher | Operational |
| Bar | Operational |
| Dashboard | Operational |
| Notifications | Operational |
| Wallpaper | Operational |
| Color schemes | Operational |
| Network controls | Operational |
| Audio controls | Operational |
| Brightness | Operational |
| Lock screen | Verified |
| Clipboard | Verified |
| Screenshots | Verified |
| External display | Tested if available |
| Recovery | Available |
| Performance | Measured |

---

## 100. Final Checklist

### Installation

- [ ] Official sources reviewed.
- [ ] Package compatibility checked.
- [ ] Existing configuration backed up.
- [ ] CLI installed.
- [ ] Shell installed.
- [ ] Quickshell compatibility verified.
- [ ] Full installation completed.

### Configuration

- [ ] Lua overrides verified.
- [ ] Shell JSON validated.
- [ ] CLI JSON validated.
- [ ] Upstream files preserved.
- [ ] Application bindings verified.
- [ ] No duplicated autostart.

### Desktop

- [ ] Launcher verified.
- [ ] Bar verified.
- [ ] Dashboard verified.
- [ ] Notification service verified.
- [ ] Wallpaper verified.
- [ ] Color scheme verified.
- [ ] Fonts verified.
- [ ] GTK and Qt integration verified.

### Hardware

- [ ] Audio controls verified.
- [ ] Network controls verified.
- [ ] Brightness verified.
- [ ] Battery information verified.
- [ ] GPU acceleration verified.
- [ ] External display tested.

### Security and recovery

- [ ] Password authentication verified.
- [ ] Lock screen tested.
- [ ] Idle behavior tested.
- [ ] Clipboard privacy reviewed.
- [ ] Backup verified.
- [ ] Recovery session available.

### Performance

- [ ] Standalone baseline measured.
- [ ] Efficient profile tested.
- [ ] Balanced profile tested.
- [ ] Memory consumption measured.
- [ ] GPU consumption measured.
- [ ] Preferred profile selected.

---

## 101. Next Stage

После установки Caelestia необходимо
завершить настройку системных функций.

[09 — Audio and Network](09-audio-network.md)

Следующий этап:

- PipeWire.
- WirePlumber.
- Intel SOF Audio.
- ALSA.
- Microphone.
- Bluetooth.
- NetworkManager.
- Intel AX201.
- Ethernet.
- Mobile hotspot.
- DNS.
- Local development network.
- Network recovery.

---

## 102. Official References

### Caelestia

- [Main dotfiles](https://github.com/caelestia-dots/caelestia)
- [Caelestia Shell](https://github.com/caelestia-dots/shell)
- [Caelestia CLI](https://github.com/caelestia-dots/cli)
- [Component manifest](https://github.com/caelestia-dots/caelestia/blob/main/manifest.toml)
- [Hyprland variables](https://github.com/caelestia-dots/caelestia/blob/main/hypr/variables.lua)

### Runtime and graphics

- [Quickshell](https://quickshell.outfoxxed.me/)
- [Qt Documentation](https://doc.qt.io/)
- [Hyprland Wiki](https://wiki.hypr.land/)
- [ArchWiki — Hyprland](https://wiki.archlinux.org/title/Hyprland)

### Package management

- [AUR — Caelestia CLI](https://aur.archlinux.org/packages/caelestia-cli)
- [AUR — Caelestia Shell](https://aur.archlinux.org/packages/caelestia-shell)
- [Arch User Repository](https://wiki.archlinux.org/title/Arch_User_Repository)

### System infrastructure

- [ArchWiki — PipeWire](https://wiki.archlinux.org/title/PipeWire)
- [ArchWiki — NetworkManager](https://wiki.archlinux.org/title/NetworkManager)
- [ArchWiki — XDG Desktop Portal](https://wiki.archlinux.org/title/XDG_Desktop_Portal)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Caelestia Shell · Chapter 08

Fluid Interface. Modular Architecture. Native Experience.

[← Hyprland](07-hyprland.md) |
[Main README](../README.md) |
[Next Chapter →](09-audio-network.md)

</div>
