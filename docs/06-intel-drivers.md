
# 06 — Intel Drivers and Hardware Acceleration

> Arch Linux · Hyprland · Caelestia Shell
>
> Intel Tiger Lake Hardware Infrastructure
>
> Target device: Lenovo V15 G2 ITL

[← Post Installation](05-post-install.md) |
[Main README](../README.md) |
[Next: Hyprland →](07-hyprland.md)

---

## 1. Introduction

Данная глава описывает настройку аппаратных
драйверов и графической инфраструктуры
Arch Linux на платформе Intel Tiger Lake.

Основные цели:

- Аппаратное ускорение графики.
- Поддержка OpenGL.
- Поддержка Vulkan.
- Аппаратное декодирование видео.
- Поддержка Wayland.
- Корректная работа встроенного дисплея.
- Поддержка внешних мониторов.
- Диагностика графической подсистемы.
- Подготовка к Hyprland и Caelestia Shell.
- Стабильность и энергоэффективность.

> [!IMPORTANT]
> Команды предназначены для новой установки
> Arch Linux, а не для автоматического изменения
> существующей системы CachyOS.

---

## 2. Hardware Profile

| Component | Specification |
| :--- | :--- |
| Manufacturer | Lenovo |
| Model | V15 G2 ITL |
| Machine Type | 82KB |
| CPU | Intel Core i3-1115G4 |
| Architecture | Tiger Lake |
| CPU Cores | 2 |
| CPU Threads | 4 |
| GPU | Intel UHD Graphics G4 |
| GPU Architecture | Xe-LP / Gen12 |
| GPU PCI ID | 8086:9a78 |
| Current Kernel Driver | i915 |
| RAM | 8 GB |
| Available Physical RAM | Approximately 7.5 GiB |
| Internal Display | 1920x1080 |
| Refresh Rate | Approximately 60 Hz |
| Display Interface | eDP |
| Storage | Samsung NVMe SSD |
| Wireless | Intel AX201 |
| Ethernet | Realtek RTL8111/8168 |

Сведения об оборудовании основаны
на диагностике существующей системы CachyOS.

Работоспособность новой установки Arch Linux
должна быть подтверждена отдельно.

---

## 3. Graphics Stack Architecture

```text
Applications
    |
    +-- OpenGL
    +-- Vulkan
    +-- VA-API
    |
Mesa / Intel Media Driver
    |
EGL / GBM / libdrm
    |
Linux DRM / KMS
    |
i915 Kernel Driver
    |
Intel UHD Graphics G4
```

Графическая подсистема Linux состоит
из нескольких независимых уровней.

Необходимо различать:

- Драйвер ядра.
- Пользовательские графические драйверы.
- Графические API.
- Композитор.
- Графические приложения.

Установка одного компонента
не заменяет остальные уровни.

---

## 4. Graphics Technology Overview

| Technology | Purpose |
| :--- | :--- |
| i915 | Intel kernel graphics driver |
| DRM | Direct Rendering Manager |
| KMS | Kernel Mode Setting |
| Mesa | Userspace graphics implementation |
| Iris | Intel OpenGL driver |
| ANV | Intel Vulkan driver |
| EGL | Graphics context and surface management |
| GBM | Graphics buffer allocation |
| VA-API | Hardware video acceleration |
| Wayland | Display communication protocol |
| Hyprland | Wayland compositor |
| XWayland | X11 application compatibility |
| Quickshell | Qt/QML desktop shell toolkit |

---

## 5. System Preparation

Перед установкой графических компонентов
необходимо завершить предыдущую главу.

### Verify distribution

```bash
cat /etc/os-release
```

### Verify kernel

```bash
uname -r
```

### Verify network

```bash
curl -I https://archlinux.org
```

### Full system update

```bash
sudo pacman -Syu
```

Если обновилось ядро, необходимо
завершить обновление и перезагрузиться
перед дальнейшей диагностикой.

Arch Linux не поддерживает
частичные обновления системы.

---

## 6. Intel GPU Identification

Устанавливаем диагностические инструменты:

```bash
sudo pacman -S --needed pciutils
```

Проверяем графический контроллер:

```bash
lspci -nnk | grep -A 4 -Ei 'VGA|Display|3D'
```

Ожидаемые сведения:

```text
Intel Tiger Lake-LP GT2
UHD Graphics G4
PCI ID: 8086:9a78
Kernel driver in use: i915
```

Формат вывода зависит от версии pciutils
и базы идентификаторов PCI.

---

## 7. Intel Kernel Driver

Драйвер i915 входит в состав ядра Linux.

Для стандартной конфигурации
не требуется установка отдельного
проприетарного драйвера Intel.

### Verify module

```bash
lsmod | grep i915
```

### Verify active driver

```bash
lspci -nnk | grep -A 4 -Ei 'VGA|Display'
```

### Kernel module information

