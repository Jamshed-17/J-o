#linux #bank 
Полная инструкция по запуску KVM-хоста OLVM внутри VirtualBox на Windows с гибридным процессором (Intel Core Ultra). Проблема решалась на двух уровнях: сначала нужно было вернуть VirtualBox прямой доступ к аппаратной виртуализации (`vmx`, `nx`, `/dev/kvm`), а затем обойти строгую проверку флага `model_Nehalem`, которую `libvirt` не выставляет внутри VirtualBox даже при рабочем KVM.

## 1. Подготовка хоста Windows (отключение «зелёной черепахи» / NEM)

Без этого шага Windows перехватывает виртуализацию через VBS/Hyper-V, и VirtualBox не может корректно пробрасывать флаги процессора.

1. **Отключите «Целостность памяти»:** откройте **Безопасность Windows → Безопасность устройства → Сведения об изоляции ядра** и выключите **Целостность памяти (Memory Integrity)**.
2. **Отключите компоненты виртуализации Windows:** нажмите `Win + R`, введите `appwiz.cpl` → **Включение или отключение компонентов Windows** и снимите галочки со всех следующих пунктов (если они отмечены):
    - Hyper-V
    - Платформа виртуальной машины (Virtual Machine Platform)
    - Платформа низкоуровневой оболочки Windows (Windows Hypervisor Platform)
    - Песочница Windows (Windows Sandbox)

3. **Отключите автозапуск гипервизора Microsoft** в командной строке (`cmd`), запущенной **от имени администратора**:
```shell
bcdedit /set hypervisorlaunchtype off
```

4. **Полностью перезагрузите ПК.**
_Проверка:_ при запуске любой ВМ в VirtualBox в правом нижнем углу окна отображается **синий значок процессора с буквой `V`**, а не зелёная черепаха.


## 2. Настройка ВМ KVM-хоста в Oracle VirtualBox
Все изменения выполняются на **полностью выключенной** виртуальной машине хоста.

1. **Откройте `cmd` без прав администратора** (под той же учётной записью Windows, под которой создана ВМ — иначе `VBoxManage` не увидит список машин) и перейдите в папку VirtualBox:
```shell
cd "C:\Program Files\Oracle\VirtualBox"
VBoxManage list vms
```
> _Проверка:_ в консоли выведется точное имя ВМ в кавычках (оно может отличаться от hostname внутри Linux).

2. **Задайте профиль процессора и включите аппаратные флаги** (подставьте точное имя ВМ из предыдущего шага):
```shell
VBoxManage modifyvm "ТОЧНОЕ_ИМЯ_ВМ" --cpu-profile "Intel Core i7-6700K"
VBoxManage modifyvm "ТОЧНОЕ_ИМЯ_ВМ" --pae on
VBoxManage modifyvm "ТОЧНОЕ_ИМЯ_ВМ" --nested-hw-virt on
```
>_Проверка:_ каждая команда завершается без вывода ошибок.

3. **Проверьте параметры в графическом интерфейсе VirtualBox** (Настройки ВМ → **Система**):
    - **Материнская плата:** память от 6 ГБ (у вас 6044 МБ), чипсет `PIIX3`, включены `I/O APIC` и `Часы в системе UTC`, `UEFI` отключён (для ОС в Legacy BIOS).
    - **Процессор:** отмечены галочки **Включить PAE/NX** и **Включить Nested VT-x/AMD-V**.
    - **Ускорение:** интерфейс паравиртуализации — **Нет (None)**; галочка **Включить Nested Paging** — обязательно включена.
>_Проверка:_ ВМ запускается, в правом нижнем углу окна горит синяя иконка `V`.

## 3. Проверка KVM и сети на хосте Oracle Linux (`kvm-host-02`)

Подключитесь по SSH к хосту под `root` и убедитесь, что гостевая ОС и агент VDSM видят аппаратную виртуализацию.

1. **Проверьте флаги CPU, устройство KVM и модули ядра:**
```bash
egrep -o "vmx|nx" /proc/cpuinfo | sort -u
ls -l /dev/kvm && lsmod | grep kvm
```
>_Проверка:_ вывод `egrep` содержит `nx` и `vmx`, устройство `/dev/kvm` существует с правами `crw-rw-rw- 1 root kvm`, а `lsmod` показывает загруженные `kvm` и `kvm_intel`.

2. **Проверьте, что именно VDSM передаёт в OLVM Engine:**
```sh
vdsm-client Host getCapabilities | grep -E "cpuFlags|cpuModel|kvmEnabled"
```
>_Проверка:_ `"kvmEnabled": "true"`, `"cpuModel"` показывает `Intel(R) Core(TM) i7-6700K`, а в `cpuFlags` присутствуют `vmx`, `nx`, `ept` (флагов вида `model_*` при этом не будет — это ожидаемо).

