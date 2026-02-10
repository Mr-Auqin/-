# IMX6ULL Linux BSP/Bring-up 6个月学习计划（上海/杭州原厂求职版）

# 一、核心求职说明（原厂高薪+双休）

## 1.1 求职核心目标

- 目标岗位：芯片原厂 BSP工程师 / Bring-up工程师 / 底层驱动开发工程师

- 目标城市：上海、杭州（优先双休岗位）

- 薪资预期：22k~35k/月（3-5年经验，匹配4年MCU+Linux BSP能力）

- 核心诉求：双休、薪资提升、能独立完成板级Bring-up

## 1.2 原厂招聘核心要求（适配你的学习方向）

无需一开始精通，重点掌握以下能力，即可匹配原厂招聘标准：

- 熟悉ARM架构（重点：启动流程、异常模式、DDR初始化）

- 精通Linux驱动模型（字符驱动、platform平台驱动）

- 精通设备树DTS（编写、修改、解析，原厂必考）

- 能移植U-Boot、调试DDR/时钟/串口（Bring-up核心）

- 能移植Linux内核、裁剪配置、解决启动问题

- 具备基础硬件调试能力（示波器、J-Link、串口调试）

## 1.3 你的核心优势（对标原厂求职者）

- 4年MCU开发经验，具备扎实的硬件底层认知（优于80%应届生/转行者）

- 已入门Linux字符驱动，能独立编写驱动+用户层测试程序

- 明确学习重点（platform、设备树、U-Boot、Bring-up），不盲目学习

- 具备问题复盘意识，能主动发现学习缺口，适配原厂工程师素养

## 1.4 关键提醒

核心逻辑：MCU转Linux BSP是国内嵌入式最值钱的转型，你走的是上坡路——难，但越走越宽、越走越贵。重点攻克「platform驱动+设备树+U-Boot+Bring-up」，半年内可稳稳拿到上海/杭州原厂面试机会，实现双休+涨薪。

# 二、整体学习规划（6个月总览）

|阶段|时间|核心学习内容|阶段目标|产出物|
|---|---|---|---|---|
|第一阶段|第1~4周|字符驱动+platform平台驱动+设备树+GPIO/中断+内核调试|掌握Linux驱动核心，具备原厂BSP基础能力|2个万能驱动模板、1个可演示项目、设备树笔记|
|第二阶段|第5~10周|U-Boot完整移植（启动流程、DDR、时钟、MMC、引导内核）|能独立移植U-Boot到IMX6ULL，调通核心硬件|可启动U-Boot、DDR调试笔记、U-Boot启动流程图|
|第三阶段|第11~14周|Linux内核启动流程、裁剪、移植、设备树精通|能独立编译、裁剪内核，解决启动常见问题|可启动内核镜像、内核启动流程图、设备树精通笔记|
|第四阶段|第15~22周|板级Bring-up实战（最小系统+外设+稳定性测试）|能独立完成IMX6ULL板级Bring-up，跑通核心外设|完整Bring-up项目、外设驱动、稳定性测试报告|
|第五阶段|第23~26周|面试题背诵、简历包装、模拟面试、原厂投递|拿到3+原厂面试机会，成功入职双休高薪岗位|面试题库、优化版简历、项目介绍话术|
# 三、分阶段每日细化任务（第1~8周，核心重点）

## 第一阶段：Linux驱动核心（第1~4周）

### 第1周：字符设备驱动彻底吃透

#### 周一

- 复习核心概念：主设备号、次设备号的作用与区别

- 复习cdev、class、device四件套的初始化与注销流程

- 不看任何参考，手写一遍chrdevbase驱动框架（重点实现open、release函数）

- 编译驱动，确保无语法错误，生成.ko文件

#### 周二

- 在chrdevbase驱动中实现read函数，核心调用copy_to_user接口

- 编写简单用户层测试APP，实现“读取驱动内核数据”功能

- 测试验证：insmod加载驱动，运行APP，查看是否能成功读取数据

- 调试解决可能出现的错误（如数据拷贝失败、设备节点未创建）

#### 周三

- 在chrdevbase驱动中实现write函数，核心调用copy_from_user接口

- 完善用户层测试APP，增加“向驱动写入数据”功能

- 测试验证：运行APP写入数据，查看驱动日志（dmesg）是否打印写入内容

- 优化代码：增加数据长度判断，避免缓冲区溢出

#### 周四

- 学习devm自动释放机制的核心原理，理解其与手动释放的区别

- 修改驱动，将设备号、cdev、class、device的申请/注销，替换为devm自动管理模式

