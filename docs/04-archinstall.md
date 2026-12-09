
# 04 — Arch Linux Installation

> Arch Linux · Hyprland · Caelestia Shell
>
> Guided Installation with Archinstall
>
> Target device: Lenovo V15 G2 ITL

[← BIOS and UEFI](03-bios-uefi.md) |
[Main README](../README.md) |
[Next: Post Installation →](05-post-install.md)

---

## 1. Introduction

Данный раздел описывает установку чистого
Arch Linux с использованием официального
установщика Archinstall.

Установка адаптирована под аппаратную
платформу Lenovo V15 G2 ITL.

Основные цели:

- Чистая базовая система.
- Совместимость с Intel Tiger Lake.
- Надёжная загрузочная архитектура.
- Поддержка NVMe и Intel VMD.
- Рабочее сетевое подключение.
- Основное и резервное ядро.
- Подготовка к установке Hyprland.
- Подготовка к установке Caelestia Shell.
- Минимальное количество лишних компонентов.
- Возможность дальнейшего обслуживания.

> [!CAUTION]
> Руководство предусматривает сценарий чистой
> установки с удалением существующей системы.
>
> Не начинайте изменение разделов SSD,
> пока не проверены резервные копии
> и не подтверждено удаление данных.

---

## 2. Installation Status

| Parameter | Value |
| :--- | :--- |
| Documentation status | Draft |
| Hardware diagnostics | Completed on CachyOS |
| Arch ISO testing | Pending |
| Physical installation | Pending |
| Post-installation testing | Pending |
| Desktop testing | Pending |

Руководство основано на официальной
документации Arch Linux и Archinstall.

Фактическое тестирование на целевом
ноутбуке будет выполнено отдельно.

Названия пунктов меню могут отличаться
в зависимости от версии Archinstall.

---

## 3. Installation Architecture

```text
Lenovo V15 G2 ITL
│
├── Intel Core i3-1115G4
├── Intel UHD Graphics G4
├── 8 GB RAM
├── Samsung NVMe SSD
│
└── Arch Linux
    ├── UEFI
    ├── GPT
    ├── systemd-boot
    ├── ext4
    ├── linux
    ├── linux-lts
    ├── intel-ucode
    ├── linux-firmware
    ├── NetworkManager
    ├── ZRAM
    ├── PipeWire
    ├── Hyprland
    ├── Quickshell
    └── Caelestia Shell
```

Графическое окружение будет установлено
после проверки базовой системы.

---

## 4. Installation Configuration

| Parameter | Planned Value |
| :--- | :--- |
| Distribution | Arch Linux |
| Architecture | x86_64 |
| Installer | Archinstall |
| Boot Mode | UEFI |
| Partition Table | GPT |
| Bootloader | systemd-boot |
| Unified Kernel Images | No, initially |
| Filesystem | ext4 |
| EFI Mount Point | /boot |
| EFI Size | 4 GiB |
| Root Mount Point | / |
| Primary Kernel | linux |
| Secondary Kernel | linux-lts |
| CPU Microcode | intel-ucode |
| Network | NetworkManager |
| Profile | Minimal |
| Audio | PipeWire |
| Swap | ZRAM |
| Disk Encryption | Requires decision |
| Timezone | Asia/Bishkek |
| System Locale | en_US.UTF-8 |
| Console Keyboard | us |
| Hostname | arch-lenovo |
| Default Shell | Bash initially |
| Additional Shell | Fish |
| Desktop | Installed separately |

Имя компьютера и локализация являются
предлагаемыми настройками.

Шифрование накопителя необходимо
согласовать до начала установки.

---

## 5. Pre-installation Requirements

Перед началом необходимо изучить:

- [Hardware](00-hardware.md)
- [Preparation](01-preparation.md)
- [Backup](02-backup.md)
- [BIOS and UEFI](03-bios-uefi.md)

### Mandatory checklist

- [ ] Official ISO downloaded.
- [ ] ISO checksum verified.
- [ ] ISO signature verified.
- [ ] Bootable USB prepared.
- [ ] External backup completed.
- [ ] Backup integrity verified.
- [ ] Recovery options available.
- [ ] AC adapter connected.
- [ ] Internet connection available.
- [ ] Target disk identified.
- [ ] Encryption requirements confirmed.
- [ ] Existing system removal approved.

Не продолжайте установку при отсутствии
проверенной резервной копии.

---

## 6. Booting Arch Linux ISO

1. Выключить ноутбук.
2. Подключить установочный USB.
3. Включить ноутбук.
4. Открыть загрузочное меню Lenovo.
5. Выбрать UEFI-запись USB.
6. Выбрать стандартную загрузку Arch Linux.
7. Дождаться запуска терминала.

На Lenovo данной серии обычно
используется F12 или Fn + F12.

Точная клавиша зависит от прошивки.

