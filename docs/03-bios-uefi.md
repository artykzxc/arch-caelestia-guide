
# 03 — BIOS and UEFI Configuration

> Arch Linux · Hyprland · Caelestia Shell
>
> Lenovo V15 G2 ITL · Intel Tiger Lake

[← Backup and Recovery](02-backup.md) |
[Main README](../README.md) |
[Next: Arch Linux Installation →](04-archinstall.md)

---

## 1. Introduction

Данный раздел описывает подготовку системной
прошивки Lenovo V15 G2 ITL к установке Arch Linux.

Основные задачи:

- Проверка режима загрузки UEFI.
- Проверка состояния Secure Boot.
- Проверка контроллера Intel VMD.
- Подготовка загрузочного USB-накопителя.
- Проверка доступности внутреннего SSD.
- Определение архитектуры загрузки.
- Предотвращение потери данных.
- Подготовка стратегии восстановления.

Изменять параметры прошивки без необходимости
не рекомендуется.

---

## 2. Current Firmware Configuration

Сведения получены в результате диагностики
существующей системы CachyOS.

| Parameter | Current Value |
| :--- | :--- |
| Manufacturer | Lenovo |
| Model | V15 G2 ITL |
| Machine Type | 82KB |
| Firmware Architecture | UEFI x64 |
| Secure Boot | Disabled |
| TPM 2.0 | Supported |
| Intel VMD | Active |
| Current Bootloader | Limine 12.11.1 |
| Current OS | CachyOS |
| Internal Storage | Samsung NVMe SSD |
| EFI Mount Point | /boot |
| EFI Filesystem | FAT32 |
| Root Filesystem | ext4 |

Версия системной прошивки пока не определена.

---

## 3. Target Firmware Configuration

| Parameter | Target |
| :--- | :--- |
| Boot Mode | UEFI |
| Partition Table | GPT |
| Secure Boot | Initially disabled |
| TPM | Preserve existing settings |
| Intel VMD | Preserve existing settings |
| USB Boot | Enabled if required |
| Fast Boot | Disable only if necessary |
| Virtualization | Optional |
| Bootloader | systemd-boot |
| Primary Kernel | linux |
| Fallback Kernel | linux-lts |

Целевая конфигурация является предварительной.

Названия и доступность параметров могут
отличаться в зависимости от версии BIOS.

---

## 4. UEFI Architecture

UEFI представляет собой современный интерфейс
между системной прошивкой и операционной системой.

### Target boot architecture

```text
Power On
    |
Lenovo UEFI Firmware
    |
Hardware Initialization
    |
UEFI Boot Manager
    |
EFI System Partition
    |
systemd-boot
    |
Linux Kernel + Initramfs
    |
Root Filesystem
    |
systemd
    |
User Session
    |
Hyprland
    |
Caelestia Shell
```

### Advantages

- Поддержка GPT.
- Стандартизированная загрузка EFI.
- Поддержка Secure Boot.
- Управление загрузочными записями.
- Поддержка нескольких операционных систем.
- Совместимость с современными загрузчиками.

---

## 5. Firmware Diagnostics

Все команды данного раздела предназначены
для получения информации о текущей системе.

### Verify UEFI mode

```bash
ls /sys/firmware/efi
```

Наличие данной директории обычно означает,
что система загружена в режиме UEFI.

### Firmware platform size

```bash
cat /sys/firmware/efi/fw_platform_size
```

Ожидаемое значение:

```text
64
```

### Bootloader information

```bash
sudo bootctl status
```

### EFI boot entries

```bash
sudo efibootmgr -v
```

Если efibootmgr отсутствует, его можно
установить позднее из официального репозитория.

### Firmware version

```bash
cat /sys/class/dmi/id/bios_vendor
cat /sys/class/dmi/id/bios_version
cat /sys/class/dmi/id/bios_date
```

### Product information

```bash
cat /sys/class/dmi/id/product_name
cat /sys/class/dmi/id/product_version
```

Не публикуйте серийные номера,
UUID устройства и другие уникальные идентификаторы.

---

## 6. Entering Lenovo BIOS Setup

Перед входом в BIOS необходимо:

1. Сохранить открытые документы.
2. Завершить работающие приложения.
3. Подключить зарядное устройство.
4. Корректно выключить ноутбук.