- 完善错误处理逻辑，每个资源申请失败后，实现正确的资源回滚

- 反复测试：insmod加载、rmmod卸载，查看dmesg日志，确认无资源泄漏

#### 周五

- 完善用户层测试APP，支持“read”“write”两个命令参数（如./test read、./test write "hello"）

- 整理字符驱动万能模板，注释清晰，保存为chrdev_template.c（面试可直接参考）

- 画一张字符驱动框架流程图，标注核心模块（设备号、cdev、file_operations、devm等）

- 总结本周知识点，记录遇到的问题及解决方法

### 第2周：platform平台驱动（BSP灵魂，原厂必考）

#### 周一

- 理解platform总线、设备、驱动的三者关系（总线匹配设备与驱动）

- 学习platform_driver结构体的核心成员（probe、remove、driver、of_match_table等）

- 查阅内核源码，分析简单的platform驱动实例，理解probe函数的调用时机

- 整理platform驱动的核心工作流程，做好笔记

#### 周二

- 编写一个最精简的platform驱动模板，重点实现probe、remove函数

- probe函数中打印调试信息，remove函数中打印卸载信息

- 添加模块宏定义（MODULE_LICENSE、module_init、module_exit等）

- 编译驱动，加载/卸载，查看dmesg日志，确认probe、remove函数正常调用

#### 周三

- 学习of_match_table的作用，掌握compatible匹配规则

- 修改platform驱动，添加of_match_table成员，指定自定义的compatible值（如"myplatform,test"）

- 修改IMX6ULL设备树，添加一个与驱动compatible匹配的设备节点

- 编译设备树、烧录，加载驱动，验证设备树与驱动是否成功匹配（probe函数执行）

#### 周四

- 将第1周写的chrdevbase字符驱动，重构成platform驱动版本

- 核心修改：将字符驱动的初始化逻辑（设备号、cdev等）迁移到probe函数中

- 将字符驱动的注销逻辑，迁移到remove函数中

- 实现从设备树中获取简单的设备信息（如设备名称），并打印调试日志

#### 周五

- 完成三合一驱动：platform驱动 + 设备树 + 字符驱动（支持read/write功能）

- 测试验证：加载驱动、运行用户层APP，确认读写功能正常，驱动可正常卸载

- 整理platform万能驱动模板，注释清晰，保存为platform_template.c（面试核心参考）

- 总结本周知识点，重点记录platform与字符驱动的区别、设备树匹配的核心要点

### 第3周：设备树DTS精通（原厂必考）

#### 周一

- 系统学习DTS语法：节点的创建、属性的定义、引用（&节点名）、label的使用

- 分析IMX6ULL官方设备树：imx6ull-14x14-evk.dts（板级设备树）、imx6ull.dtsi（芯片级设备树）

- 理解dts与dtsi的关系（dtsi是通用模板，dts是板级定制，可通过#include引用）

- 记录常见的设备树属性（compatible、reg、status、pinctrl-0等）的含义

#### 周二

- 在IMX6ULL设备树中，添加一个自定义设备节点（如led节点）

- 为自定义节点添加核心属性：compatible（与platform驱动匹配）、reg、status="okay"

- 编译设备树：make dtbs，生成新的imx6ull-14x14-evk.dtb

- 烧录设备树到开发板，启动后查看/sys/firmware/devicetree/base/目录，确认自定义节点存在

#### 周三

- 学习pinctrl子系统的作用，理解pinctrl配置的核心（引脚复用、电气属性）

- 在设备树中，为自定义led节点配置pinctrl属性，指定LED对应的GPIO引脚

- 配置GPIO的电气属性（如拉上、下拉、驱动强度）

- 编写简单的测试代码，在驱动中通过of_find_node_by_path获取自定义节点，验证pinctrl配置

#### 周四

- 学习设备树中断属性的配置方法：interrupts（中断号、中断触发方式）、interrupt-parent（中断控制器）

- 在自定义设备节点（如key节点）中，添加中断属性，指定按键对应的中断

- 学习中断控制器节点的配置，理解中断号的映射关系

- 修改驱动，尝试从设备树中解析中断属性，获取中断号

#### 周五

- 完善platform驱动，实现从设备树中获取三类核心资源：GPIO、中断、时钟

- GPIO：通过gpiod_get接口获取，配置为输出/输入

- 中断：通过of_irq_get接口获取中断号，注册中断

- 时钟：通过clk_get接口获取，启用时钟

- 输出设备树笔记（面试必背），整理常见属性、配置方法、驱动解析接口

