
# 07 — Hyprland Desktop Architecture

> Arch Linux · Hyprland · Caelestia Shell
>
> Modern Wayland Desktop Infrastructure
>
> Target device: Lenovo V15 G2 ITL

[← Intel Drivers](06-intel-drivers.md) |
[Main README](../README.md) |
[Next: Caelestia Shell →](08-caelestia.md)

---

## 1. Introduction

Hyprland — динамический Wayland-композитор,
предоставляющий инфраструктуру для создания
современного графического окружения Linux.

В данном проекте Hyprland является основой
рабочего окружения Caelestia Shell.

Основные цели:

- Стабильная графическая сессия.
- Аппаратное ускорение Intel.
- Динамическое управление окнами.
- Управление рабочими пространствами.
- Поддержка внешних мониторов.
- Поддержка интерактивных досок.
- Интеграция с приложениями Wayland.
- Совместимость с X11-приложениями.
- Поддержка системных порталов.
- Управление питанием и блокировкой.
- Подготовка к Caelestia Shell.
- Возможность независимого восстановления.

> [!IMPORTANT]
> Команды предназначены для новой установки
> Arch Linux.
>
> Не заменяйте ими существующую конфигурацию
> CachyOS и Caelestia без резервной копии.

---

## 2. Documentation Compatibility

| Parameter | Value |
| :--- | :--- |
| Documentation date | 2026-12-29 |
| Target Hyprland branch | 0.57.x |
| Arch package at verification | 0.57.2-6 |
| Configuration language | Lua |
| Configuration file | hyprland.lua |
| Installation source | Official Arch repositories |
| Physical installation | Pending |
| Configuration runtime testing | Pending |

Arch Linux является rolling-release
дистрибутивом.

Перед установкой необходимо проверить
актуальную версию Hyprland.

Документация более старых версий
может использовать несовместимый синтаксис.

---

## 3. Hardware Profile

| Component | Specification |
| :--- | :--- |
| Laptop | Lenovo V15 G2 ITL |
| CPU | Intel Core i3-1115G4 |
| CPU topology | 2 cores / 4 threads |
| GPU | Intel UHD Graphics G4 |
| Graphics driver | i915 on existing system |
| RAM | 8 GB |
| Available physical memory | Approximately 7.5 GiB |
| Storage | Samsung NVMe SSD |
| Internal display | 1920x1080 |
| Refresh rate | Approximately 60 Hz |
| Internal connector | eDP-1 |
| Display scale | 1 |
| Target session | Wayland |

Данные основаны на диагностике CachyOS.

Имена устройств и характеристики режимов
необходимо повторно проверить
после установки Arch Linux.

---

## 4. What Hyprland Is

Hyprland не является полноценным
рабочим окружением в традиционном смысле.

Он предоставляет:

- Wayland compositor.
- Window management.
- Workspace management.
- Display configuration.
- Input handling.
- Animations.
- Window rules.
- Keybindings.
- IPC interface.

Дополнительные программы обеспечивают:

- Панель рабочего стола.
- Меню приложений.
- Уведомления.
- Экран блокировки.
- Управление сетью.
- Управление звуком.
- Файловый менеджер.
- Терминал.
- Обои рабочего стола.

В финальной конфигурации значительную
часть этих функций предоставит Caelestia.

---

## 5. Desktop Architecture

```text
User Applications
    |
    +-- Native Wayland applications
    +-- X11 applications via XWayland
    +-- Qt and GTK applications
    |
Hyprland
    |
    +-- Window management
    +-- Workspace management
    +-- Input management
    +-- Display management
    +-- IPC
    |
Aquamarine / Graphics Infrastructure
    |
Mesa / EGL / DRM / KMS
    |
Linux Kernel
    |
Intel UHD Graphics
```

Параллельно работают дополнительные
пользовательские компоненты:

```text
Desktop Session
    |
    +-- D-Bus
    +-- systemd user session
    +-- XDG Desktop Portal
    +-- PipeWire
    +-- WirePlumber
    +-- Polkit authentication agent
    +-- Desktop shell
```

---

## 6. Installation Strategy

Установка разделена на четыре этапа.

### Stage A — Compositor

- Hyprland.
- Wayland.
- XWayland.
- Terminal emulator.

### Stage B — Desktop infrastructure

- XDG portals.
- PipeWire.
- Polkit agent.
- Clipboard.
- Screenshots.
- File manager.

### Stage C — Standalone configuration

- Monitor configuration.
- Keyboard layout.
- Touchpad.
- Keybindings.
- Workspaces.
- Visual settings.

### Stage D — Caelestia integration

- Quickshell.
- Caelestia CLI.
- Caelestia Shell.
- Compatible configuration.
- Shell lifecycle management.

Этап D рассматривается в следующей главе.

---

## 7. Pre-installation Verification

Проверяем операционную систему:

```bash
cat /etc/os-release
uname -r
```

Проверяем графический контроллер:

```bash
lspci -nnk | grep -A 4 -Ei 'VGA|Display|3D'
```

Проверяем графические устройства:

```bash
ls -l /dev/dri/
```

Проверяем Mesa:

```bash
pacman -Q mesa vulkan-intel
```

Проверяем Vulkan:

```bash
vulkaninfo --summary
```

Проверяем состояние системы:

```bash
systemctl --failed
free -h
df -h
```

При наличии критических проблем
необходимо завершить их диагностику
до установки графического окружения.

---

## 8. System Update

Перед установкой:

```bash
sudo pacman -Syu
```

Если обновилось ядро, рекомендуется
перезагрузить компьютер после успешного
завершения обновления.

Не используйте частичные обновления.

---

## 9. Official Package Verification

Проверяем сведения о пакетах:

```bash
pacman -Si hyprland
pacman -Si xdg-desktop-portal-hyprland
pacman -Si hyprpolkitagent
```

Обращаем внимание на:

- Версию.
- Репозиторий.
- Зависимости.
- Размер установки.
- Описание пакета.

Для первоначальной установки
используем официальную стабильную сборку.

Не устанавливаем одновременно
hyprland и hyprland-git.

---

## 10. Hyprland Installation

Основные пакеты:

```bash
sudo pacman -S --needed \
    hyprland \
    xorg-xwayland \
    foot \
    kitty
```

### Verification

```bash
pacman -Q hyprland xorg-xwayland
Hyprland --version
```

Foot будет использоваться как лёгкий
резервный терминал.

Kitty предусматривается как дополнительный
терминал для повседневной работы.

Не требуется вручную собирать Hyprland
на Intel Core i3-1115G4.

---

## 11. Wayland Infrastructure

```bash
sudo pacman -S --needed \
    wayland \
    wayland-protocols \
    libdrm \
    xdg-utils \
    xdg-user-dirs \
    qt6-wayland
```

Некоторые пакеты уже могут быть
установлены как зависимости.

