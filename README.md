# 洛杉矶共享单车出行特征与站点空间聚类｜交互地图

这是一个**仅用于公开展示交互地图**的独立仓库。原始分析代码、数据文件和论文材料仍保存在另一个私有仓库中。

## 在线查看
GitHub Pages 发布完成后，访问：
https://lx12345655.github.io/metro-bike-share-maps/

## 地图内容
- 出发站点 K-Means 聚类
- 到达站点 K-Means 聚类
- 出发站点 DBSCAN 聚类
- 到达站点 DBSCAN 聚类
- 站点潜在调度需求综合交互地图

## 数据与方法说明
数据来自 [Metro Bike Share 官方数据页面](https://bikeshare.metro.net/about/data/)，分析范围为 2026 年第三季度（Q3）。

K-Means 用于概括整体空间分区；DBSCAN 用于识别局部空间密集站点群。出发量反映历史借车活动；净流出定义为出发次数减到达次数，可作为潜在补车需求的历史线索，但不能解释为实时库存变化、缺车数量或实际调度量。

## 使用提示
地图需要浏览器支持 JavaScript，并需要联网加载地图底图及部分 CDN 组件。建议使用最新版 Edge、Chrome 或 Firefox。
