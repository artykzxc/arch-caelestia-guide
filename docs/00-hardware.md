
# 00 — Hardware Documentation

> Lenovo V15 G2 ITL · Intel Tiger Lake · Arch Linux

[← Main README](../README.md) |
[Next: Preparation →](01-preparation.md)

---

## 1. Overview

Данный документ описывает аппаратную платформу,
для которой разрабатывается руководство по установке
Arch Linux, Hyprland и Caelestia Shell.

Аппаратная диагностика выполнена на CachyOS
10 декабря 2026 года.

Цель документа — определить необходимые драйверы,
прошивки, системные компоненты и ограничения
оборудования до начала установки.

## 2. Hardware Specifications

| Component | Specification |
| :--- | :--- |
| Manufacturer | Lenovo |
| Model | V15 G2 ITL |
| Machine Type | 82KB |
| Architecture | x86_64 |
| Platform | Intel Tiger Lake |
| Processor | Intel Core i3-1115G4 |
| CPU Cores | 2 |
| CPU Threads | 4 |
| Base Frequency | 3.00 GHz |
| Max Frequency | 4.10 GHz |
| Graphics | Intel UHD Graphics G4 |
| RAM | 8 GB |
| Available RAM | Approximately 7.5 GiB |
| Storage | Samsung NVMe SSD |
| Storage Capacity | 238.5 GiB |
| Display | 1920x1080 @ 60 Hz |
| Wi-Fi | Intel Wi-Fi 6 AX201 |
| Ethernet | Realtek RTL8111/8168 |
| Firmware | UEFI x64 |
| TPM | 2.0 |

---

## 3. Processor

### Intel Core i3-1115G4

| Parameter | Value |
| :--- | :--- |
| Generation | 11th Gen |
| Architecture | Tiger Lake |
| Cores | 2 |
| Threads | 4 |
| Minimum Frequency | 400 MHz |
| Maximum Frequency | 4100 MHz |
| L1 Data Cache | 96 KiB total |
| L1 Instruction Cache | 64 KiB total |
| L2 Cache | 2.5 MiB |
| L3 Cache | 6 MiB |
| Virtualization | Intel VT-x |

### Required packages

```bash
sudo pacman -S --needed intel-ucode
```

### Diagnostics

```bash
lscpu
```

```bash
grep microcode /proc/cpuinfo
```

### Recommendations

- Использовать актуальный микрокод Intel.
- Использовать штатное управление частотой CPU.
- Не отключать защитные механизмы процессора.
- Избегать принудительной максимальной частоты.
- Контролировать температуру при высокой нагрузке.

---

## 4. Graphics

### Intel UHD Graphics G4

| Parameter | Value |
| :--- | :--- |
| Architecture | Tiger Lake-LP GT2 |
| PCI ID | 8086:9a78 |
| Kernel Driver | i915 |
| Available Kernel Modules | i915, xe |
| Graphics API | OpenGL / Vulkan |
| Display Protocol | Wayland |

> [!IMPORTANT]
> В данном ноутбуке используется Intel UHD Graphics G4,
> а не дискретная видеокарта Intel Arc.

### Recommended graphics stack

| Package | Purpose |
| :--- | :--- |
| mesa | OpenGL and graphics acceleration |
| vulkan-intel | Intel Vulkan driver |
| intel-media-driver | VA-API video acceleration |
| libva-utils | VA-API diagnostics |
| mesa-utils | OpenGL diagnostics |
| vulkan-tools | Vulkan diagnostics |
| intel-gpu-tools | GPU monitoring |

### Installation

```bash
sudo pacman -S --needed \
    mesa \
    vulkan-intel \
    intel-media-driver \
    libva-utils \
    mesa-utils \
    vulkan-tools \
    intel-gpu-tools
```

### Verification

```bash
lspci -nnk | grep -A 4 -E 'VGA|Display'
```

```bash
glxinfo -B
```

```bash
vainfo
```

```bash
vulkaninfo --summary
```

GPU monitoring:

```bash
sudo intel_gpu_top
```

### Recommendations

- Сохранить штатный драйвер i915.
- Не переключаться принудительно на xe.
- Не устанавливать xf86-video-intel без необходимости.
- Использовать аппаратное ускорение видео.
- Ограничивать тяжёлые эффекты размытия.
- Проверять производительность Hyprland после обновлений.

---

## 5. Memory

| Parameter | Value |
| :--- | :--- |
| Installed RAM | 8 GB |
| Available RAM | Approximately 7.5 GiB |
| Current Swap | ZRAM |
| Current ZRAM Size | 7.5 GiB |
| Current Swap Priority | 100 |

### Target configuration

Для новой установки рекомендуется использовать
ZRAM вместо постоянного дискового swap,
если гибернация не требуется.

Планируемая конфигурация:

| Parameter | Target |
| :--- | :--- |
| ZRAM Size | Up to 100% of RAM |
| Compression | zstd |
| Swap Priority | 100 |
| Disk Swap | Optional |

Окончательные параметры определяются
после тестирования производительности.

### Required package

```bash
sudo pacman -S --needed zram-generator
```

