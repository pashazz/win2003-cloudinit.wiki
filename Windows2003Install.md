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
