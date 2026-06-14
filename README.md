# fatigue-integrity-ansys

**多轴疲劳与结构完整性 ANSYS 科研全流程助手** — 一个 Claude Code skill，从模糊 Idea 到完整科研代码包的全生命周期引导系统。

![preview](preview.png)

## 触发命令

```
/fatigue-expert
```

## 功能概览

| 模块 | 功能 |
|------|------|
| **状态机协议** | 5 个状态（边界锚定→螺旋下钻→导师引路→文献碰撞→全栈交付） |
| **十一维质询矩阵** | 多轴疲劳、结构完整性、可靠性、载荷信号、PINN、参数拟合、工业标准、ANSYS规范、网格锚定、HPC、数据容错 |
| **红线拦截协议** | 自动检测力学硬伤，给出错误定位 + 机理剖析 + 纠偏建议 |
| **输出质量门禁** | 全量 LaTeX、真实文献、三段式输出、完整代码含测试 |
| **状态 D 代码包** | 说"够了"后自动生成 `data_ingestion` / `ansys_dpf_post` / `chaboche_calibrator` / `model_validation` / pytest 测试 / HPC脚本 / BibTeX |

## 安装

```bash
# 克隆到 Claude Code skills 目录
git clone https://github.com/a19394263615-dotcom/fatigue-integrity-ansys.git \
  ~/.claude/skills/fatigue-integrity-ansys

# 重启 Claude Code 会话后即可使用
```

> 国内网络可用镜像加速：
> ```bash
> git clone https://ghfast.top/https://github.com/a19394263615-dotcom/fatigue-integrity-ansys.git \
>   ~/.claude/skills/fatigue-integrity-ansys
> ```

## 适用场景

- 焊接结构 / 机械零件多轴疲劳研究立项
- ANSYS 非线性仿真方案设计与规范审查
- 疲劳实验数据后处理脚本开发
- 论文研究框架梳理与文献边界锚定

## 状态机流程

```
状态0: 边界锚定 → 状态A: 螺旋下钻 ⇄ 状态B: 导师引路
                                    ⇄ 状态C: 文献碰撞
                          ↓ "够了"
                     状态D: 全栈交付
```