```bash
modinfo i915
```

### Kernel messages

```bash
sudo journalctl -b -k | grep -Ei 'i915|drm'
```

Если драйвер встроен непосредственно
в ядро, он может отсутствовать
в выводе lsmod.

Основным подтверждением является
фактически используемый драйвер.

---

## 8. i915 and Xe Drivers

Современные ядра Linux могут содержать
несколько графических драйверов Intel.

| Driver | Description |
| :--- | :--- |
| i915 | Established Intel graphics driver |
| xe | Newer Intel graphics driver |

На существующей системе CachyOS
используется i915.

Для первоначальной установки Arch Linux
рекомендуется сохранить штатный драйвер,
выбираемый ядром для данного устройства.

Не следует принудительно переключаться
на xe только ради использования
более нового драйвера.

Не добавляйте параметры force_probe
без отдельного анализа совместимости.

---

## 9. Firmware Installation

Современные графические устройства
могут использовать дополнительную прошивку.

### Install firmware

```bash
sudo pacman -S --needed linux-firmware
```

### Verify package

```bash
pacman -Q linux-firmware
```

### Inspect Intel firmware packages

```bash
pacman -Q | grep -E 'linux-firmware|intel-ucode'
```

### Check firmware messages

```bash
sudo journalctl -b -k | grep -Ei 'firmware|guc|huc|dmc'
```

Некоторые сообщения о прошивках
могут относиться к другим устройствам.

Не каждое предупреждение означает
неисправность графической подсистемы.

---

## 10. Intel Microcode

Микрокод процессора отличается
от прошивки графического контроллера.

### Install if missing

```bash
sudo pacman -S --needed intel-ucode
```

### Verify

```bash
pacman -Q intel-ucode
```

```bash
sudo journalctl -b -k | grep -i microcode
```

Микрокод обновляется через
официальные пакеты Arch Linux.

---

## 11. Mesa Installation

Mesa предоставляет реализации
графических API для Linux.

### Install Mesa

```bash
sudo pacman -S --needed mesa
```

### Install diagnostic utilities

```bash
sudo pacman -S --needed mesa-utils
```

### Verify packages

```bash
pacman -Q mesa mesa-utils
```

Для Intel Tiger Lake штатным
драйвером OpenGL является Iris.

Не требуется устанавливать
устаревшие драйверы для старых
поколений Intel GPU.

---

## 12. OpenGL Architecture

OpenGL используется многими приложениями:

- Графические редакторы.
- Игры.
- Среды разработки.
- Qt-приложения.
- Трёхмерные приложения.
- Некоторые браузерные компоненты.

```text
Application
    |
OpenGL / EGL
    |
Mesa Iris
    |
DRM
    |
i915
    |
Intel GPU
```

### OpenGL diagnostics

После запуска графической сессии:

```bash
glxinfo -B
```

Обращаем внимание на:

- OpenGL vendor.
- OpenGL renderer.
- OpenGL version.
- Direct rendering.

В Wayland-сессии glxinfo обычно
проверяет OpenGL через XWayland.

Это не является полной проверкой
нативного Wayland-рендеринга.

### EGL diagnostics

```bash
eglinfo
```

Проверяем доступные платформы
и используемые графические драйверы.

---

## 13. Hardware and Software Rendering

Аппаратный рендеринг использует GPU.

Программный рендеринг выполняет
графические операции преимущественно
на центральном процессоре.

| Renderer | Meaning |
| :--- | :--- |
| Mesa Intel Graphics | Hardware rendering |
| Iris | Intel hardware OpenGL driver |
| llvmpipe | CPU-based software rendering |
| softpipe | CPU-based software rendering |

Если приложение использует llvmpipe
вместо Intel GPU, необходимо проверить
графическую конфигурацию.

На Intel Core i3-1115G4 программный
рендеринг может существенно увеличивать
нагрузку на CPU.

Не следует принудительно отключать
программный рендеринг до диагностики:
он может использоваться как резервный
механизм.

---

## 14. Vulkan Installation

Vulkan представляет собой современный
графический API с низкоуровневым
управлением ресурсами GPU.

Для Intel используется драйвер ANV.

### Install Vulkan components

```bash
sudo pacman -S --needed \
    vulkan-intel \
    vulkan-icd-loader \
    vulkan-tools
```

### Verify packages

```bash
pacman -Q vulkan-intel vulkan-icd-loader vulkan-tools
```

### Vulkan architecture

```text
Application
    |
Vulkan API
    |
Vulkan Loader
    |
Intel ANV Driver
    |
DRM / i915
    |
Intel GPU
```

---

## 15. Vulkan Diagnostics

### Device summary

```bash
vulkaninfo --summary
```

Проверяем:

- Device name.
- Device type.
- Driver name.
- API version.
- Available Vulkan devices.

Ожидается обнаружение Intel GPU.

