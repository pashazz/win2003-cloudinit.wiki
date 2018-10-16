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

# Просмотр интернета

Просмотр интернета не работает из-за того, что IE не поддерживает протоколы шифрования. Решение: установить другой браузер

# Общие папки
Использовать QEMU Samba. Отредактировать конфиг файл VM вручную через `virsh edit <vmname>`, дополнив блок `<domain type=kvm`>:
```xml
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
    ...
    <qemu:commandline>
        <qemu:arg value='-net'/>
        <qemu:arg value='user,smb=/path/to/shared/directory'/>
    </qemu:commandline>
</domain>
```

### Исправление ошибки `Could not create samba server dir`

Отредактировать `/etc/apparmor.d/abstractions/libvirt-qemu`

после
```
deny /tmp/{,**} r,
```
добавить
```
owner /tmp/qemu-smb.*/ rw,
owner /tmp/qemu-smb.*/* rw,
```