После загрузки ожидается терминал
установочной среды с правами root.

```text
root@archiso ~ #
```

В установочной среде команды обычно
не требуют sudo.

---

## 7. Verify Installation Environment

### Operating system

```bash
cat /etc/os-release
```

### Kernel

```bash
uname -r
```

### Installer version

```bash
archinstall --version
```

### Available installer options

```bash
archinstall --help
```

Не запускайте установщик из существующей
системы CachyOS.

Все действия по установке выполняются
из официальной загрузочной среды Arch Linux.

---

## 8. Verify UEFI Mode

```bash
cat /sys/firmware/efi/fw_platform_size
```

Expected result:

```text
64
```

Дополнительная проверка:

```bash
ls /sys/firmware/efi
```

Если EFI-директория отсутствует,
необходимо проверить режим загрузки.

Для выбранного загрузчика systemd-boot
требуется UEFI.

---

## 9. Keyboard Configuration

### Available keyboard layouts

```bash
localectl list-keymaps
```

### English keyboard layout

```bash
loadkeys us
```

Для первоначальной установки рекомендуется
английская раскладка терминала.

Русская раскладка графического окружения
будет настроена после установки Hyprland.

---

## 10. Hardware Verification

### Processor

```bash
lscpu
```

### Memory

```bash
free -h
```

### PCI devices

```bash
lspci -nnk
```

### Storage

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL,FSTYPE,MOUNTPOINTS
```

### Network interfaces

```bash
ip link
```

### Expected hardware

| Component | Expected Value |
| :--- | :--- |
| CPU | Intel Core i3-1115G4 |
| Threads | 4 |
| RAM | Approximately 7.5 GiB |
| GPU | Intel UHD Graphics G4 |
| Wi-Fi | Intel AX201 |
| Ethernet | Realtek RTL8111/8168 |
| SSD | Approximately 238.5 GiB |

При значительных расхождениях необходимо
проверить оборудование перед установкой.

---

## 11. Intel VMD Verification

На целевом ноутбуке используется
контроллер Intel VMD.

### Check loaded modules

```bash
lsmod | grep vmd
```

### Check PCI controller

```bash
lspci -nnk | grep -A 4 -i 'Volume Management'
```

### Check NVMe

```bash
lsblk
```

Если SSD не обнаружен, можно проверить
загрузку соответствующих модулей:

```bash
modprobe vmd
modprobe nvme
```

Повторная диагностика:

```bash
lsblk
dmesg | grep -Ei 'vmd|nvme'
```

Если накопитель обнаруживается корректно,
изменять режим контроллера в BIOS не нужно.

> [!IMPORTANT]
> Отсутствие SSD в установочной среде
> является причиной отложить установку,
> а не выбирать другой случайный накопитель.

---

## 12. Internet Connection

Archinstall загружает пакеты
из репозиториев Arch Linux.

Перед запуском установщика необходимо
обеспечить рабочее интернет-соединение.

### Option A — Ethernet

Подключить Ethernet-кабель.

Проверить интерфейсы:

```bash
ip link
```

Проверить назначенные IP-адреса:

```bash
ip address
```

Проверить маршрут:

```bash
ip route
```

### Option B — Wi-Fi

Целевой беспроводной контроллер:

```text
Intel Wi-Fi 6 AX201
Driver: iwlwifi
```

Проверяем блокировки:

```bash
rfkill list
```

Если Wi-Fi программно заблокирован:

```bash
rfkill unblock wifi
```

Запускаем интерактивный клиент IWD:

```bash
iwctl
```

Просматриваем устройства:

```text
device list
```

Далее используем фактическое имя
беспроводного интерфейса.

В следующих примерах используется wlan0.

```text
station wlan0 scan
station wlan0 get-networks
```

Подключаемся к своей сети:

```text
station wlan0 connect "YOUR_WIFI_NAME"
```

Вводим пароль при появлении запроса.

Проверяем подключение:

```text
station wlan0 show
```

Выходим:

```text
exit
```

Не публикуйте реальные названия
личных сетей и пароли.

---

## 13. Internet Verification

### IP connectivity

```bash
ping -c 4 1.1.1.1
```

### DNS resolution

```bash
getent hosts archlinux.org
```

### Repository connectivity

```bash
curl -I https://archlinux.org
```

### Default route

```bash
ip route
```

Если ping не работает, это не всегда
означает отсутствие интернета.

Дополнительно проверяйте DNS и HTTPS.

---

## 14. System Clock

Корректное системное время важно
для проверки подписей пакетов
и HTTPS-соединений.

```bash
timedatectl status
```

Включаем синхронизацию времени:

```bash
timedatectl set-ntp true
```

Повторная проверка:

```bash
timedatectl status
```

Необходимо дождаться синхронизации часов.

Часовой пояс установленной системы
будет задан через Archinstall.

---

## 15. Repository and Mirror Preparation

Arch Linux использует систему зеркал
для распространения пакетов.

### Inspect current mirrors

```bash
cat /etc/pacman.d/mirrorlist
```

### Recommended strategy

- Использовать актуальные HTTPS-зеркала.
- Учитывать скорость соединения.
- Учитывать состояние синхронизации зеркала.
- Не использовать неизвестные репозитории.
- Не отключать проверку подписей пакетов.

Географически ближайшее зеркало
не всегда является самым быстрым.

Первоначально можно использовать
рабочий список зеркал из ISO.

Дополнительную оптимизацию зеркал
выполним после установки.

---

## 16. Archinstall Version

Проверяем установленную версию:

```bash
archinstall --version
```

Рекомендуется использовать свежий
официальный установочный образ.

Не следует автоматически обновлять
все компоненты установочной среды,
если в этом нет необходимости.

При обнаружении ошибки установщика
необходимо изучить актуальную документацию
и известные проблемы соответствующей версии.

Не применяйте инструкции для старых
версий Archinstall без проверки.

---

## 17. Storage Identification

### Inspect disks

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL,PTTYPE,FSTYPE,MOUNTPOINTS
```

