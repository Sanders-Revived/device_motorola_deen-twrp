OrangeFox device tree for Motorola One (deen)
==================================
## Device specifications

Basic   | Spec Sheet
-------:|:-------------------------
CPU     | Octa-core 2.0 GHz Cortex-A53
CHIPSET | Qualcomm MSM8953 Snapdragon 625
GPU     | Adreno 506
Memory  | 4 GB RAM
Shipped Android Version | 8.1.0
Internal Storage | 64 GB
microSD | Up to 256 GB
Battery | Li-Ion 3000mAh battery
Display | 720 x 1520 pixels, 5.9 inches
Camera  | Dual rear camera, LED flash

### How to compile

```sh
. build/envsetup.sh
lunch twrp_deen-eng
mka bootimage
```