Для ноутбуков Lenovo данной серии обычно
используются следующие клавиши:

| Key | Purpose |
| :--- | :--- |
| F2 | BIOS Setup |
| Fn + F2 | BIOS Setup with function mode |
| F12 | Boot Menu |
| Fn + F12 | Boot Menu with function mode |

На некоторых моделях Lenovo также
предусмотрена кнопка Novo.

Наличие кнопки Novo и назначение клавиш
необходимо проверить по документации устройства.

### Alternative method

Из работающей Linux-системы можно запросить
перезагрузку непосредственно в UEFI:

```bash
systemctl reboot --firmware-setup
```

Команда поддерживается не всеми прошивками.

Перед её выполнением необходимо сохранить
все открытые документы.

---

## 7. BIOS Navigation

Типичные разделы прошивки Lenovo:

```text
BIOS Setup
├── Information
├── Configuration
├── Security
├── Boot
└── Exit
```

Названия разделов могут отличаться.

### Information

Содержит сведения об оборудовании:

- Product name.
- BIOS version.
- Processor.
- Installed memory.
- Storage devices.

### Configuration

Может содержать настройки:

- Intel Virtualization Technology.
- Storage controller.
- USB configuration.
- Function key behavior.
- Power management.

### Security

Может содержать настройки:

- Secure Boot.
- TPM.
- Firmware passwords.
- Security Chip.

### Boot

Может содержать настройки:

- Boot order.
- USB Boot.
- UEFI boot entries.
- Fast Boot.

### Exit

Используется для сохранения или отмены изменений.

> [!IMPORTANT]
> Если параметры были изменены случайно,
> выйдите из BIOS без сохранения изменений.

---

## 8. UEFI and Legacy Boot

Для данного проекта используется UEFI.

| Feature | UEFI | Legacy BIOS |
| :--- | :--- | :--- |
| Target partition scheme | GPT | Usually MBR |
| EFI applications | Supported | Not supported |
| Secure Boot | Supported | Not supported |
| systemd-boot | Supported | Not supported |
| Project target | Yes | No |

Не рекомендуется переключать существующую
UEFI-систему в Legacy или CSM.

На современных устройствах Legacy Mode
может отсутствовать полностью.

---

## 9. Secure Boot

Secure Boot проверяет доверенность компонентов
загрузочной цепочки.

### Current status

```text
Secure Boot: Disabled
```

Для первоначальной установки Arch Linux
планируется сохранить текущее состояние.

### Verification

```bash
sudo bootctl status
```

### Future configuration

После успешной установки можно отдельно
рассмотреть настройку Secure Boot:

- Unified Kernel Images.
- Подписание EFI-компонентов.
- Управление ключами.
- Проверка доверенной загрузочной цепочки.

Возможные инструменты:

- sbctl
- systemd-ukify
- sbsigntools

Настройка Secure Boot не входит
в первоначальный этап установки.

> [!WARNING]
> Не удаляйте заводские ключи Secure Boot.
> Не сбрасывайте ключи прошивки без понимания
> последствий и наличия плана восстановления.

Отключённый Secure Boot не обеспечивает
проверку доверенности загрузочной цепочки.

---

## 10. Trusted Platform Module

Ноутбук поддерживает TPM 2.0.

TPM может использоваться для:

- Защищённого хранения ключей.
- Измеряемой загрузки.
- Интеграции с шифрованием диска.
- Дополнительных механизмов безопасности.

### Diagnostics

```bash
ls /dev/tpm*
```

```bash
sudo bootctl status
```

Наличие TPM не означает, что он уже
используется для шифрования данных.

### Recommendations

- Сохранить существующее состояние TPM.
- Не выполнять очистку TPM.
- Не удалять сохранённые ключи.
- Не изменять параметры без необходимости.

Очистка TPM может привести к потере доступа
к данным, защищённым связанными ключами.

---

## 11. Intel VMD

### Hardware information

| Parameter | Value |
| :--- | :--- |
| Controller | Intel Volume Management Device |
| PCI ID | 8086:9a0b |
| Active Driver | vmd |
| Storage Type | NVMe |
| Current Status | Active |

Intel VMD участвует в управлении
подключённым NVMe-накопителем.

### Current storage architecture

```text
Intel Tiger Lake Platform
          |
Intel VMD Controller
          |
PCI Express
          |
Samsung NVMe Controller
          |
Internal SSD
          |
EFI + ext4 partitions
```