### Verification

```bash
pacman -Q wayland xorg-xwayland qt6-wayland
```

---

## 12. Desktop Portals

XDG Desktop Portal предоставляет
стандартизированный интерфейс
между приложениями и рабочей сессией.

Примеры функций:

- Выбор файлов.
- Демонстрация экрана.
- Запись экрана.
- Интеграция sandbox-приложений.
- Системные диалоги.

### Installation

```bash
sudo pacman -S --needed \
    xdg-desktop-portal \
    xdg-desktop-portal-hyprland \
    xdg-desktop-portal-gtk
```

Hyprland portal обеспечивает
композиторозависимые функции.

GTK portal предоставляет дополнительные
возможности, включая выбор файлов.

---

## 13. Portal Configuration

Пользовательская конфигурация порталов
может находиться в директории:

```text
~/.config/xdg-desktop-portal/
```

Первоначально необходимо проверить
работу штатной конфигурации пакетов.

При неправильном выборе backend
можно создать файл:

```text
~/.config/xdg-desktop-portal/hyprland-portals.conf
```

Пример:

```ini
[preferred]
default = hyprland;gtk
org.freedesktop.impl.portal.FileChooser = gtk
```

Применять пользовательский override
следует только при необходимости.

Не удаляйте все остальные реализации
порталов без анализа их назначения.

---

## 14. Polkit Authentication

Polkit authentication agent
обеспечивает графические диалоги
авторизации административных действий.

### Installation

```bash
sudo pacman -S --needed \
    polkit \
    hyprpolkitagent
```

После запуска Hyprland:

```bash
systemctl --user start hyprpolkitagent.service
```

Проверка:

```bash
systemctl --user status hyprpolkitagent.service
```

Постоянный запуск будет настроен
через графическую сессию.

Не запускайте несколько агентов Polkit
одновременно без необходимости.

---

## 15. PipeWire Preparation

PipeWire необходим не только для звука,
но и для многих сценариев демонстрации
экрана в Wayland.

### Installation

```bash
sudo pacman -S --needed \
    pipewire \
    pipewire-audio \
    pipewire-pulse \
    wireplumber
```

Если присутствует конфликтующий
звуковой сервер, необходимо изучить
предлагаемые Pacman изменения.

### Verification

В пользовательской сессии:

```bash
systemctl --user status pipewire
systemctl --user status wireplumber
systemctl --user status pipewire-pulse
```

```bash
wpctl status
```

Детальная настройка звука
рассматривается в главе 09.

---

## 16. Desktop Applications

### File manager

```bash
sudo pacman -S --needed \
    thunar \
    tumbler \
    gvfs
```

### Web browser

```bash
sudo pacman -S --needed firefox
```

### Application launcher

В качестве временного независимого
лаунчера используем Fuzzel:

```bash
sudo pacman -S --needed fuzzel
```

После установки Caelestia
основным лаунчером станет компонент Shell.

Fuzzel можно сохранить
как резервный инструмент.

---

## 17. Clipboard Infrastructure

Wayland-приложения используют
соответствующие протоколы буфера обмена.

### Installation

```bash
sudo pacman -S --needed wl-clipboard
```

### Clipboard test

Внутри графической сессии:

```bash
echo "Wayland clipboard test" | wl-copy
wl-paste
```

Дополнительно можно установить:

```bash
sudo pacman -S --needed cliphist
```

История буфера обмена является
необязательной функцией.

Она может содержать пароли,
токены и другую личную информацию.

Не публикуйте базу истории clipboard.

После установки Caelestia необходимо
проверить, не используется ли уже
собственный механизм истории.

---

## 18. Screenshot Infrastructure

```bash
sudo pacman -S --needed \
    grim \
    slurp \
    wl-clipboard
```

### Full screenshot

```bash
grim ~/Pictures/screenshot.png
```

### Region screenshot

Команда предназначена для Bash:

```bash
grim -g "$(slurp)" ~/Pictures/region.png
```

### Region to clipboard

```bash
grim -g "$(slurp)" - | wl-copy --type image/png
```

Перед использованием убедитесь,
что директория Pictures существует.

В итоговой конфигурации необходимо
избегать конфликтующих screenshot binds.

---

## 19. Brightness Management

### Installation

```bash
sudo pacman -S --needed brightnessctl
```

### List devices

```bash
brightnessctl --list
```

### Current brightness

```bash
brightnessctl get
brightnessctl max
```

### Adjust brightness

```bash
brightnessctl set 5%+
brightnessctl set 5%-
```

Если обнаружено несколько устройств,
необходимо явно определить устройство
подсветки внутреннего дисплея.

Не изменяйте права системных файлов
через chmod 777.

---

## 20. Notification Strategy

Для самостоятельной сессии Hyprland
можно использовать Mako.

```bash
sudo pacman -S --needed mako
```

Mako будет выполнять функции
временного notification daemon.

После интеграции Caelestia
необходимо отключить запуск Mako,
если уведомления обслуживает Shell.

Одновременно должен работать
один основной notification daemon.

---

## 21. Status Bar Strategy

Waybar является необязательной
панелью для автономной сессии Hyprland.

```bash
sudo pacman -S --needed waybar
```

Waybar не входит в обязательную
финальную архитектуру Caelestia.

Его можно использовать:

- Для первоначального тестирования.
- Для диагностики рабочего окружения.
- В резервной сессии.
- При неисправности основного Shell.

Не запускайте Waybar вместе
с полноценной панелью Caelestia
без специальной необходимости.

---

## 22. Session Launch Strategy

Первоначально используем запуск
из обычной текстовой консоли TTY.

Преимущества:

- Минимум дополнительных зависимостей.
- Простая диагностика.
- Контроль над запуском.
- Отсутствие автоматического входа.
- Возможность восстановления конфигурации.

Проверяем доступность команды:

```bash
command -v start-hyprland
```

Запускаем Hyprland под обычным пользователем:

```bash
start-hyprland
```

> [!WARNING]
> Не запускайте Hyprland через sudo.
>
> Не настраивайте автоматический запуск
> до проверки стабильности сессии.

---

## 23. Systemd Session Integration

Современные версии Hyprland
поддерживают интеграцию с systemd
в рамках пользовательской сессии.

После запуска проверяем:

```bash
systemctl --user status graphical-session.target
```

```bash
systemctl --user status hyprland-session.target
```

```bash
loginctl session-status
```

Не следует переносить старые инструкции,
которые вручную запускают
hyprland-session.target без необходимости.

Для выбранной версии необходимо
учитывать встроенную интеграцию.

---

## 24. Optional UWSM

Universal Wayland Session Manager
предоставляет дополнительное управление
графическими сессиями через systemd.

UWSM не является обязательной
частью первоначальной конфигурации.

### Installation