### Inspect partition table

```bash
fdisk -l
```

Ожидаемый внутренний накопитель:

```text
/dev/nvme0n1
Samsung NVMe SSD
238.5 GiB
```

Имя устройства может отличаться
в другой установочной среде.

Необходимо проверять одновременно:

- Модель.
- Размер.
- Тип устройства.
- Существующие разделы.
- Точки монтирования.

Внешний накопитель с резервной копией
рекомендуется отключить перед установкой.

> [!CAUTION]
> Никогда не выбирайте накопитель
> исключительно по его имени.
>
> Ошибочный выбор устройства может
> привести к полной потере данных.

---

## 18. Current and Target Partition Layout

### Current CachyOS layout

```text
Samsung NVMe SSD
238.5 GiB
│
├── Partition 1
│   ├── 4 GiB
│   ├── FAT32
│   └── /boot
│
└── Partition 2
    ├── 234.5 GiB
    ├── ext4
    └── /
```

### Planned Arch Linux layout

```text
Samsung NVMe SSD
GPT
│
├── EFI System Partition
│   ├── 4 GiB
│   ├── FAT32
│   └── /boot
│
└── Linux Root Partition
    ├── Remaining space
    ├── ext4
    └── /
```

### Partition table

| Partition | Size | Filesystem | Mount |
| :--- | :--- | :--- | :--- |
| ESP | 4 GiB | FAT32 | /boot |
| Root | Remaining | ext4 | / |

Домашняя директория будет находиться
внутри корневой файловой системы.

Отдельный раздел swap не планируется,
если не требуется гибернация.

Окончательная схема зависит
от решения о шифровании диска.

---

## 19. Disk Encryption Decision

Перед установкой необходимо выбрать
один из вариантов хранения данных.

### Option A — Unencrypted ext4

Advantages:

- Простая архитектура.
- Простое восстановление.
- Минимальное количество компонентов.

Limitations:

- Данные не защищены от чтения
  при физическом доступе к SSD.

### Option B — LUKS encryption

Advantages:

- Защита данных на выключенном устройстве.
- Дополнительная защита при потере ноутбука.

Limitations:

- Требуется пароль расшифровки.
- Более сложное восстановление.
- Дополнительные требования к загрузке.

Для ноутбука, содержащего личные данные
и проекты разработки, рекомендуется
рассмотреть LUKS.

> [!IMPORTANT]
> Окончательное решение о шифровании
> принимается до создания разделов.
>
> Необходимо сохранить пароль восстановления
> в отдельном защищённом месте.

---

## 20. Launching Archinstall

### Preliminary configuration mode

Для предварительного изучения меню
можно использовать:

```bash
archinstall --dry-run
```

Этот режим позволяет пройти конфигурацию
без выполнения обычной установки.

Сохранённые файлы конфигурации могут
содержать конфиденциальные сведения.

Не публикуйте их без проверки.

### Normal installation mode

После выполнения всех проверок
установщик запускается командой:

```bash
archinstall
```

Не подтверждайте начало установки,
пока не проверены все параметры.

---

## 21. Archinstall Configuration Overview

В зависимости от версии установщика
основное меню может содержать:

```text
Archinstall
│
├── Installer language
├── Locales
├── Mirrors and repositories
├── Disk configuration
├── Disk encryption
├── Swap
├── Bootloader
├── Hostname
├── Authentication
├── Profile
├── Applications
├── Audio
├── Kernels
├── Additional packages
├── Network configuration
├── Timezone
├── NTP
├── Save configuration
└── Install
```

Это логическая схема настроек,
а не точная копия интерфейса
конкретной версии Archinstall.

Некоторые параметры могут находиться
во вложенных меню.

