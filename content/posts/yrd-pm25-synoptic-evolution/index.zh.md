+++
date = '2026-07-04T00:00:00+08:00'
draft = false
title = '论文解读｜长三角近十年 PM2.5 污染事件主导天气型演变'
author = 'Zhongrui Xie'
description = '基于 2015–2025 年长三角 41 城 1,441 次 PM2.5 污染事件与 ERA5 再分析资料，结合 SOM 天气分型与马尔可夫链解析区域霾污染的气象演变机制（Atmospheric Research, 2026）。'
tags = ['PM2.5', 'Synoptic Classification', 'SOM', 'Yangtze River Delta', 'Atmospheric Research']
categories = ['Research']

[cover]
  image = '/images/papers/yrd-pm25-2026/graphical-abstract.jpg'
  alt = 'Graphical Abstract: Evolution of dominant synoptic weather patterns associated with PM2.5 pollution events in the YRD'
  caption = 'Graphical Abstract. 长三角近十年 1,441 次 PM2.5 污染事件的 SOM 天气分型与演变机制概念图'
  relative = false
+++

<div class="paper-card">
  <div class="paper-venue">Atmospheric Research · Volume 342 (2026), 109205 · Available online 4 July 2026</div>
  <div class="paper-en-title">Evolution of dominant synoptic weather patterns associated with PM<sub>2.5</sub> pollution events in the Yangtze River Delta over the past decade</div>
  <div class="paper-authors">
    <strong>Zhongrui Xie</strong><sup>a</sup>, Lili Shi<sup>b</sup>, Xianman Ye<sup>b</sup>, Qifan Shuai<sup>b</sup>, Yaofu Zhu<sup>c</sup>, Xiyao Chen<sup>a,**</sup>, Ben Ye<sup>a</sup>, Liang Xu<sup>d</sup>, Min Gao<sup>a</sup>, Shupeng Zhu<sup>a</sup>, Shoujuan Shu<sup>a</sup>, Renguang Wu<sup>a</sup>, Weijun Li<sup>a,e,*</sup>
  </div>
  <div class="paper-affil">
    <sup>a</sup> Department of Atmospheric Sciences, School of Earth Sciences, Zhejiang University ·
    <sup>b</sup> Hangzhou Ecological Environment Monitoring Center ·
    <sup>c</sup> Hangzhou Meteorological Bureau ·
    <sup>d</sup> College of Sciences, China Jiliang University ·
    <sup>e</sup> Western Zhejiang Field Research Station for Mountainous Heavy Rain, CMA
  </div>
  <div class="paper-links">
    <a class="paper-btn paper-btn-primary" href="https://doi.org/10.1016/j.atmosres.2026.109205" target="_blank" rel="noopener">DOI / 原文链接</a>
    <a class="paper-btn paper-btn-primary" href="/en/posts/yrd-pm25-synoptic-evolution/">English Version</a>
    <a class="paper-btn" href="#二数据来源与研究方法">数据与方法</a>
    <a class="paper-btn" href="#三主要研究结果">核心图表</a>
    <a class="paper-btn" href="#五代码与数据说明">代码与数据</a>
    <a class="paper-btn" href="#六引用格式">BibTeX 引用</a>
  </div>
</div>

<div class="paper-metrics">
  <div class="paper-metric-item">
    <div class="paper-metric-value">1,441 次</div>
    <div class="paper-metric-label">2015–2025.04 长三角 41 城 PM<sub>2.5</sub> 污染事件</div>
  </div>
  <div class="paper-metric-item">
    <div class="paper-metric-value">−18 天/年</div>
    <div class="paper-metric-label">全区污染天数近十年平均下降速率</div>
  </div>
  <div class="paper-metric-item">
    <div class="paper-metric-value">−8.6 天/年</div>
    <div class="paper-metric-label">春夏 PM<sub>2.5</sub>–O<sub>3</sub> 复合型（P3）降幅最快</div>
  </div>
  <div class="paper-metric-item">
    <div class="paper-metric-value">68% 方差</div>
    <div class="paper-metric-label">2×3 SOM 提取 6 类主导环流型（P1–P6）</div>
  </div>
</div>

## 研究亮点（Highlights）

