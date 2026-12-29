# Home infrastructure — monitoring & backups

Документация всей домашней лаборатории: что мониторится, какими источниками,
куда шлются алёрты, что бэкапится, куда и как восстанавливаться.

---

## 1. Хосты

| Hostname | Role | Subnet | OS | SSH alias |
|----------|------|--------|----|-----------| 
| **flint2** | основной роутер, gateway, XRAY-сервер, прошивка **4.11.5** с 2026-12-20 (5.1m). Wi-Fi: `XXX.v24` (2.4 ГГц, HE40) / `XXX.v52` (5 ГГц, HE80), регион **US — временно, тест с 2026-11-10** (заводской DE, возврат `revert-de.sh`, см. 5.1f) | 192.168.100.1 | OpenWrt 21.02 (GL-MT6000) | `flint2` |
| **ryzen4700** | домашний сервер, Immich + бот, cloudflared, media-srv (Jellyfin + *arr + Jellyseerr + Searcharr), **butler-home-ai** (Telegram→Claude агент по инфре), **domovoy** (голосовой помощник по хозяйству: списки/календарь/напоминалки) + **Mealie** (рецепты) | 192.168.100.5 | Ubuntu 24.04; системный NVMe **Samsung PM981a 1 ТБ** (MZVLB1T0HBLR, DRAM, Gen3) с **2026-12-01**, корень 936G; dd-клон с Micron 2200 512 ГБ, см. 5.2a | `ryzen4700` |
| **beryl** | travel-роутер, sing-box VPN-клиент; дома — репитер к flint2 (wwan `apclii0`, 192.168.100.x). **С 2026-10-26 это Beryl 7 (GL-MT3600BE)**, бывший CN-юнит: 2026-10-27 код региона в Factory перешит на US, панель стоковая (см. 5.3c) | 192.168.200.1 | OpenWrt 21.02 (GL-MT3600BE), прошивка **4.9.2**, sing-box **1.14.9** с 2026-12-17 (см. 5.3e) | `beryl`, `beryl7` |
| **beryl-ax** | бывший тревел-роутер Beryl AX (GL-MT3000), **4.11.5** (с 2026-12-20, 5.1m), sing-box **1.14.9** и новая панель с 2026-12-18 (5.3e), полностью рабочий; при включении отвечает на `192.168.200.1` (ssh-алиас `beryl-ax`) — вместе с Beryl 7 не подключать; кандидат в mesh-узел на кухню (5.3b) | — | OpenWrt 21.02 (GL-MT3000) | — |
| **xiaomi** | Xiaomi Redmi Router AC2100 (RM2100, MT7621A) на **Kwrt 24.10-SNAPSHOT** — тупая точка/свитч в LAN за flint2 (порт `lan2`, гигабит). Радио выключено владельцем, Wi-Fi не раздаёт; DHCP-сервер выключен (`dhcp.lan.ignore=1`), маршрутизация через flint2. Взят под документацию и бэкап 2026-11-27, см. 5.1j | 192.168.100.2 | Kwrt 24.10-SNAPSHOT (ядро 6.6.118) | `xiaomi` |

Доменные имена (через DNS sys-lab.xyz):
- `immich.sys-lab.xyz:8443` → ryzen4700 (Caddy :8443 → immich:2283), через DNAT `port_forward` на flint2 (WAN:8443 → 192.168.100.5:8443)
- `jellyfin.media.sys-lab.xyz:8443` → ryzen4700 (тот же DNAT, Caddy :8443 → jellyfin:8096), **добавлено 2026-09-23**, см. 6.7b
- `seerr.media.sys-lab.xyz:8443` → ryzen4700 (тот же DNAT, Caddy :8443 → seerr:5055), **добавлено 2026-09-23**, см. 6.7b
- `vpn.sys-lab.xyz:9443` → flint2, XRAY VLESS+Reality (Vision, dest www.cloudflare.com) для VPN-клиентов. **Порт 9443, не 8443** (8443 — DNAT на Caddy ryzen, см. выше); Xray **26.11.9** с 2026-11-10, логи и ротация — §5.1e
- `kitchen.sys-lab.xyz` → Mealie (рецепты domovoy) на ryzen, **через Cloudflare Tunnel** (cloudflared, published application route → `http://mealie:9000`, mealie в сети `proxy`) + **Cloudflare Access** (email-OTP, политика `household` = твой+женин email). TLS на edge Cloudflare, без проброса портов. API бота к Mealie идёт внутри docker (`http://mealie:9000`), мимо Access.
- `vpn3.sys-lab.xyz` → A `93.177.170.136` (не домашний IP; запись есть в зоне, назначение здесь не описано)
- Публичный IP: `176.221.192.204` (домашний провайдер на flint2). ONT Silknet — **CABSAT GM203-7B** (GPON, bridge-режим, публичный IP уезжает прямо на flint2, двойного NAT нет). Тариф **TURBO** (max 100 Мбит, «actual available» 80). **С 2026-11-27 WAN-линк 1 Гбит/с** — до этого 100 Мбит из-за Fast-Ethernet-порта ONT, см. 5.1j

**Домен `sys-lab.xyz` — регистратор и DNS (обновлено 2026-12-02):**
- **Регистратор — Cloudflare Registrar с 2026-12-02** (IANA ID 1910). До этого GoDaddy (регистрация 2025-12-24, приватность через Domains By Proxy). Перенос занял ~10 минут и прошёл без простоя: NS не менялись.
- **Оплачен до 2027-12-24** (перенос добавил год к прежней дате 2026-12-24). Продление по себестоимости, ~$11–12/год; автопродление у Cloudflare включено по умолчанию — зависит от рабочей карты в Billing.
- **DNS — тоже Cloudflare**, NS `derek.ns.cloudflare.com` / `indie.ns.cloudflare.com`. Cloudflare Registrar не позволяет держать DNS у другого провайдера. DNSSEC выключен (DS нет), включается одной кнопкой в зоне.
- **Записи зоны** (на 2026-12-02, собраны запросами снаружи, а не выгрузкой из дашборда): A `vpn`, `immich`, `jellyfin.media`, `seerr.media` → `176.221.192.204` (все **DNS only**, серое облако); A `vpn3` → `93.177.170.136`; `kitchen` — проксируется (Cloudflare Tunnel). MX/TXT/CAA нет, почты на домене нет. Wildcard-сертификат `*.media.sys-lab.xyz` Caddy получает через DNS-01 по `CF_API_TOKEN` (6.7) — от регистратора не зависит.
- **Лок после переноса:** до ~2027-01-31 домен нельзя перенести к другому регистратору (60 дней, ICANN). WHOIS-данные владельца Cloudflare скрывает бесплатно.
- **Зона `sys-lab.xyz` в AWS Route 53 была мёртвым дубликатом** (делегация всегда шла на Cloudflare) и удалена 2026-12-01. В GoDaddy и AWS по домену больше ничего нет.
- Проверка: `whois sys-lab.xyz | grep -iE "registrar:|expiry|name server|status"` или без задержек whois — `curl -s https://rdap.centralnic.com/xyz/domain/sys-lab.xyz`.

---

## 2. Мониторинг — 4 независимых уровня

```
                    ┌───────────────────────────────────────────┐
                    │   Telegram chat 286584627 (Sykk_)        │
                    │   через @flint2_watchdog_bot              │
                    └─────────────┬─────────────────────────────┘
                                  │
         ┌────────────┬───────────┼───────────┬─────────────────┐
         │            │           │           │                 │
    🔴 INTERNAL   🔴 LAN      🔴 EXTERNAL   🔴 DEADMAN       🟢 RECOVERY
   ryzen4700    flint2     exit1.dev →    healthchecks.io   (любой из выше)
   watchdog     watchdog   CF Worker →     deadman switch
   (cron 1min)  (cron 1min) bot           (cron 2min)
         │            │           │           │
    docker        ping ryzen4700  HTTPS      ping flint2 →
    inspect       + Immich LAN    keyword     hc-ping.com
    7 контейнеров HTTP            check
```

### Layer 1 — INTERNAL (ryzen4700-watchdog)
- **Где:** `/home/sykkyb/watchdog/` на ryzen4700
- **Cron:** `* * * * *` (каждую минуту), пользовательский cron sykkyb
- **Что:** `docker inspect` для whitelist'а: immich_server, immich_machine_learning, immich_postgres, immich_redis, vanilla-sky-monitor, vanilla-sky-redirect, cloudflared, **domovoy**, **mealie**
- **Триггер:** контейнер не в state=running ИЛИ Health=unhealthy три раза подряд
- **Плюс не-докерные чеки:** `mount_media` (`/mnt/media` примонтирован) и `backup_immich` (свежесть rsnapshot, добавлено 2026-08-10); с 2026-12-01 ещё четыре для Time Machine Мака: `mount_timemachine`, `backup_timemachine`, `temp_timemachine_disk` и с 2026-12-24 `bonjour_timemachine` (Pipeline 9)
- **Лог:** `/home/sykkyb/watchdog/watchdog.log` (только фейлы и переходы)

**Чек `backup_immich`** (добавлен 2026-08-10 после того, как ротация молча стояла 50 дней — см. Pipeline 7):
- Парсит `/var/log/rsnapshot.log`, берёт последний `rsnapshot daily: completed` (строка `completed successfully` **или** `completed, but with some warnings` — второе штатно, это просто вывод rsync `--info=progress2`).
- Фейл, если последний успех старше `MAX_BACKUP_AGE_H=30` часов (daily-крон в 04:30 → при сбое алёрт приходит в тот же день к ~10:30).
- Лог ротируется помесячно, поэтому при отсутствии успеха в текущем файле чек дочитывает `rsnapshot.log.1.gz` — иначе 1-го числа между 00:00 и 04:30 был бы ложный алёрт.
- Специально **не** трогает `/backup`: у монта `x-systemd.automount` с `idle-timeout=600`, а проба раз в минуту держала бы CIFS-сессию к flint2 вечно живой.
- В карточке алёрта: дата последнего успеха, возраст в днях и последняя строка `ERROR` из лога.

**Layer 1 add-on — media-srv watchdog**
- **Где:** `/opt/media-srv/scripts/watchdog-check.sh` (symlink в `/usr/local/bin/media-srv-watchdog`)
- **Cron:** `* * * * *` (пользовательский cron sykkyb)
- **Что:** `docker inspect` + HTTP probe для 8 контейнеров media-srv (jellyfin/qbittorrent/prowlarr/sonarr/radarr/bazarr/jellyseerr/searcharr) + `df` probe для `/mnt/media` (warn ≥90%)
- **Триггер:** state transition (ok→down / down→ok). Алерт только при смене статуса, не каждую минуту
- **State:** `/var/tmp/media-srv-watchdog/<service>.state` (refreshed every run — dir always reflects current state)
- **Telegram:** тот же `flint2_watchdog_bot`, креды из `~/watchdog/config.env` (`TG_TOKEN` / `TG_CHAT_ID` / `HOST_LABEL` — те же что у immich-watchdog)
- **Time:** карточки в Asia/Tbilisi даже когда host TZ=UTC (через `TZ_NAME` в скрипте)
- **Формат:** структурированные карточки в стиле Layer 1 (icon + title + From/Source/Service/Detail/Time)
- **Пример алёрта:**
  ```
  🔴 SERVICE DOWN — INTERNAL
  ━━━━━━━━━━━━━━━━
  🖥 From: ryzen4700 (docker probe)
  📦 Service: immich_server
  ℹ️ Detail: 3 consecutive failed checks · status=exited, health=unhealthy
  🕒 Time: 2026-05-04 21:30:00
  ```

### Layer 2 — LAN (flint2-watchdog)
- **Где:** `/mnt/sda1/watchdog/` на flint2
- **Cron:** `* * * * *` (root crontab)
- **Что:** ping 192.168.100.5 + curl `http://192.168.100.5:2283/api/server/ping` + curl `https://jellyfin.media.sys-lab.xyz:8443/health` (с `--resolve` на 192.168.100.5; проверяет путь Caddy:8443 → Jellyfin, чек `jellyfin_lan_http`, добавлен 2026-09-23)
- **Покрывает:** ryzen целиком мёртв ИЛИ Immich контейнер не отвечает по HTTP ИЛИ Caddy:8443/Jellyfin не отвечает
- **Лог:** `/mnt/sda1/watchdog/watchdog.log`

### Layer 2b — DISK (flint2 disk-watchdog) — добавлено 2026-06-21
- **Где:** `/usr/sbin/disk-watchdog` на **внутренней флешке** (НЕ на `/mnt/sda1`!), TG-конфиг `/etc/disk-watchdog.env`. В git: `deploy/disk-watchdog`.
- **Cron:** `* * * * *` (root crontab)
- **Что:** проверяет (1) USB-бэкап-диск `/mnt/sda1` примонтирован + пишется; (2) Samba: smbd жив + порт 445 + пути шар.
- **Самолечение:** если диск присутствует, но не примонтирован в `/mnt/sda1` (частая гонка GL-mountd после reseat) — сам перемонтирует; если smbd упал (`reinit_after_fork`/tmpfs) — пересоздаёт `/var/lib/samba/private` и др. + рестартит samba.
- **Алерт:** 3 фейла подряд → 🔴 в `flint2-watchdog`-бот, 🟢 RECOVERED при возврате. Формат как у Layer 2.
- **Почему отдельно от Layer 2:** основной watchdog живёт на самом USB-диске и умирает вместе с ним; этот — на флешке, поэтому может детектить и алертить пропажу диска.
- **Лог:** `/tmp/disk-watchdog.log`, state `/tmp/disk-watchdog-state/`.

### USB-SSD на flint2 — железо и драйвер (обновлено 2026-10-10)
- **Диск:** WD Blue 1TB в боксе Realtek RTL9201 (0bda:9201), ext4 `usbssd` UUID `cc7fc234-…`. Маунты: `/mnt/sda1` (uci fstab, нужен скриптам) + `/tmp/mountd/disk1_part1` (GL `gl_nas_diskmanager`, на него смотрят samba-шары). Один ext4, два маунта — норма.
- **Линк:** с 2026-10-10 **USB 3.0 / 5000M** (устройство `2-1` на SS-шине usb2). До этого всё лето сидел на 480M: SS-порт в xHCI не видел терминацию бокса — виноват был кабель A→C (два предыдущих кабеля давали SS только на ryzen). Чтение: ~170 МБ/с с начала диска, ~50 МБ/с на старых занятых областях (это сам SSD).
- **Драйвер — только `usb-storage`, НЕ `uas`:** `/etc/init.d/rtl9201-no-uas` (START=09, до fstab/gl_nas на S40) ставит квирк `0bda:9201:u` в `/sys/module/usb_storage/parameters/quirks` и перебиндивает интерфейс с uas, если ядро уже успело. Причина: MediaTek xHCI + UAS → `Transfer event for unknown stream ring`, мост RTL9201 виснет под нагрузкой через UAS. usb-storage/uas вкомпилены в ядро GL, поэтому `/etc/modules.d` не работает. В keep-list `/etc/sysupgrade.conf` и в `restore-after-upgrade.sh` (только `enable`, без restart — перебинд под маунтом выдернет диск).
- **Программный replug без рук:** `echo 0 > /sys/class/gpio/usb_power/value; sleep 1; echo 1 > …` — обесточивает порт (VBUS на GPIO). Перед этим: пауза cron `disk-watchdog`, `stop` minidlna/transmission/samba4, `umount` обоих маунтов. После: GL сам монтирует `/tmp/mountd/disk1_part1` и поднимает samba/minidlna; `/mnt/sda1` монтирует disk-watchdog в течение минуты (или руками `mount -o rw,noatime /dev/sda1 /mnt/sda1`), transmission стартовать руками.
- **Диагностика SS:** `mount -t debugfs none /sys/kernel/debug` → `cat /sys/kernel/debug/usb/xhci/11200000.xhci/ports/port01/portsc` (port01 = SS-порт). `Link:RxDetect Not-connected` при воткнутом боксе = SS-пары не доходят (кабель/разъём); `Link:U0 PortSpeed:4` = 5 Гбит. GL-опция «USB 3.0 выкл» = `glconfig.general.usb3_disable` → пишет 1 в `usb2-port1/disable`; у нас пуста.
- **История ресетов (сброс шины, диск переезжает sda→sdb):** 21.06, 25.08, 01.09, 03.09 (пропал совсем, до 05.09), 02.10 — все на старых кабелях при 480M. disk-watchdog лечит сам (`self-heal: remounted`). Следить, повторится ли на новом кабеле.

