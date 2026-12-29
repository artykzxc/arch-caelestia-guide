
# 09 — Audio and Network Infrastructure

> Arch Linux · Hyprland · Caelestia Shell
>
> System Connectivity and Multimedia
>
> Target device: Lenovo V15 G2 ITL

[← Caelestia Shell](08-caelestia.md) |
[Main README](../README.md) |
[Next: Power Management →](10-power-management.md)

---

## 1. Introduction

Данная глава описывает настройку
звуковой и сетевой инфраструктуры
Arch Linux.

Основные задачи:

- Поддержка встроенных динамиков.
- Поддержка микрофона.
- Поддержка проводных наушников.
- Поддержка Bluetooth-устройств.
- Поддержка HDMI Audio.
- Настройка Wi-Fi.
- Настройка Ethernet.
- Подключение к мобильной точке доступа.
- Диагностика сетевых неисправностей.
- Настройка локальной сети разработки.
- Интеграция с Caelestia Shell.
- Восстановление после системных ошибок.

> [!IMPORTANT]
> Руководство предназначено для новой
> установки Arch Linux.
>
> Не выполняйте все команды подряд
> в существующей системе CachyOS.
>
> Диагностические и изменяющие систему
> команды необходимо различать.

---

## 2. Hardware Profile

| Component | Specification |
| :--- | :--- |
| Laptop | Lenovo V15 G2 ITL |
| Audio controller | Intel Tiger Lake-LP HD Audio |
| Audio PCI ID | 8086:a0c8 |
| Current audio driver | sof-audio-pci-intel-tgl |
| Wi-Fi controller | Intel Wi-Fi 6 AX201 |
| Wi-Fi PCI ID | 8086:a0f0 |
| Current Wi-Fi driver | iwlwifi |
| Ethernet controller | Realtek RTL8111/8168/8211/8411 |
| Ethernet PCI ID | 10ec:8168 |
| Current Ethernet driver | r8169 |
| Bluetooth | Requires verification |
| HDMI Audio | Requires verification |

Данные аппаратного обеспечения
получены из диагностики CachyOS.

Названия интерфейсов и фактическая
работоспособность компонентов
проверяются после установки Arch Linux.

---

## 3. Documentation Status

| Area | Status |
| :--- | :--- |
| Hardware identification | Completed |
| Audio architecture | Designed |
| Network architecture | Designed |
| Bluetooth hardware test | Pending |
| Arch Linux integration | Pending |
| Caelestia integration | Pending |
| iPhone Wi-Fi on CachyOS | Previously successful |
| iPhone USB tethering | Pending |

Успешное подключение к iPhone через Wi-Fi
в существующей системе не означает,
что все сценарии подключения
уже проверены на новой установке.

---

# Part I — Audio Infrastructure

---

## 4. Linux Audio Architecture

```text
Applications
    |
    +-- Browser
    +-- Media Player
    +-- Voice Applications
    +-- Desktop Shell
    |
PipeWire
    |
    +-- PulseAudio compatibility
    +-- ALSA compatibility
    +-- Audio streams
    |
WirePlumber
    |
ALSA / Kernel Drivers
    |
Intel SOF / HD Audio
    |
    +-- Speakers
    +-- Microphone
    +-- Headphones
    +-- HDMI Audio
```

ALSA предоставляет низкоуровневую
инфраструктуру звуковых устройств.

PipeWire управляет мультимедийными потоками.

WirePlumber управляет политиками,
маршрутизацией и выбором устройств.

---

## 5. Audio Component Responsibilities

| Component | Responsibility |
| :--- | :--- |
| ALSA | Kernel audio infrastructure |
| SOF | Audio DSP firmware |
| UCM | Hardware use-case profiles |
| PipeWire | Multimedia stream processing |
| WirePlumber | Session and policy management |
| pipewire-pulse | PulseAudio compatibility |
| pipewire-alsa | ALSA application compatibility |
| wpctl | Audio control CLI |
| pavucontrol | Graphical audio control |
| Caelestia | Desktop audio interface |

Не следует устанавливать несколько
конфликтующих звуковых серверов.

---

## 6. Audio Hardware Identification

Проверяем контроллер:

```bash
lspci -nnk | grep -A 4 -i audio
```

Проверяем модули:

```bash
lsmod | grep -E 'snd|sof'
```

Проверяем сообщения ядра:

```bash
sudo journalctl -b -k | grep -Ei 'sof|snd|audio'
```

Ожидаемый контроллер:

```text
Intel Tiger Lake-LP HD Audio
PCI ID: 8086:a0c8
```

На существующей системе используется
драйвер семейства Intel SOF.

Не следует принудительно заменять
штатный драйвер без диагностики.

---

## 7. Audio Firmware

Для Intel Tiger Lake необходимо
предусмотреть соответствующую прошивку.

```bash
sudo pacman -S --needed \
    sof-firmware \
    alsa-ucm-conf \
    alsa-utils
```

Проверяем пакеты:

```bash
pacman -Q sof-firmware alsa-ucm-conf alsa-utils
```

Проверяем загрузку прошивки:

```bash
sudo journalctl -b -k | grep -Ei 'sof|firmware'
```

Если после установки прошивки
устройства не обнаруживаются,
может потребоваться перезагрузка.

Не скачивайте случайные бинарные
прошивки из неизвестных источников.

---

## 8. ALSA Device Verification

### Playback devices

```bash
aplay -l
```

### Capture devices

```bash
arecord -l
```

### Sound cards

```bash
cat /proc/asound/cards
```

### Device files

```bash
ls -l /dev/snd/
```

Если ALSA не обнаруживает
звуковую карту, необходимо
сначала проверить драйвер и прошивку.

Установка другого desktop audio applet
не исправит отсутствие устройства
на уровне ядра.

---

## 9. PipeWire Installation

После полного обновления системы:

```bash
sudo pacman -Syu
```

Устанавливаем основной стек:

```bash
sudo pacman -S --needed \
    pipewire \
    pipewire-audio \
    pipewire-pulse \
    pipewire-alsa \
    wireplumber
```

