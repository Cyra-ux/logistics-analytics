# logistics-analytics
# 化工品运输数据分析与智能优化项目

## 项目背景

本运输管理优化项目面向一家主**要为化工行业客户提供服务的第三方物流企业**。该企业拥有27名司机、30辆货运车辆，运营着20条从重庆出发连接西南主要工业城市的线路，专注于**化工品与危险货物的道路运输**，覆盖重庆—成都、重庆—贵阳、重庆—昆明、重庆—泸州、重庆—宜宾等核心干线。

化工品运输具有**货值高、时效窗口严格、安全合规要求高**的特点，重庆作为中国西部物流枢纽，2023年社会物流总费用与GDP的比率为13.7%，连续三年低于全国平均水平（2022年为14.7%），但单位运输费用达0.61元/吨公里，高出全国平均水平0.2元/吨公里[reference:0]。这表明重庆具备物流基础设施优势，但在单位运输成本管控上仍有显著优化空间——这正是本项目要解决的核心问题。

## 项目目标与成果价值

本项目旨在通过数据驱动方法为化工品运输企业建立完整的**数据分析体系**，解决以下核心业务痛点：

1. **成本管控精细化**：由"拍脑袋"估算成本，到基于单公里成本模型精准识别每条线路的盈亏平衡点，挖掘降本空间
2. **运力调度智能化**：由人工排班导致的高空返率（行业平均28%-35%），到数据驱动的智能配载与返程货源预测
3. **安全管理可量化**：将合规管理与安全风险转化为可量化的KPI指标，建立预警和考核机制
4. **AI决策辅助**：从被动响应到主动预测，应用机器学习模型实现需求预测、智能定价和调度优化

## 项目文件目录结构
├── README.md ← 本文档：完整项目介绍
├── requirements.txt ← Python依赖包清单
├── data/
│ ├── raw/ ← 原始模拟数据（5张CSV表）
│ └── processed/ ← ETL处理后的指标宽表（3张）
├── notebooks/ ← 6个核心分析Notebook
│ ├── 01_data_modeling.ipynb ← 数据模型搭建与ETL
│ ├── 02_profitability_analysis.ipynb ← 线路毛利与定价分析
│ ├── 03_cost_model.ipynb ← 运输成本建模与归因
│ ├── 04_fleet_optimization.ipynb ← 运力优化与空返率分析
│ ├── 05_delivery_performance.ipynb ← 时效分析与SLA设计
│ └── 06_kpi_dashboard.ipynb ← KPI监控体系
├── ai_enhancement/ ← 3个AI增强模块
│ ├── 07_demand_forecasting.ipynb ← Prophet+LSTM需求预测
│ ├── 08_smart_pricing.ipynb ← 聚类+随机森林智能定价
│ └── 09_intelligent_scheduling.ipynb ← 遗传算法智能调度
├── src/ ← 可复用工具模块
│ ├── data_simulation.py ← 模拟数据生成脚本
│ ├── data_pipeline.py ← ETL数据处理流水线
│ ├── metrics.py ← 核心指标计算模块
│ ├── cost_model.py ← 成本建模工具
│ └── visualization.py ← 可视化辅助函数
└── docs/ ← 设计文档
├── metric_system.md ← 三级指标体系说明
├── data_model_design.md ← ER图与数据字典
└── business_analysis_report.md ← 业务分析报告
