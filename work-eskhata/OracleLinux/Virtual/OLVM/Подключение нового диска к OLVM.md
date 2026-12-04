#linux #bank 
Как подключить новый физический/виртуальный диск к стенду OLVM, подготовить его с правами `vdsm:kvm` (`36:36`), опубликовать по NFS и добавить как рабочий **Data Storage Domain** в веб-портале OLVM с последующей проверкой на реальном диске ВМ.


> [!attention] Осторожно с выбором блочного устройства
> Команда mkfs.xfs полностью стирает файловую систему на указанном диске. Всегда проверяйте имя устройства через lsblk и blkid, чтобы не затереть системный диск (sda) или уже используемый диск с данными (sdb).


### Этап 1. Подготовка диска и файловой системы на сервере `engine`

**1.Определите имя нового диска и проверьте его состояние:

Выполните в терминале на `engine` команды `lsblk` и `sudo blkid`. Найдите новый неиспользуемый диск (например, `/dev/sdc`) и убедитесь, что он не смонтирован и не содержит нужных разделов.

_Verification:_ Команда `lsblk` показывает целевой диск (например, `sdc`) без точки монтирования в столбце `MOUNTPOINT`.

**2.Создайте файловую систему XFS и точку монтирования:

Отформатируйте диск в XFS и создайте каталог для монтирования (например, `/exports/disk2`):

`sudo mkfs.xfs -f /dev/sdc`

`sudo mkdir -p /exports/disk2`

_Verification:_ Команда `sudo blkid /dev/sdc` выводит `TYPE="xfs"` и `UUID=...`, а `ls -ld /exports/disk2` показывает существующий каталог.

**3.Настройте постоянное монтирование через /etc/fstab и проверьте его:**

Добавьте запись по `UUID` в `/etc/fstab`, обновите конфигурацию `systemd` и смонтируйте диск:

`echo "UUID=$(sudo blkid -s UUID -o value /dev/sdc) /exports/disk2 xfs defaults 0 0" | sudo tee -a /etc/fstab`

`sudo systemctl daemon-reload`

`sudo mount -a`

_Verification:_ Команда `df -h /exports/disk2` показывает смонтированную файловую систему `xfs` на `/exports/disk2` с полным объёмом диска.

### Этап 2. Права доступа (`vdsm:kvm`), NFS-экспорт и файрвол

**1.Назначьте владельца 36:36 (vdsm:kvm) и права на каталог:**

В OLVM процессы гипервизора и VDSM обращаются к каталогам хранилища от имени пользователя и группы с ID `36` (`vdsm:kvm`). Задайте владельца и права:

`sudo chown -R 36:36 /exports/disk2`

`sudo chmod 0755 /exports/disk2`

_Verification:_ Команда `ls -ld /exports/disk2` выводит `36` (или `vdsm`) в качестве владельца и группы.

**2.Добавьте экспорт в /etc/exports и примените настройки:**

Откройте `/etc/exports` в `vi` и добавьте отдельную строку для нового каталога (при необходимости ограничьте подсеть вместо `*`, например `192.168.1.0/24`):

`/exports/disk2 *(rw,sync,no_subtree_check,anonuid=36,anongid=36,all_squash)`

Примените таблицу экспортов и убедитесь, что служба NFS запущена:

`sudo systemctl enable --now nfs-server`

`sudo exportfs -ra`

`sudo exportfs -v`

_Verification:_ В выводе `sudo exportfs -v` присутствует строка `/exports/disk2` с параметрами `anonuid=36,anongid=36,all_squash`.

**3.Проверьте доступность экспорта с хоста OLVM:**

На хосте гипервизора OLVM (где крутится `vdsm`) проверьте видимость экспорта и при необходимости откройте `nfs`, `rpc-bind` и `mountd` в `firewalld` на сервере `engine`:

`showmount -e <IP_или_FQDN_engine>`

Если `showmount` не отвечает из-за файрвола на `engine`, выполните на `engine`:

`sudo firewall-cmd --add-service={nfs,rpc-bind,mountd} --permanent && sudo firewall-cmd --reload`

_Verification:_ Команда `showmount -e <IP_или_FQDN_engine>` с хоста OLVM выводит `/exports/disk2` без таймаутов и ошибок `RPC`.

### Этап 3. Подключение Storage Domain в OLVM и контрольный тест

**1.Создайте новый NFS Data Domain в веб-портале OLVM:**

Зайдите в административный портал OLVM → **Storage → Domains → New Domain** и заполните параметры:

- **Name:** например `nfs_disk2`
    
- **Domain Function:** `Data`
    
- **Storage Type:** `NFS`
    
- **Data Center:** выберите нужный Data Center
    
- **Host to Use:** выберите активный хост кластера (`Up`)
    
- **Export Path:** `<IP_или_FQDN_engine>:/exports/disk2`
    
    Нажмите **OK** и дождитесь завершения задачи.
    
    _Verification:_ В списке **Storage → Domains** новый домен `nfs_disk2` перешёл из статуса _Locked_ в _Active_, а в **Total Space** отображается размер `/dev/sdc`.
    

**2.Создайте тестовый диск ВМ в новом домене и проверьте работу:**

Перейдите в **Compute → Virtual Machines**, выберите тестовую ВМ → **Disks → New** (либо создайте новую ВМ), выберите **Storage Domain: nfs_disk2**, задайте небольшой размер (например, `2G`) и формат (`QCOW2` или `RAW`). Подключите/загрузите ВМ и убедитесь, что диск виден в гостевой ОС (`lsblk`).

_Verification:_ Диск имеет статус _OK_ в портале OLVM, виден в гостевой ОС, а на `engine` в `/exports/disk2` появилась структура каталогов домена (`<UUID_домена>/images/...`).