Дополнительные инструменты:

```bash
sudo pacman -S --needed \
    pavucontrol \
    alsa-utils
```

Если Pacman предлагает удалить
конфликтующий звуковой сервер,
необходимо изучить список изменений.

Не используйте принудительную
установку пакетов для обхода конфликтов.

---

## 10. PipeWire User Services

PipeWire работает в пользовательской
сессии.

Проверяем службы:

```bash
systemctl --user status pipewire.socket
systemctl --user status pipewire-pulse.socket
systemctl --user status wireplumber.service
```

Проверяем запущенные компоненты:

```bash
systemctl --user status pipewire.service
systemctl --user status pipewire-pulse.service
```

Некоторые службы активируются
через socket activation.

Если необходимые компоненты
не запускаются автоматически,
проверяем их конфигурацию и журналы.

Не запускайте PipeWire через sudo.

---

## 11. Manual Service Activation

Если штатная активация отсутствует,
можно включить соответствующие units:

```bash
systemctl --user enable --now pipewire.socket
systemctl --user enable --now pipewire-pulse.socket
systemctl --user enable --now wireplumber.service
```

Данные команды выполняются
под обычным пользователем.

Если unit является static
или уже управляется зависимостями,
не нужно создавать дополнительные
копии системных служб.

---

## 12. Audio Server Verification

```bash
wpctl status
```

```bash
pactl info
```

```bash
pw-cli info 0
```

Проверяем:

- Доступность PipeWire.
- Наличие WirePlumber.
- Наличие аудиоустройств.
- Выбранное устройство вывода.
- Выбранное устройство ввода.
- Активные мультимедийные потоки.

PulseAudio-совместимый интерфейс
не означает, что запущен
отдельный сервер PulseAudio.

---

## 13. Audio Volume Management

### Current output volume

```bash
wpctl get-volume @DEFAULT_AUDIO_SINK@
```

### Set moderate volume

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 30%
```

### Increase volume

```bash
wpctl set-volume -l 1 @DEFAULT_AUDIO_SINK@ 5%+
```

### Decrease volume

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
```

### Toggle mute

```bash
wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
```

Перед тестированием динамиков
и наушников устанавливайте
комфортную невысокую громкость.

---

## 14. Microphone Management

### Microphone volume

```bash
wpctl get-volume @DEFAULT_AUDIO_SOURCE@
```

### Set input level

```bash
wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 50%
```

### Toggle microphone mute

```bash
wpctl set-mute @DEFAULT_AUDIO_SOURCE@ toggle
```

Проверяем уровень сигнала
через pavucontrol.

Состояние микрофона необходимо
проверять отдельно от состояния
устройства вывода.

---

## 15. Default Audio Devices

Просматриваем устройства:

```bash
wpctl status
```

В выводе используются числовые ID.

Пример назначения устройства:

```bash
wpctl set-default 42
```

Число 42 приведено только
как пример.

Необходимо использовать ID
фактически обнаруженного sink
или source.

Идентификаторы могут изменяться
после перезапуска аудиосервера.

Не сохраняйте их как постоянные
аппаратные идентификаторы.

---

## 16. Speaker Verification

Перед проверкой устанавливаем
невысокую громкость.

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 20%
```

Выполняем короткий стереотест:

```bash
speaker-test -c 2 -t wav -l 1
```

Проверяем:

- Левый канал.
- Правый канал.
- Отсутствие треска.
- Отсутствие прерываний.
- Корректность громкости.

Тест можно остановить через Ctrl+C.

---

## 17. Microphone Recording Test

Записываем короткий тест:

```bash
arecord -f cd -d 5 ~/microphone-test.wav
```

Воспроизводим:

```bash
aplay ~/microphone-test.wav
```

Проверяем:

- Наличие записи.
- Разборчивость голоса.
- Уровень сигнала.
- Посторонний шум.

Если устройство по умолчанию
не соответствует встроенному микрофону,
проверяем маршрутизацию PipeWire.

Используйте собственную тестовую запись,
не записывая других людей без согласия.

---

## 18. Graphical Audio Control

Запускаем:

```bash
pavucontrol
```

Основные разделы:

| Tab | Purpose |
| :--- | :--- |
| Playback | Application audio streams |
| Recording | Application microphone streams |
| Output Devices | Speakers and headphones |
| Input Devices | Microphones |
| Configuration | Hardware profiles |

Pavucontrol сохраняется
как независимый инструмент диагностики.

Даже если аудиоинтерфейс Caelestia
не работает, пользователь должен иметь
возможность управлять звуком.

---

## 19. ALSA Mixer

При наличии звуковой карты,
но отсутствии звука:

```bash
alsamixer
```

Основные действия:

- F6 — выбор звуковой карты.
- F5 — отображение всех каналов.
- Стрелки — изменение параметров.
- M — переключение mute.
- Escape — выход.

Некоторые аппаратные каналы
необходимо оставлять
в штатном состоянии.

Не изменяйте неизвестные параметры
всех каналов одновременно.

---

## 20. Headphone Detection

Подключаем проводные наушники.

Проверяем:

```bash
wpctl status
```

```bash
pactl list sinks
```

В pavucontrol проверяем
доступные порты аудиоустройства.

Необходимо подтвердить:

- Обнаружение наушников.
- Переключение аудиовыхода.
- Корректное отключение динамиков,
  если предусмотрено оборудованием.
- Возврат к динамикам после отключения.

Фактическое поведение зависит
от аудиокодека и UCM-профилей.

---

## 21. HDMI Audio

При подключении внешнего монитора
может появиться дополнительный sink.

```bash
wpctl status
```

```bash
pactl list short sinks
```

Проверяем профиль звуковой карты
через pavucontrol.

Для презентаций необходимо выбирать:

- Динамики ноутбука.
- HDMI Audio.
- Внешнюю акустическую систему.

Изменение конфигурации дисплеев
не всегда автоматически переключает
устройство вывода звука.

Поддержка HDMI Audio зависит
от подключённого оборудования.

---

## 22. Browser Audio Verification

В браузере запускаем
обычное тестовое видео.

Проверяем:

- Наличие звука.
- Синхронизацию аудио и видео.
- Управление громкостью.
- Появление browser stream.
- Переключение устройства вывода.

```bash
wpctl status
```

Если звук не работает только
в одном приложении, проверяем
его поток и собственные настройки.

Не переустанавливаем весь audio stack
без подтверждения системной ошибки.

---

## 23. Caelestia Audio Integration

Caelestia должна использовать
существующую аудиоинфраструктуру.

```text
Caelestia Audio Controls
          |
       PipeWire
          |
      WirePlumber
          |
         ALSA
