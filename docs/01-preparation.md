
# 01 — Installation Preparation

> Arch Linux · Hyprland · Caelestia Shell
>
> Target device: Lenovo V15 G2 ITL

[← Hardware](00-hardware.md) |
[Main README](../README.md) |
[Next: Backup →](02-backup.md)

---

## 1. Introduction

Данный раздел описывает подготовку оборудования,
установочного носителя и необходимых ресурсов
для чистой установки Arch Linux.

Руководство ориентировано на установку
Arch Linux x86_64 с последующей настройкой
Hyprland и Caelestia Shell.

Текущая операционная система: CachyOS.

На данном этапе существующая операционная
система не удаляется и не изменяется.

## 2. Installation Requirements

| Component | Requirement |
| :--- | :--- |
| Architecture | x86_64 |
| Firmware | UEFI |
| Processor | Intel Core i3-1115G4 |
| RAM | 8 GB |
| Storage | Samsung NVMe SSD |
| USB Drive | 8 GB recommended |
| Internet | Stable connection |
| Power | Connected AC adapter |
| Installation Image | Official Arch Linux ISO |
| Backup | External storage |

Указанные требования относятся к нашему
целевому окружению, а не к минимальным
системным требованиям Arch Linux.

## 3. Target Architecture

Планируемая конфигурация:

```text
Arch Linux
├── UEFI
├── GPT
├── systemd-boot
├── ext4
├── linux
├── linux-lts
├── Intel microcode
├── Linux firmware
├── NetworkManager
├── PipeWire
├── Hyprland
├── Quickshell
├── Caelestia Shell
└── Development environment
```

### Design principles

- Стабильность системы.
- Совместимость оборудования.
- Минимальное количество лишних компонентов.
- Безопасность пользовательских данных.
- Удобство восстановления.
- Производительность.
- Энергоэффективность.
- Современное оформление рабочего стола.

---

## 4. Required Equipment

Перед установкой необходимо подготовить:

- [ ] Ноутбук Lenovo V15 G2 ITL.
- [ ] Зарядное устройство.
- [ ] USB-накопитель объёмом от 8 ГБ.
- [ ] Внешний накопитель для резервных копий.
- [ ] Стабильное интернет-соединение.
- [ ] Дополнительное устройство для чтения документации.
- [ ] Данные для подключения к Wi-Fi.
- [ ] Доступ к необходимым аккаунтам.

> [!IMPORTANT]
> Установочный USB-накопитель и накопитель
> с резервными копиями желательно разделять.

---

## 5. Download Arch Linux

Используйте только официальный сайт:

https://archlinux.org/download/

Не рекомендуется использовать:

- Неофициальные модифицированные ISO.
- Устаревшие установочные образы.
- Образы из неизвестных источников.
- Случайные сборки из социальных сетей.

### Required files

Необходимо загрузить:

```text
archlinux-YYYY.MM.DD-x86_64.iso
archlinux-YYYY.MM.DD-x86_64.iso.sig
```

Также потребуется официальная контрольная
сумма SHA256 для выбранного образа.

YYYY.MM.DD обозначает дату выпуска ISO.

### Download directory

Создаём отдельную директорию:

```bash
mkdir -p ~/Downloads/archlinux
cd ~/Downloads/archlinux
```

Сохраняем в неё загруженные файлы.

Проверяем содержимое:

```bash
ls -lh
```

---

## 6. ISO Integrity Verification

Контрольная сумма позволяет проверить,
не был ли повреждён ISO при загрузке.

### SHA256 verification

```bash
sha256sum archlinux-YYYY.MM.DD-x86_64.iso
```

Замените YYYY.MM.DD фактической датой выпуска.

Полученный результат необходимо полностью
сравнить с официальной контрольной суммой
на странице загрузки Arch Linux.

### Expected result

```text
Calculated SHA256 = Official SHA256
```

> [!WARNING]
> Если контрольные суммы не совпадают,
> не используйте данный образ.
>
> Загрузите ISO повторно и выполните проверку.

---

## 7. Digital Signature Verification

SHA256 проверяет целостность файла.

Цифровая подпись дополнительно позволяет
проверить происхождение установочного образа.

### Check GnuPG

```bash
gpg --version
```

### Verify signature

```bash
gpg --verify \
    archlinux-YYYY.MM.DD-x86_64.iso.sig \
    archlinux-YYYY.MM.DD-x86_64.iso
```

Для проверки потребуется публичный ключ
официального подписанта Arch Linux.

Получите ключ согласно актуальной инструкции
на официальной странице загрузки Arch Linux.

Сверьте полный fingerprint ключа
с официальным доверенным источником.

### Verification requirements

- Подпись должна быть действительной.
- Ключ должен принадлежать официальному подписанту.
- Fingerprint должен быть проверен.
- ISO должен соответствовать выбранному релизу.

