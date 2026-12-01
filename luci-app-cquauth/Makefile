#
# Copyright (C) 2025 Your Name <your@email.com>
# This is free software, licensed under the Apache License, Version 2.0.
#
include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-cquauth
PKG_VERSION:=1.0.3
PKG_RELEASE:=1

PKG_MAINTAINER:=lurenjiamax <lurenjiamax@gmail.com>

LUCI_TITLE:=CQU Auth (Chongqing University Authentication)
LUCI_PKGARCH:=all
LUCI_DEPENDS:=+curl +rpcd +ucode +rpcd-mod-ucode +ucode-mod-fs +luci-base +lua +libuci-lua +libubus-lua +ca-bundle


define Package/$(PKG_NAME)/conffiles
/etc/config/cquauth
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