```

Проверяем через интерфейс Shell:

- Изменение громкости.
- Mute.
- Выбор устройства вывода.
- Выбор микрофона.
- Отображение медиаплеера.
- Обновление состояния устройств.

Изменения через wpctl
должны отражаться в интерфейсе.

Не устанавливаем отдельный
звуковой сервер ради исправления Shell.

---

## 24. Audio Configuration Locations

```text
/usr/share/pipewire/
/etc/pipewire/
~/.config/pipewire/

/usr/share/wireplumber/
/etc/wireplumber/
~/.config/wireplumber/
```

Для собственных настроек
предпочтительно использовать
небольшие configuration fragments.

Пример расположения:

```text
~/.config/pipewire/pipewire.conf.d/

~/.config/wireplumber/wireplumber.conf.d/
```

Системные файлы в /usr/share
управляются пакетным менеджером.

Не редактируйте их напрямую.

WirePlumber 0.5 использует
современные конфигурационные файлы
вместо старых Lua configuration scripts.

---

## 25. Audio Performance Policy

Для повседневного использования
рекомендуются штатные настройки.

Не следует без необходимости:

- Принудительно уменьшать latency.
- Устанавливать экстремально малый buffer.
- Принудительно менять sample rate.
- Отключать управление питанием.
- Устанавливать дополнительные audio servers.

Для ноутбука с двумя ядрами
приоритетами являются стабильность
и отсутствие звуковых прерываний.

Специализированное профессиональное
аудио требует отдельной настройки.

---

## 26. Audio Diagnostics

### Live processing information

```bash
pw-top
```

### Service logs

```bash
journalctl --user -b -u pipewire.service
```

```bash
journalctl --user -b -u wireplumber.service
```

```bash
journalctl --user -b -u pipewire-pulse.service
```

### Kernel logs

```bash
sudo journalctl -b -k | grep -Ei 'sof|snd|audio'
```

Если наблюдаются прерывания звука,
проверяем загрузку CPU,
потребление памяти и ошибки audio graph.

---

## 27. Audio Service Recovery

Перед перезапуском необходимо
завершить активные записи
и сохранить работу.

```bash
systemctl --user restart \
    pipewire.service \
    pipewire-pulse.service \
    wireplumber.service
```

Проверяем:

```bash
wpctl status
```

Перезапуск может временно
прервать воспроизведение
и активные аудиопотоки.

Не используйте его как постоянную
замену устранению причины неисправности.

---

## 28. Troubleshooting — Dummy Output

Если отображается только Dummy Output:

```bash
aplay -l
cat /proc/asound/cards
```

```bash
pacman -Q sof-firmware alsa-ucm-conf
```

```bash
wpctl status
```

```bash
sudo journalctl -b -k | grep -Ei 'sof|snd|firmware'
```

Возможные причины:

- Отсутствующая прошивка.
- Ошибка загрузки драйвера.
- Некорректный профиль звуковой карты.
- Неактивный WirePlumber.
- Недоступность устройства.

Не добавляйте экспериментальные
параметры snd-intel-dspcfg
без подтверждённой необходимости.

---

## 29. Troubleshooting — Microphone Missing

Проверяем:

```bash
arecord -l
```

```bash
wpctl status
```

В pavucontrol проверяем:

- Input Devices.
- Configuration.
- Recording.
- Microphone mute.
- Hardware profile.

Также необходимо проверить
аппаратную кнопку отключения микрофона,
если она присутствует.

Не отключайте системные механизмы
разрешений и приватности.

---

# Part II — Bluetooth

---

## 30. Bluetooth Architecture

```text
Bluetooth Device
       |
Bluetooth Controller
       |
Linux Bluetooth Drivers
       |
BlueZ
       |
PipeWire / WirePlumber
       |
Caelestia / Applications
```

Bluetooth может использоваться
для аудио, устройств ввода
и других поддерживаемых профилей.

---

## 31. Bluetooth Hardware Detection

```bash
lsusb
```

```bash
rfkill list
```

```bash
sudo journalctl -b -k | grep -Ei 'bluetooth|btusb'
```

Наличие Bluetooth-контроллера
на целевом ноутбуке требует проверки.

Не следует считать его
работоспособным только
на основании модели Wi-Fi-адаптера.

---

## 32. BlueZ Installation

Если Bluetooth требуется:

```bash
sudo pacman -S --needed bluez bluez-utils
```

Включаем службу:

```bash
sudo systemctl enable --now bluetooth.service
```

Проверяем:

```bash
systemctl status bluetooth.service
bluetoothctl list
bluetoothctl show
```

Если контроллер не обнаружен,
проверяем rfkill, драйвер
и аппаратное обеспечение.

---

## 33. Bluetooth Pairing

Запускаем интерактивный клиент:

```bash
bluetoothctl
```

Внутри bluetoothctl:

```text
power on
agent on
default-agent
scan on
```

Переводим собственное устройство
в режим сопряжения.

После обнаружения используем
его фактический Bluetooth-адрес:

```text
pair AA:BB:CC:DD:EE:FF
connect AA:BB:CC:DD:EE:FF
```

Указанный адрес является примером.

Для собственного доверенного устройства
при необходимости:

```text
trust AA:BB:CC:DD:EE:FF
```

Завершаем сканирование:

```text
scan off
exit
```

Подтверждайте только сопряжение
с известным устройством.

---

## 34. Bluetooth Audio Profiles

| Profile | Purpose |
| :--- | :--- |
| A2DP | High-quality audio playback |
| HFP/HSP | Headset audio and microphone |
| Other supported profiles | Device-dependent |

При использовании микрофона
гарнитуры качество воспроизведения
может измениться из-за профиля связи.

Проверяем профили через pavucontrol.

Поддерживаемые кодеки зависят
от устройства и версии PipeWire.

---

## 35. Bluetooth Recovery

Проверяем:

```bash
rfkill list
systemctl status bluetooth.service
bluetoothctl show
wpctl status
```

При программной блокировке:

```bash
sudo rfkill unblock bluetooth
```

Если служба неисправна,
после завершения активных подключений:

```bash
sudo systemctl restart bluetooth.service
```

Перезапуск может отключить
Bluetooth-наушники, мышь
и клавиатуру.

---

# Part III — Network Infrastructure

---

## 36. Network Architecture

```text
Applications
      |