---

## 22. Installer Language

Recommended value:

```text
English
```

Английский интерфейс упрощает
сопоставление пунктов меню
с официальной документацией.

Язык установщика не определяет
язык будущего рабочего окружения.

---

## 23. Locale Configuration

### Keyboard layout

```text
us
```

### System locale

```text
en_US.UTF-8
```

### Character encoding

```text
UTF-8
```

После установки можно дополнительно
включить русскую локаль:

```text
ru_RU.UTF-8
```

Для терминала и инструментов разработки
английская системная локаль удобна
при поиске решений технических ошибок.

Русская раскладка Hyprland
настраивается отдельно.

---

## 24. Mirrors and Repositories

### Mirror configuration

Используем рабочие официальные зеркала.

При необходимости выбираем несколько
надёжных регионов с хорошей доступностью.

### Repository configuration

| Repository | Initial State |
| :--- | :--- |
| core | Enabled |
| extra | Enabled |
| multilib | Optional |
| testing | Disabled |
| Third-party repositories | Disabled |

Multilib может потребоваться
для 32-битных приложений и некоторых игр.

Для первоначальной установки
он не является обязательным.

Не добавляйте репозитории CachyOS
в базовую установку Arch Linux.

---

## 25. Disk Configuration

Это наиболее ответственный раздел.

### Recommended approach

Для точного соответствия проектной
схеме используется ручная настройка
разделов через интерфейс Archinstall.

Предусматриваются:

- GPT.
- EFI System Partition.
- FAT32.
- EFI mount point /boot.
- Root filesystem ext4.
- Root mount point /.
- Отсутствие отдельного раздела /home.
- Отсутствие дискового swap по умолчанию.

Автоматическая разметка также возможна,
но её результат необходимо проверить.

Она может создавать EFI-раздел
другого размера или дополнительные разделы.

### Planned disk

```text
Samsung NVMe SSD
Approximately 238.5 GiB
```

### Planned EFI partition

```text
Partition type: EFI System
Filesystem: FAT32
Size: 4 GiB
Mount point: /boot
```

### Planned root partition

```text
Filesystem: ext4
Size: Remaining space
Mount point: /
```

При выборе LUKS необходимо применить
соответствующую конфигурацию шифрования
к корневому разделу.

> [!CAUTION]
> Удаление существующих разделов
> допустимо только после подтверждения
> чистой установки и проверки backup.
>
> Не подтверждайте изменения,
> если обнаружены неизвестные разделы
> или дополнительные операционные системы.

---

## 26. Swap Configuration

Recommended configuration:

```text
ZRAM: Enabled
Disk swap: Not required initially
```

Для системы с 8 ГБ RAM
ZRAM является разумным начальным вариантом.

В зависимости от версии Archinstall
параметр Swap может автоматически
настраивать ZRAM.

После установки необходимо проверить
фактическую конфигурацию.

```bash
swapon --show
zramctl
```

Не создавайте второй конфликтующий
механизм настройки ZRAM.

Если требуется гибернация,
необходимо отдельно предусмотреть
подходящий дисковый swap.

---

## 27. Bootloader Configuration

Recommended bootloader:

```text
systemd-boot
```

### Unified Kernel Images

Initial configuration:

```text
UKI: Disabled
```

Для первоначальной установки
предусматривается классическая схема
с отдельными ядрами и initramfs.

### Boot architecture

```text
UEFI
  |
EFI System Partition
  |
systemd-boot
  |
  +-- Arch Linux
  |
  +-- Arch Linux LTS
```

После установки необходимо проверить,
что оба ядра доступны для загрузки.

---

## 28. Hostname

Suggested hostname:

```text
arch-lenovo
```

Hostname используется для идентификации
компьютера в локальной сети.

Рекомендуется использовать:

- Латинские буквы.
- Цифры.
- Дефисы.
- Короткое понятное название.

Не включайте конфиденциальную информацию
в имя компьютера.

---

## 29. User Authentication

Для повседневной работы необходимо
создать обычную учётную запись.

### Recommended user configuration

```text
Username: YOUR_USERNAME
Administrator privileges: Enabled
```

Пользователь должен иметь возможность
выполнять административные команды
через sudo.

### Root account

Возможны два варианта:

- Отдельный пароль root.
- Заблокированный вход root
  с использованием sudo.

При отключении прямого входа root
необходимо убедиться, что создан
хотя бы один пользователь с sudo.

### Password requirements

- Уникальный пароль.
- Достаточная длина.
- Отсутствие повторного использования.
- Безопасное хранение.

Не записывайте реальные пароли
в публичную документацию.

---

## 30. Installation Profile

Recommended profile:

```text
Minimal
```

Если конкретная версия установщика
предлагает другой эквивалентный вариант
базовой системы, можно использовать его.

### Why minimal installation