### Verify controller

```bash
lspci -nnk | grep -A 4 -i 'Volume Management'
```

### Verify kernel module

```bash
lsmod | grep vmd
```

### Verify storage

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### Installation strategy

Если Arch Linux ISO корректно обнаруживает SSD,
изменять настройки Intel VMD не требуется.

Если SSD не обнаружен, необходимо сначала
проверить драйверы и системные сообщения.

Из установочной среды Arch Linux:

```bash
lspci -nnk
lsblk
lsmod | grep vmd
```

При необходимости можно загрузить модуль:

```bash
modprobe vmd
```

Затем повторить проверку:

```bash
lsblk
```

### Kernel messages

```bash
dmesg | grep -Ei 'vmd|nvme'
```

> [!CAUTION]
> Не переключайте Intel VMD, RAID или AHCI
> без предварительной диагностики.
>
> Изменение режима контроллера может сделать
> существующую операционную систему незагрузочной.

---

## 12. NVMe Storage

### Detected device

```text
Device: /dev/nvme0n1
Capacity: 238.5 GiB
Controller: Samsung NVMe
Kernel driver: nvme
```

### Current layout

```text
/dev/nvme0n1
├── nvme0n1p1
│   ├── Size: 4 GiB
│   ├── Filesystem: FAT32
│   └── Mount: /boot
│
└── nvme0n1p2
    ├── Size: 234.5 GiB
    ├── Filesystem: ext4
    └── Mount: /
```

### Verify storage information

```bash
lsblk -o NAME,SIZE,TYPE,MODEL,PTTYPE,FSTYPE,MOUNTPOINTS
```

### Verify partition table

```bash
sudo fdisk -l /dev/nvme0n1
```

Команда с параметром -l предназначена
для просмотра информации о разделах.

Имя накопителя в установочной среде
необходимо проверить повторно.

---

## 13. GPT Partition Architecture

GPT используется в целевой конфигурации
Arch Linux совместно с UEFI.

### Proposed layout

| Partition | Type | Filesystem | Size |
| :--- | :--- | :--- | :--- |
| Partition 1 | EFI System Partition | FAT32 | 4 GiB |
| Partition 2 | Linux filesystem | ext4 | Remaining |

### Mount points

```text
/dev/nvme0n1
├── EFI System Partition
│   └── /boot
│
└── Linux Root Partition
    └── /
```

### Design decisions

- Отдельный EFI System Partition.
- Достаточно места для нескольких ядер.
- Единый корневой раздел ext4.
- Домашняя директория внутри корневого раздела.
- ZRAM для повседневного использования.
- Отдельный дисковый swap не обязателен.

Если потребуется гибернация, схема swap
должна быть пересмотрена.

Если потребуется шифрование данных,
схема установки также должна быть пересмотрена.

> [!WARNING]
> Данная схема является проектом разметки.
> Она не является разрешением на форматирование SSD.

---

## 14. EFI System Partition

EFI System Partition хранит компоненты,
необходимые для загрузки операционной системы.

### Target properties

| Parameter | Value |
| :--- | :--- |
| Partition Type | EFI System |
| Filesystem | FAT32 |
| Mount Point | /boot |
| Planned Size | 4 GiB |

### Example structure

```text
/boot/
├── EFI/
│   ├── BOOT/
│   └── systemd/
├── loader/
│   ├── loader.conf
│   └── entries/
├── vmlinuz-linux
├── initramfs-linux.img
├── vmlinuz-linux-lts
└── initramfs-linux-lts.img
```

Это пример классической конфигурации
systemd-boot с отдельными ядрами и initramfs.

При использовании Unified Kernel Images
структура будет отличаться.

---

## 15. Bootloader Selection

### Current bootloader

```text
Limine 12.11.1
```

### Target bootloader

```text
systemd-boot
```

### Comparison

| Feature | systemd-boot | GRUB | Limine |
| :--- | :--- | :--- | :--- |
| UEFI support | Yes | Yes | Yes |
| Legacy support | No | Yes | Yes |
| Linux boot support | Yes | Yes | Yes |
| Configuration | Relatively simple | Flexible | Flexible |
| Project target | Yes | Alternative | Current |

### Why systemd-boot