TCP/IP and DNS
      |
NetworkManager
      |
      +-- Wi-Fi / iwlwifi
      |
      +-- Ethernet / r8169
      |
      +-- USB tethering / ipheth
      |
Network Devices
      |
Router / Mobile Hotspot
      |
Internet
```

NetworkManager является основным
менеджером сетевых подключений.

Необходимо избегать конфликтующих
сетевых служб на одном интерфейсе.

---

## 37. Network Package Installation

```bash
sudo pacman -S --needed \
    networkmanager \
    linux-firmware \
    iproute2 \
    iputils \
    iw \
    wireless-regdb \
    bind \
    curl \
    ethtool
```

Дополнительные инструменты:

```bash
sudo pacman -S --needed \
    network-manager-applet \
    traceroute
```

NetworkManager включает CLI nmcli
и текстовый интерфейс nmtui.

Графический applet необязателен,
если сетевые функции Caelestia
работают корректно.

---

## 38. NetworkManager Service

Проверяем:

```bash
systemctl status NetworkManager
```

Если выбранная служба
не включена:

```bash
sudo systemctl enable --now NetworkManager
```

Проверяем:

```bash
systemctl is-active NetworkManager
systemctl is-enabled NetworkManager
```

Не отключайте другие сетевые службы,
пока не определена их роль.

Особенно важно учитывать
виртуальные сетевые интерфейсы.

---

## 39. Network Interfaces

```bash
nmcli device status
```

```bash
ip -brief link
```

```bash
ip -brief address
```

На существующем ноутбуке
наблюдались следующие интерфейсы:

| Interface | Role |
| :--- | :--- |
| lo | Local loopback |
| enp1s0 | Ethernet |
| wlan0 | Wi-Fi |
| p2p-dev-wlan0 | Wi-Fi peer-to-peer device |

В новой системе имена
могут отличаться.

Используйте фактические значения.

---

## 40. NetworkManager Device States

| State | Meaning |
| :--- | :--- |
| connected | Active connection |
| connecting | Connection in progress |
| disconnected | Available, not connected |
| unavailable | Device cannot currently connect |
| unmanaged | Not managed by NetworkManager |

Состояние unavailable
не всегда означает поломку драйвера.

Например, Ethernet без кабеля
может отображаться как unavailable.

Для Wi-Fi необходимо проверить
радиомодуль, rfkill и доступность устройства.

---

## 41. Intel Wi-Fi AX201

Целевой контроллер:

```text
Intel Wi-Fi 6 AX201
PCI ID: 8086:a0f0
Driver: iwlwifi
```

Проверяем:

```bash
lspci -nnk | grep -A 4 -i 'Network controller'
```

```bash
lsmod | grep iwlwifi
```

```bash
sudo journalctl -b -k | grep -i iwlwifi
```

Отдельный проприетарный драйвер
для штатной конфигурации
обычно не требуется.

---

## 42. Wireless Radio Status

```bash
nmcli radio
rfkill list
```

Включаем Wi-Fi:

```bash
nmcli radio wifi on
```

Если устройство программно
заблокировано:

```bash
sudo rfkill unblock wifi
```

Аппаратная блокировка
может потребовать проверки:

- Airplane mode.
- Функциональных клавиш Lenovo.
- BIOS/UEFI.
- Аппаратного состояния контроллера.

Команда rfkill unblock
не устраняет аппаратную блокировку.

---

## 43. Wi-Fi Network Discovery

```bash
nmcli device wifi list
```

Принудительное обновление списка:

```bash
nmcli device wifi rescan
```

```bash
nmcli device wifi list
```

Основные показатели:

| Field | Purpose |
| :--- | :--- |
| SSID | Network name |
| BSSID | Access point identifier |
| CHAN | Wireless channel |
| RATE | Advertised link rate |
| SIGNAL | Signal quality indicator |
| SECURITY | Authentication type |

Не следует подключаться
к неизвестной сети только
из-за высокого уровня сигнала.

---

## 44. Wi-Fi Connection

Подключение к собственной сети:

```bash
nmcli --ask device wifi connect "YOUR_WIFI_NAME"
```

Пароль вводится интерактивно.

После подключения:

```bash
nmcli device status
ip route
```

Не передавайте пароль
открытым аргументом команды,
если можно использовать --ask.

Это уменьшает риск сохранения
пароля в истории терминала.

---

## 45. Saved Connection Profiles

Просматриваем сохранённые профили:

```bash
nmcli connection show
```

Просматриваем активные подключения:

```bash
nmcli connection show --active
```

Активируем существующий профиль:

```bash
nmcli --ask connection up id "PROFILE_NAME"
```

Имя профиля и SSID
могут отличаться.

Перед подключением необходимо
определить правильное имя.

---

## 46. Automatic Reconnection

Для собственной доверенной сети:

```bash
nmcli connection modify "PROFILE_NAME" connection.autoconnect yes
```

Проверяем:

```bash
nmcli -g connection.autoconnect connection show "PROFILE_NAME"
```

Не включайте автоматическое подключение
к неизвестным публичным сетям.

Для мобильной точки доступа
автоматическое подключение
может расходовать мобильный трафик.

---

## 47. Text User Interface

При неисправности графической оболочки:

```bash
nmtui
```

Основные функции:

- Edit a connection.
- Activate a connection.
- Set system hostname.

Nmtui доступен из TTY.

Он позволяет управлять сетью,
даже если Hyprland или Caelestia
не запускаются.

---

## 48. Graphical Network Interface

Дополнительный интерфейс:

```bash
nm-connection-editor
```

Может использоваться
для редактирования профилей.

При необходимости запускается:

```bash
nm-applet
```

Наличие applet не означает,
что должен работать второй
экземпляр NetworkManager.

Caelestia остаётся основным
пользовательским интерфейсом.

---

# Part IV — Ethernet

---

## 49. Realtek Ethernet Driver

Целевой контроллер:

```text
Realtek RTL8111/8168/8211/8411
PCI ID: 10ec:8168
Current driver: r8169
```

Проверяем:

```bash
lspci -nnk | grep -A 4 -i ethernet
```

```bash
lsmod | grep r8169
```

```bash
sudo journalctl -b -k | grep -i r8169
```

Если r8169 работает корректно,
устанавливать альтернативный r8168
без необходимости не следует.

---

## 50. Ethernet Connection

Подключаем сетевой кабель
к доверенной сети.

Проверяем:

```bash
nmcli device status
```

```bash
ip -brief address
```

Для обнаруженного интерфейса,
например enp1s0:

```bash
nmcli device connect enp1s0
```

Данная команда может создать
стандартный профиль подключения,
если подходящего профиля нет.

---

## 51. Physical Link Verification

```bash
sudo ethtool enp1s0
```

Проверяем:

- Link detected.
- Speed.
- Duplex.
- Auto-negotiation.

Имя интерфейса должно
соответствовать фактическому.

Если физическое соединение отсутствует,
сначала проверяем кабель,
порт маршрутизатора и разъём ноутбука.

Не принуждаем скорость интерфейса
без обоснованной необходимости.

---

# Part V — iPhone Mobile Hotspot

---

## 52. Mobile Connectivity Strategy

Предусматриваются два варианта:

```text
iPhone
  |
  +-- Wi-Fi Personal Hotspot
  |
  +-- USB Personal Hotspot