1. 利用自组织映射神经网络（SOM）对 2015 年 1 月至 2025 年 4 月长三角 1,441 次 PM<sub>2.5</sub> 污染事件进行客观天气分型，识别出六类主导环流型（P1–P6）。
2. 长三角区域污染事件整体以约 **18 天/年** 的速率显著减少，其中春夏主导的 PM<sub>2.5</sub>–O<sub>3</sub> 复合污染型（P3）降幅最为显著，达到 **8.6 天/年**。
3. 受冷锋与亚洲沙尘远距离输送影响的 P6 型发生频次在近十年保持稳定（无显著下降趋势），且具有最广的空间影响范围与最高的人口加权暴露浓度。
4. 秋冬季主导污染天气型具有相似的气象演变特征，污染峰值普遍对应行星边界层高度（PBLH）的最低谷。
5. 马尔可夫链转移概率矩阵定量揭示了不同污染天气型之间的持续性与相互转换规律，为基于天气分型的区域联防联控与提前预警提供了物理框架。

---

## 一、研究背景与科学问题

在国家清洁空气行动计划及一系列区域联防联控政策的持续推进下，中国 PM<sub>2.5</sub> 浓度在过去十年实现了显著下降。然而，作为中国经济核心引擎与人口高度密集区域，长三角城市群（包括上海、江苏、浙江和安徽 41 个地级及以上城市）的大气污染过程不仅受复杂人为源排放驱动，还受到大尺度天气环流与局地边界层气象条件的强烈调制，区域性霾污染事件仍时有发生。

既有关于气象条件与空气污染关系的研究，大多停留在单站点或格点尺度的相关统计，或依赖单点单层后向轨迹模型（如 HYSPLIT、PSCF），难以系统刻画区域尺度天气环流型对长三角多城市协同污染的综合控制作用；而传统线性分类方法（如 T-PCA、EOF、K-means）在刻画高维非线性大气环流连续演变方面亦存在局限。针对上述不足，本研究从区域整体视角出发，结合非线性神经网络天气分型与多要素合成诊断，系统解析近十年长三角 PM<sub>2.5</sub> 污染事件主导天气型的时空演变、暴露风险及动力转换机制。

---

## 二、数据来源与研究方法

本研究整合了中国环境监测总站发布的 2015 年 1 月至 2025 年 4 月长三角 41 个城市逐日 PM<sub>2.5</sub> 观测资料（并以 PM<sub>10</sub> 与 O<sub>3</sub> 作为辅助指标），以及欧洲中期天气预报中心（ECMWF）0.25° × 0.25° 分辨率的 ERA5 再分析资料（涵盖 850 hPa 位势高度、风场、海平面气压 SLP、2 m 气温及行星边界层高度 PBLH）。参照《环境空气质量标准》（GB 3095–2012），将日均 PM<sub>2.5</sub> 浓度超过 75 μg/m<sup>3</sup> 界定为超标，凡长三角 41 城中至少有 1 座城市超标即记为一次区域污染日，研究时段内共识别出 **1,441 次** 污染事件。

在分析框架上，研究依次构建了四个核心模块：首先，基于 Python `MiniSom` 库对污染日 08:00 UTC、26–41°N 与 106–123°E 区域内的 850 hPa 位势高度场进行自组织映射（SOM）非线性聚类，经比较 2×2（解释方差 58%）与 3×3（72%）拓扑后，选取兼顾分型区分度与样本代表性的 **2×3 拓扑（6 个节点，解释方差约 68%）** 划分出 P1–P6 六类主导污染天气型；其次，结合国家统计局各市常住人口数据，计算不同天气型下的省域与区域人口加权 PM<sub>2.5</sub> 暴露浓度（PWE）；再次，围绕污染发生日（Day 0）构建前后共 10 天（Day −5 至 Day +5）的 PM<sub>2.5</sub>、2 m 气温与边界层高度合成演变剖面；最后，将非污染日定义为状态 P0，构建 7×7 一阶马尔可夫转移概率矩阵（TPM），并依据 Wilks (2019) 方法检验 90% 与 95% 置信水平下的统计显著性，以区分系统性环流惯性与随机涨落。

---

## 三、主要研究结果

### 3.1 长三角 PM<sub>2.5</sub> 污染的时空分异与十年演变