### Diagnostics

```bash
free -h
swapon --show
zramctl
```

> [!NOTE]
> ZRAM использует сжатую оперативную память.
> Размер ZRAM не означает, что весь этот объём
> физической RAM резервируется заранее.
>
> ZRAM не заменяет дисковый swap для гибернации.

---

## 6. Storage

### Samsung NVMe SSD

| Parameter | Value |
| :--- | :--- |
| Capacity | 238.5 GiB |
| Interface | NVMe |
| PCI ID | 144d:a809 |
| Controller | Samsung NVMe 980 family |
| Kernel Driver | nvme |
| Storage Management | Intel VMD |
| Current Device | /dev/nvme0n1 |

### Current partition layout

```text
/dev/nvme0n1         238.5 GiB
├── nvme0n1p1         4.0 GiB
│   └── FAT32         /boot
└── nvme0n1p2       234.5 GiB
    └── ext4          /
```

### Target partition layout

| Partition | Filesystem | Mount Point | Size |
| :--- | :--- | :--- | :--- |
| EFI System Partition | FAT32 | /boot | 2-4 GiB |
| Root Partition | ext4 | / | Remaining space |

Целевая схема является предварительной.
Окончательная разметка определяется
в процессе установки Arch Linux.

### Intel VMD

| Parameter | Value |
| :--- | :--- |
| Controller | Intel Volume Management Device |
| PCI ID | 8086:9a0b |
| Kernel Driver | vmd |

> [!WARNING]
> Не изменяйте режим Intel VMD или параметры
> контроллера накопителя в BIOS без необходимости.
> Это может нарушить загрузку существующей системы.

### Required packages

```bash
sudo pacman -S --needed nvme-cli smartmontools
```

### Diagnostics

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

```bash
sudo nvme list
```

```bash
sudo smartctl -a /dev/nvme0
```

### SSD maintenance

После установки проверяем поддержку TRIM:

```bash
lsblk --discard
```

Включаем периодический TRIM:

```bash
sudo systemctl enable --now fstrim.timer
```

Проверяем состояние:

```bash
systemctl status fstrim.timer
```

---

## 7. Wireless Network

### Intel Wi-Fi 6 AX201

| Parameter | Value |
| :--- | :--- |
| Manufacturer | Intel |
| Model | AX201 |
| PCI ID | 8086:a0f0 |
| Kernel Driver | iwlwifi |
| Network Manager | NetworkManager |

### Required packages

```bash
sudo pacman -S --needed \
    linux-firmware \
    networkmanager \
    iw \
    wireless-regdb
```

### Enable networking

```bash
sudo systemctl enable --now NetworkManager
```

### Diagnostics

```bash
nmcli device status
```

```bash
nmcli device wifi list
```

```bash
rfkill list
```

```bash
journalctl -b -k | grep -i iwlwifi
```

---

## 8. Ethernet

### Realtek Gigabit Ethernet

| Parameter | Value |
| :--- | :--- |
| Model | RTL8111/8168/8211/8411 |
| PCI ID | 10ec:8168 |
| Kernel Driver | r8169 |

Рекомендуется использовать штатный драйвер r8169.

Дополнительный драйвер r8168 следует рассматривать
только при подтверждённых проблемах совместимости.

### Diagnostics

```bash
ip link
nmcli device status
```

---

## 9. Audio

### Intel Smart Sound Technology

| Parameter | Value |
| :--- | :--- |
| Controller | Intel Tiger Lake HD Audio |
| PCI ID | 8086:a0c8 |
| Active Driver | sof-audio-pci-intel-tgl |
| Audio Server | PipeWire |
| Session Manager | WirePlumber |

### Required packages

```bash
sudo pacman -S --needed \
    sof-firmware \
    alsa-ucm-conf \
    alsa-utils \
    pipewire \
    pipewire-audio \
    pipewire-alsa \
    pipewire-pulse \
    wireplumber \
    pavucontrol
```

> [!IMPORTANT]
> Пакет sof-firmware особенно важен
> для используемого аудиоконтроллера Intel.

### Diagnostics

```bash
wpctl status
```

```bash
aplay -l
```

```bash
pactl info
```

```bash
systemctl --user status pipewire wireplumber
```

### Functional tests

- [ ] Internal speakers
- [ ] Internal microphone
- [ ] Headphone jack
- [ ] Volume control
- [ ] Bluetooth audio
- [ ] Audio after suspend

---

## 10. Display

| Parameter | Value |
| :--- | :--- |
| Connector | eDP-1 |
| Resolution | 1920x1080 |
| Refresh Rate | 60 Hz |
| Scale | 1 |
| Color Format | XRGB8888 |
| HDR | Not supported |
| VRR | Not supported |
| Color Space | sRGB |

### Hyprland target settings

```text
Monitor: eDP-1
Resolution: 1920x1080
Refresh rate: 60 Hz
Position: 0x0
Scale: 1
```

Конкретный синтаксис конфигурации определяется
версией Hyprland и используемыми Caelestia dotfiles.

### Diagnostics

```bash
hyprctl monitors
```