```

Wi-Fi является основным вариантом.

USB tethering сохраняется
как дополнительный способ подключения,
если обычный Wi-Fi недоступен.

Необходимо учитывать условия
мобильного тарифа и расход трафика.

---

## 53. iPhone Wi-Fi Hotspot

На iPhone:

1. Открыть настройки.
2. Проверить мобильные данные.
3. Открыть Personal Hotspot.
4. Разрешить подключение других устройств.
5. При проблемах обнаружения проверить
   Maximize Compatibility, если доступно.

На Arch Linux:

```bash
nmcli networking on
nmcli radio wifi on
```

```bash
nmcli device wifi rescan
nmcli device wifi list
```

Подключаемся:

```bash
nmcli --ask device wifi connect "YOUR_IPHONE_NAME"
```

После подключения:

```bash
nmcli device status
ip route
curl -I https://archlinux.org
```

Не публикуйте имя личного устройства
и пароль точки доступа.

---

## 54. Existing iPhone Connection Profile

Если iPhone ранее подключался:

```bash
nmcli connection show
```

Находим соответствующий профиль.

```bash
nmcli --ask connection up id "IPHONE_PROFILE"
```

Если пароль изменился,
может потребоваться обновление
учётных данных подключения.

Не удаляйте сохранённый профиль
до проверки его параметров.

---

## 55. Wi-Fi Recovery Scenario

На существующей системе CachyOS
наблюдалось состояние unavailable
для сетевых интерфейсов.

Рекомендуемый порядок восстановления:

### Step 1 — Inspect

```bash
nmcli device status
nmcli networking
nmcli radio
rfkill list
```

### Step 2 — Enable networking

```bash
nmcli networking on
nmcli radio wifi on
```

### Step 3 — Remove software Wi-Fi block

Если присутствует soft block:

```bash
sudo rfkill unblock wifi
```

### Step 4 — Rescan

```bash
nmcli device wifi rescan
nmcli device wifi list
```

### Step 5 — Reconnect

```bash
nmcli --ask connection up id "IPHONE_PROFILE"
```

Или подключаемся к новой сети:

```bash
nmcli --ask device wifi connect "YOUR_IPHONE_NAME"
```

### Step 6 — Verify

```bash
nmcli device status
ip route
getent hosts archlinux.org
curl -I https://archlinux.org
```

Не перезапускайте NetworkManager,
если соединение уже восстановлено.

Данный сценарий является
диагностической последовательностью,
а не подтверждением точной причины
предыдущей неисправности.

---

## 56. USB Tethering Preparation

Для поддержки iPhone через USB
могут потребоваться:

```bash
sudo pacman -S --needed \
    usbmuxd \
    libimobiledevice