### 第4周：GPIO + 中断 + 内核调试 + 锁

#### 周一

- 深入学习GPIO子系统，重点掌握gpiod系列接口（推荐使用，适配设备树）

- 掌握gpiod_get（获取GPIO）、gpiod_direction_output（设置为输出）、gpiod_set_value（设置GPIO电平）

- 掌握gpiod_direction_input（设置为输入）、gpiod_get_value（获取GPIO电平）

- 编写简单测试驱动，控制LED亮灭，验证gpiod接口的使用

#### 周二

- 学习中断的核心概念：中断号、中断触发方式（上升沿、下降沿、双边沿）

- 掌握request_irq函数的使用，注册中断服务函数

- 理解中断上下文的概念，知道中断上下文不能做的操作（如睡眠、耗时操作）

- 编写按键中断驱动，实现按键按下时触发中断，打印调试信息

#### 周三

- 学习中断下半部机制：tasklet、工作队列（解决中断上下文不能做耗时操作的问题）

- 掌握tasklet的初始化、注册、调度方法，编写tasklet处理函数

- 掌握工作队列的初始化、提交方法，编写工作处理函数

- 修改按键中断驱动，将耗时操作（如打印详细信息）放到tasklet/工作队列中执行

- 学习定时器的使用，实现定时触发某个操作（如定时翻转LED电平）

#### 周四

- 学习内核锁机制的作用：解决多进程/多中断访问共享资源的冲突问题

- 掌握自旋锁（spinlock_t）的使用：spin_lock、spin_unlock，理解其适用场景（中断上下文、耗时短）

- 掌握互斥锁（mutex）的使用：mutex_lock、mutex_unlock，理解其适用场景（进程上下文、耗时长）

- 修改之前的驱动，添加自旋锁/互斥锁，保护共享缓冲区（如readbuf、writebuf）

- 测试验证：多进程同时读写驱动，确认无数据错乱问题

#### 周五

- 综合实战项目：实现「platform + 设备树 + 按键中断 + LED控制」完整驱动

- 功能要求：按键按下（中断触发），翻转LED电平，通过tasklet处理中断下半部

- 驱动从设备树获取LED GPIO、按键GPIO、按键中断

- 编写用户层测试APP，可查看LED当前状态、手动控制LED亮灭

- 输出可写进简历的项目①，整理项目说明、驱动代码、测试步骤

## 第二阶段：U-Boot入门到能移植（第5~8周）

### 第5周：U-Boot基础与编译

#### 周一

- 获取IMX6ULL对应的U-Boot源码（推荐NXP官方源码或正点原子适配版）

- 理解U-Boot的核心作用：初始化硬件（最小系统）→ 加载Linux内核 → 引导系统启动

- 对比MCU的bootloader，梳理U-Boot与MCU bootloader的区别与联系

- 查看U-Boot源码目录结构，了解核心目录（arch、board、common、drivers等）的作用

#### 周二

- 在Ubuntu虚拟机中，搭建U-Boot编译环境（确保交叉编译器正常）

- 进入U-Boot源码目录，执行配置命令：make mx6ull_14x14_evk_defconfig

- 理解defconfig文件的作用：板级配置文件，指定U-Boot的适配参数

- 查看配置后的.config文件，简单分析核心配置项（如交叉编译器、板级信息）

#### 周三

- 执行交叉编译命令：make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j16

- 观察编译过程，解决可能出现的编译错误（如交叉编译器路径错误、依赖缺失）

- 编译完成后，找到生成的核心文件：u-boot.imx（IMX6ULL专用U-Boot镜像）

- 了解u-boot.imx与u-boot.bin的区别（u-boot.imx包含头部信息，适配IMX6ULL启动）

#### 周四

- 准备SD卡，通过fdisk工具分区（boot区FAT32，大小512M）

- 使用dd命令，将u-boot.imx烧录到SD卡的指定位置（如dd if=u-boot.imx of=/dev/sdb bs=1k seek=1）

- 将SD卡插入IMX6ULL开发板，设置启动模式为SD卡启动，连接串口

- 上电开发板，查看串口打印信息，确认U-Boot是否正常启动

#### 周五

- 熟悉U-Boot常用命令，逐一测试并记录效果：

- printenv：查看环境变量

- setenv：设置环境变量（如setenv bootdelay 3）

- saveenv：保存环境变量

- mmc info：查看MMC/SD卡信息

- ls mmc 0:1：查看SD卡boot区文件

- 总结本周知识点，记录U-Boot编译、烧录、启动过程中遇到的问题及解决方法

