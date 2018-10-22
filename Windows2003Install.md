# Образы установки
[Disk1](http://download.microsoft.com/download%2FF%2F9%2FD%2FF9DA93F8-2814-4B9B-A6A1-EA9B6B7E8BD6%2FX13-05825.img)
[Disk2](http://download.microsoft.com/download%2ff%2f9%2fd%2ff9da93f8-2814-4b9b-a6a1-ea9b6b7e8bd6%2fx13-05774.img)
Сохранить как ISO

# Создание диска
```
qemu-img create -f qcow2 ws2003.qcow2 15G
```

# Драйверы Virtio

[Floppy AMD64](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win_amd64.vfd)

Windows2003 понимает только Floppy на этапе установки как источник драйверов

# Командная строка установки (ч-з virt-manager)
```
virt-install --connect qemu:///system --name ws2003 --ram 2048 --vcpus 2 --network network=default,model=virtio --disk path=ws2003.qcow2,format=qcow2,device=disk,bus=virtio --cdrom disk1.iso --disk path=virtio-win.iso,device=cdrom --vnc --os-type windows --os-variant win2k3
```

# Порядок установки
1. После запуска virt-install произвести установку Windows, указав драйверы для жесткого диска на присоединенной дискете.

2. Подключить ISO-образ диска [virtio-win](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

3. Установить все драйвера устройств с диска

4. Установить [Cloudbase Init](https://cloudbase.it/cloudbase-init/)

4. Скопировать sysprep из этого репозитория в `C:\sysprep`

5. Скопировать драйверы `netkvm` и `balloon` с диска virtio-win в `C:\Drivers`

6. Запустить Sysprep, отметить галочку "Detect non-plug and play hardware", убедиться, что другие не отмечены,  нажать Factory.

7. После перезагрузки системы и повторного запуска Sysprep снова установить драйвера устройств, которые были заново обнаружены. После чего снова отметить галочку "Detect non-plug and play hardware", убедиться, что другие не отмечены,  нажать Reseal.

8. Перенести получившийся образ жесткого диска в облако. При установке в облаке, если установщик запрашивает путь к файлам драйверов "RedHat NetKVM" и "RedHat Balloon", указать соответствующие inf-файлы из папки C:\Drivers, см. шаг 5
