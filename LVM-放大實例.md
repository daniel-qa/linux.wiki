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
```



