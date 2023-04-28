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
得到 PV Name 為 /dev/sda3

VG Name 為 ubuntu-vg

* 查詢 VG 

再由得到的 VG name，查詢 VG

```
vgdisplay ubuntu-vg
```


