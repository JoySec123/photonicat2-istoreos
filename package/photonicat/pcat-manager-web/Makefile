include $(TOPDIR)/rules.mk

PKG_NAME:=pcat-manager-web
PKG_VERSION:=2.2.1
PKG_RELEASE:=323

PKG_SOURCE_PROTO:=git
# the public repository holds the same commit as the official build's private one
PKG_SOURCE_URL:=https://github.com/photonicat/pcat-manager-web.git
PKG_SOURCE_DATE:=2026-10-19
PKG_SOURCE_VERSION:=af93fe22f70f0ea71680c8068fd62d63237d440c
# archive of that commit, packed the way scripts/dl_github_archive.py packs it
# (single top-level dir, sorted, fixed owner/mode, commit timestamp, zstd).
# Given here so a copy of dl/pcat-manager-web-2.2.1.tar.zst is used as is and
# the build does not depend on reaching GitHub.
PKG_MIRROR_HASH:=1f8343606dda95a413b10ba3a472dceb5213dce61c7071569066908c89eaddfa

PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=LICENSE

PKG_INSTALL:=1
PKG_USE_MIPS16:=0
PKG_BUILD_PARALLEL:=1
# the sources carry vendored JS/CSS assets; nothing is fetched during the build
PKG_BUILD_FLAGS:=no-mips16

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk
include $(TOPDIR)/feeds/packages/lang/python/python3-package.mk

define Package/pcat-manager-web
  SECTION:=net
  CATEGORY:=Network
  # iStoreOS ships passlib as python3-libpass
  DEPENDS:=+python3 +python3-flask +python3-flask-babel \
	+python3-flask-httpauth +python3-flask-login \
	+python3-flask-seasurf +python3-flask-session \
	+python3-flask-socketio +python3-pyserial \
	+python3-requests +python3-click +python3-jinja2 \
	+python3-werkzeug +python3-itsdangerous +python3-libpass \
	+python3-legacy-cgi +python3-blinker +python3-pam \
	+python3-cachelib +python3-light +python3-urllib +python3-logging \
	+python3-email +python3-xml +python3-multiprocessing +python3-dbm \
	+python3-decimal +python3-openssl +python3-pillow \
	+px5g-mbedtls +alsa-utils +alsa-lib +libmbedtls +libpam
  TITLE:=PCat Manager Web interface
  URL:=https://github.com/photonicat/pcat-manager-web
  PROVIDES:=pcat-manager-web
endef

define Package/pcat-manager-web/description
  PCat Manager Web is a web interface for easier OpenWRT system configuration.
endef