Наличие программного Vulkan-устройства
наряду с аппаратным не обязательно
означает ошибку.

### Inspect ICD configuration

```bash
ls -lah /usr/share/vulkan/icd.d/
```

Не удаляйте ICD-файлы вручную.

Они управляются пакетным менеджером.

### Optional graphical test

После запуска графической сессии:

```bash
vkcube
```

Успешный запуск демонстрации
подтверждает базовую работоспособность
соответствующего Vulkan-пути.

Он не является полноценным
тестом игровой производительности.

---

## 16. Optional 32-bit Graphics Support

32-битные графические библиотеки
могут потребоваться для:

- Steam.
- Wine.
- Proton.
- Старых 32-битных приложений.

Для обычной работы Hyprland
они не являются обязательными.

При необходимости включите multilib
согласно предыдущей главе.

После включения репозитория:

```bash
sudo pacman -Syu
```

### Install 32-bit graphics libraries

```bash
sudo pacman -S --needed \
    lib32-mesa \
    lib32-vulkan-intel \
    lib32-vulkan-icd-loader
```

### Verify

```bash
pacman -Q lib32-mesa lib32-vulkan-intel
```

Если 32-битные приложения не используются,
данный раздел можно пропустить.

---

## 17. Hardware Video Acceleration

Аппаратное декодирование видео позволяет
передавать поддерживаемые операции
специализированным блокам GPU.

Потенциальные преимущества:

- Снижение нагрузки на CPU.
- Снижение энергопотребления.
- Более плавное воспроизведение.
- Уменьшение нагрева при просмотре видео.

Фактический результат зависит
от приложения, кодека, разрешения,
драйвера и конфигурации.

---

## 18. VA-API Installation

VA-API используется для аппаратного
ускорения обработки видео.

Для Intel Tiger Lake рекомендуется
современный Intel Media Driver.

### Install packages

```bash
sudo pacman -S --needed \
    intel-media-driver \
    libva \
    libva-utils
```

### Verify packages

```bash
pacman -Q intel-media-driver libva libva-utils
```

### Driver architecture

```text
Browser / Media Player
         |
       VA-API
         |
Intel Media Driver (iHD)
         |
       i915
         |
Intel Video Hardware
```

Устаревший libva-intel-driver
не является предпочтительным вариантом
для Tiger Lake.

---

## 19. VA-API Diagnostics

После запуска графической сессии:

```bash
vainfo
```

Для проверки через DRM:

```bash
ls -l /dev/dri/
```

После определения правильного
render-устройства:

```bash
vainfo --display drm --device /dev/dri/renderD128
```

Имя render-устройства может отличаться.

### Expected driver

```text
Intel iHD driver
```

### Inspect available profiles

Вывод vainfo показывает:

- Поддерживаемые кодеки.
- Профили кодеков.
- Возможности декодирования.
- Возможности кодирования.

Поддержку конкретного кодека
необходимо подтверждать
фактическим выводом vainfo.

---

## 20. Video Codec Compatibility

Intel Tiger Lake может поддерживать
аппаратную обработку распространённых
видеоформатов.

| Codec | Verification |
| :--- | :--- |
| H.264 | Check vainfo |
| HEVC / H.265 | Check vainfo |
| VP9 | Check vainfo |
| AV1 | Check vainfo |
| MPEG-2 | Check vainfo |
| JPEG | Check vainfo |

Поддержка декодирования не означает
автоматическую поддержку кодирования.

Поддерживаемые профили, битность
и ограничения зависят от оборудования
и версии драйвера.

---

## 21. Media Player Verification

Для тестирования можно использовать mpv.

### Install

```bash
sudo pacman -S --needed mpv
```

### Hardware decoding test

В графической сессии:

```bash
mpv --hwdec=auto "/path/to/video.mp4"
```

Замените путь на существующий видеофайл.

Проверяем сообщения mpv.

При необходимости:

```bash
mpv --hwdec=auto --msg-level=vd=debug "/path/to/video.mp4"
```

### Comparison

Для диагностического сравнения:

```bash
mpv --hwdec=no "/path/to/video.mp4"
```

Сравниваем:

- CPU usage.
- GPU video engine usage.
- Dropped frames.
- Playback stability.

Используйте одинаковый видеофайл
и одинаковые условия тестирования.

---

## 22. Firefox Hardware Acceleration

Firefox может использовать
аппаратное ускорение графики
и декодирования видео.

После установки Firefox
и запуска Wayland-сессии
откройте страницу:

```text
about:support
```

Проверяем раздел Graphics:

- Window Protocol.
- Compositing.
- GPU information.
- Hardware video decoding.
- Graphics feature status.

Не следует принудительно включать
экспериментальные параметры
без подтверждённой необходимости.

Наличие VA-API в системе
не гарантирует его использование
каждым браузером и видеосервисом.

---

## 23. DRM and KMS