```

Проверяем наличие kernel module:

```bash
modinfo ipheth
```

Драйвер ipheth входит
в состав ядра Linux.

Рекомендуется установить необходимые
пакеты заранее, пока доступен интернет.

USB tethering на целевом ноутбуке
пока не тестировался.

---

## 57. USB Tethering Connection

1. Включить Personal Hotspot на iPhone.
2. Подключить исправный USB-кабель
   с поддержкой передачи данных.
3. Разблокировать собственный iPhone.
4. Подтвердить доверие своему компьютеру,
   если появится соответствующий запрос.

Проверяем:

```bash
lsusb
```

```bash
ip link
nmcli device status
```

При необходимости:

```bash
idevicepair pair
```

```bash
idevicepair validate
```

После успешного обнаружения
может появиться новый Ethernet-интерфейс.

Используем его фактическое имя:

```bash
nmcli device connect USB_INTERFACE
```

Не используйте USB_INTERFACE
как буквальное имя устройства.

---

## 58. USB Tethering Troubleshooting

Проверяем:

```bash
lsusb
lsmod | grep ipheth
systemctl status usbmuxd.service
```

Проверяем журналы:

```bash
sudo journalctl -b -k | grep -Ei 'ipheth|usb'
```

Если модуль доступен,
но не загружен:

```bash
sudo modprobe ipheth
```

Возможные причины неисправности:

- Кабель предназначен только для зарядки.
- Не подтверждено доверие компьютеру.
- Personal Hotspot отключён.
- Не установлены необходимые пакеты.
- Устройство не обнаружено ядром.
- Мобильный тариф ограничивает tethering.

Не изменяйте случайные параметры
USB-подсистемы.

---

# Part VI — Internet Diagnostics

---

## 59. Connectivity Layers

```text
Layer 1 — Hardware
Layer 2 — Driver and link
Layer 3 — IP address
Layer 4 — Routing
Layer 5 — DNS
Layer 6 — Application connectivity
```

Это практическая диагностическая схема,
а не формальное представление OSI.

Проверяем каждый уровень последовательно.

---

## 60. IP Address Verification

```bash
ip -brief address
```

```bash
nmcli device show
```

Проверяем:

- Назначен ли IP-адрес.
- Какой интерфейс активен.
- Получена ли конфигурация DHCP.
- Доступен ли шлюз.

Наличие IP-адреса само по себе
не гарантирует доступ к интернету.

---

## 61. Routing Verification

```bash
ip route
```

```bash
ip route get 1.1.1.1
```

Проверяем:

- Default route.
- Active interface.
- Gateway.
- Route metric.

При наличии нескольких подключений
маршрут может использовать
не тот интерфейс, который ожидался.

---

## 62. DNS Verification

```bash
getent hosts archlinux.org
```

```bash
dig archlinux.org
```

Проверяем DNS NetworkManager:

```bash
nmcli device show
```

Проверяем:

```bash
ls -l /etc/resolv.conf
```

Если используется systemd-resolved:

```bash
resolvectl status
```

Не следует заменять resolv.conf
без определения того,
какая служба им управляет.

---

## 63. HTTPS Verification

```bash
curl -I https://archlinux.org
```

```bash
curl -I https://github.com
```

Если DNS работает,
но HTTPS недоступен,
проверяем:

- System time.
- Proxy configuration.
- Captive portal.
- Certificate validation.
- Firewall.
- Network routing.

Не отключайте проверку TLS
для постоянного обхода ошибок.

---

## 64. Network Latency

```bash
ping -c 5 1.1.1.1
```

```bash
ping -c 5 archlinux.org
```

Сравниваем:

- Round-trip time.
- Packet loss.
- Connection stability.

Некоторые сети блокируют ICMP.

Отсутствие ответа ping
не является окончательным
доказательством отсутствия интернета.

---

## 65. Route Diagnostics

При необходимости:

```bash
traceroute archlinux.org
```

Результаты могут содержать
неотвечающие промежуточные узлы.

Это не обязательно означает
неисправность маршрута.

Не используйте traceroute
как единственное средство диагностики.

---

## 66. NetworkManager Logs

```bash
sudo journalctl -b -u NetworkManager
```

Последние сообщения:

```bash
sudo journalctl -b -u NetworkManager -n 100
```

Наблюдение в реальном времени:

```bash
sudo journalctl -f -u NetworkManager
```

Для завершения:

```text
Ctrl+C
```

Журналы могут содержать
имена сетей, MAC-адреса
и другие персональные сведения.

Проверяйте их перед публикацией.

---

## 67. Network Service Recovery

Если NetworkManager действительно
перестал корректно работать:

```bash
sudo systemctl restart NetworkManager
```

Проверяем:

```bash
nmcli device status
```

Перезапуск отключает
активные сетевые подключения.

Не выполняйте его во время:

- Загрузки важных файлов.
- Обновления системы.
- Удалённой административной сессии.
- Активной локальной викторины.
- Передачи учебной презентации.

---

# Part VII — Local Development Network

---

## 68. Development Network Architecture

Для локальных проектов
предусматриваются два режима.

### Localhost mode

```text
Browser
   |
127.0.0.1
   |
Local Development Server
```

Сервер доступен только
на самом компьютере.

### LAN mode

```text
Lenovo Laptop
   |
Trusted Local Network
   |
    +-- Smartphone
    +-- Tablet
    +-- Another Computer
```

LAN mode используется
для тестирования приложений
на других устройствах.

---

## 69. Localhost and LAN Addresses

| Address | Purpose |
| :--- | :--- |
| 127.0.0.1 | Local IPv4 loopback |
| ::1 | Local IPv6 loopback |
| 0.0.0.0 | Bind to all IPv4 interfaces |
| LAN IP | Address on local network |

0.0.0.0 является адресом привязки
серверного приложения.

Для открытия приложения в браузере
другого устройства используется
фактический LAN IP компьютера.

---

## 70. Determine Local IP

```bash
ip -brief address
```

```bash
hostname -I
```

Если присутствует несколько
сетевых интерфейсов, необходимо
выбрать адрес доверенной локальной сети.

Не следует публиковать
личные сетевые сведения
без необходимости.

---

## 71. Vite Development Server

Обычный локальный запуск:

```bash
npm run dev
```

Для тестирования в собственной
доверенной локальной сети:

```bash
npm run dev -- --host 0.0.0.0
```

Пример URL:

```text
http://192.168.1.100:5173
```

IP и порт необходимо заменить
фактическими значениями.

Не открывайте dev server
в неизвестной публичной сети.

Не отключайте проверки хостов Vite
для обхода ошибок доступа.

---

## 72. Python Local Server

Для запуска тестового HTTP-сервера
из отдельной директории
с публичными учебными файлами:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Для временной проверки
в доверенной локальной сети:

```bash
python -m http.server 8000 --bind 0.0.0.0
```

Не запускайте такой сервер
из домашней директории,
каталога с ключами или документами.

Встроенный сервер Python
не предназначен для production.

---

## 73. Local Quiz Applications

Для локальных систем тестирования
и учебных викторин необходимо:

- Определить активный LAN IP.
- Проверить выбранный порт.
- Проверить доступность сервера.
- Подключить участников
  к разрешённой локальной сети.
- Проверить WebSocket connectivity.
- Проверить QR-ссылку.
- Ограничить доступ к панели ведущего.

Не следует считать,
что одна Wi-Fi сеть гарантирует
возможность прямого общения устройств.

Некоторые сети используют
client isolation.

---

## 74. Listening Ports

Проверяем:

```bash
ss -lnt
```

Для просмотра процессов:

```bash
ss -lntp
```

Примеры портов проектов:

| Port | Example application |
| :--- | :--- |
| 5173 | Vite development server |
| 8000 | Python development server |
| 8787 | Local API server |

Порты являются примерами.

Фактическая конфигурация
определяется конкретным проектом.

---

## 75. Firewall Policy

Если ранее установлен UFW:

```bash
sudo ufw status verbose
```

Не отключайте firewall полностью
ради одного приложения.

Пример ограниченного правила
для доверенной локальной подсети:

```bash
sudo ufw allow in on wlan0 \
    from 192.168.1.0/24 \
    to any port 8787 proto tcp
