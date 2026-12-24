# SPDX-License-Identifier: GPL-2.0

dtb-$(CONFIG_ARCH_SPRD) += ums512.dtb

dtbo-$(CONFIG_ARCH_SPRD) += \
	gta8/wifionly/ums512-wifionly-overlay.dtbo \
	gta8/lte/ums512-25c10-overlay.dtbo

ums512-wifionly-overlay.dtbo-base := ums512.dtb
ums512-25c10-overlay.dtbo-base := ums512.dtb

always		:= $(dtb-y) $(dtbo-y)
subdir-y	:= $(dts-dirs)
clean-files	:= *.dtb *.dtbo
