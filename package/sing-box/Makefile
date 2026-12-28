# sing-box from the official SagerNet release binary (static musl, arm64).
# The workflow fills in the version and SHA-256. Replaces the feed package.
include $(TOPDIR)/rules.mk

PKG_NAME:=sing-box
PKG_VERSION:=@VERSION@
PKG_RELEASE:=1

PKG_SOURCE:=sing-box-$(PKG_VERSION)-linux-arm64-musl.tar.gz
PKG_SOURCE_URL:=https://github.com/SagerNet/sing-box/releases/download/v$(PKG_VERSION)/
PKG_HASH:=@HASH@
PKG_BUILD_DIR:=$(BUILD_DIR)/sing-box-$(PKG_VERSION)-linux-arm64-musl

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE
# Already stripped upstream.
RSTRIP:=:

include $(INCLUDE_DIR)/package.mk

define Package/sing-box
  SECTION:=net
  CATEGORY:=Network
  TITLE:=The universal proxy platform (official binary)
  URL:=https://sing-box.sagernet.org
  DEPENDS:=@aarch64 +ca-bundle +kmod-inet-diag +kmod-tun
  USERID:=sing-box=5566:sing-box=5566
endef

define Build/Compile
endef

define Package/sing-box/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/sing-box $(1)/usr/bin/sing-box
endef

$(eval $(call BuildPackage,sing-box))
