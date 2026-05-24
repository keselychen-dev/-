# 薪动时刻 — 项目上下文

## 项目简介
一款面向上班族的网页摸鱼工具。用户输入薪资和工作时间后，实时看到自己今天已赚金额随时间滚动增长。核心卖点是"金额实时滚动"带来的多巴胺反馈。

## 技术架构
- **单文件应用**：所有代码在 `index.html` 中（HTML + CSS + JS）
- **零依赖**：无框架、无构建工具、无后端
- **存储**：localStorage，key 为 `salary_ticker_config`
- **动画**：Canvas 2D 绘制 ECG 心电图波形，CSS 动画实现脉动/粒子效果

## 关键模块

### 配置页 (`#configPage`)
- 分段选择器选择薪资类型（月薪/年薪/日薪/时薪）
- 自定义时间选择器（上下箭头调30分钟）
- Toggle 开关控制午休扣除
- 填完后点「开始赚钱」进入仪表盘

### 仪表盘 (`#dashboard`)
- 核心金额区：Orbitron 字体，实时滚动，带 ECG 心跳线
- 环形进度表：今日/本月进度（SVG circle + stroke-dashoffset）
- 月度日历：自动计算工作日，标记完成/今日/未来
- 收入换算：12 种物品池，每次随机显示 6 个
- 状态文案：5 种状态共 40+ 条搞笑文案，8 秒轮换

### 核心计算逻辑
- `getEarningRates(cfg)` — 根据薪资类型换算日薪/时薪/秒薪
- `calcEarned(cfg)` — 根据当前时间计算今日已赚金额（扣除午休）
- `getStatus(cfg)` — 判断上班前/工作中/午休/下班/周末
- `calcDayProgress/calcMonthProgress` — 进度百分比

### 特效
- `drawEcg()` — 全屏 ECG 心电图 Canvas 动画
- `drawMiniEcg()` — 金额区下方迷你 ECG
- 开屏计数动画：`animateCountUp()` 从 0 滚动到当前金额
- 里程碑通知：14 个金额阈值触发庆祝 toast
- 浏览器标签动态标题：实时显示金额

### 快捷键
- `P` — 切换隐私模式（模糊金额）
- `S` — 打开设置面板
- `Esc` — 关闭弹窗/设置

## 设计系统
- **CSS 变量**：`--neon-gold: #f0b429`, `--bg: #050a15`, `--glass: rgba(12,22,45,.55)`
- **字体**：Orbitron（数字/科技标签）+ Noto Sans SC（中文）
- **风格**：深色科技仪表盘 + 金色霓虹 + 心跳监护仪 + 玻璃拟态

## 修改注意事项
- 所有代码在单文件中，修改 CSS 不影响 JS 逻辑
- 表单 ID 命名规则：配置页用 `cfg` 前缀（cfgType, cfgAmount），设置面板用 `set` 前缀
- `readConfigForm(prefix)` 和 `fillConfigForm(prefix, cfg)` 通用读写两个表单
- 月度日历计算基于周一为一周开始，通过 `getWorkDaysInMonth()` 实现
- ECG 波形 `ecgWave(t)` 模拟真实心电图（P波/QRS波群/T波）

## PRD 位置
完整产品需求文档在 `prd.md`