```bash
sudo pacman -S --needed uwsm
```

Проверяем доступные сессии:

```bash
ls /usr/share/wayland-sessions/
```

Если установлен соответствующий
desktop-файл, можно использовать:

```bash
uwsm start hyprland-uwsm.desktop
```

Перед переходом на UWSM необходимо
проверить требования Caelestia.

Не запускайте вторую графическую сессию
поверх уже работающего Hyprland.

Выбор между обычным запуском и UWSM
должен быть последовательным.

---

## 25. Configuration Language Migration

Начиная с Hyprland 0.55
была введена конфигурация на Lua.

Данное руководство ориентируется
на современную ветку 0.57.x.

Основной файл:

```text
~/.config/hypr/hyprland.lua
```

Старые руководства могут использовать:

```text
~/.config/hypr/hyprland.conf
```

Нельзя механически переименовать
старый конфигурационный файл в Lua.

Различаются:

- Синтаксис.
- Описание мониторов.
- Привязки клавиш.
- Dispatcher API.
- Правила окон.
- Автоматический запуск.
- Модульная архитектура.

Конфигурации других программ
экосистемы Hyprland могут по-прежнему
использовать собственные форматы.

Проверяйте документацию каждого компонента.

---

## 26. Configuration Directory

Создаём директорию:

```bash
mkdir -p ~/.config/hypr
```

При первом запуске Hyprland
может создать пример конфигурации.

Перед редактированием существующего файла
необходимо сохранить резервную копию.

```bash
cp -an ~/.config/hypr/hyprland.lua \
    ~/.config/hypr/hyprland.lua.backup
```

Данную команду выполняем только
при наличии исходного файла.

Не заменяйте пользовательские dotfiles
без предварительного сравнения.

---

## 27. Minimal Standalone Configuration

Следующий пример представляет собой
самостоятельную базовую конфигурацию
для Hyprland 0.57.x.

Он предназначен для новой установки
и проверки инфраструктуры перед Caelestia.

Файл:

```text
~/.config/hypr/hyprland.lua
```

Конфигурация:

```lua
-- ARCH × CAELESTIA
-- Standalone Hyprland baseline
-- Target: Hyprland 0.57.x

local terminal = "foot"
local browser = "firefox"
local file_manager = "thunar"
local launcher = "fuzzel"

-- Displays

hl.monitor({
    output = "eDP-1",
    mode = "preferred",
    position = "0x0",
    scale = 1,
})

hl.monitor({
    output = "",
    mode = "preferred",
    position = "auto",
    scale = 1,
})

-- General desktop settings

hl.config({
    general = {
        gaps_in = 4,
        gaps_out = 8,
        border_size = 2,
    },

    decoration = {
        rounding = 8,

        blur = {
            enabled = false,
        },

        shadow = {
            enabled = false,
        },
    },

    animations = {
        enabled = true,
    },

    input = {
        kb_layout = "us,ru",
        kb_options = "grp:alt_shift_toggle",

        follow_mouse = 1,
        sensitivity = 0,

        touchpad = {
            natural_scroll = true,
            tap_to_click = true,
        },
    },
})

-- Application shortcuts

hl.bind("SUPER + Return",
    hl.dsp.exec_cmd(terminal))

hl.bind("SUPER + B",
    hl.dsp.exec_cmd(browser))

hl.bind("SUPER + E",
    hl.dsp.exec_cmd(file_manager))

hl.bind("SUPER + D",
    hl.dsp.exec_cmd(launcher))

-- Window management

hl.bind("SUPER + Q",
    hl.dsp.window.close())

hl.bind("SUPER + V",
    hl.dsp.window.float({
        action = "toggle",
    }))

hl.bind("SUPER + F",
    hl.dsp.window.fullscreen({
        action = "toggle",
        mode = "fullscreen",
    }))

-- Window focus

hl.bind("SUPER + Left",
    hl.dsp.focus({ direction = "left" }))

hl.bind("SUPER + Right",
    hl.dsp.focus({ direction = "right" }))

hl.bind("SUPER + Up",
    hl.dsp.focus({ direction = "up" }))

hl.bind("SUPER + Down",
    hl.dsp.focus({ direction = "down" }))

-- Move windows

hl.bind("SUPER + SHIFT + Left",
    hl.dsp.window.move({ direction = "left" }))

hl.bind("SUPER + SHIFT + Right",
    hl.dsp.window.move({ direction = "right" }))

hl.bind("SUPER + SHIFT + Up",
    hl.dsp.window.move({ direction = "up" }))

hl.bind("SUPER + SHIFT + Down",
    hl.dsp.window.move({ direction = "down" }))

-- Workspaces

for i = 1, 10 do
    local key = tostring(i % 10)
    local workspace = tostring(i)

    hl.bind(
        "SUPER + " .. key,
        hl.dsp.focus({
            workspace = workspace,
        })
    )

    hl.bind(
        "SUPER + SHIFT + " .. key,
        hl.dsp.window.move({
            workspace = workspace,
            follow = true,
        })
    )
end

-- Mouse window management

hl.bind(
    "SUPER + mouse:272",
    hl.dsp.window.drag(),
    { mouse = true }
)

hl.bind(
    "SUPER + mouse:273",
    hl.dsp.window.resize(),
    { mouse = true }
)

-- Audio controls

hl.bind(
    "XF86AudioRaiseVolume",
    hl.dsp.exec_cmd(
        "wpctl set-volume -l 1 @DEFAULT_AUDIO_SINK@ 5%+"
    ),
    { repeating = true, locked = true }
)

hl.bind(
    "XF86AudioLowerVolume",
    hl.dsp.exec_cmd(
        "wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-"
    ),
    { repeating = true, locked = true }
)

hl.bind(
    "XF86AudioMute",
    hl.dsp.exec_cmd(
        "wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle"
    ),
    { locked = true }
)

-- Display brightness

hl.bind(
    "XF86MonBrightnessUp",
    hl.dsp.exec_cmd("brightnessctl set 5%+"),
    { repeating = true, locked = true }
)

hl.bind(
    "XF86MonBrightnessDown",
    hl.dsp.exec_cmd("brightnessctl set 5%-"),
    { repeating = true, locked = true }
)

-- Screen capture

hl.bind(
    "PRINT",
    hl.dsp.exec_cmd(
        'sh -c \'grim -g "$(slurp)" - | wl-copy --type image/png\''
    )
)

-- Lock screen
-- Requires a configured hyprlock installation.

hl.bind("SUPER + L",
    hl.dsp.exec_cmd("hyprlock"))

-- Session autostart

hl.on("hyprland.start", function()
    hl.exec_cmd(
        "systemctl --user start hyprpolkitagent.service"
    )

    -- Optional standalone desktop components.
    -- Uncomment only if installed.

    -- hl.exec_cmd("mako")
    -- hl.exec_cmd("waybar")
end)
```