近十年长三角 PM<sub>2.5</sub> 污染呈现显著的“西北高、东南低”空间梯度。年均 PM<sub>2.5</sub> 浓度高于 45 μg/m<sup>3</sup>、年均超标天数超过 40 天的高值区主要集中在安徽北部与江苏中北部，而上海及浙江大部污染水平相对较低，城际年均超标天数差距高达 **70.8 天**（相当于两个月）。在时间趋势上，所有 41 个城市的年均 PM<sub>2.5</sub> 浓度与超标天数均呈下降态势，多城平均浓度降幅为 **2.6 μg/(m<sup>3</sup>·年)**，超标天数平均减少 **6.3 天/年**（其中合肥降幅最大，达 10.4 天/年，p < 0.001；舟山、黄山、温州降幅最小，分别为 1.0、1.4 和 1.8 天/年）。

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig1.jpg" alt="Fig. 1 Spatial distribution and trends of PM2.5 pollution in the YRD" loading="lazy">
  <figcaption><strong>Fig. 1.</strong> 近十年长三角各城市 PM<sub>2.5</sub> 污染空间分布与线性趋势：(a) 年均 PM<sub>2.5</sub> 浓度（μg/m<sup>3</sup>）；(b) 年均超标天数（日均 PM<sub>2.5</sub> &gt; 75 μg/m<sup>3</sup>）；(c) 年均浓度变化趋势；(d) 年均超标天数变化趋势。</figcaption>
</figure>

从区域总体频次与季节结构来看，长三角污染总天数自 2015 年以来以约 **18 天/年** 的速率持续下降，且超过 **70%** 的污染事件集中在秋冬季（10 月至次年 2 月），夏季（6–8 月）频次最低。值得指出的是，在 1,441 个污染日中，有 **63%（914/1,441）** 同时影响超过 5 个城市；若按新修订的 GB 3095–2026 标准（日均阈值收紧至 60 μg/m<sup>3</sup>，2031 年进一步收紧至 50 μg/m<sup>3</sup>）回溯评估，50 μg/m<sup>3</sup> 阈值下多城区域性污染占比将高达 **96.3%（1,389/1,441）**，印证了长三角霾污染本质上受区域尺度天气系统主导。

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig2.jpg" alt="Fig. 2 Annual and monthly frequency and percentage of P1-P6" loading="lazy">
  <figcaption><strong>Fig. 2.</strong> 2015 年以来六类主导污染天气型（P1–P6）的频次与占比演变：(a) 年发生频次；(b) 年相对占比；(c) 逐月发生频次；(d) 逐月相对占比。</figcaption>
</figure>

---

### 3.2 六类主导污染天气型（P1–P6）的环流结构与趋势分异

通过 850 hPa 位势高度异常与海平面气压异常合成分析，六类天气型展现出鲜明的环流配置与季节分工：冬季（11 月至次年 2 月）由 **P1（高压脊主导型）**、**P2（弱槽控制型）** 和 **P5（北部强高压型）** 共同主导，合计贡献超过 80% 的污染事件；**P4（纬向西风输送型）** 与 **P3（深槽主导型）** 在春夏过渡期占比上升，其中 **P3** 在 5–8 月占据绝对主导（>60%），对应强暖湿西南气流与较高大气氧化性背景下的 PM<sub>2.5</sub>–O<sub>3</sub> 复合污染；**P6（西南高压/冷锋沙尘型）** 则在 850 hPa 呈现显著西北气流与地面强高压配置。

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig3.jpg" alt="Fig. 3 Composite anomalies of 850 hPa Z and wind for P1-P6" loading="lazy">
  <figcaption><strong>Fig. 3.</strong> 六类污染天气型（P1–P6）对应的 850 hPa 位势高度合成异常（填色，gpm）与合成风场（箭头，m/s）。绿色打点与绘出风矢量均通过 95% 置信度检验。</figcaption>
</figure>

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig4.jpg" alt="Fig. 4 Composite anomalies of SLP and 2m wind for P1-P6" loading="lazy">
  <figcaption><strong>Fig. 4.</strong> 六类污染天气型（P1–P6）对应的海平面气压合成异常（填色，hPa）与 2 m 合成风场（箭头，m/s）。绿色打点与绘出风矢量通过 95% 置信度检验。</figcaption>
</figure>

在总量下降的背景下，六类天气型的内部结构发生了显著变迁（见下表）。**P3** 下降速率最快（**−8.6 天/年**，p = 0.0011），相对占比同步以 −3%/年缩减，反映出近年减排显著削弱了传统夏季二次气溶胶主导的复合污染；**P2** 虽绝对天数下降 −2.2 天/年，但相对占比反升 +1%/年；而 **P5（−0.9 天/年，p = 0.33）** 与 **P6（−1.2 天/年，p = 0.12）** 均未表现出显著下降趋势，表明受冷空气与上游跨区域沙尘输送驱动的污染事件对局地减排响应有限。

