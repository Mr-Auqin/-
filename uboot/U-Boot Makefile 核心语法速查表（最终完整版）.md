# U-Boot Makefile 核心语法速查表（最终完整版）

## 适配场景

IMX6ULL U-Boot 顶层 Makefile 学习（MCU 转 Linux 新手）

## 使用说明

1. 按「语法分类→具体语法→核心作用→U-Boot 实战示例→备注 / 翻译」整理，聚焦 U-Boot 高频用法；
2. 纠正常见笔误（如 `sed -d`/`nodir`），补充英文术语翻译，解决注释难懂问题；
3. 可直接复制到 Markdown 编辑器 / 打印，啃 Makefile 时对照查阅。

表格







|        语法分类         |          具体语法 / 关键字           |                         核心作用                          |                       U-Boot 实战示例                        |           备注 / 翻译（解决英文难懂）           |
| :---------------------: | :----------------------------------: | :-------------------------------------------------------: | :----------------------------------------------------------: | :---------------------------------------------: |
|      一、注释规则       |             `# 单行注释`             |                  普通注释，解释代码逻辑                   | `# Set default ARCH for IMX6ULL`（为 IMX6ULL 设置默认架构）  |      U-Boot 最常见，优先看注释里的核心名词      |
|                         |          `## 多行/说明注释`          |               正式说明（版本、功能、规则）                | `## U-Boot Top-Level Makefile\n## (C) 2022 NXP`（U-Boot 顶层 Makefile） |        比 `#` 更重要，通常是核心规则说明        |
|      二、变量赋值       |              `VAR = 值`              |               延时展开（使用变量时才计算）                |         `srctree = $(CURDIR)`（源码目录 = 当前目录）         |      CURDIR：current directory（当前目录）      |
|                         |             `VAR := 值`              |                立即展开（赋值时直接计算）                 |        `objtree := $(CURDIR)`（输出目录 = 当前目录）         |          优先用 `:=` 避免变量嵌套问题           |
|                         |             `VAR ?= 值`              |              条件赋值（变量未定义时才赋值）               |     `ARCH ?= arm``CROSS_COMPILE ?= arm-linux-gnueabihf-`     |       U-Boot 配置架构 / 编译器的核心语法        |
|                         |             `VAR += 值`              |               追加赋值（在变量后添加内容）                |          `libs-y += lib/``libs-y += arch/arm/lib/`           |           用于添加编译目录、依赖文件            |
|                         |             `export VAR`             |              导出变量（子 Makefile 可读取）               |                 `export ARCH CROSS_COMPILE`                  |          export：导出，子目录编译必须           |
|      三、条件判断       |         `ifeq (A, B)``endif`         |                       判断 A 等于 B                       | `ifeq ($(KBUILD_VERBOSE),1)``  quiet =``else``  quiet=quiet_``endif` |  KBUILD_VERBOSE：编译详细程度（Kernel Build）   |
|                         |        `ifneq (A, B)``endif`         |                      判断 A 不等于 B                      |    `ifneq ($(ARCH),arm)``  cross-arch := aarch64``endif`     |           ARCH：架构（Architecture）            |
|                         |          `ifdef VAR``endif`          |                      判断变量已定义                       |             `ifdef KBUILD_VERBOSE``  Q =``endif`             |         ifdef：if defined（如果已定义）         |
|                         |         `ifndef VAR``endif`          |                      判断变量未定义                       |     `ifndef KBUILD_VERBOSE``  KBUILD_VERBOSE = 0``endif`     |      ifndef：if not defined（如果未定义）       |
|      四、模式规则       |              `% 通配符`              |              匹配任意字符串（模式规则核心）               | `%_defconfig: scripts/kconfig/conf``  $(Q)$< --defconfig=arch/$(ARCH)/configs/$@ $(Kconfig)` | %_defconfig：所有默认配置目标（default config） |
|      五、自动变量       |                 `$@`                 |                   代表规则的目标文件名                    |      `u-boot.bin: u-boot``  $(OBJCOPY) -O binary $< $@`      |           $@ = u-boot.bin（目标文件）           |
|                         |                 `$<`                 |                代表规则的第一个依赖文件名                 |                           同上示例                           |          $< = u-boot（第一个依赖文件）          |
|                         |                 `$^`                 |                 代表规则的所有依赖文件名                  |      `u-boot: $(head-y) $(libs-y)``  $(LD) -T $^ -o $@`      |         多依赖场景使用，U-Boot 中较少见         |
|                         |                 `$?`                 |               代表比目标新的所有依赖文件名                |            `depend: $?``  $(CC) -M $? -o .depend`            |               依赖更新时触发编译                |
|      六、函数调用       |    `$(call 函数名, 参数1, 参数2)`    |                      调用自定义函数                       | `define debug-print``  @echo "【调试】$(1) = $(2)"``endef``$(call debug-print, ARCH, $(ARCH))` |    call：调用，U-Boot 高频用 if_changed 函数    |
|                         |            `$(info 内容)`            |                打印信息到控制台（调试用）                 |           `$(info ARCH = $(ARCH))`（打印架构信息）           |             info：打印信息，无警告              |
|                         |          `$(warning 内容)`           |                   打印警告信息到控制台                    | `$(warning CROSS_COMPILE is empty!)`（警告：交叉编译器为空） |          warning：警告，编译时高亮显示          |
|                         |           `$(shell 命令)`            |                 执行 Shell 命令并返回结果                 |       `DATE := $(shell date +%Y%m%d)`（获取当前日期）        |               shell：执行系统命令               |
| 七、文件路径 / 匹配函数 |        `$(wildcard 匹配规则)`        |         查找符合规则的文件 / 目录（返回文件列表）         |    `SRC_FILES := $(wildcard arch/arm/cpu/armv7/mx6/*.c)`     |    wildcard：通配查找，U-Boot 找源码文件核心    |
|                         |          `$(dir 路径列表)`           |            提取路径中的目录部分（去掉文件名）             | `SRC_DIRS := $(dir $(SRC_FILES))` → 得到 `arch/arm/cpu/armv7/mx6/` |         dir：提取目录，整理编译目录时用         |
|                         |         `$(notdir 路径列表)`         |            提取路径中的文件名部分（去掉目录）             | `SRC_NAMES := $(notdir $(SRC_FILES))` → 得到 `mx6ull.c mx6sll.c` |        纠正笔误：非 `nodir`，是 `notdir`        |
|                         | `$(patsubst 原模式, 新模式, 字符串)` |               模式替换（批量改后缀 / 路径）               | `OBJ_FILES := $(patsubst %.c, %.o, $(SRC_FILES))`（.c 转 .o） |    patsubst：pattern substitute（模式替换）     |
|                         | `$(subst 旧字符串, 新字符串, 目标)`  |              字符串替换（简单替换，无通配）               | `OBJ_PATH := $(subst arch/, obj/, $(SRC_DIRS))`（arch/ 转 obj/） |   subst：substitute（替换），比 patsubst 简单   |
|   八、过滤 / 筛选函数   |   `$(filter 匹配模式, 字符串列表)`   |                   筛选符合模式的字符串                    | `ARM_LIBS := $(filter arch/arm/%, $(libs-y))`（只保留 arm 架构库目录） |         filter：过滤，适配不同架构时用          |
|                         | `$(filter-out 匹配模式, 字符串列表)` |            过滤掉符合模式的字符串（反向筛选）             | `OTHER_LIBS := $(filter-out arch/arm/%, $(libs-y))`（去掉 arm 架构库目录） |      filter-out：反向过滤，裁剪编译项时用       |
|      九、循环函数       |  `$(foreach 变量, 列表, 执行语句)`   |               遍历列表，对每个元素执行语句                | `DIRS := lib arch/arm``OBJ_DIRS := $(foreach dir, $(DIRS), $(dir)/obj)` |       foreach：循环，批量创建输出目录时用       |
|      十、内置变量       |               `VPATH`                |            指定依赖文件的搜索路径（Make 内置）            |      `VPATH := $(srctree)/arch/arm/lib:$(srctree)/lib`       |        VPATH：搜索路径，跨目录找源码时用        |
|                         |               `CURDIR`               |               Make 当前工作目录（绝对路径）               |                    `srctree := $(CURDIR)`                    |      CURDIR：current directory（当前目录）      |
|                         |           `MAKEFILE_LIST`            |                当前已加载的 Makefile 列表                 | `TOP_MAKEFILE := $(firstword $(MAKEFILE_LIST))`（获取顶层 Makefile 路径） |          少用，定位顶层 Makefile 时用           |
|                         |         `CC`/`LD`/`OBJCOPY`          |     Make 内置工具变量（编译器 / 链接器 / 二进制转换）     |  `$(CC) -c $(CFLAGS) $< -o $@``$(OBJCOPY) -O binary $< $@`   |  CC：C 编译器，LD：链接器，OBJCOPY：二进制转换  |
|  十一、高频 Shell 命令  |              `uname -m`              |          获取主机 CPU 架构（x86_64/arm/aarch64）          | `HOST_ARCH := $(shell uname -m)``ifeq ($(HOST_ARCH),x86_64)` |   uname -m：machine（机器架构），适配主机环境   |
|                         |              `uname -n`              |                  获取主机名（hostname）                   |       `HOST_NAME := $(shell uname -n)`（用于日志输出）       |    uname -n：nodename（节点名），U-Boot 少用    |
|                         |              `uname -r`              |         获取主机内核版本（如 5.15.0-78-generic）          |  `HOST_KERNEL := $(shell uname -r)`（适配不同内核编译规则）  |          uname -r：release（内核版本）          |
|                         |    `sed 's/旧字符串/新字符串/g'`     | 文本替换（核心用法） sed 核心是 `s/旧/新/g`；g = 全局替换 |           `HOST_ARCH := $(shell echo $(HOST_ARCH)            |        sed 's/i.86/x86/g')`（i386→x86）         |
|                         |     `sed -e '命令1' -e '命令2'`      |  多命令执行                         -e：执行多个编辑命令  |           `HOST_ARCH := $(shell echo $(HOST_ARCH)            | sed -e 's/[A-Z]/\L&/g' -e 's/x86_64/amd64/g')`  |
|                         |           `tr [A-Z] [a-z]`           | 大小写转换（转小写）tr：translate（转换），比 sed 更高效  |             `ARCH_LOWER := $(shell echo $(ARCH)              |                tr [A-Z] [a-z])`                 |
|                         |           `tr [a-z] [A-Z]`           | 大小写转换（转大写）    定义宏时用（如 #define ARCH_ARM） |             `ARCH_UPPER := $(shell echo $(ARCH)              |                tr [a-z] [A-Z])`                 |
|                         |            `type -t 命令`            |            判断命令类型（alias/function/file）            | `CC_TYPE := $(shell type -t $(CC))``ifeq ($(CC_TYPE),file)`  |     type -t：type（类型），校验工具是否存在     |
|                         |           `mkdir -p 目录`            |          递归创建目录（不存在则建，存在不报错）           |     `$(shell mkdir -p $(OBJ_DIRS))`（创建编译输出目录）      |       mkdir -p：parent（父目录），必加 -p       |
|                         |            `rm -rf 路径`             |             强制递归删除文件 / 目录（无提示）             |          `clean:``  $(Q)rm -rf obj/ *.o u-boot.bin`          |   rm -rf：r = 递归，f = 强制，clean 核心命令    |
|                         |           `cp -f 源 目标`            |               强制复制文件（覆盖已有文件）                |      `$(shell cp -f configs/imx6ull_defconfig .config)`      |     cp -f：force（强制），复制配置文件时用      |
|                         |     `find 目录 -name "匹配规则"`     |                       递归查找文件                        | `DTS_FILES := $(shell find arch/arm/dts -name "*.dts")`（找所有设备树文件） |     find：递归查找，找设备树 / 驱动文件时用     |