Данный пример необходимо проверить
на фактически установленной версии.

Он не является официальной конфигурацией
Caelestia Shell.

---

## 28. Configuration Validation

Проверяем наличие Lua:

```bash
command -v luac
```

Если инструмент отсутствует:

```bash
sudo pacman -S --needed lua
```

Проверяем синтаксис:

```bash
luac -p ~/.config/hypr/hyprland.lua
```

Данный тест проверяет Lua-синтаксис,
но не проверяет корректность
всех функций Hyprland API.

Внутри работающей графической сессии:

```bash
hyprctl reload
hyprctl configerrors
```

Ожидается отсутствие ошибок конфигурации.

При необходимости проверяем
фактическую версию:

```bash
hyprctl version
```

---

## 29. Modular Configuration Architecture

После проверки минимальной конфигурации
можно разделить её на модули.

Предлагаемая структура:

```text
~/.config/hypr/
├── hyprland.lua
├── modules/
│   ├── monitors.lua
│   ├── input.lua
│   ├── appearance.lua
│   ├── keybindings.lua
│   ├── workspaces.lua
│   ├── rules.lua
│   └── autostart.lua
├── hyprlock.conf
└── hypridle.conf
```

Главный файл может загружать модули:

```lua
require("modules.monitors")
require("modules.input")
require("modules.appearance")
require("modules.keybindings")
require("modules.workspaces")
require("modules.rules")
require("modules.autostart")
```

Все указанные модули должны существовать.

Предлагаемая архитектура является
вариантом для автономной конфигурации.

При интеграции Caelestia необходимо
учитывать структуру upstream dotfiles.

---

## 30. Default Keybindings

| Shortcut | Action |
| :--- | :--- |
| Super + Enter | Terminal |
| Super + Q | Close window |
| Super + B | Browser |
| Super + E | File manager |
| Super + D | Application launcher |
| Super + F | Fullscreen |
| Super + V | Toggle floating |
| Super + L | Lock screen |
| Super + Arrows | Change focus |
| Super + Shift + Arrows | Move window |
| Super + 1–0 | Change workspace |
| Super + Shift + 1–0 | Move window to workspace |
| Super + Left Mouse | Drag window |
| Super + Right Mouse | Resize window |
| Print Screen | Region screenshot |
| Alt + Shift | Change keyboard layout |
| Media keys | Volume and brightness |

Горячие клавиши относятся
к предложенной базовой конфигурации.

Caelestia может использовать
собственную систему привязок.

---

## 31. Workspace Architecture

Предлагаемое распределение:

| Workspace | Purpose |
| :--- | :--- |
| 1 | Main workspace |
| 2 | Browser and research |
| 3 | Development |
| 4 | Terminal |
| 5 | Documents |
| 6 | Academic projects |
| 7 | Communication |
| 8 | Multimedia |
| 9 | Monitoring |
| 10 | Temporary tasks |

Данная схема является рекомендацией.

Она не ограничивает запуск приложений
в других рабочих пространствах.

Не используем автоматическое
перемещение всех приложений
до определения рабочих привычек.

---

## 32. Internal Display Configuration

В существующей системе обнаружен:

```text
Connector: eDP-1
Resolution: 1920x1080
Refresh rate: approximately 60 Hz
Scale: 1
```

Базовое правило:

```lua
hl.monitor({
    output = "eDP-1",
    mode = "preferred",
    position = "0x0",
    scale = 1,
})
```

Использование preferred позволяет
выбрать предпочтительный режим дисплея.

Проверяем результат:

```bash
hyprctl monitors
```

---

## 33. External Monitor Configuration

Проверяем подключённые устройства:

```bash
hyprctl monitors all
```

Для получения структурированных данных:

```bash
hyprctl -j monitors all
```

Предполагаемое имя внешнего дисплея:

```text
HDMI-A-1
```

Это только пример.

Фактическое имя необходимо определить
после подключения монитора.

---

## 34. Extended Desktop Mode

В расширенном режиме каждый монитор
имеет независимую область отображения.

```text
+------------------+------------------+
| Laptop           | External Display |
| eDP-1            | HDMI-A-1         |
| 1920x1080        | Preferred mode   |
+------------------+------------------+
```

Пример конфигурации:

```lua
hl.monitor({
    output = "eDP-1",
    mode = "preferred",
    position = "0x0",
    scale = 1,
})

hl.monitor({
    output = "HDMI-A-1",
    mode = "preferred",
    position = "1920x0",
    scale = 1,
})
```

Данный пример предполагает
внутренний дисплей шириной 1920
логических пикселей.

Если изменяется масштабирование,
необходимо учитывать логический размер.

---

## 35. Mirror Display Mode

Режим дублирования предназначен для:

- Учебных презентаций.
- Интерактивных досок.
- Проекторов.
- Демонстрации приложений.
- Совместной работы.

Пример:

```lua
hl.monitor({
    output = "eDP-1",
    mode = "preferred",
    position = "0x0",
    scale = 1,
})

hl.monitor({
    output = "HDMI-A-1",
    mode = "preferred",
    position = "auto",
    scale = 1,
    mirror = "eDP-1",
})
```

Внешний монитор отображает
содержимое внутреннего дисплея.

При различающихся разрешениях
возможны масштабирование
и чёрные полосы.

Не следует заранее отключать
внутренний дисплей ноутбука.

---

## 36. Runtime Display Testing

Современный Hyprland предоставляет
возможность выполнения Lua-кода
через hyprctl eval.

После проверки имени монитора
можно временно протестировать
дублирование:

```bash
hyprctl eval 'hl.monitor({
    output = "HDMI-A-1",
    mode = "preferred",
    position = "auto",
    scale = 1,
    mirror = "eDP-1"
})'
```

Проверяем:

```bash
hyprctl monitors
hyprctl configerrors
```

Для возврата к конфигурации,
сохранённой на диске:

```bash
hyprctl reload
```

Перед использованием необходимо
проверить поддержку API
в установленной версии.

Не применяйте непроверенную конфигурацию
непосредственно перед выступлением.

---

## 37. Display Switch Architecture

В дальнейшем предусматривается
единый интерфейс переключения дисплеев.

Горячая клавиша:

```text
Super + P
```

Целевые режимы:

| Mode | Behavior |
| :--- | :--- |
| Laptop only | Internal display |
| Duplicate | Mirror laptop display |
| Extend | Independent displays |
| External only | External display only |

Требования:

- Автоматическое обнаружение мониторов.
- Проверка доступных режимов.
- Сохранение открытых окон.
- Сохранение рабочих пространств,
  насколько позволяет изменение layout.
- Отсутствие принудительного закрытия приложений.
- Отсутствие принудительного скрытия Shell.
- Безопасный возврат к внутреннему дисплею.
- Предотвращение отключения всех дисплеев.
- Подтверждение рискованных изменений.

