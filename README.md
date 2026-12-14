# Awesome AI 三维建筑生成

**Papers · Code · Datasets · Metrics · Research Insights**

三维建筑形体、结构化几何、多层空间、可执行程序、城市资产与几何到模拟接口。

[专题综述](docs/research-brief.md) · [研究比较](docs/evidence.md) · [数据与指标](docs/benchmarks.md) · [逐篇分析](docs/papers.md) · [代码与数据](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![条件生成道路与建筑布局](assets/figures/robus-multimodal-height-layouts-2026-fig-07.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-07.png)

**条件生成道路与建筑布局。** 道路生成器接收属性条件；建筑图生成结合街区边界、图编码和建筑属性。

图7 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](docs/benchmarks.md) · [作者代码与实现](docs/software.md) · [来源索引](docs/by-source.md)

## Contents · 目录

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [综述](#综述)
  - [图像与点云到建筑形体](#图像与点云到建筑形体)
  - [线框与结构化几何](#线框与结构化几何)
  - [交互与可控重建](#交互与可控重建)
  - [构件与程序化生成](#构件与程序化生成)
  - [楼群与城市生成](#楼群与城市生成)
  - [多层建筑与场景](#多层建筑与场景)
  - [形体数据与评价](#形体数据与评价)
  - [重建到性能模拟](#重建到性能模拟)
  - [交互建模前序](#交互建模前序)

## 数据与指标

[数据与指标](docs/benchmarks.md) · [JSON](data/study-protocols.json) · [CSV](data/study-protocols.csv)

[![数据表示沿处理链保持对应](assets/figures/robus-multimodal-height-layouts-2026-fig-02.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-02.png)

**数据表示沿处理链保持对应。** 道路、绿地、水体和建筑信息经对齐与裁剪，组织成图像、图结构和文本条件。

图2 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## 代码与数据

[代码与数据](docs/software.md) · [来源索引](docs/by-source.md)


## News


- **2026-12-13：** 增补4张有来源及许可标注的论文原图，连接方法、结果与评价解读。

- **2026-12-11 · 几何与编辑比较：** 整合28项长方体/IFC编辑、程序CAD、屋顶线框、实体有效性、多模态对齐及内存/视点预算评价，将已有数值结果接入同条件比较设计。

- **2026-12-11 · 表征与观测：** 整理25项屋顶几何、图纸转BIM、线框、程序模型与城市场景研究；分别记录观测预算、几何阶段、程序执行和纹理评价。

- **2026-12-10：** 新增十二项研究，覆盖联合网格拓扑、合成屋顶监督、语义LoD3、高斯到网格与可复用室内程序；新增六条洞见，贯通结构有效性、观测质量与批量生成成本。

- **2026-12-10：** 新增十项研究，覆盖可编辑构件、层级重建、参数CAD、实体有效性与模拟接口；补充连续修改、工程关系、观测尺度和建模预算比较。

- **2026-12-10 · 几何、编辑与模拟：** 对照[ProxyBuild](https://arxiv.org/abs/2609.23386)的约束装配、[Any2Building](https://arxiv.org/abs/2611.23187)的多模态观测与[GEMA](https://doi.org/10.1016/j.autcon.2026.106981)的外壳转换，沿中间几何、任务指标和物理输入组织阅读。

## Research Insights



### 1. 对象与程序：让设计修改有明确的保持对象

- **从点操作走向构件编辑。** [Drag2Build](https://doi.org/10.52842/conf.caadria.2024.1.169)编辑单图建筑点云；[CRAB](https://doi.org/10.1145/3829340.3842245)联合编码墙线、厚度、门窗宿主和邻接；[ARCH3D](https://arxiv.org/abs/2611.36220)用对象层级组织构件。连续移动窗、调整墙厚、删除附属物时，应检查目标实现、保留区域漂移和连接变化。
- **程序提供可复用的操作单元。** [Visual-to-Executable](https://arxiv.org/abs/2611.03143)把视觉结构转成可执行规则；[Building New York City with Agents](https://arxiv.org/abs/2612.07444)按场地、体量、楼层、立面等层级生成，并将重复构件汇集为参数化技能。程序长度、执行成功率、参数有效性和跨建筑技能迁移，比单次效果图更能说明复用价值。

### 2. 几何与拓扑：表征决定可生成和可修订的结构

- **候选空间决定错误出现在哪里。** [PolyFit](https://doi.org/10.1109/iccv.2017.258)选择候选面，PolyGNN选择候选体，[PC2Mesh](https://doi.org/10.1016/j.isprsjprs.2026.09.022)联合生成几何与拓扑token。候选召回、选择误差、最终闭合性应逐层报告；[Delaunay Canopy](https://doi.org/10.1007/978-3-032-37432-5_33)等几何先验还可分别加入采样和结构选择。

[![按坐标轴分配离散词表](assets/figures/bdc-perceptual-loop-lod2-2026-fig-04.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-04.png)

**按坐标轴分配离散词表。** x、y、z坐标进入各自的离散空间，再由自回归序列构造建筑网格；评价时同时记录量化精度、序列长度和网格结构。

图4 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **反馈粒度与监督来源需要分开比较。** [BuildingGPT](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html)采用序列偏好，GREO使用边级反馈，BWFNet引入足迹弱标注。相同标注与候选预算下，漏边、伪边和拓扑有效率能更直接定位收益。
- **连接还要落到建筑用途。** [Building-GAN](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf)、Building-Diffusion与MANSION分别连接功能图、体素和场景。多层测试应保留楼层对应、楼梯、门墙和孤立空间检查；参数化屋顶或网格转CAD还需检查操作可执行性及编辑后的实体有效性。

### 3. 观测与补全：给可见结构和推断结构保留来源

- **输入范围也是先验。** [开放边界补全研究](https://doi.org/10.1016/j.autcon.2026.107052)区分完整对象框、部分观测框和检测框。[OccuPoint2Roof](https://doi.org/10.1016/j.jfranklin.2026.109128)先检测可见角点，再补缺失角点并决定连接；合成遮挡实验的顶点F1与边F1为0.933和0.913。评价时分别保留缺失区域、原可见区域、闭合率和错误跨洞连接。
- **多模态收益受配准和尺度影响。** [LoD2-Former](https://doi.org/10.5194/isprs-annals-XI-2-2026-187-2026)融合航片与高度图，[双视图重建](https://doi.org/10.1016/j.autcon.2026.107138)通过极线采样建立对应。[多源LoD2融合](https://doi.org/10.5194/isprs-annals-XI-2-2026-127-2026)在1000栋建筑上报告0.445米屋顶表面RMSE，街景纹理另成分支。几何精度、配准误差和纹理覆盖应分别计量。

[![共享样本上的高度图比较](assets/figures/cityzen-monocular-roof-models-2026-fig-03.png)](assets/figures/cityzen-monocular-roof-models-2026-fig-03.png)

**共享样本上的高度图比较。** 同一Bologna样本并列呈现参考nDSM、DSMNet、HTC-DC-Net与TSE-Net输出。结合楼体边缘、局部细节及逐像素和逐建筑误差，追踪高度先验向三维几何的传播。

图3 · Mehmet Büyükdemircioğlu et al. · [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **增加观测也有成本。** 补拍、[无人机轨迹规划](https://doi.org/10.1016/j.autcon.2026.106775)和[人工影像角点](https://doi.org/10.14358/PERS.25-00218R3)都会改变输入信息。记录实际视点、可见覆盖、人工修正时间及采集成本，才能与增加模型先验或合成训练样本公平比较。

### 4. 立面与细节：把开口、表面和资产信息分层量测

- **窗的语义要对应三维尺寸。** [SAAF](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf)提供墙窗掩码，窗口条件方法引入窗墙比控制。分割IoU、渲染窗墙比、三维开口面积和现场尺寸各有量测对象；相机、朝向和遮挡误差会沿转换传播。[GT-LOD3](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026)的32个成对建筑实例可支持屋顶、开口和语义层级检查。
- **图像边界的改进要追踪到网格。** [SharpSplat](https://arxiv.org/abs/2607.03872)监督RGB边界，[SF-Recon](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026)利用法线梯度、跨视筛除和深度约束生成网格。保存边界图、高斯、深度与网格，分别检查图像质量、平面误差、接缝和实体有效率。
- **细节预算应服从用途。** [REUrbanGS](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html)控制LoD密度，[DGE-GS](https://doi.org/10.1016/j.jobe.2026.116976)沿缺陷边界增密。高斯数量、面数和局部修订成本应与巡检、测量或模拟精度成对报告；纹理、曝光和HBIM对象身份也应各自验收。


[![建筑层级与细节目标](assets/figures/bdc-perceptual-loop-lod2-2026-fig-01.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-01.png)

**建筑层级与细节目标。** 并列展示LoD2.0与LoD2.1/2.2的几何差异，将屋顶组合、附属构件和几何细分程度作为各自的评价对象。

图1 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. 城市生成：同时看条件控制、持续扩展与地域迁移

- **地理对齐与外观质量分开检查。** [Sat2City v2](https://arxiv.org/abs/2606.24138)从v1的合成高度图与随机外观扩展到真实影像、弱对齐纹理网格，并以生成几何锚定材质。评价应保留几何、纹理、地理对齐和整城留出结果。

[![在整片城区定位质量薄弱实例](assets/figures/bdc-perceptual-loop-lod2-2026-fig-07.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-07.png)

**在整片城区定位质量薄弱实例。** 京都城区的生成实例按BMQI质量高亮；保留建筑级评分与城市空间位置，可进一步按屋顶类型和邻域条件汇总误差。

图7 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **扩展会改变已有区域。** [SynCity](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html)逐块融合，Yo’City采用层次规划与场景图。逐轮记录旧区域漂移、接缝、实例重复和约束满足，比只评价最后一张城市图更能反映持续生成能力。
- **控制条件与迁移难度共同定义任务。** [RoBus](https://doi.org/10.3390/computers15080488)对齐道路、高度、影像和文本，以空间连通分组处理重叠瓦片；[ArchWorld](https://neurips.cc/virtual/2026/poster/149360)关注地域误差。按城市、建筑类型、遮挡和高度来源分组，分别报告控制满足、多样性与跨城误差。

[![由建筑轮廓匹配三维资产](assets/figures/robus-multimodal-height-layouts-2026-fig-09.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-09.png)

**由建筑轮廓匹配三维资产。** 二维轮廓匹配和三维特征相似度共同检索候选建筑资产，形成可感知的城市场景。

图9 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. 评价：同时报告表面、关系和全输入覆盖

- **几何贴近与工程通过率能给出不同排序。** [S2Bench](https://arxiv.org/abs/2611.28197)中，Sol的5厘米覆盖率为95.6%、mIoU为63.2%、全场景工程通过率为27.3%；Opus的工程通过率为37.5%。门窗宿主、墙缝、支撑路径和构件身份，应与表面误差并列。

[![把网格质量分解到结构因素](assets/figures/bdc-perceptual-loop-lod2-2026-fig-03.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-03.png)

**把网格质量分解到结构因素。** BMQI分别组合屋顶邻接与丰富度、立面竖直性和整体封闭性。几何距离与这些结构分项配对报告，便于定位表面接近且连接质量各异的实例。

图3 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **有效率必须标明分母。** [APM的RPLAN实验](https://arxiv.org/abs/2611.40922)在1000输入上返回859布局，其中732有效：返回有效率85.2%，全输入有效覆盖73.2%。输入、返回、完成、有效与失败类型应同时列出；完整住宅的同任务书比较另有设置。
- **尺度与搜索预算属于结果条件。** [AstraLOD3](https://arxiv.org/abs/2609.28061)按每栋建筑的SfM尺度计算点云指标；[网格到CAD](https://doi.org/10.1016/j.jag.2026.105583)比较10、20、100条候选序列。比较前统一米制尺度、相机和采样，并列出候选数、修订次数与总时长。形态来源识别、形态相似和功能评价也应使用各自的标签。


[![让矢量评价覆盖位置、边界与实例](assets/figures/roofvip-vector-image-benchmark-2026-fig-09.png)](assets/figures/roofvip-vector-image-benchmark-2026-fig-09.png)

**让矢量评价覆盖位置、边界与实例。** 四个完整面板依次解释位置精度、线距离、重建评分和计数完整度。位置误差、建筑与屋顶F1以及实例数量各自对应清楚的比较对象。

图9 · Chaikal Amrullah et al. · [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 7. 物理接口：沿几何转换追踪能耗、风与日照误差

- **明确哪些信息来自观测、推断或人工补充。** [Vector2BEM](https://doi.org/10.1016/j.autcon.2026.106882)需要人工补充竖向尺寸；[GEMA](https://doi.org/10.1016/j.autcon.2026.106981)检查重建与模拟使用。几何、空间拓扑、围护与HVAC信息应分别登记，Ideal Loads等系统假设也应保留。
- **修复收益用共同物理任务衡量。** [LoD2图修复](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-293-2026)连接水密性与流形一致性，[卫星风环境流程](https://doi.org/10.1016/j.buildenv.2026.114811)将规则化足迹送入CFD。保存原模型、修复模型和参考模型，在统一天气、材料、设备与时程下比较求解成功率、物理误差和修复量。
- **筛选、回灌与引导改变生成流程的不同环节。** [热舒适扩散](https://doi.org/10.1016/j.buildenv.2026.115368)将较优模拟样本回灌训练，[Text2BIM](https://doi.org/10.1061/JCCEE5.CPENG-6386)使用领域规则，[Sketch-to-Energy](https://doi.org/10.1016/j.enbuild.2026.117387)连接逐时负荷。比较best-of-N、数据回灌和条件引导时，共享生成与求解预算，并对选中方案独立复核。


[![用共同预算比较逐轮质量筛选](assets/figures/bdc-perceptual-loop-lod2-2026-fig-05.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-05.png)

**用共同预算比较逐轮质量筛选。** 四组独立序列展示BMQI阈值筛选中的形态变化。与物理评价连接时，分别记录评分接受、几何修复和模拟求解环节的候选数与成本。

图5 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 8. 成本与方案覆盖：计入共享准备、重复输出和失败

- **指标空间的候选数可能高估设计选择。** [街区描述符投影研究](https://doi.org/10.1016/j.apenergy.2026.128733)把2000个NSGA-II指标候选投影为51个唯一可行街区。应报告唯一几何、可行覆盖和独立物理排序，再决定增加采样还是改进逆映射。
- **复用收益随实例数量变化。** [APM](https://arxiv.org/abs/2611.40922)复用代理开发出的程序，[SemLite-GS](https://arxiv.org/abs/2611.19773)共享初始化、选择性更新实例。累计成本应包含程序开发、SfM、分割、初始化、单次执行和人工修订；在相同有效覆盖与质量下，比较不同生产规模的平均成本。


[![把输入来源带入整城模型比较](assets/figures/cityzen-monocular-roof-models-2026-fig-05.png)](assets/figures/cityzen-monocular-roof-models-2026-fig-05.png)

**把输入来源带入整城模型比较。** 同一Bologna瓦片与视角中，上图为CityZen预测高度驱动的模型，下图为Roofer的LiDAR高度驱动模型。比较时登记各自采集、训练、推断与修订成本，并统一建筑匹配和高度基准。

图5 · Mehmet Büyükdemircioğlu et al. · [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Papers

### 综述

- **[2026-12] [Computer-aided architectural design for building façades: Systematic literature review](https://doi.org/10.1016/j.autcon.2026.107227)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107227)

  梳理2015–2025立面CAAD文献，以规则、参数/混合及生成式机器学习三类方法组织比较。

- **[2026-10-01] [Generative artificial intelligence in building facade design: Models, applications, and future directions](https://doi.org/10.1016/j.buildenv.2026.115041)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115041)

  按模型、输入输出、评价及七类应用整理立面生成研究，连接设计、重建、性能、人本与遗产场景。

- **[2026-10] [Artificial intelligence for generative urban design: A systematic literature review and multi-dimensional framework using large language models](https://doi.org/10.1016/j.scs.2026.107864)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107864)

  系统梳理AI生成式城市设计，以大语言模型辅助文献筛选并结合人工交叉核查，对108项研究作五维分析。

- **[2026-03-23] [From representation to foresight? How 3D urban simulations and deep learning are reshaping theoretical and quantitative geography](https://doi.org/10.1016/j.cities.2026.107547)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2026.107547) · [Project](https://ssrn.com/abstract=6459436)

  综合1986–2025年三维城市模拟与深度学习的关系，以体量表示、空间实验、算法前瞻及治理组织研究脉络。

- **[2026-02] [Indoor scan-to-BIM automation: From mobile perception to 3D building modelling](https://doi.org/10.1016/j.autcon.2025.106731)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2025.106731)

  以移动感知、点云语义分割和建筑构件建模串联室内Scan-to-BIM，并梳理设备、基准及评价指标。

- **[2025-11-01] [A systematic review of artificial intelligence for capturing real-world structures into building information modelling](https://doi.org/10.1016/j.jobe.2025.114093)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114093)

  按研究问题、纳排、统计与综合四阶段梳理AI在Scan-to-BIM中的点云分割及模型生成应用。

- **[2025-05-08] [3D Scene Generation: A Survey](https://doi.org/10.1007/s11263-026-02999-6)** · *International Journal of Computer Vision*

  [Paper](https://doi.org/10.1007/s11263-026-02999-6) · [PDF](https://arxiv.org/pdf/2505.05474) · [Project](https://github.com/hzxie/Awesome-3D-Scene-Generation)

  按程序化、原生三维、图像与视频驱动四类梳理场景生成，连接表示、条件、数据、评测与应用。

- **[2024-10-10] [A Survey on Deep Learning for Design and Generation of Virtual Architecture](https://doi.org/10.1145/3688569)** · *ACM Computing Surveys*

  [Paper](https://doi.org/10.1145/3688569)

  围绕虚拟建筑的三维生成、设计交互及深度学习梳理数据、多模态、设计直觉与生成框架，并讨论设计者协作。

### 图像与点云到建筑形体

- **[2026-11-26] [ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.36220) · [PDF](https://arxiv.org/pdf/2611.36220)

  智能体结合照片语义、分割掩码和稠密COLMAP测量生成层级模型，再迭代检查与修改。对象层级让附属物删除和构件编辑具有明确目标。

- **[2026-11-17] [Any2Building: Unifying Point Clouds and Images for Building Reconstruction via Shared Spatial Queries](https://arxiv.org/abs/2611.23187)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.23187) · [PDF](https://arxiv.org/pdf/2611.23187) · [Project](https://henryhoou.github.io/Any2Building/) · [Code](https://github.com/HenryHoou/Any2Building)

  以占据监督的共享三维查询对齐点云、俯视图及几何先验，统一结构生成，再通过表面流模型与低多边形重构获得LoD2。

- **[2026-11-15] [SemLite-GS: Semantic-Selective Parallel Gaussian Splatting for Lightweight Building Reconstruction from UAV Oblique Imagery](https://arxiv.org/abs/2611.19773)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.19773) · [PDF](https://arxiv.org/pdf/2611.19773v1)

  正射参考图统一建筑身份并传播到斜视影像；并行PGSR仅更新目标高斯、保留上下文遮挡，再用建筑平面指导SDF优化和自适应面分配。

- **[2026-11] [Automatic scan-to-BIM framework for building structures with incomplete point cloud data](https://doi.org/10.1016/j.autcon.2026.107161)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107161)

  面向不完整点云的结构Scan-to-BIM，沿坐标轴切片分析柱梁点集并恢复框架构件几何。

  受控钢筋混凝土框架实验构成明确的评价场景。比较可分开改变缺失位置、遮挡比例和点密度，分别记录梁柱检出、截面尺寸、轴线与连接关系，并增加实楼外部测试。

- **[2026-11] [Automated dimension-aware BIM reconstruction from annotated floorplans through optimization-based text–geometry matching](https://doi.org/10.1016/j.autcon.2026.107204)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107204) · [Project](https://research.chalmers.se/publication/554882/file/554882_Fulltext.pdf)

  以优化式文字—几何匹配连接图纸尺寸标注与几何，重建面向工程评价的尺寸感知BIM。

  输入图纸包含部分可用尺寸标注，文字—几何匹配为绝对尺度提供观测依据。比较可固定标注预算，分别评价文字识别、匹配正确率、尺寸误差和最终BIM几何。

- **[2026-11] [A multi-task network for building massing reconstruction based on a single image in early-stage design](https://doi.org/10.1016/j.aei.2026.105054)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.105054)

  I2BNet联合识别体量实例和开口语义，以开口先验辅助实例分割，再作边界修正、几何提取及Revit参数重建。

  单图体量和开口识别分别采用实例与语义指标。比较可将AP50、边界误差、尺度恢复与Revit几何对应起来，并按可见面、遮挡面和开口类型分组。

- **[2026-10] [2 views to 3D: Spatially aligned structure reconstruction using large generative models](https://doi.org/10.1016/j.autcon.2026.107138)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107138)

  图像到triplane Transformer与混合triplane–NeRF渲染相连，通过极线引导的跨视图采样和注意聚合建立空间对应。

  在Objaverse和Building3D分别评价插值与外推视角；极线采样和聚合组件有独立消融。 固定两张输入及相机，扫描基线距离和共同可见率；同时评价新视图质量、表面误差、尺度和完整度，将对齐增益定位到几何及外观。

- **[2026-10] [Region-aware neural radiance fields for three-dimensional building reconstruction and facade detail preservation](https://www.sciencedirect.com/science/article/pii/S2666165926001778)** · *Developments in the Built Environment*

  [Paper](https://www.sciencedirect.com/science/article/pii/S2666165926001778)

  三维空间注意场提高复杂纹理区域采样，学习SDF提取网格并单独合成纹理；区域引导的局部细化保留关键立面几何。

  UAV建筑实验以ROI指标和局部几何细节评价网格规则性与纹理清晰度；摄影测量及神经方法构成比较对象。 固定视点、采样总数与训练预算，交叉区域采样、SDF解耦和局部细化；同时报告全局表面、关键区域细节与纹理指标。

- **[2026-09-23] [AstraLOD3: Zero-shot multimodal agentic reconstruction of LOD3 building models](https://arxiv.org/abs/2609.28061)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.28061) · [PDF](https://arxiv.org/pdf/2609.28061)

  多视图照片、标定相机、过滤后的稀疏SfM点云和自然语言规范共同输入，智能体选择Python与Blender操作生成建筑模型；消融指导、观测模态、配置及运行波动。

- **[2026-09] [LCSR: Low-cost surface reconstruction for outdoor monolithic buildings based on Gaussian splatting](https://doi.org/10.1016/j.displa.2026.103478)** · *Displays*

  [Paper](https://doi.org/10.1016/j.displa.2026.103478)

  密集高斯保留细节，双重过滤借助初始点云去除周边漂浮体，平面几何约束对齐建筑表面，连接高斯优化与网格提取。

  低内存与高质量两种设置分别讨论CPU内存和重建质量，输入图像及迭代预算是比较条件。 固定视图、迭代和网格分辨率，逐项加入密集化、过滤和平面约束；保存内存峰值、总时长、几何F1和细部保持的Pareto曲线。

- **[2026-08-30] [SVI2LoD3: Agent-Driven Reconstruction of LoD3 Façade Openings in Semantic 3D City Models from Volunteered Street View Imagery using Large Language and Visual Models](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026) · [PDF](https://arxiv.org/pdf/2608.29992v1) · [Code](https://github.com/hcu-cml/citydb-SVI2LoD3-ai)

  零样本分割、LLM细化与专家程序协同生成窗门，保持CityGML部件层级；FFD平均全局及局部视觉特征余弦距离。

  原始分割mIoU0.7221、细化FRDS0.7654与FFD0.4945分别记录；窗门计数和标注差异按实例分析，二维外观与三维有效性各有接口。 在同一掩码下比较分割、语言细化及规则投影，按楼与街景来源留出；联合记录实例精确率/召回、FFD、三维位置误差和CityGML校验。

- **[2026-08] [LLM-enabled multi-agent framework for automated Scan-to-BIM and Scan-to-Graph reconstruction](https://doi.org/10.1016/j.autcon.2026.107003)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107003)

  多智能体连接查询解释、点云推理、拓扑感知IFC生成、语义图构建及多阶段验证，显式处理墙—墙与墙—板连接。

  三种观测模态分别组织评价，墙—墙与墙—板连接单列。比较可固定工具、模型调用和人工预算，分开记录房间面积偏差、构件几何、IFC语义、关系图及验证修复的贡献。

- **[2026-07-23] [CityZen: LOD2 building reconstruction with a point cloud-free model-driven approach](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/)** · *ISPRS Archives 2026*

  [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [PDF](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/isprs-archives-XLIX-B2-2026-351-2026.pdf)

  单目高度估计、屋顶类型分类和模型驱动构造组成流水线；比较DSMNet、HTC-DC-Net和TSE-Net，轮廓限定几何范围，高度及语义驱动三维实例。

  输入包含RGB正射影像及建筑轮廓，依次评价推断高度、屋顶类别和最终模型。 交叉替换参考/预测高度和屋顶类别，分解三维误差；按城区和建筑类型留出，记录高度误差、屋顶匹配、体积与有效实体率。


[![从正射影像走向LoD2建筑](assets/figures/cityzen-monocular-roof-models-2026-fig-01.png)](assets/figures/cityzen-monocular-roof-models-2026-fig-01.png)

**从正射影像走向LoD2建筑。** CityZen将建筑轮廓、单目高度、屋顶分类和参数化重建串联，最后输出CityJSON与可视化模型。高度图预测、足迹级统计与地形对齐可分别检查。

图1 · Mehmet Büyükdemircioğlu et al. · [Paper](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07-15] [An integrated damage-fidelity and geometry-enhancing Gaussian Splatting framework for post-earthquake building reconstruction](https://www.sciencedirect.com/science/article/pii/S2352710226017985)** · *Journal of Building Engineering*

  [Paper](https://www.sciencedirect.com/science/article/pii/S2352710226017985)

  SfM粗几何初始化后，用曲率与边界变化率驱动增密，分层颜色聚类及门控残差/视角注意融合缺陷信息；联合光度、感知和几何损失优化。

  两处真实震后砌体案例与ETH3D基准分组评价；裂缝、剥落边界的视觉保真与几何精度分别记录。 固定高斯数量、图像与优化轮数，对增密、颜色初始化和视角融合做消融；按裂缝宽度、遮挡与视点数量分层评价。

- **[2026-07-04] [SharpSplat: Edge-Regularized 3D Gaussian Splatting for High Fidelity Urban Building Reconstruction from UAV images](https://arxiv.org/abs/2607.03872)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.03872) · [PDF](https://arxiv.org/pdf/2607.03872v1)

  SAM3建筑掩码与Sobel边形成监督，让渲染RGB梯度对齐建筑边界；在既有3DGS结构上研究外观边界改善。

- **[2026-07-03] [Multi-Source Fusion of Roof Skeletons, LiDAR and Street-View Imagery for Semi-Automated LoD-2 Building Modelling](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/isprs-annals-XI-2-2026-127-2026.pdf)

  把HEAT屋顶骨架投影到地理坐标，分两阶段融合LiDAR确定屋顶并初始化地面；街景选择、分割和单应变换生成立面纹理。

  几何评价覆盖1000栋建筑，屋顶表面与LiDAR参考的RMSE为0.445m；纹理可用性取决于街景覆盖和遮挡。 匹配屋顶骨架及LiDAR，对比简单赋高、两阶段融合和地面初始化；分别统计屋顶误差、完整模型率、纹理覆盖及人工修订。

- **[2026-07] [Automated BIM generation from inconsistent multi-view raster architectural drawings with missing dimensions](https://doi.org/10.1016/j.autcon.2026.106971)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106971)

  联合处理方向、尺度或投影不一致且尺寸缺失的多视图栅格图纸，通过代价矩阵与匈牙利匹配建立对象对应并生成BIM。

  对象匹配F1属于多视图对应阶段。比较可固定可用视图、尺度锚点与人工输入，逐项改变方向、投影和缺失尺寸，再将对应错误传递到整楼几何与构件评价。

- **[2026-06-10] [Pano2Cloud: enhancing street-view based point cloud by a dual-layer deep matching for 3D building façade reconstruction](https://doi.org/10.1080/13658816.2026.2682959)** · *International Journal of Geographical Information Science*

  [Paper](https://doi.org/10.1080/13658816.2026.2682959)

  第一层按语义—空间聚类匹配相邻街景的注意框，第二层以注意约束的深度匹配连接特征点；轮廓驱动的点云增强改善立面完整性。

  平均C2C为1.85m；立面重建完整率FRC95.96%与增强后轮廓完整率93.16%对应不同评价对象。 固定全景图数量与位姿条件，交叉框级匹配、点级匹配和轮廓增强；按基线、重复纹理及遮挡留出，报告米制几何与两种完整率。

- **[2026-06] [GeoPriorPC: Nadir-view to 3D Point Cloud Reconstruction for buildings via Two-Stage Diffusion Priors](https://elib.dlr.de/227279/)** · *CVPR 2026 Workshops · USM3D*

  [Paper](https://elib.dlr.de/227279/)

  第一阶段从天底影像预测倾斜表面法线的潜表示，第二阶段DiPT同时以adaLN-Zero和局部交叉注意力注入先验，连接全局形状与局部空间关系。

- **[2026-05-20] [A unified framework for 3D building surface reconstruction from fused LiDAR and photogrammetric data](https://link.springer.com/article/10.1007/s12518-026-00748-5)** · *Applied Geomatics*

  [Paper](https://link.springer.com/article/10.1007/s12518-026-00748-5)

  ICP对齐、缺口提取和Laplacian补充后，先评价点云差异及完整度，再以Marching Cubes构造建筑表面，为学习重建提供观测基线。

- **[2026-03-01] [Automating graph-based geometric digital model generation for building digital twin applications from point cloud and image data](https://doi.org/10.1016/j.buildenv.2026.114211)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114211)

  融合多检测器/多视点输出并回投点云合并实例，用图模式连接空间、对象、几何及时间快照。

- **[2026-03] [Efficient UAV trajectory optimization for fine-detailed 3D building reconstruction](https://www.sciencedirect.com/science/article/pii/S0926580526000166)** · *Automation in Construction*

  [Paper](https://www.sciencedirect.com/science/article/pii/S0926580526000166)

  前端按可重建性安排观测路径，中间阶段转成空间导航约束，后端通过最优控制生成满足动力学与安全约束的连续轨迹。

- **[2026-02-02] [UrbanGS: Efficient and Scalable Architecture for Geometrically Accurate Large-Scene Reconstruction](https://proceedings.iclr.cc/paper_files/paper/2026/hash/108030643e640ac050e0ed5e6aace48f-Abstract-Conference.html)** · *ICLR 2026*

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/108030643e640ac050e0ed5e6aace48f-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.02089)

  结合深度监督、D-Normal正则和自适应置信权重改善跨视图几何，再以高斯剪枝及分区/视图分配支持大规模重建。

- **[2026-01] [Enhancing 3D building reconstruction quality using UAV multi-view photogrammetry and multi-modal large models](https://doi.org/10.1016/j.autcon.2025.106664)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2025.106664)

  将表面分区与多模态缺陷识别接入UAV五向补拍及GA–A*路径规划，迭代改善多视图建筑重建。

- **[2026-01] [An automated framework for converting point cloud data to building information modeling with segmentation and refinement](https://doi.org/10.1016/j.engappai.2025.112915)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2025.112915)

  结合深度语义分割、无监督实例聚类、参数提取与边角精化生成IFC；以145个住宅室内场景开展评价。

  145个住宅室内场景和15类房间构成指定评价域。语义分割、实例聚类、参数提取及IFC精化逐段报告；比较可固定扫描密度，分析噪声、体素大小、几何与拓扑的变化。

- **[2026] [Urban-GS: A Unified 3D Gaussian Splatting Framework for Compact and High-Fidelity Aerial-to-Street Reconstruction](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Urban-GS_A_Unified_3D_Gaussian_Splatting_Framework_for_Compact_and_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Urban-GS_A_Unified_3D_Gaussian_Splatting_Framework_for_Compact_and_CVPR_2026_paper.html) · [Code](https://github.com/wangm-buaa/Urban-GS)

  联合空中与街景观测，以联合自适应增密、贡献度锚点剪枝和全局到局部优化，处理覆盖尺度和视点分布不平衡。

- **[2026] [P2GS: Physical Prior-guided Gaussian Splatting for Photometrically Consistent Urban Reconstruction](https://openaccess.thecvf.com/content/CVPR2026/html/Shimomura_P2GS_Physical_Prior-guided_Gaussian_Splatting_for_Photometrically_Consistent_Urban_Reconstruction_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shimomura_P2GS_Physical_Prior-guided_Gaussian_Splatting_for_Photometrically_Consistent_Urban_Reconstruction_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2605.16925)

  仅由LDR多视图图像联合估计线性HDR辐射场、逐视图曝光和色调映射，以相对曝光约束改善城市重建的光度一致性。

- **[2025-12-08] [From Orbit to Ground: Generative City Photogrammetry from Extreme Off-Nadir Satellite Images](https://openaccess.thecvf.com/content/CVPR2026F/html/Yu_From_Orbit_to_Ground_Generative_City_Photogrammetry_from_Extreme_Off-Nadir_CVPRF_2026_paper.html)** · *CVPR 2026 Findings*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Yu_From_Orbit_to_Ground_Generative_City_Photogrammetry_from_Extreme_Off-Nadir_CVPRF_2026_paper.html)

  以Z单调SDF表达2.5D高度场，稳定稀疏偏轴卫星影像下的几何求解，再以生成式纹理恢复改善立面外观。

  Z单调高度场和竖向立面限定几何表示。比较可分别评价高度、轮廓、可见面纹理与生成补全，并按卫星偏轴角、影像数量和侧向结构复杂度分组。

- **[2025-11-17] [SF-Recon: Simplification-Free Lightweight Building Reconstruction via 3D Gaussian Splatting](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) · [PDF](https://arxiv.org/pdf/2511.13278v2) · [Code](https://github.com/lzh282140127-cell/SF-Recon)

  法线梯度引导高斯优化，多视图边一致性筛除后，利用深度约束轨迹和Delaunay三角化输出轻量表面。

  2025年11月首稿与2026年7月正式论文合并一条；高斯训练、筛除、轨迹生成及表面构造分阶段评价，面数、顶点数与几何误差共同记录。 固定影像、相机和面数预算，比较边引导、剪枝及深度约束的组合；绘制几何误差—面数—总耗时曲线并检查闭合性。

- **[2025-07-30] [Robust and Efficient 3D Gaussian Splatting for Urban Scene Reconstruction](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2507.23006) · [Project](https://yzslab.github.io/REUrbanGS/)

  用可见性分区与图像选择并行训练，在给定预算下控制高斯密度，并以外观变换和深度/尺度正则增强城市重建。

- **[2025-06-09] [Segment Any Architectural Facades (SAAF): An automatic segmentation model for building facades, walls and windows based on multimodal semantics guidance](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf)** · *eCAADe 2025*

  [Paper](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf) · [PDF](https://arxiv.org/pdf/2506.09071)

  融合自然语言语义和立面图像，学习墙/窗像素分割，为立面构件和开口参数提取提供感知接口。

- **[2025-06] [ArchiDiff: Interactive design of 3D architectural forms generated from a single image](https://doi.org/10.1016/j.compind.2025.104275)** · *Computers in Industry*

  [Paper](https://doi.org/10.1016/j.compind.2025.104275)

  以建筑专用ArchiCloudNet、条件点云扩散和SAM处理复杂输入，支持二维拖动编辑向三维形体更新。

- **[2025-04-23] [HUG: Hierarchical Urban Gaussian Splatting with Block-Based Reconstruction for Large-Scale Aerial Scenes](https://openaccess.thecvf.com/content/ICCV2025/html/Su_HUG_Hierarchical_Urban_Gaussian_Splatting_with_Block-Based_Reconstruction_for_Large-Scale_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Su_HUG_Hierarchical_Urban_Gaussian_Splatting_with_Block-Based_Reconstruction_for_Large-Scale_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2504.16606)

  通过可见性分块、层次神经高斯表示与层次加权训练处理大规模空中场景，在一组合成与四组真实数据上评价。

- **[2023-11-01] [Generating BIM model from structural and architectural plans using Artificial Intelligence](https://doi.org/10.1016/j.jobe.2023.107672)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2023.107672)

  用Mask R-CNN识别建筑及结构图纸中的元素，结合语义提取与IfcOpenShell形成对象化IFC模型。

### 线框与结构化几何

- **[2026-12] [From roof structure to 3D building models: A RoofStructNet-Based framework for roof extraction towards multi-level 3D reconstruction](https://doi.org/10.1016/j.eswa.2026.133391)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.133391)

  用方向一致动态卷积及结构先验提取屋顶节点/线，再经图式合并、内外结构解耦与DSM高度形成LoD1/LoD2建筑。

  屋顶节点、线及图合并属于平面结构层，DSM赋高形成LoD1/LoD2模型。比较可逐段报告节点与线检测、屋顶拓扑、高度误差和闭合面质量，并固定DSM版本。

- **[2026-12] [PC2Mesh: Reconstruction of building polygonal meshes from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2026.09.022)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2026.09.022) · [Code](https://github.com/BestyHon/PC2Mesh)

  将任意边数多边形编码为统一token序列，由Transformer自回归学习几何与拓扑的联合分布；输出紧凑建筑网格。

  论文实现段报告28415建筑，25574训练、2841测试；Zurich与Tallinn上分别记录边精确率/召回率及MDE、HD、CD。 固定点密度、网格token预算与后处理，比较联合token和顶点—面分阶段生成；同时记录距离、边召回、实体有效率及复杂建筑分组结果。

- **[2026-11] [3D building wireframe reconstruction via edge point regression](https://doi.org/10.1016/j.jag.2026.105645)** · *International Journal of Applied Earth Observation and Geoinformation*

  [Paper](https://doi.org/10.1016/j.jag.2026.105645)

  自监督预训练后，以边点回归预测候选，再回归方向、偏移和长度；点到线及投影约束联合边匹配和NMS，形成结构化屋顶线框。

  在Dense、Building3D和Tallinn三组数据评价；标注比例作为独立变量，角点和边分别计算精度、召回及F1。 固定点数和标注预算，消融预训练、投影损失及NMS；按密度、缺角和屋顶复杂度分层，同时报告几何误差、连接正确率及内存。

- **[2026-11] [Three-dimensional Building Reconstruction from Airborne Lidar and Optical Imagery with Optimized Energy Weighting](https://doi.org/10.14358/PERS.25-00218R3)** · *Photogrammetric Engineering & Remote Sensing*

  [Paper](https://doi.org/10.14358/PERS.25-00218R3)

  区域生长和迭代投票改进平面分割，人工影像角点回投到物方以推断立面；二进制线性规划选择闭合多面体，贝叶斯优化调节能量项权重。

  2026年11月正式刊于PERS92(11):969–980；两个城市数据集作为参照。人工角点标注属于输入预算，能量项指重建目标函数。 固定点密度、影像和人工角点数量，比较固定权重与贝叶斯调权；按建筑形状及遮挡留出，以几何误差、闭合性、复杂度和标注时间评价。

- **[2026-10-06] [OccuPoint2Roof: A progressive joint completion and reconstruction framework for 3D building roofs from occluded LiDAR point clouds](https://doi.org/10.1016/j.jfranklin.2026.109128)** · *Journal of the Franklin Institute*

  [Paper](https://doi.org/10.1016/j.jfranklin.2026.109128)

  通道注意检测可见角点，Transformer根据全局上下文推断缺失角点，最后用边中点附近的点云支撑连接混合顶点集。

  合成遮挡实验的顶点F1为0.933、边F1为0.913；可见角点、生成角点和连接属于三个评价环节。 在同一完整屋顶上施加匹配遮挡，分别评价可见/缺失角点；改变遮挡形状、点密度及生成预算，联合报告闭合率和错误跨洞连接。

- **[2026-09-28] [Robust and Detailed 3D Building Model Generation from Airborne Laser Scanning Point Clouds via Piecewise Affine-Linear Mumford-Shah Segmentation](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026)

  分段仿射Mumford–Shah分割、图割多边形规整及全局屋顶平面估计，把公开LiDAR与地籍轮廓变成细化屋顶；作为几何基线。

- **[2026-09] [Adapting occlusion completion methods for scan-to-BIM automation](https://doi.org/10.1016/j.autcon.2026.107052)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107052) · [Project](https://www.repository.cam.ac.uk/items/98958304-1013-47cc-a6e6-66a121a23e55)

  识别完整对象边界参与归一化造成的信息泄漏，改为仅基于部分输入的无界补全，并学习对象范围及点置信度。

  归一化只使用部分观测，完整对象范围由模型推断。比较可固定点数与遮挡模式，联合报告EMD/CD、范围估计、置信度和几何连接，保留各步骤可见的信息。

- **[2026-07-03] [Point2WSS: Reconstructing LoD2 Buildings from Aerial LiDAR Data using Multimodal Learning and Weighted Straight Skeleton](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026)** · *ISPRS Annals 2026*

  [Paper](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/331/2026/isprs-annals-XI-2-2026-331-2026.pdf) · [Code](https://github.com/KWIKERRR/point2wss)

  从点云学习数量可变的连续建筑参数，以轮廓、高度和坡度驱动Weighted Straight Skeleton构造屋面与挤出实体。参数表征把规则化几何与学习输出接到一起。

  原论文将点云截断或补齐到2048点，dVAE额外使用500000个HD LiDAR建筑点云；dVAE训练300轮、Point2WSS训练200轮，使用两张RTX4090。额外自监督云与有标签训练样本分列。 按真实测区和屋顶复杂度留出，分别记录轮廓、坡度、高度误差及实体有效率；在固定点数下改变稀疏度与遮挡，检验参数误差向网格和模拟输入的传播。

- **[2026-07-03] [LoD2-Former: Multi-Modal Transformer-Based 3D Building Wireframe Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/isprs-annals-XI-2-2026-187-2026.pdf) · [Project](https://08youssef08.github.io/LoD2-Former/)

  双流Transformer融合LiDAR高度图与航片特征，再进行二维角点检测、三维提升及边预测；以同栋建筑标识对齐影像、点云及屋面标注。

  两组数据分别组织；Tallinn包含屋顶线框，配对数据还包含高度图、点云及像素级屋面标注，数据版本为1.0.0.0。 固定训练建筑和标注预算，比较高度图、影像及双流融合；再施加配准偏移与LiDAR稀疏化，记录角点、边、闭合率及跨数据表现。

- **[2026-07-03] [From Pixels to Polylines: Extracting City-scale Vectorized Roof Structures with Line Segment Detection Networks](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/isprs-annals-XI-2-2026-439-2026.pdf) · [Code](https://github.com/3DOM-FBK/pix2poly/)

  比较ULSD、HAWP、F-Clip和L-CNN屋顶线段流程，将影像瓦片与GeoJSON标注对齐，并把预测线段转入地理坐标和矢量格式。

- **[2026-06] [Edges Compete for Trust: Group Relative Edge Optimization for Building Reconstruction from Point Clouds](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html)** · *CVPR 2026 主会*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html)

  GREO按几何对齐质量给边候选奖励，组内归一化成目标置信分布，以交叉熵及熵正则为边式线框方法提供密集训练监督。

  训练策略依托基础重建器的边候选空间。比较可固定候选、训练数据与计算预算，分解几何奖励、组内归一化和熵正则，再分别评价边角、线框拓扑及后续曲面构造。

- **[2026-06] [BuildingGPT: Auto-Regressive Building Wireframe Reconstruction Model with Reinforcement Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html)** · *CVPR 2026 主会*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) · [Code](https://github.com/3dv-casia/BuildingGPT) · [Dataset](https://huggingface.co/datasets/zyl111/MunichWF)

  将建筑线框编码为从足迹到屋顶的分层边序列，点云条件自回归预训练后，以PSF构造偏好对进行DPO及正样本NLL后训练。

  偏好对由PSF几何评分构造，层级序列与后训练分别评价。比较可固定点云、候选和偏好预算，分开记录编辑距离、角点/边F1、拓扑及闭合围护结果。

- **[2026-05-29] [Graph-Based Deep Learning for Mesh-Based 3D Building Reconstruction](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026) · [PDF](https://isprs-annals.copernicus.org/articles/X-4-W8-2025/861/2026/isprs-annals-X-4-W8-2025-861-2026.pdf)

  用法线及连通关系分离屋顶，构造一环和二环面邻域；多输入U形网络学习局部特征并定位角点，形成简化建筑表示。

  原会期2025年12月，正式上线为2026年5月；输入单位是三角面与邻接关系，角点定位和最终建筑表面分别评价。 固定三角网格与特征，比较一环、二环及跨尺度邻域；扫描三角密度和噪声，联合评价角点召回、屋脊连接与表面距离。

- **[2026-05] [Efficient multi-objective dynamic programming for building mesh optimization with 3D lines](https://doi.org/10.1016/j.isprsjprs.2026.02.033)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2026.02.033) · [Code](https://github.com/XiaotongLi123/mesh-optimization-with-3D-building-lines)

  沿三维线提取局部子网格，以动态规划联合周长和二面角重三角化；自适应目标权重与概率决策缩减搜索。

  评价包含四组合成数据、两处大规模城市场景和五栋复杂建筑；局部拓扑保持及线/面几何分别检查。 固定原网格及线约束，交叉消融自适应权重和概率剪枝；比较几何精度、边保持、拓扑有效率及时间，扫描线定位误差。

- **[2026-04-25] [BWFNet: 3D building reconstruction via building wireframe from single off-nadir image with semi-weak supervision](https://doi.org/10.1016/j.eswa.2025.131047)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.131047) · [Project](https://shaoruizhe.github.io/BWFNet.github.io/) · [Code](https://github.com/ShaoRuizhe/BWFNet)

  以3个足迹点和4个屋顶点替代框表示，用结构/角点双解码及几何一致性训练，把大量足迹弱标注与少量完整三维标签结合。

  线框表示含三个足迹点与四个屋顶点，3%完整标签与其余弱标签分别计入标注预算。比较可固定总标注成本，检查遮挡、复杂屋顶、关键点误差及后续几何构造。

- **[2026-04-02] [Delaunay Canopy: Building Wireframe Reconstruction from Airborne LiDAR Point Clouds via Delaunay Graph](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33)** · *ECCV 2026*

  [Paper](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33) · [Project](https://dannyboy0103.github.io/delaunay-canopy/)

  面法向生成边二面角，邻边聚合形成顶点角点评分；按曲率缩小角点搜索空间，并以Delaunay最短路径评分调制线段查询。

  ECCV2026正式论文582–599页；首稿2026-04-02，正式在线2026-09-11。作者项目展示500点到150点的角点评分采样示例。 固定点云和模型预算，交叉均匀采样、角点评分、路径先验及图连接；按噪声、密度、内角和复杂屋顶留出，分别评价顶点、边和拓扑。

- **[2026-04] [Para-Roof: High-quality parametric roof reconstruction via primitive proposal extraction from point cloud](https://doi.org/10.1016/j.eswa.2025.130760)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.130760)

  以检测平面构造屋顶几何基元提案，统计精化受噪声污染的平面法线并施加几何一致性约束，重建参数化屋顶。

  几何基元与平面假设定义屋顶表示。比较可固定提案和点云，逐项改变法线噪声、密度与遮挡，分别评价脊线、面连接、参数稳定性和实体拓扑。

- **[2026-03-01] [A structure carved building mesh simplification](https://doi.org/10.1016/j.eswa.2025.129896)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.129896)

  由平面基元属性图分解建筑结构，以视觉壳初始化，经深度损失驱动的结构雕刻及边折叠生成低多边形水密网格。

- **[2026-02-27] [BuildAnyPoint: 3D Building Structured Abstraction from Diverse Point Clouds](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html)** · *CVPR 2026 主会*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html) · [Project](https://ai4city-hkust.github.io/BuildAnyPoint/) · [Code](https://github.com/ai4city-hkust/BuildAnyPoint) · [Dataset](https://github.com/tudelft3d/Building-PCC-Building-Point-Cloud-Completion-Benchmarks)

  Loca-DiT先恢复稀疏或不均匀点云的完整分布，再以自回归模型生成紧凑建筑网格。

  补全阶段与自回归网格阶段分别组织评价。比较可固定稀疏率、采样分布和噪声，区分模拟SfM与真实观测，再联报补全距离、面片数量、网格有效性和复杂屋顶表现。

- **[2026-02-20] [Airborne LiDAR Point Cloud Building Reconstruction Based on Planar Optimal Combination and Feature Line Constraints](https://www.mdpi.com/2220-9964/15/2/92)** · *ISPRS International Journal of Geo-Information*

  [Paper](https://www.mdpi.com/2220-9964/15/2/92)

  自适应超体素与全局图割提取屋顶平面，投影轮廓及高度变化补足竖向结构，再以屋脊和谷线约束候选平面的假设—选择。

  三类公开机载数据分别评价平面分割与重建。重建RMSE按输入点到模型表面的距离计算；平面完整率、正确率及质量保留独立标签参照。 匹配候选平面数量和求解预算，交叉竖墙推断与特征线约束；同时报告点面拟合、独立几何参照、闭合性、面数和小结构保留。

- **[2024-12] [PolyGNN: Polyhedron-based graph neural network for 3D building reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2024.09.031)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2024.09.031) · [PDF](https://arxiv.org/pdf/2307.08636) · [Code](https://github.com/chenzhaiyu/polygnn) · [Dataset](https://github.com/chenzhaiyu/polygnn)

  以骨架采样编码任意多面体，将多面体分解后的邻接图作节点分类，组装紧凑且水密的建筑模型。

- **[2024-03-04] [Point2Building: Reconstructing buildings from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2024.07.012)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2024.07.012) · [PDF](https://arxiv.org/pdf/2403.02136) · [Code](https://github.com/prs-eth/point2building) · [Dataset](https://drive.google.com/file/d/1DJRQ6uwvFmM4fiaoeURsxSYjTvPcJIym/view?usp=share_link)

  点云条件自回归预测顶点和面，结合token级约束、整网格检查及拒绝采样生成建筑多边形网格。

- **[2017-10] [PolyFit: Polygonal Surface Reconstruction from Point Clouds](https://doi.org/10.1109/iccv.2017.258)** · *ICCV 2017*

  [Paper](https://doi.org/10.1109/iccv.2017.258) · [Code](https://github.com/LiangliangNan/PolyFit)

  从点云提取平面并构造候选多边形，通过面选择优化恢复紧凑的多边形表面，为建筑规则几何提供非学习基线。

### 交互与可控重建

- **[2026-10-21] [CRAB: Cuboid-based Representation for As-built BIM from Point Clouds](https://doi.org/10.1145/3829340.3842245)** · *SIGGRAPH Asia 2026 Conference Papers*

  [Paper](https://doi.org/10.1145/3829340.3842245) · [PDF](https://arxiv.org/pdf/2610.29257) · [Project](https://vcc.tech/research/2026/CRAB)

  ProposalNet预测墙、门窗等语义长方体，AssemblyNet以关系感知Flow Matching联合调整几何与连接；固定标记控制局部编辑，开口宿主关系用于IFC实例化。

  CrabSet共6500场景，训练使用3000个Structured3D场景与3000个程序场景，验证和测试各250。完整CrabSet训练的ProposalNet在匹配内墙上厚度MAE为2.80厘米、3厘米内比例79.50%；梁柱另用程序场景评价。 固定组件匹配规则，分别比较纯Structured3D和完整CrabSet训练、自动组装和人工粗初始化；连续修改开口后记录宿主保持、墙体厚度和邻接变化。

- **[2026-04] [FACTS: Training-free zero-shot diffusion framework for facade texture restoration in 3D urban models](https://doi.org/10.1016/j.aei.2026.104385)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104385) · [Code](https://github.com/CVEO/FACTS)

  FACTS复用预训练扩散模型，结合遮挡修补、多尺度边缘先验和CIELAB光照协调，为LoD1/2城市模型恢复立面纹理。

  LoD1/LoD2模型上的纹理修复、边缘保持与光照协调分别评价。比较可固定遮挡掩码、提示与输入几何，联报纹理质量、线条组织和跨面一致性，并为实体开口与构件几何设置独立评价。

- **[2026-02-25] [WeatherCity: Urban Scene Reconstruction with Controllable Multi-Weather Transformation](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_WeatherCity_Urban_Scene_Reconstruction_with_Controllable_Multi-Weather_Transformation_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_WeatherCity_Urban_Scene_Reconstruction_with_Controllable_Multi-Weather_Transformation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2602.22096) · [Code](https://github.com/IRMVLab/WeatherCity)

  结合文本天气编辑、共享场景特征和天气专属高斯解码器，并用粒子与运动模型表现雨雪，支持4D场景和对象编辑。

- **[2025-12] [Drag2Build++: A drag-based 3D architectural mesh editing workflow based on differentiable surface modeling](https://doi.org/10.1016/j.foar.2025.07.005)** · *Frontiers of Architectural Research*

  [Paper](https://doi.org/10.1016/j.foar.2025.07.005)

  以可微几何变形、二维—三维渲染监督桥及GAN纹理细化组合拖动式建筑网格编辑。

- **[2025-10-19] [ArchiSet: Benchmarking Editable and Consistent Single-View 3D Reconstruction of Buildings with Specific Window-to-Wall Ratios](https://openaccess.thecvf.com/content/ICCV2025/html/Yin_ArchiSet_Benchmarking_Editable_and_Consistent_Single-View_3D_Reconstruction_of_Buildings_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yin_ArchiSet_Benchmarking_Editable_and_Consistent_Single-View_3D_Reconstruction_of_Buildings_ICCV_2025_paper.html)

  ArchiSet提供多表示建筑形体、窗口掩码与WWR；BuildingMesh以多视图生成、跨视图编辑和网格重建支持窗墙比条件。

- **[2025-06-27] [BezierGS: Dynamic Urban Scene Reconstruction with Bezier Curve Gaussian Splatting](https://openaccess.thecvf.com/content/ICCV2025/html/Ma_BezierGS_Dynamic_Urban_Scene_Reconstruction_with_Bezier_Curve_Gaussian_Splatting_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ma_BezierGS_Dynamic_Urban_Scene_Reconstruction_with_Bezier_Curve_Gaussian_Splatting_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2506.22099) · [Code](https://github.com/LogosIntelligenceLab/BezierGS)

  以可学习Bézier轨迹表达动态对象运动，结合动态渲染监督和曲线一致性修正位姿误差，在Waymo与nuPlan检验重建。

- **[2024] [Drag2build: Interactive Point-Based Manipulation of 3D Architectural Point Clouds Generated From a Single Image](https://doi.org/10.52842/conf.caadria.2024.1.169)** · *CAADRIA 2024*

  [Paper](https://doi.org/10.52842/conf.caadria.2024.1.169)

  将单图生成的建筑点云与交互式点操作结合，为建筑形体修改提供早期研究路线。

### 构件与程序化生成

- **[2026-12-03] [Building New York City with Agents](https://arxiv.org/abs/2612.07444)** · *arXiv*

  [Paper](https://arxiv.org/abs/2612.07444) · [PDF](https://arxiv.org/pdf/2612.07444) · [Project](https://kyleleey.github.io/city_agent_web/)

  地图、街景、航拍和网页事实形成粗结构规格，代理用分层SDK编写立面、构件与形状，经几何和视觉检查修改；强模型运行中的重复结构合并为可调用技能，供低成本代理复用。

- **[2026-11-02] [Visual-to-Executable Procedural Reconstruction of Buildings](https://arxiv.org/abs/2611.03143)** · *NeurIPS 2026 Poster*

  [Paper](https://arxiv.org/abs/2611.03143) · [Project](https://neurips.cc/virtual/2026/poster/155329)

  分开预测立面全局布局树和局部构件参数，以渲染反馈修正结构，再确定性编译为可编辑的CGA程序。

  可见主立面与简化体量定义重建范围。比较可分别检查全局布局树、局部参数、渲染吻合和CGA执行，再在新增视角与编辑任务中评价结构保持和尺度一致性。

- **[2026-09-20] [ProxyBuild: Text-Guided Structured 3D Building Generation with Mesh-Anchored Procedural Proxies](https://arxiv.org/abs/2609.23386)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.23386) · [PDF](https://arxiv.org/pdf/2609.23386)

  以面—边双图预测壳体代理角色，再由语言属性、资产检索和硬约束装配生成可局部编辑的建筑构件。

- **[2026-09-18] [Automated conversion of unstructured mesh models to structured parametric CAD models for architectural applications](https://doi.org/10.1016/j.jag.2026.105583)** · *International Journal of Applied Earth Observation and Geoinformation*

  [Paper](https://doi.org/10.1016/j.jag.2026.105583) · [PDF](https://www.sciencedirect.com/science/article/pii/S1569843226004991/pdf)

  GCNMOPNet推断合理的CAD建模操作序列，隐式剖面转为直线、圆弧和圆等显式轮廓，再执行实体操作。输出包含可编辑参数与建模历史。

  Fusion360与Rotterdam端到端IoU分别为0.956和0.975。序列候选预算10、20、100另表比较；精确恢复率和整体体积重合分别计量，首发2026-09-18与11月卷期分列。 固定候选序列预算，比较几何重合、操作合法性与后续修改成功；对窗洞尺寸、屋顶坡度和构件高度进行相同幅度编辑，记录重新构造成功率与局部保持。

- **[2026-08-08] [Ready to Sim? Inverse Parametric Building Modeling via Universal Anchor Representation for Urban Simulation](https://doi.org/10.1145/3770855.3819045)** · *KDD 2026 — AI for Sciences*

  [Paper](https://doi.org/10.1145/3770855.3819045)

  UAR以归一化层级锚点约束参数，再由DSL与编译器构建可编辑程序图；VLM结合叠加图反馈从顶视影像恢复参数。

  顶视影像与限定参数化表示构成输入条件。比较可依次检验锚点约束、程序编译、几何连接、编辑后保持性和模拟器输入完整度，分别记录人工提示与渲染反馈预算。

- **[2026-07-15] [A Performance-Driven framework for building form generation based on 3D shape Grammar: A case study in BIPV performance](https://doi.org/10.1016/j.enbuild.2026.117584)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117584)

  以六类基础加法规则及衍生规则生成离散建筑体量，结合参数约束与多目标进化，以形体系数、单位体积辐射及天空可见度作性能对照。

- **[2026-06] [BIMVLM: A vision-language model for iterative generation of component BIM models](https://doi.org/10.1016/j.eswa.2026.131765)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.131765)

  以语言与多视图图像规划构件建模动作，再转为可执行代码生成BIM，并依据生成结果迭代优化。

  任务单位为建筑构件，语言、多视图和执行反馈分别计入输入预算。比较可固定动作API，联合报告代码执行、参数误差、构件语义和迭代次数，再检查构件装配关系。

- **[2026-04] [Enabling AI-driven modular building design: an auto-decoder approach for IFC 3D geometry representation](https://doi.org/10.1016/j.aei.2026.104326)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104326)

  保留IFC构件空间上下文，以三维点与表面距离训练逐构件潜向量及共享解码器，再用八叉树恢复几何，支持构件变体插值。

- **[2026-02] [Synthetic learning for primitive-based building model reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2025.12.012)** · *ISPRS Journal of Photogrammetry and Remote Sensing*

  [Paper](https://doi.org/10.1016/j.isprsjprs.2025.12.012)

  用10类屋顶图元生成100000个不同尺度建筑，对面内、边和角点分别采样；两个轻量Transformer分别分类图元并估计参数，再迁移到实测点云。

  六组实测数据评价跨平台鲁棒性；参数误差按点地面间距归一化，原文约50%→6%的量纲随该间距定义。 同预算比较均匀采样、边角强化与混合噪声；按屋顶组合、密度与传感平台留出，分别评价类别、参数及组合后几何有效性。

- **[2024-12-10] [Proc-GS: Procedural Building Generation for City Assembly with 3D Gaussians](https://openaccess.thecvf.com/content/CVPR2025W/USM3D/html/Li_Proc-GS_Procedural_Building_Generation_for_City_Assembly_with_3D_Gaussians_CVPRW_2025_paper.html)** · *CVPR 2025 Workshops — USM3D*

  [Paper](https://openaccess.thecvf.com/content/CVPR2025W/USM3D/html/Li_Proc-GS_Procedural_Building_Generation_for_City_Assembly_with_3D_Gaussians_CVPRW_2025_paper.html) · [PDF](https://arxiv.org/pdf/2412.07660) · [Project](https://city-super.github.io/procgs/)

  将程序规则嵌入3DGS优化，提取共享基础资产及实例变化，再通过重复/缩放/装配生成可编辑建筑与城市场景。

- **[2024-08-15] [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386)** · *Journal of Computing in Civil Engineering*

  [Paper](https://doi.org/10.1061/JCCEE5.CPENG-6386) · [PDF](https://arxiv.org/pdf/2408.08054) · [Code](https://github.com/dcy0577/Text2BIM)

  多智能体将设计意图转为调用建模API的程序，领域规则检查反馈到修订过程；Vectorworks原型支持对话式建模和内部布局生成。

  正式卷期为JCCE40(2)、04025142、2026；首稿2024-08-15，v2为2025-07-11。专家评价包含25任务×3模型=75份IFC、4名专家，提示遵循和设计评价分别组织。 固定任务与规则集，比较单智能体、多角色和检查反馈；按楼层、尺寸、材料及开口逐项计分，再连续修改并记录人工干预和保持性。

- **[2013-08-02] [Inverse procedural modeling of facade layouts](https://doi.org/10.1145/2601097.2601162)** · *ACM Transactions on Graphics*

  [Paper](https://doi.org/10.1145/2601097.2601162) · [PDF](https://arxiv.org/pdf/1308.0419)

  对给定立面布局，以描述长度定义规则复杂度，使用近似动态规划提取可解释的分割语法，并与专家规则比较。

- **[2007-07-29] [Image-based procedural modeling of facades](https://doi.org/10.1145/1276377.1276484)** · *ACM Transactions on Graphics*

  [Paper](https://doi.org/10.1145/1276377.1276484) · [Project](https://experts.azregents.edu/en/publications/image-based-procedural-modeling-of-facades-2/)

  结合图像分析与形状语法，从单张立面图提取有层次的立面划分，并生成立面三维结构及可复用规则。

- **[2006-07-01] [Procedural modeling of buildings](https://doi.org/10.1145/1141911.1141931)** · *ACM Transactions on Graphics — SIGGRAPH 2006*

  [Paper](https://doi.org/10.1145/1141911.1141931)

  提出CGA shape及上下文敏感规则，联系层次形状描述与任意朝向体量，生成大规模且细节丰富的建筑外壳。

- **[2003-07] [Instant architecture](https://doi.org/10.1145/882262.882324)** · *ACM Transactions on Graphics — SIGGRAPH 2003*

  [Paper](https://doi.org/10.1145/882262.882324)

  以分割语法和共享规则数据库组织建筑建模，使同一规则集合可生成多样建筑形体和立面细部。

- **[2001-08] [Procedural modeling of cities](https://doi.org/10.1145/383259.383292)** · *SIGGRAPH 2001*

  [Paper](https://doi.org/10.1145/383259.383292) · [Project](https://people.eecs.berkeley.edu/~sequin/CS285/PAPERS/Parish_Muller01.pdf)

  由土地/水域、人口密度等输入图驱动扩展L系统，依次生成道路、地块及建筑几何，将全局目标与局部约束纳入规则。

### 楼群与城市生成

- **[2026-12-01] [Outdoor thermal comfort-guided automatic generation of 3D urban building layouts: A Classifier-free conditional diffusion model](https://doi.org/10.1016/j.buildenv.2026.115368)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115368)

  以多通道城市布局训练条件扩散，用风环境/UTCI模拟筛选较优样本并逐步回灌训练集，再以CFG调节生成分布的性能偏向。

  三城数据与八个测试案例构成概念验证。比较可固定气候、求解器和采样预算，分别改变模拟筛选、样本回灌与CFG强度，联合报告布局有效性、UTCI分布和多样性。

- **[2026-12] [Surrogate-conditioned optimizer ranking in block-scale urban energy design: A comparison of policy learning and Pareto search](https://doi.org/10.1016/j.apenergy.2026.128733)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.128733)

  在共同DNN代理和查询预算下比较DDPG与NSGA-II，将12指标候选投影回可行街区，并用跨模型和气候案例检查排序。

- **[2026-11-01] [Coupling urban morphology with non-geometric building-stock attributes for joint optimization of building energy and rooftop–facade photovoltaic potential: A Helsinki urban-block case study](https://doi.org/10.1016/j.scs.2026.108037)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108037)

  以赫尔辛基1373个街区的形态及建筑存量属性训练XGBoost，接入3×3参数化场景与NSGA-II，分别优化EUI、屋顶与立面光伏潜力。

- **[2026-10-23] [CityLift: Compositional 3D Urban Generation from a Single Image](https://arxiv.org/abs/2610.32728)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.32728) · [PDF](https://arxiv.org/pdf/2610.32728) · [Project](https://ranhaogong.github.io/CityLift/) · [Dataset](https://ranhaogong.github.io/CityLift/#dataset)

  联合生成场景骨架与建筑实例，再以共享坐标映射将场景条件传入局部流模型，输出保持楼群空间关系的独立纹理网格。

- **[2026-09] [Automated generation and surrogate modeling of 3D urban wind simulation based on physics-informed graph neural networks: a two-stage framework](https://doi.org/10.1016/j.aei.2026.104835)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104835)

  用增强DDPM生成社区建筑布局，经自动CFD标签构建和T形采样训练动态优先物理图网络，预测三维风压与风速。

- **[2026-08-15] [Interpretable multimodal generative design of three-dimensional urban hub morphology for resilient and sustainable planning](https://doi.org/10.1016/j.scs.2026.107497)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107497) · [Project](https://portal.fis.tum.de/en/publications/interpretable-multimodal-generative-design-of-three-dimensional-u/)

  将可达性、房价及人口活动条件输入GAN，在广州六类城市枢纽案例中生成二维形态并重建三维体量，分析单变量扰动响应。

  广州六类城市枢纽提供条件生成案例。单变量扰动用于分析模型响应；比较可分开记录条件符合度、二维形态、三维重建误差和跨城迁移，再以独立城市数据检验稳定性。

- **[2026-07-30] [RoBus: A Multimodal Dataset for Controllable Road Networks and Building Layout Generation](https://www.mdpi.com/2073-431X/15/8/488)** · *Computers*

  [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [PDF](https://www.mdpi.com/2073-431X/15/8/488/pdf)

  对齐六通道图像、道路图、带高度建筑及模板文本，支持条件布局生成；将重叠瓦片按空间连通分组后划分数据。

  论文报告72400配对样本；256×256瓦片、5m像元、20%重叠，组级8:1:1划分；高度来源及邻域补值分开保存。 固定空间划分和训练预算，比较图像、图及文本条件；分别评价道路连通、建筑有效率、密度/高度分布、控制满足率及多样性。

[![从多模态城市图块到三维应用](assets/figures/robus-multimodal-height-layouts-2026-fig-01.png)](assets/figures/robus-multimodal-height-layouts-2026-fig-01.png)

**从多模态城市图块到三维应用。** 栅格、道路图、建筑矢量与文字共同描述城市图块，建筑高度和密度条件连接后续三维场景。

图1 · Tao Li et al. · [Paper](https://www.mdpi.com/2073-431X/15/8/488) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


- **[2026-06-27] [A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand](https://doi.org/10.1016/j.apenergy.2026.128294)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.128294) · [Code](https://github.com/haolinwang1313/Co-Opt-of-UM-and-ED-via-GA) · [Dataset](https://github.com/haolinwang1313/Co-Opt-of-UM-and-ED-via-GA/tree/main/data)

  将可解释规划基因解码为形态指标，用EnergyPlus标签训练的代理评价并搜索开发强度与能源需求的区域折衷。

- **[2026-06-23] [Sat2City v2: Native 3D City Asset Generation from a Single Satellite Image](https://arxiv.org/abs/2606.24138)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.24138) · [PDF](https://arxiv.org/pdf/2606.24138) · [Project](https://ai4city-hkust.github.io/Sat2City-v2/)

  将原生结构化三维先验适配到弱对齐的真实卫星影像/纹理网格对，以生成几何锚定卫星条件材质，输出显式城市资产。

- **[2026-05-14] [Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html)** · *ICLR 2026 主会*

  [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2605.14984) · [Project](https://qianmingduowan.github.io/Sat3DGen_project_page/) · [Code](https://github.com/qianmingduowan/Sat3DGen) · [Dataset](https://huggingface.co/datasets/qian43/VIGOR_SAT3DGEN_add_skymask_DSM_satdepth)

  以重力密度损失、边界空间token、相对深度先验与透视视图训练改善单幅卫星图到街景三维场的几何质量。

- **[2026-01-21] [ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.html) · [Project](https://xdimlab.github.io/ScenDi_website/)

  三维潜扩散先生成3D Gaussians，再由二维视频扩散增强渲染外观；可加入道路图、三维框或文本条件。

  三维高斯场、原始渲染和二维增强视频分别作为评价对象。比较可固定相机轨迹与道路/框/文本条件，联报几何一致性、时序稳定、条件符合度和视觉质量。

- **[2025-11-25] [MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)** · *CVPR 2026 主会*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) · [Project](https://longhz140516.github.io/MajutsuCity/) · [Code](https://github.com/LongHZ140516/MajutsuCity)

  将语言设计分解为场景规划、布局/高度、建筑资产和材质、城市装配四阶段，并通过MajutsuAgent进行对象级编辑。

  四阶段规划、布局、资产与装配分别记录条件和输出。比较可沿城市到单楼检查风格符合、楼层视觉尺度、对象编辑和装配连接，并统计矛盾传播及模型调用成本。

- **[2025-11-24] [Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)

  以城市—区域—网格层次规划组织智能体，网格内迭代生成等距图再转三维，并通过场景图关系引导城市扩展。

  城市—区域—网格三级规划与已有区域保持分别评价。比较可固定扩展次数、模型调用和图像预算，联合记录视觉连续、场景图关系、对象重复及既有区域漂移。

- **[2025-10] [Sat2City: 3D City Generation from A Single Satellite Image with Cascaded Latent Diffusion](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf)** · *ICCV 2025 主会*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Hua_Sat2City_3D_City_Generation_from_A_Single_Satellite_Image_with_ICCV_2025_paper.pdf) · [Project](https://ai4city-hkust.github.io/Sat2City/)

  以稀疏体素和级联潜扩散生成城市几何，通过Re-Hash与逆采样联系多尺度外观；训练使用合成城市及模拟高度图。

- **[2025-06-23] [PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) · [Project](https://raniatze.github.io/pritti/) · [Code](https://github.com/autonomousvision/pritti)

  用向量化对象基元和栅格地面组成混合表示，经潜扩散生成可组合、可编辑的三维语义城市场景。

  KITTI-360街景语义域中的向量对象基元与栅格地面分别评价。比较可固定对象类别和编辑预算，检查基元参数、语义分布、尺度、接触关系及编辑后的局部保持性。

- **[2025-03-20] [SynCity: Training-Free Generation of 3D Worlds](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2503.16420) · [Project](https://research.paulengstler.com/syncity/) · [Code](https://github.com/paulengstler/syncity)

  组合现成二维与三维生成器，按网格逐块利用邻块上下文合成图像，再转三维并融合为可扩展世界。

- **[2025] [MagicCity: Geometry-Aware 3D City Generation from Satellite Imagery with Multi-View Consistency](https://openaccess.thecvf.com/content/ICCV2025/html/Yao_MagicCity_Geometry-Aware_3D_City_Generation_from_Satellite_Imagery_with_Multi-View_ICCV_2025_paper.html)** · *ICCV 2025*

  [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yao_MagicCity_Geometry-Aware_3D_City_Generation_from_Satellite_Imagery_with_Multi-View_ICCV_2025_paper.html)

  卫星影像的几何与纹理双编码引导多分支扩散，生成一致多视图后接入三维重建。

- **[2024-12-20] [Bi-directional mapping of morphology metrics and 3D city blocks for enhanced characterisation and generation of urban form](https://doi.org/10.1016/j.scs.2025.106441)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2025.106441) · [PDF](https://arxiv.org/pdf/2412.15801) · [Project](https://ual.sg/publication/2025-scs-bidirectional/)

  以SOM编码形态指标，再检索对应三维街区，建立指标与复杂楼群形态的双向接口。

- **[2024-06-10] [Generative Gaussian Splatting for Unbounded 3D City Generation](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_Generative_Gaussian_Splatting_for_Unbounded_3D_City_Generation_CVPR_2025_paper.html)** · *CVPR 2025 主会*

  [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_Generative_Gaussian_Splatting_for_Unbounded_3D_City_Generation_CVPR_2025_paper.html) · [PDF](https://arxiv.org/pdf/2406.06526) · [Project](https://www.infinitescript.com/project/gaussian-city/) · [Code](https://github.com/hzxie/GaussianCity) · [Dataset](https://gateway.infinitescript.com/?f=OSM)

  以可见BEV-Point和空间感知解码器产生高斯属性，在固定相机覆盖下控制可见点规模，实现城市级前馈生成。

- **[2023-09-01] [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_CityDreamer_Compositional_Generative_Model_of_Unbounded_3D_Cities_CVPR_2024_paper.html)** · *CVPR 2024 主会*

  [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_CityDreamer_Compositional_Generative_Model_of_Unbounded_3D_Cities_CVPR_2024_paper.html) · [PDF](https://arxiv.org/pdf/2309.00610) · [Project](https://haozhexie.com/project/city-dreamer) · [Code](https://github.com/hzxie/CityDreamer) · [Dataset](https://gateway.infinitescript.com/?f=OSM)

  将建筑实例与道路/绿地背景拆成不同神经场，以BEV布局、实例参数及体渲染组成可局部编辑的无界城市。

### 多层建筑与场景

- **[2026-11-30] [Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.40922) · [PDF](https://arxiv.org/pdf/2611.40922v1)

  生成代理编写概率程序，判别代理编写批量约束检查，来源追踪把失败定位到程序行；编译后的程序按任务书、功能图、空间布局和家具资产逐级采样。

- **[2026-06] [Building-Diffusion: Graph Discrete Diffusion Model For Architectural Volumetric Design Generation](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html)** · *CVPR 2026 Workshops — CV4AEC*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html) · [Project](https://hal.science/hal-05630881v1) · [Dataset](https://github.com/AutodeskAILab/Building-GAN#data)

  先自监督编码功能图，再在固定图结构上以离散去噪恢复体素节点类别，将条件扩散用于多层建筑体量的功能分配。

- **[2026-03-12] [MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · [Project](https://agibotgeneral.github.io/mansion-site/) · [Code](https://github.com/AgibotGeneral/MANSION) · [Dataset](https://huggingface.co/datasets/superbigsaw/MansionWorld)

  用全楼/分层语义规划与约束生长求解器生成竖向对齐的多层布局，并实例化可交互三维建筑和任务编辑。

  评价分别覆盖多层布局、竖向对齐、导航和长时域任务。比较可对齐门洞、楼梯及场景切换机制，联合检查连续几何、任务成功与可达性，并为工程用途增设专门协议。

- **[2021-04-27] [Building-GAN: Graph-Conditioned Architectural Volumetric Design Generation](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf)** · *ICCV 2021 主会*

  [Paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf) · [PDF](https://arxiv.org/pdf/2104.13316) · [Code](https://github.com/AutodeskAILab/Building-GAN) · [Dataset](https://github.com/AutodeskAILab/Building-GAN#data)

  用层次功能图和非均匀体素图表示多层建筑，以跨图指针模块在GAN中分配空间功能，兼顾楼层与全楼关系。

### 形体数据与评价

- **[2026-11-20] [From Point Clouds to Engineering Models: Benchmarking Agentic 3D Reconstruction in the Built Environment](https://arxiv.org/abs/2611.28197)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.28197) · [PDF](https://arxiv.org/pdf/2611.28197) · [Project](https://tumcms.github.io/S2Bench.github.io/)

  S2Bench让编码智能体测量点云，在CAD/BIM内核中构造带类标构件，再按残差修订。并行团队使用绑定版本的任务和提案，评价同时覆盖表面、语义和工程关系。

- **[2026-11] [Towards the architectural heritage information infrastructure: a UML-based information model linking HBIM, smart point clouds, and 3D Gaussian splatting](https://doi.org/10.1016/j.aei.2026.105042)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.105042) · [Project](https://repository.tudelft.nl/record/uuid%3A6f59a68d-9163-481a-84c4-7624259cfbae)

  以UML信息模型连接HBIM、智能点云和3DGS，组织建筑遗产的对象身份、语义与表示间关联。

- **[2026-11] [Toward generalizable foundation models for 3D BIM geometry using a joint embedding predictive architecture](https://doi.org/10.1016/j.autcon.2026.107169)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.107169) · [Project](https://jackswl.github.io/bim-jepa-fm/) · [Code](https://github.com/jackswl/bim-jepa-fm) · [Dataset](https://github.com/jackswl/bim-jepa-fm/blob/main/DATASET.md)

  在单个BIM对象点云上作多视图潜空间预测预训练，再迁移至分类、分割、检索和异常检测。

- **[2026-10-15] [Towards Reconstructing Geographically Diverse Architecture with 3D Foundation Models](https://neurips.cc/virtual/2026/poster/149360)** · *NeurIPS 2026*

  [Paper](https://neurips.cc/virtual/2026/poster/149360) · [PDF](https://arxiv.org/pdf/2610.22514) · [Project](https://arch-world.github.io/)

  ArchWorld以多地建筑地标和元数据评价三维基础模型，分析地域误差与场景规模、建筑特征和背景干扰的关系。

- **[2026-09-28] [Closing the Loop: Perceptually-Guided Iterative Generation of LoD2.0 3D Building Meshes for Building Digital Cousin development](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026)** · *ISPRS Annals 2026*

  [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [PDF](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/227/2026/isprs-annals-XII-4-W1-2026-227-2026.pdf)

  在自回归BDC生成器上扩展顶点离散词表，加入潜在图像条件和Building Mesh Quality Index，以反馈组织多轮生成。

  LoD2.0实验报告几何接近性平均改善13%、BMQI接近0.99；这些结果对应PLATEAU及作者定义的感知评价。实体有效性、细部开口和物理接口可作为后续独立评价层。 在相同候选数与轮数下比较一次生成、BMQI筛选和迭代反馈；同时保存相似性、唯一几何数量和独立实体检查，按建筑类型报告收益。


[![以感知评分组织迭代生成](assets/figures/bdc-perceptual-loop-lod2-2026-fig-02.png)](assets/figures/bdc-perceptual-loop-lod2-2026-fig-02.png)

**以感知评分组织迭代生成。** 图像条件、生成式建筑模型和质量阈值组成反馈回路；每轮保留候选网格与BMQI，再与固定候选数的一次生成比较。

图2 · Lingfeng Liao et al. · [Paper](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-28] [Towards AI-Generated 3D City Models: Bridging Research and Practice](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026)** · *ISPRS Archives 2026*

  [Paper](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026) · [PDF](https://isprs-archives.copernicus.org/articles/L-4-W2-2026/87/2026/isprs-archives-L-4-W2-2026-87-2026.pdf)

  在原测试集与共同独立测区比较BWFormer线框和Point2Building网格；线框经硬平面约束转为实体，用val3dity按ISO19107检查多边形及实体，并同样检查参考真值。

  作者的线框后处理获得69.8%有效实体，直接网格方案为0.6%；该比较同时改变表征与后处理路径。评价还记录计算成本，适合连接重建精度、有效几何与下游用途。 同时评价原输出与统一修复后的模型，固定容差并公布有效率分母；将真值有效性、修复时间、体积偏差及模拟可导入率并列。

- **[2026-07-03] [GT-LOD3: LOD3 Semantic 3D Building Reconstruction Benchmark Dataset](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026)** · *ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences*

  [Paper](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) · [Code](https://github.com/gdslab/GT-LOD3-Benchmark) · [Dataset](https://github.com/gdslab/GT-LOD3-Benchmark)

  32个LoD3建筑实例配对UAS点云、影像、点标签与人工重建模型，以开口级检测、投影几何和语义完整性组织统一评价。

  两个国家、两个子集构成高精度评价集；实楼实例、开口实例及二维立面投影分别计量，论文另展示六个测试立面的逐面差异。 按建筑及地点留出，固定坐标配准和投影规则，联合报告窗门实例F1、表面误差、语义完整率及水密/拓扑有效率。

- **[2026-07-03] [RoofVIP Benchmark Dataset: 2D Roof Planar Polygons and Very High-Resolution Digital Orthophotos Pairs for Building Roof Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/isprs-annals-XI-2-2026-207-2026.pdf)

  将高分辨率RGB正射影像与二维屋顶矢量配对，提供预定义训练、验证及测试划分，支持几何感知屋顶解析比较。


[![按屋顶复杂度核对数据划分](assets/figures/roofvip-vector-image-benchmark-2026-fig-08.png)](assets/figures/roofvip-vector-image-benchmark-2026-fig-08.png)

**按屋顶复杂度核对数据划分。** RoofVIP以几何复杂度分箱展示训练、验证和测试样本分布。评测可在固定划分内按复杂度汇总边界、角点及屋顶实例结果。

图8 · Chaikal Amrullah et al. · [Paper](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-04-24] [ArchSym: Detecting 3D-Grounded Architectural Symmetries in the Wild](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ArchSym_Detecting_3D-Grounded_Architectural_Symmetries_in_the_Wild_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ArchSym_Detecting_3D-Grounded_Architectural_Symmetries_in_the_Wild_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2604.22202) · [Project](https://hanyuc.com/archsym/) · [Code](https://github.com/hanyucc/archsym_code) · [Dataset](https://github.com/hanyucc/archsym_code#data-and-checkpoints)

  从SfM及跨视图匹配标注建筑反射对称，以相对预测场景几何的有符号距离图，从单图定位三维对称面。

- **[2026-04-09] [Fast vision-based 3D reconstruction and damage detection of building structures based on visual geometry grounded transformer](https://doi.org/10.1016/j.jobe.2026.116066)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116066) · [Project](https://researchportal.hkust.edu.hk/en/publications/fast-vision-based-3d-reconstruction-and-damage-detection-of-build/)

  以VGGT前馈生成多视图RGB点云，再作语义分割定位损伤；分析视点数、像素密度、光照和置信阈值，并测试震后砌体建筑。

- **[2026-03-24] [OccAny: Generalized Unconstrained Urban 3D Occupancy](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_OccAny_Generalized_Unconstrained_Urban_3D_Occupancy_CVPR_2026_paper.html)** · *CVPR 2026*

  [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_OccAny_Generalized_Unconstrained_Urban_3D_Occupancy_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2603.23502) · [Project](https://valeoai.github.io/OccAny/) · [Code](https://github.com/valeoai/OccAny)

  从域外未标定的单目、时序或环视图像预测带分割特征的度量占据，以Segmentation Forcing及新视点几何增强补全。

- **[2026-01] [Weakly supervised learning for interpretable 3D shape similarity metrics on automated design compliance in building morphology management](https://doi.org/10.1016/j.aei.2025.104104)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2025.104104)

  从单视图提取几何属性图，以WL图核构造弱监督，再用图卷积和神经张量学习全局相似度及局部分区对应。

- **[2025-06-14] [ArchShapeNet: An interpretable 3D-CNN framework for evaluating architectural shapes](https://doi.org/10.1177/14780771251352965)** · *International Journal of Architectural Computing*

  [Paper](https://doi.org/10.1177/14780771251352965) · [PDF](https://arxiv.org/pdf/2506.14832)

  ArchForms-4000对比2000个人工与2000个EvoMass形体，以3D-CNN和显著性模块分析来源差异。

### 重建到性能模拟

- **[2026-12-01] [Automated BIM-to-BEM reconstruction for EnergyPlus thermal load simulation using BIM-derived room boundary data](https://doi.org/10.1016/j.enbuild.2026.118264)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118264)

  从BIM房间底面边界及归属信息出发，以二维拓扑解析和规则语义补全构造EnergyPlus热区负荷模型。

- **[2026-12] [Rethinking level of detail (LoD) for BIM-BEM workflows: Geometry, envelope and HVAC effects on interoperability and energy simulation](https://doi.org/10.1016/j.jobe.2026.117719)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117719)

  在一栋复杂高校建筑上比较Revit—gbXML—DesignBuilder导出情景，分别检查几何、围护热工与HVAC信息对模拟的影响。

- **[2026-09-28] [Assessing and fixing LOD2 building models for Urban Energy Digital Twin](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/)** · *ISPRS Annals 2026*

  [Paper](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/) · [PDF](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/isprs-annals-XII-4-W1-2026-293-2026.pdf)

  把网格连接写为图，以边界、邻接和局部几何定位缺陷，执行几何约束的修补，恢复水密和二维流形一致性。

  针对开边、非流形、面方向及退化几何组织修复，工程用途连接到物理模拟和语义分析。 保留修复前后模型，在统一容差下记录缺陷、体积、面积与可导入率；使用同一天气和热参数比较模拟变化及修复成本。

- **[2026-08] [A novel framework for urban geometry rapid reconstruction utilizing high-resolution stereo satellite imagery for wind environment assessment](https://doi.org/10.1016/j.buildenv.2026.114811)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114811)

  利用GF-7立体影像、RS-Mamba与DSM-Net提取足迹和高度，结合RDP与几何规则化生成面向CFD的LoD1城市模型。

- **[2026-06-01] [Sketch-to-Energy model automation with multimodal LLMs and retrieval-augmented generation](https://doi.org/10.1016/j.enbuild.2026.117387)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117387)

  多模态模型清理草图并识别房间功能与尺寸，计算机视觉生成墙窗坐标；RAG从同气候区EnergyPlus案例提取热工参数和运行时刻表，形成可执行模拟输入。

- **[2026-05-09] [Video-driven Gaussian splatting for as-built building geometry with energy simulation](https://doi.org/10.1016/j.autcon.2026.106981)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106981)

  GEMA用无人机视频、SfM与2DGS重建外部围护，再经平面化和封闭表面处理连接建筑能耗模拟。

- **[2026-05] [Semi-automated reconstruction and editing of building energy models from vector floor plans](https://doi.org/10.1016/j.autcon.2026.106882)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106882)

  矢量平面经规则化墙体延伸和空间闭合形成拓扑中间层，补充竖向尺寸后生成gbXML，并支持自然语言编辑几何及运行参数。

- **[2026-05] [Automated generation of building energy model geometry from BIM-derived space and opening volumes](https://doi.org/10.1016/j.autcon.2026.106840)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106840)

  从IFC空间体积和开口体积推导第二级空间边界，支持联合模型中的热交换几何抽象。

- **[2026-04] [Street view imagery-based method for reconstructing 3D building façade openings](https://doi.org/10.1016/j.autcon.2026.106842)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106842)

  对街景全景推导相机内参，将开口像素映射为三维坐标，细化既有低LoD建筑的立面开口。

- **[2026-03] [BIM geometric error detection for building energy model generation](https://doi.org/10.1016/j.jobe.2026.115667)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115667)

  用计算实体几何刻画表面、碰撞和空间三类错误，分别设计检测算法，定位BIM转BEM时影响模拟的几何问题。

- **[2026-02-15] [3D reconstruction and building energy modeling for existing buildings via image and masked Gaussian Splatting](https://doi.org/10.1016/j.jobe.2026.115418)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115418)

  以多视角立面图像及语义掩码重建目标建筑点云，提取轮廓、高度与窗墙比，再结合TMY与规范条件驱动Ladybug能耗模拟。

- **[2026-02] [Accurate urban solar potential estimation empowered by multimodal 3-D building reconstruction: a case study in Landshut, Germany](https://doi.org/10.1016/j.apenergy.2025.127231)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127231)

  融合RGB、DSM与点云重建建筑几何，再计算日照、光伏布置及太阳能潜力，并在Landshut分析误差与不确定性。

- **[2026-01-23] [A fully automated DM-BIM-BEM pipeline enabling graph-based intelligence, interoperability, and performance-driven early design](https://doi.org/10.1016/j.aei.2026.104824)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104824) · [PDF](https://arxiv.org/pdf/2601.16813)

  将无结构B-rep通过几何清理、空间生成和拓扑图转为本体对齐的BIM，再与EnergyPlus模型进行可逆转换。

- **[2026-01-01] [Automated building geometry modeling using UAV imagery and deep learning for energy simulation](https://doi.org/10.1016/j.jobe.2025.114949)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114949)

  融合UAV影像、LiDAR聚类和地理信息提取建筑高度、层数，以YOLOv5识别分朝向窗墙比，生成用于能耗模拟的LoD3模型。

- **[2025-04-01] [A novel framework utilizing 3D Gaussian Splatting to construct building geometry for urban wind simulations](https://doi.org/10.1016/j.scs.2025.106237)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2025.106237)

  改进GaussianPro进行密集点云生成，再建立和清理建筑几何，将UAV影像连接到城市风环境CFD计算。

- **[2024-02] [UAV-based automated 3D modeling framework using deep learning for building energy modeling](https://doi.org/10.1016/j.scs.2023.105169)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2023.105169)

  融合UAV图像、地理坐标与GIS信息，提取建筑及开口矢量，经SketchUp API构建面向能耗分析的三维模型。

### 交互建模前序