------

## 补充 1：Shell 命令易错点纠正

表格







|     错误用法     |     正确用法      |               错误原因               |
| :--------------: | :---------------: | :----------------------------------: |
| `sed -d s/旧/新` | `sed 's/旧/新/g'` | sed 无 `-d` 参数，核心是 `s`（替换） |
|   `nodir 路径`   | `$(notdir 路径)`  |      拼写错误，正确是 `notdir`       |
|   `tr A-Z a-z`   | `tr [A-Z] [a-z]`  |        缺少中括号，语法不规范        |

## 补充 2：核心应用场景

1. **主机环境适配**：`uname -m`/`type -t` 判断主机架构、校验工具是否存在，保证编译脚本跨平台；
2. **文本处理**：`sed`/`tr` 统一架构名 / 文件路径，`find`/`mkdir` 管理源码 / 输出文件；
3. **编译校验**：`type -t` 检查交叉编译器、mkimage 等工具，避免编译失败；
4. **路径整理**：`dirname`/`basename`/`dir`/`notdir` 提取脚本 / 文件路径，适配不同目录结构。

## 补充 3：速查表使用技巧

1. **优先记高频项**：`?=`、`+=`、`%_defconfig`、`$@`/`$<`、`sed 's/旧/新/g'`、`wildcard` 是 U-Boot 顶层 Makefile 出现最多的，优先掌握；
2. **调试技巧**：看不懂变量值时，加 `$(info VAR = $(VAR))` 打印，或用 `make V=1` 看完整编译命令；
3. **语法对照**：遇到 U-Boot Makefile 语句，先定位 “变量赋值 / 条件判断 / 函数调用” 类别，再对照速查表解读。