- Простая архитектура.
- Интеграция с systemd.
- Поддержка UEFI.
- Удобная работа с несколькими ядрами.
- Возможность использования UKI.
- Минимальная конфигурация для одной Linux-системы.

Выбор загрузчика может быть пересмотрен,
если изменится архитектура установки.

Не устанавливайте новый загрузчик поверх
существующей системы CachyOS на этапе подготовки.

---

## 16. USB Boot

Перед загрузкой с USB необходимо убедиться:

- ISO получен с официального сайта.
- Контрольная сумма проверена.
- Цифровая подпись проверена.
- USB-накопитель подготовлен.
- Резервные копии созданы.
- Ноутбук подключён к питанию.

### Boot procedure

1. Выключить ноутбук.
2. Подключить установочный USB.
3. Включить ноутбук.
4. Открыть Boot Menu.
5. Выбрать UEFI-запись USB-накопителя.
6. Дождаться меню Arch Linux.
7. Выбрать стандартную установочную среду.

### Example boot menu

```text
UEFI Boot Menu
├── Existing Linux Bootloader
├── UEFI USB Device
└── Other available devices
```

Названия загрузочных записей зависят
от прошивки и USB-накопителя.

Для однократной загрузки рекомендуется
использовать Boot Menu вместо постоянного
изменения порядка загрузки.

---

## 17. Fast Boot

Fast Boot может сокращать время
инициализации оборудования.

В отдельных случаях он может мешать:

- Входу в BIOS.
- Обнаружению USB-устройств.
- Использованию загрузочного меню.

Если установочный USB обнаруживается
корректно, изменять Fast Boot не требуется.

При проблемах можно проверить наличие
соответствующего параметра в BIOS.

---

## 18. Virtualization

Intel Core i3-1115G4 поддерживает Intel VT-x.

Виртуализация может использоваться для:

- KVM.
- QEMU.
- Virt-manager.
- Тестирования Linux-систем.
- Изолированных сред разработки.

### Verification

```bash
lscpu | grep -i virtualization
```

```bash
grep -c vmx /proc/cpuinfo
```

Для обычной установки Arch Linux
виртуализация не является обязательной.

Изменять соответствующий параметр BIOS
не требуется, если он уже включён.

---

## 19. Firmware Updates

Обновление BIOS не является обязательным
этапом установки Arch Linux.

### Inspect firmware version

```bash
cat /sys/class/dmi/id/bios_version
cat /sys/class/dmi/id/bios_date
```

### Firmware management

При наличии fwupd можно проверить устройства:

```bash
fwupdmgr get-devices
```

Проверка доступных обновлений:

```bash
fwupdmgr get-updates
```

Поддержка обновлений через fwupd зависит
от конкретного устройства и производителя.

### Recommendations

- Использовать официальные источники Lenovo.
- Проверять точную модель устройства.
- Изучать описание обновления.
- Подключать зарядное устройство.
- Не прерывать процесс обновления.
- Не устанавливать прошивки от других моделей.

Обновление прошивки следует рассматривать
как отдельную процедуру обслуживания.

---

## 20. Arch ISO Hardware Verification

После загрузки установочной среды
необходимо проверить оборудование.

### UEFI

```bash
cat /sys/firmware/efi/fw_platform_size
```

### Processor

```bash
lscpu
```

### Memory

```bash
free -h
```

### Storage

```bash
lsblk -o NAME,SIZE,TYPE,MODEL,FSTYPE,MOUNTPOINTS
```

### PCI devices

```bash
lspci -nnk
```

### Network interfaces

```bash
ip link
```

### Wireless devices

```bash
rfkill list
```

### Kernel version

```bash
uname -r
```

### System messages

```bash
dmesg | grep -Ei 'vmd|nvme|iwlwifi|i915'
```

Все перечисленные проверки выполняются
до начала изменения разделов SSD.

---

## 21. Expected Hardware Detection

| Component | Expected Result |
| :--- | :--- |
| CPU | Intel Core i3-1115G4 |
| CPU Threads | 4 |
| RAM | Approximately 7.5 GiB |
| GPU | Intel UHD Graphics G4 |
| Internal SSD | Approximately 238.5 GiB |
| Intel VMD | Detected |
| NVMe Controller | Detected |
| Wi-Fi | Intel AX201 |
| Ethernet | Realtek RTL8111/8168 |
| Boot Mode | UEFI x64 |