| 天气型 | 主要环流与季节特征 | 年际变化趋势 (天/年) | 显著性 | 污染城市数均值 (IQR / 中位数) | 全区 PWE 均值 (μg/m<sup>3</sup>) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **P1** | 高压脊主导、弱风辐散（秋冬） | −3.1 | p = 0.0218 | 12.0 (3–20 / 8) | 63.1 |
| **P2** | 弱槽控制、风切变与逆温（秋冬，占比 +1%/年） | −2.2 | p = 0.0012 | 12.6 (3–21 / 8) | 63.7 |
| **P3** | 深槽暖湿西南风、PM<sub>2.5</sub>–O<sub>3</sub> 复合（春夏，占比 −3%/年） | **−8.6** | p = 0.0011 | 6.6 (1–9 / 4) | 52.0 |
| **P4** | 纬向西风输送（冬春过渡） | −2.1 | p = 0.0069 | 12.8 (3–20 / 9) | 56.0 |
| **P5** | 北部强高压、偏北风输送（冬季） | −0.9 | p = 0.33 | 10.0 (2–15 / 7) | 65.8 |
| **P6** | 西南强高压、强西北风、冷锋–沙尘–霾复合 | −1.2 | p = 0.12 | **14.7 (4–39 / 12)** | **69.7** |

---

### 3.3 空间影响范围、污染物异常与人口暴露特征

不同天气型对应的污染覆盖范围与人口加权暴露（PWE）差异显著。全区 PWE 浓度排序为 **P3 (52.0) < P4 (56.0) < P1 (63.1) < P2 (63.7) < P5 (65.8) < P6 (69.7 μg/m<sup>3</sup>)**。尽管 **P6** 的年频次并非最高，但其影响城市数最多（均值 14.7 城、中位数 12 城，四分位距 4–39 城），在空间上呈现出覆盖长三角全域的均匀正异常，且伴随显著升高的 PM<sub>10</sub> 正异常，清晰指向亚洲沙尘远距离输送与冷锋前区域霾的叠加效应；在此情景下，即便总体暴露风险较低的浙江与上海，其 PWE 也分别攀升至 58.2 与 60.5 μg/m<sup>3</sup>。省际对比方面，安徽与江苏风险普遍较高，且在 P5 北部强高压东北风辐合情景下，上风向江苏的 PWE（73 μg/m<sup>3</sup>）反超下风向安徽（72 μg/m<sup>3</sup>）。

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig5.jpg" alt="Fig. 5 Box-and-whisker plots of polluted city counts under P1-P6" loading="lazy">
  <figcaption><strong>Fig. 5.</strong> 六类天气型下长三角单日重污染/超标城市数（日均 PM<sub>2.5</sub> &gt; 75 μg/m<sup>3</sup>）分布箱线图。箱内横线为中位数，圆点为均值。</figcaption>
</figure>

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig6.jpg" alt="Fig. 6 Spatial distribution of PM2.5 anomalies under P1-P6" loading="lazy">
  <figcaption><strong>Fig. 6.</strong> 六类天气型（P1–P6）对应的长三角各城市 PM<sub>2.5</sub> 浓度异常空间分布（相对各城市 2015–2024 年均值偏差）。</figcaption>
</figure>

---

### 3.4 污染过程气象要素演变与天气型马尔可夫转移

围绕污染日（Day 0）展开的 10 天时间剖面（Fig. 7）进一步揭示了三类截然不同的物理演变路径：第一类为秋冬主导型（**P1、P2、P4、P5**），其 10 天内气温波动稳定在 ±1 °C 以内，污染峰值与边界层高度（PBLH）降至最低谷同步出现，并于 Day +1 起逐步恢复，在业务管理中可归并为一类静稳累积模态；第二类为春夏复合型（**P3**），全程维持 16–18 °C 较高气温与相对偏高的边界层，温度在 Day 0 达峰，暖湿平流与强光化学氧化性共同促进二次气溶胶与臭氧生成；第三类为冷锋—沙尘复合型（**P6**），其多城平均 PM<sub>2.5</sub> 在整个 10 天窗口内均处于最高水平，气温自 Day −5 持续下降并于 Day +1 达到 4–6 °C 最低值，同时边界层高度在 Day +1 至 Day +2 持续走低，致使高浓度 PM<sub>2.5</sub> 连续维持约 **4 天（Day 0 至 Day +3）**。

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig7.jpg" alt="Fig. 7 Evolution of PM2.5, 2m temperature, and PBLH from Day -5 to Day +5" loading="lazy">
  <figcaption><strong>Fig. 7.</strong> 不同天气型污染事件前后 5 天（Day −5 至 Day +5）关键要素合成演变：(a) PM<sub>2.5</sub> 浓度；(b) 2 m 气温；(c) 行星边界层高度（PBLH）。</figcaption>
</figure>

