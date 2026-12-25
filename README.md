# 交付保障数字化工具集 · 脱敏作品集

![交付质量趋势与风险预测看板](images/quality-forecast.png)

围绕**新能源车交付链路(PDI 检验 → 质损处置 → 维修跟踪 → 门店入库)**构建的一套数据看板与效率工具,全部以"单文件 HTML 应用"形态交付,零构建、零服务端依赖,通过静态站点平台发布与鉴权。

| 🌐 线上站点 | 🚗 覆盖车系 | 🧰 工具形态 | 🔁 最长迭代 |
|:---:|:---:|:---:|:---:|
| **38** 个 | **7** 个车系 | **20+** 个 | **113** 个版本 |

技术底座:原生 HTML/CSS/JS · ECharts · Three.js(+Draco) · krpano · SheetJS

## 项目地图

| 主题 | 项目 | 文档 |
|---|---|---|
| 📊 数据看板 | 交付保障数据分析看板(月度·多视角) | [docs/01-delivery-analytics-dashboard.md](docs/01-delivery-analytics-dashboard.md) |
| 📊 数据看板 | 交付质量趋势与风险预测看板(预测+气象因子) | [docs/02-quality-forecast-dashboard.md](docs/02-quality-forecast-dashboard.md) |
| 📊 数据看板 | 质量工单率系列(周报 / 6周趋势 / Q3复盘) | [docs/03-quality-workorder-series.md](docs/03-quality-workorder-series.md) |
| 🔧 监控工具 | PDI 未通过车辆监控 · 门店正式入库 | [docs/04-pdi-fail-monitor.md](docs/04-pdi-fail-monitor.md) |
| 🔧 监控工具 | 质损车监控套件(多VIN批量 / 全链路 / 维修跟踪) | [docs/05-damage-vehicle-suite.md](docs/05-damage-vehicle-suite.md) |
| 🔧 监控工具 | 全国 PDI 空调/蒸发箱 S+A+B 问题趋势 | [docs/06-ac-evaporator-trend.md](docs/06-ac-evaporator-trend.md) |
| 🎨 3D 可视化 | 全车拆解图 · 10 车型(Three.js + Draco) | [docs/07-teardown-3d.md](docs/07-teardown-3d.md) |
| 🎨 3D 可视化 | PDI 质量全景 · 车内全景 × 质量数据叠加 | [docs/08-pdi-panorama.md](docs/08-pdi-panorama.md) |
| 🛠 效率工具 | 车辆档案速查脚本 / 交付量地图 / 门店大作战 等 | [docs/09-efficiency-tools.md](docs/09-efficiency-tools.md) |

## 仓库结构

```
.
├── README.md            # 本页:总览与导航
├── docs/                # 9 篇项目文档(背景 → 设计 → 实现 → 亮点)
└── images/              # 12 张脱敏截图
```

## 工程方法

**1. 单文件应用,交付即用。** 每个工具是一个自包含的 `index.html`(大者 1.3MB),数据以内嵌 JSON / 同域 `data.json` 携带,无构建链、无后端,上传 ZIP 即发布,版本原子切换,业务同事打开链接就能用。

**2. 数据口径先行。** 每个看板都有独立的"口径与备注"区块:入库口径、剔除规则(如剔除一类展车)、小样本周标记(入库<30台灰柱)、SLA 阶段定义。口径不统一的数据宁可不出图。

**3. 面向动作,不面向展示。** 看板上的每个模块都绑定催办/筛选/导出动作:PDI 催办清单、企微提醒、批量状态设置、CSV 导出。数据看板的终点是"今天该催谁"。

**4. 隐私即设计。** 本仓库所有截图在渲染前经过数据层脱敏(VIN、人员、内部地址在数据到达页面之前即被替换),文档不包含任何真实车辆、人员与内部系统信息。

## 脱敏说明

- 所有截图:数据层拦截 + DOM 层替换双重脱敏后截取,并经残留正则检测
- 文档中:车型、大区等结构性信息保留;VIN / 人员 / 门店明细 / 内部地址一律不出现
- 图表数值为脱敏快照,仅示意结构与形态,不代表真实业务量

> 本仓库为个人项目经历的脱敏展示,与任职公司官方无关;数据版权归原公司所有。