На данном этапе Display Switch
ещё не интегрирован.

Super + P намеренно зарезервирован
для будущей реализации.

---

## 38. Interactive Whiteboard Support

Видеоподключение и сенсорный ввод
являются независимыми подсистемами.

HDMI обычно передаёт:

- Изображение.
- Звук.

Интерактивная доска может требовать
дополнительного USB-подключения
для сенсорного управления.

### Diagnostics

```bash
lsusb
```

```bash
hyprctl devices
```

При необходимости:

```bash
sudo libinput list-devices
```

Проверяем наличие устройства:

- Touchscreen.
- Tablet.
- Pointer.
- USB HID input.

Не все интерактивные доски
предоставляют одинаковые интерфейсы.

Сенсорный ввод необходимо тестировать
отдельно от видеовыхода.

---

## 39. Presentation Compatibility

Для учебных презентаций проверяем:

- Firefox fullscreen mode.
- Chromium-based browser compatibility.
- Reveal.js navigation.
- Touch input.
- Keyboard navigation.
- HDMI output.
- Audio output.
- Screen sharing.

### Reveal.js test procedure

1. Открыть локальную презентацию.
2. Проверить клавиши навигации.
3. Подключить внешний дисплей.
4. Включить дублирование.
5. Перейти в полноэкранный режим.
6. Проверить управление с доски.
7. Проверить переходы между слайдами.
8. Проверить выход из fullscreen.

Если свайпы не работают,
необходимо отдельно определить,
получает ли браузер touch events.

Проблема может находиться
в конфигурации презентации,
сенсорном устройстве или браузере.

---

## 40. Touchpad Configuration

Базовая конфигурация:

```lua
hl.config({
    input = {
        sensitivity = 0,

        touchpad = {
            natural_scroll = true,
            tap_to_click = true,
        },
    },
})
```

Проверяем устройства:

```bash
hyprctl devices
```

Дополнительно можно использовать:

```bash
sudo pacman -S --needed wev
```

```bash
wev
```

Жесты touchpad необходимо настраивать
согласно документации конкретной версии.

Не переносите устаревшие параметры
gestures из старых Hyprland-конфигураций.

---

## 41. Keyboard Layout

Предлагаемая конфигурация:

```lua
hl.config({
    input = {
        kb_layout = "us,ru",
        kb_options = "grp:alt_shift_toggle",
    },
})
```

Поддерживаемые раскладки:

- English.
- Russian.

При необходимости можно добавить
кыргызскую раскладку.

Доступные XKB-раскладки:

```bash
localectl list-x11-keymap-layouts
```

В графической сессии:

```bash
hyprctl devices
```

Не следует определять физическую
раскладку только по системной локали.

---

## 42. Function and Media Keys

На ноутбуках Lenovo функциональные
клавиши могут зависеть от режима Fn.

Проверяем фактические события:

```bash
wev
```

Типичные keysyms:

```text
XF86AudioRaiseVolume
XF86AudioLowerVolume
XF86AudioMute
XF86MonBrightnessUp
XF86MonBrightnessDown
```

Горячие клавиши настраиваются
по реально получаемым событиям.

Не все функциональные клавиши
обязательно передают события
непосредственно композитору.

---

## 43. Visual Design Strategy

Целевая визуальная система:

| Element | Initial design |
| :--- | :--- |
| Window gaps | 4–8 px |
| Window rounding | 8 px |
| Border size | 2 px |
| Animations | Enabled |
| Blur | Disabled initially |
| Shadows | Disabled initially |
| Display scale | 1 |
| Color system | Caelestia later |

Основная задача первоначальной
конфигурации — стабильность.

Визуальные эффекты можно добавлять
после измерения базовой нагрузки.

---

## 44. Graphics Performance Profiles

Предусматриваются три возможных
профиля оформления.

### Efficient

- Minimal visual effects.
- No blur.
- No shadows.
- Reduced animations.

### Balanced

- Moderate animations.
- Limited visual effects.
- Comfortable desktop appearance.

### Visual

- Enhanced animations.
- Blur.
- Shadows.
- Additional transparency.

Для Intel UHD Graphics G4
сначала проверяем Efficient.

Balanced может стать основным профилем
после тестирования производительности.

Не следует утверждать, что отключение
эффектов гарантированно обеспечит
конкретное снижение нагрузки.

---

## 45. Runtime Visual Testing

Для временной проверки:

```bash
hyprctl eval 'hl.config({
    decoration = {
        blur = { enabled = false },
        shadow = { enabled = false }
    },
    animations = {
        enabled = false
    }
})'
```

Проверяем плавность интерфейса,
загрузку GPU и потребление памяти.

Для восстановления настроек,
сохранённых в конфигурации:

```bash
hyprctl reload
```

Не используйте временные настройки
как замену постоянной конфигурации.

---

## 46. Hyprlock Installation

Hyprlock предоставляет экран блокировки.

```bash
sudo pacman -S --needed hyprlock
```

Проверяем:

```bash
hyprlock --version
```

Основной конфигурационный файл:

```text
~/.config/hypr/hyprlock.conf
```

Перед тестированием необходимо
создать рабочую конфигурацию.

Пример минимального варианта:

```ini
background {
    monitor =
    color = rgba(161824ff)
}

input-field {
    monitor =
    size = 280, 52
    outline_thickness = 2

    outer_color = rgba(8b5cf6ff)
    inner_color = rgba(242638ff)
    font_color = rgba(ffffffff)

    placeholder_text = Password

    position = 0, 0
    halign = center
    valign = center
}
```

Тестируем вручную:

```bash
hyprlock
```

Перед включением автоматической блокировки
необходимо проверить разблокирование
с помощью пароля пользователя.

Не изменяйте PAM-конфигурацию
без отдельной необходимости.

---

## 47. Hypridle Installation

Hypridle управляет событиями
бездействия пользователя.

```bash
sudo pacman -S --needed hypridle
```

Основной конфигурационный файл:

```text
~/.config/hypr/hypridle.conf
```

Пример начальной конфигурации:

```ini
general {
    lock_cmd = pidof hyprlock || hyprlock
    before_sleep_cmd = loginctl lock-session
}

listener {
    timeout = 300
    on-timeout = loginctl lock-session
}
```

Данный пример предусматривает
автоматическую блокировку
после пяти минут бездействия.

Перед запуском необходимо проверить
работоспособность Hyprlock.

Автоматический suspend пока
не добавляется.

Управление питанием будет
рассмотрено в главе 10.

---

## 48. Wallpaper Strategy

Для самостоятельного Hyprland
можно использовать Hyprpaper.

```bash
sudo pacman -S --needed hyprpaper
```

Однако в финальной конфигурации
управление обоями может обеспечивать
Caelestia Shell.