> [!IMPORTANT]
> Сообщение Good signature само по себе
> не подтверждает доверие к владельцу ключа.

---

## 8. USB Installation Media

### USB requirements

| Parameter | Recommendation |
| :--- | :--- |
| Capacity | 8 GB or more |
| Interface | USB 2.0 / USB 3.0 |
| Existing data | Backed up |
| Boot mode | UEFI |

### Recommended tools

| Tool | Platform |
| :--- | :--- |
| KDE ISO Image Writer | Linux |
| GNOME Disks | Linux |
| Rufus | Windows |
| Ventoy | Linux / Windows |

Для данного руководства рекомендуется
прямая запись официального ISO
через графический инструмент.

### Identify storage devices

Перед подключением USB:

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL,MOUNTPOINTS
```

Подключаем USB-накопитель и повторяем:

```bash
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL,MOUNTPOINTS
```

Сравниваем результаты.

### Internal storage

На диагностируемом ноутбуке внутренний
накопитель определяется следующим образом:

```text
/dev/nvme0n1
```

Это основной SSD с существующей системой.

> [!CAUTION]
> Не выбирайте внутренний NVMe SSD
> в качестве устройства для записи ISO.
>
> Запись образа уничтожает существующие
> данные на выбранном накопителе.

### USB creation procedure

1. Открыть программу записи ISO.
2. Выбрать проверенный Arch Linux ISO.
3. Выбрать внешний USB-накопитель.
4. Проверить модель и объём накопителя.
5. Убедиться в наличии резервной копии USB.
6. Подтвердить запись.
7. Дождаться завершения операции.
8. Безопасно извлечь накопитель.

Если устройство невозможно однозначно
идентифицировать, необходимо остановиться.

---

## 9. Current System Diagnostics

Перед установкой необходимо сохранить
информацию о текущей рабочей системе.

### Operating system

```bash
cat /etc/os-release
uname -r
```

### CPU

```bash
lscpu
```

### PCI devices and drivers

```bash
lspci -nnk
```

### USB devices

```bash
lsusb
```

### Memory

```bash
free -h
swapon --show
zramctl
```

### Storage

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h
```

### Bootloader

```bash
bootctl status
```

### Graphics

```bash
hyprctl monitors
```

### Network

```bash
nmcli device status
rfkill list
```

### Audio

```bash
wpctl status
```

### Battery

```bash
upower -e
```

### System services

```bash
systemctl --failed
systemctl --user --failed
```

> [!NOTE]
> Некоторые команды требуют установки
> дополнительных диагностических пакетов.
>
> Отсутствие команды не означает
> неисправность оборудования.

---

## 10. Local Diagnostic Reports

Диагностические отчёты необходимо хранить
отдельно от публичной документации.

Создаём локальную директорию:

```bash
mkdir -p diagnostics
```

Сохраняем основные сведения:

```bash
lscpu > diagnostics/cpu.txt
lspci -nnk > diagnostics/pci.txt
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS > diagnostics/storage.txt
free -h > diagnostics/memory.txt
swapon --show > diagnostics/swap.txt
```

Проверяем правила Git:

```bash
git check-ignore diagnostics/cpu.txt
```

Директория diagnostics исключена
из публикации через .gitignore.

### Privacy requirements

Не публикуйте необработанные отчёты,
содержащие:

- Серийные номера устройств.
- MAC-адреса.
- IP-адреса.
- UUID и PARTUUID.
- Имена пользователей.
- Названия личных Wi-Fi сетей.
- Токены и пароли.
- Приватные SSH-ключи.

---

## 11. Current Package Inventory

Перед переустановкой полезно сохранить
список установленных пакетов.

### Explicitly installed packages

```bash
pacman -Qqe > diagnostics/packages-explicit.txt
```

### Explicit native packages

```bash
pacman -Qqen > diagnostics/packages-native.txt
```

### Explicit foreign packages

```bash
pacman -Qqem > diagnostics/packages-foreign.txt
```

### All installed packages with versions

```bash
pacman -Q > diagnostics/packages-all.txt
```

> [!IMPORTANT]
> Пакеты CachyOS не следует автоматически
> переносить в чистую установку Arch Linux.
>
> Foreign packages могут включать не только
> AUR, но и другие сторонние пакеты.
>
> Каждый пакет необходимо проверить
> на доступность и совместимость.

---

## 12. Development Environment Inventory

Особое внимание необходимо уделить
проектам и инструментам разработки.

### Development tools

```bash
git --version
python --version
node --version
npm --version
fish --version
```

### GitHub CLI

```bash
gh --version
gh auth status
```

### Project directories

Необходимо проверить наличие:

- Python projects.
- JavaScript projects.
- Git repositories.
- PyCharm projects.
- Code - OSS workspaces.
- Local databases.
- Uncommitted changes.
- Project documentation.
- Virtual environments.
- Environment configuration files.

