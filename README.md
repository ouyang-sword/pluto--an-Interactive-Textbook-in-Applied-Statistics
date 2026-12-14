# An Interactive Textbook in Applied Statistics

**Pluto.jl 交互式教材 · Part 1 — Chapter 1: 实验数据、误差分析与可视化**

本仓库是一个用 [Julia](https://julialang.org/) + [Pluto.jl](https://plutojl.org/) 编写的交互式统计教材。
笔记本里的滑块可以直接改变物理量，图形和结论实时重算，读者不需要读代码。

## 打开方式

### 1. 浏览器直接运行（零安装）

点击下面的 Binder 链接，等待环境构建完成后打开 `part1.jl`：

https://mybinder.org/v2/gh/ouyang-sword/pluto--an-Interactive-Textbook-in-Applied-Statistics/HEAD?urlpath=pluto

> 首次构建需要安装 Julia 包，约 3–8 分钟；同一个 Binder 会话内后续打开很快。

### 2. 本机 Pluto 打开（推荐）

```julia
using Pkg
Pkg.add("Pluto")
using Pluto
Pluto.run()
```

在 Pluto 主页的 **Open a notebook** 输入框里粘贴：

```
https://raw.githubusercontent.com/ouyang-sword/pluto--an-Interactive-Textbook-in-Applied-Statistics/main/part1.jl
```

### 3. 克隆到本地运行

```bash
git clone https://github.com/ouyang-sword/pluto--an-Interactive-Textbook-in-Applied-Statistics.git
cd pluto--an-Interactive-Textbook-in-Applied-Statistics
julia --project=. -e 'using Pluto; Pluto.run()'
```

`Project.toml` 已声明依赖，Pluto 打开笔记本时会自动安装 `Plots`、`PlutoUI`、`Measurements`。

## 文件说明

| 文件 | 内容 |
|---|---|
| `part1.jl` | Pluto 笔记本本体（第 1 章） |
| `Project.toml` | 依赖包声明，保证他人打开时环境一致 |
| `index.html` | 项目主页（GitHub Pages 发布用） |
| `binder/start` | Binder 启动脚本，用 Pluto 作为服务器 |

## 本章内容

- 物理实验数据的类型：分类 / 数值、离散 / 连续
- 测量值与不确定度的标准表示，误差来源与分类
- 误差传递的基本规则与偏导数方法
- 单摆实验案例：摆长与周期测量如何影响重力加速度 g 的估计
- 交互式可视化：拖动滑块观察误差带的实时变化

## 许可

教材内容用于教学目的。如需引用或改编，请注明来源。
