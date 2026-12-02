# LVM
 
Научиться управлять LVM томами и знать как правильно разбить диск под файловую структуру

## Содержание
- [Подготовка](#подготовка)
- [Уменьшаем том под /](#уменьшаем-том-под-)
- [Выделяем в зеркале том под /var](#выделяем-в-зеркале-том-под-var)
- [Выделяем отдельный том под /home](#выделяем-отдельный-том-под-home)
- [Прописываем монтирование в fstab](#прописываем-монтирование-в-fstab)
- [Восстановление со снапшота](#восстановление-со-снапшота)
- [Структура проекта](#структура-проекта)

## Подготовка
Запускаем ВМ с установленной Ubuntu24 с LVM и несколькими подключенными виртуальными дисками.

Подключаемся к терминалу любым удобным способом.

## Уменьшаем том под / 

   Уменьшать том, в котором установлена ОС лучше всего в два этапа. На первом этапе под систему создается новый том, на который копируются все файлы с сохранением прав и зависимостей. На втором этапе уменьшается первоначальный том и все данные копируются обратно так же с сохранением прав и зависимостей.


1. Оценим размер системного тома и занимаемое системой место
   bash:
   ```bash
   lsblk
   ```
   результат:
   ```text
   NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
   sda                         8:0    0  9.9G  0 disk 
   ├─sda1                      8:1    0    1M  0 part 
   ├─sda2                      8:2    0  1.8G  0 part /boot
   └─sda3                      8:3    0  8.2G  0 part 
     └─ubuntu--vg-ubuntu--lv 252:0    0  8.2G  0 lvm  /
   sdb                         8:16   0   10G  0 disk 
   sdc                         8:32   0    2G  0 disk 
   sdd                         8:48   0    1G  0 disk 
   sde                         8:64   0    1G  0 disk 
   ```
   
   bash:
   ```bash
   df -h /
   ```
   результат:
    
   		Filesystem                         Size  Used Avail Use% Mounted on
   		/dev/mapper/ubuntu--vg-ubuntu--lv  8.0G  3.8G  3.8G  50% /
   
   
   
2. Создаем временный том для /

   bash:
   ```bash
   pvcreate /dev/sdb
   ```
         Physical volume "/dev/sdb" successfully created.

   bash:
   ```bash
   vgcreate vg_root /dev/sdb
   ```

         Volume group "vg_root" successfully created
   
   bash:
   ```bash
   lvcreate -n lv_root -l +100%FREE /dev/vg_root
   ```
        Logical volume "lv_root" created.

	Смотрим результат:

	bash:
	```bash
	lvs
	```
	
		LV        VG        Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  		ubuntu-lv ubuntu-vg -wi-ao----  <8.19g
  		lv_root   vg_root   -wi-a----- <10.00g


4. Создаем файловую систему на новом томе

   bash:   
   ```bash
   mkfs.ext4 /dev/vg_root/lv_root
   ```

   ```
     mke2fs 1.47.0 (5-Feb-2023)
   Creating filesystem with 2620416 4k blocks and 655360 inodes
   Filesystem UUID: 459f4f51-0a0e-42c9-b08e-0390aef22fe4
   Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632
   
   Allocating group tables: done                            
   Writing inode tables: done                            
   Creating journal (16384 blocks): done
   Writing superblocks and filesystem accounting information: done 
   ```

5. монтируем ее
   
   bash:
   ```bash
   mount /dev/vg_root/lv_root /mnt
   ```
   bash:
   ```bash
    df -h
   ```
   
		Filesystem                         Size  Used Avail Use% Mounted on
		tmpfs                              197M  764K  197M   1% /run
		/dev/mapper/ubuntu--vg-ubuntu--lv  8.0G  3.8G  3.8G  50% /
		tmpfs                              984M     0  984M   0% /dev/shm
		tmpfs                              5.0M     0  5.0M   0% /run/lock
		/dev/sda2                          1.7G  104M  1.5G   7% /boot
		tmpfs                              197M   12K  197M   1% /run/user/1000
		/dev/mapper/vg_root-lv_root        9.8G   24K  9.3G   1% /mnt


6. Копируем все данные с / раздела в /mnt 

   bash:
   ```bash
   rsync -axHAX / /mnt/
   ```

   Флаг -a совершает рекурсивное копирование, сохранение симлинков, прав доступа, времени модификации, владельца, группы и специальных файлов

   Флаг -x пропускает смонтированные разделы внутри исходного каталога (например, /proc, /sys, /dev, /mnt или отдельные разделы /home, /boot), если они лежат на других ФС.

   Флаг -H сохраняет жёсткие ссылки (hard links), связывая соответствующие файлы на стороне назначения вместо дублирования данных

   Флаг -A сохраняет списки контроля доступа (ACL), если целевая ФС и сборка rsync их поддерживают

   Флаг -X сохраняет расширенные атрибуты файлов

7. Проверяем

   bash:
   ```bash
   ls /mnt/
   ```
 
		bin                cdrom  home               lib64       mnt   root  sbin.usr-is-merged  swap.img  usr
		bin.usr-is-merged  dev    lib                lost+found  opt   run   snap                sys       var
		boot               etc    lib.usr-is-merged  media       proc  sbin  srv                 tmp


8. Конфигурируем grub, чтобы при перезагрузке перейти в новый /
   
   Сымитируем текущий root, сделаем в него chroot и обновим grub:

   bash:
   ```bash
   for i in /proc/ /sys/ /dev/ /run/ /boot/; do mount --bind $i /mnt/$i; done
   ```

   bash:
   ```bash
   chroot /mnt/
   ```

   bash:
   ```bash
   grub-mkconfig -o /boot/grub/grub.cfg
   ```

		Sourcing file `/etc/default/grub'
		Generating grub configuration file ...
		Found linux image: /boot/vmlinuz-6.8.0-151-generic
		Found initrd image: /boot/initrd.img-6.8.0-151-generic
		Warning: os-prober will not be executed to detect other bootable partitions.
		Systems on them will not be added to the GRUB boot configuration.
		Check GRUB_DISABLE_OS_PROBER documentation entry.
		Adding boot menu entry for UEFI Firmware Settings ...
		done


9. Обновляем образ initrd

   bash:
   ```bash
   update-initramfs -u
   ```
   и перезагружаемся

   
 
10. После перезагрузки смотрим на диски

   bash:
   ```bash
   lsblk
   ```

      NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
      sda                         8:0    0  9.9G  0 disk 
      ├─sda1                      8:1    0    1M  0 part 
      ├─sda2                      8:2    0  1.8G  0 part /boot
      └─sda3                      8:3    0  8.2G  0 part 
        └─ubuntu--vg-ubuntu--lv 252:1    0  8.2G  0 lvm  
      sdb                         8:16   0   10G  0 disk 
      └─vg_root-lv_root         252:0    0   10G  0 lvm  /


   Теперь, когда скопированный рут находится на sdb, можно уменьшить старый LV путем удаления и создания заново, с нужным нам размером

   bash:
   ```bash
   lvremove /dev/ubuntu-vg/ubuntu-lv 
   ```

      Do you really want to remove and DISCARD active logical volume ubuntu-vg/ubuntu-lv? [y/n]:
        
   Соглашаемся: `y`
        
      Logical volume "ubuntu-lv" successfully removed.


   Теперь он будет 6 GB
   
   bash:
   ```bash
   lvcreate -n ubuntu-vg/ubuntu-lv -L 6G /dev/ubuntu-vg
   ```

      WARNING: ext4 signature detected on /dev/ubuntu-vg/ubuntu-lv at offset 1080. Wipe it? [y/n]:

   Соглашаемся: `y`
  
     Wiping ext4 signature on /dev/ubuntu-vg/ubuntu-lv.
     Logical volume "ubuntu-lv" created.


   bash:
   ```bash
   mkfs.ext4 /dev/ubuntu-vg/ubuntu-lv
   ```

      mke2fs 1.47.0 (5-Feb-2023)
      Creating filesystem with 1572864 4k blocks and 393216 inodes
      Filesystem UUID: d28bf100-8ed3-4dc6-bbf5-e62b2ae9e2b8
      Superblock backups stored on blocks: 
	      32768, 98304, 163840, 229376, 294912, 819200, 884736
      
      Allocating group tables: done                            
      Writing inode tables: done                            
      Creating journal (16384 blocks): done
      Writing superblocks and filesystem accounting information: done 


   bash:
   ```bash
   mount /dev/ubuntu-vg/ubuntu-lv /mnt
   ```

   bash:
   ```bash
   rsync -axHAX / /mnt/
   ```


   Снова cконфигурируем grub.
   
   bash:
   ```bash
   for i in /proc/ /sys/ /dev/ /run/ /boot/; do mount --bind $i /mnt/$i; done
   chroot /mnt/
   grub-mkconfig -o /boot/grub/grub.cfg
   update-initramfs -u
   ```

		update-initramfs: Generating /boot/initrd.img-6.8.0-151-generic
		W: Couldn't identify type of root file system for fsck hook


## Выделяем в зеркале том под /var

1. Создадим зеркало на дисках sdd и sde

   bash:
   ```bash
   pvcreate /dev/sdd /dev/sde
   ```

        Physical volume "/dev/sdd" successfully created.
        Physical volume "/dev/sde" successfully created.

   bash:
   ```bash
   vgcreate vg_var /dev/sdd /dev/sde
   ```

        Volume group "vg_var" successfully created

   bash:
   ```bash
   lv create -L 950M -m1 -n lv_var vg_var
   ```

     Rounding up size to full physical extent 952.00 MiB
     Logical volume "lv_var" created.

   
   bash:
   ```bash
   mkfs.ext4 /dev/vg_var/lv_var
   ```

2. Перемещаем /var

   bash:
   ```bash
   mount /dev/vg_var/lv_var /mnt
   cp -aR /var/* /mnt/
   ```

3. На всякий случай сохраняем содержимое старого var

   bash:
   ```bash
	mkdir /tmp/oldvar
	mv /var/* /tmp/oldvar
   ```

4. Монтируем новый var в каталог /var:
   bash:
   ```bash
   umount /mnt
   mount /dev/vg_var/lv_var /var
   ```

5. Правим fstab для автоматического монтирования /var:
   bash:
   ```bash
   echo "`blkid | grep var: | awk '{print $2}'` /var ext4 defaults 0 0" >> /etc/fstab
   ```

   Перезагружаемся

6. Теперь можно удалять созданный временно lv_root
	  
   bash:
   ```bash
   lvremove /dev/vg_root/lv_root
   ```
      Do you really want to remove and DISCARD active logical volume vg_root/lv_root? [y/n]: 
      
   Соглашаемся `y`
  
     Logical volume "lv_root" successfully removed.

   bash:
   ```bash
   vgremove /dev/vg_root
   ```

     Volume group "vg_root" successfully removed

   bash:
   ```bash
   pvremove /dev/sdb
   ```

     Labels on physical volume "/dev/sdb" successfully wiped.


   bash:
   ```bash
   lvs
   ```

  		LV        VG        Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
		  ubuntu-lv ubuntu-vg -wi-ao----   6.00g
  		lv_var    vg_var    rwi-aor--- 952.00m                                    100.00

   bash:
   ```bash
   lsblk
   ```

		NAME                      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
		sda                         8:0    0  9.9G  0 disk
		├─sda1                      8:1    0    1M  0 part
		├─sda2                      8:2    0  1.8G  0 part /boot
		└─sda3                      8:3    0  8.2G  0 part
		  └─ubuntu--vg-ubuntu--lv 252:6    0    6G  0 lvm  /
		sdb                         8:16   0   10G  0 disk
		sdc                         8:32   0    2G  0 disk
		sdd                         8:48   0    1G  0 disk
		├─vg_var-lv_var_rmeta_0   252:1    0    4M  0 lvm
		│ └─vg_var-lv_var         252:5    0  952M  0 lvm  /var
		└─vg_var-lv_var_rimage_0  252:2    0  952M  0 lvm
		  └─vg_var-lv_var         252:5    0  952M  0 lvm  /var
		sde                         8:64   0    1G  0 disk
		├─vg_var-lv_var_rmeta_1   252:3    0    4M  0 lvm
		│ └─vg_var-lv_var         252:5    0  952M  0 lvm  /var
		└─vg_var-lv_var_rimage_1  252:4    0  952M  0 lvm
		  └─vg_var-lv_var         252:5    0  952M  0 lvm  /var

   Мы уменьшили том под / до 6GB и перенесли /var на зеркало из двух дисков



## Выделяем отдельный том под /home

1. Создаем новый том используя оставшееся свободное место 

   bash:
   ```bash
   lvcreate -n LogVol_Home -L 2G /dev/ubuntu-vg
   ```

  		Logical volume "LogVol_Home" created.

   bash:
   ```bash
   mkfs.ext4 /dev/ubuntu-vg/LogVol_Home
   mount /dev/ubuntu-vg/LogVol_Home /mnt/
   ```


   bash:
   ```bash
   lsblk
   ```

		NAME                       MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
		sda                          8:0    0  9.9G  0 disk
		├─sda1                       8:1    0    1M  0 part
		├─sda2                       8:2    0  1.8G  0 part /boot
		└─sda3                       8:3    0  8.2G  0 part
		  ├─ubuntu--vg-LogVol_Home 252:0    0    2G  0 lvm  /mnt
		  └─ubuntu--vg-ubuntu--lv  252:6    0    6G  0 lvm  /



   bash:
   ```bash
   cp -aR /home/* /mnt/
   rm -rf /home/*
   umount /mnt
   mount /dev/ubuntu-vg/LogVol_Home /home/
   ```

   bash:
   ```bash
   lsblk
   ```

		NAME                       MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
		sda                          8:0    0  9.9G  0 disk
		├─sda1                       8:1    0    1M  0 part
		├─sda2                       8:2    0  1.8G  0 part /boot
		└─sda3                       8:3    0  8.2G  0 part
		  ├─ubuntu--vg-LogVol_Home 252:0    0    2G  0 lvm  /home
		  └─ubuntu--vg-ubuntu--lv  252:6    0    6G  0 lvm  /

   Мы перенесли /home в отдельный том


## Прописываем монтирование в fstab

   Поправим fstab для автоматического монтирования /home

   bash:
   ```bash
   echo "`blkid | grep Home | awk '{print $2}'` /home xfs defaults 0 0" >> /etc/fstab
   ```


## Восстановление со снапшота

1. Создадим файлы в /home/

   bash:
   ```bash
   touch /home/file{1..20}
   ```

   bash:
   ```bash
   ll /home/
   ```

		total 28
		drwxr-xr-x  4 root root  4096 Nov 30 20:18 ./
		drwxr-xr-x 23 root root  4096 Nov 30 19:49 ../
		-rw-r--r--  1 root root     0 Nov 30 20:18 file1
		-rw-r--r--  1 root root     0 Nov 30 20:18 file10
		-rw-r--r--  1 root root     0 Nov 30 20:18 file11
		-rw-r--r--  1 root root     0 Nov 30 20:18 file12
		-rw-r--r--  1 root root     0 Nov 30 20:18 file13
		-rw-r--r--  1 root root     0 Nov 30 20:18 file14
		-rw-r--r--  1 root root     0 Nov 30 20:18 file15
		-rw-r--r--  1 root root     0 Nov 30 20:18 file16
		-rw-r--r--  1 root root     0 Nov 30 20:18 file17
		-rw-r--r--  1 root root     0 Nov 30 20:18 file18
		-rw-r--r--  1 root root     0 Nov 30 20:18 file19
		-rw-r--r--  1 root root     0 Nov 30 20:18 file2
		-rw-r--r--  1 root root     0 Nov 30 20:18 file20
		-rw-r--r--  1 root root     0 Nov 30 20:18 file3
		-rw-r--r--  1 root root     0 Nov 30 20:18 file4
		-rw-r--r--  1 root root     0 Nov 30 20:18 file5
		-rw-r--r--  1 root root     0 Nov 30 20:18 file6
		-rw-r--r--  1 root root     0 Nov 30 20:18 file7
		-rw-r--r--  1 root root     0 Nov 30 20:18 file8
		-rw-r--r--  1 root root     0 Nov 30 20:18 file9
		drwxr-x---  4 leaf leaf  4096 Nov 30 19:38 leaf/
		drwx------  2 root root 16384 Nov 30 19:44 lost+found/


2. Сделаем снапшот

   bash:
   ```bash
   lvcreate -L 100MB -s -n home_snap /dev/ubuntu-vg/LogVol_Home
   ```

		Logical volume "home_snap" created.


3. Удаляем часть файлов:

   bash:
   ```bash
   rm -f /home/file{11..20}
   ```

   bash:
   ```bash
   ll /home/
   ```

		total 28
		drwxr-xr-x  4 root root  4096 Nov 30 20:18 ./
		drwxr-xr-x 23 root root  4096 Nov 30 19:49 ../
		-rw-r--r--  1 root root     0 Nov 30 20:18 file1
		-rw-r--r--  1 root root     0 Nov 30 20:18 file10
		-rw-r--r--  1 root root     0 Nov 30 20:18 file2
		-rw-r--r--  1 root root     0 Nov 30 20:18 file3
		-rw-r--r--  1 root root     0 Nov 30 20:18 file4
		-rw-r--r--  1 root root     0 Nov 30 20:18 file5
		-rw-r--r--  1 root root     0 Nov 30 20:18 file6
		-rw-r--r--  1 root root     0 Nov 30 20:18 file7
		-rw-r--r--  1 root root     0 Nov 30 20:18 file8
		-rw-r--r--  1 root root     0 Nov 30 20:18 file9
		drwxr-x---  4 leaf leaf  4096 Nov 30 19:38 leaf/
		drwx------  2 root root 16384 Nov 30 19:44 lost+found/


4. Восстанавливаем удаленные файлы, используя снапшот

   bash:
   ```bash
   umount /home
   lvconvert --merge /dev/ubuntu-vg/home_snap
   ```

       Merging of volume ubuntu-vg/home_snap started.
       ubuntu-vg/LogVol_Home: Merged: 100.00%

   bash:
   ```bash
   mount /dev/mapper/ubuntu--vg-LogVol_Home /home
   ll /home/
   ```

		total 28
		drwxr-xr-x  4 root root  4096 Nov 30 20:18 ./
		drwxr-xr-x 23 root root  4096 Nov 30 19:49 ../
		-rw-r--r--  1 root root     0 Nov 30 20:18 file1
		-rw-r--r--  1 root root     0 Nov 30 20:18 file10
		-rw-r--r--  1 root root     0 Nov 30 20:18 file11
		-rw-r--r--  1 root root     0 Nov 30 20:18 file12
		-rw-r--r--  1 root root     0 Nov 30 20:18 file13
		-rw-r--r--  1 root root     0 Nov 30 20:18 file14
		-rw-r--r--  1 root root     0 Nov 30 20:18 file15
		-rw-r--r--  1 root root     0 Nov 30 20:18 file16
		-rw-r--r--  1 root root     0 Nov 30 20:18 file17
		-rw-r--r--  1 root root     0 Nov 30 20:18 file18
		-rw-r--r--  1 root root     0 Nov 30 20:18 file19
		-rw-r--r--  1 root root     0 Nov 30 20:18 file2
		-rw-r--r--  1 root root     0 Nov 30 20:18 file20
		-rw-r--r--  1 root root     0 Nov 30 20:18 file3
		-rw-r--r--  1 root root     0 Nov 30 20:18 file4
		-rw-r--r--  1 root root     0 Nov 30 20:18 file5
		-rw-r--r--  1 root root     0 Nov 30 20:18 file6
		-rw-r--r--  1 root root     0 Nov 30 20:18 file7
		-rw-r--r--  1 root root     0 Nov 30 20:18 file8
		-rw-r--r--  1 root root     0 Nov 30 20:18 file9
		drwxr-x---  4 leaf leaf  4096 Nov 30 19:38 leaf/
		drwx------  2 root root 16384 Nov 30 19:44 lost+found/

   Мы успешно восстановили файлы, используя снапшот.

  

## Структура проекта
* `README.md` — документация проекта.
* `lvm.log` — скрипт исполнения команд в терминале