```

Интерфейс, подсеть и порт
являются примерами.

Перед применением необходимо
определить фактические значения.

После завершения тестирования
просматриваем правила:

```bash
sudo ufw status numbered
```

Удаляем только временное правило,
которое больше не требуется.

Не открывайте сервер разработки
в публичный интернет.

---

## 76. Network Security

Основные принципы:

- Использовать доверенные сети.
- Не публиковать сетевые пароли.
- Не открывать ненужные порты.
- Не отключать firewall без причины.
- Не запускать development servers
  с административными правами.
- Не сохранять credentials в Git.
- Не включать SSH-сервер без необходимости.
- Проверять разрешения учебной сети.

Локальная сеть не является
автоматически доверенной средой.

---

# Part VIII — Integration and Validation

---

## 77. Caelestia Network Integration

Caelestia должна отражать
состояние NetworkManager.

Проверяем:

```bash
nmcli device status
```

```bash
nmcli connection show --active
```

Через интерфейс Caelestia проверяем:

- Wi-Fi state.
- Connected network.
- Signal information.
- Network discovery.
- Connection selection.
- Ethernet state.
- Reconnection.

При неисправности Shell
сохраняем возможность использования
nmcli и nmtui.

---

## 78. Recovery Tools

| Function | Primary tool | Recovery tool |
| :--- | :--- | :--- |
| Volume | Caelestia | wpctl |
| Audio profiles | Caelestia | pavucontrol |
| Wi-Fi | Caelestia | nmcli |
| Network profiles | Caelestia | nmtui |
| Bluetooth | Caelestia | bluetoothctl |
| Audio diagnostics | PipeWire | pw-top |
| Network diagnostics | NetworkManager | ip |
| System logs | systemd | journalctl |

Системные функции должны оставаться
доступными независимо от Shell.

---

## 79. Read-only Audio Health Check

Следующие команды предназначены
для диагностики.

```bash
printf '\n--- Audio hardware ---\n'
lspci -nnk | grep -A 4 -i audio

printf '\n--- ALSA cards ---\n'
cat /proc/asound/cards

printf '\n--- PipeWire ---\n'
wpctl status

printf '\n--- Audio services ---\n'
systemctl --user is-active pipewire.service
systemctl --user is-active wireplumber.service
systemctl --user is-active pipewire-pulse.service
```

Данный блок не изменяет
конфигурацию аудиосистемы.

---

## 80. Read-only Network Health Check

```bash
printf '\n--- Network devices ---\n'
nmcli device status

printf '\n--- Radio status ---\n'
nmcli radio
rfkill list

printf '\n--- IP addresses ---\n'
ip -brief address

printf '\n--- Routes ---\n'
ip route

printf '\n--- DNS ---\n'
getent hosts archlinux.org