### 第6周：U-Boot启动流程（重点）

#### 周一

- 找到U-Boot的入口文件：arch/arm/cpu/armv7/start.S（汇编文件）

- 逐行分析start.S的核心逻辑：关闭MMU、关闭Cache、初始化栈、设置异常模式

- 理解U-Boot启动的第一句汇编指令的执行逻辑，掌握核心寄存器的配置（如SCTLR、SP）

- 整理start.S的执行流程，画简单的流程图

#### 周二

- 学习U-Boot第一阶段初始化：board_init_f（无DDR阶段）

- 理解board_init_f的作用：初始化最小系统（时钟、串口），为DDR初始化做准备

- 分析board_init_f函数的调用流程，查看其内部调用的核心函数（如timer_init、serial_init）

- 重点理解：此时DDR未初始化，代码运行在SRAM中，不能使用DDR空间

#### 周三

- 学习DDR初始化流程：board_ddr_init函数（IMX6ULL板级DDR初始化）

- 理解DDR初始化的核心：配置DDR控制器、时序参数、驱动强度

- 分析DDR初始化完成后，U-Boot如何将自身代码从SRAM拷贝到DDR中

- 学习U-Boot第二阶段初始化：board_init_r（DDR可用阶段），理解其调用时机

#### 周四

- 分析IMX6ULL板级初始化文件：board/freescale/mx6ullevk/mx6ullevk.c

- 重点查看board_init函数，了解板级专属的初始化逻辑（如GPIO、网口初始化）

- 理解U-Boot的板级适配思路：通过板级文件，适配不同的开发板硬件

- 修改mx6ullevk.c中的简单配置（如串口波特率），编译后烧录，验证修改效果

#### 周五

- 梳理U-Boot完整启动流程，从start.S → board_init_f → DDR初始化 → 代码拷贝 → board_init_r

- 画一张完整的U-Boot启动流程图，标注每个阶段的核心任务、运行空间（SRAM/DDR）

- 总结U-Boot启动的核心要点，重点记忆两个阶段的区别、DDR初始化的作用

- 测试验证：修改U-Boot启动logo（可选），编译烧录，确认启动正常

### 第7周：DDR与时钟初始化（Bring-up核心）

#### 周一

- 深入理解DDR的作用：程序运行的内存空间，U-Boot、Linux内核都需要在DDR中运行

- 查看IMX6ULL DDR控制器的 datasheet，了解核心寄存器的作用

- 分析U-Boot中DDR初始化相关代码：board/freescale/mx6ullevk/ddr.c

- 理解ddr_init函数的核心逻辑：配置DDR控制器、时序参数、阻抗匹配

#### 周二

- 修改DDR配置参数（如时序、驱动强度），编译U-Boot

- 烧录修改后的U-Boot，上电启动，查看串口打印的DDR信息（如DDR size）

- 测试DDR读写稳定性：使用U-Boot的mw、md命令，写入数据并读取验证

- 调试可能出现的DDR问题（如启动卡死、读写错误），调整配置参数

#### 周三

- 学习IMX6ULL时钟体系：CCM（时钟控制模块）、PLL（锁相环）、外设时钟

- 理解U-Boot时钟初始化的作用：为CPU、DDR、串口等外设提供稳定的时钟

- 分析U-Boot中时钟初始化代码：board/freescale/mx6ullevk/clk.c

- 掌握核心时钟的配置方法（如CPU时钟、DDR时钟）

#### 周四

- 学习U-Boot串口初始化流程：serial_init函数

- 理解串口初始化的核心：配置UART寄存器、波特率、数据位、停止位

- 修改U-Boot串口波特率（如从115200改为9600），编译烧录，验证串口通信正常

- 学习GPIO初始化流程：gpio_init函数，理解其在U-Boot启动中的作用

#### 周五

- 总结IMX6ULL最小系统启动三要素：时钟 → DDR → 串口

- 理解三个要素的先后顺序及相互关系：时钟先初始化，才能初始化DDR；DDR初始化完成，才能运行完整U-Boot；串口初始化完成，才能输出调试信息

- 整理DDR调试笔记（面试必问），记录DDR配置参数、常见问题及解决方法

- 综合测试：修改DDR时钟、CPU时钟，编译烧录，确认U-Boot启动正常、DDR读写稳定

### 第8周：U-Boot引导Linux内核

#### 周一

- 理解U-Boot引导Linux内核的核心逻辑：加载zImage（内核镜像）和dtb（设备树）到DDR，然后启动内核

