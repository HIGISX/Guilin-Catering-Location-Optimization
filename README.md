# Guilin-Catering-Location-Optimization
本项目所使用的数据来源于论文《Geospatial Optimization of Local Specialty Catering Facilities Under Hybrid Tourist–Resident Demand: A Case Study of Guilin》
各数据文件夹说明如下：
Architecture：建筑物数据，是构建候选选址点的基础数据
Boundary：研究区域边界数据
POI：桂林米粉店兴趣点数据，分析现状餐饮空间分布
Pop：桂林市人口栅格或统计数据，表征居民需求强度
Rent：桂林市租金数据，反映经济成本约束
TouristAttractions4A与5A：桂林市4A级与5A级旅游景区数据
IntegratedDemand：旅游与居民综合需求指数数据
SolutionResult：三种不同优化求解方法的结果数据，用于对比选址优化效果
SpaceAccessibility：空间可达性数据
## 致谢

本项目的核心算法部分得到了 [HiSpot](https://github.com/HIGISX/hispot) 库的支持。  
感谢 HiSpot 为选址优化相关研究与实践提供的重要算法基础。