DRM управляет доступом
к графическим устройствам Linux.

KMS отвечает за настройку
режимов отображения через ядро.

### Inspect graphics devices

```bash
ls -lah /dev/dri/
```

Возможный результат:

```text
/dev/dri/
├── card0
└── renderD128
```

Номера устройств могут отличаться.

### Inspect DRM connectors

```bash
ls -lah /sys/class/drm/
```

### Inspect connector status

```bash
grep -H . /sys/class/drm/card*-*/status
```

В зависимости от оборудования
могут присутствовать:

- eDP.
- HDMI.
- DisplayPort.
- Virtual connectors.

---

## 24. Device Permissions

Доступ к графическим устройствам
обычно управляется через:

- systemd-logind.
- udev.
- Session permissions.
- Device ACLs.

### Check user session

```bash
loginctl session-status
```

### Check device permissions

```bash
ls -l /dev/dri/
```

### Check user groups

```bash
id
```

Не используйте chmod 777
для графических устройств.

Не добавляйте пользователя
во все системные группы.

При проблемах с доступом необходимо
сначала проверить тип и состояние сессии.

---

## 25. Wayland Infrastructure

Wayland является целевым протоколом
графической сессии.

### Install base components

```bash
sudo pacman -S --needed \
    wayland \
    wayland-protocols \
    libdrm \
    xorg-xwayland \
    qt6-wayland
```

Некоторые компоненты могут
устанавливаться автоматически
как зависимости Hyprland.

### Architecture

```text
Native Wayland Applications
             |
         Wayland
             |
          Hyprland
             |
         DRM / KMS
             |
          Intel GPU
```

---

## 26. XWayland Compatibility

XWayland обеспечивает возможность
запуска многих X11-приложений
внутри Wayland-сессии.

```text
Legacy X11 Application
          |
       XWayland
          |
       Hyprland
          |
       DRM / KMS
          |
       Intel GPU
```

### Verify package

```bash
pacman -Q xorg-xwayland
```

### Check process

После запуска соответствующих приложений:

```bash
pgrep -a Xwayland
```

Наличие XWayland не означает,
что вся система работает через X11.

---

## 27. Xorg Intel Driver

Пакет xf86-video-intel предназначен
для определённых конфигураций Xorg.

Для современного Wayland-окружения
на Intel Tiger Lake он обычно
не требуется.

Целевая конфигурация использует:

- i915.
- Mesa.
- DRM.
- Wayland.
- XWayland при необходимости.

Не устанавливайте дополнительные
Xorg-драйверы без конкретной причины.

---

## 28. Graphics Environment Variables

Для первоначальной конфигурации
рекомендуется использовать
автоматический выбор драйверов.

Не устанавливайте глобально
без подтверждённой необходимости:

```text
MESA_LOADER_DRIVER_OVERRIDE
LIBGL_ALWAYS_SOFTWARE
LIBVA_DRIVER_NAME
VK_DRIVER_FILES
VK_ICD_FILENAMES
```

Принудительные значения могут:

- Нарушить автоматический выбор GPU.
- Вызвать программный рендеринг.
- Создать проблемы с Vulkan.
- Нарушить работу отдельных приложений.

Для диагностики предпочтительнее
временные переменные окружения,
действующие только на одну команду.

---

## 29. Internal Display Configuration

На существующей системе обнаружен
встроенный дисплей:

| Parameter | Value |
| :--- | :--- |
| Connector | eDP-1 |
| Resolution | 1920x1080 |
| Refresh Rate | Approximately 60 Hz |
| Scale | 1.0 |
| Physical Size | Approximately 340x190 mm |

HDR и VRR не были активны
в диагностированной конфигурации.

Это не является полной проверкой
аппаратных возможностей дисплея.

После установки Hyprland
проверяем фактические параметры:

```bash
hyprctl monitors
```

Настройка разрешения, масштабирования
и расположения мониторов будет
описана в главе Hyprland.

---

## 30. External Display Support

Внешние дисплеи могут использоваться для:

- Учебных презентаций.
- Интерактивных досок.
- Проекторов.
- Дополнительных рабочих пространств.
- Расширенного рабочего стола.

### Verify connectors

```bash
grep -H . /sys/class/drm/card*-*/status
```

После запуска Hyprland:

```bash
hyprctl monitors all
```

### Test scenarios

- Internal display only.
- External display connected.
- Extended desktop.
- Mirrored desktop.
- External display disconnected.
- Return to internal display.

Фактические режимы зависят
от возможностей оборудования
и подключённого дисплея.

Не используйте заранее заданные
имена внешних мониторов
без проверки.

---

## 31. Intel GPU Monitoring

Для мониторинга Intel GPU
можно использовать intel-gpu-tools.

### Installation

```bash
sudo pacman -S --needed intel-gpu-tools
```

### List available GPU devices