printf '\n--- HTTPS ---\n'
curl -I --max-time 15 https://archlinux.org
```

Этот блок не меняет
сетевые настройки.

HTTPS-проверка выполняет
обычный внешний запрос.

Вывод необходимо проверять
перед публикацией.

---

## 81. Required Package Summary

### Audio

```text
pipewire
pipewire-audio
pipewire-pulse
pipewire-alsa
wireplumber
alsa-utils
alsa-ucm-conf
sof-firmware
pavucontrol
```

### Networking

```text
networkmanager
linux-firmware
iproute2
iputils
iw
wireless-regdb
bind
curl
ethtool
```

### Optional Bluetooth

```text
bluez
bluez-utils
```

### Optional iPhone USB support

```text
usbmuxd
libimobiledevice
```

### Optional network utilities

```text
network-manager-applet
traceroute
```

Данный набор использует
официальные пакеты Arch Linux.

Перед установкой необходимо
проверить актуальную доступность.

---

## 82. Service Ownership

| Unit | Scope | Policy |
| :--- | :--- | :--- |
| NetworkManager.service | System | Required |
| bluetooth.service | System | If Bluetooth required |
| usbmuxd.service | System | Device-dependent |
| pipewire.service | User | Required for desktop audio |
| pipewire-pulse.service | User | Compatibility |
| wireplumber.service | User | Required |
| xdg-desktop-portal | User | Desktop integration |

Не все службы требуют
ручного постоянного включения.

Некоторые активируются автоматически
через sockets, D-Bus, udev
или зависимости systemd.

---

## 83. Hardware-independent Components

Следующие разделы могут быть
использованы в будущей Universal Edition:

- PipeWire architecture.
- WirePlumber configuration.
- NetworkManager.
- Bluetooth.
- Mobile hotspot.
- Local development networks.
- Audio routing.
- Firewall policy.
- Connectivity diagnostics.

Следующие компоненты относятся
к аппаратному профилю Lenovo:

- Intel AX201.
- iwlwifi diagnostics.
- Intel Tiger Lake SOF.
- Realtek RTL8111/8168.
- r8169 diagnostics.
- Previously observed interface names.

При создании универсального руководства
эти категории необходимо разделить.

---

## 84. Test Matrix

| Test | CachyOS evidence | New Arch Linux |
| :--- | :--- | :--- |
| Audio controller detected | Confirmed | Pending |
| SOF driver detected | Confirmed | Pending |
| Speakers | Not recorded | Pending |
| Microphone | Not recorded | Pending |
| Headphones | Not recorded | Pending |
| HDMI Audio | Not recorded | Pending |
| Bluetooth | Not recorded | Pending |
| Intel AX201 detected | Confirmed | Pending |
| Ethernet controller detected | Confirmed | Pending |
| iPhone Wi-Fi connection | Successful | Pending |
| iPhone USB connection | Not tested | Pending |
| Caelestia audio controls | Not recorded | Pending |
| Caelestia network controls | Not recorded | Pending |

Не следует заполнять таблицу
предполагаемыми результатами.

---

## 85. Acceptance Criteria

| Component | Requirement |
| :--- | :--- |
| ALSA | Sound card detected |
| SOF | Required firmware available |
| PipeWire | Operational |
| WirePlumber | Operational |
| Speakers | Verified |
| Microphone | Verified |
| Headphones | Verified if available |
| Bluetooth | Verified if available |
| HDMI Audio | Verified if available |
| NetworkManager | Operational |
| Wi-Fi | Operational |
| Ethernet | Tested if available |
| DNS | Operational |
| HTTPS | Operational |
| iPhone Wi-Fi | Tested |
| iPhone USB | Tested if required |
| Local development network | Verified |
| Caelestia integration | Verified |
| Recovery tools | Available |

---

## 86. Final Checklist

### Audio

- [ ] Intel audio controller detected.
- [ ] SOF firmware verified.
- [ ] ALSA devices detected.
- [ ] PipeWire operational.
- [ ] WirePlumber operational.
- [ ] Speakers tested.
- [ ] Microphone tested.
- [ ] Headphones tested if available.
- [ ] HDMI Audio tested if available.
- [ ] No conflicting audio services.

### Bluetooth

- [ ] Bluetooth controller verified.
- [ ] BlueZ installed if required.
- [ ] Device pairing tested.
- [ ] Bluetooth audio profiles checked.
- [ ] Reconnection tested.

### Networking

- [ ] NetworkManager operational.
- [ ] Intel AX201 detected.
- [ ] Wi-Fi connection verified.
- [ ] Ethernet controller detected.
- [ ] Ethernet tested if available.
- [ ] DNS verified.
- [ ] HTTPS verified.
- [ ] Recovery procedure documented.

### Mobile connectivity

- [ ] iPhone Wi-Fi hotspot tested.
- [ ] Existing connection profiles checked.
- [ ] USB support installed if required.
- [ ] USB tethering tested if required.

### Development

- [ ] Localhost server tested.
- [ ] LAN server tested.
- [ ] Firewall rules reviewed.
- [ ] WebSocket connectivity tested if required.
- [ ] Temporary access rules reviewed.

### Caelestia

- [ ] Audio controls operational.
- [ ] Microphone controls operational.
- [ ] Network controls operational.
- [ ] Bluetooth controls verified.
- [ ] Independent recovery tools available.

---

## 87. Next Stage

[10 — Power Management](10-power-management.md)

Следующая глава будет посвящена:

- Intel P-State.
- CPU frequency scaling.
- Power Profiles Daemon.
- Battery diagnostics.
- Suspend and resume.
- Lid switch behavior.
- Display power management.
- Thermal monitoring.
- Energy efficiency.
- Caelestia power integration.

Цель — стабильное управление питанием
без отключения штатных механизмов
защиты оборудования.

---

## 88. Official References

### Audio

- [ArchWiki — PipeWire](https://wiki.archlinux.org/title/PipeWire)
- [ArchWiki — PipeWire Troubleshooting](https://wiki.archlinux.org/title/PipeWire/Troubleshooting)
- [ArchWiki — ALSA](https://wiki.archlinux.org/title/Advanced_Linux_Sound_Architecture)
- [ArchWiki — WirePlumber](https://wiki.archlinux.org/title/WirePlumber)
- [PipeWire Documentation](https://docs.pipewire.org/)
- [WirePlumber Documentation](https://pipewire.pages.freedesktop.org/wireplumber/)
- [wpctl Manual](https://pipewire.pages.freedesktop.org/wireplumber/man/wpctl.html)
- [Sound Open Firmware](https://www.sofproject.org/)

### Bluetooth

- [ArchWiki — Bluetooth](https://wiki.archlinux.org/title/Bluetooth)
- [ArchWiki — Bluetooth Headset](https://wiki.archlinux.org/title/Bluetooth_headset)

### Network

- [ArchWiki — NetworkManager](https://wiki.archlinux.org/title/NetworkManager)
- [ArchWiki — Network Configuration](https://wiki.archlinux.org/title/Network_configuration)
- [ArchWiki — iPhone Tethering](https://wiki.archlinux.org/title/IPhone_tethering)
- [NetworkManager nmcli Reference](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nmcli.html)
- [ArchWiki — Uncomplicated Firewall](https://wiki.archlinux.org/title/Uncomplicated_Firewall)

### Desktop

- [Caelestia Shell](https://github.com/caelestia-dots/shell)
- [Hyprland Wiki](https://wiki.hypr.land/)
- [Arch Linux Package Database](https://archlinux.org/packages/)

---

<div align="center">

**ARCH LINUX × HYPRLAND × CAELESTIA**

Audio and Network Infrastructure · Chapter 09

Reliable Connectivity. Native Multimedia. Independent Recovery.

[← Caelestia Shell](08-caelestia.md) |
[Main README](../README.md) |
[Next Chapter →](10-power-management.md)

</div>