3. **Убедитесь, что у моста управления `ovirtmgmt` есть маршрут по умолчанию** (чтобы не было предупреждения `Host has no default route`):
```sh
ip route show
```
>_Проверка:_ в выводе есть строка `default via IP_шлюза dev ovirtmgmt`. Если её нет — задайте Gateway через `nmtui` или в веб-интерфейсе OLVM (**Hosts → Network Interfaces → Setup Host Networks**).


## 4. Добавление кастомного профиля CPU на OLVM Engine (PostgreSQL)

Поскольку VDSM видит `vmx`, `nx` и `kvmEnabled: true`, но не выдаёт метку `model_Nehalem`, нужно добавить в базу Engine собственный профиль CPU, который проверяет только `vmx,nx`.

1. **Подключитесь по SSH к ВМ OLVM Engine и перейдите в `root`:**
```sh
su -
```
(Нельзя запускать `su - postgres` от обычного пользователя `engine` — система запросит пароль самого пользователя `postgres`, который не задан, и вернёт `su: Authentication failure`.) 
>_Проверка:_ приглашение командной строки изменилось на `[root@engine ~]#`.

2. **Посмотрите доступные версии `ServerCPUList` в базе данных:**
```sh
su - postgres -c "psql -d engine -c \"SELECT version FROM vdc_options WHERE option_name = 'ServerCPUList' ORDER BY version;\""
```
>_Проверка:_ в списке отобразится диапазон версий (в вашем случае от `4.2` до `4.6`). Править нужно именно ту версию, которая совпадает со столбцом **Compatibility Version** вашего кластера `Default` в веб-интерфейсе (самую новую — `4.6`).

3. **Сделайте резервную копию текущей таблицы профилей CPU:**
```sh
su - postgres -c "psql -d engine -t -A -c \"SELECT version, option_value FROM vdc_options WHERE option_name = 'ServerCPUList';\"" > /root/server_cpu_list.bak
```
>_Проверка:_ команда `wc -l /root/server_cpu_list.bak` возвращает число строк больше нуля.

4. **Добавьте профиль `VirtualBox KVM` в строку для версии `4.6`:**
```sh
su - postgres -c "psql -d engine -c \"UPDATE vdc_options SET option_value = '1:VirtualBox KVM:vmx,nx:qemu64:x86_64; ' || option_value WHERE option_name = 'ServerCPUList' AND version = '4.6';\""
```
>_Проверка:_ PostgreSQL возвращает `UPDATE 1`. Если вернуло `UPDATE 0` — версия в условии `AND version = '...'` не совпала со строкой в базе.

5. **Перезапустите службу OLVM Engine**, чтобы она перечитала обновлённый список процессоров:
```sh
systemctl restart ovirt-engine
```
>_Проверка:_ через 30–60 секунд веб-интерфейс снова открывается, а `systemctl is-active ovirt-engine` выводит `active`.

## 5. Настройка кластера и активация хоста в веб-интерфейсе OLVM

1. Откройте **Compute → Clusters**, выберите кластер `Default` и нажмите **Edit**.
2. В поле **CPU Type** выберите добавленный профиль **`VirtualBox KVM`** и нажмите **OK**.
3. Перейдите в **Compute → Hosts**, выберите хост и выполните:
    - **Management → Maintenance** (дождитесь перехода в режим обслуживания).
    - **Management → Activate**.
>_Проверка:_ ошибка несовместимости CPU исчезает, и статус хоста меняется на зелёный **Up**.

## Памятка по нюансам и частым ловушкам

| **Ситуация / Ошибка**                              | **Причина и решение**                                                                                                                                                                                                  |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `VBOX_E_OBJECT_NOT_FOUND` в `VBoxManage`           | Запущен `cmd` от администратора или указан Linux hostname вместо имени ВМ из `VBoxManage list vms`.                                                                                                                    |
| `su: Authentication failure` на Engine             | `su - postgres` вызван от пользователя `engine`, а не от `root`. Сначала выполнить `su -` (или `sudo -i`).                                                                                                             |
| `UPDATE 0` в PostgreSQL                            | В `AND version = '...'` указана версия, которой нет в `vdc_options`. Всегда сверять с **Compatibility Version** кластера (`4.6`).                                                                                      |
| `virsh -r domcapabilities` → `operation forbidden` | `libvirt` запрещает `domcapabilities` в режиме read-only. Для полного доступа к `virsh` логин — `vdsm@ovirt`, пароль лежит в `/etc/pki/vdsm/keys/libvirt_password` (обычно `shibboleth`).                              |
| `Host has disabled power management`               | Стандартное предупреждение для лабораторного стенда без аппаратного IPMI/iLO/iDRAC. На работу хоста и запуск ВМ не влияет.                                                                                             |
| Запасной вариант (если когда-то не будет VT-x)     | На хосте: `dnf install -y vdsm-hook-faqemu`, добавить `fake_kvm_support = true` в секцию `[vars]` файла `/etc/vdsm/vdsm.conf` и выполнить `systemctl restart vdsmd` (включит программную эмуляцию QEMU без правки БД). |