Для каждого Git-проекта необходимо
проверить состояние рабочей директории:

```bash
git status
git remote -v
```

> [!WARNING]
> Наличие проекта на GitHub не гарантирует,
> что все локальные файлы сохранены.
>
> Незакоммиченные и игнорируемые файлы
> могут отсутствовать в удалённом репозитории.

---

## 13. Desktop Configuration Inventory

Перед переустановкой необходимо определить,
какие пользовательские настройки требуется сохранить.

### Configuration locations

```text
~/.config/
├── hypr/
├── caelestia/
├── quickshell/
├── fish/
├── foot/
├── kitty/
└── systemd/
```

Наличие конкретных директорий зависит
от установленной версии программ.

### Inspect configuration directories

```bash
ls -la ~/.config
```

### Desktop information

```bash
hyprctl version
hyprctl monitors
```

### Additional resources

- Wallpapers.
- Fonts.
- Icons.
- Themes.
- Keybindings.
- Shell aliases.
- Custom scripts.
- Application settings.

Конфигурации необходимо проверять
на наличие секретов перед публикацией.

---

## 14. Network Preparation

Для установки Arch Linux требуется
рабочее интернет-соединение.

### Primary connection

```text
Intel Wi-Fi 6 AX201
Driver: iwlwifi
```

### Alternative connection

```text
Realtek Gigabit Ethernet
Driver: r8169
```

Рекомендуется иметь запасной способ
подключения к интернету.

Перед установкой необходимо убедиться,
что доступны данные для подключения к Wi-Fi.

Не сохраняйте пароль от сети
в публичной документации.

---

## 15. Firmware Preparation

Текущее состояние оборудования:

| Parameter | Status |
| :--- | :--- |
| Firmware | UEFI x64 |
| Secure Boot | Disabled |
| TPM 2.0 | Supported |
| Intel VMD | Active |
| Current Bootloader | Limine |

На данном этапе параметры BIOS
изменять не требуется.

Подробная работа с UEFI описана
в следующем соответствующем разделе.

[BIOS and UEFI](03-bios-uefi.md)

---

## 16. Installation Time Planning

Ориентировочное время:

| Stage | Estimated Time |
| :--- | :--- |
| ISO download and verification | 10-30 min |
| USB preparation | 5-15 min |
| Backup | 30-120 min or more |
| Base installation | 20-60 min |
| System configuration | 30-60 min |
| Hyprland and Caelestia | 30-90 min |
| Development environment | 20-60 min |
| Testing | 30-60 min |

Фактическое время зависит от скорости
интернета, объёма данных и оборудования.

Для всей процедуры желательно выделить
несколько часов без необходимости спешить.

---

## 17. Pre-installation Checklist

### Hardware

- [ ] CPU information verified.
- [ ] GPU information verified.
- [ ] NVMe information verified.
- [ ] Wi-Fi controller identified.
- [ ] Audio controller identified.
- [ ] AC adapter connected.

### Installation media

- [ ] Official Arch Linux ISO downloaded.
- [ ] SHA256 verified.
- [ ] PGP signature verified.
- [ ] Signing key fingerprint verified.
- [ ] USB data backed up.
- [ ] Installation USB created.

### Personal data

- [ ] Important files identified.
- [ ] Development projects identified.
- [ ] Git repositories checked.
- [ ] Configuration files identified.
- [ ] Package inventory saved.
- [ ] Account recovery options available.
- [ ] Backup storage prepared.

### Documentation

- [ ] Hardware chapter reviewed.
- [ ] Preparation chapter reviewed.
- [ ] Backup chapter reviewed.
- [ ] UEFI chapter reviewed.
- [ ] Installation chapter reviewed.

---

## 18. Installation Readiness

Установка может быть начата только после
выполнения следующих условий:

1. ISO проверен.
2. Установочный носитель подготовлен.
3. Важные данные сохранены.
4. Резервные копии проверены.
5. Целевой накопитель идентифицирован.
6. Схема установки согласована.
7. Интернет доступен.
8. Ноутбук подключён к питанию.

> [!CAUTION]
> До выполнения резервного копирования
> запрещается форматировать внутренний SSD,
> удалять разделы или запускать установку
> с автоматической переразметкой диска.

---

## 19. Official References

- [Arch Linux Download](https://archlinux.org/download/)
- [ArchWiki Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki USB Installation Medium](https://wiki.archlinux.org/title/USB_flash_installation_medium)
- [ArchWiki GnuPG](https://wiki.archlinux.org/title/GnuPG)
- [ArchWiki Pacman](https://wiki.archlinux.org/title/Pacman)
- [ArchWiki System Maintenance](https://wiki.archlinux.org/title/System_maintenance)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Installation Preparation · Chapter 01

[← Hardware](00-hardware.md) |
[Main README](../README.md) |
[Next: Backup →](02-backup.md)

</div>