- Контроль установленных пакетов.
- Отсутствие лишних desktop-компонентов.
- Возможность поэтапной диагностики.
- Независимая настройка Hyprland.
- Независимая настройка Caelestia.
- Упрощённое обслуживание.

На данном этапе не устанавливаем:

- GNOME.
- KDE Plasma.
- XFCE.
- Другие полноценные рабочие окружения.

Hyprland будет установлен отдельно
в соответствующей главе.

---

## 31. Audio Configuration

Recommended audio server:

```text
PipeWire
```

Если аудионастройка отсутствует
в минимальном профиле, PipeWire
будет установлен после первой загрузки.

### Target audio stack

```text
Applications
     |
PipeWire / PulseAudio compatibility
     |
WirePlumber
     |
ALSA
     |
Intel SOF Audio
```

Для Intel Tiger Lake дополнительно
предусматривается пакет sof-firmware.

Функциональное тестирование аудио
описано в отдельной главе.

---

## 32. Kernel Selection

Recommended kernels:

```text
linux
linux-lts
```

### Primary kernel

linux:

- Актуальная стабильная ветка.
- Современная поддержка оборудования.
- Основное ядро для повседневной работы.

### Secondary kernel

linux-lts:

- Долгосрочная поддержка.
- Дополнительный вариант загрузки.
- Возможность диагностики регрессий.

Наличие LTS-ядра не гарантирует
восстановление после любой ошибки,
но предоставляет альтернативный вариант.

### Kernel headers

```text
linux-headers
linux-lts-headers
```

Заголовки необходимы для некоторых
внешних модулей и задач разработки.

Для штатных драйверов Intel
они обычно не обязательны.

Их можно установить позднее
при возникновении необходимости.

---

## 33. Intel Microcode

Для процессора Intel Core i3-1115G4
необходимо предусмотреть пакет:

```text
intel-ucode
```

Archinstall может автоматически
определить производителя процессора
и установить соответствующий микрокод.

После установки необходимо проверить:

```bash
pacman -Q intel-ucode
```

Также проверяем загрузочные сообщения:

```bash
sudo journalctl -b -k | grep -i microcode
```

Не добавляйте вручную отдельные
загрузочные записи микрокода,
не проверив конфигурацию initramfs.

---

## 34. Additional Packages

На этапе установки рекомендуется
добавить базовые инструменты.

### Essential tools

```text
base-devel
git
nano
vim
sudo
curl
wget
rsync
unzip
zip
tree
man-db
man-pages
bash-completion
```

### Hardware support

```text
intel-ucode
linux-firmware
sof-firmware
alsa-ucm-conf
```

### Networking

```text
networkmanager
```

### System diagnostics

```text
pciutils
usbutils
smartmontools
nvme-cli
lm_sensors
```

### Optional user tools

```text
fish
fastfetch
github-cli
```

### Combined package input

Если установщик поддерживает ввод
пакетов через пробел, можно использовать:

```text
base-devel git nano vim sudo curl wget rsync unzip zip tree man-db man-pages bash-completion intel-ucode linux-firmware sof-firmware alsa-ucm-conf networkmanager pciutils usbutils smartmontools nvme-cli lm_sensors fish fastfetch github-cli
```

Некоторые пакеты могут уже входить
в выбранную конфигурацию Archinstall.

Проверяйте доступность пакетов
в актуальных официальных репозиториях.

AUR-пакеты на данном этапе
не устанавливаются.

---

## 35. Network Configuration

Recommended network manager:

```text
NetworkManager
```

Важно выбрать NetworkManager
именно для установленной системы.

Подключение через iwctl внутри ISO
само по себе не гарантирует наличие
рабочей сети после перезагрузки.

### Target network architecture

```text
NetworkManager
├── Intel AX201 Wi-Fi
└── Realtek Ethernet
```

После установки проверяем:

```bash
systemctl is-enabled NetworkManager
systemctl is-active NetworkManager
nmcli device status
```

Не следует одновременно использовать
несколько конфликтующих менеджеров сети
для одного интерфейса.

---

## 36. Timezone Configuration

Recommended timezone:

```text
Asia/Bishkek
```

Часовой пояс можно изменить
после установки.

Проверка:

```bash
timedatectl status
```

При необходимости:

```bash
sudo timedatectl set-timezone Asia/Bishkek
```

---

## 37. Network Time Protocol

Recommended configuration:

```text
NTP: Enabled
```

После установки проверяем:

```bash
timedatectl status
```

Корректное время необходимо
для работы HTTPS, проверки подписей,
Git и инструментов разработки.

---

## 38. Final Configuration Summary

Перед подтверждением установки
необходимо сверить все параметры.

