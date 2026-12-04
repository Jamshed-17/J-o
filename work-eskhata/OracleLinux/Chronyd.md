#linux #bank 

В **Oracle Linux 8 (OL8)** и других дистрибутивах семейства RHEL за синхронизацию времени по NTP отвечает демон **`chronyd`**, а за часовой пояс — утилита **`timedatectl`** (`systemd-timedated`). Важно не путать эти две вещи: `chronyd` выставляет точное время в UTC/системных часах по эталонным серверам, а часовой пояс определяет, в каком смещении это время отображается для пользователя и логов.

## Как правильно работать с `chronyd` и настроить часовой пояс.
**1.Проверьте текущее время, часовой пояс и статус chronyd:**
Выполните `timedatectl status` и `chronyc tracking`. Посмотрите текущий `Time zone`, состояние `System clock synchronized` и параметры синхронизации `chronyd`.
_Verification:_ Команда `timedatectl status` выводит часовой пояс, а `chronyc tracking` показывает активный источник времени (без `Not synchronised`).

**2.Настройте часовой пояс через timedatectl:**
Посмотрите список доступных зон (`timedatectl list-timezones | grep -i <город_или_регион>`, например `Asia/Yekaterinburg` или `Asia/Dushanbe`) и примените нужную:
`sudo timedatectl set-timezone <Zone/SubZone>`
_Verification:_ Команда `timedatectl show --property=Timezone --value` (или `timedatectl status`) возвращает заданный часовой пояс.

**3.Проверьте и при необходимости поправьте конфигурацию chronyd (/etc/chrony.conf):**
Откройте `/etc/chrony.conf` в `vi` и убедитесь, что прописаны рабочие NTP-серверы (`pool` или `server`, например `pool pool.ntp.org iburst`) и строка `makestep 1.0 3` (позволяет быстро «перепрыгнуть» на верное время при большом расхождении на старте). При изменении конфига перезапустите службу: `sudo systemctl restart chronyd`.
_Verification:_ Команда `chronyc sources -v` показывает источники (`^*` — выбранный эталонный источник, reach не равен `0`).

**4.Диагностируйте проблемы синхронизации и конфликты ВМ:**
Если `chronyc tracking` показывает сбой синхронизации или `chronyc sources` имеет `Reach` равный `0`: проверьте доступность UDP-порта `123` до NTP-серверов, убедитесь, что не запущено несколько конфликтующих экземпляров/демонов времени, а на виртуальной машине (VirtualBox / OLVM / KVM) проверьте синхронизацию времени гипервизора и гостевой ОС (`chronyc makestep` при необходимости принудительно подтянет время).
_Verification:_ В выводе `chronyc tracking` обновляется `Last offset`, а `timedatectl status` показывает `System clock synchronized: yes`.

> **Примечание:** Само ядро Linux и `chronyd` работают в UTC, а смещение часового пояса применяет пространство пользователя/библиотека `tzdata` на основе `/etc/localtime`. Если в виртуальной машине время сильно уплыло после сна/паузы или миграции, `chronyd` может плавно подтягивать его слишком медленно — в таких случаях помогает `makestep` в `/etc/chrony.conf` или разовый `sudo chronyc makestep`.