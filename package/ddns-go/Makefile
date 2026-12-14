#
# ddns-go —— 直接打包上游 jeessy2/ddns-go 的 aarch64 静态二进制
# 二进制随包提交在 files/ddns-go，不走下载/解包，避免构建系统对“无源码包”的路径推断问题
#
include $(TOPDIR)/rules.mk

PKG_NAME:=ddns-go
PKG_VERSION:=6.18.2
PKG_RELEASE:=1

PKG_LICENSE:=MIT
PKG_MAINTAINER:=beijngeu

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
  二进制已随包提交，无需 Go 工具链，编译瞬间完成。
  管理界面: http://<路由器IP>:9876
endef

# 二进制是现成的，没有任何编译动作
define Build/Compile
	true
endef

define Package/ddns-go/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/ddns-go $(1)/usr/bin/ddns-go
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/ddns-go.init $(1)/etc/init.d/ddns-go
	$(INSTALL_DIR) $(1)/etc/ddns-go
endef

$(eval $(call BuildPackage,ddns-go))
