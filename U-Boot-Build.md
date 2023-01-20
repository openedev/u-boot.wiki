Welcome to the u-boot wiki!

radxa-cm3 build

```
cd rkbin
git checkout -b rk3568 6186debcac95553f6b311cee10669e12c9c9963d
git clone git@github.com:openedev/u-boot.git
cd u-boot
git checkout -b radxa-cm3 origin/radxa-cm3
export BL31=/nvme1/rkbin/bin/rk35/rk3568_bl31_v1.28.elf
make radxa-cm3-io-rk3566_defconfig;
make 
./tools/mkimage -n rk3568 -T rksd -d /rkbin/bin/rk35/rk3568_ddr_1056MHz_v1.09.bin:spl/u-boot-spl.bin idbloader.img
sudo dd if=idbloader.img of=/dev/sda seek=64; 
sudo dd if=u-boot.itb of=/dev/sda seek=16384;
```