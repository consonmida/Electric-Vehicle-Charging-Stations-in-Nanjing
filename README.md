# Spatial Distribution and Supply-Demand Matching of Electric Vehicle Charging Stations in Nanjing
# 南京市新能源汽车充电站空间分布与供需分析

[中文](#中文版) | [English](#english-version)

---

## 中文版

### 项目简介

本项目基于高德地图 POI 数据、人口栅格数据与路网数据，分析南京市新能源汽车充电站的空间分布特征、服务区覆盖情况与供需匹配状况。分析流程包括 POI 爬取、数据清洗、网络服务区分析、人口覆盖统计、空间自相关与回归建模，代码以 Jupyter Notebook 形式组织。

### 数据与方法

- **充电站数据**：通过高德 Web API 按关键词“充电站”“充电桩”“新能源汽车充电站”分页爬取南京市范围 POI，去重后共获得 **5237 个新能源汽车充电站**。
- **人口数据**：人口栅格数据，用于统计各充电站服务人口与街道尺度人口密度。
- **路网数据**：公开路网数据，用于 3 km 网络服务区分析与路网密度计算。
- **分析方法**：GIS 空间分析、3 km 网络服务区分析、空间叠加、Moran's I 空间自相关、多元线性回归。

### 简要分析与结论

1. **空间分布特征**  
   经过高德 POI 爬取，南京市范围内共有 **5237 个新能源汽车充电站**。充电站呈集聚分布，主城区充电站密度最大，浦口区、六合区、溧水区、高淳区的中心区域充电站密度也较大，其余地区密度较小，呈现 **“单中心多副中心”** 的分布结构。

2. **服务区覆盖率**  
   通过对南京市充电站进行 **3 km 网络服务区分析**，发现充电站服务区总面积为 **2569.96 km²**，南京市总面积为 **6580.05 km²**，可得覆盖率为 **39.06%**。

3. **服务人口与压力**  
   利用人口栅格数据，统计得南京市新能源车充电站平均服务人口数为 **1777 人**，主城四区服务压力显著大于其他地区。其中，服务压力最大的前 3 个街道分别为：
   - 梅园新村街道（26688 人）
   - 建康路街道（16522 人）
   - 朝天宫街道（13516 人）

   暂无充电站的街道为：
   - 瓜埠镇（23735 人）
   - 汤泉农场（1433 人）

   上述街道可能存在一定的设施缺口，可能需要规划建造新的充电站。

4. **相关分析与回归建模**  
   尝试对新能源车充电站数与路网密度、人口密度在街道尺度做相关分析，结果发现新能源车充电站数与路网密度、人口密度均呈现 **微弱的负相关**。尝试利用多元线性回归建模，结果显示：
   - 整体模型具有统计显著性（p < 0.05）
   - 但模型解释力较低（R² = 0.092）
   - 人口密度对充电站数量的影响显著（β = -29.236, p = 0.018）
   - 路网密度的影响未达到显著水平（β = 14.484, p = 0.243）

   结果表明，充电站的空间分布还受到人口密度以外其他因素的综合影响。推测其可能原因为：南京市主城四区本身人口密度高，但由于地价昂贵、待开发空余地块少，充电站入驻困难；近郊新兴城区人口密度相对低，且地价便宜、待开发空余地块多，受新能源汽车数量迅猛增长影响，充电站数量较多。

### 文件说明

- `EV-Charging-Stations-in-Nanjing.ipynb`：主要分析代码与结果
- `nanjing_charging_stations.csv`：爬取的充电站 POI 数据（如已生成）

### 环境与依赖

- Python 3.x
- requests, pandas, geopandas, matplotlib, seaborn, scikit-learn, libpysal/esda（视分析需要）

### 使用说明

1. 在 Jupyter Notebook 中打开 `EV-Charging-Stations-in-Nanjing.ipynb`
2. 按顺序运行各单元格
3. 注意：高德 API Key 已在代码中硬编码，公开分享前建议替换为环境变量或删除

---

## English Version

### Project Overview

This project analyzes the spatial distribution, service coverage, and supply-demand matching of electric vehicle (EV) charging stations in Nanjing, using Amap POI data, population grid data, and road network data. The workflow includes POI scraping, data cleaning, network service area analysis, population coverage statistics, spatial autocorrelation, and regression modeling, implemented in a Jupyter Notebook.

### Data and Methods

- **Charging station data**: POIs were scraped from the Amap Web API using keywords such as “charging station”, “charging pile”, and “EV charging station” within Nanjing, yielding **5,237 EV charging stations** after deduplication.
- **Population data**: Population data used to estimate service population and community-level population density.
- **Road network data**: Public road network data used for 3 km network service area analysis and road density calculation.
- **Methods**: GIS spatial analysis, 3 km network service area analysis, spatial overlay, Moran's I spatial autocorrelation, and multiple linear regression.

### Key Findings

1. **Spatial distribution**  
   A total of **5,237 EV charging stations** were obtained in Nanjing. Charging stations are clustered: density is highest in the main urban area, and relatively high in the central parts of Pukou, Luhe, Lishui, and Gaochun districts, while other areas have lower density. The distribution shows a **“single center with multiple sub-centers”** structure.

2. **Service area coverage**  
   A **3 km network service area analysis** shows that the total service area of charging stations is **2,569.96 km²**, while the total area of Nanjing is **6,580.05 km²**, giving a coverage rate of **39.06%**.

3. **Service population and pressure**  
   Using population data, the average service population per EV charging station in Nanjing is **1,777 people**. Service pressure in the four main urban districts is significantly higher than in other areas. The top three communities with the highest service pressure are:
   - Meiyuan Xincun Street (26,688 people)
   - Jiankang Road Street (16,522 people)
   - Chaotiangong Street (13,516 people)

   Communities without charging stations include:
   - Guabu Town (23,735 people)
   - Tangquan Farm (1,433 people)

   These streets may have facility gaps and may need new charging stations.

4. **Correlation and regression analysis**  
   Street-level correlation analysis shows that the number of EV charging stations is **weakly negatively correlated** with both road density and population density. Multiple linear regression results show that:
   - The overall model is statistically significant (p < 0.05)
   - But explanatory power is low (R² = 0.092)
   - Population density has a significant effect on the number of charging stations (β = -29.236, p = 0.018)
   - Road density is not significant (β = 14.484, p = 0.243)

   These results suggest that the spatial distribution of charging stations is also shaped by factors beyond population density. A possible explanation is that the four main urban districts have high population density but expensive land and few available plots, making station placement difficult; meanwhile, emerging suburban districts have relatively lower population density but cheaper land and more available plots, and rapid growth in EV ownership has led to more charging stations.

### Files

- `EV-Charging-Stations-in-Nanjing.ipynb`: main analysis notebook
- `nanjing_charging_stations.csv`: scraped charging station POI data (if generated)

### Environment and Dependencies

- Python 3.x
- requests, pandas, geopandas, matplotlib, seaborn, scikit-learn, libpysal/esda (as needed)

### Usage

1. Open `EV-Charging-Stations-in-Nanjing.ipynb` in Jupyter Notebook.
2. Run the cells sequentially.
3. Note: the Amap API key is hard-coded in the notebook; replace it with an environment variable or remove it before public sharing.