```bash
intel_gpu_top -L
```

### Live monitoring

```bash
sudo intel_gpu_top
```

В зависимости от драйвера
и версии инструмента могут
отображаться:

- Render engine.
- Video engine.
- Video enhancement.
- Blitter engine.
- GPU frequency.
- GPU power information.

Набор доступных метрик
зависит от оборудования.

---

## 32. GPU and Shared Memory

Intel UHD Graphics G4 является
интегрированным GPU.

Графическая подсистема использует
системную оперативную память.

Это особенно важно для ноутбука
с 8 ГБ RAM.

### Monitoring

```bash
free -h
```

```bash
swapon --show
```

```bash
zramctl
```

### Recommendations

- Не запускать лишние тяжёлые приложения.
- Контролировать потребление памяти.
- Избегать чрезмерно тяжёлых эффектов.
- Использовать аппаратное декодирование.
- Проверять фактическую производительность.

Не следует пытаться искусственно
увеличивать объём VRAM через
непроверенные параметры ядра.

---

## 33. CPU Frequency Diagnostics

Целевой процессор поддерживает
динамическое изменение частоты.

### CPU information

```bash
lscpu
```

### Scaling driver

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
```

### Scaling governor

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

### Available governors

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
```

Некоторые файлы могут отсутствовать
в зависимости от используемого драйвера.

Настройка энергопотребления
будет выполнена в отдельной главе.

---

## 34. Temperature Monitoring

### Install sensors

```bash
sudo pacman -S --needed lm_sensors
```

### Read sensors

```bash
sensors
```

Проверяем температуру:

- CPU package.
- CPU cores.
- NVMe SSD, если доступно.
- Других обнаруженных компонентов.

Не отключайте температурную защиту.

Не изменяйте ограничения мощности
без отдельной проверки стабильности.

---

## 35. Intel Graphics Power Management

Драйвер i915 поддерживает
механизмы управления питанием.

В зависимости от оборудования
могут использоваться:

- Runtime power management.
- RC6.
- Panel Self Refresh.
- Framebuffer compression.
- Dynamic frequency scaling.
- Display power saving.

Для первоначальной конфигурации
рекомендуются штатные настройки ядра.

Не следует массово добавлять
параметры i915 из старых гайдов.

Доступность и значения параметров
могут меняться между версиями ядра.

---

## 36. Kernel Parameters

### Inspect current parameters

```bash
cat /proc/cmdline
```

### Inspect available i915 parameters

```bash
modinfo -p i915
```

### Inspect loaded module configuration

```bash
ls /sys/module/i915/parameters/
```

На данном этапе не требуется
добавлять специальные параметры
графического драйвера.

При возникновении ошибки необходимо:

1. Определить симптомы.
2. Проверить системные журналы.
3. Проверить документацию драйвера.
4. Проверить альтернативное ядро.
5. Изменять только один параметр.
6. Сравнивать результаты.
7. Иметь возможность отменить изменение.

Не используйте nomodeset
как постоянную настройку Hyprland.

Он может препятствовать
нормальной работе DRM/KMS.

---

## 37. Initramfs Verification

Для загрузки системы необходимо,
чтобы initramfs обеспечивал доступ
к корневому накопителю.

### Inspect configuration

```bash
cat /etc/mkinitcpio.conf
```

Если система использует mkinitcpio,
проверяем содержимое образов:

```bash
lsinitcpio /boot/initramfs-linux.img
```

```bash
lsinitcpio /boot/initramfs-linux-lts.img
```

Проверяем наличие необходимых
компонентов хранения и графики
с учётом используемой конфигурации.

Не добавляйте модули вручную,
если автоматическая конфигурация
работает корректно.

При изменении конфигурации mkinitcpio
может потребоваться пересборка:

```bash
sudo mkinitcpio -P
```

Выполняйте её только после проверки
конфигурации и точек монтирования.

Для других генераторов initramfs
процедура будет отличаться.

---

## 38. Intel VMD and NVMe

На целевом устройстве используется
Intel VMD и NVMe-накопитель.

### Verify controllers

```bash
lspci -nnk | grep -A 4 -Ei 'Volume Management|Non-Volatile'
```

### Verify modules

```bash
lsmod | grep -E 'vmd|nvme'
```

### Verify storage

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### NVMe diagnostics

```bash
sudo nvme list
```

### Kernel messages

```bash
sudo journalctl -b -k | grep -Ei 'vmd|nvme'
```

Не изменяйте режим Intel VMD
в BIOS без необходимости.

---

## 39. Intel Wireless Driver

Целевой беспроводной контроллер:

```text
Intel Wi-Fi 6 AX201
PCI ID: 8086:a0f0
Driver: iwlwifi
```

### Verify driver

```bash
lspci -nnk | grep -A 4 -i 'Network controller'
```

### Verify module

```bash
lsmod | grep iwlwifi
```