define Package/pcat-manager-web/install
	$(INSTALL_DIR) $(1)/usr/share/pcat-manager-web
	$(INSTALL_DIR) $(1)/usr/share/pcat-manager-web/pcat_util
	$(INSTALL_DIR) $(1)/usr/share/pcat-manager-web/locales
	$(INSTALL_DIR) $(1)/usr/share/pcat-manager-web/templates
	$(INSTALL_DIR) $(1)/usr/share/pcat-manager-web/static

	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/build/*.pyc \
		$(1)/usr/share/pcat-manager-web/
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/build/pcat_util/*.pyc \
		$(1)/usr/share/pcat-manager-web/pcat_util/
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/build/locales/*.pyc \
		$(1)/usr/share/pcat-manager-web/locales/
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/build/pcat-manager-web-main.pyc \
		$(1)/usr/share/pcat-manager-web/pcat-manager-web-main.pyc
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/build/opkg-install.pyc \
		$(1)/usr/share/pcat-manager-web/opkg-install.pyc
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/build/pcat-call-audio \
		$(1)/usr/share/pcat-manager-web/pcat-call-audio
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/build/templates/*.* \
		$(1)/usr/share/pcat-manager-web/templates/
	# Copied recursively rather than enumerated per directory. The old rules
	# listed every static subdirectory and its file extension by hand, so any
	# asset added to the source tree was silently dropped from the package
	# until someone remembered to touch this file -- and nothing failed the
	# build when that did not happen. static/fonts/JetBrainsMono (the terminal
	# page's font), static/leaflet and static/tiles were all missing that way,
	# 404ing on the device while being present in build/. static/tiles alone is
	# 40-odd nested directories, which is not enumerable by hand in practice.
	$(CP) $(PKG_BUILD_DIR)/build/static/. \
		$(1)/usr/share/pcat-manager-web/static/
	$(CP) ./files/static/. \
		$(1)/usr/share/pcat-manager-web/static/

	$(INSTALL_DIR) $(1)/etc/init.d $(1)/usr/sbin
	$(INSTALL_BIN) ./files/pcat-manager-web.init $(1)/etc/init.d/pcat-manager-web
	$(INSTALL_BIN) ./files/pcat2-wwan-autoconnect $(1)/usr/sbin/pcat2-wwan-autoconnect
	$(INSTALL_BIN) ./files/pcat2-wwan-autoconnect.init $(1)/etc/init.d/pcat2-wwan-autoconnect
	# Taken from the source tree, not ./files, so the init script stays next to
	# the daemon it starts and cannot drift from it.
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/misc/pcat-call-audio.init \
		$(1)/etc/init.d/pcat-call-audio

	# Keeps the web's settings and user data across sysupgrade; the list lives
	# in the source tree next to the files it names.
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/misc/pcat-manager-web.keep \
		$(1)/lib/upgrade/keep.d/pcat-manager-web

	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/pcat-manager-web.defaults \
		$(1)/etc/uci-defaults/99-pcat-manager-web
	# On the stock firmware this UI owns port 80 and LuCI sits on 8080 / 8443;
	# the same split here (iStoreOS' uhttpd starts on 80 by default). It has to
	# run before the service starts and after uhttpd's own defaults, hence 12.
	$(INSTALL_BIN) ./files/pcat-manager-web-port.defaults \
		$(1)/etc/uci-defaults/12-pcat-manager-web-port
	$(INSTALL_BIN) ./files/pcat2-wwan-autoconnect.defaults \
		$(1)/etc/uci-defaults/13-pcat2-wwan-autoconnect
endef

define Build/Configure
	$(call HostPython3/PipInstall,--requirement ./requirements-host.txt)
	# iStoreOS builds with host Python 3.13, which dropped the cgi module.
	# htmlmin imports cgi at run time; legacy-cgi (just installed) provides it,
	# but pip's isolated build environment for htmlmin cannot see that, so its
	# setup.py fails. htmlmin is pure Python: skip the isolated build.
	$(call HostPython3/PipInstall,--no-build-isolation --requirement $(PKG_BUILD_DIR)/requirements-openwrt.txt)
endef

# The pcat-call-audio daemon (src/callaudio) carries the in-call sample path in
# C. It MUST be built before make.py runs: make.py only copies the binary into
# build/ if one already exists at src/callaudio/pcat-call-audio, and otherwise
# just prints a note and produces a package that silently falls back to the
# Python bridge. Build failures here are therefore not allowed to pass quietly.
define Build/Compile
	$(MAKE) -C $(PKG_BUILD_DIR)/src/callaudio \
		CC="$(TARGET_CC)" \
		CFLAGS="$(TARGET_CFLAGS) $(TARGET_CPPFLAGS)" \
		LDFLAGS="$(TARGET_LDFLAGS)"
	cd $(PKG_BUILD_DIR); $(HOST_PYTHON3_BIN) ./misc/make.py
	# make.py degrades rather than fails when the binary is absent; assert it
	# really got shipped so a broken cross-build cannot ship as a good package.
	test -x $(PKG_BUILD_DIR)/build/pcat-call-audio
endef

define Build/Install

endef

$(eval $(call BuildPackage,pcat-manager-web))