一阶马尔可夫转移概率矩阵（Fig. 8）定量刻画了污染天气的“粘性”与转换路径。污染一旦建立，次日直接转为清洁日（P0）的概率仅为 **12.6%–32.5%**，表明区域污染普遍具有较强的持续惯性。各天气型的次日自维持概率排序为：**P3 (52.3%) > P5 (44.8%) > P1 (34.1%) > P6 (29.9%) > P2 (28.6%) > P4 (26.5%)**。在跨型转换方面，冷锋沙尘型 **P6** 次日有 **24.1%** 转为 **P1**、**18.2%** 转为 **P5**，体现出冷空气过境后高压控制引发区域静稳霾接续的典型链条；而秋冬四型之间亦存在高频互转（如 P2 → P1 达 27.6%、P4 → P2 达 25.4%、P1 → P2 达 17.5%）。

<figure class="paper-figure">
  <img src="/images/papers/yrd-pm25-2026/fig8.jpg" alt="Fig. 8 Transition probability matrix of pollution weather types" loading="lazy">
  <figcaption><strong>Fig. 8.</strong> 污染天气型（P1–P6）与清洁日（P0）之间的一阶马尔可夫转移概率矩阵（%）。星号表示通过显著性检验（* 为 90%，** 为 95% 置信水平）。</figcaption>
</figure>

---

## 四、结论与区域联防联控启示

本研究基于近十年高密度城市观测与 ERA5 再分析资料，系统阐明了长三角 PM<sub>2.5</sub> 污染事件主导天气型的结构变迁与动力演变规律。随着国内减排持续见效，以 P3 为代表的春夏光化学复合污染已出现大幅回落，但秋冬季静稳积聚型（P1、P2、P5）仍占据全年污染主体，而受气候变率与跨区域传输主导的冷锋—沙尘复合型（P6）频次并未随局地减排显著下降，且造成最广的污染覆盖、最高的人口暴露与长达数日的持续重污染。

面向未来更严格的空气质量标准（GB 3095–2026），长三角大气污染治理亟需从以行政边界为主导的管控模式，进一步转向**基于天气环流分型的区域协同联防联控**。在实际预警业务中，可将“持续 2–3 天以上的秋冬季静稳环流与边界层压缩”以及“上游区域伴随强西北风的 PM<sub>10</sub> 沙尘异常”作为核心前置指标，提前触发分型分级应急减排与健康防护响应，从而提升区域重污染预报的精准度与公众健康保护效益。

---

## 五、代码与数据说明

- **观测与再分析数据**：城市空气质量日值数据源自中国环境监测总站全国城市空气质量实时发布平台，气象再分析场源自 ECMWF ERA5，常住人口数据源自国家统计局。论文整理数据集可向通讯作者（`12138042@zju.edu.cn`）申请获取。
- **分析与绘图脚本**：SOM 聚类（`MiniSom`）、ERA5 环流合成与显著性检验、人口加权暴露（PWE）及马尔可夫转移概率矩阵分析脚本正在批量整理归档中，后续将补充至 GitHub 仓库并在此处提供链接。

---

## 六、引用格式

> Xie, Z., Shi, L., Ye, X., Shuai, Q., Zhu, Y., Chen, X., Ye, B., Xu, L., Gao, M., Zhu, S., Shu, S., Wu, R., & Li, W. (2026). Evolution of dominant synoptic weather patterns associated with PM<sub>2.5</sub> pollution events in the Yangtze River Delta over the past decade. *Atmospheric Research*, 342, 109205. https://doi.org/10.1016/j.atmosres.2026.109205

<div class="paper-cite">
<details>
<summary>展开 BibTeX 引用</summary>

```bibtex
@article{Xie2026YRD,
  title   = {Evolution of dominant synoptic weather patterns associated with PM2.5 pollution events in the Yangtze River Delta over the past decade},
  author  = {Xie, Zhongrui and Shi, Lili and Ye, Xianman and Shuai, Qifan and Zhu, Yaofu and Chen, Xiyao and Ye, Ben and Xu, Liang and Gao, Min and Zhu, Shupeng and Shu, Shoujuan and Wu, Renguang and Li, Weijun},
  journal = {Atmospheric Research},
  volume  = {342},
  pages   = {109205},
  year    = {2026},
  issn    = {0169-8095},
  doi     = {10.1016/j.atmosres.2026.109205},
  url     = {https://doi.org/10.1016/j.atmosres.2026.109205}
}
```

</details>
</div>

<div class="paper-ai-note">
  声明：本论文介绍网页基于已发表论文印出稿内容，由 AI 助手 <strong>Antigravity（Gemini 4）</strong> 辅助生成与排版整理。
</div>