| Setting | Expected Value |
| :--- | :--- |
| Boot mode | UEFI |
| Target disk | Verified Samsung NVMe |
| Partition table | GPT |
| EFI filesystem | FAT32 |
| EFI mount | /boot |
| Root filesystem | ext4 |
| Root mount | / |
| Encryption | Explicitly selected |
| Bootloader | systemd-boot |
| Kernel | linux |
| Secondary kernel | linux-lts |
| Microcode | intel-ucode |
| Profile | Minimal |
| Network | NetworkManager |
| Audio | PipeWire or deferred |
| Swap | ZRAM |
| Locale | en_US.UTF-8 |
| Timezone | Asia/Bishkek |
| Administrator | Created |
| NTP | Enabled |

При обнаружении расхождений
вернитесь к настройкам.

---

## 39. Configuration Export

Archinstall позволяет сохранять
конфигурацию установки.

Это может использоваться для:

- Документирования параметров.
- Повторной установки.
- Тестирования в виртуальной машине.
- Анализа ошибок.
- Сравнения версий установщика.

### Security requirements

Перед публикацией конфигурации
необходимо удалить:

- Пароли.
- Хеши паролей.
- Ключи шифрования.
- Личные имена пользователей.
- Уникальные идентификаторы разделов.
- Сведения о личных сетях.

Файлы с credentials нельзя
добавлять в публичный репозиторий.

Автоматический unattended install
не используется в первоначальной версии
данного руководства.

---

## 40. Installation Confirmation

> [!CAUTION]
> Следующий этап может необратимо
> удалить существующую систему CachyOS
> и все данные на выбранном SSD.

Перед выбором Install необходимо
выполнить окончательную проверку.

- [ ] Backup verified.
- [ ] Backup drive disconnected.
- [ ] Correct SSD selected.
- [ ] Partition layout reviewed.
- [ ] Encryption decision confirmed.
- [ ] Bootloader selected.
- [ ] Administrator configured.
- [ ] NetworkManager selected.
- [ ] Both kernels selected.
- [ ] AC adapter connected.
- [ ] Existing system removal approved.

Только после выполнения всех пунктов
можно подтвердить установку.

---

## 41. Installation Process

После подтверждения Archinstall
выполняет необходимые операции.

Логическая последовательность:

```text
Configuration validation
          |
Disk preparation
          |
Filesystem creation
          |
Mounting filesystems
          |
Base package installation
          |
Kernel installation
          |
Firmware installation
          |
System configuration
          |
User configuration
          |
Bootloader installation
          |
Network configuration
          |
Finalization
```

Во время установки:

- Не отключайте питание.
- Не извлекайте установочный USB.
- Не выключайте ноутбук принудительно.
- Не прерывайте операции с накопителем.
- Следите за сообщениями установщика.

Продолжительность зависит от скорости
интернета и доступности зеркал.

---

## 42. Installation Logs

Archinstall обычно сохраняет журналы
в следующей директории:

```text
/var/log/archinstall/
```

Проверяем содержимое:

```bash
ls -lah /var/log/archinstall/
```

Если присутствует install.log:

```bash
less /var/log/archinstall/install.log
```

Для просмотра последних сообщений:

```bash
tail -n 80 /var/log/archinstall/install.log
```

Названия файлов могут различаться
между версиями установщика.

Перед отправкой логов другим людям
необходимо удалить конфиденциальные данные.

---

## 43. Post-installation Environment

После завершения Archinstall
может предложить:

- Войти в установленную систему через chroot.
- Выйти из установщика.
- Перезагрузить компьютер.

Для дополнительной проверки можно
выбрать chroot, если он доступен.

Внутри установленной системы проверяем:

```bash
cat /etc/os-release
```

```bash
pacman -Q linux linux-lts intel-ucode
```

```bash
pacman -Q networkmanager
```

```bash
cat /etc/fstab
```

```bash
ls -lh /boot
```

```bash
systemctl is-enabled NetworkManager
```

Если NetworkManager установлен,
но не включён:

```bash
systemctl enable NetworkManager
```

В chroot не требуется запускать
сетевую службу через --now.

---

## 44. Bootloader Verification

Проверяем содержимое EFI-раздела:

```bash
ls -lah /boot
```

Проверяем загрузочные записи:

```bash
bootctl list
```

Проверяем конфигурацию:

```bash
ls -lah /boot/loader/entries/
```

Ожидается наличие записей
для основного и LTS-ядер.

Если записи отсутствуют,
необходимо изучить конфигурацию
до перезагрузки.

Не переустанавливайте загрузчик
без диагностики.

---

## 45. Initramfs Verification

Проверяем файлы ядер:

```bash
ls -lh /boot/vmlinuz*
```

Проверяем initramfs:

```bash
ls -lh /boot/initramfs*
```

Для классической схемы ожидаются
файлы основного и LTS-ядер.

Пример:

```text
vmlinuz-linux
initramfs-linux.img
vmlinuz-linux-lts
initramfs-linux-lts.img
```

