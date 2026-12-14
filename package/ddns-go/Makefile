#
# ddns-go —— 直接打包上游 jeessy2/ddns-go 的 aarch64 静态二进制
# 目标机 IPQ5018 是 Cortex-A53（aarch64），Go 静态二进制在 musl 上可直接运行
#
include $(TOPDIR)/rules.mk

PKG_NAME:=ddns-go
PKG_VERSION:=6.18.2
PKG_RELEASE:=1

PKG_SOURCE:=ddns-go_$(PKG_VERSION)_linux_arm64.tar.gz
PKG_SOURCE_URL:=https://github.com/jeessy2/ddns-go/releases/download/v$(PKG_VERSION)
PKG_HASH:=98ab717c0519096f98dbca59f423092e038e4ced5d284d086438437c3b3a3173

PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=beijngeu

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/ddns-go
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=IP Addresses and Names
  TITLE:=DDNS-Go 动态域名解析客户端（支持 IPv4/IPv6）
  URL:=https://github.com/jeessy2/ddns-go
  DEPENDS:=+ca-bundle
endef

define Package/ddns-go/description
  A simple and easy-to-use dynamic DNS client with IPv4/IPv6 support.
  上游预编译静态二进制，无需 Go 工具链，编译快。
  管理界面: http://<路由器IP>:9876
endef

# 上游 tarball 里已经是编好的静态二进制，没有任何编译动作

define Build/Compile
	true
endef

define Package/ddns-go/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/ddns-go $(1)/usr/bin/ddns-go
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/ddns-go.init $(1)/etc/init.d/ddns-go
	$(INSTALL_DIR) $(1)/etc/ddns-go
endef

$(eval $(call BuildPackage,ddns-go))
