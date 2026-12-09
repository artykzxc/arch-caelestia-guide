
<div align="center">

# ARCH LINUX × CAELESTIA

### Personal Linux Installation & Configuration Guide

![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-111827?style=for-the-badge&logo=linux&logoColor=white)
![Intel](https://img.shields.io/badge/Intel-0071C5?style=for-the-badge&logo=intel&logoColor=white)
![Wayland](https://img.shields.io/badge/Wayland-7C3AED?style=for-the-badge)
![Hyprland](https://img.shields.io/badge/Hyprland-38BDF8?style=for-the-badge)
![Caelestia](https://img.shields.io/badge/Caelestia-A78BFA?style=for-the-badge)

**Minimal. Modern. Personal.**

Полное руководство по установке, настройке,
оптимизации и обслуживанию Arch Linux.

Lenovo V15 G2 ITL · Intel Tiger Lake · Wayland

</div>

---

## О проекте

Arch Caelestia Guide — персональная техническая
документация по созданию современного Linux-окружения
на базе Arch Linux, Hyprland и Caelestia Shell.

Проект ориентирован на ноутбук Lenovo V15 G2 ITL
и учитывает особенности его оборудования.

### Основные цели

- Чистая установка Arch Linux.
- Современное окружение Wayland.
- Настройка Hyprland и Caelestia Shell.
- Корректная работа оборудования Intel.
- Оптимизация производительности и энергопотребления.
- Подготовка окружения для разработки.
- Воспроизводимая конфигурация системы.
- Резервное копирование и восстановление.
- Удобное обслуживание и обновление системы.

## Hardware

| Component | Specification |
| :--- | :--- |
| Laptop | Lenovo V15 G2 ITL |
| Model | 82KB |
| CPU | Intel Core i3-1115G4 |
| Architecture | Tiger Lake / x86_64 |
| Cores / Threads | 2 / 4 |
| Max Frequency | 4.10 GHz |
| GPU | Intel UHD Graphics G4 |
| GPU Driver | i915 |
| RAM | 8 GB |
| Storage | Samsung NVMe 256 GB class |
| Storage Controller | Intel VMD |
| Display | 1920x1080 @ 60 Hz |
| Wi-Fi | Intel Wi-Fi 6 AX201 |
| Ethernet | Realtek RTL8111/8168 |
| Audio | Intel SOF |
| Firmware | UEFI x64 |
| TPM | 2.0 |

Подробная информация:
[Hardware Documentation](docs/00-hardware.md).

## System Architecture

```text
Applications
      |
Caelestia Shell
      |
Quickshell / Qt 6 / QML
      |
Hyprland / Wayland
      |
Arch Linux / systemd
      |
Linux Kernel / Intel Drivers
      |
Lenovo V15 G2 ITL
```

## Target Software Stack

| Layer | Technology |
| :--- | :--- |
| Distribution | Arch Linux |
| Kernel | linux / linux-lts |
| Bootloader | systemd-boot |
| Filesystem | ext4 |
| CPU Microcode | intel-ucode |
| Graphics | Mesa / i915 |
| Vulkan | vulkan-intel |
| Compositor | Hyprland |
| Desktop Shell | Caelestia Shell |
| UI Framework | Quickshell |
| Audio | PipeWire / WirePlumber |
| Network | NetworkManager |
| Bluetooth | BlueZ |
| Memory Management | ZRAM |
| Power Management | power-profiles-daemon |
| Terminal | Foot / Kitty |
| Command Shell | Fish |
| Package Manager | Pacman |
| AUR Helper | Paru |
| Browser | Firefox |
| File Manager | Thunar |
| Development | Python / Node.js / Git |

## Installation Roadmap

| Stage | Documentation |
| :--- | :--- |
| 00 | [Hardware](docs/00-hardware.md) |
| 01 | [Preparation](docs/01-preparation.md) |
| 02 | [Backup](docs/02-backup.md) |
| 03 | [BIOS and UEFI](docs/03-bios-uefi.md) |
| 04 | [Arch Linux Installation](docs/04-archinstall.md) |
| 05 | [Post Installation](docs/05-post-install.md) |
| 06 | [Intel Drivers](docs/06-intel-drivers.md) |
| 07 | [Hyprland](docs/07-hyprland.md) |
| 08 | [Caelestia Shell](docs/08-caelestia.md) |
| 09 | [Audio and Network](docs/09-audio-network.md) |
| 10 | [Power Management](docs/10-power-management.md) |
| 11 | [Optimization](docs/11-optimization.md) |
| 12 | [Development Environment](docs/12-development.md) |
| 13 | [Customization](docs/13-customization.md) |
| 14 | [Troubleshooting](docs/14-troubleshooting.md) |
| 15 | [Maintenance](docs/15-maintenance.md) |

## Repository Structure

```text
arch-caelestia-guide/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
├── scripts/
├── configs/
│   ├── caelestia/
│   ├── hyprland/
│   ├── fish/
│   ├── foot/
│   ├── kitty/
│   └── system/
├── packages/
│   ├── official.txt
│   └── aur.txt
└── assets/
    ├── banner/
    ├── screenshots/
    └── wallpapers/
```

## Getting Started

Клонирование документации:

```bash
git clone https://github.com/artykzxc/arch-caelestia-guide.git
cd arch-caelestia-guide
```

Изучите документацию в следующем порядке:

1. Hardware.
2. Preparation.
3. Backup.
4. BIOS and UEFI.
5. Arch Linux Installation.

Не запускайте установочные скрипты до проверки
их содержимого и завершения подготовки.

## Installation Scripts

| Script | Purpose |
| :--- | :--- |
| hardware-check.sh | Hardware diagnostics |
| install-packages.sh | System packages |
| install-paru.sh | AUR helper installation |
| install-caelestia.sh | Caelestia setup |
| system-check.sh | System verification |
| backup-configs.sh | Configuration backup |

Скрипты находятся в разработке.
Автоматическое форматирование дисков не предусмотрено.

## Optimization Strategy

Конфигурация разрабатывается с учётом
ограниченных аппаратных ресурсов ноутбука.

- Использование штатных драйверов Intel.
- Аппаратное ускорение графики и видео.
- Сжатая оперативная память ZRAM.
- Оптимизация эффектов Hyprland.
- Контроль фоновых процессов.
- Управление профилями энергопотребления.
- Минимизация ненужных системных служб.
- Сохранение стабильности системы.

## Project Status

> [!NOTE]
> Проект находится в активной разработке.
> Аппаратная диагностика выполнена на CachyOS.
> Чистая установка Arch Linux по этому руководству
> ещё не прошла полное тестирование.

- [x] Hardware diagnostics
- [x] Repository initialization
- [x] Project architecture
- [ ] Complete installation documentation
- [ ] Installation scripts
- [ ] Configuration files
- [ ] Performance optimization
- [ ] Clean installation testing
- [ ] Final stable release

## Safety

> [!WARNING]
> Установка операционной системы может привести
> к потере данных при неправильной разметке диска.
>
> Создайте резервные копии перед установкой.
> Проверяйте имена накопителей и разделов.
> Не выполняйте незнакомые команды от имени root.

Не публикуйте в репозитории пароли, API-ключи,
SSH-ключи, токены, серийные номера и личные данные.

## Official Resources

- [Arch Linux](https://archlinux.org/)
- [ArchWiki](https://wiki.archlinux.org/)
- [Archinstall](https://github.com/archlinux/archinstall)
- [Hyprland](https://hyprland.org/)
- [Hyprland Wiki](https://wiki.hypr.land/)
- [Caelestia Dotfiles](https://github.com/caelestia-dots/caelestia)
- [Caelestia Shell](https://github.com/caelestia-dots/shell)
- [Caelestia CLI](https://github.com/caelestia-dots/cli)
- [Quickshell](https://quickshell.org/)
- [PipeWire](https://pipewire.org/)


## License

This project is licensed under the [MIT License](LICENSE).

Third-party software and configurations remain subject
to their respective licenses.


---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Built for learning, development and everyday use.

</div>