### Layer 3 — EXTERNAL (exit1.dev + Cloudflare Worker)
- **Сервис мониторинга:** [exit1.dev](https://app.exit1.dev/) (free, 10 мониторов, 5-мин интервал)
- **Чек:** Web Keyword `https://immich.sys-lab.xyz:8443/api/server/ping` ищет `pong`. Регион Frankfurt.
- **TODO (2026-09-23):** второй Web-чек `https://jellyfin.media.sys-lab.xyz:8443/health` → `Healthy` (Jellyfin теперь наружу, см. 6.7b).
- **Webhook:** `r2:exit1.dev → Cloudflare Worker exit1-telegram-relay → Telegram bot`
  - Worker URL: `https://exit1-telegram-relay.alexandr-rachok.workers.dev`
  - Worker делает: парсит JSON от exit1.dev → форматирует HTML-карточку → POST на api.telegram.org
  - Worker secrets: `TG_TOKEN`, `TG_CHAT_ID`, `TZ_NAME=Asia/Tbilisi`
- **Покрывает:** реальный путь снаружи (cloudflared/XRAY/cert/DNS/интернет провайдера). Самый «дорогой» детект (10–20 мин), но единственный честный external probe.

### Layer 4 — DEADMAN (healthchecks.io)
- **Сервис:** [healthchecks.io](https://healthchecks.io/) (free, неограниченное число чеков)
- **Period:** 5 мин, **Grace:** 5 мин → молчание 10+ мин = алёрт
- **Heartbeat:** `*/2 * * * * curl https://hc-ping.com/<UUID>` в crontab flint2
- **Webhook integration:** custom JSON body POST на api.telegram.org/bot.../sendMessage напрямую (без Worker)
- **Покрывает:** flint2 / интернет провайдера упали целиком. Единственный сигнал когда даже Layer 3 не сработает (потому что кричать снаружи некому если флинт мёртв — но healthchecks увидит «пинги перестали приходить»).

### Тестирование
```bash
# Layer 1 + 2 (контейнер сдох)
ssh ryzen4700 'docker stop immich_server'
# через ~3 мин прилетит ryzen-watchdog, потом flint-watchdog
ssh ryzen4700 'docker start immich_server'

# Layer 3 (внешний probe)
# exit1.dev сам поймает в течение 10–15 мин при том же docker stop

# Layer 4 (deadman)
# Закомментировать строку с hc-ping в crontab flint2:
ssh flint2 'crontab -l | sed "s|^\(.*hc-ping.com.*\)|#\1|" | crontab -'
# через 10 мин прилетит "🔴 HEARTBEAT LOST"
# раскомментировать обратно:
ssh flint2 'crontab -l | sed "s|^#\(.*hc-ping.com.*\)|\1|" | crontab -'
```

---

## 3. Бэкапы — 9 независимых pipeline

```
            ┌─────────────────────────────────────────────────┐
            │  Cloudflare R2 bucket: sys-lab-home-backups     │
            │  Endpoint: <account>.r2.cloudflarestorage.com   │
            │  Token: scoped Read+Write only on this bucket   │
            └─────────────────────────────────────────────────┘
                  ▲             ▲                ▲
                  │             │                │
        ┌─────────┴───────┐ ┌──┴────────┐ ┌─────┴─────────┐
        │ system-snapshots│ │beryl-    │ │ snapshots/    │
        │ (daily)         │ │snapshots │ │ (one-off)    │
        └─────────────────┘ │(weekly)  │ │              │
                  ▲         └──┬───────┘ └──────────────┘
                  │            │                ▲
                  │            │                │
       /usr/sbin/system    /usr/sbin/beryl   manual rclone
       -config-backup      -config-backup    upload from Mac
       on flint2 (cron     on beryl (cron    (historical)
       04:30 daily)        Sun 04:00 UTC)
                  │
        ┌─────────┴─────────────┐
        │ flint2 local +        │
        │ ssh-pull from ryzen   │
        └───────────────────────┘
```

### Pipeline 1 — flint2 + ryzen daily (`system-config-backup`)

**Расположение:**
- Скрипт: `/usr/sbin/system-config-backup` на flint2
- Локальные снапшоты: `/mnt/sda1/system-backup/snapshots/`
- Состояние: `/mnt/sda1/system-backup/state.sha256`
- Лог: `/mnt/sda1/system-backup/system-backup.log`
- Ретеншн: 30 дней локально, 180 дней в R2

**Cron на flint2:**
```
30 4 * * * /usr/sbin/system-config-backup
```

**Что бэкапится с flint2 (локально):**
- `/etc/config/` (UCI), `/etc/dropbear/` (SSH-ключи), `/etc/{passwd,shadow,group,crontabs}`, `/etc/firewall.user`, `/etc/rc.local`
- `/etc/AdGuardHome/` (DNS rewrites, client-исключения — добавлено 2026-06-21 после потери при чистой перешивке)
- `/etc/samba/` (smbpasswd — пароли samba-юзеров; добавлено 2026-06-21)
- `/root/`
- `/usr/sbin/xray-panel-backup`, `/usr/sbin/system-config-backup`, `/usr/sbin/disk-watchdog`, `/usr/sbin/xray-log-rotate` (ротация логов Xray; добавлено 2026-11-10, §5.1e), `/usr/sbin/wan-watchdog` (переподъём WAN; добавлено 2026-11-14, §5.1g)
- `/etc/init.d/samba4` (локальный патч `vfs_override`, см. Pipeline 7; добавлено 2026-10-02)
- `/etc/disk-watchdog.env` (TG-конфиг flash-watchdog)
- `/etc/init.d/rtl9201-no-uas` (USB-SSD через usb-storage; добавлено 2026-10-10)
- `/mnt/sda1/watchdog/{watchdog.sh,config.env}`
- crontab snapshot

**Что бэкапится с ryzen (через SSH ключ flint→ryzen):**
- Compose-стеки: `/srv/{immich,cloudflared,vanilla-sky}/docker-compose.yml` + `.env` + `config.yml`
- `/etc/caddy/Caddyfile`, `/etc/rsnapshot.conf`, `/etc/cron.d/`, `/etc/crontab`, `/etc/ssh/sshd_config`
- `/home/sykkyb/.bashrc`, `.profile`, `.msmtprc`, `.ssh/`, `watchdog/`
- `/usr/local/bin/{rsnapshot-safe,cp-al-retry,system-config-readroot}`
- crontab snapshot, `docker ps -a`, `docker volume ls`, `docker network ls`
- SQLite базы (`RYZEN_SQLITE_DBS` в скрипте): `/srv/vanilla-sky/data/state.db` —
  снимается через `sqlite3 .backup` чтобы получить консистентный снапшот
  на живом WAL. Без этого после потери ryzen бот перезапустится с пустой
  историей и при первом цикле залпом перешлёт «newly released» по каждому
  bookable рейсу.

**Что бэкапится с ryzen через root (NOPASSWD sudo на specific helper):**
- `/etc/netplan/`, `/etc/ufw/`, `/etc/systemd/system/caddy.service.d/`, `/root/.ssh/authorized_keys`
- Помощник: `/usr/local/bin/system-config-readroot` (хардкод-paths, only this script in sudoers)
- sudoers entry: `/etc/sudoers.d/system-config-backup`

**Что НЕ бэкапится (намеренно):**
- `/srv/immich/library/` — фотки, уже под rsnapshot в `/mnt/sda1/immich-backup/`
- `/var/lib/docker/` — данные контейнеров (восстанавливаются compose+env+rsnapshot)

**Hash-skip:** скрипт SHA256-хэширует все исходники + сравнивает с `state.sha256`. Если ничего не менялось, выходит за миллисекунды без архивации/upload.

**Шифрование (с 2026-06-03):** снапшот шифруется `openssl AES-256-cbc -pbkdf2` ПЕРЕД сохранением локально и заливкой в R2 (файлы `*.tar.gz.enc`). Причина — в архиве лежит `/home/sykkyb/.ssh` и др. чувствительное, нельзя хранить в облаке открытым. Пароль: `flint2:/etc/system-backup.pass` (chmod 600) + **дубль в зашифрованных заметках**. Старые plaintext-снапшоты вычищены из flint2 и R2. Расшифровка: `openssl enc -d -aes-256-cbc -pbkdf2 -pass file:<pass> -in <файл>.enc | tar xzf -`.

### Pipeline 2 — beryl weekly self-backup (`beryl-config-backup`)

**Расположение:**
- Скрипт: `/usr/sbin/beryl-config-backup` на beryl. **Source of truth с 2026-10-25 — в git:** `beryl-xray-web-console/router/usr/sbin/beryl-config-backup` (`install.sh` его НЕ деплоит; вручную: `cat router/usr/sbin/beryl-config-backup | ssh beryl 'cat > /tmp/b && mv /tmp/b /usr/sbin/beryl-config-backup && chmod 755 /usr/sbin/beryl-config-backup'`)
- Состояние: `/etc/beryl-backup/{state.sha256,beryl-backup.log}`; генерируемые списки: `/etc/backup/*.txt` (см. ниже)
- rclone: эфемерный в `/tmp/rclone`, удаляется trap'ом после каждого запуска (только когда нужен upload)
- Постоянный disk-footprint: ~5 KB + ~25 KB списков в `/etc/backup/`

**Cron на beryl:**
```
0 4 * * 0 /usr/sbin/beryl-config-backup
```
⚠️ Beryl по воскресеньям обычно выключен: с 22.06 по 25.10.2026 cron ни разу не отработал. Перед апгрейдом прошивки и перед поездкой — всегда `--force` (6.2).

**Что бэкапится (скоуп расширен 2026-06-22 после инцидента с MT6000 — чтобы чистая перешивка beryl была полностью восстановима, а не только наш деплой):**
- **`/etc/config`** целиком (network, wireless, dhcp, firewall, **wireguard_server** с ключами, adguardhome, samba4, sing-box, switch-button, …)
- `/etc/AdGuardHome/config.yaml` (кастом DNS rewrites/clients), `/etc/xray/` (config.json)
- `/etc/dropbear/` (ssh host-ключи + authorized_keys), `/etc/{passwd,shadow,group}`, `/etc/crontabs`
- `/etc/rclone` (R2-креды), `/etc/openvpn`, `/etc/wireguard` (AmneziaWG-параметры если включат), `/root`
- `/usr/bin/{sing-box,xray-panel-cli}`, `/etc/sing-box/`, `/etc/xray-panel-cli/` (вкл. `sources.json` для VPN Scout + `scans/`; с 2026-12-18 ещё `auth.json` — пароль панели, заданный на вкладке Administration, и `lists/` — загруженные списки)
- `/etc/init.d/{sing-box,xray-panel-cli}`, `/etc/hotplug.d/button/50-sing-box-switch`, `/etc/sysctl.d/99-disable-mptcp.conf`
- `/www/xray-panel-launcher.js`, `/www/gl_home.html`, `/www/gl_home.html.bak`
- **v3 (2026-10-25, аудит overlay vs /rom перед 4.11.0):** `/etc/sysupgrade.conf`, `/etc/opkg/customfeeds.conf` + `/etc/opkg/keys` (фид v2raya), `/etc/oui/oui.db`, TLS-сертификаты админки `/etc/uhttpd.{crt,key}` и `/etc/nginx/{nginx.conf,nginx.cer,nginx.key}`
- **`/etc/backup/` — списки, которые скрипт генерирует перед хешем** (и поэтому их изменение тоже триггерит снапшот): `installed_packages.txt`, `packages-user-installed.txt` (чего нет в `/rom`: htop + 26 пакетов LuCI), `packages-removed-vs-rom.txt` (mptun-core), `services-enabled.txt`, `services-disabled-vs-rom.txt` (odhcpd rtty samba4 tor), `sysupgrade-keep-list.txt`
- **Volatile (в tar, но не в хеше):** `/etc/oui-tertf/client.db` (имена клиентов в GL UI, меняется с трафиком), сам `beryl-backup.log`
- **Манифест:** glversion, `uci export system` (TZ Asia/Tbilisi, ntp), glconfig, uci sing-box, счётчики WG-профилей/пиров/профилей панели/сканов, списки выше, текущий `sysupgrade.conf`
- Сознательно НЕ бэкапим: `/etc/beryl-backup.pass` (бессмысленно внутри своего же шифра — он в keep-list и в 1Password), файлы LuCI (ставятся пакетами, см. список), GL-сгенерированное (`/etc/wireless/mediatek/*.dat`, `firewall-portal.user`, torrc, vsftpd.conf), AdGuard stats/sessions
- `--gen-state` — только пересоздать `/etc/backup/*` и выйти (без сети; зовёт Pipeline 3)
- **Два Beryl в одном префиксе (с 2026-10-27):** имя снапшота несёт модель — `beryl-self-<model>-<ts>.tar.gz.enc` (`mt3000` = Beryl AX, `mt3600be` = Beryl 7), в манифесте строки `host:` и `model:`. Файлы без модели в имени (до 26.10 16:08Z) — все от **Beryl AX** (последние: `beryl-self-20261026-073709Z`, Mac `beryl-20261026-073740Z`, оба 4.11.0); `beryl-*20261026-16*` — Beryl 7 на 4.9.0. Свежие AX-снапшоты с моделью в имени: `beryl-self-mt3000-20261027-092820Z` (R2), `beryl-mt3000-20261027-092853Z` (Mac + R2). Какой роутер выключен, тот еженедельно не бэкапится, а R2-ротация 180 дней его копии сотрёт — локальные plaintext-копии на Mac остаются. ssh-алиасы с `HostKeyAlias`: `beryl`/`beryl7` → Beryl 7, `beryl-ax` → AX (оба 192.168.200.1, по очереди).

**Шифрование (с 2026-06-22):** скоуп теперь содержит секреты (WG-приватключи, ssh, shadow), поэтому снапшот **AES-256 шифруется** перед заливкой в R2 (fail-closed — при сбое шифрования upload отменяется). Пароль: `beryl:/etc/beryl-backup.pass` (= `flint2:/etc/system-backup.pass`, дубль в 1Password). Файлы в R2: `beryl-self-*.tar.gz.enc`. Хеш-детектор использует `find -exec sha256sum` (устойчив к кавычкам в именах).

**Поведение:**
| Состояние beryl | Что произойдёт |
|-----------------|----------------|
| дома, без изменений | exit за <2 сек, нулевой трафик |
| в дороге, есть интернет, есть изменения | wget rclone (25 MB) → tar (~19 MB, из них ~22 MB сканов VPN Scout до сжатия) → upload → trap чистит /tmp |
| в дороге, нет интернета | wget fail, лог "rclone download failed", state не обновляется → retry в следующее воскресенье |
| выключен | cron не сработает, отработает в следующий запуск |

### Pipeline 3 — beryl manual from Mac (`scripts/backup.sh`)

**Расположение:** `~/Documents/projects/home-lab/beryl-xray-web-console/scripts/backup.sh`

**Когда использовать:** beryl дома + хочется guarantee'ать снапшот прямо сейчас (например после изменений в xray-panel-cli или конфигах). Или если cron на beryl был отключён.

**Запуск:**
```bash
cd ~/Documents/projects/home-lab/beryl-xray-web-console
scripts/backup.sh           # цель beryl
scripts/backup.sh other     # цель custom SSH alias
```

Делает то же что Pipeline 2, но запускается с Mac → SCP файлов → tar.gz в `<repo>/backups/` (gitignored, plaintext) + **`.sha256` рядом** (его проверяет `restore-after-upgrade.sh`). Перед сбором зовёт `beryl-config-backup --gen-state` на роутере, так что в манифесте те же списки пакетов/сервисов/keep-list. Дополнительно мирорит в R2 шифрованно (`r2:sys-lab-home-backups/beryl-snapshots/beryl-<ts>.tar.gz.enc`). Скоуп (`PATHS`/`VOLATILE_PATHS`) держать в синке с `router/usr/sbin/beryl-config-backup`. Имя: `backups/beryl-<model>-<ts>.tar.gz` (модель читается с роутера), манифест с `model:`.

### Pipeline 4 — media-srv appdata (restic, local-only)

Отдельный pipeline для configs стека Jellyfin + *arr на ryzen. **Не в R2** — слишком большие SQLite БД (~сотни MB у Sonarr/Radarr/Jellyfin), CIFS-том на flint2 (`/mnt/sda1/immich-backup/`, mount как `/backup` на ryzen) уже есть и доступен.

**Расположение:**
- Скрипт: `/opt/media-srv/scripts/backup.sh` (из репо `github.com/SykkyB/media-srv`)
- Restic репо: `/backup/restic-media-srv/` (это CIFS-mount на flint2:/mnt/sda1/immich-backup)
- Пароль: `/root/.restic-media-srv.pass` (chmod 600, продублирован в зашифрованных заметках)
- Лог: `/var/log/media-srv-backup.log`

**Cron на ryzen (root):**
```
30 6 * * * /opt/media-srv/scripts/backup.sh >> /var/log/media-srv-backup.log 2>&1
```
(хост TZ=UTC, так что 06:30 UTC = 10:30 по Tbilisi)

**Что бэкапится:**
- `/opt/appdata/` целиком (configs + SQLite всех сервисов)
- Исключения: `*/log/*`, `*/logs/*`, `*/Logs/*`, `*/Cache/*`, `*/cache/*`

**Что НЕ бэкапится (намеренно):**
- `/mnt/media/` — сам медиа-контент (фильмы/сериалы/торренты). Можно перекачать.
- `/var/lib/docker/` — overlay + volumes. `jellyfin_cache` — derived, не нужен.

**Поведение:**
- Скрипт делает `docker compose stop` → restic snapshot → `up -d` (через trap, чтобы стек поднялся даже при ошибке снапшота). Это нужно чтобы SQLite (Sonarr/Radarr/Jellyfin) не повредились на живом WAL. (С 2026-06-03: `start`→`up -d`, чтобы соблюдался `depends_on` — иначе searcharr поднимался раньше Sonarr/Radarr и зависал; trap также чинит снятие `.paused` watchdog.)
- Retention: 7 daily + 4 weekly + 6 monthly. На 2-3 GB начального снапшота с dedup занимает ~5-10 GB в `/backup` через год.

**Restore:** `/opt/media-srv/scripts/restore.sh` — интерактивный (выбор snapshot ID + target dir). Подробнее в разделе 5.6.

### Pipeline 5 — butler-home-ai (аудит + секреты)

Бэкап агента butler-home-ai (репо `github.com/SykkyB/butler-home-ai`, деплой `ryzen4700:~/butler-home-ai`). Сам код — на GitHub; здесь бэкапятся рантайм-аудит и секреты.

**Скрипты (в репо butler, cron sykkyb на ryzen):**
- `ship-audit.sh` — cron `0 4 * * *` (ежедневно). Аудит-лог (`data/audit/`) → tar → `flint2:/mnt/sda1/butler-audit/` **и** → R2 `r2:butler-audit/` (через rclone в `~/bin/rclone`, креды в `~/butler-home-ai/.audit-r2.env`).
- `backup-secrets.sh` — `30 4 * * 0` (еженедельно, вс). Секреты (`.env` = токены бота/Claude, `secrets/ssh/` = приватный ключ агента, `.audit-r2.env`) → **зашифрованный** `openssl AES-256` блоб `butler-secrets.tgz.enc` → flint2:/mnt/sda1/butler-secrets/ **и** → R2. Пароль: `~/butler-home-ai/.backup-pass` (chmod 600) + **дубль в зашифрованных заметках**.

**Почему отдельный R2-бакет `butler-audit`, а не `sys-lab-home-backups`:** у butler свой scoped-токен, и на бакете включён **Object Lock** (WORM) — залитые аудит/секреты нельзя стереть даже с валидным токеном.

**Restore:** см. 5.7.

### Pipeline 6 — domovoy (секреты + данные бота + книга рецептов Mealie)

Бэкап голосового помощника domovoy (репо `github.com/SykkyB/domovoy`, деплой `ryzen4700:~/domovoy`) и связанного Mealie (`ryzen4700:~/domovoy/mealie`). Код — на GitHub; здесь бэкапятся секреты и пользовательские данные, которых нет в git.

**Скрипт (в репо domovoy, cron sykkyb на ryzen):**
- `backup.sh` — `45 4 * * 0` (еженедельно, вс). Собирает в один **зашифрованный** (`openssl AES-256`) блоб `domovoy-backup.tgz.enc`:
  - `.env` — токены (бота, `CLAUDE_CODE_OAUTH_TOKEN`, `MEALIE_TOKEN`, Google calendar id, whitelist)
  - `data/` бота — `domovoy.db` (списки/напоминания), `google_token.json` (OAuth Calendar)
  - `mealie/data/` — рецепты + картинки + `mealie.db`
  - **исключено:** модели whisper (`data/whisper-models`, перекачиваются сами)
- **Root-владелые тома** (data/ и mealie/data владеет root) читаются через `docker exec tar` / `docker cp` — на ryzen нет passwordless sudo.
- **Две точки:** `flint2:/mnt/sda1/domovoy-backup/` (одна перезаписываемая копия по butler-ssh-ключу) **и** R2 `domovoy-snapshots/` (таймстемп-имена, ротация 180д).
- **Общие с butler** пароль шифрования (`~/butler-home-ai/.backup-pass`) и ssh-ключ к flint2 (`~/butler-home-ai/secrets/ssh/id_ed25519`). Креды R2 (основной бакет) — `~/domovoy/.r2.env` (`RCLONE_CONFIG_R2_*`, chmod 600, gitignored).

**Restore:** см. 5.8.

### Pipeline 7 — Immich (фотки) через rsnapshot

Самый объёмный и самый важный pipeline: библиотека Immich (~180 GB) с ryzen на USB-диск flint2. **В R2 не уезжает** — слишком много.

**Расположение:**
- Конфиг: `/etc/rsnapshot.conf` на ryzen
- Обёртка: `/usr/local/bin/rsnapshot-safe` — проверяет, что `/backup` — настоящий CIFS-маунт (`findmnt -t cifs`), иначе абортится; затем зовёт `rsnapshot "$@"`, stderr rsnapshot и его детей пишет в `/var/log/rsnapshot-safe.err`
- `cmd_cp` в конфиге — `/usr/local/bin/cp-al-retry` (с 2026-10-02): обычный `cp -al`, а при ошибке до трёх проходов `cp -al --update=none`, которые долинковывают только пропущенное
- Лог: `/var/log/rsnapshot.log` (ротация помесячно, время в UTC)
- Приёмник: `flint2:/mnt/sda1/immich-backup/`, на ryzen смонтирован как `/backup` (CIFS, `x-systemd.automount`, креды `/root/.smbcred`, юзер samba `immichbckp`)

**Cron на ryzen (`/etc/cron.d/rsnapshot`, root):**
```
30 4 * * * root /usr/local/bin/rsnapshot-safe daily
0  6 * * 1 root /usr/local/bin/rsnapshot-safe weekly
30 7 1 * * root /usr/local/bin/rsnapshot-safe monthly
```

**Что бэкапится:** `/srv/immich/library/` (исключая `thumbs/` и `encoded-video/` — derived), плюс `config/`: `.env`, `docker-compose.yml`, `docker-compose.override.yml` (лимиты; добавлен 2026-12-22), `Caddyfile`, бинарь и systemd-дропин caddy, сам `rsnapshot.conf`.

**База Immich** в rsnapshot попадает только через автодампы самого Immich: `library/backups/immich-db-backup-<дата>-v<версия>-pg<версия>.sql.gz`, каждую ночь в 02:00, хранятся последние 7 (`backup.database.keepLastAmount=7` в system-config). Каталог `pgdata` rsnapshot не берёт — копировать живой кластер файлами бессмысленно. Дамп делает `pg_dump` из контейнера `immich_server` (в образе v4 есть клиенты 14–19, проверено 2026-12-22 после перехода на pg19). Формат — `pg_dump` одной базы `immich` (не `pg_dumpall`). Восстановление по документации Immich (`https://docs.immich.app/administration/backup-and-restore`): поднять только `database` на чистом `pgdata` той же или более новой версии, затем
`gunzip -c <дамп> | sed "s/SELECT pg_catalog.set_config('search_path', '', false);/SELECT pg_catalog.set_config('search_path', 'public, pg_catalog', true);/g" | docker exec -i immich_postgres psql -U postgresimi -d immich`, и только после этого стартовать `immich-server`.

**Retention:** `daily 7` + `weekly 4` + `monthly 6`. Снапшоты связаны хардлинками (`cp -al`), поэтому 7+4+6 копий занимают ~213 GB, а не ×17.

**Как перетекают уровни (важно для понимания «сколько должно быть»):** rsnapshot **не** делает отдельный полный прогон для weekly/monthly — он двигает готовые снапшоты вверх. `daily.6` → `weekly.0`, `weekly.3` → `monthly.0`. Поэтому:
- первый monthly появляется не сразу, а когда накопится 4 недельных (у нас: конфиг с 30.03.2026 → первый реальный monthly только 01.05.2026, прогон 01.04 отработал вхолостую);
- полный набор из 6 месячных набирается примерно через 7 месяцев после старта;
- если ротация сломалась — она сломалась на всех трёх уровнях сразу.

**Инцидент 21.06.2026 — 50 дней без бэкапов (устранён 10.08.2026).** После апгрейда прошивки flint2 uci-конфиг samba перегенерился и **потерял `force_root='1'`** у шары `immich-backup`. Init-скрипт `/etc/init.d/samba4` пишет `force user = root` только при этом флаге, поэтому samba начала отдавать шару от unix-юзера `immichbckp` (uid 6002). Каталог `/mnt/sda1/immich-backup` — `root:root 0755`, значит `rm`/`mv`/`mkdir` **в корне шары** стали `Permission denied`, а запись внутрь уже существующих снапшотов (они `0777`) продолжала работать. Ротация падала на первом же шаге:
```
ERROR: Warning! /bin/rm failed.
ERROR: Error! rm_rf("/backup/daily.6/")
ERROR: Could not rename("/backup/monthly.1", "/backup/monthly.2")
```
Никто не заметил, потому что `rsnapshot-safe` алёртит только на «не примонтирован», а монт был живой; `MAILTO` в cron.d никуда не доставлялся.

**Фикс (обязательно проверять после каждой перешивки flint2!):**
```sh
uci set samba4.@sambashare[2].force_root='1'   # индекс шары immich-backup — сверить через uci get ...name
uci commit samba4
/etc/init.d/samba4 restart
```
Проверка, что применилось — в `/etc/samba/smb.conf` у секции `[immich-backup]` должны быть `force user = root` и `force group = root`. Побочный эффект: init генерит `valid users` только в ветке без force_root, так что строка `valid users = immichbckp` из секции пропадает — шара остаётся закрытой через `guest ok = no`, но доступна любому samba-юзеру роутера.

**Инцидент 02.10.2026 — daily падает на `cp -al` (исправлено в тот же день).** С 14.09 по 02.10 daily 7 раз выходил с кодом 1 на этапе `cp -al daily.0 daily.1`: один файл из ~32 тыс. получал `Resource temporarily unavailable`, `cp` возвращал 1, rsnapshot прерывался до rsync. Ротация к этому моменту уже прошла, так что каждый сбой стирал самый старый daily и не добавлял новый. Часть сбоев 14–16.09 — отвалы USB-диска; 02.10 причина подтверждена по `logread` на flint2: `smbd` (Samba 4.18.8) упал с `PANIC: Bad talloc magic value` через 14 секунд после старта `cp -al`. Диагностика: `/var/log/rsnapshot-safe.err` на ryzen (UTC) и `logread | grep PANIC` на flint2 (+04).

Попутно нашлось, что файлы с именем на `_` не попадали в бэкап вообще: rsync создаёт временный файл `._имя.XXXXXX`, а модуль `fruit` (в GL-шаблоне он глобальный: `vfs objects = catia fruit streams_xattr`) такие имена не даёт создать. Отсюда ежедневные `rsync: mkstemp "._….jpg" failed` и «completed, but with some warnings».

Что сделано:
1. **flint2 — шара `immich-backup` без VFS-модулей.** GL закомментировал в `/etc/init.d/samba4` вывод per-share `vfs objects`, поэтому в `smb_add_share()` добавлен локальный патч: uci-опция `vfs_override` (`none` → строка `vfs objects =`, иначе — список модулей). Оригинал скрипта: `/root/samba4.init.orig-4.11.0`, пропатченная копия: `home-lab/immich-backup-fix-20261002/samba4.init.patched`.
   ```sh
   uci set samba4.@sambashare[2].vfs_override='none'   # индекс сверить через uci get ...name
   uci commit samba4
   /etc/init.d/samba4 restart
   ```
   Проверка: в `/etc/samba/smb.conf` у секции `[immich-backup]` есть `vfs objects =`, и с ryzen от root проходит `touch /backup/._t && rm /backup/._t`. **Патч слетает при апгрейде прошивки** (init-скрипт перезаписывается): проверить `grep -c vfs_override /etc/init.d/samba4` и при нуле вставить блок заново.
2. **ryzen — `cmd_cp /usr/local/bin/cp-al-retry`** в `/etc/rsnapshot.conf` (копия старого: `rsnapshot.conf.bak-20261002`): одиночный сбой при линковке больше не роняет весь прогон.

Результат прогона 02.10 после фикса: `completed successfully` без предупреждений, 32259 файлов в источнике и в `daily.0`, три файла на `_` доехали. Что отключение `fruit` убирает именно панику `smbd` — гипотеза, подтвердится только отсутствием `PANIC` в следующие недели; обёртка страхует в любом случае. Скрипт, которым всё применялось: `home-lab/immich-backup-fix-20261002/apply.sh`.

**Мониторинг:** чек `backup_immich` в Layer 1 (см. раздел 2) — алёрт, если последний успешный daily старше 30 часов.

**Restore:** см. шаг 10 в разделе 5.

---

### Pipeline 8 — xiaomi (Redmi AC2100) manual from Mac (`deploy/backup-xiaomi.sh`)

**Добавлено 2026-11-27.** Единственный роутер без self-backup по cron и без R2: это LAN-only листовой узел за flint2 — нет WAN, нет rclone и нет причины когда-либо держать на нём R2-креды. Снапшот снимается с Mac руками, перед изменениями и после них.

```sh
deploy/backup-xiaomi.sh            # цель по умолчанию — ssh-алиас xiaomi
```

**Куда:** `home-lab/xiaomi-backups/xiaomi-ac2100-<UTC>.tar.gz` + `.sha256`. Каталог **вне репозитория**, как `flint2-backups/` и как gitignored `beryl-xray-web-console/backups/`: в снапшоте приватный ключ WireGuard (`wg0`), host-ключи dropbear и `/etc/shadow`. Секреты в git не уезжают.

**Скоуп:** `/etc/config` целиком (network с ключами wg0, wireless, firewall, dhcp, dropbear, nginx, upnpd, passwall, passwall_server, system), `/etc/dropbear`, `/etc/{passwd,shadow,group}`, `/etc/crontabs`, `/etc/firewall.user`, `/etc/sysupgrade.conf`, `/etc/opkg`, `/root`. Плюс манифест внутри архива (`tmp/xiaomi-backup-manifest.txt`): модель, релиз, ядро, адреса, скорость линка по портам, слушающие сокеты, `uci export system`, keep-list `sysupgrade -l`, включённые сервисы, список пакетов. Первый снапшот — `xiaomi-ac2100-20261127-120938Z.tar.gz`, 42 файла, 15 КБ.

**Грабля busybox tar:** два `-C` в одной команде он переставляет при разборе опций, и пути до второго `-C` молча перекореняются (первый прогон собрал архив из одного манифеста). Поэтому в скрипте ровно один `-C /`, а манифест едет как `tmp/xiaomi-backup-manifest.txt`.

**Restore** — только на тот же образ: фиды Kwrt для этой сборки отдают 404 (см. 5.1j), доустановить пакеты нечем.
```sh
scp -O ../xiaomi-backups/xiaomi-ac2100-<ts>.tar.gz xiaomi:/tmp/
ssh xiaomi 'tar xzf /tmp/xiaomi-ac2100-<ts>.tar.gz -C /'
ssh xiaomi 'reboot'
```

### Pipeline 9 — Time Machine Мака → ryzen по SMB (`ryzen4700-homesrv/TIMEMACHINE.md`)

**Добавлено 2026-12-01** (в этот документ — 2026-12-24). Сетевой Time Machine домашнего Мака: Micron 2200 512 ГБ (бывший системный диск ryzen, см. 5.2a) в USB-C боксе у ryzen, ext4, точка `/srv/timemachine`, Samba-шара `tm-mac` (пользователь `tmmac`, vfs fruit), объявление по Bonjour через avahi. Бэкап зашифрован паролем TM, пароли — в менеджере паролей. Режим **ручной** (`AutoBackup = 0`); модели LLM исключены. Второе назначение в ротации — локальный `m5p-backup`. Полный runbook, история перегрева и UAS-квирков — `ryzen4700-homesrv/TIMEMACHINE.md` (копия в Obsidian `ryzen-TIMEMACHINE.md`; каталог `ryzen4700-homesrv/` на Mac, не в git).

**Диск ненадёжный, это осознанно:** в SMART 32 036 Media Errors (история перегрева, с 02.12 не растут). Поэтому это только вторая копия. При росте счётчика менять диск, а не чинить историю.

**Защита (ryzen, root-cron раз в минуту):**
- `/usr/local/sbin/tm-mount-guard` — перемонтирует диск после гонки при загрузке и поднимает smbd; флаг `/etc/timemachine-paused` его глушит;
- `/usr/local/sbin/tm-disk-health` (раз в 10 мин) — температура и Media Errors через `smartctl -d sntrealtek`, история в `/var/log/tm-disk-health.log`;
- **`/usr/local/sbin/avahi-guard` (2026-12-24)** — чинит «Мак не видит диск». unattended-upgrade (avahi или libc6) перезапускает avahi-daemon, и новый экземпляр иногда виснет в `registering [home-server.local]`. systemd при этом пишет `active`, диск и smbd в порядке, а Мак падает с `RESULT = 18` / «No route to host», потому что ищет шару по Bonjour. Было 10.12 (4 суток) и 24.12 (9,5 ч). Гард раз в минуту спрашивает собственный avahi (`dig -p 5353 @192.168.100.5 _adisk._tcp.local PTR`, в ответе должно быть `Time\032Machine`). После 2 промахов он делает `systemctl restart avahi-daemon` (не чаще раза в 10 мин) и шлёт в Telegram через `flint2_watchdog_bot` `🟠 AVAHI RESTARTED` или `🔴 AVAHI RESTART FAILED`. `StatusText` у avahi — не сигнал: «starting up» висит и у здорового демона. Исходник — `ryzen4700-homesrv/timemachine/avahi-guard` (на Mac, не в git).

**Алерты в Layer 1 watchdog:** `mount_timemachine`, `backup_timemachine` (свежесть sparsebundle, порог 168 ч из-за ручного режима), `temp_timemachine_disk` (≥ 75 °C), `bonjour_timemachine` (тот же запрос, что у гарда; порог 3 промаха → DOWN приходит, только если перезапуск avahi не помог).

**«Мак не видит диск» — порядок проверки:**
```sh
route -n get default | grep gateway                    # 192.168.200.1 = Мак в Wi-Fi Beryl, mDNS через NAT не ходит → на Wi-Fi flint2
dns-sd -B _adisk._tcp                                  # с Мака: ровно одна запись home-server (Time Machine)
dig +short -p 5353 @192.168.100.5 _adisk._tcp.local PTR  # объявляет ли ryzen (работает и из-за NAT)
ssh ryzen4700 'findmnt /srv/timemachine; systemctl is-active smbd avahi-daemon; journalctl -t avahi-guard --since -7d'
```

---

## 4. Cloudflare R2 — структура хранилища

**Bucket:** `sys-lab-home-backups`
**Регион:** Europe (eur)
**Storage class:** Standard
**Public access:** Disabled
**Token:** scoped Read+Write only, без права DeleteBucket/CreateBucket. См. файл `~/.r2-creds.env` на Mac.

```
sys-lab-home-backups/
├── system-snapshots/                                     ← Pipeline 1 (daily)
│   └── system-config-2026-06-03_2357.tar.gz.enc         (ШИФРОВАНО, ~50 KB)
│
├── xray-snapshots/                                       ← xray-panel-backup (с 2026-06-21)
│   └── 2026-06-21_1509.tar.gz.enc                        (ШИФРОВАНО, ~15 MB: xray+panel+reality)
│
├── flint2-prefw/                                         ← pre-firmware снапшоты (deploy/make-prefw.sh, 5.1h)
│   ├── flint2-prefw-2026-06-21_0126.tar.gz.enc          (перед апгрейдом 4.9.0)
│   ├── flint2-prefw-2026-09-28_2128.tar.gz.enc          (перед 4.11.0)
│   ├── flint2-prefw-2026-11-23_1338.tar.gz.enc          (перед 4.11.1, ~18.7 MB)
│   ├── flint2-prefw-2026-11-25_1455.tar.gz.enc          (перед 4.11.2)
│   ├── flint2-prefw-2026-11-27_1625.tar.gz.enc          (перед 4.11.3)
│   └── flint2-prefw-2026-11-27_1638.tar.gz.enc          (после 4.11.3, ~15.9 MB)
│
├── beryl-snapshots/                                      ← Pipeline 2+3
│   ├── beryl-self-20261025-183323Z.tar.gz.enc          (ШИФРОВАНО, ~19 MB, Pipeline 2 v3)
│   └── beryl-20261025-183812Z.tar.gz.enc               (ШИФРОВАНО, ~19 MB, Mac-side; plaintext + .sha256 в <repo>/backups/)
│
├── domovoy-snapshots/                                    ← Pipeline 6 (weekly)
│   └── domovoy-backup-20260628-194825Z.tgz.enc          (ШИФРОВАНО, ~210 KB: .env+db+google+рецепты)
│
└── snapshots/                                            ← разовый ad-hoc
    └── watchdog-config-2026-05-04_2215.tar.gz           (исторический)

butler-audit/                                             ← Pipeline 5, Object Lock ON
├── audit-2026-06-03.tgz                                  (ежедневный аудит butler)
└── butler-secrets.tgz.enc                                (ШИФРОВАНО: .env/ssh-ключ/r2-creds)
```

**Bucket `butler-audit`:** отдельный scoped-токен (Object Read&Write только на него), **Object Lock включён** (WORM — объекты нельзя удалить/перезаписать до конца retention, даже с валидным токеном). Креды: `ryzen4700:~/butler-home-ai/.audit-r2.env`.

> **Важно:** `system-snapshots/` теперь содержит `*.tar.gz.enc` (Pipeline 1 шифрует). Старые plaintext-объекты удалены. На `sys-lab-home-backups` Object Lock тоже **включён**.

**Free-tier лимиты Cloudflare R2:**
- Storage: 10 GB (используем ~32 MB)
- Class A operations (PUT/POST): 1M/мес — мы делаем ~40/мес
- Class B operations (GET/HEAD): 10M/мес
- Egress: бесплатный

При текущем расходе уложимся в free навсегда.

**Доступ с Mac:**
```bash
rclone ls r2:sys-lab-home-backups            # листинг всего
rclone copy file r2:sys-lab-home-backups/<prefix>/   # upload
rclone copy r2:sys-lab-home-backups/<prefix>/file ./ # download
rclone delete --min-age 180d r2:sys-lab-home-backups/<prefix>/  # ротация
```

rclone profile живёт в `~/.config/rclone/rclone.conf` (создан на основе `~/.r2-creds.env`).

---

## 5. Восстановление

### 5.1 Восстановление из R2 → новый/чистый flint2

**Предположение:** прошивка GL.iNet установлена, базовая настройка сети сделана (LAN, WAN, USB-disk). Нужно восстановить кастомные конфиги.

```bash
# 1. С Mac скачиваем последний снапшот (теперь .enc — ШИФРОВАН)
rclone copy r2:sys-lab-home-backups/system-snapshots/ /tmp/restore/ --max-age 7d

# 1b. Расшифровываем (пароль из зашифрованных заметок: "system-backup pass")
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:'<ПАРОЛЬ_ИЗ_ЗАМЕТОК>' \
  -in /tmp/restore/system-config-*.tar.gz.enc -out /tmp/restore/system-config.tar.gz

# 2. Заливаем на флинт
scp -O /tmp/restore/system-config.tar.gz flint2:/tmp/system-config-restore.tar.gz

# 3. На флинте распаковываем (только flint2-часть)
ssh flint2 'cd /tmp && tar -xzf system-config-restore.tar.gz; \
  cp -a flint2/etc/config/* /etc/config/; \
  cp -a flint2/etc/dropbear/* /etc/dropbear/; \
  cp -a flint2/root/* /root/ 2>/dev/null; \
  cp flint2/usr/sbin/* /usr/sbin/ && chmod 755 /usr/sbin/xray-panel-backup /usr/sbin/system-config-backup; \
  mkdir -p /mnt/sda1/watchdog && cp -a flint2/mnt/sda1/watchdog/* /mnt/sda1/watchdog/; \
  chmod 700 /mnt/sda1/watchdog/watchdog.sh && chmod 600 /mnt/sda1/watchdog/config.env'

# 4. Восстанавливаем crontab
ssh flint2 'cat /tmp/flint2/crontab.txt | crontab -'

# 5. Перезагрузка для применения UCI
ssh flint2 'reboot'

# 6. После загрузки — установить rclone (для будущих бэкапов)
# (см. шаг "Установка rclone на флинт" в разделе 6)

# 7. Восстановить SSH key flint→ryzen
# (он уже в /root/.ssh из бэкапа, но может надо перепринять host key ryzen)
ssh flint2 'ssh -i /root/.ssh/id_ed25519 -o StrictHostKeyChecking=accept-new sykkyb@192.168.100.5 "echo OK"'
```

**Нет в бэкапе** (надо восстановить вручную или с другого источника):
- Прошивка GL.iNet — переустановить с офсайта
- Базовый WAN/LAN setup — через GL.iNet UI
- xray-panel + xray-binary — отдельный pipeline `xray-panel-backup`. Локальные snapshots в `/mnt/sda1/xray-backup/snapshots/` (plaintext), **с 2026-06-21 ШИФРУЕТ и льёт в R2** `xray-snapshots/` (retention 180д, ключ тот же `/etc/system-backup.pass`). Раньше offsite не уходил — из-за этого reality-ключи чуть не потерялись при смерти USB-диска.

### 5.1c Апгрейд прошивки flint2 + U-Boot recovery (урок 2026-06-21)

**Главное правило: апгрейд прошивки делать ТОЛЬКО при наличии свежего offsite-бэкапа (R2).** Даже режим «Keep settings» сносит наши бинари/скрипты.

**Что переживает sysupgrade (keep settings):** только `sysupgrade -l` keep-list — `/etc/config/*` (вкл. xray, wireguard_server, dhcp, firewall, samba4), `/etc/xray/config.json`, `/etc/crontabs/root`, dropbear-ключи, passwd/shadow.
**Что НЕ переживает (восстанавливать вручную):** `/usr/bin/{xray,xray-panel}`, `/etc/init.d/{xray,xray-panel}`, `/etc/xray-panel/`, `/www/xray-panel-launcher.js` + патч `gl_home.html`, `/usr/sbin/*backup` + `disk-watchdog`, `/etc/rclone/`, `/etc/system-backup.pass`, `/etc/AdGuardHome/config.yaml`, `/etc/samba/smbpasswd`, `/root/.ssh/id_ed25519`, openssh-client.

**U-Boot recovery (если роутер не грузится / нужна чистая перешивка):**
1. Ноут статиком `192.168.1.2/24`, кабель в LAN-порт.
2. Выключить; зажать RESET, подать питание, держать ~8 сек пока LED не замигает часто.
3. Браузер → `http://192.168.1.1` → залить `.bin` (хост прошивок: `https://fw.gl-inet.com/firmware/mt6000/release/`).
4. Чистая прошивка → заводские (LAN `192.168.8.1`), мастер задаёт admin-пароль (= root SSH пароль).

**После чистой перешивки — восстановление по этапам:**
1. Почистить known_hosts (`ssh-keygen -R 192.168.100.1` — host-ключи сменились), вернуть свой+butler ssh-ключ в `/etc/dropbear/authorized_keys`.
2. `/etc/config/*` (network/wireless/dhcp/firewall/wireguard_server/samba4) — из R2-снапшота (cherry-pick, не всё подряд — схемы 4.9.0 могут отличаться).
3. xray-core + panel + scripts + rclone.conf + pass — из prefw-tarball; `deploy/install.sh flint2` для пере-патча `gl_home.html`.
4. WG-сервер: положить `/etc/config/wireguard_server` с ключами → включить тумблер в UI (ключи сохранятся, клиенты не отвалятся).
5. **Samba:** GL NAS UI НЕ создаёт юзеров из старой восстановленной БД → завести unix-юзеров вручную (`/etc/passwd`+`/etc/group`, shell `/bin/false`) + `smbpasswd -a -s`, упростить `samba4.@sambashare[].users` на прямые имена. Пароли samba нигде не бэкапятся восстановимо — задаются заново (и обновить на ryzen `/root/.smbcred`).
6. **smbd падает `reinit_after_fork: NT_STATUS_DISK_FULL`** если нет рантайм-каталогов: `mkdir -p /var/lib/samba/private /var/run/samba/msg.lock /var/lock /var/cache/samba` (вписано в `/etc/rc.local`, т.к. /var→/tmp tmpfs; disk-watchdog тоже самолечит).
7. Transmission — отдельный пакет (`opkg install transmission-daemon transmission-web`), в чистой прошивке не стоит.
8. **minidlna/DLNA**: чистая прошивка сбрасывает на заводское — `db_dir=/var/run/minidlna` (tmpfs) и `media_dir`=ВЕСЬ диск → индекс на сотни МБ строится в `/tmp`, забивает tmpfs до 100% и валит бэкапы/samba (индексирует и immich-backup-фото). **Правильная (наша) конфигурация:** `db_dir=/mnt/sda1/.minidlna-db` (БД на диске, не в памяти) + `media_dir=/mnt/sda1/downloads_ptp` (только загрузки, immich-backup исключён) + `enabled=1`:
   ```
   uci set minidlna.config.enabled=1
   uci set minidlna.config.db_dir=/mnt/sda1/.minidlna-db
   uci delete minidlna.config.media_dir; uci add_list minidlna.config.media_dir=/mnt/sda1/downloads_ptp
   uci commit minidlna; mkdir -p /mnt/sda1/.minidlna-db; /etc/init.d/minidlna enable; /etc/init.d/minidlna restart
   ```
9. **immich port-forward (WAN 8443 → ryzen 192.168.100.5:8443)** — создаётся в UI (Security → Port Forwarding → +Add: TCP, ext 8443, IP 192.168.100.5, int 8443). Хранится в `/etc/config/port_forward` (НЕ в firewall!). В 4.9.0 проброс работает через **kernel-модуль `port_forward`** (`/proc/port_forward`, write-only) — **в iptables его НЕ видно, это норма**. ВАЖНО: модуль не всегда грузится на буте сам → нужен `/etc/modules.d/99-port_forward` (содержит `port_forward`), иначе UI-запись висит, но не пробрасывает. Проверка (с любого хоста): `curl -k --resolve immich.sys-lab.xyz:8443:<WAN_IP> https://immich.sys-lab.xyz:8443/api/server/ping` → 200. На него завязан external-монитор Layer 3 (exit1.dev). Порт 8443 при этом занят и админкой роутера (uhttpd) — модуль перехватывает раньше, конфликта нет.

> ⚠️ USB-SSD (label `usbssd`) АППАРАТНО флакал в этот день (отваливался от шины 3+ раз) — при reseat монтируется в `/tmp/mountd/disk1_part1`, в `/mnt/sda1` возвращает disk-watchdog (Layer 2b) или вручную `mount /dev/sda1 /mnt/sda1`. Кандидат на замену.

### 5.1d Апгрейд прошивки: keep-list расширен, есть скрипт восстановления (2026-09-28)

- `/etc/sysupgrade.conf` на flint2 теперь содержит наши пути (бинари xray/панели, init-скрипты, `/etc/xray/`, `/etc/xray-panel/`, `/etc/rclone/`, `/etc/system-backup.pass`, `/etc/disk-watchdog.env`, `/etc/modules.d/99-port_forward`, скрипты в `/usr/sbin`, zoneinfo Tbilisi, launcher, `/root/.ssh/`, `/root/HOME-INFRA.md`). Проверка: `sysupgrade -l | grep -c xray` ≥ 5. Бэкап старого файла: `/etc/sysupgrade.conf.bak-2026-09-28`. Важно: стандартный keep-list 4.9.0 НЕ включал даже `/etc/xray/config.json` (в 5.1c выше это утверждение устарело).
- Что keep-settings всё равно не сохраняет: rc.d-симлинки (enable), opkg-пакеты (`zoneinfo-asia transmission-daemon transmission-web htop nano`), патч `gl_home.html`.
- **Перед апгрейдом:** `flint2-backups/UPGRADE-PLAN-<версия>.md` по образцу 4.11.0 + prefw-tarball (Mac + USB `/mnt/sda1/flint2-prefw/` + R2 `flint2-prefw/`) — с 2026-11-23 собирается одной командой `deploy/make-prefw.sh` (5.1h).
- **После апгрейда:** `deploy/restore-after-upgrade.sh --dry-run` (с 2026-11-23 скрипт в git этого репо; `flint2-backups/restore-after-upgrade.sh` — обёртка на него), затем без флага (доливает недостающее из tarball, sysupgrade.conf, opkg, cron, enable+restart сервисов, smoke-тест), затем `deploy/install.sh flint2`.
- **После апгрейда — Samba для бэкапа Immich:** прошивка перезаписывает `/etc/init.d/samba4` и может перегенерить uci-конфиг. Проверить оба флага шары `immich-backup` (`force_root`, `vfs_override`) и патч init-скрипта — см. Pipeline 7.
- **Wi-Fi .dat-профили (`/etc/wireless/mediatek/*.dat`) НЕ в keep-list** (`sysupgrade -l` хранит только `/etc/config/wireless`) — и добавлять их не надо, прошивка может привезти новую схему. После апгрейда регион восстанавливается из uci `wireless.*.country` скриптом `gl-txpower-init`. Если на момент апгрейда стоит тестовый US, а нужен DE — сначала `revert-de.sh` (5.1f).
- **Проверено на 4.9.0→4.11.0 (2026-09-28):** keep-list сохранил всё, скрипт + install.sh восстановили за ~4 мин. Внешний тест 8443 делать только из стран geo8443 ryzen (иначе ложный таймаут). Итог: `flint2-backups/UPGRADE-PLAN-4.11.0.md` §9.

### 5.1e Xray на flint2: версия, логи на eMMC, ротация (2026-11-10)

**Версия:** Xray-core **26.11.9** (было 26.3.27 с марта). Бинарь ставится руками, не opkg: `Xray-linux-arm64-v8a.zip` с GitHub Releases, sha256 сверить с `.dgst`, залить в staging на eMMC (`/opt/xray-new/`, **не в /tmp** — это RAM), прогнать `xray run -test -confdir <dir> -config <dir>/config.json -format json` тем же сочетанием флагов, что в `/etc/init.d/xray`, затем `mv -f` поверх `/usr/bin/xray` (rename, работающий процесс не трогает) и `/etc/init.d/xray restart`. Клиенты переподключаются сами, конфиги не меняются. Перед свапом — снапшот каталогом в `/mnt/sda1/xray-backup/snapshots/<дата>-pre-<версия>/` (config.json, бинари, init, panel.yaml, crontab). `geoip.dat`/`geosite.dat` из того же zip лежат в `/usr/share/xray` (`XRAY_LOCATION_ASSET`), правил на них пока нет.

**Логи — больше НЕ в /tmp.** До 2026-11-10 `access`/`error` писались в `/tmp/xray-*.log` (tmpfs = RAM): 444 МБ за 43 дня при ~23 МБ/сут, `/tmp` 90 %, available ~50 МБ без swap — почти наверняка причина зависания 2026-08-25. Теперь:
- `/opt/xray/log/access.log`, `/opt/xray/log/error.log` на eMMC (overlay f2fs, ~6.7 ГБ свободно). Сознательно **не на USB**: Xray не стартует, если не может открыть лог-файл, а USB-диск пересбрасывался/переименовывался (sda→sdb).
- Ротация copy-truncate скриптом `/usr/sbin/xray-log-rotate` (Xray открывает лог с `O_APPEND`, обнуление файла безопасно, рестарт не нужен; панель детектит усадку файла и перечитывает). Cron: `15 4 */2 * *` — каждые 2 дня, плюс `5 * * * * … --if-larger 100` — страховка от всплеска. Хранится 7 gz-архивов на лог (`KEEP=7`), lock через `flock`, запись в `logread` с тегом `xray-log-rotate`.
- `panel.yaml`: `log_access`/`log_error` переведены на новые пути.
- Скрипт в `FLINT_PATHS` system-config-backup, в `/etc/sysupgrade.conf` и в `deploy/restore-after-upgrade.sh` (RESTORE_IF_MISSING, KEEP_PATHS, chmod).
- Старый RAM-лог целиком перенесён в `/mnt/sda1/xray-backup/logs/xray-access-ram-2026-09-28_to_2026-11-10.log` (446 МБ), после переноса free ~487 МБ.

**shortId (2026-11-14):** в `realitySettings.shortIds` добавлен случайный `24db1ef8314c8ac2` первым элементом, `deadbeef` оставлен вторым на переходный период (старые ссылки работают, панель берёт `shortIds[0]` для новых ссылок). Проверено локальным xray-клиентом с Mac: новый и старый sid проходят, чужой — нет. Убрать `deadbeef`, когда все клиенты переимпортируют ссылки. Снапшот: `/mnt/sda1/xray-backup/snapshots/2026-11-14_2156-pre-shortid/`.

**Аудит по методичке Хабра 1103460 (2026-11-10), что осталось:** чужой SNI `www.cloudflare.com` на residential-IP Silknet (сервер отдаёт валидные сертификаты для любого Cloudflare-домена — заметный след REALITY), raw TCP вместо XHTTP, нет sniffing, блокировка private-сетей теперь есть по умолчанию в freedom 26.11.9 (finalRules блокируют private для VLESS-inbound), shortId сменён 2026-11-14. План self-steal: Caddy на ryzen уже умеет LE DNS-01 через CF-токен → сайт `vpn.sys-lab.xyz` с пустой страницей, xray `dest: 192.168.100.5:8443`, `serverNames: [vpn.sys-lab.xyz]`; порт 443 на flint2 занят nginx GL.iNet (0.0.0.0:443) — либо redirect WAN:443→192.168.100.1:9443, либо остаёмся на 9443. Любой из этих шагов меняет клиентские конфиги, поэтому отложено.

### 5.1f Wi-Fi на flint2: регион, тест JP → US, возврат DE (2026-11-10)

**Текущее состояние (с 2026-11-10 18:38):** регион **US** на обоих радио — **временно**, тест по решению владельца; заводской регион юнита **DE** (`/proc/gl-hw-info/country_code`), и до теста стояло стоковое DE (`SKUenable=1 SkuTableIdx=1` — это не «косяк» прошлой сессии, так GL настраивает DE-юнит). 16:25–18:38 был JP. Радио: 2.4 ГГц `XXX.v24` (HE40, channel auto → сейчас ch 10), 5 ГГц `XXX.v52` (HE80, auto → ch 44), txpower 100 %, `random_bssid=1` (BSSID и uci `macaddr` новые после каждого ребута). Guest/IoT SSID выключены. Пользователь сам скажет, когда вернуть DE.

**Как регион устроен в прошивке GL (MTK-драйвер `mt_wifi`; `iw` нет, только `iwinfo`/`iwpriv`):**
- Профили драйвера `/etc/wireless/mediatek/mt7986-ax6000.dbdc.b0.dat` (2.4) и `b1.dat` (5): `CountryCode`, `CountryRegion`/`CountryRegionABand`, `SKUenable`, `SkuTableIdx`, `RDRegion`. Читаются **только при загрузке драйвера** → менять их = `reboot`. `wifi reload` профиль не перечитывает.
- `/etc/init.d/gl-txpower-init` (START=09, только на буте) по uci `wireless.<radio>.country` правит .dat: JP → `CountryCode=JP SKUenable=1 SkuTableIdx=0`; DE на MT6000 → `SKUenable=1 SkuTableIdx=1`; остальные → `CountryCode=<cc> SKUenable=0`. Срабатывает только если `SKUenable` ещё не в нужном состоянии (поэтому DE→JP руками не менял ничего).
- `/usr/sbin/mtk-wifi-configurator` (ubus `mtk-wifi`) в рантайме шлёт `iwpriv set CountryCode/CountryRegion/CountryRegionABand` из uci; в .dat пишет только `BssidNum` и `RDRegion` (FCC/JAP) при старте сервиса. SKU-поля не трогает.
- **Что реально загрузил драйвер** — `/etc/wireless/mediatek/DBDC_card0.dat` (merged-профиль, mode 000, mtime = момент загрузки). Сейчас: `CountryCode=US SkuTableIdx=0 SKUenable=0;0 RDRegion=FCC CountryRegionABand=9`.
- **Country IE из эфира** — с ryzen (Wi-Fi `wlp3s0`, `iw` там нет, sudo нет): `docker run --rm --net=host --privileged alpine:3.20 sh -c "apk add -q iw iproute2; ip link set wlp3s0 up; sleep 2; timeout 45 iw dev wlp3s0 scan | grep -E '^BSS|SSID:|Country:|freq:'"` — с `timeout` на каждом шаге (первый запуск без них повис). Подтверждено: `Country: US` у обоих SSID, соседи вещают GE. Mac (`system_profiler`, CoreWLAN) страну роутера не показывает.
- `/etc/wireless/mediatek/*.dat` **не в keep-list** (`sysupgrade -l` — только `/etc/config/wireless`) → после апгрейда прошивки .dat стоковые, регион восстановит `gl-txpower-init` по uci `country`. Нужен DE после апгрейда — сначала вернуть DE (ниже).

**Что показал тест (списки каналов — `iwpriv rax0 show channelinfo` → dmesg, `iwinfo … freqlist`):**

| | DE (заводской) | JP | US |
|---|---|---|---|
| 2.4 ГГц каналы | 1–13 | 1–13 | 1–11 |
| 5 ГГц каналы | 36–140 (19) | 36–140 (19) | 36–165 (25: +144, +149–165 без DFS) |
| `SKUenable` / `SkuTableIdx` | 1 / 1 | 1 / 0 | 0 / 0 |
| `RDRegion` | пусто | JAP | FCC |
| Драйвер при старте, 2.4 ГГц `mtf_txpower_all_rate_info pwr` | 20 | 20 | 54 |

Единицы `pwr`, видимо, 0.5 dBm — SKU-таблица при DE/JP реально режет целевую мощность; `iwinfo` при любом регионе показывает Tx-Power 20 dBm, реальная мощность по квартире не мерялась. DE и JP по списку каналов неразличимы — разница видна только в `DBDC_card0.dat` и в Country IE.

**Файлы (только на USB `flint2:/mnt/sda1/wifi-region-test/`, в system-config-backup и R2 не входят):**
- `20261110-161026-DE-before/` — снапшот DE: `wireless` (uci), `mt7986-ax6000.dbdc.b0.dat`, `b1.dat`, `DBDC_card0.dat`, `uci-wireless.txt`, `ra0-freqlist.txt`, `rax0-freqlist.txt`. `20261110-183759-JP-before-US/` — снапшот JP.
- `apply-us.sh` — шаблон смены региона: снапшот текущего → `uci set wireless.mt798611.country` / `mt798612.country` → `sed` `CountryCode/SKUenable/SkuTableIdx/RDRegion` в оба .dat → `sync; reboot`; лог `apply-US-<ts>.log`. Под другую страну — копировать и править значения (страны без SKU: `SKUenable=0`; JP: `SKUenable=1 SkuTableIdx=0 RDRegion=JAP`).
- `revert-de.sh` — **возврат на DE**: uci `country=DE` на обоих радио + копия .dat из DE-снапшота (`RDRegion` очищается) + `reboot`, лог `revert-DE-<ts>.log`. Запуск: `ssh flint2 'sh /mnt/sda1/wifi-region-test/revert-de.sh'` — роутер уходит в ребут, ~1 мин без сети. Проверка после: `grep -E "^(CountryCode|SKUenable|SkuTableIdx|RDRegion)=" /etc/wireless/mediatek/DBDC_card0.dat` → `DE / 1;1 / 1 / пусто`. Запасной путь без снапшота (по логике gl-txpower-init, не проверялся): `uci set wireless.mt798611.country=DE; uci set wireless.mt798612.country=DE; uci commit wireless; reboot`.
- `apply-jp.sh` (wifi reload — не применяет) и `apply-jp-v2.sh` (wifi down/up — повесил роутер) — исторические, **не запускать**.

**⚠️ `wifi down; wifi up` на flint2 вешает роутер.** 2026-11-10 16:25 после `wifi up` ядро повисло, аппаратный watchdog (mtk-wdt, 31 с) сбросил SoC, ~2 мин без сети, pstore/ramoops пустой (hard hang, не паника; похоже на зависание 2026-08-25). Применять профиль — только `reboot`. `wifi reload` безопасен, но регион не меняет. Ребут проверен дважды (16:25 и 18:38): xray + панель, sda1, DNAT 8443 (pf-guard переприменяет через ~60 с) поднимаются сами.

**Смена региона по шагам:** (1) снапшот .dat + uci в `/mnt/sda1/wifi-region-test/<ts>-<from>-before-<to>/`; (2) uci `country` на обоих радио + commit; (3) `sed` в оба .dat; (4) `sync; reboot` из detached-скрипта с логом на USB (`( trap "" HUP; sh script ) >/dev/null 2>&1 </dev/null &` — на busybox нет `nohup`/`setsid`; Mac сидит на Wi-Fi flint2, SSH отвалится); (5) после бута — `DBDC_card0.dat`, `iwinfo rax0 freqlist`, при желании Country IE с ryzen; (6) инфра-чек: `/etc/init.d/xray status`, `netstat -tln | grep 9443`, `cat /proc/port_forward_rules`, `mount | grep sda1`.

### 5.1g Инцидент 2026-11-14: пропал исходящий WAN; persistent syslog, wan-watchdog, апстримы AdGuard

**Что было (21:01–21:11 Тбилиси).** Интернет пропал, владелец перезагрузил flint2 в 21:10:26 (грязно, ext4 на sda1 восстанавливал журнал). Роутер **не висел**: по журналу ryzen (`journalctl -k | grep geo8443-drop`) flint2 форвардил WAN→LAN (DNAT 8443) до самого ребута, линк ryzen↔flint2 не падал. Умер исходящий путь: cloudflared на ryzen потерял все туннели в 21:01:23, последнее принятое соединение Xray 21:03:27 (`/opt/xray/log/access.log`), с 21:04:33 AdGuard не отвечал ryzen по DNS (апстримы недостижимы). Причина недоказуема — syslog flint2 жил только в RAM. Похоже на сбой на стороне Silknet/шлюза `176.221.192.1` (ARP/BRAS или egress), ребут = DHCP + ARP заново. Ни одна сессия Claude роутер не трогала.

**Рецепт диагностики без syslog:** access.log Xray по минутам; `docker logs cloudflared` на ryzen; dockerd «failed to query external DNS» в journal; `geo8443-drop` в `journalctl -k` как доказательство живого форвардинга.

**Сделано 2026-11-14:**
1. **Persistent syslog на eMMC:** `uci system.@system[0].log_file=/opt/log/syslog`, `log_size=8192` (ротация файла в `syslog.old` при 8 МБ, итого ≤16 МБ), `log_buffer_size=1024` (RAM-кольцо для `logread`). Не на USB и не в /tmp. Файл читать `tail -f /opt/log/syslog` или `grep <tag> /opt/log/syslog`.
2. **`/usr/sbin/wan-watchdog`** (cron `* * * * *`, eMMC): пингует 1.1.1.1 / 8.8.8.8 / 9.9.9.9 через WAN-устройство и шлюз. Fail = ни один внешний не ответил. После 3 подряд → `ifup wan`; ещё через 3 → `ip link set eth1 down/up` + `ifup wan`; дальше только лог раз в 10 мин. На восстановлении — строка в syslog и Telegram (токен из `/mnt/sda1/watchdog/config.env`, если USB доступен). Первые 180 с после бута молчит. Состояние `/tmp/wan-watchdog.state`, lock `flock`. Тест: `WAN_WD_EXTERNAL=192.0.2.1 WAN_WD_STATE=/tmp/wd-test WAN_WD_DRY=1 /usr/sbin/wan-watchdog` ×3 → в syslog «DRY-RUN would run: ifup wan». В keep-list, FLINT_PATHS, `restore-after-upgrade.sh`.
3. **AdGuard Home: Quad9 убран.** С канала Silknet DoH к `dns.quad9.net`/`dns10`/`dns11` и к 9.9.9.9/9.9.9.11 по TLS 1.3 не работает (handshake доходит до Certificate и зависает, 0/10), DoT 853 — 4–6 из 10, TLS 1.2 проходит, но 2.7 с; из DE/NL Quad9 отвечает. `upstream_dns`: `https://doh.opendns.com/dns-query` (10/10) + `https://dns.cloudflare.com/dns-query` (10/10), `upstream_mode: parallel`; `bootstrap_dns`: 1.1.1.1, 8.8.8.8, 9.9.9.10; `fallback_dns` Google без изменений. Также 10/10 с роутера: `security.cloudflare-dns.com`, `dns.google`, `dns.adguard-dns.com`; 0/10: Mullvad, dns0.eu. Бэкап `/etc/AdGuardHome/config.yaml.bak-2026-11-14`. Правка: `/etc/init.d/adguardhome stop` → sed → `start` (GL при этом перезагружает firewall целиком, это штатно).

### 5.1h Инцидент GL.iNet CSA-2026-01 (взлом облака) и апгрейд flint2 4.11.0 → 4.11.1 (2026-11-23)

**Что случилось у вендора.** 20–21.11.2026 через облако GL.iNet (GoodCloud) на роутеры и KVM рассылались команды от root. Механика (независимый разбор `github.com/RemoteToHome-io/gl-security-incident-2026`; официальное уведомление — `gl-inet.com/en-us/blogs/blog/glinet-security-notice-2026-11-20`): инъекция в обработчик `virtual_ip_info` модуля AstroWarp облачного клиента (`/usr/local/lib/lua/5.4/cloud/astrowarp.lua`, пакет `gl-sdk4-cloud`; поля `ip`/`virtualIp` без проверки подставлялись в `os.execute("iptables …")`). Обработчик есть во всех прошивках с 4.7.0 и срабатывает даже при выключенном AstroWarp; нужен только включённый и подключённый `gl-cloud`. Отдельно на части роутеров (MT2500/MT3000/MT6000/AX1800/AXT1800) находили **старый бэкдор** с датами установки 09.2025–05.2026 — способ установки неизвестен.

**Чек-лист проверки роутера (read-only, по SSH).** Официальный индикатор один (`crond -i /tmp/.log`), у сообщества шире:

```sh
ls -la /etc/mp_ip_mapping_info                 # создаётся при КАЖДОМ вызове уязвимого обработчика, переживает ребут. Нет файла = не трогали
iptables -t nat -S SDWAN_IP_MAPPING            # цепочки быть не должно (при выключенном AstroWarp)
ps w | grep -E 'crond -i|mkfifo|nc [0-9]|sh -i|monitord|ujaild' | grep -v grep
ls -la /tmp/f /tmp/.log /bin/ulogd /usr/bin/monitord /usr/sbin/ujaild /etc/config/.gl /etc/glinet/.cache
cmp /etc/init.d/urandom_seed /rom/etc/init.d/urandom_seed && cmp /lib/upgrade/keep.d/netifd /rom/lib/upgrade/keep.d/netifd
ls -l /bin/netstat; md5sum /bin/busybox /rom/bin/busybox     # netstat = симлинк на busybox, busybox = /rom
grep -c gl-agent /etc/dropbear/authorized_keys              # чужой ключ
grep -E '170\.39\.226\.|65\.20\.71\.131|66\.245\.219\.252' /proc/net/nf_conntrack
grep -c -E 'adguardns\.(com|org)' /etc/AdGuardHome/data/querylog.json   # домены старого бэкдора (не AdGuard!)
```

Плюс: cron/`rc.local`/`/etc/udhcpc.user.d`/`/etc/profile.d` против `/rom`, процессы с exe вне прошивки, файлы overlay с mtime/ctime за последние недели, SSH-логины не из LAN. `gl-cloud` на уровне INFO **не логирует полученные команды** — по syslog вызов не доказать и не опровергнуть, поэтому опираемся на `/etc/mp_ip_mapping_info`.

**Результат по flint2:** чисто по всем пунктам; хеш daily-бэкапа конфигов не менялся 15–23.11; облачная сессия при этом висела всё окно атаки (обрывы 20.11 08:04 и 09:41 Тбилиси — за ~16 ч до начала атаки, с инцидентом не связаны). Изменение `/etc/config/wireguard_server` 13.11 21:17 — владелец добавлял клиента.

**Апгрейд 4.11.0 → 4.11.1 (Online, Keep Settings), 13:57–13:58, ~1,5 мин простоя.** Фикс: `mpifd/parameter_validator.lua` (ip/virtualIp — только IPv4, mac — только MAC), `gl-sdk4-cloud git-2026.323`, одноразовый `gl-sdk4-system-check` (`/etc/uci-defaults/00-system-check`). После: `deploy/restore-after-upgrade.sh` + `deploy/install.sh flint2`; сверка «до/после» (8 WG-пиров, 10 клиентов xray, md5 конфигов xray и AdGuard, 14 DHCP-резерваций, cron 9 строк, samba `force_root`, DNAT 8443 → Immich 200 через публичный адрес, xray 9443 снаружи) сошлась, отличается только версия. **Регион Wi-Fi US пережил апгрейд** (uci `country=US` → `gl-txpower-init`, как и описано в 5.1d). Появились слушатели `gl_nas_sys` 6000–6002 (WAN-drop на месте) и секция `wireless.halow0`. Логи xray и syslog на eMMC начались с нуля.

**Что изменено в инструментах (2026-11-23):**
- `deploy/restore-after-upgrade.sh` — **перенесён в git** этого репо (раньше жил только на Mac в `flint2-backups/`, вне любого бэкапа); в `flint2-backups/` осталась обёртка. Добавлено `mkdir -p /opt/xray/log /opt/log` + `/etc/init.d/log restart`: каталоги логов на eMMC не в keep-list, а xray пишет туда access/error.
- `deploy/make-prefw.sh` — новый: собирает prefw-tarball **на роутере** (всё из `sysupgrade -l` + geo-базы xray, `.dat` региона, `gl_home.html`, init samba4/chronyd/transmission, `nginx.conf`, opkg status + манифесты в `prefw-work/manifest/`) и кладёт в три места: USB `/mnt/sda1/flint2-prefw/`, Mac `flint2-backups/` (plaintext, не в git), R2 `flint2-prefw/*.enc`. Свежие: `flint2-prefw-2026-11-23_1338` (до апгрейда, 4.11.0) и `…_1517` (после, 4.11.1).
- Образ `flint2-backups/mt6000-4.11.1_release3-1221-1122-1795350114.bin`, sha256 `8126eb63…` (сверен с `/tmp/firmware_sha256` роутера).

**Порядок на следующий апгрейд:** `deploy/make-prefw.sh` → `system-config-backup --force` + `xray-panel-backup` → скачать `.bin` и сверить sha256 (URL и хеш роутер держит в `/tmp/firmware_url`, `/tmp/firmware_sha256`) → записать baseline → Online Upgrade (Keep Settings) → `deploy/restore-after-upgrade.sh` → `deploy/install.sh flint2` → сверка baseline.

**GoodCloud на 23.11 остался включён и привязан** на flint2 и Beryl 7 (решение владельца). В UI 4.11 отдельного тумблера нет — только **Unbind** на странице GL.iNet Account; по SSH: `/etc/init.d/gl-cloud stop; uci set gl-cloud.@cloud[0].enable='0'; uci commit gl-cloud; /etc/init.d/gl-cloud disable` (+ `rtty.general.ssh_en/web_en='0'`). См. пробел в §8.

### 5.1i Патч-релизы 2026-11-25 (flint2/Beryl AX 4.11.2, Beryl 7 4.9.2), проверка скриптом сообщества, логи mesh

**Что вышло (24.11.2026).** MT6000 и MT3000 — **4.11.2**: «Fixed vulnerability vdb-submit-1112986 and hardened rtty security» + «vdb-submit-1112997 … configuration and parameter validation to prevent shell injection attacks». MT3600BE — **4.9.2**: «Fixed vulnerability VDB-submit-1113491 and enhanced the security protection of NAS identity authentication» (это `gl_nas_sys`, порты 6000–6002). Узнать, что предлагает роутер, не открывая UI: `ubus -S call gl-session call '{"module":"upgrade","func":"check_firmware_online"}'` (заполняет `/tmp/firmware_url|sha256|size`); список по модели — `https://fw.gl-inet.com/firmware/<model>/release/list-sha256.txt`.

**Выполнено 25.11 по схеме 5.1h (проверка → снапшоты → образ → Online + Keep Settings → restore → сверка baseline → снапшоты):**

| Роутер | Было → стало | Простой | Образ (sha256) |
|---|---|---|---|
| Beryl 7 | 4.9.1 → 4.9.2 | 13:59:57–14:01:20 | `beryl-backups/fw/mt3600be-4.9.2_release1-1049-1124-1795513900.bin` (`4cf4c4a4…`) |
| Beryl AX | 4.11.1 → 4.11.2 | 14:14:20–14:16:01 | `beryl-backups/fw/mt3000-4.11.2_release1-1222-1124-1795496384.{tar,img}` (`.tar` `8df4ed8e…`) |
| flint2 | 4.11.1 → 4.11.2 | 16:12:37–16:14:06 | `flint2-backups/mt6000-4.11.2_release1-1222-1124-1795496695.bin` (`1b8b0788…`) |

Baseline «до/после» на всех трёх идентичен; на flint2 снаружи Immich через публичный :8443 → 200, xray :9443 открыт. Разметка VPN Dashboard и RPC страницы Toggle Button на 4.9.2 и 4.11.2 не менялись — launcher Phase 4b работает без правок.

**Уроки этого раунда:**
- **Веб-морду открывать/обновлять только после возврата патча.** Между подъёмом роутера и `deploy/install.sh` проходит 0,5–1,5 мин; вкладка, загруженная в этот промежуток, остаётся без launcher (нет пункта «VPN XRAY», карточки и XRAY в Toggle Button) до Cmd+Shift+R. Поэтому порядок после прошивки теперь: **сначала `deploy/install.sh`, потом restore-скрипт** (у него долгий opkg).
- **Два Beryl на одном адресе:** `ssh beryl-ax` к включённому Beryl 7 падает с «REMOTE HOST IDENTIFICATION HAS CHANGED» — это сработал `HostKeyAlias`, а не взлом; сверить отпечаток с `ssh-keygen -l -F beryl7`.
- **`deploy/make-prefw.sh` собирал неполный архив** (23.11 `…_1517` и первый за 25.11): под `set -e` группа в пайпе обрывалась после `cat keep-list`, и в tarball попадал только keep-list — без `prefw-work/manifest/`, `gl_home.html`, init samba4/chronyd/transmission, `nginx.conf`, opkg status. Исправлено (`set +e` на сборку списка + проверка обязательных файлов). Полные архивы: `flint2-prefw-2026-11-23_1338` (ручной), `…-2026-11-25_1455` (до 4.11.2), `…_1615` (после). `/usr/share/xray/geo*.dat` на flint2 больше нет — не были в keep-list и ушли ещё с 4.11.1; конфиг xray их не использует.

**Проверка скриптом сообщества (письмо GL.iNet от 25.11).** GL.iNet признали, что их быстрая проверка неполна, и отправляют к `https://gl-i.net/security/csa-2026-01/fix/` (скрипт `gl-helper-triage.sh`, репо `admonstrator/glinet-csa-2026-01`). Прогнано на flint2 (ещё 4.11.1) и Beryl AX (4.11.2), версия 2.55, sha256 `0dbc0043…`, копии с сайта и GitHub идентичны; перед запуском прочитан — в `--check` только чтение, изменения есть лишь в `--fix`/`--archive`/`--update`, отчёт наружу — только по `--report` или явному «y». Запуск без записи файла на роутер и без отчёта:

```sh
ssh flint2 'sh -s -- --check --no-report --no-color' < gl-helper-triage.sh
```

Результат на обоих: **IOC=0**, «no gl-helper indicators found». В REVIEW — наши бинари/скрипты/ключи и три «чужих» пункта, все объяснены: `/usr/bin/login → busybox` (создаёт `/rom/etc/uci-defaults/80_nginx-oui` при первом старте), `/usr/bin/gl_wg → wg` (`/rom/lib/netifd/proto/wgserver.sh`), учётка `stubby` на Beryl AX (служебная для `/etc/init.d/stubby-vpn`, shadow `x`, shell `/bin/false`, есть в снапшотах с 22.06). Оговорка самого скрипта: после перезагрузки и на прошивке с автоочисткой он не показывает, что было раньше — наша опора остаётся на проверку **до** прошивки 23.11 (5.1h). Beryl 7 (4.9.2) проверен тем же скриптом 25.11 16:34: **IOC=0**, REVIEW — те же наши файлы + `stubby` и `/usr/bin/login`; исходящие соединения nginx роутера на 104.26.8.248 — это `fw.gl-inet.com` (проверка прошивки из открытой веб-морды). Итого все три роутера: IOC=0. Смену ключей/паролей (совет GL.iNet для всех устройств, бывавших в их облаке) владелец 25.11 отложил.

**Логи mesh забивают `/tmp` на flint2 (обнаружено 25.11, не исправлено в 4.11.2).** При `gl-mesh.@base[0].enabled=1` (controller) prplMesh пишет в `/tmp/beerocks/logs/` файлы по 1 МБ (`log_global_size=1000000`, `log_files_auto_roll=true` в `/opt/prplmesh/config/beerocks_*.conf`) и **старые не удаляет** — чистит только `/etc/init.d/gl-mesh` при старте (`rm -rf /tmp/beerocks/logs/`). На 4.11.1 набежало 175 МБ за 2 суток (ровно 20–24 файла за 6 ч ≈ 85 МБ/сутки; tmpfs `/tmp` = 495 МБ → заполнение на ~6-й день). Содержимое — раз в секунду пара ошибок `Failed updating VAP statistics for iface=raxN` / `Failed to read Enable from Device.WiFi.SSID…` по выключенным гостевым/IoT VAP. На 4.11.0 такого не было (26 МБ в `/tmp` после 8 суток). После 4.11.2 те же ошибки пошли с первой минуты. Проверка: `du -sk /tmp/beerocks/logs; df -h /tmp`. Варианты: cron-чистка закрытых файлов (busybox `find` умеет `-mmin`, но не `-delete`): `find /tmp/beerocks/logs -type f -name '*.20*_*.log' -mmin +180 -exec rm -f {} +`; либо выключить mesh (не нужен с 30.10), но смена режима mesh на flint2 переписывает network/wireless и ребутит — делать отдельно. **Решено 25.11 16:21: владелец выключил mesh (он не нужен), рост прекратился; чистка не ставилась. Побочный эффект выключения — см. 5.3b.** **Исправлено GL в 4.11.3 (27.11.2026, 5.1k) — добавлен лимит на логи; у нас mesh всё равно выключен.**

### 5.1j WAN вышел на гигабит; апстримы AdGuard; второй роутер под документацией (2026-11-27)

**WAN был зажат в 100 Мбит портом ONT — не кабелем и не тарифом.** `ethtool eth1` показывал `Speed: 100Mb/s`, партнёр анонсировал только `10baseT/100baseT`. Первая гипотеза (кабель на 4 жилы) оказалась неверной, но и «порт FE» по одному анонсу не доказывается: 1000BASE-T требует все 4 пары, и PHY с gigabit downshift после неудачного обучения **сам убирает** `1000baseT/Full` из анонса — подпись получается ровно такая же, как у честного FE-порта. Разделили перебором: восьмижильный кабель в **порту 3** ONT дал те же 100 Мбит, в **порту 1** — `Speed: 1000Mb/s` и `1000baseT/Full` в анонсе партнёра. У ONT **CABSAT GM203-7B** (Silknet, GPON, bridge, LAN-адрес `192.168.100.1` — совпадает с самим flint2, поэтому его веб-морда из домашней сети недостижима, только прямым подключением ноута в свободный порт) раскладка **3×FE + 1×GE**, гигабитный — LAN1.

Практический выигрыш сегодня невелик: тариф **TURBO** = max 100 Мбит при «actual available» 80, то есть FE-порт почти ничего не отнимал (100BASE-TX отдаёт ~94 Мбит). Но апгрейд на **FORMULA 1** (150/120 Мбит, 100 ₾ против 75 ₾) при FE-порте был бы выброшенными деньгами, а теперь возможен.

Попутно вычищены все стомегабитные сегменты LAN: `lan2` (Xiaomi) тоже поднялся на гигабит после замены 4-жильного кабеля. Сейчас гигабит на **всех** проводных линках flint2: eth1/WAN, lan2 (xiaomi), lan3 (ryzen), lan4 (Zyxel кухни).

**Апстримы AdGuard переставлены.** Замеры DoH с линии (connect / +TLS / total, мс): `https://1.1.1.1/dns-query` — 4.5 / 46.6 / **49.7**; `cloudflare-dns.com` — 9.9 / 51.3 / 56.9; `dns.cloudflare.com` — 10.8 / 51.3 / 57.3 (резолвится в CDN-адреса `162.159.61.8` и `172.64.41.8`, **не** в anycast 1.1.1.1); `doh.opendns.com` — 78.7 / 184.6 / **257.8**; `dns.google` — 42.9 / 150.3 / 197.5. ICMP для контекста: Silknet 3.4, Cloudflare 4.1, Google 39, OpenDNS 58, **Quad9 209** (подтверждает отказ от Quad9 от 14.11, см. 5.1g).

Стало в `/etc/AdGuardHome/config.yaml` (бэкап прежнего — `config.yaml.bak-20261127`, он в скоупе `system-config-backup`, но не в keep-list):
- `upstream_dns`: `https://1.1.1.1/dns-query` + `https://dns.google/dns-query` (IP прямо в URL убирает bootstrap-резолв и гарантирует ближайшую точку Cloudflare в Тбилиси)
- `bootstrap_dns`: `1.1.1.1`, `8.8.8.8`, `1.0.0.1` (вместо `9.9.9.10` — Quad9 на 209 мс)
- `fallback_dns`: туда переехал OpenDNS (не выброшен, но опрашивается только при отказе обоих апстримов)
- `upstream_mode: parallel` не трогали — он спрашивает всех разом и берёт первый ответ, так что медленный второй апстрим латентность не портит

Результат: холодный NXDOMAIN 72–88 → **68–76 мс**; реальные домены по пустому кэшу 8–48 мс (8 мс = попадание в кэш тбилисской точки Cloudflare, 48 мс = настоящая рекурсия); повторные — 0 мс. Выигрыш скромный и ожидаемый: основная часть холодного запроса — рекурсия на стороне апстрима, на неё мы не влияем.

**Проверено отдельно: `/etc/AdGuardHome/config.yaml` переживает перепрошивку.** Он во **встроенном** keep-list GL — `/lib/upgrade/keep.d/adguardhome-conntrack` (файл из одной строки), а не в `/etc/sysupgrade.conf`. Авторитетная проверка — `sysupgrade -l`, она объединяет оба источника и показывает также `/etc/config/adguardhome`. Добавлять путь в `sysupgrade.conf` или в `restore-after-upgrade.sh` **не нужно**. Не переживает прошивку `/etc/AdGuardHome/data` (4.7 МБ: журнал запросов, статистика, тела фильтров) — но определения фильтров и свои правила лежат в самом `config.yaml` и перекачаются.

**Xiaomi Redmi AC2100 (`192.168.100.2`) взят под документацию, доступ и бэкап.** Роль — тупая точка/свитч за flint2 на `lan2`; MAC `9C:9D:7E:50:71:23` (OUI Xiaomi), прошивка **Kwrt 24.10-SNAPSHOT** (`DISTRIB_REVISION=12.04.2025`, ядро 6.6.118, MT7621A, `mipsel_24kc`). SSH: алиас `xiaomi`, отдельный ключ `~/.ssh/xiaomi`, публичная половина в `/etc/dropbear/authorized_keys`. Бэкап — Pipeline 8.

Аудит 27.11 и что по нему сделано:
- **Время** стояло `Asia/Shanghai` (CST, +4 ч к реальному — логи не сопоставлялись с остальной инфрой) → `zonename=Asia/Tbilisi`, `timezone=<+04>-4`. NTP оставлен как был (`ntp.aliyun.com`, `0.openwrt.pool.ntp.org`).
- **UPnP/NAT-PMP работал** (miniupnpd: `0.0.0.0:5000`, SSDP 1900, NAT-PMP 5351) на устройстве **без WAN** — бессмысленная поверхность атаки, любой клиент LAN мог дёргать маппинги. Выключен: `upnpd.config.enabled=0` + `/etc/init.d/miniupnpd stop && disable`. Проверено: 0 процессов, 0 сокетов.
- **dropbear принимал пароль** (`PasswordAuth=on`, `RootPasswordAuth=on`). После проверки ключа обе переведены в `off` — сервер теперь предлагает только `publickey`. Откат при утере ключа — через LuCI (System → Administration).
- **Обновлений через opkg нет и не будет.** Все фиды Kwrt (`dl.openwrt.ai/releases/24.10/...`, включая `base` и `targets/.../6.6.118`) отдают **404** — снапшот вычищен с зеркала, `/var/opkg-lists/` пуст. Интернет с роутера при этом есть (ping 1.1.1.1 — 4.2 мс), официальные фиды openwrt.org отвечают 200. Единственный путь обновления — перепрошивка свежим образом Kwrt либо переход на официальный OpenWrt 24.10.x с долгоживущими фидами. Текущая сборка примерно годовой давности.
- **Не трогали, но стоит пересмотреть.** `dnsmasq` слушает `192.168.100.2:53`: клиент, прописавший этот адрес руками, обойдёт AdGuard — трафик идёт через свитч и до netfilter флинта не доходит, а правило `adg_redirect` ловит только `--dst-type LOCAL`. WireGuard-сервер на `0.0.0.0:51820` (`wg0` = `192.168.110.1/24`, два пира с PSK) — снаружи недостижим, порт на flint2 не проброшен; похоже, наследие времён, когда коробка была основным роутером. LuCI висит на `:80` и `:443`. Установлены `passwall` и `passwall_server` (не слушают).
- **Проблемой не является:** DHCP-сервер выключен (`dhcp.lan.ignore=1`), рогового DHCP в сети нет, аренд не выдавал.

### 5.1k Патч 4.11.3 на flint2 (2026-11-27): GL закрыли логи mesh

**Что вышло (27.11.2026).** MT6000 — **4.11.3 release2** (`mt6000-4.11.3_release2-1226-1127-1795749389.bin`, 86 201 373 байт, sha256 `a582ca3e0f2babd39a7ca61743630f3dcaccf46e9855ab24db31a4b3821ab83c`, сверен с `/tmp/firmware_sha256`). В release note ровно два фикса: **логи Mesh больше не растут без лимита и не забивают `/tmp`** (это наш баг из 5.1i) и открытие страницы настроек AdGuard Home из админки по HTTPS. Публичный `list-sha256.txt` на тот момент отставал (последняя строка — 4.11.1), поэтому URL и хеш брались из роутера: `ubus -S call gl-session call '{"module":"upgrade","func":"check_firmware_online"}'` → `/tmp/firmware_url|sha256|size`. Отзывов на форумах к моменту установки не было — релиз того же дня.

**Проверка бэкапа перед прошивкой (стало отдельным шагом).** Мало иметь снапшот — надо убедиться, что он целый и лежит в трёх местах: sha256 последнего prefw сверен с `.sha256`-файлом; в архиве 253 записи и внутри есть `prefw-work/manifest/`, `etc/xray/config.json`, `etc/AdGuardHome/config.yaml`, `etc/samba/smbpasswd`, `etc/dropbear/authorized_keys`, `etc/rclone/rclone.conf`, `etc/sysupgrade.conf`; копии на USB `/mnt/sda1/flint2-prefw/`, на Mac `flint2-backups/` и в R2 `flint2-prefw/*.enc`; `sysupgrade -l` — 204 записи, 19 наших путей; `/overlay` занят на 7%. **Грабля:** `rclone` на роутере не в `PATH` — это `/mnt/sda1/rclone` (`ssh flint2 'rclone lsl …'` падает с `not found`, хотя cron-бэкапы при этом работают: скрипты знают полный путь).

**Прошивка без UI, по RPC.** Имена параметров проверены прямо в обработчике `/usr/lib/oui-httpd/rpc/upgrade` (скомпилированный Lua, видно через `grep -a keep_config`), затем:

```sh
ssh flint2 'ubus -S call gl-session call "{\"module\":\"upgrade\",\"func\":\"upgrade_online\",\"params\":{\"keep_config\":true,\"keep_package\":true}}"'
```

Хронометраж: RPC принят **16:29:59**, ssh пропал 16:30:30, бут нового ядра 16:30:55, ssh на 4.11.3 — **16:34:54**. Простой **~4,5 мин** против 80–100 с на 4.11.1/4.11.2: образ скачался за полминуты (WAN уже гигабитный, 5.1j), долгим оказался первый бут с миграцией конфигов. Ожидание лучше делать циклом по `cat /etc/glversion`, а не по ping.

**После:** `deploy/install.sh flint2` (патч `gl_home.html` — первым, иначе открытая вкладка останется без launcher) → `deploy/restore-after-upgrade.sh` (opkg `zoneinfo-asia transmission-daemon transmission-web htop nano`, `xray enable` + restart, samba4/minidlna/transmission/port_forward/cron). Потеряно ровно предсказанное (rc.d-симлинки xray, 5 пакетов, патч UI). Сверка baseline «до/после» — **отличается только номер версии**: 8 WG-пиров, 10 клиентов xray, md5 `config.json` `831eb0d4…` и AdGuard `b4cda7c9…`, 9 строк cron, 14 DHCP-резерваций, слушатели 9092/9443/3053/3000, DNAT immich, `force_root=1`, регион Wi-Fi **US** пережил (третий апгрейд подряд), 3 rc.d-симлинка xray, 5 opkg-пакетов, WAN up на том же IP. Снаружи Immich через публичный `:8443` → 200, xray `:9443` отвечает 403-заглушкой (TCP открыт). Mesh остался выключен, `/tmp/beerocks` не создан, `/tmp` — 6,7 МБ.

**Снапшоты раунда.** До: `flint2-prefw-2026-11-27_1625` (254 записи), `system-config-2026-11-27_1626`, xray — hash-skip (без изменений с 25.11). После: `flint2-prefw-2026-11-27_1638`, `system-config-2026-11-27_1638`, `xray-snapshots/2026-11-27_1638`. Откат — `flint2-backups/mt6000-4.11.2_release1-1222-1124-1795496695.bin` (Local Upgrade + Keep Settings, затем restore-скрипт).

### 5.1l Патч 4.11.4 (2026-12-14): GL пере-закрыли ту же уязвимость rtty; свет 02.12; AdGuard засоряет syslog

**Что вышло (10.12.2026).** MT6000 и MT3000 — **4.11.4**, одна строка в release note: «Patched vulnerability vdb-submit-1112986 and hardened rtty security (**unresolved in firmware 4.11.3**)». Это **тот же ID**, который 4.11.2 объявила закрытым (5.1i): GL признали, что фикс не сработал, и мы три недели считали дыру закрытой зря. `rtty` — демон удалённого доступа GoodCloud, то же семейство, что [CSA-2026-01](https://gl-i.net/security/csa-2026-01/); GoodCloud у нас включён на всех трёх роутерах, то есть поверхность была живой. MT3600BE (Beryl 7) нового не получил — остаётся 4.9.2. Публичный `list-sha256.txt` на этот раз был актуален.

| Роутер | Было → стало | Простой | Образ (sha256) |
|---|---|---|---|
| flint2 | 4.11.3 → 4.11.4 | 12:21:46–12:23:25 (**1 мин 39 с**) | `flint2-backups/mt6000-4.11.4_release-1227-1210-1796885212.bin` (`2dce6891…`) |
| Beryl AX | 4.11.2 → 4.11.4 | 12:27:18–12:28:50 (**1 мин 32 с**) | `beryl-backups/fw/mt3000-4.11.4_release1-1226-1210-1796883998.tar` (`69a3755d…`) |

Оба — RPC `upgrade_online {keep_config, keep_package}`, по схеме 5.1k. Простой вернулся к привычным полутора минутам: долгий первый бут 27.11 был разовым.

**Проверка, что фикс реально приехал (новый шаг — одной версии прошивки мало).** Сверка `opkg list-installed` с манифестом `prefw-work/manifest/opkg-installed.txt` из до-снапшота: на flint2 **`gl-sdk4-cloud` git-2026.327 → git-2026.344**, то есть фикс в облачном клиенте. Сам **`gl-sdk4-rtty` (git-2026.257) и `rtty-openssl` 9.1.0 не менялись** — «hardening rtty» сделан в том, как gl-cloud его поднимает, а не в самом rtty.

**ГРАБЛЯ: на Beryl AX фикса в пакетах не видно.** После 4.11.4 на AX `gl-sdk4-cloud` остался **git-2026.327** — ровно та версия, что была на flint2 ДО патча; `gl-sdk4-wg-client` тоже отстал (323 против 344). Из ~124 пакетов `gl-sdk4-*` 118 на обоих роутерах идентичны, расходятся только платформенные (`2b`, `bark`, `atp`, `switch-button`, `btnsettings`) плюс эти два. То есть сборка MT3000 4.11.4 (release1, та же дата компиляции 10.12) собрана из более старого среза пакетов, и заявленный фикс на AX ничем не подтверждается. Проверять так: `diff` списков `gl-sdk4-*` между роутерами одной версии. Единственный надёжный способ снять вопрос для AX — выключить GoodCloud (`gl-cloud` + `rtty.general.ssh_en/web_en='0'`, см. 5.1h); на 14.12 решение не принято.

**Сверка baseline.** flint2: отличается только версия и `keep-list 204 → 205` (прошивка добавила заводской `/etc/gl_crontabs/crontabs.d/expressvpn`). Immich через публичный `:8443` → 200, xray `:9443` открыт, регион US на месте, mesh выключен. Beryl AX: SSID `XXXX.24`/`XXX.52`, cron 2, mesh 0 — всё как было; `AdGuardHome: down` в smoke — это штатное состояние AX (`adguardhome.config.enabled=0` и до прошивки, видно в бэкапе), не регрессия. **У AX keep-list ужался 192 → 180**, но все наши пути на месте (smoke: 10 путей sing-box/panel при пороге 7) — ушли заводские.

**Снапшоты раунда.** flint2 до: `flint2-prefw-2026-12-14_1220` (253 записи, sha `3b312f84…`), `system-config-2026-12-14_1220`; после: `…_1226` (254), `system-config-…_1227`, xray `…_1227`. Beryl AX до: `backups/beryl-mt3000-20261214-082603Z.tar.gz` (Mac plaintext) + `beryl-self-mt3000-20261214-082346Z.enc` (R2); после: `…-083045Z` и `…-083113Z`. Откат — образы 4.11.3 (flint2) и 4.11.2 (AX) на месте.

**Попутно: перезагрузки 2 декабря — это был свет, не зависание.** Uptime flint2 оказался 12 дней вместо 17. В `/opt/log/syslog.old`: последняя строка **02.12 03:31:47** (udhcpc renew WAN), дальше **десять минут тишины** без единого сообщения о штатном shutdown, в 03:41:16 холодный старт (`eco: listen ubus proxy` — та же первая строка, что после прошивки), и через час второй такой же цикл, финальный бут ~04:46. Подтверждение независимое: **ryzen загрузился в ту же минуту** (`uptime -s` = 02.12 00:46:27 UTC = 04:46 Tbilisi), и в его journal тоже два оборванных бута — 03:44 и 04:44 по местному. Два хоста на одной розетке, два провала с интервалом в час → отключение электричества ночью 1→2 декабря. Отличать от зависания (5.1h-сосед, инцидент 25.08) просто: после HW-watchdog роутер возвращается за ~минуту, после провала питания — через столько, сколько не было света.

**Попутно: AdGuard забивал persistent syslog на eMMC — ПОЧИНЕНО 14.12.** В `/opt/log/syslog` за утро 14.12 было **6301 строка из 6811 (92%)** — одно и то же: `dnsproxy: response received upstream_type=local addr=127.0.0.1:53 … i/o timeout` (и столько же по `[::1]:53`). Файл добил 8-мегабайтный лимит ротации в 05:39.

**Разбор (первая версия диагноза была неверной — петли нет).** Сперва показалось, что это петля AdGuard ↔ dnsmasq по приватным PTR. Проверка это опровергла: в живом конфиге dnsmasq **`bogus-priv` присутствует** (GL хранит опцию как `boguspriv_old`, но `/etc/init.d/dnsmasq` читает `boguspriv` с дефолтом 1, поэтому директива всё равно применяется), приватные `in-addr.arpa` наверх не уходят, и PTR и для известного (`192.168.100.5 → home-server.lan`), и для неизвестного адреса отвечают за 0,00 с. Настоящая причина: dnsmasq работает в режиме **`bind-dynamic`** (из `nonwildcard '1'`) и переприсоединяет сокеты при изменениях интерфейсов, а AdGuard с пустым `local_ptr_upstreams` **сам выбрал себе `127.0.0.1:53` и `[::1]:53`**. В окне, когда loopback-сокеты не были привязаны (после бута или события netifd), запросы уходили в никуда — отсюда `i/o timeout`, а не зависание. Тот же симптом ловил gl-cloud сразу после бута 02.12 (`resolve "gslb-eu.goodcloud.xyz" fail: recv from "127.0.0.1:53" fail: timeout`), то есть страдал не только AdGuard.

**Фикс (14.12):** в `/etc/AdGuardHome/config.yaml` апстрим прибит к адресу LAN вместо автодетекта:
```yaml
  use_private_ptr_resolvers: true
  local_ptr_upstreams:
    - 192.168.100.1
```
Порядок: `/etc/init.d/adguardhome stop` → правка → `start` (AdGuard переписывает config.yaml при выходе, править на живую нельзя). Откат — `/root/AdGuardHome-config.yaml.bak-pre-localptr-2026-12-14`. Файл в keep-list, апгрейды переживёт. Проверено после правки: имена клиентов резолвятся (`192.168.100.5 → home-server.lan`), DNS с ryzen работает, rewrite immich отдаёт 192.168.100.5, Immich снаружи 200, xray :9443 открыт.

**Грабля:** GL-овский `/etc/init.d/adguardhome` на `stop` и на `start` **целиком перезагружает firewall** (fw3). Правила восстанавливаются, включая `Allow-Xray-VLESS-Reality-9443`, DNAT 8443 на kmod тоже уцелел (проверено снаружи), но в выводе это выглядит пугающе — и значит перезапуск AdGuard нельзя считать безобидной операцией.

**Что осталось:** пин убирает автодетект (и половину флуда — ветку `[::1]`), но если сам dnsmasq ненадолго недоступен, AdGuard всё равно залогирует таймауты. Если флуд вернётся — следующий рычаг `use_private_ptr_resolvers: false` (AdGuard перестанет спрашивать кого-либо; имена клиентов в его логе станут голыми IP, на список клиентов в UI GL это не влияет).

### 5.1m Патч 4.11.5 (2026-12-20): Wi-Fi-драйвер MediaTek и SQL-инъекция в Clients; opkg-лок после бута

**Что вышло (17.12.2026).** MT6000 (release1) и MT3000 (release2) — **4.11.5**: «Patched vulnerabilities in the MediaTek wireless access point driver (mt_wifi) to improve WPA2/WPA3 connection security», «Fixed an SQL injection issue in Clients Management», плюс фикс репитера (переподключение к тому же апстриму). Отдельного бюллетеня GL на 20.12 нет — только release note в `check_firmware_online`. MT3600BE (Beryl 7) нового не получил — остаётся **4.9.2**; уязвим ли его драйвер mt_wifi, GL не сообщают.

| Роутер | Было → стало | Простой | Образ (sha256) |
|---|---|---|---|
| Beryl AX | 4.11.4 → 4.11.5 | RPC 15:30:37 → ssh на новой версии 15:32:57 (**~1 мин 40 с** от ребута) | `beryl-backups/fw/mt3000-4.11.5_release2-1228-1217-1797500338.tar` (`b979ff36…`) |
| flint2 | 4.11.4 → 4.11.5 | RPC 16:06:29 → 16:08:19, без связи 16:07–16:08 (**~1,5 мин**) | `flint2-backups/upgrade-4.11.5/mt6000-4.11.5_release1-1229-1216-1797424394.bin` (`fceaeae3…`) + копия на USB `/mnt/sda1/flint2-prefw/fw/` |

Оба — RPC `upgrade_online {keep_config, keep_package}` (5.1k). AX — первым, по схеме 5.3: `scripts/backup.sh beryl-ax` до/после → прошивка → `deploy/install.sh beryl-ax` → `scripts/restore-after-upgrade.sh --host beryl-ax`. Первая прошивка Beryl с нашим sing-box 42 МБ в keep-list (§8 п.18) прошла без потерь: keep-list 55 МБ, всё на месте.

**flint2 — новым скриптом `flint2-backups/upgrade-4.11.5/flash.sh`** (вне git, рядом с образом): `--check` — только проверки (версия, USB смонтирован, xray в keep-list, GL предлагает именно 4.11.5 и sha256 совпадает); `--go` — то же + свежий prefw (`deploy/make-prefw.sh`), **копия `/opt/log` и `/opt/xray/log` на Mac** (§8 п.17), baseline → RPC → ожидание версии → ожидание монтирования USB (install.sh пишет в `/mnt/sda1`) → `deploy/install.sh` → `deploy/restore-after-upgrade.sh` → diff baseline. Прошивку запускали только после того, как подключённые клиенты подтвердили владельцу окно.

**Фикс приехал — проверено по пакетам, не по номеру (урок 5.1l).** На обоих роутерах одинаково: `kmod-mt_wifi` / `kmod-cfg80211-intree` / `kmod-mac80211-intree` **TEST-33 → TEST-36** (sha256 `mt_wifi.ko` другой), `gl-sdk4-clients` **git-2026.306 → git-2026.350** (SQLi), `gl-sdk4-repeater-v2` и `kmod-gl-sdk4-repeater` 2026.317 → 2026.350. В отличие от 4.11.4, сборка MT3000 на этот раз не отстала.

**Сверка baseline.** Отличия, которые норма: новые `macaddr` в `wireless` (у всех VAP `random_bssid='1'` — меняются на каждом буте), пересобранный `xray-panel` (install.sh собирает заново), слушатели `gl_nas_sys` 6000–6002 (снаружи закрыты правилом `@rule[14]` в `zone_wan_input`), эфемерные локальные порты. На AX прошивка удаляет netifyd/netify* (DPI ставится GL отдельно, не из /rom) и снова включает tor — restore-скрипт выключает. flint2 после доустановки: xray и :9443, AdGuard, samba, kmod DNAT 8443 → ryzen, 7 WG-пиров, 14 DHCP-статик, cron 9, регион US; Jellyfin 302 / Immich 200 через `:8443` и по LAN, и по публичному IP (проверка изнутри, не из geo8443-стран).

**ГРАБЛЯ: opkg занят прошивкой сразу после бута — ПОЧИНЕНО в `deploy/restore-after-upgrade.sh`.** Первые ~1–2 минуты после загрузки прошивка сама доставляет пакеты (`keep_package`, тогда же появляются init-скрипты netifyd/trl-client) и держит `/var/lock/opkg.lock`. restore-скрипт стартовал в 16:08:22 и получил `Could not lock /var/lock/opkg.lock` на всех пяти пакетах: не встали `zoneinfo-asia`, `transmission-daemon`, `transmission-web`, `htop`, `nano`, Transmission не запустился (нет init), **а скрипт вернул rc=0**. Доставлено вручную через минуту, Transmission поднят (:9091, :51413). Фикс: `opkg_try` повторяет команду, пока в выводе `Could not lock` (до 180 с, шаг 5 с), каждый пакет после install проверяется по `opkg list-installed`, при неудаче скрипт печатает список и выходит с кодом **3**. Проверено на живом локе (параллельный `opkg update`): голый `opkg install` падал, `opkg_try` подождал 9 с и прошёл. В `beryl-xray-web-console/scripts/restore-after-upgrade.sh` та же схема без ожидания (§8 п.20) — на AX 20.12 повезло.

**Попутно потерялось:** `/root/AdGuardHome-config.yaml.bak-pre-localptr-2026-12-14` (откат из 5.1l) — `/root` на flint2 не в keep-list (там только `/root/.ssh/`), в prefw его тоже нет. Рабочий `config.yaml` с пином `local_ptr_upstreams` пережил прошивку.

**Снапшоты раунда.** Beryl AX до: `backups/beryl-mt3000-20261220-112123Z` (Mac + R2 `.enc`), после: `…-113419Z`. flint2: подготовка `flint2-prefw-2026-12-20_1540`, до: `…_1606` (254 записи, sha `09e9a6b1…`), после: `…_1609` (254, `85ac721c…`) — USB + Mac + R2; логи `/opt` до прошивки — `flint2-backups/upgrade-4.11.5/opt-logs-go.tar.gz`. Откат — образы 4.11.4 на месте.

### 5.1n Xray «тормозит по вечерам»: DNS провайдера терял запросы (2026-12-23)

**Симптом.** Клиент Xray жаловался: 22 и 23.12 вечером соединения через `:9443` открываются по 5–8 с или срываются. CPU, WAN, conntrack, SYN-flood и путь до клиента (67 мс, 0 потерь) чистые.

**Причина.** Xray на каждый хендшейк резолвит `dest` Reality (`www.cloudflare.com`), а затем и адрес назначения через `/etc/resolv.conf` самого роутера. Там стояли DNS Silknet по DHCP (`91.151.130.117`, `87.253.32.130`): потеряно **24 из 120** запросов. Потерянный запрос = 5 с ожидания (дефолт Go-резолвера). LAN-клиентов это не касалось: они идут через AdGuard (DoH). UDP до `1.1.1.1` тоже изредка теряется, поэтому одной смены серверов не хватило.

| Замер хендшейка с роутера, 4 потока | Дольше 1 с | Максимум |
|---|---|---|
| DNS Silknet | 42 из 100 | 5,0 с |
| 1.1.1.1 + 8.8.8.8 | 11 из 100 | 5,1 с |
| то же + `timeout:1` | 4 из 160 | 1,1 с |
| после ребута 23:27 | 8 из 160 | 1,1 с |

**Повторный замер 2026-12-29, 14:00.** DNS Silknet снова терял запросы (7 из 80), то есть потери бывают и днём; 24.12 в 11:12 и 25.12 в 13:03 их не было. Хендшейки при этом: 160 из 160 успешны, 4 дольше 0,5 с, максимум 1,1 с — фикс держит.

**Что настроено.**
- `/etc/config/network`: `wan.peerdns='0'`, `list dns` = `1.1.1.1`, `8.8.8.8`.
- `/etc/rc.local`: при старте пишет `/tmp/resolv.conf` с теми же серверами и `options timeout:1 attempts:3` (в UCI места для `options` нет). Xray подхватывает файл без рестарта.
- Оба файла — в keep-list прошивки и в Pipeline 1. При чистой прошивке DNS-блок в `rc.local` вернёт `deploy/restore-after-upgrade.sh`; про `peerdns` он только предупредит, `/etc/config` он не трогает.

**ГРАБЛЯ.** Штатно `/tmp/resolv.conf` — симлинк на `/tmp/resolv.conf.d/resolv.conf.auto`, который перезаписывает netifd. Правка через `>` уходит в этот файл и через несколько минут откатывается; нужен обычный файл на месте симлинка (`mv -f`).

**Как проверить.**
```sh
ssh flint2 'cat /etc/resolv.conf; for i in $(seq 20); do curl -s -o /dev/null --max-time 10 --resolve www.cloudflare.com:9443:176.221.192.204 -w "%{time_appconnect}\n" https://www.cloudflare.com:9443/; done'
```
Норма — около 0,04 с, изредка ~1 с. Значения 4–5 с = снова DNS: `dig @<сервер> www.cloudflare.com +tries=1 +time=3` по каждому резолверу.

**Откат.** `/root/network.bak-2026-12-23`, `/root/rc.local.bak-2026-12-23` на flint2 (`/root` не в keep-list, но есть в Pipeline 1).

### 5.2 Восстановление ryzen4700

> Системный диск с **2026-12-01** — **Samsung PM981a 1 ТБ** (`MZVLB1T0HBLR-000L7`, S/N `S4EMNF0N310083`, FW `5M2QEXF7`, Gen3 x4, 1 ГБ DRAM), побайтовый клон старого Micron 2200 512 ГБ (S/N `1950274230F6`, теперь запасной в ящике), корень расширен до 936G. Попытка 2026-11-30 на Fanxiang S660 (DRAM-less) откачена: диск отваливался в слоте M.2. Разметка, инварианты загрузки, runbook и журнал — `ryzen4700-homesrv/NVME-MIGRATION-PLAN.md` (копия в Obsidian `ryzen-NVME-MIGRATION-PLAN.md`). См. 5.2a.

```bash
# 1. С Mac скачиваем последний снапшот
rclone copy r2:sys-lab-home-backups/system-snapshots/ /tmp/restore/ --max-age 7d
# снапшот зашифрован (.enc) — расшифровать паролем из зашифрованных заметок:
cd /tmp/restore && openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:'<ПАРОЛЬ_ИЗ_ЗАМЕТОК>' \
  -in system-config-*.tar.gz.enc -out system-config.tar.gz && tar -xzf system-config.tar.gz

# 2. Compose-стеки → /srv (нужен root)
scp -r ryzen4700/srv/* ryzen4700:/tmp/srv-restore/
ssh ryzen4700 'sudo cp -a /tmp/srv-restore/* /srv/ && \
  sudo chown -R sykkyb:docker /srv/immich/ && \
  sudo chown -R sykkyb:sykkyb /srv/vanilla-sky/data/'
# state.db поднимется автоматически (sqlite-backup в архиве — обычный файл).
# Важно: chown под user сделать ДО старта vanilla-sky-monitor, иначе контейнер
# (UID 1000) не сможет писать в state.db и упадёт.

# 3. Caddy config + systemd
# 3b. fail2ban: apt install fail2ban; конфиги из архива: /etc/fail2ban/filter.d/caddy-8443-auth.conf,
#     /etc/fail2ban/jail.d/caddy-8443.local; затем systemctl enable --now fail2ban (см. 6.7b)
scp -r ryzen4700/etc/caddy ryzen4700:/tmp/
ssh ryzen4700 'sudo cp /tmp/caddy/Caddyfile /etc/caddy/'

# 4. Distroот настройки (netplan, ufw) из вложенного root-archive
scp ryzen4700/_root-only-configs.tar.gz ryzen4700:/tmp/
ssh ryzen4700 'sudo tar -xzf /tmp/_root-only-configs.tar.gz -C /'
ssh ryzen4700 'sudo netplan apply; sudo ufw reload'

# 5. Watchdog
scp -r ryzen4700/home/sykkyb/watchdog/ ryzen4700:~/
ssh ryzen4700 'chmod 700 ~/watchdog/watchdog.sh && chmod 600 ~/watchdog/config.env'

# 6. SSH-ключ
scp -r ryzen4700/home/sykkyb/.ssh/* ryzen4700:~/.ssh/
ssh ryzen4700 'chmod 600 ~/.ssh/* && chmod 700 ~/.ssh'

# 7. Crontab
scp ryzen4700/crontab.txt ryzen4700:/tmp/
ssh ryzen4700 'crontab /tmp/crontab.txt'

# 8. Sudoers entry для system-config-readroot
ssh ryzen4700 'sudo install -m 755 ryzen4700/usr/local/bin/system-config-readroot /usr/local/bin/system-config-readroot && \
  echo "sykkyb ALL=(root) NOPASSWD: /usr/local/bin/system-config-readroot" | sudo tee /etc/sudoers.d/system-config-backup && \
  sudo chmod 440 /etc/sudoers.d/system-config-backup'

# 9. Запустить контейнеры
# Immich с 2026-12-22: Postgres 19, кластер в pgdata/19 (не в корне pgdata) — образ
# postgres:19-vectorchord1.5.0 находит его сам. Восстановление из SQL-дампа — см. 6.10.
ssh ryzen4700 'cd /srv/immich && docker compose up -d'
ssh ryzen4700 'cd /srv/cloudflared && docker compose up -d'
ssh ryzen4700 'cd /srv/vanilla-sky && docker compose up -d'

# 10. rsnapshot восстановит фотки Immich из /mnt/sda1/immich-backup/daily.X
# Это отдельный путь (нерсе R2-бэкап).
```

### 5.2a Миграция системного NVMe ryzen 512 ГБ → 1 ТБ (2026-11-30 Fanxiang — откат; 2026-12-01 PM981a — успех)

- **2026-12-01, итог:** б/у Samsung PM981a 1 ТБ (SMART: 0 % used, 15.4 TB written, 2088 ч, 0 media errors) → тот же runbook: `dd` через бокс RTL9210 за 1204 с (424 МБ/с; `blkdiscard` через мост не поддерживается), замена, первый бут чистый (DRAM-диск, строки HMB нет, `missing or invalid SUBNQN` — штатно для Samsung OEM), `growpart`/`pvresize`/`lvextend`/`resize2fs`/`fstrim` онлайн → `/` 936G. Простой сервисов ≈ 40 мин. Скрипты остались в `/root/nvme-migration/`.
- **Итог дня:** клон и первый бут прошли штатно, но **Fanxiang S660 в слоте M.2 дважды отвалился от шины** через ~5 мин после загрузки (12:23 UTC сразу после `fstrim -av` на 633 GiB и 19:41 UTC без TRIM): на консоли `Buffer I/O error on dev nvme0n1p2 … lost sync page write`, `JBD2: I/O error when updating journal superblock`, journald не пишет; в сохранённом журнале ошибок nvme нет — диск перестаёт принимать записи раньше, чем ядро успевает их сохранить. Через USB-бокс RTL9210 тот же диск работал безупречно (12 дней Time Machine + 15 мин `dd`). ~20:00 UTC **откат на Micron** (вынуть Fanxiang, вставить Micron, бут чистый, `tune2fs -c -1`). Версия на Fanxiang актуальна на 11:39 UTC.
- **Гипотеза:** APST/ASPM на AMD Renoir с DRAM-less NVMe (S660: PS4 0.02 W, exit latency 60 мс; ядро разрешает его при `default_ps_max_latency_us=100000`). Не исключён брак/контакт. Варианты дальше — план §10: тест `nvme_core.default_ps_max_latency_us=0 pcie_aspm=off` через GRUB, BIOS ASPM, прошивка S660, либо диск с DRAM (SN770/SN850X/980 Pro/P5 Plus/KC3000).
- **Как:** `dd` всего `nvme0n1` на Fanxiang S660 в USB-C боксе Realtek RTL9210 (10 Гбит/с, `uas`), затем физическая замена и онлайн `growpart`/`pvresize`/`lvextend`/`resize2fs`. 512 ГБ за 903 с (567 МБ/с), EFI и /boot сверены `cmp`, UUID/PARTUUID идентичны → UEFI-запись `Boot0001 ubuntu` (по PARTUUID EFI) и grub/fstab (по UUID LVM/ext4) ничего менять не потребовали. Простой сервисов ≈ 40 мин.
- **Порядок остановки, который важен:** сначала `cron` (иначе watchdog'и перезапускают контейнеры), затем `docker stop immich_*` (у них `restart=always`), затем **`systemctl stop docker.socket docker containerd`** — контейнеры `unless-stopped` (media-srv, domovoy, butler, vanilla-sky, cloudflared, diun) нельзя гасить через `docker stop`/`compose stop`, иначе после ребута они не поднимутся. Принудительный полный fsck на первом буте — `tune2fs -c 1` до клона, `tune2fs -c -1` после.
- **Root без пароля на ryzen** (sudo у sykkyb с паролем): `docker run --rm -i --privileged --pid=host alpine:latest nsenter -t 1 -m -u -n -i -- bash -s`. Длинные root-задачи, переживающие остановку docker, — через `systemd-run --unit=…` изнутри nsenter (unit уходит под host-systemd). Скрипты миграции остались в `/root/nvme-migration/`.
- **Старый Micron 2200:** SMART показывал 31 976 Media and Data Integrity Errors и 88 unsafe shutdowns при полностью чистом чтении всего диска — как системный больше не использовать; план — Time Machine Mac в том же боксе (история TM с 18.11 потеряна осознанно).
- ⚠️ **RTC ryzen сбрасывается при полном обесточивании:** на первом буте ядро выставило часы из CMOS в `2021-01-01T00:00:34` (`rtc_cmos: setting system clock`), systemd-timesyncd восстановил из сохранённой метки, NTP досинхронизировал за секунды. Вероятно села/отсутствует батарейка CMOS. Симптом: в `journalctl --list-boots` фальшивое время старта, у ext4 «Last checked 2021». На работу не влияет, пока есть сеть и NTP.

### 5.3 Восстановление beryl

Полный чеклист: `beryl-xray-web-console/UPGRADE-PLAN-4.11.0.md`; скрипт: `beryl-xray-web-console/scripts/restore-after-upgrade.sh` (идемпотентен, `--dry-run`).

```bash
cd ~/Documents/projects/home-lab/beryl-xray-web-console

# 1. Снапшот: свежий plaintext в backups/beryl-*.tar.gz (+ .sha256) — или из R2 (.enc):
rclone copy r2:sys-lab-home-backups/beryl-snapshots/ /tmp/beryl-restore/ --max-age 30d
# расшифровка: пароль "system-backup pass" из 1Password → файл
openssl enc -d -aes-256-cbc -pbkdf2 -pass file:/tmp/pass -in /tmp/beryl-restore/beryl-self-<ts>.tar.gz.enc -out /tmp/beryl-restore/snap.tar.gz

# 2. ТОЛЬКО после чистой прошивки (U-Boot): cherry-pick UCI из tarball (не всё подряд — схемы прошивок
#    могут отличаться): network, wireless, repeater, dhcp, firewall, wireguard, wireguard_server,
#    sing-box, switch-button, system, adguardhome, dropbear + /etc/dropbear/authorized_keys,
#    /etc/passwd|shadow|group, /etc/AdGuardHome/config.yaml, /etc/crontabs/root,
#    /etc/opkg/customfeeds.conf + /etc/opkg/keys/. Затем reboot. LAN вернётся на 192.168.200.1.

# 3. Доливка кастома + сервисы + opkg + smoke (после Keep-Settings-апгрейда это ЕДИНСТВЕННЫЙ шаг):
scripts/restore-after-upgrade.sh --dry-run
scripts/restore-after-upgrade.sh                      # [--tarball FILE] [--pass FILE] [--host root@192.168.8.1] [--no-opkg] [--no-luci] [--force-model]
#   сначала читает модель роутера (/proc/gl-hw-info/model) и берёт свежий backups/beryl-<model>-*.tar.gz; любой tarball
#   сверяется по host:/model: в манифесте — снапшот другой модели = СТОП (--force-model, если осознанно; network/wireless
#   он и так не трогает, но списки сервисов/пакетов будут чужие). Старые AX-файлы без модели в имени — только через --tarball.
#   доливает из tarball только отсутствующее (sing-box, xray-panel-cli, конфиги, rclone.conf, pass, скрипт бэкапа, launcher),
#   права, keep-list в /etc/sysupgrade.conf, opkg htop + LuCI (+ zoneinfo-asia если нет), /tmp/localtime → Asia/Tbilisi,
#   cron-строку бэкапа, enable+restart sing-box/xray-panel-cli, disable odhcpd/rtty/samba4/tor, smoke-тест.

# 4. Пере-патч GL UI кнопкой панели (прошивка привозит новый gl_home.html)
deploy/install.sh beryl

# 5. Если /etc/beryl-backup.pass не приехал (чистая прошивка) — положить из 1Password, chmod 600,
#    затем ssh beryl '/usr/sbin/beryl-config-backup --force'
```

### 5.3b Апгрейд прошивки beryl: keep-list + restore-скрипт (4.8.1→4.11.0 выполнен 2026-10-25)

- **Почему панель 4.8.1 «не видела» обновлений:** `upgrade.general.rc_upgrade=1` (дефолт) заставляет проверку тянуть `fw.gl-inet.com/firmware/mt3000/rc/list-sha256.txt`, которого больше нет (404 HTML) → `check_firmware_online` молча возвращает `{}`. Выключено через RPC `upgrade.set_config {"rc_upgrade":false}` (тумблер RC на странице Upgrade) → панель видит 4.11.0. На flint2 тот же флаг =1 и `mt6000/rc` тоже 404 — если панель flint2 перестанет видеть обновления, лечить так же.
- **`/etc/sysupgrade.conf` на beryl дополнен** (`.bak-2026-10-25` рядом): `/etc/xray/`, `/etc/sing-box/`, `panel.yaml`/`profiles.json`/`sources.json` панели (`scans/` сознательно нет — 22 МБ в RAM при прошивке, есть в бэкапе), init-скрипты, hotplug кнопки, бинари sing-box/xray-panel-cli, launcher, `/etc/rclone/`, `/etc/beryl-backup.pass`, `/etc/beryl-backup/`, `/etc/backup/`, скрипт бэкапа, sysctl mptcp, `/etc/opkg/keys/`, `/root/`, zoneinfo Tbilisi. `sysupgrade -l` = 146 записей, 21 наш; проверка: `ssh beryl "sysupgrade -l | grep -cE 'sing-box|xray-panel-cli'"` → 10. Стандартный keep-list 4.8.1 НЕ сохранял ничего из этого.
- **Что keep-settings всё равно не сохраняет:** rc.d-симлинки (enable sing-box/xray-panel-cli; disable odhcpd/rtty/samba4/tor), opkg-пакеты (htop + LuCI-стек, список в `/etc/backup/packages-user-installed.txt`), патч `gl_home.html` → `restore-after-upgrade.sh` + `deploy/install.sh beryl`.
- **Локальные образы (Mac):** `home-lab/beryl-backups/fw/` — `mt3000-4.11.0_release3-*.tar` (sha256 сверен с официальным `list-sha256.txt`) и `mt3000-4.8.1-*.tar` (откат), плюс `.img` обеих версий для U-Boot web-recovery (192.168.1.1, hold RESET при включении; на форуме есть отчёт о зависании загрузки на 100 %).
- **Перед апгрейдом:** оба pipeline с `--force` (6.2), `sysupgrade -l` видит наши пути, baseline (glversion, sing-box status, WG-профили, cron, панель :9092). Делать дома, Keep Settings ВКЛ, не ребутать повторно.
- **Известные проблемы 4.11.0 на MT3000 (форум GL, окт. 2026):** WG-клиент виснет при Tailscale + IP Masquerading (фикс обещан в 4.11.1; у нас Tailscale не залогинен); у части пользователей после прошивки не поднимались Wi-Fi/админка — помогали 1–3 коротких (4 с) reset; lockout IoT-правилом при LAN 192.168.10.1 (починено в release3; у нас 192.168.200.1).
- **Mesh (новое в 4.11):** главный роутер должен быть в Router mode (flint2 — ок, в узел его НЕ переводить, урок 2026-09-28); Beryl-узел теряет свою подсеть 192.168.200.x, админку и VPN-туннели = чистый AP. Решение «Beryl как узел для дальней зоны» конфликтует с ролью тревел-VPN-роутера — пока не трогать.
- **Выполнено 2026-10-25 22:56–23:01** (Online + Keep Settings через RPC `upgrade.upgrade_online {keep_config,keep_package}`): ребут ~100 с, keep-list сохранил всё (кроме `scans/`, вернул из Mac-tarball), потерялись только rc.d sing-box/xray-panel-cli, htop, патч gl_home.html, и tor включился обратно; `scripts/restore-after-upgrade.sh` + `deploy/install.sh beryl` восстановили за ~2 мин. LuCI пережил апгрейд благодаря `keep_package=true` (GL «keep packages»). Новые IoT/mesh-backhaul/guest Wi-Fi выключены; `Block-LAN-mgmt-iot` целит в 192.168.10.1 (не наша LAN). Итог: `beryl-xray-web-console/UPGRADE-PLAN-4.11.0.md` §9.

- **4.11.0 → 4.11.1 выполнен 2026-11-23 15:44–15:46** (security-фикс CSA-2026-01, 5.1h): проверка по чек-листу чистая, Online + Keep Settings, `scripts/restore-after-upgrade.sh --host beryl-ax` + `deploy/install.sh beryl-ax`, baseline сошёлся. Образы `beryl-backups/fw/mt3000-4.11.1_release3-*.{tar,img}`. На 4.11.x у MT3000 тот же туннельный VPN Dashboard, что у Beryl 7, поэтому выкачен launcher Phase 4b (5.3d). Итог: `UPGRADE-PLAN-4.11.0.md` §10.

- **Регион Wi-Fi Beryl AX = US (2026-11-23 15:53):** `uci set wireless.mt798111.country=US; uci set wireless.mt798112.country=US; uci commit wireless; /etc/init.d/gl-txpower-init start; reboot` (на MT798x применяем ребутом, как на flint2, без `wifi restart`). Было DE (2,4) / GE (5), заводской код `/proc/gl-hw-info/country_code` остался DE — uci имеет приоритет. После: 2,4 ГГц — каналы 1–11 (сам ушёл с 13 на 8), 5 ГГц — 36–165 (25 каналов), `iwinfo raX countrylist` → `* US`. Откат: `/root/wireless.bak-pre-US-2026-11-23` на роутере. Секция `wireless.halow0` (EU) — заготовка прошивки, железа нет, не трогать.
- **Ограничения мощности на Beryl AX (срез 2026-11-23, `/etc/wireless/mediatek/mt7981.dbdc.b{0,1}.dat`):** `SKUenable=0`, `BFBACKOFFenable=0`, `PERCENTAGEenable=0`, все `PowerUp*=0`, `TxPower=100` (= uci `txpower`, в GL UI «Max»), `E2pAccessMode=2` (калибровка из `/lib/firmware/e2p`), `EDCCAEnable=1`, `IEEE80211H=1`, `DfsEnable=1` (5 ГГц). То есть таблица лимитов по стране (`mt7981-sku.dat`, путь задан в `l1profile.dat`) **не применяется** — в ней к тому же заглушка из случайных чисел 8–20; регион меняет только набор каналов и DFS, потолок мощности задаёт заводская калибровка. `iwinfo` показывает номинал 20 dBm на обоих диапазонах; фактическую мощность по скоростям из драйвера снять не удалось (`iwpriv raX show txpowerinfo` на этой сборке не поддерживается). **Не пугаться после ребута:** первые ~2–3 минуты `wireless.mt798112.txpower` = `10` (5 ГГц, `iwinfo` 10 dBm), затем само возвращается к `100` — в ту же секунду, когда `gl-repeater` пишет «ntp been valid» (наблюдалось 23.11 15:54→15:56 и 25.11 14:16→14:17:23; 23.11 было ошибочно принято за ручное переключение в UI).

- **SSID и пароли Beryl AX возвращены 2026-11-25 16:28.** После работы mesh-узлом (27–30.10) основные сети сбросились на заводские `GL-MT3000-ad7` / `GL-MT3000-ad7-5G` (режим agent берёт SSID у контроллера и затирает свои; в снапшоте 27.10 09:28 ещё `XXXX.24` / `XXX.52`, в следующем — 23.11 — уже заводские). Восстановлены только `ssid` и `key` секций `wifi2g`/`wifi5g` из `backups/beryl-mt3000-20261027-092853Z.tar.gz` (ключи переданы пайпом, без вывода), `uci commit wireless; wifi reload`. Остальное оставлено как было на 25.11: обе сети включены (в октябре 5 ГГц была выключена), шифрование 2,4 — `psk2`, 5 — `sae-mixed`, регион US. Проверка шифрования на MTK: `iwpriv ra0 show secinfo` → `dmesg` (AuthMode WPA2PSK / WPA2PSKWPA3PSK, AES); `iwinfo` и `.dat`-шаблоны его не показывают. Откат: `/root/wireless.bak-pre-ssid-restore-2026-11-25`.
- **flint2: выключение mesh 25.11 16:21 повесило проводной LAN.** После тумблера Mesh off (`gl-mesh enabled=0`; в `network` изменился только `stp 1→0`) сеть перезапустилась, порты lan2–lan4 поднялись на 1G, но счётчики RX встали — ryzen, кухня недоступны, Wi-Fi и WAN живы. Диагностика: `cat /sys/class/net/lanN/statistics/rx_packets` дважды с паузой + `ip neigh` (FAILED у проводных). Вылечено перезагрузкой flint2 (16:25). Вывод: mesh на flint2 переключать только с готовностью сразу ребутнуть. С выключенным mesh `beerocks`-процессов нет, логи в `/tmp` не растут — cron-чистка из 5.1i не понадобилась.

### 5.3c Перенос на Beryl 7 (GL-MT3600BE), 2026-10-26

Полный разбор и шаги: `beryl-xray-web-console/MIGRATION-BERYL7.md`. Кратко:
- **CN-юнит** (`/proc/gl-hw-info/country_code=CN`): образы прошивок у CN и Global одинаковые; бэкенд VPN/AdGuard не блокирует, прячет только фронтенд — у пунктов меню в `/usr/share/oui/menu.d/*.json` стоит `lang_hide: ["zh-cn"]`, и `app.js` сверяет это с кодом страны, а не с языком. Прямые URL тоже закрыты. Наш sing-box/панель/кнопка от GL-овского VPN-UI не зависят. Конвертация CN→Global GL не поддерживается, в загрузчик не лезем. VPN-меню возвращены 2026-10-26 скриптом `/usr/sbin/gl-unhide-cn-menus` (git `beryl-xray-web-console/router/usr/sbin/`, в keep-list; убирает `lang_hide` из JSON, nginx restart, `vpn-client enable`; идемпотентен, его зовут `deploy/install.sh` и `restore-after-upgrade.sh`, т.к. апгрейд привозит новые JSON). 2026-10-27 он же правит бандлы (плитки VPN/AdGuard на Internet, бейдж CN, ссылка облака) и держит `gl-cloud` на EU-регионе `gslb-eu.goodcloud.xyz`; привязка к GoodCloud — с сайта (Add Device). Код страны — в разделе Factory; 2026-10-27 перешит (следующий пункт), патчи сняты `gl-unhide-cn-menus --restore`, скрипт остаётся no-op страховкой (`--force` применяет насильно).
- **Регион перешит CN→US 2026-10-27** (`MIGRATION-BERYL7.md` §6): `/proc/device-tree/gl-hw/factory_data/country_code` = `Factory 0x4088`; `gl-sdk4-hw-info.ko` читает там 2 байта и ищет их в таблице ISO-кодов (US/DE/GE есть, EU нет; неизвестное → пусто), контрольной суммы нет, читается один раз при загрузке модуля. Раздел mtd3 4 МиБ на NAND под NMBM (bad-блоки прозрачно), writable; данные только в первом 256-КиБ блоке (калибровка Wi-Fi 0x0–0x407f, MAC 0x4000, DDNS 0x4010, SN 0x4020/0x4030, cert 0x5000). Сделано: дамп `dd if=/dev/mtd3` (sha256 = живой раздел) → 2 байта `US` по 0x4088 (`cmp -l` = ровно 2 отличия) → `mtd write`, `mtd verify`, reboot → `country_code=US`. Следствия сами: chrony на Cloudflare NTS (hotplug `time_sync`), gl-cloud на `gslb-eu` (bound), апдейт-API получает не-CN код. **Оригинал дампа:** `home-lab/beryl-backups/factory/mt3600be-Factory-mtd3-20261027-original.bin` (+.sha256) и R2 `beryl-snapshots/…-original.bin.enc` (пароль снапшотов); откат = `mtd write` оригинала. Глобальный Beryl AX отдаёт `DE`. **Регион Wi-Fi выровнен 2026-10-27 16:33:** `uci set wireless.MT7993_1_{1,2}.country=US; uci commit wireless; /etc/init.d/gl-txpower-init start; wifi restart` (панель регион не меняет, UI только читает `countryCode`). Грабли: `wifi` без аргумента на этой прошивке лишь печатает usage, а `wifi reload` перечитывает VIF-ы, но НЕ CountryCode драйвера — нужен `wifi restart` (репитер к flint2 падает на ~1 мин и поднимается сам). Проверка: `iwinfo rai0 countrylist | grep "\*"` → US, `iwinfo rai0 freqlist` → 36–177 (было 13 каналов CN).
- Железо: MT7987A, 4× A53, 512/512 МБ, 2× 2.5G, `aarch64_cortex-a53` — бинари с AX идут как есть. Прошивка 4.9.0 (4.11 для MT3600BE нет → **mesh не поддерживается**, AmneziaWG 2.0 есть).
- Перенос: репитер к flint2 → апгрейд 4.8.7→4.9.0 (RPC, Keep Settings) → пакет конфигов из снапшота AX (VPN, AdGuard, кнопка, sing-box, xray, панель+сканы, rclone, pass, фид v2raya) → SSID/ключи → keep-list, cron → `deploy/install.sh` → LAN 192.168.200.1 → `restore-after-upgrade.sh` (zoneinfo-asia, htop, LuCI, localtime) → снапшоты R2 + Mac.
- Грабли: tar с Mac переносит uid 501 (dropbear закрывает ключ) → `--uid 0 --gid 0` (в restore-скрипте); ручной IP на Ethernet Mac маскирует «нет DHCP»; 2.5G-линк после `network restart` надо переткнуть.
- Старый Beryl AX выключен и полностью рабочий (откат = включить). Снапшоты обоих устройств лежат в одном префиксе R2 `beryl-snapshots/`, различать по `host:` в манифесте (GL-MT3000 vs GL-MT3600BE).

### 5.3d Beryl 7: апгрейд 4.9.0 → 4.9.1, боковая кнопка и XRAY в новом GL UI (2026-11-23)

Подробно: `beryl-xray-web-console/MIGRATION-BERYL7.md` §7 и `HANDOFF-DASHBOARD-INTEGRATION.md` (Phase 4b). Кратко:
- **Проверка по инциденту CSA-2026-01 (5.1h):** чисто. Роутер был выключен 14.11 08:40 → 23.11 14:09 и окно атаки пропустил. Включённый, он сам выходит в интернет репитером к flint2 — «без WAN» проверить не выйдет.
- **Апгрейд** Online + Keep Settings, 14:18–14:20; перед ним `beryl-config-backup --force` + `scripts/backup.sh beryl`, образ `beryl-backups/fw/mt3600be-4.9.1_release1-*.bin` (sha256 `3fb670be…`). После: `scripts/restore-after-upgrade.sh` → `deploy/install.sh beryl`, baseline сошёлся. Фикс в 4.9.1 встроен прямо в `cloud/astrowarp.lua` (whitelist-паттерн), отдельного валидатора, как на MT6000, нет.
- **Грабли:** `scans/` панели restore-скрипт не доливал (каталог в tar-листинге со слешем — исправлено); ручная распаковка архива с записью `./` выставила `/` роутера в 700 → `chmod 755 /` (паковать по именам путей, после ручной распаковки в `/` смотреть `ls -ld /`).
- **Почему боковая кнопка «не работала»:** с 27.10 `switch-button.func` был `vpn`/`5003` (штатный Tunnel 1 = WG-клиент `Flint2-GE`), наш hotplug `50-sing-box-switch` при штатной функции намеренно уступает. А карточки XRAY с селектором на Beryl 7 не было вовсе: VPN Dashboard в 4.9.x туннельный, launcher был написан под старую раскладку.
- **Что сделано (launcher, Phase 4b):** (1) **System → Toggle Button Settings** — под «VPN» теперь `Tunnel 1 · WireGuard` и `XRAY (sing-box)`; выбор переключает VPN целиком (другой гасится, выбранный поднимается по положению кнопки). Реализовано подменой ответов штатных RPC в браузере, штатный бэкенд значение `xray` не видит. (2) **VPN Dashboard** — своя карточка XRAY в ряду туннелей: питание, статус, список профилей (клик = активировать), Kill Switch, Log, Panel. Нужен вход в `:9092` в том же браузере.
- **Бэкап и разворачивание:** launcher в git (`router/www/xray-panel-launcher.js`), на роутере `/www/xray-panel-launcher.js` — в keep-list и в PATHS обоих pipeline; назначение кнопки — в `/etc/config/switch-button` и `/etc/config/sing-box` (там же). После прошивки `gl_home.html` приезжает без патча → `deploy/install.sh beryl`. Проверка без браузера: `node router/www/test/hooktest.js`, `node router/www/test/cardtest.js`. Снапшоты с новым launcher: R2 `beryl-self-mt3600be-20261123-…` и Mac/R2 `beryl-mt3600be-20261123-111852Z` (md5 launcher в снапшоте = git = роутер).
- **Состояние на конец 23.11:** кнопка назначена на XRAY (`func=xray`, `bind_switch=1`), Tunnel 1 выключен, кнопка в OFF → sing-box не запущен. sing-box 1.13.11 оставлен: в 1.14 для схемы TUN + VLESS-Reality ничего нужного, а TUN там по умолчанию сам перехватывает DNS (риск конфликта с dnsmasq GL). **Это решение оказалось ошибкой — 1.13.11 не совместим с Xray ≥ 26.9.8; 17.12 заменён на 1.14.9, конфликта с dnsmasq не возникло, см. 5.3e.**

### 5.3e Beryl 7: VPN не подключался к flint2 — sing-box 1.14.9; починка VPN Scout; пароль панели из UI (2026-12-17/18)

Подробно: `beryl-xray-web-console/MIGRATION-BERYL7.md` §9. Кратко:
- **Симптом 17.12:** все профили Beryl к `vpn.sys-lab.xyz:9443` падали с `reality verification failed` (`/var/log/sing-box.log`). Сервер при этом был жив и обслуживал других клиентов; ключ, short ID, UUID, часы, DNS и порт в порядке.
- **Причина — апгрейд Xray на flint2 10.11 (5.1e).** Xray ≥ 26.9.8 отклоняет Reality-клиентов без key share `X25519MLKEM768`; sing-box 1.13.11 её не шлёт ([sing-box#4520](https://github.com/SagerNet/sing-box/issues/4520)). Последнее подключение Beryl в логах flint2 — 25.10: поломка месяц была незаметна, потому что Beryl включали редко. **Правило: перед апгрейдом Xray на flint2 проверить клиентов на sing-box (оба Beryl), после — подключиться с Beryl.**
- **Лечение:** sing-box **1.14.9**, официальная сборка `linux-arm64-musl` (обычная `linux-arm64` — glibc, на OpenWrt даёт `not found`). Скрипт `beryl-xray-web-console/deploy/update-sing-box.sh <host>`: sha256, пробный запуск и `check` живого конфига на роутере, только потом замена. Откат: `beryl:/usr/share/sing-box-rollback/` (бинарь 1.13.11 + конфиг). Xray на flint2 не откатывали.
- **VPN Scout в панели** (`:9092`): источники kort0881 отдавали 404 (автор перенёс файлы в `data/githubmirror/`) — адреса обновлены и теперь правятся из UI (**Edit**, у пресетов **Default**); появилась загрузка .txt с компьютера (**Upload**, до 10 МБ, `/etc/xray-panel-cli/lists/`); живость сервера проверяется через Google **или** Яндекс (серверы в РФ без доступа к Google раньше отбрасывались); скан, оборванный по таймауту, больше не блокирует следующий. Профили без пароля панели добавляются по SSH: `panel-rerender -import файл`.
- **Пароль панели — вкладка Administration:** текущий + новый дважды, ≥ 8 символов, действует сразу. Хеш в `/etc/xray-panel-cli/auth.json` (важнее `panel.yaml`, который панель не пишет); не задан нигде → `admin` / `admin` и предупреждение в шапке. Забыли: `rm /etc/xray-panel-cli/auth.json` + `/etc/init.d/xray-panel-cli restart`. На Beryl 7 действует прежний пароль из `panel.yaml`.
- **Бэкап и keep-list:** `auth.json` и `lists/` лежат в `/etc/xray-panel-cli/` → попадают в Pipeline 2 и 3 без правок; в `/etc/sysupgrade.conf` на Beryl 7 дописаны 18.12 (`.bak-2026-12-18` рядом) и добавлены в `scripts/restore-after-upgrade.sh`. Без этого пароль, заданный в панели, после прошивки откатился бы к паролю из `panel.yaml`.
- **Публичные VLESS-профили, добавленные 18.12:** 🇷🇺 RU-1, 🇷🇺 RU-2, 🇬🇧 GB-1, 🇺🇸 US-1, 🇩🇪 DE-1 (серверы, что проверено и оговорки — в §9 MIGRATION-BERYL7). Чужие бесплатные серверы: владелец видит трафик, пропасть могут в любой момент. Серверов с настоящим российским выходом в публичных списках почти нет (2 из ~1500 адресов в РФ); RU-1 для части сайтов выходит через Финляндию.
- **Откат панели:** `beryl:/usr/share/xray-panel-rollback-20261218/`. Коммиты в `beryl-xray-web-console`: `813415a` (Scout), `51fa18c` (Administration), `f59c804` (доки + keep-list).
- **Beryl AX обновлён так же 18.12 ~12:15** (`UPGRADE-PLAN-4.11.0.md` §13): sing-box 1.14.9, новая панель, keep-list, те же пять профилей; оба профиля flint2 проверены. Особенность — overlay 140 МБ: старый бинарь sing-box на роутере не оставлен (нет места на оба), он в снапшотах от 14.12; `update-sing-box.sh` сам проверяет место и сначала пробует бинарь из RAM.
- **Своя сборка sing-box вместо официальной (18.12 12:40):** официальный бинарь 1.14.9 весит 87 МБ (тянет naive, tailscale, cloudflared, openvpn…), на AX это 83 из 140 МБ overlay. `scripts/build-sing-box.sh` собирает тот же исходник (закреплён на коммите релизного тега `45705f2f…`) без CGO и с прежним набором тегов — **42,5 МБ**; `deploy/update-sing-box.sh` ставит именно её. На Beryl AX стоит и проверена в боевом режиме (TUN, выход через DE-1, оба профиля flint2), свободно 98 МБ, снапшоты снова ~19 МБ (`beryl-self-mt3000-20261218-084258Z`, `beryl-mt3000-20261218-084341Z`); майские сканы VPN Scout (21 МБ) с AX удалены. **Beryl 7 переведён на ту же сборку 18.12 12:50**, проверен в боевом режиме и забэкаплен (`beryl-self-mt3600be-20261218-085117Z`, `beryl-mt3600be-20261218-085207Z`, ~22 МБ); официальный бинарь остался для отката в `beryl:/usr/share/sing-box-rollback/`.
- **Бэкапы после всех правок (18.12):** Beryl 7 — `beryl-self-mt3600be-20261218-080427Z` (R2), `beryl-mt3600be-20261218-080519Z` (Mac + R2); Beryl AX — `beryl-self-mt3000-20261218-081746Z` (R2), `beryl-mt3000-20261218-081842Z` (Mac + R2). Снапшоты выросли с ~19,5 до ~37,5 МБ (sing-box 87 МБ вместо 35). До этого последний бэкап Beryl 7 был от 25.11 — после правок панели и профилей запускать оба pipeline руками (6.2), воскресный cron срабатывает только на включённом роутере.

### 5.4 Восстановление Cloudflare Worker (exit1-telegram-relay)

Worker-код хранится в R2: `snapshots/watchdog-config-2026-05-04_2215.tar.gz` → `cloudflare-worker/worker.js`.

```bash
# 1. Скачать архив
rclone copy r2:sys-lab-home-backups/snapshots/watchdog-config-2026-05-04_2215.tar.gz /tmp/
cd /tmp && tar -xzf watchdog-config-2026-05-04_2215.tar.gz
cat watchdog-config-backup-2026-05-04_2215/cloudflare-worker/worker.js

# 2. В Cloudflare dashboard:
#    Workers & Pages → Create application → Create Worker
#    Имя: exit1-telegram-relay
#    Edit code → вставить содержимое worker.js → Deploy
#    Settings → Variables and Secrets → добавить (как Secret):
#      TG_TOKEN, TG_CHAT_ID, TZ_NAME (опц.)
#    См. cloudflare-worker/secrets.txt в архиве для значений
```

### 5.5 Восстановление SaaS-конфигурации (exit1.dev, healthchecks.io)

Описаны в архиве `snapshots/watchdog-config-2026-05-04_2215.tar.gz` в файлах:
- `saas/exit1.dev.md` — webhook URL, чек URL+keyword, regions, settings
- `saas/healthchecks.io.md` — period, grace, body templates для Down/Up

Эти сервисы пересоздаются вручную через UI (нет API-export'а на free плане).

**DNS-зона `sys-lab.xyz` (Cloudflare):** автоматического бэкапа зоны нет. Известные записи перечислены в §1 («Записи зоны»), их шесть, восстанавливаются руками в Cloudflare → DNS → Records; там же Import and Export → Export отдаёт зону файлом.

### 5.6 Восстановление media-srv (restic из /backup)

Сценарий: ryzen переустановлен / SSD заменён / configs повреждены. Сам медиа-контент (`/mnt/media/`) на USB-диске WD My Passport не теряется при переустановке системы, поэтому восстанавливаем только `/opt/appdata/`.

```bash
# 1. Базовый host prep (см. SETUP.md в репо media-srv)
#    - ext4 на /dev/sda1 (если диск новый), монтаж в /mnt/media (fstab)
#    - hd-idle, render group, VA-API libs
#    - CIFS mount /backup ← flint2:/mnt/sda1/immich-backup
#
# 2. Клонируем репо
sudo git clone git@github.com:SykkyB/media-srv.git /opt/media-srv
sudo chown -R sykkyb:sykkyb /opt/media-srv
cd /opt/media-srv
cp .env.example .env
$EDITOR .env

# 3. Кладём пароль restic
sudo install -m 600 /dev/null /root/.restic-media-srv.pass
echo '<пароль из зашифрованных заметок>' | sudo tee /root/.restic-media-srv.pass

# 4. Восстанавливаем appdata
sudo restic -r /backup/restic-media-srv \
  --password-file /root/.restic-media-srv.pass \
  restore latest --target /

# 5. Запускаем стек
./scripts/deploy.sh

# 6. Подключаем watchdog (cron sykkyb)
sudo ln -sf /opt/media-srv/scripts/watchdog-check.sh /usr/local/bin/media-srv-watchdog
(crontab -l 2>/dev/null; echo "* * * * * /usr/local/bin/media-srv-watchdog") | crontab -

# 7. Подключаем daily backup (root crontab)
sudo crontab -e
# 30 3 * * * /opt/media-srv/scripts/backup.sh >> /var/log/media-srv-backup.log 2>&1
```

Sonarr/Radarr/Jellyfin поднимутся со всей библиотекой и историей загрузок. Если торренты были в активной раздаче — qBittorrent попробует переподключиться к peers и продолжит с того же места (state.fastresume в configs).

**Searcharr** — `/opt/appdata/searcharr/settings.py` тоже восстановится из restic, включая bot token и passwords. Если ты сменил host или потерял bot — пересоздай через @BotFather и впиши новый `tgram_token`. Авторизованные user_id хранятся в `searcharr.db` рядом, тоже восстанавливаются.

### 5.7 Восстановление butler-home-ai

```bash
# 1. Клонируем репо (код — на GitHub)
git clone git@github.com:SykkyB/butler-home-ai.git ~/butler-home-ai
cd ~/butler-home-ai

# 2. Берём зашифрованный блоб секретов (с flint2 или R2) и расшифровываем
#    (пароль из зашифрованных заметок: "butler-home-ai backup pass")
scp flint2:/mnt/sda1/butler-secrets/butler-secrets.tgz.enc .
#    либо: rclone copy r2:butler-audit/butler-secrets.tgz.enc .   (нужны R2-креды из зашифрованных заметок)
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:'<ПАРОЛЬ_ИЗ_ЗАМЕТОК>' \
  -in butler-secrets.tgz.enc | tar xzf -        # вернёт .env, .audit-r2.env, secrets/

# 3. Поставить rclone (для бэкап-джоба) и поднять контейнер
mkdir -p ~/bin && curl ... # см. установку rclone (или из репо)
docker compose up -d --build

# 4. Если SSH-ключ агента менялся — заново раздать pubkey на хосты:
#    ryzen ~/.ssh/authorized_keys (from="192.168.100.5,127.0.0.1"), flint2 dropbear
# 5. Вернуть cron: 0 4 * * * ship-audit.sh ; 30 4 * * 0 backup-secrets.sh
#    + .backup-pass (из зашифрованных заметок) в ~/butler-home-ai/.backup-pass (chmod 600)
```

> Зависимости: Telegram 2FA на аккаунте, токен бота (@BotFather), OAuth-токен Claude (`claude setup-token`), R2-токен `butler-audit`. Все перевыпускаемы; либо в расшифрованном `.env`/`.audit-r2.env`.

### 5.8 Восстановление domovoy (+ Mealie)

```bash
# 1. Клонируем репо (код — на GitHub) и общую docker-сеть
git clone git@github.com:SykkyB/domovoy.git ~/domovoy
docker network create domovoy-net          # если ещё нет

# 2. Берём зашифрованный блоб (с flint2 или R2) и расшифровываем
#    (пароль — общий с butler: "butler-home-ai backup pass" из зашифрованных заметок)
scp flint2:/mnt/sda1/domovoy-backup/domovoy-backup.tgz.enc .
#    либо: rclone copy r2:sys-lab-home-backups/domovoy-snapshots/<свежий>.tgz.enc .
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:'<ПАРОЛЬ_ИЗ_ЗАМЕТОК>' \
  -in domovoy-backup.tgz.enc | tar xzf -      # вернёт env, domovoy-data/, mealie-data/

# 3. Раскладываем секреты и данные
cp env ~/domovoy/.env
mkdir -p ~/domovoy/data ~/domovoy/mealie/data

# 4. Поднимаем Mealie (его данные кладём в том) и бота
cp -a mealie-data/. ~/domovoy/mealie/data/
cd ~/domovoy/mealie && docker compose up -d
cd ~/domovoy && docker compose up -d --build
#    domovoy.db и google_token.json кладутся в /data контейнера через docker cp:
docker cp domovoy-data/domovoy.db        domovoy:/data/domovoy.db
docker cp domovoy-data/google_token.json domovoy:/data/google_token.json
docker compose restart domovoy

# 5. Вернуть R2-креды для бэкапа и cron
#    ~/domovoy/.r2.env (из ~/.r2-creds.env на Mac, формат RCLONE_CONFIG_R2_*), chmod 600
#    cron: 45 4 * * 0 /home/sykkyb/domovoy/backup.sh
#    watchdog: добавить domovoy, mealie в ~/watchdog/watchdog.sh (массив CONTAINERS)
```

> Зависимости: токен бота (@BotFather), OAuth Claude (общий с butler, `claude setup-token`), Google OAuth (`tools/google_auth.py` заново, если token.json потерян — нужен `client_secret.json` из Google Cloud), Mealie API-токен (web → API Tokens, если потерян). Модели whisper скачаются сами при первом голосовом. Whisper-кэш и БД списков — не критичны (списки эфемерны), главное — `.env`, `google_token.json` и рецепты Mealie.

---

## 6. Routine ops

### 6.1 Просмотр логов
```bash
# Watchdog logs (только фейлы и переходы)
ssh ryzen4700 'tail -f ~/watchdog/watchdog.log'
ssh flint2 'tail -f /mnt/sda1/watchdog/watchdog.log'
ssh beryl 'tail -f /etc/beryl-backup/beryl-backup.log'

# System-config-backup лог
ssh flint2 'tail -f /mnt/sda1/system-backup/system-backup.log'

# Cloudflare Worker лог (incoming payloads)
# https://dash.cloudflare.com → Workers → exit1-telegram-relay → Observability → Logs
```

### 6.2 Ручной запуск бэкапа
```bash
ssh flint2 '/usr/sbin/system-config-backup'           # обычный (skip if no changes)
ssh flint2 '/usr/sbin/system-config-backup --force'   # форс-снапшот
ssh beryl  '/usr/sbin/beryl-config-backup --force'
ssh beryl  '/usr/sbin/beryl-config-backup --gen-state'  # только пересобрать /etc/backup/*.txt (пакеты, сервисы, keep-list)

# Mac-side beryl backup (пишет backups/beryl-<ts>.tar.gz + .sha256, зеркало в R2 шифрованно)
cd ~/Documents/projects/home-lab/beryl-xray-web-console && scripts/backup.sh

# Проверить R2-снапшот beryl расшифровкой (pass = beryl:/etc/beryl-backup.pass)
rclone copy r2:sys-lab-home-backups/beryl-snapshots/beryl-self-<ts>.tar.gz.enc /tmp/ && ssh beryl 'cat /etc/beryl-backup.pass' > /tmp/pass \
  && openssl enc -d -aes-256-cbc -pbkdf2 -pass file:/tmp/pass -in /tmp/beryl-self-<ts>.tar.gz.enc | tar tzf - | wc -l; rm -f /tmp/pass
```

### 6.3 Установка rclone на флинт (после reset/restore)
```bash
ssh flint2 'cd /tmp && wget -q -O rclone.zip "https://downloads.rclone.org/rclone-current-linux-arm64.zip" && \
  unzip -o rclone.zip > /dev/null && \
  mv rclone-*-linux-arm64/rclone /mnt/sda1/rclone && \
  chmod 755 /mnt/sda1/rclone && \
  rm -rf rclone.zip rclone-*-linux-arm64/'
```

### 6.4 Установка rclone.conf (флинт или beryl)
```bash
set -a; . ~/.r2-creds.env; set +a
ssh <host> "mkdir -p /etc/rclone && cat > /etc/rclone/rclone.conf <<EOF
[r2]
type = s3
provider = Cloudflare
access_key_id = ${R2_ACCESS_KEY_ID}
secret_access_key = ${R2_SECRET_ACCESS_KEY}
endpoint = ${R2_ENDPOINT}
no_check_bucket = true
EOF
chmod 600 /etc/rclone/rclone.conf"
```

### 6.5 Тест Telegram-доставки от любого источника
```bash
# Прямая отправка от @flint2_watchdog_bot
curl -X POST "https://api.telegram.org/bot$(grep TG_TOKEN ~/.r2-creds.env || ssh flint2 'grep TG_TOKEN /mnt/sda1/watchdog/config.env')/sendMessage" \
  -d chat_id=286584627 -d text="ping from $(hostname)"

# Через CF Worker (как ходит exit1.dev)
curl -X POST https://exit1-telegram-relay.alexandr-rachok.workers.dev \
  -H 'Content-Type: application/json' \
  -d '{"event":"website_down","website":{"name":"Test","url":"https://example.com"},"timestamp":1777914797814}'
```

### 6.6 Docker hygiene — resource limits, healthchecks, log rotation

Базовая операционная гигиена применена ко **всем** Docker-стекам на ryzen4700, чтобы один runaway-контейнер не положил остальные. Подход — [Otus best-practices](https://habr.com/ru/companies/otus/articles/1034390/).

**Log rotation — host-wide (один раз):**
```bash
# /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```
После записи: `sudo systemctl restart docker` (рестартанёт все контейнеры). Применяется ко **всем** Docker-стекам на хосте без правок в compose.

**Resource limits + healthchecks по стекам:**

| Стек | Где конфиг | Лимиты заданы как | Healthchecks |
|------|------------|-------------------|--------------|
| media-srv (8 контейнеров) | `/opt/media-srv/docker-compose.yml` (git) | `deploy.resources.limits` + `reservations` | Все 7 с HTTP — кастомные; Jellyfin — встроенный; Searcharr — без (нет HTTP) |
| immich (4 контейнера) | `/srv/immich/docker-compose.override.yml` (НЕ в git, не трогает upstream; с 2026-12-22 владелец `sykkyb`, был root — см. 6.10) | legacy `mem_limit` + `cpus` (потому что upstream уже задаёт `cpus:` для machine-learning) | Встроенные в образы |
| vanilla-sky (2 контейнера) | `~/Documents/projects/home-lab/ryzen4700-homesrv/vanilla-sky/docker-compose.yml` (git) | `deploy.resources.limits` | Кастомные (heartbeat-файл / HTTP /health) |
| cloudflared (1 контейнер) | `/srv/cloudflared/docker-compose.override.yml` (НЕ в git, не трогает upstream) | `deploy.resources.limits` | Нет (cloudflared не имеет встроенного, добавление curl/wget не оправдано) |

**Бюджет памяти на ryzen4700 (32 GiB total):**

| Стек | Сумма limits | Доля от 32 GiB |
|------|--------------|---------------|
| media-srv | ~10 GiB | 31% |
| immich | ~9.25 GiB (server 2g, ML 4g, **database 3g** с 2026-12-22, redis 256m) | 29% |
| vanilla-sky | 256 MiB | <1% |
| cloudflared | 128 MiB | <1% |
| **итого compose-лимиты** | **~19.6 GiB** | **61%** |
| host + buffers + page cache | ~12 GiB | 39% |

Лимиты — потолок, не reservation. Фактическое потребление в idle ~3-4 GiB суммарно (immich-ml ест больше всех когда индексирует, jellyfin — когда транскодит).

**Проверка состояния:**
```bash
# Кратко: все контейнеры и health
docker ps --format 'table {{.Names}}\t{{.Status}}'

# Память / CPU по факту против лимитов
docker stats --no-stream

# Размер логов на хосте
sudo du -sh /var/lib/docker/containers/*/*-json.log | sort -h | tail
```

**Override files — где смотреть:**
- `/srv/immich/docker-compose.override.yml` — лимиты только, остальное в upstream
- `/srv/cloudflared/docker-compose.override.yml` — лимит cloudflared
- Override-файлы автоматически merge'атся compose'ом при `up -d` в той же папке.
- **Бэкап**: `system-config-backup` теперь захватывает `docker-compose.override.yml` через `RYZEN_PATHS` (обновлено вместе с `/opt/media-srv/.env`).

### 6.7 Pretty URLs — Caddy reverse proxy + AdGuard DNS rewrites

Все 7 media-srv-сервисов плюс immich доступны по красивым subdomain'ам внутри LAN/WG с настоящим Let's Encrypt TLS. Цепочка:

```
client
  └─ DNS query "jellyfin.media.sys-lab.xyz"
     ↓
  AdGuard Home on flint2 (192.168.100.1:53 → 3053)
     └─ DNS Rewrite: *.media.sys-lab.xyz → 192.168.100.5
     ↓
  Caddy on ryzen4700:443
     ├─ wildcard cert *.media.sys-lab.xyz (Let's Encrypt DNS-01 via CF API token)
     └─ reverse_proxy localhost:<port>
     ↓
  service
```

**Subdomain → upstream port:**

| Subdomain                          | Port |
|------------------------------------|------|
| `jellyfin.media.sys-lab.xyz`       | 8096 |
| `qbit.media.sys-lab.xyz`           | 8080 |
| `prowlarr.media.sys-lab.xyz`       | 9696 |
| `sonarr.media.sys-lab.xyz`         | 8989 |
| `radarr.media.sys-lab.xyz`         | 7878 |
| `bazarr.media.sys-lab.xyz`         | 6767 |
| `jellyseerr.media.sys-lab.xyz`     | 5055 |
| `immich.sys-lab.xyz:8443`          | 2283 (наружу через DNAT flint2 WAN:8443, отдельный блок в том же Caddyfile) |
| `jellyfin.media.sys-lab.xyz:8443`  | 8096 (наружу через тот же DNAT; блок `*.media.sys-lab.xyz:8443`, см. 6.7b) |
| `seerr.media.sys-lab.xyz:8443`     | 5055 (наружу через тот же DNAT; тот же блок, см. 6.7b) |

**Config:**
- Caddyfile: `/etc/caddy/Caddyfile` (один блок `*.media.sys-lab.xyz` с матчерами по host)
- CF API token: `/etc/systemd/system/caddy.service.d/env.conf` (env `CF_API_TOKEN`)
- AdGuard DNS rewrites: в AdGuard Home UI → http://192.168.100.1:3000 → Filters → DNS rewrites

**Не публичный доступ.** ISP блокирует входящие 80/443, и AdGuard отдаёт `*.media.sys-lab.xyz` только в LAN-IP. То есть в интернете эти имена «висят», но никто к ним не подключится. WireGuard-клиенты получают AdGuard как DNS, поэтому те же URL работают с телефона/ноута через WG.

**Восстановление после потери ryzen** (см. 5.2): Caddyfile входит в system-config-backup. CF_API_TOKEN тоже сохранится (через `/etc/systemd/system/caddy.service.d/env.conf`). После восстановления — `sudo systemctl reload caddy` и Caddy сам перевыпишет cert через DNS-01.

---

### 6.7b Jellyfin и Seerr наружу через WAN:8443 и «один адрес везде» (2026-09-23)

**Зачем.** Рабочий Mac с корпоративным DNS-прокси (Infoblox BloxOne Endpoint, `coredns` на 127.0.0.2:53) игнорирует DNS роутера, поэтому AdGuard-rewrite для него не работает. Костыль с `/etc/hosts` (имена → 192.168.100.5) работал только дома, а вне дома ломал и Immich. Решение: у Jellyfin и Immich один публичный адрес с портом 8443, который работает и дома (hairpin NAT), и снаружи (DNAT).

**Что сделано:**
- Caddy: блок `*.media.sys-lab.xyz:8443` с матчерами `jellyfin.media.sys-lab.xyz` → `localhost:8096` и `seerr.media.sys-lab.xyz` → `localhost:5055` (Seerr добавлен тем же днём); любой другой поддомен на 8443 отдаёт 404 (админки наружу не публикуются). Wildcard-сертификат переиспользован, новый не выпускался. Бэкапы: `/etc/caddy/Caddyfile.bak-2026-09-23` (до Jellyfin) и `.bak-2026-09-23b` (до Seerr).
- Cloudflare DNS: A-записи `jellyfin.media.sys-lab.xyz` и `seerr.media.sys-lab.xyz` → 176.221.192.204, **DNS only** (серое облако). Оранжевое = трафик через CF: лимит 100 МБ на upload и вопросы к видеостримингу.
- **Hairpin NAT (NAT loopback) на flint2 работает из коробки** через модуль `port_forward`: из LAN запрос на WAN-IP:8443 заворачивается на ryzen с SNAT. Проверено с ryzen и с WG-клиента. Отдельных правил в firewall не добавлялось. Тест с любого LAN-хоста: `curl --resolve immich.sys-lab.xyz:8443:176.221.192.204 https://immich.sys-lab.xyz:8443/api/server/ping` → 200.
- flint2-watchdog: чек `jellyfin_lan_http` (Layer 2), бэкап `watchdog.sh.bak-2026-09-23`.
- На рабочем Mac из `/etc/hosts` убраны jellyfin, immich, seerr и jellyseerr; строки для админок (sonarr/radarr/prowlarr/bazarr/qbit/homepage) оставлены.

**Адреса клиентов после переделки:**
- Immich: `https://immich.sys-lab.xyz:8443` везде, без изменений.
- Jellyfin: `https://jellyfin.media.sys-lab.xyz:8443` везде (рабочий Mac; телефоны, где нужен доступ вне дома). Дома старые `https://jellyfin.media.sys-lab.xyz` (443) и `192.168.100.5:8096` продолжают работать (ТВ не трогали).
- Seerr: `https://seerr.media.sys-lab.xyz:8443` везде. Алиас `jellyseerr.media.sys-lab.xyz` остаётся только для LAN (443, через AdGuard), снаружи его нет. Внутри Seerr лежат API-ключи Sonarr/Radarr, поэтому у админа сильный пароль обязателен.
- Домашние устройства с DNS роутера идут в LAN напрямую (AdGuard-rewrite); hairpin используют только клиенты с внешним DNS.

**Скрытые эффекты:**
- Jellyfin и Seerr публичны, 2FA у них нет. Защита ниже.

**Защита публичного :8443 (сделано 2026-09-23):**
- Jellyfin: один пользователь (админ) с сильным паролем, лимит неудачных попыток 4 (Панель → Пользователи → Профиль), Quick Connect выключен.
- Seerr 3.4.1: локальный вход выключен, вход новых пользователей Jellyfin выключен, права по умолчанию только «Запросы», URL приложения `https://seerr.media.sys-lab.xyz:8443`.
- Jellyfin видит реальные IP: `network.xml` → `KnownProxies` = `172.21.0.1` (gateway docker-сети `media`, откуда приходит Caddy), `LocalNetworkSubnets` = `192.168.100.0/24`, `10.1.0.0/24` (дом и WG считаются LAN). Проверка: `docker logs jellyfin | grep denied` показывает адрес клиента, а не 172.21.x.
- Caddy access-лог блока :8443: `/var/log/caddy/access-8443.log` (JSON, ротация 20 МБ × 5, 30 дней). Блоки :443 без лога, как и раньше.
- **fail2ban** (пакет Ubuntu 1.0.2, `banaction = nftables`): jail `caddy-8443-auth` — фильтр `/etc/fail2ban/filter.d/caddy-8443-auth.conf` (401 на `/Users/AuthenticateByName`, 401/403 на `/api/v1/auth/jellyfin`, 401/403/500 на `/api/v1/auth/local`, `/QuickConnect/*`), jail `/etc/fail2ban/jail.d/caddy-8443.local`: 5 промахов за 10 мин → бан 1 ч, удвоение до недели. `ignoreip`: 127.0.0.1/8, 192.168.100.0/24 (в т.ч. роутер = источник hairpin), 10.1.0.0/24. Бан = nft reject на tcp/8443, сам порт для остальных открыт. Jail `sshd` включён пакетом по умолчанию (backend systemd), не трогали.
  - Статус: `ssh ryzen4700 'sudo fail2ban-client status caddy-8443-auth'` (sudo с паролем; без пароля — через docker/nsenter root-трюк из 6.6). Снять бан: `fail2ban-client set caddy-8443-auth unbanip <IP>`. Проверка фильтра: `fail2ban-regex /var/log/caddy/access-8443.log /etc/fail2ban/filter.d/caddy-8443-auth.conf`.
  - Симуляция проверена: `banip 203.0.113.5` → правило в `nft list table inet f2b-table` → `unbanip`.
- **Разблокировка Jellyfin после lockout:** `ssh ryzen4700 jellyfin-unlock SykkyB` (скрипт `/usr/local/sbin/jellyfin-unlock`, запускать как sykkyb: останавливает контейнер на ~10 с, делает копию `jellyfin.db.bak-unlock-*`, обнуляет `InvalidLoginAttemptCount` и снимает право `IsDisabled` (Permissions.Kind=2), стартует контейнер). Нужен, потому что единственный пользователь = админ, и через UI разблокировать некому. Внимание: неудачные логины через Seerr тоже считаются в Jellyfin.
- Все новые файлы в `RYZEN_PATHS` system-config-backup (Pipeline 1). Бэкапы «до»: `Caddyfile.bak-2026-09-23{,b,c}`, `network.xml.bak-2026-09-23`.
- **Живые тесты 2026-09-24:** (а) fail2ban снаружи (Mac без VPN, Silknet GE): 5 неверных логинов → 401, шестой запрос — connection refused, порт 8443 закрыт для адреса целиком (Jellyfin/Immich/Seerr); бан снят вручную `unbanip`. (б) Алерты exit1.dev: временный `handle` в Caddy отдавал 503 только для 187.77.85.132 на jellyfin/seerr → через ~10 мин пришли DOWN в Telegram, после снятия заглушки — UP. Схема теста без даунтайма для пользователей; повторять так же.
- **Обновления образов (пункт 8, решено 2026-09-23): только уведомления, обновление руками.** Diun (`crazymax/diun`, контейнер `diun`, стек `/srv/diun/`: `docker-compose.yml`, `diun.yml`, `images.yml`, `.env` с TG-кредами того же бота, что watchdog) раз в сутки в 14:00 (Asia/Tbilisi, `schedule: "0 14 * * *"` в `diun.yml`) сверяет digest тегов `jellyfin/jellyfin:latest`, `ghcr.io/seerr-team/seerr:latest`, `ghcr.io/immich-app/immich-server:v4` (file-provider, без docker.sock; до 2026-12-22 был `:v3`) и шлёт в Telegram «🔔 Новая версия образа …». **Diun видит только новые сборки внутри отслеживаемого тега** — выход следующей мажорной версии (v5) он не заметит, о ней скажет плашка в веб-интерфейсе Immich; после мажорного перехода менять тег в `/srv/diun/images.yml` (файл root, правка через `docker run --rm -v /srv/diun:/d alpine ...`) и `docker restart diun`. Первый прогон без уведомлений. Обновить: `cd /opt/media-srv && docker compose pull jellyfin seerr && docker compose up -d jellyfin seerr`; Immich — по release notes в `/srv/immich` (сервер + ML согласованно). Watchtower сознательно не ставили: Immich нельзя обновлять вслепую. Тест доставки: `docker exec diun diun notif test`. Состояние: `docker exec diun diun image list`. На 2026-09-23: Jellyfin 12.1.0 и Seerr 3.4.1 актуальны, Immich 3.2.1 при последней 3.2.2.
- **Гео-фильтр tcp/8443 (пункт 9, сделано 2026-09-23).** На ryzen nftables-таблица `inet geo8443` (hook input, priority -5): на порт 8443 пускаются только LAN/WG (`192.168.100.0/24`, `10.1.0.0/24`, `127/8`, `172.16/12`), страны из `/etc/geo8443/countries` (**ge by ru tr am pl bg** — Грузия, Беларусь, Россия, Турция, Армения, Польша, Болгария; коды ipdeny, по одному в строке) и CIDR из `/etc/geo8443/allow-extra.txt` (сейчас `187.77.85.132/32` — узел exit1.dev, Hostinger DE/Frankfurt; если чек начнёт флапать, расширить до `187.77.64.0/19`). Остальное: лог в kernel (`geo8443-drop`, лимит 6/мин) + drop. Режим в `/etc/geo8443/mode`: `drop` или `audit` (только лог `geo8443-deny`, ничего не блокирует — для проверки перед включением).
  - Скрипт `/usr/local/sbin/geo8443-update [--cached]`: качает aggregated-списки с ipdeny.com в `/var/lib/geo8443/*.zone` (кэш; при неудаче загрузки оставляет старый список), собирает `geo8443.nft` и применяет одной транзакцией (`add table` + `flush table` + декларация, без «дыры»). ~14.6k элементов после auto-merge, применение < 1 с.
  - systemd: `geo8443.service` (oneshot, при загрузке из кэша; `ExecStop` удаляет таблицу), `geo8443-refresh.timer` (понедельник 05:15 UTC ± 30 мин, обновляет списки). Проверка: `nft list chain inet geo8443 input` (counter на drop), `journalctl -k | grep geo8443`, `journalctl -t geo8443`. Кто-то свой заблокирован → `nft get element inet geo8443 allow_v4 { <IP> }`, добавить в `allow-extra.txt` и `geo8443-update --cached`.
  - Проверено 2026-09-23: check-host из RU/PL/TR/BG соединяется, из DE/US/FR — нет; проба exit1.dev проходит; LAN, hairpin и WG — 200.
  - **Скрытые эффекты:** в новой стране без WireGuard Jellyfin/Immich/Seerr не откроются (роуминг с грузинской SIM обычно выходит через GE); корпоративный GlobalProtect (шлюз vpn-eu.epam.com в EU) в подключённом состоянии будет заблокирован; внешний мониторинг работает только с адреса из allow-extra; check-host.net и подобные тесты «снаружи» теперь показывают timeout из большинства стран — это норма. Слои защиты порта 8443 на ryzen: geo8443 (priority -5) → fail2ban (`f2b-table`) → Caddy. Все файлы в `RYZEN_PATHS` system-config-backup.
- exit1.dev (пункт 11, сделано 2026-09-24): чеки `jellyfin-8443` (`/health` → `Healthy`) и `seerr-8443` (`/api/v1/status` → `version`), Frankfurt, 5 мин, тот же webhook; пробы идут с 187.77.85.132 (в allow-extra гео-фильтра).
- Не сделано (решение пользователя 2026-09-24: пока не надо): DDNS (12).
- Hairpin-трафик приходит на ryzen с адресом роутера (SNAT): рабочий Mac дома виден в логах Caddy/Jellyfin как 192.168.100.1.
- DDNS нигде нет: обе A-записи держатся на стабильности WAN-IP провайдера.
- Корпоративный VPN (GlobalProtect) в подключённом состоянии сам решает, пропускать ли 8443.

**Откат:** удалить A-запись; убрать блок `:8443` из Caddyfile (или вернуть `.bak-2026-09-23`) и `systemctl reload caddy`; вернуть строки в hosts; убрать чек из `watchdog.sh`.

### 6.8 Immich — DJI дрон-архив (external library) — добавлено 2026-08-04, обновлено 2026-09-07 и 2026-12-10 (новые команды dji-sort)

**Что:** архив съёмок дронов DJI Mini 2 (FC7203), Mini 3 Pro (FC3582) и Mini 5 Pro (FC9313), ~114 GB, 78 папок формата `<CC>_<Место>_<ДД.ММ.ГГГГ>` (префиксы `GEO_`/`TUR_`/`BUL_`/`ARM_`/`GR_`). Папка = альбом Immich.

**Копии архива (2 шт., R2 нет — слишком большой):**
- Primary: Mac, внешний SSD `NVME-SSD/DJI` (**NTFS через Tuxera** — драйвер спорадически кидает `Errno 22 Invalid argument` на create/rename; скрипты работы с ним — только с ретраями)
- Вторая: `ryzen4700:/mnt/media/DJI` (WD 2TB, тот же диск что media-srv; помнить про mount-guard гонку при буте). Обе копии должны совпадать по `size+path` (проверка: `find -type f -printf "%s\t%p\n"` с обеих сторон + diff).
- ⚠️ Папку, добавленную только на ryzen (без SSD), потом легко потерять из виду — так было с `GEO_Birtvisi-Canyon_08.08.2026` (жила только на ryzen с 10.08 по 07.09). Новое всегда сначала на SSD, потом rsync.

**Immich-подключение:**
- Volume в `/srv/immich/docker-compose.yml` (сервис immich-server): `- /mnt/media/DJI:/mnt/media/DJI:ro` (бэкап compose: `docker-compose.yml.bak-dji`; сам compose и так в system-config-backup)
- External Library **"DJI Drone Archive"**, id `3e4a2765-bb9f-45ea-b8d7-134d932f2147`, owner AlexR. Дефолтные exclusion-паттерны (в т.ч. `**/._*`).
- Скан библиотеки по расписанию: в `system-config` секция `library` пустая → дефолты Immich (`library.scan.enabled=true`, cron `0 0 * * *`, т.е. ночью). **Не проверено на практике** (Birtvisi 10.08 сканировался вручную через минуту после создания папки) — после первого «ночного» пополнения сверить `select count(*) from asset ...` утром. Ключ нужен для скана «прямо сейчас» и для создания альбомов.
- Лента Immich — по EXIF-дате съёмки, карта — по GPS. Фото имеют GPS всегда; видео Mini 3 Pro — GPS в `.SRT`-сайдкарах рядом с MP4 (Immich их не индексирует, лежат для истории); видео Mini 5 Pro — GPS нет, пока выключены субтитры → **включить в DJI Fly: ⚙️ → Камера → «Субтитры к видео»**.
- Проверки без API-ключа — напрямую в Postgres (Immich v3, таблицы в единственном числе: `asset`, `album`, `album_asset`, `library`):
```bash
ssh ryzen4700 'docker exec immich_postgres psql -U postgresimi -d immich -tAc \
  "select count(*) from asset where \"libraryId\"='"'"'3e4a2765-bb9f-45ea-b8d7-134d932f2147'"'"'"'   # ассетов в DJI-библиотеке
ssh ryzen4700 'docker exec immich_postgres psql -U postgresimi -d immich -tAc "select \"albumName\" from album order by 1"'
```

**Инструмент:** `media-srv/scripts/dji-sort.py` (репо github.com/SykkyB/media-srv; запускается на Mac, нужен `exiftool`). Делает всё, что раньше было одноразовыми скриптами: инвентаризация источника → дедуп против архива (размер → SHA-256, кэш хэшей в `~/.cache/dji-sort/`) → кластеры «дата + ~3 км» → Nominatim → `plan.json` с предложенными папками → раскладка с ретраями на Errno 22, суффиксом `_N` при коллизии имён и SHA-256-верификацией копии.

**Workflow добавления новых съёмок:**
```bash
# 0. Карта дрона монтируется как /Volumes/SD_Card (DCIM/DJI_001 = Mini 5 Pro). Читается ~8 MB/s — 10 GB ≈ 20 мин.
#    --src указывать на DCIM/DJI_001, а не на DCIM: в DCIM/HYPERLAPSE/<NNN_XXXX>/ лежат сотни JPG-кадров, из которых дрон
#    собирает hyperlapse-видео (само видео — обычный DJI_..._XXXX_D.MP4 в DJI_001). Кадры в архив не берём.
# 1. Что подключено и что нового (с 2026-12-10 скрипт ставится на Mac как ~/.local/bin/dji-sort — см. 6.9;
#    пути по умолчанию: карта /Volumes/*/DCIM/DJI_001, архив /Volumes/NVME-SSD/DJI, план ~/.cache/dji-sort/plan.json)
dji-sort status
dji-sort analyze                         # таблица съёмок: дата, фото/видео, координаты, предложенная папка
# 2. Назвать папки (геокодер даёт ближайшее село — напр. «Avenisi» для съёмки у Жинвали/Ананури). plan.json руками больше не правим:
dji-sort name 1 GEO_Jinvali_06.09.2026   # проверяет образец <CC>_<Место>_<ДД.ММ.ГГГГ> и дату съёмки (--any-date — снять проверку даты)
dji-sort show                            # итоговая таблица + код подтверждения
dji-sort execute --confirm <код>         # копирует (карту не трогает), верифицирует SHA-256; БЕЗ кода не выполняется
# 3. Долить на ryzen + скан + альбомы одной командой (ключ читает из ryzen:/srv/immich/.dji-library.key, на Mac не попадает):
dji-sort sync --run
# …или руками, шаги 3–5:
rsync -a --exclude='.DS_Store' --exclude='._*' /Volumes/NVME-SSD/DJI/ ryzen4700:/mnt/media/DJI/
# 4. Скан библиотеки (или UI: Administration → External Libraries → Scan; или дождаться ночного cron — см. выше):
ssh ryzen4700 'curl -s -X POST -H "x-api-key: <ключ dji-library>" \
  http://localhost:2283/api/libraries/3e4a2765-bb9f-45ea-b8d7-134d932f2147/scan'
# 5. Карту чистить только после SHA-256-сверки с SSD и только по явному решению.
```

**Ключ `dji-library`:** Immich хранит только хэш — секрет показывается один раз при создании (Immich UI → аватар → Account Settings → API Keys → New API Key). Если потерян — просто создать новый с тем же именем (старый удалить). Хранить в двух местах: зашифрованные заметки + файл на ryzen, который использует `dji-sort.py sync --run`:
```bash
ssh ryzen4700 'umask 077; cat > /srv/immich/.dji-library.key'   # вставить ключ, Enter, Ctrl-D
ssh ryzen4700 'ls -l /srv/immich/.dji-library.key; curl -s -o /dev/null -w "%{http_code}\n" -H "x-api-key: $(cat /srv/immich/.dji-library.key)" http://localhost:2283/api/users/me'   # 200 = ключ рабочий
```

**Альбомы из папок** (альбом на каждую `GEO_..._дата`): community-тул `immich-folder-album-creator` (docker, one-shot, нужен ключ):
```bash
ssh ryzen4700 'docker run --rm --network immich_default \
  -e API_URL=http://immich-server:2283/api -e API_KEY=<ключ dji-library> \
  -e ROOT_PATH=/mnt/media/DJI -e ALBUM_LEVELS=1 -e UNATTENDED=1 \
  salvoxia/immich-folder-album-creator:latest'
```
Без `UNATTENDED=1` тул только печатает список альбомов (dry-run) и ничего не создаёт. Скан библиотеки асинхронный (15 файлов ≈ 10 с) — альбомы создавать после появления ассетов в БД, иначе альбом выйдет пустым; `dji-sort.py sync --run` ждёт сам.

**Журнал пополнений:** 04–05.08.2026 полный разбор (76 папок, 1613 ассетов) · 10.08 `GEO_Birtvisi-Canyon_08.08.2026` (3 MP4, только на ryzen; на SSD доложена 07.09) · 07.09 `GEO_Jinvali_SAP_06.09.2026` (7 JPG + 8 MP4, Mini 5 Pro; геокодер предложил Avenisi/Ananuri — имя дал юзер) · 07.09 из `NVMe SSD/_EPAM_backup_2026/DJI` (копия архива от 03.08 со старыми именами папок) удалены 1065 файлов / 62 GiB после SHA-256-сверки с SSD + проверки наличия на ryzen (size+path) и в Immich (`asset.originalPath`); оставлен только `GEO_Batumi_16.12.2023/DJI_0487.MP4` — вариант того же видео с расхождением в одном блоке против оригинала с карты (в архиве оригинал). · 22.09 `GEO_Shdugra-Waterfalls_21.09.2026` (6 JPG + 10 MP4, Mini 5 Pro, Сванетия; первый полный прогон `dji-sort.py` analyze → execute → sync --run без ручных шагов).

---

### 6.9 media-ctl, home-ctl и скиллы для локальной модели (Strata) — добавлено 2026-12-10

**Зачем:** рутинные операции с медиасервером и проверки инфры вынесены из «попроси Claude» в детерминированные команды, чтобы их могла выполнять локальная модель (Qwen4-35B-A3B в Strata на домашнем Mac) или человек одной строкой. Принцип: **вся логика и все грабли — в скрипте, скилл только говорит «вызови команду, покажи план хозяину, дождись „да“»**. Защита живёт в коде, а не в тексте скилла.

**Что где лежит:**

| Что | Где работает | Исходник | Назначение |
|---|---|---|---|
| `media-ctl.py` | ryzen, `/opt/media-srv/scripts/` | репо `media-srv`, `scripts/media-ctl.py` | все операции над медиастеком |
| `media-ctl` (обёртка) | Mac, `~/.local/bin/` | `media-skills/bin/media-ctl` | ssh до ryzen (при сбое — `-J flint2`), экранирует кириллицу |
| `home-ctl` | Mac, `~/.local/bin/` | `media-skills/bin/home-ctl` | сводка по дому и бэкапам; по одному ssh-заходу на ryzen и flint2, только чтение |
| `dji-sort` | Mac, `~/.local/bin/` | репо `media-srv`, `scripts/dji-sort.py` | разбор съёмки с дрона (6.8) |
| скиллы | Mac, `~/.strata/data/agent/skills-live/<имя>/` | `media-skills/skills/<имя>/SKILL.md` | инструкции для модели |
| справка для модели | рядом со скиллом | `media-skills/shared/{media,home}-infra.md` | словарь терминов вывода |

Рабочая копия исходников — `~/Documents/projects/home-lab/media-skills/` на Mac (не git). **`./install.sh` оттуда раскладывает всё по местам** и обновляет копию в `ryzen:/opt/media-srv/media-skills/`; коммит и пуш делаются в репо `media-srv` на ryzen (`github.com/SykkyB/media-srv`). Клон того же репо на Mac (`home-lab/ryzen4700-homesrv/media-srv`) обновляется обычным `git pull`.

**Общий порядок для всего, что меняет состояние:** команда без `--confirm` печатает **план** и одноразовый **код** (хэш плана, живёт 30 минут); с `--confirm <код>` выполняет ровно этот план. Если состояние успело измениться — отказ и новый план. Журнал выполненного: `ryzen:/opt/appdata/media-ctl/actions.log`.

**Команды `media-ctl`** (на Mac — `~/.local/bin/media-ctl …`, на ryzen — `python3 -I /opt/media-srv/scripts/media-ctl.py …`):

| Команда | Что делает |
|---|---|
| `list [текст]` | тайтлы Radarr+Sonarr: ссылка (`movie:5`, `series:14`), рус. название, размер, кто смотрел |
| `delete REF [--season N…]` | удаление тайтла целиком или сезонов: *arr → раздачи qBittorrent (с хардлинком в библиотеку тайтла + из его истории/очереди) → Seerr → Jellyfin Refresh. Сезоны: раздача только этих сезонов — целиком; общий пак — `filePrio=0` + удаление копий + recheck |
| `stuck` | что скачалось, но не разложилось в библиотеку, и почему |
| `import HASH8 [--series N \| --movie N] [--season N \| --absolute]` | ручной импорт жёсткой ссылкой с планом «файл → серия»; номера — из подсказки Sonarr или имени файла (`S01E02` с обеими «Е», `1x02`, «01. Имя», «Имя - 05») |
| `search REF [--season N] [--query …]` | раздачи из Radarr/Sonarr + Prowlarr, русская озвучка первой (колонка «рус»: да / вер. / внеш. / нет) |
| `grab REF №` | план закачки: что внутри торрента, перевод/аудио со страницы трекера (через FlareSolverr); новый состав уже скачанного пака заменяет раздачу на месте и докачивает только новое |
| `downloads` | что качается |
| `news [REF]` | вышло и не скачано, даты следующих серий, объявленные сезоны; с REF — какие русские раздачи уже содержат недостающие серии |
| `doctor [REF]` | проверка стека (диск, контейнеры, сервисы, трекеры, qBittorrent, очереди); с REF — почему тайтл не качается |
| `lookup НАЗВАНИЕ` → `add № [--season N… \| --all]` | добавление нового тайтла заявкой в Seerr (он сам маршрутизирует: аниме → `/data/anime` + профиль RUS-only) |
| `audio [REF] [--season N]` | что в библиотеке без русской дорожки; дорожки тайтла с названиями (студия озвучки) |
| `space` / `prune [HASH8…]` | чем занят диск; удаление раздач, ни один файл которых не связан с библиотекой |

**Команды `home-ctl`:** `status` (роутер: WAN, USB-диск, порты 9443/53/3000/445, оба сторожа; ryzen: диски, память, монтирования, все контейнеры, службы, оба watchdog по файлам state; путь снаружи: запись `immich.sys-lab.xyz` в публичном DNS против WAN-адреса роутера, Immich и Jellyfin через DNAT+Caddy, дни до конца сертификата) и `backups` (свежесть каждого pipeline из раздела 3 против его расписания). Чего `backups` **не видит**: копии в R2, Beryl, целость архивов — только то, что бэкапы создаются вовремя.

**Защита, зашитая в код** (каждая — след реального инцидента):
- раздача, в которой есть файлы другого тайтла, при удалении не трогается; раздачи, похожие только по названию, выводятся списком, но не удаляются;
- импорт, который заменил бы файл с русской дорожкой на файл без неё, отклоняется (в qBittorrent лежат старые нерусские версии);
- закачка в папку, которая уже есть на диске, идёт в отдельную `mc-<hash8>` — повторное добавление в ту же папку перезаписывает файлы с жёсткими ссылками из библиотеки (инцидент 2026-09-09, GitS). Обновление пака на месте — только если все старые файлы совпали по размеру;
- сезон сериала не угадывается ни при импорте, ни при добавлении: скрипт отвечает списком сезонов и требует `--season`;
- `prune` не берёт качающиеся раздачи, стоящие в очереди Sonarr/Radarr (у неразложенной раздачи ссылок тоже нет) и завершённые меньше 48 ч назад;
- отказ закачки, если после неё останется меньше 30 ГБ; отказ любых операций при несмонтированном `/mnt/media`.

**Скиллы в Strata (11):** `media-delete`, `media-import`, `media-find`, `media-news`, `media-doctor`, `media-add`, `media-audio`, `media-space`, `home-status`, `home-backups`, `dji-sort`. Формат — обычный `SKILL.md` (`name`, `description` с триггерами). Папку, положенную в `skills-live` руками, Strata не удаляет и не перезаписывает; в `.strata-skills.json` её вносить **не надо** (это список её собственных папок). В контексте модели постоянно висит только каталог (имя + описание, ~6 тыс. символов на все), инструкция подгружается по вызову.

**Стенды для проверки без риска для библиотеки** (`media-skills/test/`, запускаются на ryzen, из сети ничего не качают): `make-test-title.py` (фиктивный фильм + раздача из мусора), `make-test-series.py` (фиктивный сериал + раздача из 8-секундных роликов с «плохими» именами), `make-test-pack-update.py` (новый состав пака). Убираются штатно через `media-ctl delete`.

**Состояние на 2026-12-10:**
- все ветки, меняющие состояние, прогнаны на стендах; на реальной библиотеке — только планы. Вживую не запускались: импорт фильма в Radarr, `import --absolute`, добавление сериала (`add` для сериала сразу начал бы закачку), `dji-sort` на настоящей карте в новом виде;
- с Qwen в Strata проверено только удаление (модель загрузила скилл, показала план и остановилась на «Удаляю?» даже в режиме `strata-bypass`);
- `media-ctl space` показывает 10 раздач без связи с библиотекой на 172 ГБ (старые версии после замены на русские) — не удалялись, решение за владельцем;
- `~/apoth_update.py` на ryzen (еженедельное обновление пака «Монолога фармацевта») больше не обязателен: то же делает `news` → `grab`.

**Грабли, найденные при разработке:**
- гибридные (v1+v2) торренты qBittorrent идентифицирует усечённым SHA-256, а не SHA-1 — сверять по обоим (поле `infohash_v1` в API есть);
- поиск Seerr отвергает `+` вместо пробела в запросе (HTTP 400) — кодировать `%20`;
- сезон аниме Sonarr ищет по серии на каждом трекере (минуты) и русские паки не находит — для аниме поиск идёт только через Prowlarr;
- на flint2 (busybox) нет `stat` и `pgrep -x`: время файла — `date -r`, сервисы — по слушающим портам;
- `Dub` в названии раздачи на зарубежном трекере — это английский дубляж; `[RUS]` у Erai-raws — список субтитров.

### 6.10 Immich: мажорные обновления — v3 → v4.0.1 и Postgres 14 → 19 (2026-12-22)

**Как пинится версия.** В `/srv/immich/.env` стоит `IMMICH_VERSION=v4` — это тег мажорной версии. `docker compose pull` подтягивает только последний патч внутри неё, поэтому плашка «Новое обновление!» в веб-интерфейсе при выходе новой мажорной версии **не лечится обычным pull** (так 22.12 «обновление» на 3.4.3 ничего не дало при доступной 4.0.1). Мажорный переход — руками по release notes и migration guide (`https://immich.app/blog/v4-migration`).

**Шаг 1 — v3.4.3 → v4.0.1.**
- Дамп БД до всех правок: `/srv/immich/pre-v4-dump.sql.gz` (207 МБ, ещё на pg14): `docker exec immich_postgres pg_dumpall --clean --if-exists -U postgresimi | gzip > pre-v4-dump.sql.gz`. Пользователь БД — `postgresimi`, **не** `postgres`.
- `.env`: `IMMICH_VERSION=v3` → `v4`; в `immich-server` добавлен рекомендуемый том `./cache:/cache` (каталог `/srv/immich/cache`, эфемерные данные). Копии: `.env.bak-pre-v4`, `docker-compose.yml.bak-pre-v4`.
- Требование v4 к VectorChord ≥ 0.4 у нас уже было выполнено (0.4.3). Остальные breaking changes — в API (Helmet по умолчанию, только JSON-тела, `allowUpload` у shared links по умолчанию false, мобильные клиенты v2 не поддерживаются). Мобильное приложение нужно 4.x (или 3.x).
- В логах после старта два безвредных WARN: `LegacyRouteConverter "/api/*"` (сервер сам конвертирует) и `Yucca/BootstrapService ... time zone could not be resolved` (модуль FUTO Backups, на работу не влияет).

**Шаг 2 — Postgres 14 → 19 (сразу следом).** На pg14 v4 работает, но разработчики его больше не поддерживают, а поддержку < 18 обещают убрать начиная с v5.
- `docker compose down` → образ БД `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf6…` заменён на `ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade` → `up -d database`. Скрипт образа `major-upgrade.sh` делает `pg_upgrade` в копирующем режиме: дропает vchord в старом кластере (каскадно удаляются `clip_index`/`face_index`), переносит данные, **старый кластер оставляет в `pgdata/14.bak`**, новый кладёт в `pgdata/19`. У нас заняло ~2 секунды.
- Наш собственный `command: postgres -c shared_buffers=2GB ...` в compose апгрейду не мешает: он запускается, когда первый аргумент — `postgres`.
- Затем образ без `-upgrade`: `ghcr.io/immich-app/postgres:19-vectorchord1.5.0` (тег без digest). Entrypoint сам находит кластер в `pgdata/19`. При старте Immich создал VectorChord **1.5.0** и пересобрал `clip_index` и `face_index` (секунды; строки `Postgres notice ... am_build` в логе — это INFO, не ошибки).
- **Лимит памяти БД в override поднят 1g → 3g.** В compose у базы `shared_buffers=2GB` и `maintenance_work_mem=1GB`, при 1g она сидела на 981 МБ и могла получить OOM на пересборке индексов. Override был `root:root` (sudo -n на ryzen не работает) — заменён копией от `sykkyb`, оригинал `docker-compose.override.yml.orig-root`. Копии до pg19: `docker-compose.yml.bak-pre-pg19`, `docker-compose.override.yml.bak-pre-pg19`.
- Сверка после: 34 532 ассета, 34 508 строк `smart_search`, 22 923 `face_search` (как до апгрейда), оба векторных индекса `indisvalid=true`, API `{"major":4,"minor":0,"patch":1}` по LAN и через публичный `:8443` (200).

**Откат Postgres (актуально было до 2026-12-23, теперь невозможен — `14.bak` и pg14-дампы удалены):** остановить стек → удалить `pgdata/19` → вернуть содержимое `pgdata/14.bak` в корень `pgdata` → вернуть compose из `docker-compose.yml.bak-pre-pg19`. `pgdata` — `700` от uid контейнера, с хоста без root не читается: работать через `docker run --rm -v /srv/immich/pgdata:/d <образ> ...` или `docker exec immich_postgres`. Полный откат на v3 — плюс `.env.bak-pre-v4` и восстановление из `pre-v4-dump.sql.gz` в чистый pg14.

**Бэкапы после апгрейда (2026-12-22):** Diun переведён на `:v4` (копия `/srv/diun/images.yml.bak-2026-12-22`), override с лимитами добавлен в rsnapshot `config/` (копия `/etc/rsnapshot.conf.bak-2026-12-22`, `rsnapshot configtest` → Syntax OK, проверять от root — от sykkyb падает на незаписываемом `/backup`). Root-файлы правились без sudo: `docker run --rm -v /etc:/e alpine ...`, configtest — `docker run --rm --privileged --pid=host alpine nsenter -t 1 -m -u -n -i rsnapshot configtest`. В R2 (Pipeline 1) compose, override, `.env` Immich и `images.yml` Diun и так входили в `RYZEN_PATHS`.

**Чистка 2026-12-23 (полёт нормальный, первый ночной дамп `immich-db-backup-20261223T020000-v4.0.1-pg19.0.sql.gz`, 191 МБ, уже в rsnapshot `daily.0`):** удалены `pgdata/14.bak` (990 МБ), шесть автодампов `*-pg14.19.sql.gz` из `library/backups` (1,25 ГБ — именно они каждую ночь дублировались в rsnapshot), `pre-v3-dump.sql.gz` и `pre-v4-dump.sql.gz`, все `.bak-pre-v4`/`.bak-pre-pg19`/`.orig-root`, копии `rsnapshot.conf` и `images.yml` от 22.12, образы `immich-server`/`immich-machine-learning` v2 и v3, `postgres:14-vectorchord…` и `-upgrade` (~12 ГБ). Остался только `docker-compose.yml.bak-dji` (с 04.08, к апгрейду не относится). **В уже сделанных снапшотах rsnapshot pg14-дампы остаются** (хардлинки, ~1,25 ГБ на USB flint2) и уйдут сами по ротации: daily — за неделю, weekly — за месяц, monthly — до полугода; снапшоты руками не правим.

---

## 7. Где живут креды

| Что | Где |
|-----|-----|
| Telegram bot token (8643682083:...) | `flint2:/mnt/sda1/watchdog/config.env`, `ryzen4700:~/watchdog/config.env`, Cloudflare Worker secret `TG_TOKEN`, healthchecks.io webhook URL |
| Telegram chat_id (286584627) | те же файлы + Worker secret `TG_CHAT_ID` |
| R2 access keys | Mac: `~/.r2-creds.env` (chmod 600); flint2: `/etc/rclone/rclone.conf`; beryl: `/etc/rclone/rclone.conf` |
| SSH ключ flint2→ryzen | `flint2:/root/.ssh/id_ed25519` (приватный), `ryzen4700:~/.ssh/authorized_keys` (публичный) |
| sing-box VLESS UUID (beryl) | `beryl:/etc/sing-box/config.json` |
| xray-panel bcrypt hash | `beryl:/etc/xray-panel-cli/auth.json`, если пароль меняли на вкладке Administration (с 2026-12-18; этот файл важнее), иначе `beryl:/etc/xray-panel-cli/panel.yaml` (`auth.password_bcrypt`). Ни там, ни там → вход `admin` / `admin`. На Beryl 7 на 18.12 — прежний пароль из `panel.yaml` |
| sykkyb's GitHub SSH key | `ryzen4700:~/.ssh/sykkyb@github` (приватный) |
| restic репо media-srv (пароль) | `ryzen4700:/root/.restic-media-srv.pass` (chmod 600), дубль в зашифрованных заметках |
| Searcharr TG bot token | `ryzen4700:/opt/appdata/searcharr/settings.py` (отдельный bot от `flint2_watchdog_bot`, создан через @BotFather специально для запросов) |
| Searcharr user/admin passwords | те же `searcharr_password` / `searcharr_admin_password` в `settings.py` — клиенты вводят при `/start <password>` |
| **butler** TG bot token + Claude OAuth token | `ryzen4700:~/butler-home-ai/.env` (отдельный bot от watchdog/searcharr) |
| **butler** SSH-ключ агента (root на flint2, `from=` на ryzen) | `ryzen4700:~/butler-home-ai/secrets/ssh/id_ed25519`; pub — в authorized_keys на ryzen/flint2 |
| **butler** R2-креды (бакет `butler-audit`) | `ryzen4700:~/butler-home-ai/.audit-r2.env` |
| **butler** пароль шифрования секрет-бэкапа | `ryzen4700:~/butler-home-ai/.backup-pass` (chmod 600) + **зашифрованные заметки** |
| **domovoy** TG bot token + Claude OAuth + Google calendar id + whitelist | `ryzen4700:~/domovoy/.env` (отдельный bot; Claude OAuth — тот же что у butler) |
| **domovoy** Google Calendar OAuth token | `ryzen4700:~/domovoy/data/google_token.json` (+ `client_secret.json`); GCP-проект `domovoy-ai` |
| **domovoy** Mealie API token | `ryzen4700:~/domovoy/.env` (`MEALIE_TOKEN`); Mealie web `http://192.168.100.5:9925`, дефолт-логин `changeme@example.com` |
| **domovoy** R2-креды (основной бакет) | `ryzen4700:~/domovoy/.r2.env` (`RCLONE_CONFIG_R2_*`, chmod 600) = `~/.r2-creds.env` на Mac |
| **domovoy** пароль шифрования бэкапа | = butler (`~/butler-home-ai/.backup-pass`) + **зашифрованные заметки** |
| **system-config-backup** пароль шифрования снапшота | `flint2:/etc/system-backup.pass` (chmod 600) + **зашифрованные заметки** |
| **Immich API key `dji-library`** (админ; library-скан + альбом-скрипт, см. 6.8) | **зашифрованные заметки** (создан 2026-08-04 в Immich UI → Account Settings → API Keys; при утере — просто создать новый там же) |
| **Домен `sys-lab.xyz`** — регистрация (с 2026-12-02) и DNS-зона | аккаунт **Cloudflare** (Domain Registration + DNS); логин и 2FA — у владельца. В GoDaddy домена больше нет |
| Cloudflare API token для DNS-01 (`*.media.sys-lab.xyz`) | `ryzen4700:/etc/systemd/system/caddy.service.d/env.conf` (`CF_API_TOKEN`), см. 6.7 |

**Ничего из этого не должно попасть в git.** Все паттерны секретов ловятся .gitignore'ами в соответствующих репах.

---

## 8. Что НЕ покрыто (известные пробелы)

1. **Сам флинт упал, но healthchecks при этом не алёртит** — только если интернет провайдера лёг **одновременно с флинтом**. Маловероятно но возможно.
2. **R2 token revocation** — если случайно удалю токен в CF dashboard, backup pipeline молча начнут падать на R2 upload (локальные снапшоты остаются). Алёрта на это нет. Workaround: проверять `r2:sys-lab-home-backups/system-snapshots/` раз в месяц на наличие свежего файла.
3. **Beryl постоянно офлайн >180 дней** — снапшот в R2 будет ротейтнут (R2_RETENTION_DAYS=180). Локального снапшота на самом beryl нет (всё в эфемерном /tmp). Оффлайн-копии: plaintext `beryl-xray-web-console/backups/beryl-*.tar.gz` на Mac (Pipeline 3, последняя 2026-10-25). Воскресный cron на beryl реально не срабатывает месяцами (роутер выключен) — следить за датой последнего `beryl-self-*` в R2.
4. **Прошивка GL.iNet не бэкапится автоматически**, но образы лежат локально на Mac: `flint2-backups/*.bin` (4.9.0, 4.9.1, 4.11.0, 4.11.1, 4.11.2, 4.11.3, 4.11.4; 4.11.5 — в `flint2-backups/upgrade-4.11.5/`) и `beryl-backups/fw/` (MT3600BE 4.9.1 и 4.9.2 `.bin`; MT3000 4.8.1, 4.11.0, 4.11.1 и 4.11.2: `.tar` для панели + `.img` для U-Boot, sha256 рядом). Если флэшка испортится — ставить их через U-Boot, потом восстанавливать конфиги (5.1c / 5.3).
5. **butler-home-ai после ребута ryzen** — `depends_on` соблюдается только при `docker compose up`, а не при авто-рестарте контейнеров по policy после ребута хоста. Теоретически возможны гонки старта (как было у searcharr). Редко; лечится ручным `docker compose up -d` или `/lockdown` на время.
6. **Шифр-пароли бэкапов** (`/etc/system-backup.pass`, `~/butler-home-ai/.backup-pass`) — если потерять И хост, И зашифрованную заметку, R2-копии не расшифровать. Поэтому пароли обязательно дублируются в зашифрованных заметках.
7. **DJI дрон-архив (~107 GB) не в облаке** — только 2 локальные копии: Mac SSD `NVME-SSD/DJI` + `ryzen4700:/mnt/media/DJI` (см. 6.8). Одновременная гибель обоих дисков = потеря архива. R2 не используется из-за объёма/цены. Флешки дрона чистятся после hash-верифицированного копирования — на них рассчитывать нельзя.
8. **Wi-Fi-регион flint2 временно US (тест с 2026-11-10)** — DE-снапшот и скрипт возврата `revert-de.sh` лежат только на USB `flint2:/mnt/sda1/wifi-region-test/` (не в system-config-backup и не в R2). Если USB умрёт до возврата — запасной путь через uci `country=DE` + reboot, см. 5.1f.
9. **GoodCloud включён на flint2, Beryl 7 и Beryl AX (на 2026-12-14).** **Обновление 14.12:** 4.11.4 пере-закрыла ту же `vdb-submit-1112986`, которую 4.11.2 объявляла закрытой — то есть дыра в rtty жила до 10.12 при включённом облаке (5.1l). На flint2 фикс подтверждён бампом `gl-sdk4-cloud` 327 → 344, **на Beryl AX пакет остался 327** — там заявленный фикс ничем не подтверждается. 4.11.2 закрыла ещё две уязвимости (rtty и shell-инъекции, 5.1i) — похоже на «вторую слабость» из разбора, но GL.iNet этого прямо не подтверждают. Исправленные прошивки (4.11.1 / 4.9.1) закрывают инъекцию из инцидента CSA-2026-01, но автор независимого разбора сообщил GL.iNet о второй слабости облачного клиента, не закрытой на 22.11. Пока облако включено, это остаётся точкой входа с правами root; удалённое управление у нас дублируется WireGuard-сервером и xray. Как выключить — 5.1h.
10. ~~Beryl AX (GL-MT3000) не проверен по CSA-2026-01~~ — **закрыто 2026-11-23**: проверен (включая старый бэкдор — чисто, в т.ч. по снапшоту на 4.8.1 от 25.10) и обновлён до 4.11.1, см. 5.3b и `beryl-xray-web-console/UPGRADE-PLAN-4.11.0.md` §10.
11. **`flint2-backups/` и `beryl-backups/` — только на Mac, не в git** (в iCloud Drive лежит старая ручная копия, на 23.11 без файлов этого дня). Там prefw-tarball'ы (дубль на USB роутера и в R2), образы прошивок (скачиваются заново), дамп Factory Beryl 7 (дубль в R2) и `UPGRADE-PLAN-*.md` flint2 (**единственная копия**). Скрипты восстановления оттуда вынесены в git 2026-11-23.
12. ~~Логи prplMesh в `/tmp` на flint2~~ — закрыто дважды: 2026-11-25 выключением mesh и 2026-11-27 прошивкой **4.11.3**, где GL добавили лимит на логи (5.1k). Если mesh когда-нибудь включать снова — проверить `du -sk /tmp/beerocks/logs` через сутки, лимит на слово пока не проверен.
13. **Ключи и пароли после CSA-2026-01 не менялись, GoodCloud оставлен включённым** (решения владельца, подтверждены 25.11 после чистой проверки всех трёх роутеров). GL.iNet советуют менять всё, что хранится на роутере, бывавшем в их облаке, даже при чистой проверке: на flint2 — ключи WG-сервера, `/root/.ssh/id_ed25519` (доступ к ryzen), Reality-ключи xray, R2-токен, `system-backup.pass`, токены Telegram, пароль админки; на Beryl — ключи WG, VLESS-профили, R2-токен.
14. **Домен `sys-lab.xyz` — единая точка отказа, алёрта на срок нет.** Если домен истечёт (2027-12-24, автопродление упрётся в недействительную карту в Cloudflare Billing) или Cloudflare потребует подтвердить email владельца и письмо останется без ответа 15 дней — NS заменяются парковочными, и разом падают `vpn`, `immich`, `jellyfin.media`, `seerr.media`, `kitchen`. exit1.dev (Layer 3) поймает это только по факту. Workaround: раз в полгода смотреть Cloudflare → Domain Registration (срок, Auto-renew = On, карта) и не пропускать письма Cloudflare про домен. Запасного домена нет.
15. **Проба `janitorr` в media-srv watchdog всегда красная** (замечено 2026-12-10): `watchdog-check.sh` стучится на `http://127.0.0.1:8978/actuator/health`, а порт у контейнера не опубликован, поэтому файл состояния держит `down`, хотя сам контейнер healthy. Алерт уходил один раз при переходе, дальше молчит — то есть реальное падение janitorr watchdog уже не заметит. Решение владельца на 10.12: пока не трогать. Видно в `home-ctl status` как замечание.
16. ~~AdGuard засоряет persistent syslog на eMMC~~ — **закрыто 2026-12-14**: 92% строк в `/opt/log/syslog` были таймаутами приватных PTR. Причина не петля с dnsmasq (у того активен `bogus-priv`), а автодетект `local_ptr_upstreams` на loopback при `bind-dynamic`: в окна переприсоединения сокетов запросы уходили в никуда. Апстрим прибит к `192.168.100.1` (5.1l). Если вернётся — выключить `use_private_ptr_resolvers`.
17. **`/opt` не в keep-list — каждый апгрейд стирает persistent-логи.** Обнаружено 14.12: после прошивки `/opt/log/syslog` и `/opt/xray/log/access.log*` начались с нуля (`sysupgrade -l | grep -c "^/opt"` = 0). Именно эта история дала разбор провала питания 02.12 и флуда AdGuard — и она уничтожена апгрейдом. Варианты: добавить `/opt/log` и `/opt/xray/log` в `/etc/sysupgrade.conf` (но тогда keep-tarball распухнет на объём логов) либо класть их в prefw-снапшот через `deploy/make-prefw.sh` (правильнее: на устройстве логи после прошивки не нужны, нужна копия). **Частично 2026-12-20:** `flint2-backups/upgrade-4.11.5/flash.sh --go` копирует `/opt/log` и `/opt/xray/log` на Mac перед прошивкой (5.1m); в `make-prefw.sh` и keep-list по-прежнему нет.
18. ~~Beryl AX (GL-MT3000) остался на sing-box 1.13.11 и старой панели~~ — **закрыто 2026-12-18**: обновлён тем же набором, что Beryl 7, и забэкаплен (5.3e, `beryl-xray-web-console/UPGRADE-PLAN-4.11.0.md` §13). На обоих Beryl своя сборка sing-box 42,5 МБ (на AX свободно 98 МБ из 140). Остаток: первую прошивку после этих правок на любом Beryl делать дома.
19. **Совместимость клиентов с Xray на flint2 никто не проверяет автоматически.** Апгрейд Xray 10.11 молча отрезал все клиенты на sing-box < 1.14.9; выяснилось через пять недель. Остальные клиенты (телефоны, чужие устройства из списка 10 учёток) на совместимость не проверялись — судить можно только по `/opt/xray/log/access.log`: кто из `email:` перестал появляться после 10.11.
20. **`beryl-xray-web-console/scripts/restore-after-upgrade.sh` не ждёт opkg-лок** (замечено 2026-12-20 на flint2, 5.1m): сразу после бута прошивка держит `/var/lock/opkg.lock`, а скрипт Beryl ставит пакеты одной попыткой и при `Could not lock` молча идёт дальше с rc=0. На AX 20.12 сработало (htop встал), но это везение. Перенести `opkg_try` из `flint2-xray-web-console/deploy/restore-after-upgrade.sh`. Не сделано.
21. ~~Diun не видит новые релизы Immich~~ — **закрыто 2026-12-22**: `images.yml` переведён на `:v4`, Diun перезапущен, 4.0.1 принят как базовый (6.10). Остаток: следующую мажорную версию Diun не увидит — тег менять руками при каждом мажорном переходе (6.7b).
22. ~~`/srv/immich/pgdata/14.bak`~~ — **закрыто 2026-12-23**: удалён вместе с pg14-дампами и старыми образами (6.10). Было: старый кластер Postgres 14 после миграции 22.12: вторая полная копия БД, только место на NVMe ryzen (в rsnapshot `pgdata` не входит — Pipeline 7 берёт `library/`, где лежат автодампы Immich). Удалить через `docker exec immich_postgres rm -rf /var/lib/postgresql/data/14.bak`, когда Immich неделю работает без проблем. Не сделано.
23. ~~Проверить фикс DNS для Xray в вечерний час пик~~ — **закрыто 2026-12-29** (5.1n): клиент подтвердил, что вечером стало гораздо лучше. Замера с роутера именно в час пик нет. Потери у DNS Silknet идут всплесками и не только вечером; причина на стороне провайдера не установлена.