### Brightness control

```bash
sudo pacman -S --needed brightnessctl
```

```bash
brightnessctl info
```

### Recommendations

- Использовать нативное разрешение.
- Использовать масштабирование 1.
- Не включать неподдерживаемые HDR и VRR.
- Проверить управление яркостью.
- Проверить восстановление экрана после сна.

---

## 11. Firmware and Boot

| Parameter | Current Value |
| :--- | :--- |
| Firmware Architecture | UEFI x64 |
| Secure Boot | Disabled |
| TPM | Supported |
| Current Bootloader | Limine 12.11.1 |
| Current Distribution | CachyOS |
| Target Distribution | Arch Linux |
| Target Bootloader | systemd-boot |

### Diagnostics

```bash
sudo bootctl status
```

```bash
ls /sys/firmware/efi
```

```bash
sudo efibootmgr -v
```

> [!WARNING]
> Не удаляйте существующий загрузчик
> до завершения резервного копирования
> и начала новой установки.

Secure Boot может быть настроен отдельно
после успешной установки и проверки системы.

---

## 12. Power Management

### Recommended packages

```bash
sudo pacman -S --needed \
    power-profiles-daemon \
    upower \
    acpi \
    thermald \
    lm_sensors
```

### Power profiles

```bash
sudo systemctl enable --now power-profiles-daemon
```

```bash
powerprofilesctl list
```

```bash
powerprofilesctl get
```

### Temperature monitoring

```bash
sensors
```

### Recommendations

- Использовать balanced для повседневной работы.
- Использовать power-saver при работе от батареи.
- Проверить работу thermald перед его включением.
- Не использовать несколько конфликтующих
  менеджеров энергопотребления одновременно.
- Проверить suspend и восстановление системы.

---

## 13. Hardware Compatibility Matrix

| Component | Driver | Current Status |
| :--- | :--- | :--- |
| Intel CPU | Linux kernel | Detected |
| Intel UHD G4 | i915 | Active |
| Samsung NVMe | nvme | Active |
| Intel VMD | vmd | Active |
| Intel AX201 | iwlwifi | Active |
| Realtek Ethernet | r8169 | Active |
| Intel Audio | SOF | Active |
| Internal Display | DRM / i915 | Active |
| UEFI | Firmware | Detected |
| Bluetooth | Pending verification | Pending |
| Webcam | Pending verification | Pending |
| Touchpad | Pending verification | Pending |
| Battery | Pending verification | Pending |
| Suspend | Pending verification | Pending |

> [!NOTE]
> Статусы получены на существующей системе CachyOS.
> Они не являются результатами тестирования
> новой установки Arch Linux.

---

## 14. Installation Strategy

На основе аппаратной диагностики выбрана
следующая предварительная архитектура:

```text
Arch Linux
├── Linux kernel
├── Linux LTS fallback kernel
├── Intel microcode
├── Linux firmware
├── systemd-boot
├── ext4
├── Mesa / i915
├── Vulkan Intel
├── Intel VA-API
├── NetworkManager
├── PipeWire
├── SOF firmware
├── ZRAM
├── Hyprland
├── Quickshell
└── Caelestia Shell
```

Основные приоритеты:

1. Hardware compatibility.
2. System stability.
3. Data safety.
4. Performance.
5. Battery efficiency.
6. Desktop aesthetics.
7. Maintainability.

---

## 15. Post-installation Checklist

- [ ] CPU detected correctly
- [ ] Intel microcode installed
- [ ] Intel GPU hardware acceleration
- [ ] Vulkan operational
- [ ] VA-API operational
- [ ] NVMe detected
- [ ] SSD health verified
- [ ] Wi-Fi operational
- [ ] Ethernet operational
- [ ] Bluetooth operational
- [ ] Audio operational
- [ ] Microphone operational
- [ ] Webcam operational
- [ ] Touchpad operational
- [ ] Brightness control operational
- [ ] Battery information available
- [ ] Suspend and resume operational
- [ ] ZRAM operational
- [ ] Hyprland operational
- [ ] Caelestia Shell operational

---

## 16. Official References

- [ArchWiki — Intel Graphics](https://wiki.archlinux.org/title/Intel_graphics)
- [ArchWiki — Microcode](https://wiki.archlinux.org/title/Microcode)
- [ArchWiki — Solid State Drive](https://wiki.archlinux.org/title/Solid_state_drive)
- [ArchWiki — ZRAM](https://wiki.archlinux.org/title/Zram)
- [ArchWiki — NetworkManager](https://wiki.archlinux.org/title/NetworkManager)
- [ArchWiki — PipeWire](https://wiki.archlinux.org/title/PipeWire)
- [ArchWiki — Power Management](https://wiki.archlinux.org/title/Power_management)
- [ArchWiki — Hyprland](https://wiki.archlinux.org/title/Hyprland)
- [ArchWiki — systemd-boot](https://wiki.archlinux.org/title/Systemd-boot)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Hardware Documentation · Lenovo V15 G2 ITL

[← Main README](../README.md) |
[Next Chapter →](01-preparation.md)

</div>