### Verify firmware messages

```bash
sudo journalctl -b -k | grep -i iwlwifi
```

### Verify interfaces

```bash
nmcli device status
```

Отдельная установка проприетарного
Wi-Fi-драйвера обычно не требуется.

Подробная настройка сети
будет выполнена в главе Audio and Network.

---

## 40. Realtek Ethernet Driver

Целевой контроллер:

```text
Realtek RTL8111/8168/8211/8411
PCI ID: 10ec:8168
Current driver: r8169
```

### Verify driver

```bash
lspci -nnk | grep -A 4 -i Ethernet
```

### Verify interfaces

```bash
ip link
```

### Verify network state

```bash
nmcli device status
```

Если штатный r8169 работает корректно,
заменять его внешним драйвером
не требуется.

---

## 41. Intel Audio Firmware

Целевой аудиоконтроллер:

```text
Intel Tiger Lake-LP HD Audio
PCI ID: 8086:a0c8
```

В существующей системе используется
драйвер семейства Intel SOF.

### Install firmware and profiles

```bash
sudo pacman -S --needed \
    sof-firmware \
    alsa-ucm-conf \
    alsa-utils
```

### Verify controller

```bash
lspci -nnk | grep -A 4 -i audio
```

### Verify ALSA devices

```bash
aplay -l
arecord -l
```

### Inspect kernel messages

```bash
sudo journalctl -b -k | grep -Ei 'sof|snd|audio'
```

PipeWire и WirePlumber будут
настроены в отдельной главе.

---

## 42. Bluetooth Hardware

Наличие и работоспособность
Bluetooth необходимо подтвердить.

### USB devices

```bash
lsusb
```

### Radio devices

```bash
rfkill list
```

### Kernel messages

```bash
sudo journalctl -b -k | grep -i bluetooth
```

Не следует считать Bluetooth
работоспособным только на основании
модели беспроводного контроллера.

---

## 43. Required Package Summary

### Core graphics

```text
mesa
vulkan-intel
vulkan-icd-loader
libdrm
```

### Video acceleration

```text
intel-media-driver
libva
```

### Wayland

```text
wayland
wayland-protocols
xorg-xwayland
qt6-wayland
```

### Firmware

```text
linux-firmware
intel-ucode
sof-firmware
alsa-ucm-conf
```

### Diagnostics

```text
pciutils
usbutils
mesa-utils
vulkan-tools
libva-utils
intel-gpu-tools
lm_sensors
nvme-cli
```

### Optional 32-bit support

```text
lib32-mesa
lib32-vulkan-intel
lib32-vulkan-icd-loader
```

Доступность пакетов необходимо
проверять в актуальных репозиториях.

---

## 44. Combined Installation

После полного обновления системы
можно установить основной набор
графических компонентов:

```bash
sudo pacman -S --needed \
    mesa \
    mesa-utils \
    vulkan-intel \
    vulkan-icd-loader \
    vulkan-tools \
    intel-media-driver \
    libva \
    libva-utils \
    libdrm \
    wayland \
    wayland-protocols \
    xorg-xwayland \
    qt6-wayland \
    linux-firmware \
    intel-ucode \
    sof-firmware \
    alsa-ucm-conf \
    alsa-utils \
    intel-gpu-tools \
    pciutils \
    usbutils \
    lm_sensors \
    nvme-cli
```

32-битные компоненты устанавливаются
отдельно при необходимости.

Данная команда не устанавливает
Hyprland или Caelestia Shell.

---

## 45. Pre-desktop Verification

До установки Hyprland можно проверить:

```bash
lspci -nnk
```

```bash
ls -l /dev/dri/
```

```bash
vulkaninfo --summary
```

```bash
free -h
```

```bash
sensors
```

```bash
systemctl --failed
```

```bash
sudo journalctl -b -k -p warning
```

VA-API также можно проверить
через доступное DRM render-устройство.

Тесты, требующие графической сессии,
необходимо отложить до установки
и запуска Hyprland.

---

## 46. Post-desktop Verification

После установки Hyprland проверяем:

### Session type

```bash
printenv XDG_SESSION_TYPE
```

### Monitors

```bash
hyprctl monitors
```

### OpenGL through XWayland

```bash
glxinfo -B
```

### EGL

```bash
eglinfo
```

### Vulkan

```bash
vulkaninfo --summary
```

### Video acceleration

```bash
vainfo
```

### GPU utilization

```bash
sudo intel_gpu_top
```

Результаты необходимо сохранить
для последующего сравнения
с конфигурацией Caelestia Shell.

---

## 47. Performance Testing Methodology

Для объективной оценки производительности
необходимо использовать одинаковые
условия тестирования.

### Record test environment

- Kernel version.
- Mesa version.
- Vulkan driver version.
- Hyprland version.
- Screen resolution.
- Refresh rate.
- Power profile.
- Background applications.
- Available RAM.
- Power source.