Не следует запускать несколько
конфликтующих wallpaper services.

Рекомендуемая директория:

```text
~/Pictures/Wallpapers/
```

Перед настройкой Hyprpaper
необходимо проверить актуальный
синтаксис его конфигурации.

---

## 49. Cursor and Icon Themes

Базовые компоненты:

```bash
sudo pacman -S --needed \
    papirus-icon-theme \
    adwaita-icon-theme
```

Дополнительный GTK configuration tool:

```bash
sudo pacman -S --needed nwg-look
```

Политика оформления:

- Единый набор иконок.
- Единая цветовая система.
- Читаемые шрифты.
- Согласованное оформление GTK и Qt.
- Отсутствие конфликтующих theme managers.

Окончательный выбор тем
будет выполнен после установки Caelestia.

---

## 50. Qt and GTK Integration

Hyprland не заменяет GTK или Qt.

Приложения могут использовать:

```text
GTK 3
GTK 4
Qt 5
Qt 6
Electron
WebKit
```

Для Qt 6:

```bash
sudo pacman -S --needed qt6-wayland
```

Для GTK необходимо использовать
совместимые темы и настройки.

Не следует глобально принуждать
все приложения к одному backend
без подтверждённой необходимости.

Особенно важно избегать конфликтов
между переменными окружения Caelestia
и пользовательскими overrides.

---

## 51. Environment Variable Policy

Проверяем окружение:

```bash
printenv XDG_SESSION_TYPE
printenv XDG_CURRENT_DESKTOP
printenv WAYLAND_DISPLAY
```

Не устанавливаем без необходимости:

```text
LIBGL_ALWAYS_SOFTWARE
MESA_LOADER_DRIVER_OVERRIDE
AQ_DRM_DEVICES
AQ_NO_ATOMIC
QT_QPA_PLATFORM
GDK_BACKEND
```

Переменные графического окружения
могут повлиять на многие приложения.

При использовании UWSM
необходимо учитывать его собственную
систему переменных окружения.

При обычном запуске Hyprland
используем документированные
настройки соответствующей версии.

---

## 52. Hyprctl Interface

Hyprctl предоставляет интерфейс
управления работающим композитором.

### Version

```bash
hyprctl version
```

### Displays

```bash
hyprctl monitors
hyprctl monitors all
```

### Windows

```bash
hyprctl clients
hyprctl activewindow
```

### Workspaces

```bash
hyprctl workspaces
hyprctl activeworkspace
```

### Input devices

```bash
hyprctl devices
```

### Keybindings

```bash
hyprctl binds
```

### Configuration errors

```bash
hyprctl configerrors
```

### Available layouts

```bash
hyprctl layouts
```

### Running instances

```bash
hyprctl instances
```

Некоторые команды требуют
активной сессии Hyprland.

---

## 53. JSON IPC Interface

Для интеграции с пользовательскими
инструментами можно использовать JSON.

```bash
hyprctl -j monitors
```

```bash
hyprctl -j clients
```

```bash
hyprctl -j workspaces
```

Для обработки данных:

```bash
sudo pacman -S --needed jq
```

Пример получения списка мониторов:

```bash
hyprctl -j monitors | jq '.[].name'
```

Пример получения параметров:

```bash
hyprctl -j monitors | jq '
    .[] | {
        name,
        width,
        height,
        refreshRate,
        scale
    }
'
```

JSON предпочтительнее разбора
человекочитаемого вывода
при разработке автоматизации.

---

## 54. Application Compatibility

### Native Wayland

Проверяем работу:

- Foot.
- Kitty.
- Firefox.
- Thunar.
- Fuzzel.

### XWayland

Некоторые приложения могут
использовать XWayland.

Проверяем:

```bash
pgrep -a Xwayland
```

Наличие XWayland является
нормальной частью совместимости.

Не следует удалять XWayland
до проверки всех необходимых приложений.

---

## 55. Development Environment Compatibility

Целевые инструменты:

| Application | Role |
| :--- | :--- |
| Code - OSS | Web development |
| PyCharm | Python development |
| Foot | Lightweight terminal |
| Kitty | Feature-rich terminal |
| Firefox | Browser and debugging |
| Git | Version control |

Для каждого приложения проверяем:

- Запуск.
- Оформление.
- Масштабирование.
- Ввод текста.
- Буфер обмена.
- Диалоги выбора файлов.
- Открытие внешних ссылок.
- Полноэкранный режим.

Полная среда разработки
будет подготовлена в главе 12.

---

## 56. Screen Sharing Verification

После запуска Hyprland проверяем:

```bash
systemctl --user status xdg-desktop-portal
```

```bash
systemctl --user status xdg-desktop-portal-hyprland
```

```bash
systemctl --user status pipewire
```

В браузере запускаем демонстрацию
тестового окна или рабочего стола.

Проверяем:

- Появление диалога выбора.
- Возможность выбрать экран.
- Возможность выбрать окно,
  если поддерживается.
- Корректность отображения.
- Завершение демонстрации.

Не демонстрируйте личные документы,
пароли и уведомления во время теста.

---

## 57. Graphics Acceleration Verification

OpenGL через XWayland:

```bash
glxinfo -B
```

EGL:

```bash
eglinfo
```

Vulkan:

```bash
vulkaninfo --summary
```

VA-API:

```bash
vainfo
```

GPU monitoring:

```bash
sudo intel_gpu_top
```

Проверяем, что приложения
используют аппаратный GPU
там, где это предусмотрено.

Программный renderer в отдельных
приложениях требует диагностики,
но не всегда означает поломку
всего графического окружения.

---

## 58. Performance Baseline

Перед установкой Caelestia
необходимо измерить самостоятельную
графическую сессию Hyprland.

```bash
free -h
swapon --show
zramctl
```

```bash
ps -eo pid,comm,%cpu,%mem \
    --sort=-%mem | head -n 20
```

```bash
sensors
```

```bash
systemctl --user --failed
```

Результаты фиксируются
при одинаковых условиях тестирования.

---

## 59. Benchmark Matrix

| Metric | Minimal Arch | Hyprland | Caelestia |
| :--- | :--- | :--- | :--- |
| Idle RAM | Pending | Pending | Pending |
| Available RAM | Pending | Pending | Pending |
| Swap usage | Pending | Pending | Pending |
| Idle CPU | Pending | Pending | Pending |
| Idle GPU | Pending | Pending | Pending |
| CPU temperature | Pending | Pending | Pending |
| Screen sharing | N/A | Pending | Pending |
| External display | N/A | Pending | Pending |
| Video playback | N/A | Pending | Pending |

Результаты не заполняются
предполагаемыми значениями.

Необходимо получить реальные измерения
после установки.

---

## 60. Troubleshooting — Hyprland Does Not Start

Проверяем:

```bash
Hyprland --version
```

```bash
ls -l /dev/dri/
```

```bash
loginctl session-status
```

```bash
sudo journalctl -b -k | grep -Ei \
    'i915|drm|gpu|firmware'
```

Проверяем конфигурационный файл:

```bash
luac -p ~/.config/hypr/hyprland.lua
```

Изучаем сообщения запуска.

Не следует сразу заменять драйвер,
переустанавливать Arch Linux
или добавлять параметры ядра.

---

## 61. Troubleshooting — Configuration Error

В работающей сессии:

```bash
hyprctl configerrors
```

Проверяем Lua:

```bash
luac -p ~/.config/hypr/hyprland.lua
```

Возможные причины:

- Lua syntax error.
- Unsupported configuration option.
- Outdated dispatcher syntax.
- Missing module.
- Incompatible Hyprland version.
- Conflicting configuration.

Исправляем одну ошибку за раз.

После изменения:

```bash
hyprctl reload
hyprctl configerrors
```

---

## 62. Troubleshooting — Black Screen

Проверяем возможность перехода в TTY:

```text
Ctrl + Alt + F2
```

После входа:

```bash
journalctl --user -b -p err
```

```bash
sudo journalctl -b -k -p warning
```

Проверяем конфигурацию мониторов
и журнал графического драйвера.

При необходимости восстанавливаем
проверенную резервную конфигурацию.

Не удаляем всю директорию
пользовательских настроек.

---

## 63. Troubleshooting — Missing Authentication Dialog

Проверяем агент Polkit:

```bash
systemctl --user status hyprpolkitagent.service
```

Проверяем журнал:

```bash
journalctl --user -b \
    -u hyprpolkitagent.service
```

Если агент установлен,
но не работает:

```bash
systemctl --user start hyprpolkitagent.service
```

Не отключаем системные механизмы
авторизации для обхода ошибки.

---

## 64. Troubleshooting — Screen Sharing Failure

Проверяем:

```bash
systemctl --user status \
    xdg-desktop-portal \
    xdg-desktop-portal-hyprland \
    pipewire \
    wireplumber
```

Проверяем окружение:

```bash
systemctl --user show-environment | grep -E \
    'WAYLAND_DISPLAY|XDG_CURRENT_DESKTOP'
```

Изучаем журнал:

```bash
journalctl --user -b \
    -u xdg-desktop-portal-hyprland
```

После исправления конфигурации
может потребоваться повторный вход
в графическую сессию.

---

## 65. Troubleshooting — High Resource Usage

Проверяем процессы:

```bash
btop
```

Проверяем память:

```bash
free -h
swapon --show
```

Проверяем GPU:

```bash
sudo intel_gpu_top
```

Возможные причины:

- Программный рендеринг.
- Несколько desktop panels.
- Несколько wallpaper services.
- Тяжёлые визуальные эффекты.
- Большое количество приложений.
- Ошибки фоновых процессов.

Не следует отключать критические
системные службы ради уменьшения
потребления оперативной памяти.

---

## 66. Troubleshooting — External Monitor

Проверяем:

```bash
hyprctl monitors all
```

```bash
grep -H . /sys/class/drm/card*-*/status
```

Учитываем:

- Физическое подключение.
- Выбранный вход монитора.
- Поддерживаемое разрешение.
- Частоту обновления.
- Масштабирование.
- Mirror configuration.

Не отключаем внутренний экран,
пока внешний не подтверждён
как работоспособный.

---

## 67. Troubleshooting — Touch Input

Проверяем:

```bash
lsusb
hyprctl devices
```

Дополнительная диагностика:

```bash
sudo libinput list-devices
```

Проверяем события в приложении:

```bash
wev
```

Возможные причины:

- Не подключён USB-кабель.
- Устройство определяется как мышь.
- Неверное сопоставление дисплея.
- Ошибки браузера.
- Отсутствие поддержки жестов
  в самом приложении.

Сначала проверяется ввод,
затем конфигурация композитора,
затем приложение.

---

## 68. Standalone Package Summary

### Core

```text
hyprland
xorg-xwayland
foot
kitty
```

### Desktop integration

```text
xdg-desktop-portal
xdg-desktop-portal-hyprland
xdg-desktop-portal-gtk
hyprpolkitagent
polkit
```

### Audio and screen sharing

```text
pipewire
pipewire-audio
pipewire-pulse
wireplumber
```

### User applications

```text
firefox
thunar
tumbler
gvfs
fuzzel
```

### Utilities

```text
wl-clipboard
grim
slurp
brightnessctl
jq
wev
```

### Security and idle

```text
hyprlock
hypridle
```

### Optional standalone desktop

```text
mako
waybar
hyprpaper
cliphist
```

### Optional session management

```text
uwsm
```

---

## 69. Combined Package Installation

После проверки официальных репозиториев
можно установить основной набор:

```bash
sudo pacman -S --needed \
    hyprland \
    xorg-xwayland \
    foot \
    kitty \
    polkit \
    hyprpolkitagent \
    xdg-desktop-portal \
    xdg-desktop-portal-hyprland \
    xdg-desktop-portal-gtk \
    pipewire \
    pipewire-audio \
    pipewire-pulse \
    wireplumber \
    firefox \
    thunar \
    tumbler \
    gvfs \
    fuzzel \
    wl-clipboard \
    grim \
    slurp \
    brightnessctl \
    hyprlock \
    hypridle \
    jq \
    wev
```

Дополнительные панели, обои
и notification daemons устанавливаются
только при необходимости.

Не следует автоматически
устанавливать все компоненты
экосистемы Hyprland.

---

## 70. Caelestia Integration Policy

Перед установкой Caelestia
необходимо определить совместимость
следующих компонентов:

| Component | Verification |
| :--- | :--- |
| Hyprland | Version and Lua compatibility |
| Quickshell | Supported version |
| Caelestia Shell | Supported version |
| Caelestia CLI | Required interfaces |
| Qt | Runtime compatibility |
| Portals | Screen sharing |
| Lock screen | Ownership and startup |
| Notifications | Single primary daemon |
| Wallpaper | Single primary manager |
| Keybindings | No conflicts |

Caelestia не должна устанавливаться
поверх непроверенной конфигурации
без резервной копии.

---

## 71. Configuration Ownership

В финальном окружении необходимо
чётко определить ответственность
каждого компонента.

| Function | Intended owner |
| :--- | :--- |
| Windows | Hyprland |
| Workspaces | Hyprland |
| Display configuration | Hyprland |
| Desktop interface | Caelestia |
| QML runtime | Quickshell |
| Network | NetworkManager |
| Audio | PipeWire |
| Audio session | WirePlumber |
| Authentication | Polkit agent |
| Portals | XDG Desktop Portal |
| Power profiles | Dedicated power service |