- 学习U-Boot环境变量bootcmd的作用：存储U-Boot引导内核的命令序列

- 查看当前U-Boot的bootcmd配置（printenv bootcmd），分析每个命令的含义（如mmc read加载zImage和dtb）

- 整理bootcmd的常见命令（mmc、fatload、bootz等）

#### 周二

- 学习U-Boot环境变量bootargs的作用：向Linux内核传递启动参数（如根文件系统路径、控制台串口）

- 理解bootargs的常见参数（root、console、init等），掌握参数配置方法

- 修改bootargs参数（如指定根文件系统为SD卡），saveenv保存，重启开发板

- 查看Linux内核启动日志，确认bootargs参数是否生效

#### 周三

- 准备Linux内核镜像zImage和设备树dtb文件（可使用正点原子现成镜像，或自己编译）

- 将zImage和dtb文件拷贝到SD卡boot区

- 使用U-Boot命令，手动加载zImage和dtb到DDR指定地址（如fatload mmc 0:1 80800000 zImage）

- 执行bootz命令，引导Linux内核启动（如bootz 80800000 - 83000000）

#### 周四

- 调试U-Boot引导内核的常见问题：

- 内核卡死：检查zImage和dtb是否匹配、DDR地址是否正确、bootargs是否配置正确

- 串口无输出：检查bootargs中console参数是否正确、串口初始化是否正常

- 根文件系统挂载失败：检查bootargs中root参数、根文件系统是否正确烧录

- 确保能稳定引导Linux内核启动，看到shell提示符（root@imx6ull:~#）

#### 周五

- 优化U-Boot环境变量：配置bootcmd，实现自动加载zImage和dtb，自动引导内核启动

- 测试验证：上电后，U-Boot自动执行bootcmd，无需手动输入命令，成功启动Linux内核

- 输出可写进简历的项目②：U-Boot移植与Linux内核引导，整理移植步骤、配置参数、调试记录

- 总结第5~8周知识点，梳理U-Boot从编译、移植到引导内核的完整流程

# 四、后续阶段简要说明（第9~26周）

## 第9~10周：U-Boot进阶（MMC/EMMC、自定义命令）

- MMC/EMMC驱动调试，实现U-Boot识别EMMC

- 编写自定义U-Boot命令，实现特定功能（如LED控制）

- U-Boot环境变量备份与恢复，启动故障排查

## 第11~14周：Linux内核移植与精通

- 内核启动流程深入分析（head.S → start_kernel → rest_init）

- 内核配置与裁剪，生成最小可启动内核

- 设备树精通，适配IMX6ULL所有核心外设

- 内核Oops、panic问题定位与解决

## 第15~22周：板级Bring-up实战

- 最小系统Bring-up：电源、时钟、复位检查，U-Boot移植，DDR调通

- 外设Bring-up：网口、LCD、USB、I2C、SPI等外设调试

- 硬件调试：使用示波器、逻辑分析仪排查硬件问题

- 稳定性测试：24小时压测，解决死机、重启、掉电等问题，输出Bring-up报告

## 第23~26周：面试冲刺

- 背诵100道BSP/Bring-up高频面试题（U-Boot、内核、设备树、DDR等）

- 简历包装：突出IMX6ULL驱动、U-Boot、Bring-up项目经历

- 模拟面试：准备自我介绍、项目介绍，练习技术问答

- 上海/杭州原厂投递：优先投递双休岗位，复盘面试问题，优化表现

# 五、必备学习工具清单

- 硬件：IMX6ULL开发板、USB转串口模块、SD卡+读卡器、J-Link（推荐）、示波器（Bring-up必备）

- 软件：Ubuntu虚拟机（18.04/20.04）、交叉编译器（arm-linux-gnueabihf-）、VS Code（编写代码）、SecureCRT（串口调试）

- 资料：IMX6ULL datasheet、Linux内核源码、U-Boot源码、正点原子/韦东山教程

# 六、学习注意事项

- 不跳步、不急躁：每天按计划执行，学完一个知识点就敲代码验证，确保吃透
- 重视实战：驱动、U-Boot、内核的学习，必须编译、烧录、调试，不能只看不动手
- 做好笔记：每天总结知识点、遇到的问题及解决方法，面试时可快速复习
- 及时提问：遇到卡点、不知道要不要补充的知识，随时沟通，避免浪费时间
- 聚焦目标：始终围绕“原厂BSP/Bring-up”岗位，不学习无关内容，提高效率





# Auqin：想要和得到中间  还缺关键的两个字 做到

> （注：文档部分内容可能由 AI 生成）