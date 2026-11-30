include $(TOPDIR)/rules.mk

PKG_NAME:=pcat-manager
PKG_VERSION:=2.0.0
PKG_RELEASE:=69

PKG_SOURCE_PROTO:=git
# the public repository carries the same history as the official build's
# private one (its log includes merges from git.g77k.com). The stock image
# pins 800104f (2026-09-23); this is the head of master, which adds TD Tech
# MT5700M-CN support and two fixes on top of it.
PKG_SOURCE_URL:=https://github.com/photonicat/rockchip_rk3568_pcat_manager.git
PKG_SOURCE_DATE:=2026-11-17
PKG_SOURCE_VERSION:=a482b941bdbb0b303fbb4522a82cb843a086d32f
# archive of that commit, packed the way scripts/dl_github_archive.py packs it
# (single top-level dir, sorted, fixed owner/mode, commit timestamp, zstd).
# Given here so a copy of dl/pcat-manager-2.0.0.tar.zst is used as is and the
# build does not depend on reaching GitHub.
PKG_MIRROR_HASH:=cd032ce36f2d15ab521a97f79b387cc7e3726484f29726047fce59b559e4c03f

PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=LICENSE

PKG_INSTALL:=1
PKG_USE_MIPS16:=0
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk
include $(INCLUDE_DIR)/meson.mk

define Package/pcat-manager
  SECTION:=utils
  CATEGORY:=Utilities
  DEPENDS:=+glib2 +libjson-c +libusb-1.0
  TITLE:=PCat System Manager
  URL:=https://github.com/photonicat/rockchip_rk3568_pcat_manager
  PROVIDES:=pcat-manager
endef

define Package/pcat-manager/description
  PCat Manager is a system service for power management and modem controlling.
endef

define Package/pcat-manager/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) \
		$(PKG_INSTALL_DIR)/usr/bin/pcat-manager \
		$(1)/usr/bin/pcat-manager

	$(INSTALL_BIN) \
		$(PKG_INSTALL_DIR)/usr/bin/pcat-pmu-updater \
		$(1)/usr/bin/pcat-pmu-updater

	$(INSTALL_BIN) \
		$(PKG_INSTALL_DIR)/usr/bin/fm350-mm \
		$(1)/usr/bin/fm350-mm

	# helper for the TD Tech MT5700M-CN module, added upstream after the
	# commit the stock Makefile pins
	$(INSTALL_BIN) \
		$(PKG_INSTALL_DIR)/usr/bin/mt5700-mm \
		$(1)/usr/bin/mt5700-mm

	$(INSTALL_DIR) $(1)/etc

	$(INSTALL_CONF) ./files/pcat-manager.conf $(1)/etc

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/pcat-manager.init $(1)/etc/init.d/pcat-manager

	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	$(INSTALL_DATA) ./files/pcat-manager.keep $(1)/lib/upgrade/keep.d/pcat-manager
endef


$(eval $(call BuildPackage,pcat-manager))
