# Pine Coder

TradingView Pine Script v6 编程参考与开发工具集。

## 项目简介

本仓库包含 TradingView Pine Script v6 完整文档（72 页），用于辅助编写高质量的指标（Indicator）、策略（Strategy）和库（Library）脚本。

## 目录结构

```
pine-coder/
├── docs/                    # Pine Script v6 官方文档
│   └── pine-script-docs/    # 完整文档（72页）
├── .claude/                 # Claude Code 配置
├── CLAUDE.md                # AI 编程助手上下文
└── pine-coder.skill         # Claude Code Skill 定义
```

## Pine Script v6 快速参考

### 脚本类型

| 类型 | 声明 | 要求 |
|------|------|------|
| 指标 | `indicator()` | 至少一个输出函数（plot, plotshape 等） |
| 策略 | `strategy()` | 至少一个订单命令 |
| 库 | `library()` | 至少导出一个函数/方法/类型 |

### 脚本结构

```pine
// License (optional)
//@version=6
indicator("My Indicator", overlay = true)

// Imports
import TradingView/ta/1

// Constants
FAST_LENGTH = 12

// Inputs
lengthInput = input.int(14, "Length")

// Functions
calculateMA(src, len) => ta.sma(src, len)

// Calculations
ma = calculateMA(close, lengthInput)

// Visuals
plot(ma, "MA", color.blue)
```

### 类型系统

**限定符**（从弱到强）：
- `const` - 编译时常量
- `input` - 输入时确定，运行时不变
- `simple` - 第一根 bar 确定，之后不变
- `series` - 每根 bar 可变

**基础类型**：`int`, `float`, `bool`, `color`, `string`

**引用类型**：`line`, `box`, `label`, `table`, `array`, `matrix`, `map`

### v6 主要变更

- 动态请求默认启用
- 布尔值不能为 `na`
- `and`/`or` 短路求值
- 数组支持负索引（`-1` = 最后一个元素）
- `transp` 参数移除（使用 `color.new()`）

### 常用限制

| 限制项 | 数值 |
|--------|------|
| 最大 plot 数量 | 64 |
| 最大 label/line/box | 500 |
| 最大 request.*() 调用 | 40-64 |
| 历史缓冲区 | 5000 bars |
| 编译超时 | 2 分钟 |

## 使用方式

### 配合 Claude Code 使用

本仓库已配置 `pine-coder.skill`，在 Claude Code 中可直接使用 Pine Script 编程专家能力：

```
# 触发 Pine Script 专家模式
用户：帮我写一个 MACD 指标
用户：创建一个均线交叉策略
用户：优化这段 Pine Script 代码
```

### 文档查阅

文档位于 `docs/pine-script-docs/` 目录，包含：

- **primer/** - 入门教程
- **language/** - 语言核心概念
- **visuals/** - 绑图与绘图
- **concepts/** - 策略、警报、时间框架
- **writing/** - 代码风格与调试
- **faq/** - 常见问题
- **migration-guides/** - 版本迁移指南

## 相关链接

- [TradingView Pine Script 官方文档](https://www.tradingview.com/pine-script-docs/)
- [Pine Script v6 发布说明](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-script-version-6/)

## License

文档内容版权归 TradingView 所有。