При использовании UKI
структура файлов будет отличаться.

### Intel VMD consideration

Для загрузки корневого NVMe-раздела
initramfs должен обеспечивать доступ
к контроллеру хранения данных.

Если после установки возникнет проблема
с обнаружением корневого раздела,
необходимо проверить модули vmd и nvme
в конфигурации initramfs.

---

## 46. Exit and Reboot

После успешного завершения установки
и проверки конфигурации необходимо
выйти из chroot, если он использовался:

```bash
exit
```

Убедитесь, что установщик завершился.

Перезагрузка:

```bash
reboot
```

Извлеките установочный USB после
завершения работы установочной среды,
чтобы компьютер загрузился с SSD.

Не извлекайте USB во время установки.

---

## 47. First Boot

Ожидаемая последовательность:

```text
Lenovo UEFI
    |
systemd-boot
    |
Arch Linux
    |
Linux kernel
    |
systemd
    |
TTY login
```

Поскольку используется минимальная
установка, графический рабочий стол
пока отсутствует.

Это нормальное состояние.

Входим под созданным пользователем.

Проверяем:

```bash
whoami
```

```bash
hostnamectl
```

```bash
cat /etc/os-release
```

```bash
uname -r
```

---

## 48. Administrator Verification

Проверяем административные права:

```bash
sudo -v
```

Проверяем доступные разрешения:

```bash
sudo -l
```

Если sudo не работает,
необходимо восстановить корректную
конфигурацию пользователя
до дальнейшей настройки системы.

---

## 49. First Network Connection

### Check NetworkManager

```bash
systemctl status NetworkManager
```

```bash
nmcli device status
```

### Ethernet

При подключённом кабеле
соединение обычно устанавливается
автоматически через DHCP.

### Wi-Fi

```bash
nmcli radio wifi on
```

```bash
nmcli device wifi list
```

Подключаемся к своей сети:

```bash
nmcli --ask device wifi connect "YOUR_WIFI_NAME"
```

Пароль вводится интерактивно.

Проверяем интернет:

```bash
ping -c 4 archlinux.org
```

```bash
curl -I https://archlinux.org
```

---

## 50. First System Update

После проверки интернета
выполняем полное обновление:

```bash
sudo pacman -Syu
```

Arch Linux не поддерживает
частичные обновления системы.

Не используйте pacman -Sy
как обычную процедуру установки пакетов
в установленной системе.

Если обновилось ядро,
после завершения обновления
рекомендуется перезагрузить компьютер.

---

## 51. Installed Kernel Verification

```bash
pacman -Q linux linux-lts
```

### Current running kernel

```bash
uname -r
```

### Boot entries

```bash
bootctl list
```

Необходимо отдельно проверить
загрузку обоих ядер.

### Test plan

- [ ] Primary kernel boots.
- [ ] LTS kernel boots.
- [ ] SSD available on both kernels.
- [ ] Wi-Fi works on both kernels.
- [ ] No critical boot errors.

---

## 52. Storage Verification

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

```bash
findmnt /
```

```bash
findmnt /boot
```

```bash
df -h
```

Проверяем соответствие фактической
разметки выбранной архитектуре.

Если использовалось LUKS,
в выводе lsblk будет присутствовать
дополнительное отображение
зашифрованного устройства.

---

## 53. Memory and Swap Verification

```bash
free -h
```

```bash
swapon --show
```

```bash
zramctl
```

Если ZRAM не настроен,
его конфигурация будет выполнена
в главе оптимизации.

Не создавайте дополнительные
swap-устройства без проверки
существующей конфигурации.

---

## 54. System Health Verification

### Failed services

```bash
systemctl --failed
```

### Boot errors

```bash
sudo journalctl -b -p err
```

### Kernel warnings

```bash
sudo journalctl -b -k -p warning
```

### Boot time

```bash
systemd-analyze
```

### Startup services

```bash
systemd-analyze blame
```

Наличие отдельных предупреждений
не всегда означает неисправность.

Необходимо анализировать их содержание
и влияние на работу системы.

---

## 55. Installation Troubleshooting

### Problem A — No internet

Проверяем:

```bash
ip link
ip address
ip route
```

В установочной среде:

```bash
iwctl
```

В установленной системе:

```bash
nmcli device status
systemctl status NetworkManager
```

Проверяем DNS:

```bash
getent hosts archlinux.org
```

### Problem B — SSD not detected

Проверяем:

```bash
lsblk
lspci -nnk
lsmod | grep vmd
```

Не изменяем BIOS без необходимости.

### Problem C — Package download failure

Возможные причины:

- Недоступное зеркало.
- Проблемы DNS.
- Нестабильный интернет.
- Несинхронизированное системное время.
- Устаревший ISO.

Не отключайте проверку подписей пакетов.

### Problem D — Bootloader missing

Проверяем:

- UEFI mode.
- EFI System Partition.
- EFI mount point.
- Bootloader configuration.
- Boot entries.

Не форматируйте SSD повторно
без определения причины.

### Problem E — Root filesystem not found

Возможные причины:

- Некорректная запись загрузчика.
- Ошибка идентификатора раздела.
- Проблема initramfs.
- Отсутствие необходимых модулей.
- Ошибка конфигурации шифрования.

Проверяем сообщения загрузки
и используем резервное ядро,
если оно доступно.

### Problem F — Black screen after installation

Минимальная установка должна
предоставлять текстовую консоль.

Проверяем доступность TTY:

```text
Ctrl + Alt + F2
```

Если TTY доступен,
продолжаем диагностику системы.

---

## 56. Recovery Environment

При проблемах загрузки можно
использовать официальный Arch ISO.

Сначала выполняется диагностика:

```bash
lsblk -f
```

```bash
fdisk -l
```

```bash
lspci -nnk
```

Необходимо определить:

- Корневой раздел.
- EFI-раздел.
- Наличие шифрования.
- Фактические точки монтирования.

Для восстановления установленной системы
может использоваться arch-chroot.

Конкретная последовательность
монтирования зависит от разметки
и конфигурации шифрования.

Подробная процедура восстановления
будет описана в главе Troubleshooting.

---

## 57. Installation Acceptance Criteria

Установка считается успешной,
если выполнены следующие условия:

| Component | Requirement |
| :--- | :--- |
| UEFI | Boot successful |
| systemd-boot | Operational |
| linux | Boot successful |
| linux-lts | Boot successful |
| Root filesystem | Mounted correctly |
| EFI filesystem | Mounted correctly |
| NVMe | Detected |
| User login | Operational |
| sudo | Operational |
| NetworkManager | Operational |
| Internet | Available |
| Package manager | Operational |
| Intel microcode | Installed |
| Firmware | Installed |

Графическое окружение не является
критерием завершения базовой установки.

---

## 58. Final Installation Checklist

### Boot

- [ ] UEFI confirmed.
- [ ] systemd-boot operational.
- [ ] Primary kernel operational.
- [ ] LTS kernel operational.

### Storage

- [ ] Correct SSD detected.
- [ ] Root filesystem mounted.
- [ ] EFI partition mounted.
- [ ] Encryption verified if enabled.

### User

- [ ] User login operational.
- [ ] sudo operational.
- [ ] Passwords secured.

### Network

- [ ] NetworkManager enabled.
- [ ] Wi-Fi operational.
- [ ] Ethernet tested.
- [ ] DNS operational.
- [ ] HTTPS operational.

### System

- [ ] System updated.
- [ ] Intel microcode installed.
- [ ] Firmware installed.
- [ ] Timezone configured.
- [ ] NTP operational.
- [ ] Locale configured.
- [ ] Critical errors reviewed.

### Documentation

- [ ] Installation version recorded.
- [ ] Installation settings recorded.
- [ ] Logs reviewed.
- [ ] Sensitive data excluded.
- [ ] Actual results documented.

---

## 59. Next Stage

После успешной базовой установки
переходим к следующей главе:

[05 — Post Installation](05-post-install.md)

Дальнейшая последовательность:

```text
Base Arch Linux
       |
System configuration
       |
Intel graphics drivers
       |
Wayland components
       |
Hyprland
       |
Quickshell
       |
Caelestia Shell
       |
Audio and networking
       |
Power management
       |
System optimization
       |
Development environment
       |
Customization
       |
Final testing
```

Каждый этап необходимо проверять
до перехода к следующему.

---

## 60. Official References

- [Arch Linux Download](https://archlinux.org/download/)
- [ArchWiki — Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki — Archinstall](https://wiki.archlinux.org/title/Archinstall)
- [Archinstall Documentation](https://archinstall.archlinux.page/)
- [Archinstall Guided Installation](https://archinstall.archlinux.page/installing/guided.html)
- [Archinstall GitHub](https://github.com/archlinux/archinstall)
- [Archinstall Manual](https://man.archlinux.org/man/archinstall.1)
- [ArchWiki — systemd-boot](https://wiki.archlinux.org/title/Systemd-boot)
- [ArchWiki — NetworkManager](https://wiki.archlinux.org/title/NetworkManager)
- [ArchWiki — Microcode](https://wiki.archlinux.org/title/Microcode)
- [ArchWiki — dm-crypt](https://wiki.archlinux.org/title/Dm-crypt)
- [ArchWiki — Pacman](https://wiki.archlinux.org/title/Pacman)
- [Arch Linux Package Database](https://archlinux.org/packages/)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Arch Linux Installation · Chapter 04

Minimal Base. Maximum Control.

[← BIOS and UEFI](03-bios-uefi.md) |
[Main README](../README.md) |
[Next Chapter →](05-post-install.md)

</div>