### Test stages

```text
Stage A
Minimal Arch Linux

Stage B
Arch Linux + Graphics Stack

Stage C
Arch Linux + Hyprland

Stage D
Arch Linux + Hyprland + Caelestia

Stage E
Complete Development Environment
```

Каждый этап измеряется отдельно.

Не следует сравнивать результаты,
полученные в существенно разных условиях.

---

## 48. Performance Metrics

| Metric | Unit |
| :--- | :--- |
| Idle CPU usage | Percent |
| Idle GPU usage | Percent |
| Available RAM | MiB |
| Swap usage | MiB |
| CPU temperature | Celsius |
| GPU frequency | MHz |
| Boot time | Seconds |
| Video dropped frames | Count |
| Frame time | Milliseconds |
| Power consumption | Watts, if available |

Для измерений рекомендуется
использовать несколько повторений.

Отдельные мгновенные значения
не всегда отражают реальную
производительность системы.

---

## 49. Baseline Results

| Test | Result |
| :--- | :--- |
| i915 detection | Pending |
| Mesa installation | Pending |
| Hardware OpenGL | Pending |
| Vulkan detection | Pending |
| VA-API detection | Pending |
| Video decoding | Pending |
| Internal display | Pending |
| External display | Pending |
| GPU idle usage | Pending |
| CPU temperature | Pending |
| RAM consumption | Pending |
| LTS compatibility | Pending |

Результаты новой системы Arch Linux
пока не измерены.

Необходимо заполнить таблицу
после фактической установки.

---

## 50. Troubleshooting — GPU Not Detected

Проверяем PCI-устройства:

```bash
lspci -nnk
```

Проверяем графические модули:

```bash
lsmod | grep -E 'i915|xe'
```

Проверяем журналы:

```bash
sudo journalctl -b -k | grep -Ei 'i915|xe|drm|firmware'
```

Проверяем:

- Kernel version.
- Firmware packages.
- Boot parameters.
- DRM device availability.

Не устанавливайте случайные
сторонние драйверы Intel.

---

## 51. Troubleshooting — Software Rendering

Если обнаружен llvmpipe:

```bash
glxinfo -B
```

```bash
ls -l /dev/dri/
```

```bash
pacman -Q mesa
```

```bash
loginctl session-status
```

Проверяем переменные окружения:

```bash
printenv | grep -E 'MESA|LIBGL|EGL|DRI'
```

Возможные причины:

- GPU недоступен приложению.
- Проблемы с правами сессии.
- Некорректные переменные окружения.
- Ошибки драйвера.
- Запуск в удалённой сессии.
- Особенности контейнера.

Не удаляйте Mesa без диагностики.

---

## 52. Troubleshooting — Vulkan Failure

### Verify packages

```bash
pacman -Q vulkan-intel vulkan-icd-loader
```

### Verify ICD files

```bash
ls -lah /usr/share/vulkan/icd.d/
```

### Verify devices

```bash
vulkaninfo --summary
```

### Inspect environment

```bash
printenv | grep -E 'VK_|VULKAN'
```

Для 32-битных приложений отдельно
проверяем соответствующие библиотеки.

Не заменяйте Intel Vulkan Driver
драйверами других производителей.

---

## 53. Troubleshooting — VA-API Failure

Проверяем пакеты:

```bash
pacman -Q intel-media-driver libva libva-utils
```

Проверяем устройства:

```bash
ls -l /dev/dri/
```

Проверяем доступные профили:

```bash
vainfo
```

Для временной диагностики
можно явно указать iHD:

```bash
env LIBVA_DRIVER_NAME=iHD vainfo
```

Если это помогает, необходимо
выяснить причину неправильного
автоматического выбора драйвера.

Не устанавливайте переменную
глобально без необходимости.

---

## 54. Troubleshooting — Black Screen

При появлении чёрного экрана
после запуска графического окружения
проверяем доступность TTY.

```text
Ctrl + Alt + F2
```

После входа:

```bash
sudo journalctl -b -k | grep -Ei 'drm|i915|gpu|firmware'
```

```bash
journalctl --user -b -p err
```

Проверяем:

- Display configuration.
- Hyprland configuration.
- Kernel version.
- Graphics driver.
- Firmware.
- Session permissions.

При необходимости тестируем
альтернативное LTS-ядро.

Не форматируйте систему
из-за ошибки графической сессии.

---

## 55. Troubleshooting — External Monitor

Проверяем физическое подключение.

```bash
grep -H . /sys/class/drm/card*-*/status
```

Внутри Hyprland:

```bash
hyprctl monitors all
```

Проверяем:

- Кабель.
- Вход внешнего дисплея.
- Поддерживаемые разрешения.
- Частоту обновления.
- Конфигурацию мониторов.

