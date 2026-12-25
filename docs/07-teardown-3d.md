# 07 · 全车拆解图 · 10 车型(Three.js + Draco)

![整车装配状态](../images/teardown-assembled.png)
![爆炸拆解状态](../images/teardown-exploded.png)

## 解决什么问题

门店/培训场景需要理解整车结构:某个部件装在哪、拆装顺序是什么。纸质手册不直观,完整 CAD 资产又太重。这个应用把 10 个车系的整车 3D 拆解搬到了浏览器,手机端可用。

## 设计

- **整车 ↔ 爆炸图**一键切换,装配步骤演示
- 部件级定位:点击部件高亮 + 信息展示
- 手机端适配(触控旋转/缩放)

## 技术实现

- Three.js 渲染,**Draco 压缩**的 glB 模型(整站 65MB,449 文件)
- 按车型组织的模型 manifest(`assets/models/{车系}/manifest.json`),按需加载
- 自带构建信息(BUILD_INFO)与本地服务脚本(start_server.bat / .sh)
- 迭代 6 版,内含完整 README

## 亮点

在"无外部网络、无安装"的门店环境里跑动 65MB 的交互式 3D——Draco 压缩 + 分车系懒加载是关键;同形态还衍生了零部件爆炸图专题站。
