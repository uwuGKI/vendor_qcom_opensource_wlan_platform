KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../../../../oplus/kernel/core/*Module.symvers) $(wildcard $(obj)/../../platform-drivers/*Module.symvers)
export WLAN_PLATFORM_ROOT := $(src)
export CONFIG_CNSS_OUT_OF_TREE := y
export CONFIG_PCI_MSM := y
export CONFIG_CNSS2 := m
export CONFIG_CNSS2_QMI := y
export CONFIG_CNSS_QMI_SVC := m
export CONFIG_CNSS_PLAT_IPC_QMI_SVC := m
export CONFIG_CNSS_GENL := m
export CONFIG_WCNSS_MEM_PRE_ALLOC := m
export CONFIG_CNSS_UTILS := m
PD_ROOT := $(abspath $(src)/../../platform-drivers)
# SPDX-License-Identifier: GPL-2.0
LINUXINCLUDE := -I$(PD_ROOT)/include/conn_compat/override_inc -I$(PD_ROOT)/include/conn_compat/override_inc/uapi -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
K618_COMMON_FLAGS := -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -include $(PD_ROOT)/include/conn_compat/conn_mm_compat.h \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(PD_ROOT)/include/conn_compat/internal_inc \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers 
ccflags-y += $(K618_COMMON_FLAGS)
subdir-ccflags-y += $(K618_COMMON_FLAGS)

ifeq ($(CONFIG_CNSS_OUT_OF_TREE),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS_OUT_OF_TREE
endif

ifeq ($(CONFIG_CNSS2_DEBUG),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_DEBUG
endif

ifeq ($(CONFIG_CNSS2_QMI),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_QMI
endif

ifeq ($(CONFIG_ONE_MSI_VECTOR),y)
KBUILD_CPPFLAGS += -DCONFIG_ONE_MSI_VECTOR
endif

ifeq ($(CONFIG_ICNSS2_DEBUG),y)
KBUILD_CPPFLAGS += -DCONFIG_ICNSS2_DEBUG
endif

ifeq ($(CONFIG_ICNSS2_QMI),y)
KBUILD_CPPFLAGS += -DCONFIG_ICNSS2_QMI
endif

# CONFIG_WCNSS_MEM_PRE_ALLOC should never be "y" here since it
# can be only compiled as a module from out-of-kernel-tree source.
ifeq ($(CONFIG_WCNSS_MEM_PRE_ALLOC),m)
KBUILD_CPPFLAGS += -DCONFIG_WCNSS_MEM_PRE_ALLOC
endif

# CONFIG_CNSS_PLAT_IPC_QMI_SVC should never be "y" here since it
# can be only compiled as a module from out-of-kernel-tree source.
ifeq ($(CONFIG_CNSS_PLAT_IPC_QMI_SVC),m)
KBUILD_CPPFLAGS += -DCONFIG_CNSS_PLAT_IPC_QMI_SVC
endif

ifeq ($(CONFIG_CNSS_HW_SECURE_DISABLE), y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS_HW_SECURE_DISABLE
endif

ifeq ($(CONFIG_CNSS_HW_SECURE_SMEM), y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS_HW_SECURE_SMEM
endif

ifeq ($(CONFIG_CNSS2_CONDITIONAL_POWEROFF),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_CONDITIONAL_POWEROFF
endif

ifeq ($(CONFIG_CNSS_REQ_FW_DIRECT),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS_REQ_FW_DIRECT
endif

ifeq ($(CONFIG_CNSS_SUPPORT_DUAL_DEV),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS_SUPPORT_DUAL_DEV
endif

ifeq ($(CONFIG_AUTO_PROJECT),y)
KBUILD_CPPFLAGS += -DCONFIG_PULLDOWN_WLANEN
endif

ifeq ($(CONFIG_CNSS2_SSR_DRIVER_DUMP),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_SSR_DRIVER_DUMP
endif

ifeq ($(CONFIG_FREE_M3_BLOB_MEM),y)
KBUILD_CPPFLAGS += -DCONFIG_FREE_M3_BLOB_MEM
endif

ifeq ($(CONFIG_DISABLE_CNSS_SRAM_DUMP),y)
KBUILD_CPPFLAGS += -DCONFIG_DISABLE_CNSS_SRAM_DUMP
endif

ifeq ($(CONFIG_CNSS2_SMMU_DB_SUPPORT),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_SMMU_DB_SUPPORT
endif

ifeq ($(CONFIG_CNSS2_ENUM_WITH_LOW_SPEED),y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_ENUM_WITH_LOW_SPEED
endif

ifeq ($(CONFIG_SLATE_MODULE_ENABLED), y)
KBUILD_CPPFLAGS += -DCONFIG_SLATE_MODULE_ENABLED
endif

ifeq ($(CONFIG_FEATURE_SMEM_MAILBOX), y)
KBUILD_CPPFLAGS += -DCONFIG_FEATURE_SMEM_MAILBOX
endif

ifeq ($(CONFIG_CNSS2_DISABLE_SSR_RAMDUMP), y)
KBUILD_CPPFLAGS += -DCONFIG_CNSS2_DISABLE_SSR_RAMDUMP
endif

ifdef CONFIG_MHI_BUF_LEN
KBUILD_CPPFLAGS += -DCONFIG_MHI_BUF_LEN=$(CONFIG_MHI_BUF_LEN)
else
KBUILD_CPPFLAGS += -DCONFIG_MHI_BUF_LEN=0x8000
endif

#ifdef OPLUS_FEATURE_WIFI_BDF
KBUILD_CPPFLAGS += -DOPLUS_FEATURE_WIFI_BDF
#endif /* OPLUS_FEATURE_WIFI_BDF */

#ifdef OPLUS_FEATURE_WIFI_MAC
KBUILD_CPPFLAGS += -DOPLUS_FEATURE_WIFI_MAC
#endif /* OPLUS_FEATURE_WIFI_MAC */

found = $(shell if grep -qF "int msm_pcie_dsp_link_control" $(PD_ROOT)/include/shared_compat/include/linux/msm_pcie.h; then echo "yes" ;else echo "no" ;fi;)
ifeq ($(findstring yes, $(found)), yes)
KBUILD_CPPFLAGS += -DCONFIG_PCIE_SWITCH_SUPPORT
endif

found = $(shell if grep -qF "int msm_pcie_retrain_port_link" $(PD_ROOT)/include/shared_compat/include/linux/msm_pcie.h; then echo "yes" ;else echo "no" ;fi;)
ifeq ($(findstring yes, $(found)), yes)
KBUILD_CPPFLAGS += -DCONFIG_PCIE_SWITCH_RETRAIN_LINK_SUPPORT
endif

obj-$(CONFIG_CNSS2) += cnss2/
obj-$(CONFIG_ICNSS2) += icnss2/
obj-$(CONFIG_CNSS_GENL) += cnss_genl/
obj-$(CONFIG_WCNSS_MEM_PRE_ALLOC) += cnss_prealloc/
obj-y += cnss_utils/
