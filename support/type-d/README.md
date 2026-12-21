# GENY 电能表测试台综合维修与调试技术手册

> **语言 / Language**：中文 | [English (README_EN.md)](./README_EN.md) | [← 返回支持文档总览](../README.md)

> 本文档整理自 [`GenyEEM/Doc`](https://github.com/GenyEEM/Doc.git) 仓库 `support/type-d/` 目录下的全部 21 份 PDF 维修指导书与配套说明文件，适用于 **YC-1893D** 等 GENY Type-D 电能表检定装置（测试台）的安装调试、故障诊断、部件更换与参数校准。

---

## 目录

1. [文档概述与工具准备](#1-文档概述与工具准备)
2. [安全须知与供电要求](#2-安全须知与供电要求)
3. [系统架构、核心板卡与指示灯速查](#3-系统架构核心板卡与指示灯速查)
4. [故障快速诊断与排查表](#4-故障快速诊断与排查表)
5. [分项检测与维修操作手册](#5-分项检测与维修操作手册)
6. [参数调节与校准](#6-参数调节与校准)
7. [VFD 键盘与误差显示器操作](#7-vfd-键盘与误差显示器操作)
8. [原文档勘误与缺失编号说明](#8-原文档勘误与缺失编号说明)
9. [附录：原始文件索引](#9-附录原始文件索引)

---

## 1. 文档概述与工具准备

- **典型机型**：`YC-1893D` 型电能表测试台（含单相 48 表位、三相 12 表位等配置）
- **配套参考标准表**：`SZ-03A-K6` 多功能标准电能表
- **VFD 显示型号**：`MTB1001`
- **常用维修工具与耗材**：
  - 真有效值数字万用表（如 `FLUKE 15B` / `FLUKE 117C`，需具备 AC/DC 电压档与二极管/三极管 `audion` 测试档，建议配备鳄鱼夹表笔）
  - 示波器（如 `MATRIX OSCILLOSCOPE MOS-620CH`, `20MHz`）
  - **`100–200W` 白炽灯泡**及灯座（用于市电输入限流保护与电压切换辅助判断）
  - 专用 3 键调试小键盘（Keypad v2.8，6-pin 接口）
  - 电位器调节工具、螺丝刀、绝缘胶带/标签、拍照记录设备

---

## 2. 安全须知与供电要求

> [!CAUTION]
> **防触电警告**：测试台断电后，散热器（`Radiator`）上的 `±30V`、`±50V` 端子仍存有残余电量（stored power）。在断开任何接线或拆装散热器之前，**必须先对电容放电**，防止触电。

> [!IMPORTANT]
> **拆装与上电保护铁律**：
> 1. 在进行任何板卡拆装或未知故障排查前，**必须在电源输入回路串联 `200W` 白炽灯泡**（`file17` / `file24`）。
> 2. 使用小键盘设置 `YC01-003-158` 主板时，**严禁在进入 Step 4 之前升压或升流**（`file23`）。
> 3. 三相 `158` 主板同步信号（`IN/OUT`）必须正确（A/C=`IN`，B=`OUT`），否则可能因不同步导致主板损坏（`file23`）。
> 4. 调整静态工作点时，晶体管基极对 `JD11/JD12` 直流电压绝对值**不得超过 `0.50V`**（`file20`）。

### 2.1 供电电缆规格与线色定义

来源：[Power supply requirement of test bench.md](./Power%20supply%20requirement%20of%20test%20bench.md)

| 测试台配置 | 推荐电缆规格 |
| --- | --- |
| 单相 48 表位（Single phase 48 positions） | **`5 × 1.5 mm²`** |
| 三相 12 表位（Three phase 12 positions） | **`5 × 4 mm²`** |

- **线色定义**：A 相（灰 `Grey`）、B 相（棕/咖啡 `Coffee`）、C 相（黑 `Dark`）、零线 N（蓝 `Blue`）、地线 PE（黄绿 `Green and yellow`）。

### 2.2 电源输入串联 `200W` 白炽灯限流保护

来源：[file17：In serial a lamp for protection.pdf](./file17%EF%BC%9AIn%20serial%20a%20lamp%20for%20protection.pdf)

电源侧均将 `A`、`B`、`C` 短接至 `L`（红线），`N` 接 `N`。测试台侧按端子排形式分为两种接法：

| 接线类型 | 端子排列（自下而上） | 测试台侧线色 | `200W` 白炽灯串联位置 |
| --- | --- | --- | --- |
| **Type 1** | `A`、`B`、`C`、`N`、`Nt/z`、`GND` | A 黄、B 绿、C 红、N/Nt/z/GND 黑 | **`N` 与 `Nt/z` 之间** |
| **Type 2** | `A`、`B`、`C`、`N`、`GND`、`NT2`、`NT1` | A 黄、B 绿、C 红、N/GND/NT2/NT1 黑 | **`NT1` 与 `NT2` 之间** |

**试运行判据**：
1. **开机瞬间**：正常情况下灯泡先亮 **`1–2` 秒**，随后变暗；若灯泡**持续常亮**，说明系统存在**短路**，严禁拆除灯泡直通。
2. **逐步升源测试**：短路排除后，保持串联灯泡，设定最大不超过 **`220V` / `1A`**，按 **`10%` → `50%` → `100%`** 三步递增；正常情况下灯泡亮度随输出增大而增强。

---

## 3. 系统架构、核心板卡与指示灯速查

### 3.1 系统信号流概览

```mermaid
flowchart LR
    PC["上位机 / VFD (MTB1001)"] <--> COMM["通信板 YC01-003-143"]
    COMM <--> MB["主板/发生反馈板 YC01-003-158-4"]
    KP["调试小键盘 (v2.8)"] --> MB
    MB -- "正弦波/过载信号" --> B187["驱动/保护板 YC01-003-187"]
    B187 --> B190["电源/功放板 YC01-003-190 / 193"]
    B190 --> PAU["散热器功率放大级 (TTC5200 / TTA1943)"]
    MB -- "16pin 自动控制线" --> B131["自动控制板 YC01-003-131-2"]
    B131 --> B130["继电器板 YC01-003-130-2"]
    PAU --> OUT["表位输出 / 匹配继电器"]
    B130 --> OUT
    OUT -- "4pin 采样反馈线" --> MB
```

### 3.2 核心 PCB 一览

| PCB 编号 | 名称 / 功能 | 关键备注 |
| --- | --- | --- |
| `YC01-003-158(-4)` | 主板 / 发生与反馈板（Generation feedback board） | 三相独立 ID：A=`220`、B=`221`、C=`222`；同步信号 A/C=`IN`、B=`OUT`；含 `L300`/`L100`/`L901` 与蜂鸣器 `SP901` |
| `YC01-003-187` | 功放驱动与过载保护调节板 | 装于散热器上方，含电位器 `W1 (500Ω)`（电压保护）、`W2 (500Ω)`（电流保护）；丝印 `U327/U328/UOUT`、`A327/A328/AOUT` |
| `YC01-003-190` | 电源板 / 功放相关板卡 | 整机无法开机时需重点排查连线与整流桥整流管 |
| `YC01-003-193A/B` | 功放电阻/功率管板 | 配 `50W0.4ΩJ` 铝壳电阻、`5W0.1ΩJ` / `5W0.11ΩJ` 水泥电阻及 `TTC5200`/`TTA1943` |
| `YC01-003-131(-2)` | 自动控制板 / 自动增益板 | 与 `130-2` 对接时须对齐左边缘与中间螺丝孔；含 `L1` 与蜂鸣器 `SP` |
| `YC01-003-130(-2)` | 继电器板（量程切换） | 接线最复杂，更换前务必拍照标记；丝印可见 `U0`、`P57.7V`、`S57.7V`、`K3/K4/K10/K15/K2A` |
| `YC01-003-143` | 通信板（Communication PCB） | 含两颗通信指示灯，发送指令时应同时闪烁 |
| `YC01-081` | 继电器控制板 | 机架黄灯常灭时排查项之一 |

### 3.3 `YC01-003-158-4`（2012.07.16）主板接口分布

来源：[file23](./file23%EF%BC%9AKeypad%20user%20manual%EF%BC%88Three%20phase%20158PCB%20replace%EF%BC%89v.2.8.4.pdf) 第 27 页标注图

- **板边上方（原图右侧）**：
  - `12pins voltage sine wave output`（电压正弦波输出）
  - `6pins DC±63V power supply`（主板主电源）
  - `12pins current sine wave output`（电流正弦波输出）
  - `8pins amplifier power supply AC26V DC38V`（放大器供电）
- **板边右侧（原图顶部）**：
  - `Overloaded protection 1&2`（过载保护接口 ×2）
  - `10pins D/A power supply DC5V DC±12V`（D/A 电源）
- **板边左侧（原图底部）**：
  - `16pins automatic control wire`（至 `131` 自动控制板）
  - `4pins voltage and current sampling wire`（电压/电流采样反馈）
- **板边底部（原图左侧，主芯片 `da3-2.8` / `da7-0.01°` 旁）**：
  - `Communication`（通信排线）
  - `keypad`（**6-pin** 调试小键盘接口）
  - `Communication 1&2`（通信小接口 ×2）

### 3.4 关键指示灯与蜂鸣器物理位置

来源：[file1：Indicaton light location of Test bench.pdf](./file1%EF%BC%9AIndicaton%20light%20location%20of%20Test%20bench.pdf)

| 位置 | 元件 / 指示灯 | 说明 |
| --- | --- | --- |
| `YC01-003-158-4` 主板右下侧（自左至右） | `L300`、`L100`、`L901` + `SP901` | `L300`=电流 D/A 或反馈故障；`L100`=电压 D/A 或反馈故障；`L901`=过载故障（紧邻黑色圆形蜂鸣器 `SP901`） |
| `YC01-003-130-2` 所插 `131-2` 子板上部 | `L1` + `SP` | 紧邻黑色圆形蜂鸣器（*注：`file1` p.2 标题误写为 `YC01-158 PCB`，实拍为 `130-2` 上插接的 `131-2` 子板*） |
| 测试台前面板（`YC-1893D`） | 红色 `OVER LOAD`、红色 `POWER` | 右侧为带灯红色船型电源开关 `ON (-)` / `OFF (o)` |
| 机架顶部三色灯柱（`NANZHOU LTA-205 W`） | 上红、中黄/橙、下绿 | 红=过载报警；黄=通信/控制或无输出；绿=电源正常 |

---

## 4. 故障快速诊断与排查表

### 4.1 按现象快速分流

```mermaid
flowchart TD
    START["测试台故障"] --> POWER{"能开机 / 绿灯亮吗?"}
    POWER -- "否" --> P1["查急停开关、总开关、保险丝、190板连线、整流桥、5V开关电源 (file25 Item 6/7/11)"]
    POWER -- "是" --> ALARM{"有蜂鸣声 + 红灯/L901/OVER LOAD?"}
    ALARM -- "是" --> A1["先串联200W灯泡 (file17)! 定位故障相 → 查 ±30/±50V 及切换 (file6/7/21) → 查功率管 (file13) → 查波形与187板 (file4/5)"]
    ALARM -- "否" --> LED{"158板 L100 / L300 常亮?"}
    LED -- "是" --> L1["L100查电压回路/采样/131-2/电源; L300查电流开路/匹配继电器/反馈/158电源 (file3/4/5/6/7/8/9/11/16/18)"]
    LED -- "否" --> YEL{"黄灯灭或亮但无输出?"}
    YEL -- "黄灯灭" --> Y1["查14P/4P连线、131-2 U1脚、+24V、081板、143通信板 (file15)"]
    YEL -- "黄灯亮无输出" --> Y2["查158电源 (file8) → D/A信号 (file16) → 功率管 (file13) → 功放保险丝"]
```

### 4.2 `YC-1893D` 指示灯与蜂鸣器综合故障排查表

来源：[file25：YC1893D model test bench solution guide book.pdf](./file25%EF%BC%9AYC1893D%20model%20test%20bench%20solution%20guide%20book.pdf)

| 序号 | 部件 | 指示灯 | 状态 | 蜂鸣器 | 故障描述 | 可能原因 | 排查与解决措施（括号内为原表交叉引用） |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| 1 | `YC01-003-158` | `L100` | 常亮 | — | 电压反馈过高导致保护 | 1. 电压功放输出开路<br>2. 无电压反馈信号<br>3. 电压量程继电器坏<br>4. `131-2` 坏<br>5. 电压功放电源故障<br>6. `158` 电源故障 | 1. 查电压功放输出至升压电路是否开路（`file.2`*缺失*）<br>2. 查 `131` 电压量程继电器与反馈线（[`file3`](#57-电压与电流采样反馈检查)）<br>3. 示波器查电压输出波形（[`file4`](#58-主板输出波形检查)）<br>4. 查 `158` 与 `187`、`193` 连线（[`file5`](#52-板间排线连接检查yc01-158--187--190)）<br>5. 更换 `131-2`<br>6. 查 `±50V`/`±30V` 及切换（[`file6,7`](#54-散热器供电与-30v50v-切换检查)）<br>7. 查 `158` 电源（[`file8`](#53-主板-yc01-003-158-4-电源检查)） |
| 2 | `YC01-003-158` | `L300` | 常亮 | — | 电流反馈过高导致保护 | 1. 电流回路开路<br>2. 量程/匹配继电器坏<br>3. 电流功放负载开路<br>4. 无电流反馈<br>5. `131-2` 坏<br>6. 电流功放或 `158` 电源故障 | 1. 查被检表插头与机架电流端子（[`file9`](#51-测试台开路与短路检查)）<br>2. 查电流量程继电器（`file.10`*缺失*）或匹配继电器（[`file11`](#56-匹配继电器检查)/[`file18`](#56-匹配继电器检查)）<br>3. 查电流功放输出开路（`file.2`*缺失*）与反馈线（`file.12`*缺失*，可参考 [`file3`](#57-电压与电流采样反馈检查)）<br>4. 示波器查电流波形（[`file4`](#58-主板输出波形检查)）<br>5. 查 `158`/`187`/`193` 连线（[`file5`](#52-板间排线连接检查yc01-158--187--190)）<br>6. 更换 `131-2`；查 `±50V`/`±30V` 及其切换（[`file6,7`](#54-散热器供电与-30v50v-切换检查)）<br>7. 查 `158` 电源（[`file8`](#53-主板-yc01-003-158-4-电源检查)） |
| 3 | `YC01-158` | `L901` | 常亮 | `SP901` 响 | 电压反馈过高触发过载保护 | 1. 功放电源故障<br>2. 功放三极管坏<br>3. 功放负载短路<br>4. `187` / `131-2` / `158` 坏 | 1. 先串联 `100–200W` 白炽灯保护（[`file17`](#22-电源输入串联-200w-白炽灯限流保护)）<br>2. 逐相断开电流/电压功放电源定位故障相（报警消失即该相故障）<br>3. 查 `±50V`/`±30V` 及切换（[`file6,7`](#54-散热器供电与-30v50v-切换检查)）<br>4. 查功放三极管（[`file13`](#55-功率放大器晶体管检测)）<br>5. 示波器查波形（[`file4`](#58-主板输出波形检查)）<br>6. 查 `187` 插头或更换 `187`/`131-2`/`158`（[`file5`](#52-板间排线连接检查yc01-158--187--190)） |
| 4 | `YC01-131-2` | `L1` | 常亮 | `SP` 响 | 电压反馈过高 | 同 Item 1、2 | 同 Item 1、2 |
| 5 | 面板 `Plate` | `Over-load` | 常亮 | `SP901` 响 | 过载保护动作 | 同 Item 3 | 同 Item 3 |
| 6 | 面板 `Plate` | `Power` | 常灭 | — | 程控电源保险丝熔断，或主开关/急停损坏 | 1. 指示灯坏<br>2. `5V` 开关电源坏<br>3. `190` 电源板坏 | 测指示灯、`Switching Mode Power Supply`、`190` 电源板、保险丝、总开关/急停开关及程控电源变压器 |
| 7 | 三色灯柱 | `Green` | 常灭 | — | 同 Item 6 | 同 Item 6*（原文误写 Item 5）* | 同 Item 6 |
| 8 | 三色灯柱 | `Yellow` | 常灭 | — | `131-2` 故障或无信号输出 | 1. `14p`/`4P` 线断开<br>2. `131-2`（原文 `YC01-132-2`）`U1` 脚无信号<br>3. `YC01-081` 坏<br>4. 通信故障 | 查 `14p`/`4p` 插件（`file.14`*缺失*）、测 `131-2` `U1` 脚信号、测 `+24V`、测 `081` 继电器板、查通信板通信（[`file15`](#510-通信检查)） |
| 9 | 三色灯柱 | `Red` | 常亮 | `SP901` 响 | 电压反馈过高 | 同 Item 3 | 同 Item 3 |
| 10 | 三色灯柱 | `Yellow` | 亮 | — | 无电流或电压输出 | 1. `158` 无 D/A 输出<br>2. 功放保险丝熔断 | 1. 查 `158` 电源（[`file8`](#53-主板-yc01-003-158-4-电源检查)）<br>2. 查 D/A 信号（[`file16`](#59-da-输出信号检查)）<br>3. 查功放三极管（[`file13`](#55-功率放大器晶体管检测)）<br>4. 确认以上正常后再更换功放保险丝 |
| 11 | 机架 `Rack` | 无显示 | — | — | 测试台无法开机 | 1. `YC01-003-190` 接线松动<br>2. 整流桥整流管损坏<br>3. 急停开关关闭 | 检查并重插 `190PCB` 连线；逐个检查整流管（原表误标 `file.18`） |

### 4.3 三相板卡互换法初步排查

来源：[file24：Initial trouble shuting.pdf](./file24%EF%BC%9AInitial%20trouble%20shuting.pdf)

在电源已串联保护灯泡的前提下，可将故障相与正常相的四大核心部件互换以快速锁定故障板：

| 部件 | 更换难度 | 关键注意事项 |
| --- | --- | --- |
| **散热器（`Radiator`）** | 较低 | **拆线前必须对 `±30V/±50V` 端子放电**，防止残余电量触电。 |
| **主板（`YC01-003-158`）** | 较低 | 每相有独立 ID（A=`220`、B=`221`、C=`222`），VFD 按 ID 控制。例如互换 A、C 相主板后，对 A 相升源会在标准表 C 相看到读数。定位后**务必将正常板换回原相**。 |
| **自动控制板（`YC01-003-131`）** | 较难 | `131` 背面连接器一侧被刻意切除，与 `130` 不能自然完全贴合；安装时必须**同时对齐 `131` 与 `130` 的左边缘以及 `131` 中间的螺丝孔**，否则会导致电流继电器误控与开路。 |
| **继电器板（`YC01-003-130`）** | 最耗时 | 接线复杂易接错，拆卸前务必**拍照、做标记**，并与正常相逐线比对。 |

---

## 5. 分项检测与维修操作手册

### 5.1 测试台开路与短路检查

来源：[file9：Test bench open and short circuit check.pdf](./file9%EF%BC%9ATest%20bench%20open%20and%20short%20circuit%20check.pdf)

1. **紧固被检表端子**：用螺丝刀逐一紧固被检电能表接线端子（例：`5(60)A 220V 50Hz`）。
2. **紧固大电流输出端子**：检查并紧固机架电流输出端子排 **`IL`**（绿线）与 **`IH`**（红线）。（旁侧小信号端子排可见 `FL`、`GND`、`FH`、`Iov`、`BA`、`PA`、`DA`）。
3. **排查电压端子误接短路**：电压插孔定义通常为 **`UA`（黄）、`UB`（绿）、`UC`（红）、`UN`（黑）**。重点检查是否存在以下常见错接：
   - 黄线误接至绿线端子；
   - 黄线误接至黑线端子；
   - 确保压接器上下对应、不交叉、不短路。

### 5.2 板间排线连接检查（`YC01-158 / 187 / 190`）

来源：[file5：Wiring connection check beteween YC01-158,187,190.pdf](./file5%EF%BC%9AWiring%20connection%20check%20beteween%20YC01-158,187,190.pdf)

目视并手检以下三处白色排线插座是否插紧、无松脱：
1. **`YC01-158` ↔ `YC01-187`**：主板边缘 2 个白色插座经扁平排线连接至散热器顶部 `YC01-187` 的 2 个白色插座。
2. **`YC01-187` ↔ `YC01-190`（顶部）**：`YC01-187` 朝向散热器内部的 2 个白色排线插座（两插座间另有红/绿双针插头）。
3. **`YC01-187` ↔ `YC01-190`（侧面）**：功放侧面（白色水泥功率电阻列旁）的白色排线插座。

### 5.3 主板 `YC01-003-158-4` 电源检查

来源：[file8：YC01-003-158-4 Power supply check.pdf](./file8%EF%BC%9AYC01-003-158-4%20Power%20supply%20check.pdf)

- **接地端**：万用表黑表笔鳄鱼夹接 `YC01-158` 板中下部滤波电容附近的接地端子。

| 供电分区 | 测点位置 | 标称电压 | 文档实测参考值（`FLUKE 15B`） |
| --- | --- | --- | --- |
| D/A 与反馈部分 | 板左下角电容与排线附近 | `DC +12V` | `11.92 V DC` |
| D/A 与反馈部分 | 板左下角电容与排线附近 | `DC -12V` | `-12.02 V DC` |
| D/A 与反馈部分 | 板左下角电容与排线附近 | `DC +5V` | `04.95 V DC` |
| 波形发生部分 | 板右上角白色扁排插座附近 | `AC 15V` | `14.42 V AC` |
| 波形发生部分 | 板右上角白色扁排插座附近 | `AC 25V` | `24.82 V AC` |
| 波形发生部分 | 板右上角白色扁排插座附近 | `DC +32V` | `31.89 V DC` |
| 主板主电源 | 板右下角排线入口附近 | `DC +63V` | `059.2 V DC` |
| 主板主电源 | 板右下角排线入口附近 | `DC -63V` | `-059.4 V DC` |

### 5.4 散热器供电与 `±30V/±50V` 切换检查

来源：[file21](./file21%EF%BC%9ARaidator%20power%20supply%20check.pdf)、[file6，7](./file6%EF%BC%8C7%EF%BC%9APower%20amplifier%20%C2%B130V%20and%20%C2%B150V%20power%20interchange%20check.pdf)

#### (1) 散热器直流供电测量（`file21`）
测量散热器端板 `±30V`、`±50V` 端子（*注意：不同批次端板丝印排列可能不同，测量前请核对实物标识*）：

| 端子 | 文档说明约值 | 实拍读数（`FLUKE 15B`） |
| --- | --- | --- |
| `DC +30V` | 约 `+31V` | `31.37 V DC` |
| `DC -30V` | 约 `-31V` | `-31.33 V DC` |
| `DC +50V` | 约 `+59V` | `059.0 V DC` |
| `DC -50V` | 约 `-57V` | `-057.5 V DC` |

#### (2) `±30V` / `±50V` 自动切换检查（`file6, 7`）
功放内部左右对称布置 **电压放大侧（`voltage-amplify`）** 与 **电流放大侧（`current-amplify`）**（`YC01-003-193B`），两端测点对称、极性相反。散热器端板端子排从左至右可见：`Vout`、`Iout`、`0V`、`+50V`、`+30V`、`-50V`、`-30V`、`N`、接地/L。

- **常规测量**：黑表笔接端板 `0V`，红表笔测 PCB 上对应测点（`5W0.1ΩJ` 附近）。轻/正常负载约 `DC 30V`，随负载加重升至接近 `50V`。
- **电压侧辅助判断法**：在电压输出端串联一个 `200W` 灯泡，输出设为 `220V`。若标准表读数停留在约 **`40V`** 而非 `220V`，则说明电压侧电源切换异常。
- **电流侧判断法**：将电流回路开路（`Open circuit`），设定电流输出 **`1mA`**。正常情况下测点电压应稳定上升至接近 **`50V`**。

### 5.5 功率放大器晶体管检测

来源：[file13：Power amplifier transistor check.pdf](./file13%EF%BC%9APower%20amplifier%20transistor%20check.pdf)

将万用表置于 **`audion mode`（二极管/三极管测试档）**，按散热器上下两部分（上半部 **`power source`**，下半部 **`amplifier`**）分别检测：

| 晶体管型号（按标准器件与 `file13` p.2） | 表笔接法（原文记录） | `Power source` 正常读数 | `Amplify` 正常读数 |
| --- | --- | --- | --- |
| **`C5200`（NPN）** | 黑表笔接中间 `base` 脚 | 左脚 **`0.4V`**，右脚 **`0V`** | 左脚 **`0.4V`**，右脚 **`0.4V`** |
| **`A1943`（PNP）** | 红表笔接中间 `base` 脚 | 左脚 **`0.4V`**，右脚 **`0V`** | 左脚 **`0.4V`**，右脚 **`0.4V`** |

> [!WARNING]
> **勘误与极性提示**：`file13` p.1 照片将左右两侧标反（写成 `PNP 5200` / `NPN 1943`），按东芝器件规范与该文档 p.2，`2SC5200`/`TTC5200` 为 **NPN**、`2SA1943`/`TTA1943` 为 **PNP**。另原文表笔极性与常见数字万用表（红表笔为正）习惯相反，若实测显示 `OL` 请对调表笔确认。

### 5.6 匹配继电器检查

来源：[file11](./file11%EF%BC%9AMatching%20relay%20check.pdf)、[file18](./file18%EF%BC%9AMatching-relay%20check.pdf)

- **型号规格**：`CLION HHC71B` / `JQX-38F`，`40A-AC1`，`DC24V`，`40AMPS 3POLES DT`（位于**电源箱顶部**，由 **`YC01-003-158`** 检测到负载条件后发出吸合指令）。
- **动作原理**：仅在**重载条件**下吸合（`on`），使散热器/功放切换至更高供电电压以提升带载能力。
- **量化参考阈值**（12 表位测试台带载实测）：
  - 电流升至 **`79A`** → 吸合至 **`on`** 位置；
  - 电流降回 **`76A`** → 释放至 **`off`** 位置（`76A–79A` 为切换临界区间）。
- **异常表现**：
  - **吸合过早（轻载即动作）**：轻载下发生器异常剧烈发热。
  - **不吸合/动作过晚（重载不动作）**：发生器带不起全部表位，电压或电流达不到设定值。

### 5.7 电压与电流采样反馈检查

来源：[file3：Voltage and current sampling feedback check （update at ：20160223）.pdf](./file3%EF%BC%9AVoltage%20and%20current%20sampling%20feedback%20check%20%EF%BC%88update%20at%20%EF%BC%9A20160223%EF%BC%89.pdf)

- **工具**：数字万用表（**AC 电压档**）。
- **接线**：黑表笔接 `YC01-003-158-4` 底部左侧排针参考地；红表笔接主板顶部 4-pin 采样排线附近对应测试点。

| 测试项 | 测试条件 | 正常参考值 | 文档实测示例 | 注意事项 |
| --- | --- | --- | --- | --- |
| 电压采样反馈 | 满载（`full loaded`） | **`AC 1V`**（与输出电压成正比） | `0.976 V AC` | 务必拧紧电源箱内部红色电压采样接线端子排（可见 `220V`、`5V`） |
| 电流采样反馈 | `5A`、`10A` 工况 | **`AC 1.2V`** | — | — |

### 5.8 主板输出波形检查

来源：[file4：YC01-003-158-4 PCB current & voltage output wave form check.pdf](./file4%EF%BC%9AYC01-003-158-4%20PCB%20current%20%26%20voltage%20output%20wave%20form%20check.pdf)

- **工具**：示波器（`MOS-620CH`）+ 数字万用表（AC 电压档）。
- **测试条件**：常规负载 **`220V`、`10A`** 输出。

| 测试点 | 位置 | 正常波形 | 正常电压 |
| --- | --- | --- | --- |
| 电压输出测试点 | 主板下方 `12-pin` 电压输出排线附近 | 标准正弦波 | 约 **`AC 26V`**（实测 `26.22 V AC`） |
| 电流输出测试点 | 主板右侧边缘输出测试点 | 标准正弦波 | 约 **`AC 26V`**（与电压测点相似） |

### 5.9 D/A 输出信号检查

来源：[file16：Current & Voltage DA check.pdf](./file16%EF%BC%9ACurrent%20%26%20Voltage%20DA%20check.pdf)

- **适用症状**：无法升压/升流且**无蜂鸣声**（仅过载才有蜂鸣），`L100` 或 `L300` 点亮。需同时检查 D/A 与散热器 `±30V/±50V` 电源。
- **测试条件**：功率源升至 **`220V, 1A`**。
- **公共接地**：黑表笔接主板 **`JD11` 或 `JD12`**（`X04` / `LAD1` / `LB01` 附近）。

| 测试项 | 测点位置 | 正常 AC 值 | 正常 DC 值 | 文档实测参考 |
| --- | --- | --- | --- | --- |
| Voltage D/A | `RA01` / `CA01` / `ICAD1` 附近 | 约 **`1.2 V AC`** | 约 **`0 V DC`** | `1.026 V AC` / `-0.007 V DC` |
| Current D/A | `CB03` / `RB03` / `IC301` 附近 | 约 **`1.2 V AC`** | 约 **`0 V DC`** | `1.183 V AC` / `-0.006 V DC` |

**技术支持回传记录表模板**：

| `In 220V, 1A condition` | `VAC` | `VDC` |
| --- | --- | --- |
| `Voltage test point` | | |
| `Current test point` | | |

### 5.10 通信检查

来源：[file15：Communication check between the YC01-003-158PCB and the communication PCB.pdf](./file15%EF%BC%9ACommunication%20check%20between%20the%20YC01-003-158PCB%20and%20the%20communication%20PCB.pdf)

1. 通过 VFD 键盘或上位机发送指令。
2. 观察通信板 **`YC01-003-143PCB`** 上的**两颗指示灯**：
   - **正常**：两颗指示灯同时开始闪烁。
   - **异常**：两灯均不闪，或只有其中一颗闪烁。
3. 若发生故障，查看 VFD 屏幕提示的具体故障相别（例：第二行显示 `ERROR ub`，指示 B 相电压故障）。

---

## 6. 参数调节与校准

### 6.1 过载保护电平调节

来源：[file19：Overload protection level of power source.pdf](./file19%EF%BC%9AOverload%20protection%20level%20of%20power%20source.pdf)

- **工具**：数字万用表 **`VDC`** 档。
- **测点（`YC01-003-158`）**：
  - 电压保护：**`XSUG1` 第 12 脚（`No.12 pin`）** 对 `ground`；
  - 电流保护：**`XSAG1` 第 12 脚（`No.12 pin`）** 对 `ground`。
- **电位器（`YC01-003-187`）**：
  - 电压保护：**`W1 (500Ω)`**（`XS10` 右侧蓝色电位器）；
  - 电流保护：**`W2 (500Ω)`**（`XS3` 与 `XS10` 之间蓝色电位器）。

| 配置类型 | 保护项 | 预调零（无输出） | 设定输出 | 调节目标电压 | 验证条件 |
| --- | --- | --- | --- | --- | --- |
| **单散热器（Sole radiator）** | 电压过载 | `W1` → `0 VDC` | `Un`（220V/240V） | `W1` → **`2.0 VDC`** | `120%Un` 不误动作 |
| **单散热器（Sole radiator）** | 电流过载 | `W2` → `0 VDC` | `120A` | `W2` → **`1.0 VDC`** | `120A` 不误动作 |
| **双散热器（Double radiators）** | 电压过载 | 两板 `W1` → `0 VDC` | `Un` | `#1` 调至 **`1.0V`** → `#2` 调至 **`2.0V`** | `120%Un` 不误动作 |
| **双散热器（Double radiators）** | 电流过载 | 两板 `W2` → `0 VDC` | `120A` | `#1` 调至 **`0.5V`** → `#2` 调至 **`1.0V`** | `120A` 不误动作 |

*操作要点*：输出端均需接最大负载；若验证时触发保护，则略微调低保护电平直至不误动作。

### 6.2 静态工作点调整

来源：[file20：Quiescent Point Adjustment.pdf](./file20%EF%BC%9AQuiescent%20Point%20Adjustment.pdf)

> **适用场景**：**更换主板（`YC01-003-158`）后必须重新调整。**

1. **空载升源**：在无负载条件下将输出升至 **`22V`、`1A`**（50Hz）。
2. **接参考端**：万用表 **黑表笔（`Cathode`）** 接 `158 PCB` 上的 **`JD11` 或 `JD12`**。
3. **调电压部分**（调节 `158 PCB` **上方**蓝色可调电阻，对应丝印 `V`）：
   - 红表笔测散热器**上侧**电压功率管基极 → 调至接近 **`-0.47V`**（**严禁超过 `-0.50V`**）；
   - 红表笔测散热器**下侧**电压功率管（`TTC5200`）基极 → 应接近 **`+0.47V`**（**严禁超过 `+0.50V`**），必要时微调同一电阻，最后复核上侧。
4. **调电流部分**（调节 `158 PCB` **下方**蓝色可调电阻，对应丝印 `A`）：
   - 红表笔测散热器**上侧**电流功率管（`TTC5200`）基极 → 调至接近 **`+0.47V`**（**严禁超过 `+0.50V`**）；
   - 红表笔测散热器**下侧**电流功率管（`TTA1943`）基极 → 应接近 **`-0.47V`**（**严禁超过 `-0.50V`**），必要时微调同一电阻，最后复核上侧。

*(注意：部分散热器接线方式会在电压侧安装两对电流功率管，测量前请核对实物 `187` 板 `U327/UOUT` 与 `A327/AOUT` 丝印。)*

### 6.3 更换 `YC01-003-158` 主板小键盘设置与校准（v2.8.4）

来源：[file23：Keypad user manual（Three phase 158PCB replace）v.2.8.4.pdf](./file23%EF%BC%9AKeypad%20user%20manual%EF%BC%88Three%20phase%20158PCB%20replace%EF%BC%89v.2.8.4.pdf)

#### (1) 小键盘按键功能（`A`、`B`、`C` 三键）
- **进入/切换 Section**：初始界面（`Section 0`）按住 **`A + B` 3 秒**进入 `Section 1`；之后同时按 **`A + B` 0.5 秒**切换下一 Section（共 `Section 0–7`）。
- **浏览 Step**：单击 **`A`**。
- **修改参数**：单击 **`B` 或 `C`**（无需确认，显示即选中）。
- **保存退出**：按住 **`A + B` 3 秒**，显示 **`SAVE`** 约 0.5 秒后返回初始界面。

#### (2) 五步设置与校准流程

| 步骤 | 设置项目 | 菜单路径 | 关键操作与目标值 |
| :---: | --- | --- | --- |
| **Step 1** | ID 地址 | `Section 4, Step 11` (`Id`) | A 相=`220`、B 相=`221`、C 相=`222` → 保存 |
| **Step 2** | 同步信号 | `Section 4, Step 9` (`P2`) | A、C 相=`IN`，B 相=`OUT`（**旧机若 A=`OUT`，须先改 A 为 `IN` 再改其他相**）→ 保存 |
| **Step 3** | 电压档位<br>*(100A 机型免调电流档)* | `Section 6, Step 14` (`0U`)<br>`Section 6, Step 13` (`1U`)<br>`Section 6, Step 2` (`bU`)* | `0U` = **`57.73`**<br>`1U` = 箱体 `Voltage-sampling-PT` 标注值（如 `220.0`）<br>`bU` = 采样值 × 1.2（`220→264`、`230→280`、`250→300`、`270→324`）→ 保存 |
| **Step 4** | 匹配电压/电流<br>*(空载+短路排，升至 `220V 5A`)* | `Section 1, Step 18` (`tU`)<br>`Section 1, Step 17` (`tI`) | 万用表测端子排 `Uout–0V`、`Iout–0V`，调节 `tU` / `tI` 使小键盘读数与万用表一致 → 保存 |
| **Step 5** | 精度微调<br>*(接 `SZ-03A-K6`，升至 `220V 5A`)* | 电流：`Sec 2, Step 9` (`cb`)<br>电压：`Sec 3, Step 10` (`Lb/Cb`)<br>相位位置：`Sec 4, Step 6` (`Lq/cq`)<br>相角：`Sec 4, Step 7` (`bL/bc`)<br>频率：`Sec 4, Step 8` (`cF`) | 理想值：相位位置 `0°/359°`，相角 `0°/120°/240°`，频率 `50Hz`。<br>每次按键后标准表需约 **8 秒**稳定。<br>• **相角微调只需调 B、C 相**（A 相为基准）<br>• **频率微调只需调 A 相** |

*完成后**重启测试台**并复核参数是否保存。*

#### (3) 小键盘关键菜单参数速查（`Section 0–7`）

- **`Section 0`（数据监控）**：`Step 1` 版本 `v 2.8`；`Step 16` 波特率 `b=19200`；`Step 18` 相位调节精度 `∮ 0.01/0.02`。
- **`Section 1`（匹配设置）**：`Step 11` 匹配继电器测试 `PIP 60/30`；**`Step 17` `tI`**（匹配电流）；**`Step 18` `tU`**（匹配电压）。
- **`Section 2`（电流微调）**：**`Step 9` `cb`**（电流微调系数，无微调为 `0.00`）。
- **`Section 3`（电压微调）**：**`Step 10` `(L/C) b`**（电压微调系数）。
- **`Section 4`（ID/相位/频率/同步）**：**`Step 6` `lq/cq`**（相位位置）；**`Step 7` `bc/bl`**（相角）；**`Step 8` `cf`**（频率）；**`Step 9` `P2`**（同步 `IN/OUT`）；`Step 10` `OLA 0.07–0.1`；**`Step 11` `Id`**（`A220/B221/C222`）；`Step 12` 制式 `P3-4/Q3-4/P3-2/Q3-2/P1-1`。
- **`Section 5`（电流档位）**：`bA 120A`、`9A 100.8`、`8A 25.00` … `0A 0.001`、`b2 120A`、`b1 12A`、`b0 1.2A`。
- **`Section 6`（电压设置）**：**`Step 2` `bu`**（最大电压 `264–1000`）；**`Step 13` `1U`**（采样电压）；`Step 14` `0U 57.73`。
- **`Section 7`（电压档位）**：`9E–0E`（`0.070`）、`60A/30A`、`LE`（`7.334–7.432`）。

---

## 7. VFD 键盘与误差显示器操作

### 7.1 `Err WC` 误差显示器响应检查

来源：[VFD Err WC check(20190111).pdf](./VFD%20Err%20WC%20check%2820190111%29.pdf)

1. 在 VFD（`MTB1001`）键盘按 **`N`** 键输入 **`N=1`**。
2. 按下表位误差显示器上的 **`function key`**（位于 `17` 号表位右侧、`485 / Impulse Input` 接口旁），数码管应显示 **`n=1`**。
3. 在 VFD 键盘输入 **`N=2`**，再次按 **`function key`**，数码管应显示 **`n=2`**。

### 7.2 VFD 键盘中英文语言切换

来源：[file22：VFD keyboard language setting.pdf](./file22%EF%BC%9AVFD%20keyboard%20language%20setting.pdf)

1. 同时按下 **`X1` + `SET`** 进入设置菜单。
2. 连续按 **`SET`** 依次浏览以下参数：
   `误差位(0-4)=3位` → `微调 key=10.00` → `电压变比=1` → `电流变比=1` → `通信方式=0` → `最大电压=264V` → `最大电流=120A` → `存储厂整定=←` → **`语言=CH(1)`**。
3. 在 **`语言=CH(1)`** 界面按数字键 **`2`**，再按 **`ENTER`**，变为 **`语言=EN(1)`**。
4. 再次同时按下 **`X1` + `SET`** 保存并退出，界面即切换为英文（如 `(MM)+ P1 | Rati 220.0V | Rati 5.000A`）。

---

## 8. 原文档勘误与缺失编号说明

在整理过程中发现原 PDF 文档存在以下笔误、图文差异与编号缺口，现场维修时请特别留意：

| 文件 | 位置 | 原文内容 | 核对结论 / 建议 |
| --- | --- | --- | --- |
| `file1` | p.2 标题 | 写作 `YC01-158 PCB / L1` | 实拍为 `YC01-003-130-2` 继电器板上插接的 `131-2` 自动控制子板 |
| `file13` | p.1 照片标注 | 写为 `PNP Type 5200` / `NPN Type 1943` | 写反；按标准器件及 p.2 示意图应为 **`NPN 5200` / `PNP 1943`** |
| `file19` | p.6 句尾 | `maximum voltage` | 上下文为电流过载保护验证，实指 **`120A` 电流输出** |
| `file20` | Step 4.3 | `voltage part transistor` | 上下文及实拍位置均为**电流部分晶体管** |
| `file23` | Step 3.3 | 正文写 `section 6 steps 1` | 附录表格中 `Step 1` 为入口 `SET 60`，`bU` 实际为 **`Step 2`** |
| `file23` | Step 4 | 写按键 `A` 或 `B` 调整 | 按首页 `Function 3` 定义，修改参数键为 **`B` 或 `C`** |
| `file23` | Step 5 末尾 | 小标题重复 `Phase position fine tune` | 正文与附录确认 `Section 4, Step 8` (`cF`) 为**频率微调** |
| `file25` | Item 7 / 8 / 11 | Item 7 写 `same as item 5`；Item 8 写 `YC01-132-2`；Item 11 引 `file.18` | 分别应指 **Item 6**、**`YC01-131-2`**；`file18` 实为匹配继电器检查而非整流管 |

**仓库中缺失的交叉引用编号**：`file2`（功放输出至升压电路开路检查）、`file10`（电流量程继电器检查）、`file12`（电流反馈线检查）、`file14`（`14p`/`4p` 排线检查）未出现在当前 `support/` 目录中。

---

## 9. 附录：原始文件索引

| 文件名 | 主题 | 页数 |
| --- | --- | :---: |
| [Power supply requirement of test bench.md](./Power%20supply%20requirement%20of%20test%20bench.md) | 供电电缆规格与线色定义 | — |
| [VFD Err WC check(20190111).pdf](./VFD%20Err%20WC%20check%2820190111%29.pdf) | VFD `Err WC` 误差显示器检查 | 2 |
| [file1：Indicaton light location of Test bench.pdf](./file1%EF%BC%9AIndicaton%20light%20location%20of%20Test%20bench.pdf) | 指示灯与蜂鸣器物理位置 | 4 |
| [file3：Voltage and current sampling feedback check （update at ：20160223）.pdf](./file3%EF%BC%9AVoltage%20and%20current%20sampling%20feedback%20check%20%EF%BC%88update%20at%20%EF%BC%9A20160223%EF%BC%89.pdf) | 电压与电流采样反馈检查 | 2 |
| [file4：YC01-003-158-4 PCB current & voltage output wave form check.pdf](./file4%EF%BC%9AYC01-003-158-4%20PCB%20current%20%26%20voltage%20output%20wave%20form%20check.pdf) | `158-4` 主板输出波形检查 | 3 |
| [file5：Wiring connection check beteween YC01-158,187,190.pdf](./file5%EF%BC%9AWiring%20connection%20check%20beteween%20YC01-158,187,190.pdf) | `158/187/190` 板间排线检查 | 2 |
| [file6，7：Power amplifier ±30V and ±50V power interchange check.pdf](./file6%EF%BC%8C7%EF%BC%9APower%20amplifier%20%C2%B130V%20and%20%C2%B150V%20power%20interchange%20check.pdf) | 功放 `±30V/±50V` 电源自动切换检查 | 2 |
| [file8：YC01-003-158-4 Power supply check.pdf](./file8%EF%BC%9AYC01-003-158-4%20Power%20supply%20check.pdf) | `158-4` 主板各路电源检查 | 5 |
| [file9：Test bench open and short circuit check.pdf](./file9%EF%BC%9ATest%20bench%20open%20and%20short%20circuit%20check.pdf) | 开路/短路与端子紧固检查 | 3 |
| [file11：Matching relay check.pdf](./file11%EF%BC%9AMatching%20relay%20check.pdf) | 匹配继电器原理与异常症状 | 1 |
| [file13：Power amplifier transistor check.pdf](./file13%EF%BC%9APower%20amplifier%20transistor%20check.pdf) | 功放晶体管 `C5200/A1943` 检测 | 2 |
| [file15：Communication check between the YC01-003-158PCB and the communication PCB.pdf](./file15%EF%BC%9ACommunication%20check%20between%20the%20YC01-003-158PCB%20and%20the%20communication%20PCB.pdf) | `158` 与 `143` 通信板检查 | 1 |
| [file16：Current & Voltage DA check.pdf](./file16%EF%BC%9ACurrent%20%26%20Voltage%20DA%20check.pdf) | 电流与电压 D/A 输出信号检查 | 6 |
| [file17：In serial a lamp for protection.pdf](./file17%EF%BC%9AIn%20serial%20a%20lamp%20for%20protection.pdf) | 电源串联 `200W` 灯泡限流保护 | 4 |
| [file18：Matching-relay check.pdf](./file18%EF%BC%9AMatching-relay%20check.pdf) | 匹配继电器位置与 `76A/79A` 阈值 | 2 |
| [file19：Overload protection level of power source.pdf](./file19%EF%BC%9AOverload%20protection%20level%20of%20power%20source.pdf) | 单/双散热器过载保护电平调节 | 6 |
| [file20：Quiescent Point Adjustment.pdf](./file20%EF%BC%9AQuiescent%20Point%20Adjustment.pdf) | 静态工作点调整（换主板后必做） | 11 |
| [file21：Raidator power supply check.pdf](./file21%EF%BC%9ARaidator%20power%20supply%20check.pdf) | 散热器 `±30V/±50V` 供电检查 | 2 |
| [file22：VFD keyboard language setting.pdf](./file22%EF%BC%9AVFD%20keyboard%20language%20setting.pdf) | VFD 键盘中英文切换与菜单顺序 | 7 |
| [file23：Keypad user manual（Three phase 158PCB replace）v.2.8.4.pdf](./file23%EF%BC%9AKeypad%20user%20manual%EF%BC%88Three%20phase%20158PCB%20replace%EF%BC%89v.2.8.4.pdf) | 小键盘手册（三相 `158` 更换与校准） | 27 |
| [file24：Initial trouble shuting.pdf](./file24%EF%BC%9AInitial%20trouble%20shuting.pdf) | 三相板卡互换法初步排查 | 1 |
| [file25：YC1893D model test bench solution guide book.pdf](./file25%EF%BC%9AYC1893D%20model%20test%20bench%20solution%20guide%20book.pdf) | `YC-1893D` 故障排查总表（11 项） | 4 |
| [readme](./readme) | 原目录一句话说明 | — |
