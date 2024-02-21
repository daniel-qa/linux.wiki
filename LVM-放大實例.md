* 查詢 PV

```
root@rd:/# pvdisplay
  --- Physical volume ---
  PV Name               /dev/sda3
  VG Name               ubuntu-vg
  PV Size               <930.01 GiB / not usable 2.00 MiB
  Allocatable           yes
  PE Size               4.00 MiB
  Total PE              238082
  Free PE               212482
  Allocated PE          25600
  PV UUID               NSbyN7-WC5Y-EhaH-Siwm-uSjh-gV5c-bsLvki
```
> 得到 PV Name 為 /dev/sda3

> VG Name 為 ubuntu-vg

* 查詢 VG 

再由得到的 VG name，查詢 VG

```
root@rd:/# vgdisplay ubuntu-vg
  --- Volume group ---
  VG Name               ubuntu-vg
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  2
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                1
  Open LV               1
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <930.01 GiB
  PE Size               4.00 MiB
  Total PE              238082
  Alloc PE / Size       25600 / 100.00 GiB
  Free  PE / Size       212482 / <830.01 GiB
  VG UUID               7iWwpT-9iip-hDSY-JxJT-cqMg-AuCb-8Y0uXr

root@rd:/#  lvscan
  ACTIVE            '/dev/ubuntu-vg/ubuntu-lv' [100.00 GiB] inherit

```
如上所示，讀者可以發現剩餘 212482 個 PE，而目前 ubuntu-lv 擁有 100.00 GiB] 的容量。

因此，我們可以使用：

不考慮原本的，額外加上 212482  個 PE 在 ubuntu-lv 上面，或；

原有的 100GB + 830.01 GiB 最終給予 930GB 的容量。

這兩種方式都可以！主要都是透過 **lvresize** 這個指令來達成。

要額外增加時，使用『 lvresize -l + 212482 ... 』的方式， 

若要給予固定的容量，則使用『 lvresize -L 830.01 GiB ... 』的方式，底下為額外增加容量的範例。

```
lvresize -l +212482 /dev/ubuntu-vg/ubuntu-lv
```
完成了 LV 容量的增加，再來將檔案系統放大。

EXT 家族的檔案系統透過 **resize2fs** 這個指令來完成檔案系統的放大與縮小。

```
root@rd:/# df -T -h | grep ubuntu
/dev/mapper/ubuntu--vg-ubuntu--lv ext4       98G   91G  2.8G  98% /

root@rd:/# resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
resize2fs 1.45.5 (07-Jan-2020)
Filesystem at /dev/mapper/ubuntu--vg-ubuntu--lv is mounted on /; on-line resizing required
old_desc_blocks = 13, new_desc_blocks = 117
The filesystem on /dev/mapper/ubuntu--vg-ubuntu--lv is now 243795968 (4k) blocks long.

root@rd:/# df -T -h | grep ubuntu
/dev/mapper/ubuntu--vg-ubuntu--lv ext4      915G   91G  787G  11% /
```
