# Copyright (C) 2024-2025 Duan <duan@d-jy.net>

include $(TOPDIR)/rules.mk

PKG_NAME:=npc
PKG_VERSION:=0.35.7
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
  amd64=c75f42ddb51cbb2bcdff2cf890eb5416e08e9aec442bef58b028da33833974f2 \
  386=5e1c5eac431025318be6a64f6a89f727a5ac2150554ce40ea8b6aaffaf79f419 \
  arm64=8491a0109231bbb1e15521f377b589d2ea6821cf2b6bb2a3241582a7ecc40464 \
  arm_v7=2cbc3a4e1a8e6d66536c75ffc8efa4cc3fb55713fbd4b87750adf0e4c61a8d51 \
  arm_v6=8dd974a0e51b43f0238a9a2c13d1d191a5320a6a5abf9106d820a8b5f2572c05 \
  arm_v5=bd10bf340338141ca084f84b51ddf0c63cd1d959e80db8cfb6f6d13f349c2692 \
  mips_softfloat=fe5a708447c56b388e98035a0d9c246d3906ac92bc299b0dc0ae3b6f416c69b2 \
  mipsle_softfloat=c2e6b1774b1f0529cd1924d9ea1abb4d51f77141c040378fad7ce2a6c67d89b3 \
  mips64=bf78612d9dedc7d64d074a721972fc896c86db6baf33fbf47a7cf0de08bbb91a \
  mips64le=e8464af6846d4e37e3d14cb4bfb9d1b9f2aca81ebb36307621f93291f7bb8c98 \
  loong64=2af15fe682a212e78358e8a446aafa05f7a99510cf4f5e26e1f2562158605b79 \
  riscv64=b2a0ac55f403aad29b41a783d9f36dc758435ff0a110e97b8606c9e234d3a7a1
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
