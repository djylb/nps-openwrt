# Copyright (C) 2024-2025 Duan <duan@d-jy.net>

include $(TOPDIR)/rules.mk

PKG_NAME:=npc
PKG_VERSION:=0.35.8
PKG_RELEASE:=1
PKG_LICENSE:=Apache-2.0
PKG_MAINTAINER:=Duan <duan@d-jy.net>
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

NPS_URL=https://github.com/djylb/nps

NPC_ARCH:=
ifeq ($(ARCH),x86_64)
	NPC_ARCH:=amd64
endif
ifeq ($(ARCH),i386)
	NPC_ARCH:=386
endif
ifeq ($(ARCH),aarch64)
	NPC_ARCH:=arm64
endif
ifeq ($(findstring armv8,$(BOARD)),armv8)
	NPC_ARCH:=arm64
endif
ifeq ($(ARCH),arm)
	ifeq ($(BOARD),bcm53xx)
		NPC_ARCH:=arm_v6
	else ifeq ($(BOARD),kirkwood)
		NPC_ARCH:=arm_v5
	else
		NPC_ARCH:=arm_v7
	endif
endif
ifeq ($(filter mipsel,$(ARCH)),mipsel)
	NPC_ARCH:=mipsle_softfloat
endif
ifeq ($(filter mips64el,$(ARCH)),mips64el)
	NPC_ARCH:=mips64le
endif
ifeq ($(filter mips64,$(ARCH)),mips64)
	NPC_ARCH:=mips64
endif
ifeq ($(filter mips,$(ARCH)),mips)
	NPC_ARCH:=mips_softfloat
endif
ifeq ($(filter loongarch64,$(ARCH)),loongarch64)
	NPC_ARCH:=loong64
endif
ifeq ($(filter riscv64,$(ARCH)),riscv64)
	NPC_ARCH:=riscv64
endif

PKG_SOURCE:=linux_$(NPC_ARCH)_client.tar.gz
PKG_SOURCE_URL:=$(NPS_URL)/releases/download/v$(PKG_VERSION)/

# === NPC_HASH_TABLE_START ===
NPC_HASHES:= \
  amd64=a6d908f1d8e609ffd8650620032dcd78d75bb43c35ed7dc7768d638ad22368b4 \
  386=9521eea0fbc5e00cd3240b1bb9f2413a7f580a2ef9c5f65baa7dfd697d7593a1 \
  arm64=b2d4ac70055947d8096e21e9595a84e6b928d0f05078376154c6162f4951f356 \
  arm_v7=773a1479fd5a4df1e64467881b6cddc33acd106dbed3e1ad7897154c32fb7811 \
  arm_v6=6e0eca037f884c137e3d9580fd9e086e8af8089db98bd86f5febd7cf4edfcae0 \
  arm_v5=535f97e45b3e1bf8cea71d4fdcabcfb013d0be2917e95f429691b5c5e2ea8a2e \
  mips_softfloat=a9d2c355a74a14d61ecade8aee12e2cca13549d895064372f1b57c65d7f435fa \
  mipsle_softfloat=c6960b49e3fac7f9f7d1d969082826522f4f0595cc100b5ef03f9c70013511a0 \
  mips64=489099cc42af5669ad9ca8d424b83de546a3e275272778ca90eb15bf492143e5 \
  mips64le=44cbdf78bcc8291ecc4e842933dcd931a23f1ac71069b3e9710de50b6f81fb2f \
  loong64=aa7ee0d856758feec5f3f41f8f366d34dd1e35fbdc51cbe98ae2084868b0f0e2 \
  riscv64=fcb8faeb6f1421c109a53b45d494835448cb4c82c2049fdcd594c2edd2510d6c
# === NPC_HASH_TABLE_END ===

PKG_HASH:=$(strip $(foreach pair,$(NPC_HASHES), $(if $(findstring $(NPC_ARCH),$(pair)),$(word 2, $(subst =, ,$(pair))))))

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=NPC Client (precompiled for $(NPC_ARCH))
	URL:=$(NPS_URL)
endef

define Package/$(PKG_NAME)/description
NPC is a fast reverse proxy client to expose local servers through NAT/firewall.
This package uses the precompiled binary for the $(NPC_ARCH) architecture.
endef

define Build/Compile
	mkdir -p $(PKG_BUILD_DIR)
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/$(PKG_NAME) $(1)/usr/bin/$(PKG_NAME)
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