Не устанавливайте произвольные
режимы отображения без проверки
поддержки монитором.

---

## 56. Graphics Optimization Principles

Для Intel Core i3-1115G4
и 8 ГБ RAM рекомендуется
поэтапная оптимизация.

### Priority order

1. Correct hardware acceleration.
2. Stable graphics drivers.
3. Stable compositor.
4. Efficient memory usage.
5. Hardware video decoding.
6. Appropriate power management.
7. Visual effects optimization.

Не следует начинать оптимизацию
с экспериментальных параметров ядра.

Сначала необходимо получить
стабильную базовую конфигурацию.

---

## 57. Configuration Policy

Для первоначальной установки
придерживаемся следующих принципов:

- Official kernel packages.
- Official Mesa packages.
- Official Intel firmware.
- Automatic driver selection.
- No experimental GPU overrides.
- No unnecessary legacy drivers.
- No unsafe permission changes.
- No unsupported kernel patches.
- No unnecessary BIOS modifications.

Каждое изменение должно иметь:

- Обоснование.
- Ожидаемый результат.
- Способ проверки.
- Способ отмены.

---

## 58. Hardware Acceptance Criteria

| Component | Requirement |
| :--- | :--- |
| Intel GPU | Detected |
| Kernel driver | Operational |
| DRM devices | Available |
| Mesa | Installed |
| OpenGL | Hardware rendering |
| Vulkan | Intel device available |
| VA-API | Supported profiles available |
| Internal display | Operational |
| External display | Tested if available |
| Intel microcode | Installed |
| NVMe | Operational |
| Intel Wi-Fi | Operational |
| Ethernet | Operational |
| Audio firmware | Installed |
| Primary kernel | Operational |
| LTS kernel | Operational |

Графические критерии необходимо
подтвердить после запуска Hyprland.

---

## 59. Final Checklist

### Kernel and firmware

- [ ] Intel GPU detected.
- [ ] Active kernel driver identified.
- [ ] Firmware packages installed.
- [ ] Intel microcode verified.
- [ ] Kernel graphics messages reviewed.

### Graphics

- [ ] Mesa installed.
- [ ] DRM devices available.
- [ ] OpenGL hardware rendering verified.
- [ ] Vulkan device detected.
- [ ] VA-API verified.
- [ ] Software rendering issues excluded.

### Display

- [ ] Internal display verified.
- [ ] Resolution verified.
- [ ] Refresh rate verified.
- [ ] External display tested if available.

### Hardware

- [ ] NVMe detected.
- [ ] Intel VMD verified.
- [ ] Intel AX201 verified.
- [ ] Realtek Ethernet verified.
- [ ] Audio firmware verified.

### Performance

- [ ] CPU temperature recorded.
- [ ] Memory baseline recorded.
- [ ] GPU utilization recorded.
- [ ] Hardware video decoding tested.
- [ ] Primary and LTS kernels tested.

---

## 60. Next Stage

После подготовки графической
инфраструктуры переходим к Hyprland.

[07 — Hyprland](07-hyprland.md)

```text
Intel Tiger Lake
       |
Linux Kernel
       |
i915 / DRM / KMS
       |
Mesa / Vulkan / VA-API
       |
Wayland
       |
Hyprland
       |
Quickshell
       |
Caelestia Shell
```

Следующая глава будет посвящена
установке композитора, пользовательской
сессии, порталам, мониторам, вводу,
горячим клавишам и конфигурации
рабочего окружения.

---

## 61. Official References

- [ArchWiki — Intel Graphics](https://wiki.archlinux.org/title/Intel_graphics)
- [ArchWiki — Hardware Video Acceleration](https://wiki.archlinux.org/title/Hardware_video_acceleration)
- [ArchWiki — Vulkan](https://wiki.archlinux.org/title/Vulkan)
- [ArchWiki — Wayland](https://wiki.archlinux.org/title/Wayland)
- [ArchWiki — Microcode](https://wiki.archlinux.org/title/Microcode)
- [ArchWiki — Kernel Parameters](https://wiki.archlinux.org/title/Kernel_parameters)
- [ArchWiki — Mkinitcpio](https://wiki.archlinux.org/title/Mkinitcpio)
- [Mesa Documentation](https://docs.mesa3d.org/)
- [Intel Media Driver](https://github.com/intel/media-driver)
- [Linux DRM Documentation](https://docs.kernel.org/gpu/)
- [Intel GPU Tools](https://gitlab.freedesktop.org/drm/igt-gpu-tools)
- [Hyprland Wiki](https://wiki.hypr.land/)
- [Arch Linux Package Database](https://archlinux.org/packages/)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Intel Drivers and Hardware Acceleration · Chapter 06

Hardware Acceleration. Native Performance. Stable Foundation.

[← Post Installation](05-post-install.md) |
[Main README](../README.md) |
[Next Chapter →](07-hyprland.md)

</div>
