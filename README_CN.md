# 无人机载机械臂结构与机电集成

[English](README.md)

**技术栈** · SolidWorks, Python, PowerShell

## 项目简介

整理多版 SolidWorks 装配、执行器布置、正运动学和工程检查记录。

## 系统架构

```mermaid
flowchart LR
    A["Joint axes and packaging"]
    B["Versioned CAD assemblies"]
    C["Kinematic and interference checks"]
    D["Version-specific review"]
    A --> B --> C --> D
```


## 数学模型

$$
{}^0T_n(q)=\prod_{i=1}^{n}{}^{i-1}T_i(q_i)
$$

## 算法与实现

机构参数和关节轴定义用于运动学采样。质量、力矩、公差与干涉结论按具体 CAD 版本读取。

## 实验或仿真结果

V5 Layout R3 Integration 02 记录 45 个姿态与 39 个路径采样点零干涉，质量估算为 1.840635 kg。独立 UAV 5R 原型的名义装配审计记录 25 对干涉。两者均尚未达到飞行或制造验收。



## 仓库结构

公开版本提供双语技术说明和架构图。下方运行说明对应历史工程环境与入口。

## 环境与用法

需 SolidWorks 及相应版本的自动化环境。按版本取用完整装配树，打开前核对引用。本轮未运行 CAD 自动化和硬件。

## 证据来源与署名

V5/Layout_R3_Integration_02/REVIEW.md 与独立 UAV 5R 名义装配干涉报告。

厂家 CAD、科研设计、自动化来源及装配预览需审批，厂家文件的再分发条款需逐项确认。

原始资产的再分发须获得相应权利人的许可。
