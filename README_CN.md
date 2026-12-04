# 无人机载机械臂结构与机电集成

[English](README.md)

整理多版 SolidWorks 装配、执行器布置、正运动学和工程检查记录。

**技术栈** · SolidWorks, Python, PowerShell

## 系统架构

```mermaid
flowchart LR
    A["Joint axes and packaging"]
    B["Versioned CAD assemblies"]
    C["Kinematic and interference checks"]
    D["Version-specific review"]
    A --> B --> C --> D
```

## 分版本装配核查

装配树定义轴向与几何，用于正运动学和离散间隙检查。雅可比转置给出末端静载荷项。执行器载荷估算还需连杆质量分布、加速度与传动假设。

$$
T_{0n}=T_{01}(q_1)\cdots T_{n-1,n}(q_n),\quad \tau_g=J_v(q)^T F_g
$$

## 历史结果与验证边界

V5 Layout R3 Integration 02 的历史记录为 45 个姿态、39 个路径采样点零干涉，质量估算 1.840635 kg。单独的 5R 原型名义装配记录 25 对干涉。结论仅覆盖各自版本与采样范围。

## 运行方式

本页提供公开技术说明。实际运行依赖相应项目的完整输入、软件环境及授权。

## 证据与来源

来源：各版 SolidWorks 设计检查、运动学及干涉报告。原生 CAD 与厂家几何保存在本地。