Это ожидаемые результаты на основании
диагностики CachyOS.

Фактические результаты Arch ISO
необходимо подтвердить при тестировании.

---

## 22. Troubleshooting

### USB does not appear in Boot Menu

Возможные причины:

- Некорректно записанный ISO.
- Проблема USB-накопителя.
- USB Boot отключён.
- Fast Boot ограничивает инициализацию.
- Несовместимый режим загрузки.

Рекомендуемые действия:

1. Проверить ISO.
2. Проверить запись образа.
3. Использовать другой USB-порт.
4. Проверить настройки USB Boot.
5. Повторно открыть Boot Menu.

### SSD is not detected

Проверить:

```bash
lsblk
lspci -nnk
lsmod | grep vmd
```

При необходимости:

```bash
modprobe vmd
lsblk
```

Если SSD по-прежнему отсутствует,
установку необходимо отложить.

### UEFI directory is missing

Если отсутствует /sys/firmware/efi,
необходимо проверить режим загрузки.

Для установки systemd-boot требуется UEFI.

### Existing system does not boot

Если проблема появилась после изменения BIOS:

- Проверить изменённые параметры.
- Восстановить прежний режим контроллера.
- Проверить порядок загрузки.
- Выбрать существующий загрузчик.
- Использовать подготовленный носитель восстановления.

Не форматируйте разделы в попытке
исправить проблему загрузки.

---

## 23. Security and Data Protection

Перед установкой запрещается без необходимости:

- Очищать TPM.
- Удалять ключи Secure Boot.
- Удалять существующие EFI-записи.
- Изменять режим Intel VMD.
- Сбрасывать настройки прошивки.
- Форматировать неизвестные накопители.
- Обновлять BIOS неподходящей прошивкой.
- Публиковать уникальные идентификаторы устройства.

При возникновении сомнений необходимо
остановиться и выполнить диагностику.

---

## 24. Firmware Readiness Checklist

### Firmware

- [ ] BIOS version recorded.
- [ ] UEFI mode confirmed.
- [ ] Secure Boot status checked.
- [ ] TPM status checked.
- [ ] Intel VMD configuration preserved.
- [ ] USB Boot available.

### Installation media

- [ ] Official ISO verified.
- [ ] USB installation media prepared.
- [ ] USB appears in Boot Menu.
- [ ] Arch ISO boots successfully.

### Hardware

- [ ] CPU detected.
- [ ] RAM detected.
- [ ] Internal NVMe SSD detected.
- [ ] Intel VMD detected.
- [ ] Wi-Fi controller detected.
- [ ] Ethernet controller detected.

### Data protection

- [ ] External backup completed.
- [ ] Backup integrity verified.
- [ ] Recovery options available.
- [ ] Target disk identified.
- [ ] Partition strategy confirmed.
- [ ] Encryption requirements confirmed.
- [ ] Hibernation requirements confirmed.

---

## 25. Installation Readiness Gate

Переход к установке Arch Linux возможен
после выполнения следующих условий:

1. Установочный носитель загружается.
2. Система работает в режиме UEFI.
3. Внутренний SSD корректно обнаруживается.
4. Intel VMD работает без ошибок.
5. Резервные копии проверены.
6. Интернет-соединение доступно.
7. Целевая схема разметки согласована.
8. Пользователь подтвердил допустимость удаления
   существующей системы и данных.

> [!CAUTION]
> До выполнения всех критических проверок
> не начинайте форматирование накопителя.

---

## 26. Official References

- [Lenovo Support](https://support.lenovo.com/)
- [ArchWiki — Unified Extensible Firmware Interface](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface)
- [ArchWiki — Secure Boot](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot)
- [ArchWiki — EFI System Partition](https://wiki.archlinux.org/title/EFI_system_partition)
- [ArchWiki — Partitioning](https://wiki.archlinux.org/title/Partitioning)
- [ArchWiki — systemd-boot](https://wiki.archlinux.org/title/Systemd-boot)
- [ArchWiki — Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [fwupd](https://fwupd.org/)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

BIOS and UEFI Configuration · Chapter 03

Hardware Compatibility. Boot Reliability. Data Safety.

[← Backup and Recovery](02-backup.md) |
[Main README](../README.md) |
[Next: Arch Linux Installation →](04-archinstall.md)

</div>