Ответственность за уведомления,
обои, блокировку и idle необходимо
сверить с конкретной версией Caelestia.

Не запускаем дублирующие компоненты
без обоснованной необходимости.

---

## 72. Configuration Backup

Перед переходом к Caelestia
сохраняем автономную конфигурацию.

```bash
mkdir -p ~/system-backup/hyprland-standalone
```

```bash
cp -a ~/.config/hypr/. \
    ~/system-backup/hyprland-standalone/
```

Сохраняем информацию о версии:

```bash
Hyprland --version > \
    ~/system-backup/hyprland-version.txt
```

Сохраняем список пакетов:

```bash
pacman -Qqe > \
    ~/system-backup/hyprland-packages.txt
```

Копия предназначена для локального
восстановления.

Не публикуйте пользовательские
конфигурации без проверки
на приватные сведения.

---

## 73. Recovery Strategy

При проблемах с Caelestia
пользователь должен иметь возможность
вернуться к самостоятельному Hyprland.

Минимальный набор восстановления:

- TTY access.
- Working Hyprland configuration.
- Foot terminal.
- Text editor.
- NetworkManager.
- Official package repositories.
- Configuration backup.

Перед установкой Caelestia
необходимо подтвердить запуск
самостоятельной конфигурации.

Резервная конфигурация не должна
зависеть от работоспособности
самого Caelestia Shell.

---

## 74. Repository Configuration Architecture

В дальнейшем проверенные примеры
будут размещены в репозитории:

```text
configs/
├── hyprland/
│   ├── hyprland.lua
│   ├── modules/
│   ├── hyprlock.conf
│   └── hypridle.conf
├── caelestia/
├── fish/
├── foot/
├── kitty/
└── system/
```

Публикуемые конфигурации
должны содержать:

- Описание совместимости.
- Необходимые зависимости.
- Инструкцию установки.
- Инструкцию восстановления.
- Понятные комментарии.
- Отсутствие личных данных.

Файлы не считаются готовыми
до проверки в реальной сессии.

---

## 75. Desktop Acceptance Criteria

| Component | Requirement |
| :--- | :--- |
| Hyprland | Starts successfully |
| Lua configuration | No config errors |
| Internal display | Operational |
| Keyboard | Operational |
| Touchpad | Operational |
| Workspaces | Operational |
| Terminal | Operational |
| Application launcher | Operational |
| Hardware acceleration | Verified |
| XWayland | Verified |
| Clipboard | Operational |
| Screenshots | Operational |
| Polkit | Operational |
| Screen sharing | Verified |
| Lock screen | Verified |
| External display | Tested if available |
| Interactive whiteboard | Tested if available |
| Recovery configuration | Saved |

---

## 76. Final Checklist

### Installation

- [ ] Official Hyprland package installed.
- [ ] Hyprland version recorded.
- [ ] Wayland components installed.
- [ ] XWayland installed.
- [ ] Required portals installed.
- [ ] PipeWire available.
- [ ] Polkit agent available.

### Configuration

- [ ] Lua configuration created.
- [ ] Lua syntax verified.
- [ ] Runtime configuration verified.
- [ ] No configuration errors.
- [ ] Keyboard shortcuts tested.
- [ ] Workspaces tested.
- [ ] Touchpad tested.

### Display

- [ ] Internal display verified.
- [ ] External monitor detected if available.
- [ ] Extended desktop tested.
- [ ] Mirror mode tested.
- [ ] Presentation navigation tested.
- [ ] Interactive input tested if available.

### Desktop

- [ ] Terminal operational.
- [ ] Browser operational.
- [ ] File manager operational.
- [ ] Launcher operational.
- [ ] Clipboard operational.
- [ ] Screenshots operational.
- [ ] Screen sharing operational.
- [ ] Lock screen operational.

### Performance

- [ ] Hardware acceleration verified.
- [ ] RAM baseline recorded.
- [ ] GPU baseline recorded.
- [ ] CPU temperature recorded.
- [ ] User services reviewed.

### Recovery

- [ ] Standalone configuration backed up.
- [ ] TTY access verified.
- [ ] Recovery terminal available.
- [ ] Caelestia compatibility checked.

---

## 77. Next Stage

После завершения самостоятельной
графической инфраструктуры
переходим к главе:

[08 — Caelestia Shell](08-caelestia.md)

```text
Arch Linux
    |
Intel Graphics Stack
    |
Hyprland
    |
Quickshell
    |
Caelestia Shell
    |
Complete Desktop Experience
```

Следующий этап предусматривает:

- Проверку upstream Caelestia.
- Проверку совместимости Hyprland.
- Установку Quickshell.
- Установку Caelestia CLI.
- Установку Shell.
- Настройку интеграции.
- Проверку пользовательских сервисов.
- Устранение конфликтов.
- Настройку оформления.
- Измерение производительности.

---

## 78. Official References

- [Hyprland Website](https://hypr.land/)
- [Hyprland Wiki](https://wiki.hypr.land/)
- [Hyprland 0.57 Documentation](https://wiki.hypr.land/0.57.0/)
- [Hyprland Installation](https://wiki.hypr.land/getting-started/installation/)
- [Hyprland Master Tutorial](https://wiki.hypr.land/getting-started/master-tutorial/)
- [Hyprland Lua Migration](https://hypr.land/news/26_lua/)
- [Hyprland Configuration Options](https://wiki.hypr.land/0.57.0/configuring/core/config-options/)
- [Hyprland Keybindings](https://wiki.hypr.land/0.57.0/configuring/core/binds/)
- [Hyprland Dispatchers](https://wiki.hypr.land/0.57.0/configuring/core/dispatchers/)
- [Hyprland Monitors](https://wiki.hypr.land/0.57.0/configuring/core/monitors/)
- [Hyprland Systemd Integration](https://wiki.hypr.land/0.57.0/configuring/extra/systemd/)
- [Hyprland UWSM](https://wiki.hypr.land/useful-utilities/uwsm/)
- [ArchWiki — Hyprland](https://wiki.archlinux.org/title/Hyprland)
- [ArchWiki — Wayland](https://wiki.archlinux.org/title/Wayland)
- [ArchWiki — XDG Desktop Portal](https://wiki.archlinux.org/title/XDG_Desktop_Portal)
- [ArchWiki — PipeWire](https://wiki.archlinux.org/title/PipeWire)
- [Arch Linux — Hyprland Package](https://archlinux.org/packages/extra/x86_64/hyprland/)
- [Quickshell](https://quickshell.org/)
- [Caelestia Shell](https://github.com/caelestia-dots/shell)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Hyprland Desktop Architecture · Chapter 07

Native Wayland. Dynamic Workspaces. Modular Desktop.

[← Intel Drivers](06-intel-drivers.md) |
[Main README](../README.md) |
[Next Chapter →](08-caelestia.md)

</div>
