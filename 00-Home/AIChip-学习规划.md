---
type: plan
created: 2026-12-30
tags: [aichip/plan]
---
# AI 芯片学习规划

← [[AIChip-首页]]

建议节奏是每周 5 小时左右，全程约 20 周。已经熟悉的讲次可以快速浏览，直接看课件或做自测。

```mermaid
flowchart LR
  A[SoC 101<br/>系统视角] --> B[Hardware for DL<br/>AI 加速器]
  B --> C[Digital IC<br/>电路与存储]
  C --> D[Digital VLSI Design<br/>RTL 到 GDS]
  D --> E[综合实践<br/>乘加阵列]
```

## 每一讲怎么学
1. 先翻一遍课件目录，知道这一讲要解决什么问题。
2. 看视频，把关键结论记到对应讲次笔记。
3. 把跨课程出现的知识点链接到 [[AIChip-概念索引]]。
4. 学完后把讲次笔记的 `status` 改为 `done`，并在本页打勾。

## 阶段一：建立系统视角

课程：[[AIChip-SOC SoC 101]]

**阶段目标：** 能画出一个 SoC 的框图，说清 CPU、总线、存储器和外设如何配合。

### 第 1 周
- [ ] [[SOC-01 SoC 概述]]
- [ ] [[SOC-02 微处理器]]

### 第 2 周
- [ ] [[SOC-03 从 C 到汇编]]
- [ ] [[SOC-04 片上互连]]

### 第 3 周
- [ ] [[SOC-05 与外设通信]]
- [ ] [[SOC-06 存储层次]]

### 第 4 周
- [ ] [[SOC-07 操作系统]]
- [ ] [[SOC-08 芯片调试实录]]


## 阶段二：理解 AI 加速器

课程：[[AIChip-DLHW Hardware for Deep Learning]]

**阶段目标：** 能估算一个卷积层的乘加次数和数据搬运量，并解释量化和数据复用的作用。

### 第 5 周
- [ ] [[DLHW-01 深度学习入门]]
- [ ] [[DLHW-02 卷积神经网络]]

### 第 6 周
- [ ] [[DLHW-03 卷积计算]]

### 第 7 周
- [ ] [[DLHW-04 降低复杂度]]
- [ ] [[DLHW-05 深度学习加速器格局]]


## 阶段三：补齐电路基础

课程：[[AIChip-VLSI Digital Integrated Circuits]]

**阶段目标：** 理解 SRAM、加法器和乘法器的结构，以及它们在面积、功耗和延迟上的代价。

### 第 8 周
- [ ] [[VLSI-01 芯片设计概述]]
- [ ] [[VLSI-02 制造工艺]]
- [ ] [[VLSI-03 MOSFET 建模]]

### 第 9 周
- [ ] [[VLSI-04 设计指标]]
- [ ] [[VLSI-05 缩放与纳米晶体管]]

### 第 10 周
- [ ] [[VLSI-06 互连线]]
- [ ] [[VLSI-07 时序逻辑]]

### 第 11 周
- [ ] [[VLSI-08 SRAM]]
- [ ] [[VLSI-09 存储器外围电路]]

### 第 12 周
- [ ] [[VLSI-10 算术电路]]
- [ ] [[VLSI-11 其他存储器]]


## 阶段四：走通 RTL 到 GDS

课程：[[AIChip-DVD Digital VLSI Design]]

**阶段目标：** 能写可综合 RTL，读懂时序报告，知道后端每一步在解决什么问题。

### 第 13 周
- [ ] [[DVD-01 芯片设计流程]]
- [ ] [[DVD-02 可综合 Verilog]]
- [ ] [[R2G-00 工程目录概览]]（实操演示）
- [ ] [[R2G-01 逻辑仿真]]（实操演示）

### 第 14 周
- [ ] [[DVD-03 标准单元库]]
- [ ] [[DVD-04 逻辑综合]]
- [ ] [[R2G-02 模块综合]]（实操演示）

### 第 15 周
- [ ] [[DVD-05 静态时序分析]]
- [ ] [[R2G-03 门级仿真与功耗估计]]（实操演示）

### 第 16 周
- [ ] [[DVD-06 布局规划]]
- [ ] [[DVD-07 标准单元布局]]

### 第 17 周
- [ ] [[DVD-08 时钟树综合]]
- [ ] [[DVD-09 全局与详细布线]]

### 第 18 周
- [ ] [[DVD-10 IO 与封装]]
- [ ] [[DVD-11 芯片收尾与签核]]
- [ ] [[R2G-04 模块布局布线]]（实操演示）
- [ ] [[R2G-05 完整 SoC 示例]]（实操演示）

## 阶段五：综合实践

详见 [[AIChip-实践项目]]。

### 第 19 周
- [ ] 完成乘加阵列的 RTL 和功能仿真

### 第 20 周
- [ ] 完成综合与时序分析，写下复盘

## 选修：CMOS 电路基础
[[AIChip-DMC Digital Microelectronic Circuits]] 的视频是希伯来语，课件是英文。如果阶段三觉得吃力，可以先看这几讲的课件：

- [ ] [[DMC-02 术语与设计指标]]
- [ ] [[DMC-04 CMOS 反相器]]
- [ ] [[DMC-05 寄生电容与驱动负载]]
- [ ] [[DMC-06 CMOS 数字逻辑]]
- [ ] [[DMC-07 Logical Effort]]

## 其他路线
- **自底向上：** [[AIChip-DMC Digital Microelectronic Circuits]] → [[AIChip-VLSI Digital Integrated Circuits]] → [[AIChip-DVD Digital VLSI Design]] → [[AIChip-SOC SoC 101]] → [[AIChip-DLHW Hardware for Deep Learning]]
- **只看 AI 相关：** [[SOC-04 片上互连]]、[[SOC-05 与外设通信]]、[[SOC-06 存储层次]] → [[AIChip-DLHW Hardware for Deep Learning]] → [[VLSI-08 SRAM]]、[[VLSI-10 算术电路]]、[[VLSI-11 其他存储器]]

## 学完之后
见 [[AIChip-扩展资料]]。
