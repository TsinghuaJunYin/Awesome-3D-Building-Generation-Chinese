# 方法、设置与研究比较

把原论文的方法和研究设置，与可执行的后续比较配对。比较列描述可进一步开展的实验设计。

## Outdoor thermal comfort-guided automatic generation of 3D urban building layouts: A Classifier-free conditional diffusion model

[Paper](https://doi.org/10.1016/j.buildenv.2026.115368) · 发表／会期: 2026-12-01

以多通道城市布局训练条件扩散，用风环境/UTCI模拟筛选较优样本并逐步回灌训练集，再以CFG调节生成分布的性能偏向。

**研究设置：** 模拟筛选、训练样本回灌与无分类器引导分别改变生成过程。

**比较设计：** 固定候选数量与求解器调用，分别改变筛选、训练回灌与引导强度。

## Automated BIM-to-BEM reconstruction for EnergyPlus thermal load simulation using BIM-derived room boundary data

[Paper](https://doi.org/10.1016/j.enbuild.2026.118264) · 发表／会期: 2026-12-01

从BIM房间底面边界及归属信息出发，以二维拓扑解析和规则语义补全构造EnergyPlus热区负荷模型。

**研究设置：** 办公楼与地铁案例；IdealLoads假设属于负荷模型定义。

**比较设计：** 固定围护、时刻表及负荷假设，配对替换参考与预测房间边界。

## Surrogate-conditioned optimizer ranking in block-scale urban energy design: A comparison of policy learning and Pareto search

[Paper](https://doi.org/10.1016/j.apenergy.2026.128733) · 发表／会期: 2026-12

在共同DNN代理和查询预算下比较DDPG与NSGA-II，将12指标候选投影回可行街区，并用跨模型和气候案例检查排序。

**研究设置：** DDPG与NSGA-II使用共同DNN响应面；描述子候选再映射成可行几何。

**比较设计：** 对齐代理调用预算，再用独立物理求解评价唯一可行形体。

## Rethinking level of detail (LoD) for BIM-BEM workflows: Geometry, envelope and HVAC effects on interoperability and energy simulation

[Paper](https://doi.org/10.1016/j.jobe.2026.117719) · 发表／会期: 2026-12

在一栋复杂高校建筑上比较Revit—gbXML—DesignBuilder导出情景，分别检查几何、围护热工与HVAC信息对模拟的影响。

**研究设置：** 大学建筑Revit/gbXML/DesignBuilder流程；几何、围护和HVAC细节分别变化，该案例简化HVAC信息时相对实测热能高估36–59%。

**比较设计：** 分别改变几何、围护与HVAC信息，保留实测参照及其条件。

## Coupling urban morphology with non-geometric building-stock attributes for joint optimization of building energy and rooftop–facade photovoltaic potential: A Helsinki urban-block case study

[Paper](https://doi.org/10.1016/j.scs.2026.108037) · 发表／会期: 2026-11-01

以赫尔辛基1373个街区的形态及建筑存量属性训练XGBoost，接入3×3参数化场景与NSGA-II，分别优化EUI、屋顶与立面光伏潜力。

**研究设置：** 赫尔辛基街区形态、三乘三情景与NSGA-II搜索。

**比较设计：** 固定参数域，按情景分别报告可行形体及屋顶、立面贡献。

## A surrogate-assisted framework for district-scale urban morphology optimization toward reduced building energy demand

[Paper](https://doi.org/10.1016/j.apenergy.2026.128294) · 首次上线: 2026-06-27 · 发表／会期: 2026-11-01

将可解释规划基因解码为形态指标，用EnergyPlus标签训练的代理评价并搜索开发强度与能源需求的区域折衷。

**研究设置：** 基因式片区配置通过连接EnergyPlus的代理评价。

**比较设计：** 按完整片区留出，同时比较单元预测与片区聚合结果。

## Automated dimension-aware BIM reconstruction from annotated floorplans through optimization-based text–geometry matching

[Paper](https://doi.org/10.1016/j.autcon.2026.107204) · 发表／会期: 2026-11

以优化式文字—几何匹配连接图纸尺寸标注与几何，重建面向工程评价的尺寸感知BIM。

**研究设置：** 局部尺寸文本为图纸到BIM提供尺度与几何约束。

**比较设计：** 在同一图纸集配对完整、局部、带噪及缺失尺寸输入。

## A fully automated DM-BIM-BEM pipeline enabling graph-based intelligence, interoperability, and performance-driven early design

[Paper](https://doi.org/10.1016/j.aei.2026.104824) · 首稿: 2026-01-23 · 发表／会期: 2026-10

将无结构B-rep通过几何清理、空间生成和拓扑图转为本体对齐的BIM，再与EnergyPlus模型进行可逆转换。

**研究设置：** Brep清理、空间重建、本体关联BIM及可逆EnergyPlus转换。

**比较设计：** 保留各转换前后的对象与边界图，量化信息传递。

## Automated generation and surrogate modeling of 3D urban wind simulation based on physics-informed graph neural networks: a two-stage framework

[Paper](https://doi.org/10.1016/j.aei.2026.104835) · 发表／会期: 2026-09

用增强DDPM生成社区建筑布局，经自动CFD标签构建和T形采样训练动态优先物理图网络，预测三维风压与风速。

**研究设置：** DDPM布局及温度式空间采样连接物理信息图模型。

**比较设计：** 固定CFD调用，分别比较空间采样、场精度及入选方案性能。

## Adapting occlusion completion methods for scan-to-BIM automation

[Paper](https://doi.org/10.1016/j.autcon.2026.107052) · 发表／会期: 2026-09

识别完整对象边界参与归一化造成的信息泄漏，改为仅基于部分输入的无界补全，并学习对象范围及点置信度。

**研究设置：** 包围盒归一化改变补全模型可获得的物体范围信息。

**比较设计：** 固定观测点，比较局部输入盒、扰动估计盒与完整参照盒。

## Ready to Sim? Inverse Parametric Building Modeling via Universal Anchor Representation for Urban Simulation

[Paper](https://doi.org/10.1145/3770855.3819045) · 首次上线: 2026-08-08 · 发表／会期: 2026-08-08

UAR以归一化层级锚点约束参数，再由DSL与编译器构建可编辑程序图；VLM结合叠加图反馈从顶视影像恢复参数。

**研究设置：** 层级锚点、城市表示、DSL编译器与顶视图视觉反馈。

**比较设计：** 对齐反馈轮数与人工输入，检查编译几何及参数传递。

## Video-driven Gaussian splatting for as-built building geometry with energy simulation

[Paper](https://doi.org/10.1016/j.autcon.2026.106981) · 首次上线: 2026-05-09 · 发表／会期: 2026-08

GEMA用无人机视频、SfM与2DGS重建外部围护，再经平面化和封闭表面处理连接建筑能耗模拟。

**研究设置：** GEMA使用重建外壳及人工开窗修复。Building 1：PSSIM 0.84时模拟N/A，加密后0.68并得到20268 kWh；参照为模型模拟。

**比较设计：** 将影像设置与外壳闭合、修复时间、求解成功率及模型参照能耗偏差配对。

## Automated BIM generation from inconsistent multi-view raster architectural drawings with missing dimensions

[Paper](https://doi.org/10.1016/j.autcon.2026.106971) · 发表／会期: 2026-07

联合处理方向、尺度或投影不一致且尺寸缺失的多视图栅格图纸，通过代价矩阵与匈牙利匹配建立对象对应并生成BIM。

**研究设置：** 代价矩阵与匈牙利匹配；原任务对象匹配F1约0.93。

**比较设计：** 分别记录对象匹配、尺度锚点、构件几何与完整模型转换。

## MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · 首稿: 2026-03-12 · 发表／会期: 2026-06

用全楼/分层语义规划与约束生长求解器生成竖向对齐的多层布局，并实例化可交互三维建筑和任务编辑。

**研究设置：** MansionWorld卡片描述1000楼、2至10层及超过10000房间；运行时切层具有独立接口。

**比较设计：** 先按模板分组划分，再评价竖向几何、导航路径及执行转换。

## Edges Compete for Trust: Group Relative Edge Optimization for Building Reconstruction from Point Clouds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html) · 发表／会期: 2026-06

GREO按几何对齐质量给边候选奖励，组内归一化成目标置信分布，以交叉熵及熵正则为边式线框方法提供密集训练监督。

**研究设置：** GREO使用边对齐奖励、组相对置信学习、交叉熵与熵项。

**比较设计：** 固定候选边、标注与计算预算，再比较奖励粒度。

## BuildingGPT: Auto-Regressive Building Wireframe Reconstruction Model with Reinforcement Learning

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) · 发表／会期: 2026-06

将建筑线框编码为从足迹到屋顶的分层边序列，点云条件自回归预训练后，以PSF构造偏好对进行DPO及正样本NLL后训练。

**研究设置：** 层级自回归预训练后进行偏好优化，并保留正样本似然。

**比较设计：** 对齐观测与偏好对预算，同时检查序列质量和最终几何。

## Building-Diffusion: Graph Discrete Diffusion Model For Architectural Volumetric Design Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html) · 发表／会期: 2026-06

先自监督编码功能图，再在固定图结构上以离散去噪恢复体素节点类别，将条件扩散用于多层建筑体量的功能分配。

**研究设置：** CVPR 2026 CV4AEC工作坊研究；固定消息传递载体与生成占据具有各自的连接定义。

**比较设计：** 固定所需功能图，逐层检查体素、开口及路径连通。

## BuildAnyPoint: 3D Building Structured Abstraction from Diverse Point Clouds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html) · 首稿: 2026-02-27 · 发表／会期: 2026-06

Loca-DiT先恢复稀疏或不均匀点云的完整分布，再以自回归模型生成紧凑建筑网格。

**研究设置：** AHN与LoD2BuildingPCC观测；模拟SfM/Sparse和真实ALS条件分别组织。

**比较设计：** 在补全与网格生成阶段保持建筑级划分及配对点数预算。

## Semi-automated reconstruction and editing of building energy models from vector floor plans

[Paper](https://doi.org/10.1016/j.autcon.2026.106882) · 发表／会期: 2026-05

矢量平面经规则化墙体延伸和空间闭合形成拓扑中间层，补充竖向尺寸后生成gbXML，并支持自然语言编辑几何及运行参数。

**研究设置：** 矢量图提供平面信息；竖向尺寸和模型修订属于额外输入。

**比较设计：** 将尺寸输入、修复时间与空间闭合及下游模型误差一起记录。

## Automated generation of building energy model geometry from BIM-derived space and opening volumes

[Paper](https://doi.org/10.1016/j.autcon.2026.106840) · 发表／会期: 2026-05

从IFC空间体积和开口体积推导第二级空间边界，支持联合模型中的热交换几何抽象。

**研究设置：** 空间与开口体积依赖一致坐标、墙厚及相交处理。

**比较设计：** 分别扰动坐标、墙厚与相交情况，检查边界图变化。

## BWFNet: 3D building reconstruction via building wireframe from single off-nadir image with semi-weak supervision

[Paper](https://doi.org/10.1016/j.eswa.2025.131047) · 发表／会期: 2026-04-25

以3个足迹点和4个屋顶点替代框表示，用结构/角点双解码及几何一致性训练，把大量足迹弱标注与少量完整三维标签结合。

**研究设置：** BWFNet组合少量完整标注、弱标注及几何关键点先验。

**比较设计：** 对齐完整与弱标注投入，先测候选召回，再测最终线框质量。

## Street view imagery-based method for reconstructing 3D building façade openings

[Paper](https://doi.org/10.1016/j.autcon.2026.106842) · 发表／会期: 2026-04

对街景全景推导相机内参，将开口像素映射为三维坐标，细化既有低LoD建筑的立面开口。

**研究设置：** 阿姆斯特丹街景全景、相机几何与立面开口对应。

**比较设计：** 配对掩码、相机估计及定向开口面积，定位窗墙比误差。

## BIM geometric error detection for building energy model generation

[Paper](https://doi.org/10.1016/j.jobe.2026.115667) · 发表／会期: 2026-03

用计算实体几何刻画表面、碰撞和空间三类错误，分别设计检测算法，定位BIM转BEM时影响模拟的几何问题。

**研究设置：** 构造实体几何支持显式识别与模拟有关的BIM误差。

**比较设计：** 固定物理假设，逐类注入几何误差并测下游响应。

## Accurate urban solar potential estimation empowered by multimodal 3-D building reconstruction: a case study in Landshut, Germany

[Paper](https://doi.org/10.1016/j.apenergy.2025.127231) · 发表／会期: 2026-02

融合RGB、DSM与点云重建建筑几何，再计算日照、光伏布置及太阳能潜力，并在Landshut分析误差与不确定性。

**研究设置：** Landshut多模态影像、DSM及点观测，配有人工作几何参照。

**比较设计：** 对齐气象和太阳能设置，替换几何后分别检查屋顶与立面贡献。

## An automated framework for converting point cloud data to building information modeling with segmentation and refinement

[Paper](https://doi.org/10.1016/j.engappai.2025.112915) · 发表／会期: 2026-01

结合深度语义分割、无监督实例聚类、参数提取与边角精化生成IFC；以145个住宅室内场景开展评价。

**研究设置：** 高密度住宅室内扫描定义采集条件。

**比较设计：** 按原始室内空间划分，配对点密度退化与构件细化质量。

## Visual-to-Executable Procedural Reconstruction of Buildings

[Paper](https://arxiv.org/abs/2611.03143) · 首稿: 2026-11-02 · 发表／会期: 2026

分开预测立面全局布局树和局部构件参数，以渲染反馈修正结构，再确定性编译为可编辑的CGA程序。

**研究设置：** 布局树、局部参数及视觉反馈编译为可执行CGA建筑。

**比较设计：** 固定语法库，对人工、检索和学习程序施加同一编辑序列。

## Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7edc4f114647cea088db4e27ff330d03-Abstract-Conference.html) · 首稿: 2026-05-14 · 发表／会期: 2026

以重力密度损失、边界空间token、相对深度先验与透视视图训练改善单幅卫星图到街景三维场的几何质量。

**研究设置：** Sat3DGen在VIGOR域外比较报告高度RMSE 6.76 m与5.20 m；保留正射输入、水平全景及地形假设。

**比较设计：** 固定参照高度来源，按地形、相机倾角及留出地域分层。

## ArchSym: Detecting 3D-Grounded Architectural Symmetries in the Wild

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ArchSym_Detecting_3D-Grounded_Architectural_Symmetries_in_the_Wild_CVPR_2026_paper.html) · 首稿: 2026-04-24 · 发表／会期: 2026

从SfM及跨视图匹配标注建筑反射对称，以相对预测场景几何的有符号距离图，从单图定位三维对称面。

**研究设置：** ArchSym将建筑对称定位到重建几何。

**比较设计：** 在测试矩阵交叉地域、视角数量、遮挡及背景难度。

## ProxyBuild: Text-Guided Structured 3D Building Generation with Mesh-Anchored Procedural Proxies

[Paper](https://arxiv.org/abs/2609.23386) · 首稿: 2026-09-20

以面—边双图预测壳体代理角色，再由语言属性、资产检索和硬约束装配生成可局部编辑的建筑构件。

**研究设置：** ProxyBuild完整模型ACC 91.5%、NCR 95.7%；移除硬约束后ACC仍91.5%，NCR为73.6%。

**比较设计：** 固定语义标签，分别改变分面、检索及求解约束。

## CityLift: Compositional 3D Urban Generation from a Single Image

[Paper](https://arxiv.org/abs/2610.32728) · 首稿: 2026-10-23

联合生成场景骨架与建筑实例，再以共享坐标映射将场景条件传入局部流模型，输出保持楼群空间关系的独立纹理网格。

**研究设置：** CityLift组织场景与实例双尺度；F-score阈值使用网格单位。

**比较设计：** 保持资产与场景留出，比较参考和估计相机、掩码。

## Any2Building: Unifying Point Clouds and Images for Building Reconstruction via Shared Spatial Queries

[Paper](https://arxiv.org/abs/2611.23187) · 首稿: 2026-11-17

以占据监督的共享三维查询对齐点云、俯视图及几何先验，统一结构生成，再通过表面流模型与低多边形重构获得LoD2。

**研究设置：** Any2Building使用四类观测，并区分占据、表面及简化几何。

**比较设计：** 逐模态配对观测预算，按城市组及输出阶段分别报告。

## Proc-GS: Procedural Building Generation for City Assembly with 3D Gaussians

[Paper](https://openaccess.thecvf.com/content/CVPR2025W/USM3D/html/Li_Proc-GS_Procedural_Building_Generation_for_City_Assembly_with_3D_Gaussians_CVPRW_2025_paper.html) · 首稿: 2024-12-10 · 发表／会期: 2025-06

将程序规则嵌入3DGS优化，提取共享基础资产及实例变化，再通过重复/缩放/装配生成可编辑建筑与城市场景。

**研究设置：** ProcGS为CVPR 2025 USM3D工作坊研究；多视图观测与人工立面规则组成输入。

**比较设计：** 固定规则库，将规则编写、编辑时间与渲染质量一起统计。

## Generative Gaussian Splatting for Unbounded 3D City Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_Generative_Gaussian_Splatting_for_Unbounded_3D_City_Generation_CVPR_2025_paper.html) · 首稿: 2024-06-10 · 发表／会期: 2025-06

以可见BEV-Point和空间感知解码器产生高斯属性，在固定相机覆盖下控制可见点规模，实现城市级前馈生成。

**研究设置：** GaussianCity使用BEV点及可见视图；CPU/GPU与渲染设置影响耗时。

**比较设计：** 对齐视角、硬件及密度设置，比较耗时和图像、几何质量。

## Point2Building: Reconstructing buildings from airborne LiDAR point clouds

[Paper](https://doi.org/10.1016/j.isprsjprs.2024.07.012) · 首稿: 2024-03-04 · 首次上线: 2024-07-26 · 发表／会期: 2024-09

点云条件自回归预测顶点和面，结合token级约束、整网格检查及拒绝采样生成建筑多边形网格。

**研究设置：** Point2Building使用柏林、塔林建筑观测，并涉及重训、拒绝采样及网格有效性检查。

**比较设计：** 将拒绝候选及合法性检查成本计入同一生成预算。

## Building-GAN: Graph-Conditioned Architectural Volumetric Design Generation

[Paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf) · 首稿: 2021-04-27 · 发表／会期: 2021-10

用层次功能图和非均匀体素图表示多层建筑，以跨图指针模块在GAN中分配空间功能，兼顾楼层与全楼关系。

**研究设置：** Building-GAN通过跨图指针连接功能图与体素图。

**比较设计：** 固定功能图，在转换后分别评价共享边界、开口及可通行路径。


## 构件、修改与验证

| 研究 | 表征与机制 | 可开展的控制比较 |
| --- | --- | --- |
| [CRAB: Cuboid-based Representation for As-built BIM from Point Clouds](https://doi.org/10.1145/3829340.3842245) | ProposalNet预测墙、门窗等语义长方体，AssemblyNet以关系感知Flow Matching联合调整几何与连接；固定标记控制局部编辑，开口宿主关系用于IFC实例化。 | 固定组件匹配规则，分别比较纯Structured3D和完整CrabSet训练、自动组装和人工粗初始化；连续修改开口后记录宿主保持、墙体厚度和邻接变化。 |
| [ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220) | 智能体结合照片语义、分割掩码和稠密COLMAP测量生成层级模型，再迭代检查与修改。对象层级让附属物删除和构件编辑具有明确目标。 | 沿删除临时设施、移动窗洞、修订立面三步连续修改，保存对象ID与每步渲染；在共同相机和尺度下比较目标变化、相邻构件保持及总耗时。 |
| [From Point Clouds to Engineering Models: Benchmarking Agentic 3D Reconstruction in the Built Environment](https://arxiv.org/abs/2611.28197) | S2Bench让编码智能体测量点云，在CAD/BIM内核中构造带类标构件，再按残差修订。并行团队使用绑定版本的任务和提案，评价同时覆盖表面、语义和工程关系。 | 建筑研究先单列室内与立面子集，再按尺度和构件数量分层；比较测量残差、独立关系检查与团队协作，固定总预算并记录修订冲突。 |
| [AstraLOD3: Zero-shot multimodal agentic reconstruction of LOD3 building models](https://arxiv.org/abs/2609.28061) | 多视图照片、标定相机、过滤后的稀疏SfM点云和自然语言规范共同输入，智能体选择Python与Blender操作生成建筑模型；消融指导、观测模态、配置及运行波动。 | 先为每栋建筑统一尺度与相机，再重复运行模态消融；分列投影一致性、开口位置、物理尺度误差和时间，并记录建筑间波动。 |
| [Point2WSS: Reconstructing LoD2 Buildings from Aerial LiDAR Data using Multimodal Learning and Weighted Straight Skeleton](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026) | 从点云学习数量可变的连续建筑参数，以轮廓、高度和坡度驱动Weighted Straight Skeleton构造屋面与挤出实体。参数表征把规则化几何与学习输出接到一起。 | 按真实测区和屋顶复杂度留出，分别记录轮廓、坡度、高度误差及实体有效率；在固定点数下改变稀疏度与遮挡，检验参数误差向网格和模拟输入的传播。 |
| [Automated conversion of unstructured mesh models to structured parametric CAD models for architectural applications](https://doi.org/10.1016/j.jag.2026.105583) | GCNMOPNet推断合理的CAD建模操作序列，隐式剖面转为直线、圆弧和圆等显式轮廓，再执行实体操作。输出包含可编辑参数与建模历史。 | 固定候选序列预算，比较几何重合、操作合法性与后续修改成功；对窗洞尺寸、屋顶坡度和构件高度进行相同幅度编辑，记录重新构造成功率与局部保持。 |
| [Closing the Loop: Perceptually-Guided Iterative Generation of LoD2.0 3D Building Meshes for Building Digital Cousin development](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) | 在自回归BDC生成器上扩展顶点离散词表，加入潜在图像条件和Building Mesh Quality Index，以反馈组织多轮生成。 | 在相同候选数与轮数下比较一次生成、BMQI筛选和迭代反馈；同时保存相似性、唯一几何数量和独立实体检查，按建筑类型报告收益。 |
| [Towards AI-Generated 3D City Models: Bridging Research and Practice](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026) | 在原测试集与共同独立测区比较BWFormer线框和Point2Building网格；线框经硬平面约束转为实体，用val3dity按ISO19107检查多边形及实体，并同样检查参考真值。 | 同时评价原输出与统一修复后的模型，固定容差并公布有效率分母；将真值有效性、修复时间、体积偏差及模拟可导入率并列。 |
| [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386) | 多智能体将设计意图转为调用建模API的程序，领域规则检查反馈到修订过程；Vectorworks原型支持对话式建模和内部布局生成。 | 固定任务与规则集，比较单智能体、多角色和检查反馈；按楼层、尺寸、材料及开口逐项计分，再连续修改并记录人工干预和保持性。 |
| [Sketch-to-Energy model automation with multimodal LLMs and retrieval-augmented generation](https://doi.org/10.1016/j.enbuild.2026.117387) | 多模态模型清理草图并识别房间功能与尺寸，计算机视觉生成墙窗坐标；RAG从同气候区EnergyPlus案例提取热工参数和运行时刻表，形成可执行模拟输入。 | 将参考/预测几何与参考/检索参数交叉替换，分解负荷误差来源；按源项目和气候留出，并在相同天气和时刻表下比较窗洞编辑后的性能变化。 |


## 表征、观测与可用输出

| 研究 | 机制 | 可开展的比较 |
| --- | --- | --- |
| [PC2Mesh: Reconstruction of building polygonal meshes from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2026.09.022) | 将任意边数多边形编码为统一token序列，由Transformer自回归学习几何与拓扑的联合分布；输出紧凑建筑网格。 | 固定点密度、网格token预算与后处理，比较联合token和顶点—面分阶段生成；同时记录距离、边召回、实体有效率及复杂建筑分组结果。 |
| [Synthetic learning for primitive-based building model reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2025.12.012) | 用10类屋顶图元生成100000个不同尺度建筑，对面内、边和角点分别采样；两个轻量Transformer分别分类图元并估计参数，再迁移到实测点云。 | 同预算比较均匀采样、边角强化与混合噪声；按屋顶组合、密度与传感平台留出，分别评价类别、参数及组合后几何有效性。 |
| [GT-LOD3: LOD3 Semantic 3D Building Reconstruction Benchmark Dataset](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) | 32个LoD3建筑实例配对UAS点云、影像、点标签与人工重建模型，以开口级检测、投影几何和语义完整性组织统一评价。 | 按建筑及地点留出，固定坐标配准和投影规则，联合报告窗门实例F1、表面误差、语义完整率及水密/拓扑有效率。 |
| [SF-Recon: Simplification-Free Lightweight Building Reconstruction via 3D Gaussian Splatting](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) | 法线梯度引导高斯优化，多视图边一致性筛除后，利用深度约束轨迹和Delaunay三角化输出轻量表面。 | 固定影像、相机和面数预算，比较边引导、剪枝及深度约束的组合；绘制几何误差—面数—总耗时曲线并检查闭合性。 |
| [SVI2LoD3: Agent-Driven Reconstruction of LoD3 Façade Openings in Semantic 3D City Models from Volunteered Street View Imagery using Large Language and Visual Models](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026) | 零样本分割、LLM细化与专家程序协同生成窗门，保持CityGML部件层级；FFD平均全局及局部视觉特征余弦距离。 | 在同一掩码下比较分割、语言细化及规则投影，按楼与街景来源留出；联合记录实例精确率/召回、FFD、三维位置误差和CityGML校验。 |
| [Graph-Based Deep Learning for Mesh-Based 3D Building Reconstruction](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026) | 用法线及连通关系分离屋顶，构造一环和二环面邻域；多输入U形网络学习局部特征并定位角点，形成简化建筑表示。 | 固定三角网格与特征，比较一环、二环及跨尺度邻域；扫描三角密度和噪声，联合评价角点召回、屋脊连接与表面距离。 |
| [Robust and Detailed 3D Building Model Generation from Airborne Laser Scanning Point Clouds via Piecewise Affine-Linear Mumford-Shah Segmentation](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026) | 分段仿射Mumford–Shah分割、图割多边形规整及全局屋顶平面估计，把公开LiDAR与地籍轮廓变成细化屋顶；作为几何基线。 | 固定地籍轮廓和点云，比较学习网格、图元拟合与该几何基线；按屋顶复杂度、轮廓误差、接缝和水密性报告。 |
| [A unified framework for 3D building surface reconstruction from fused LiDAR and photogrammetric data](https://link.springer.com/article/10.1007/s12518-026-00748-5) | ICP对齐、缺口提取和Laplacian补充后，先评价点云差异及完整度，再以Marching Cubes构造建筑表面，为学习重建提供观测基线。 | 固定相机及坐标参照，比较单源、直接融合和缺口增强，再接同一网格器；分别测观测覆盖、配准误差、补点偏差及最终表面误差。 |
| [GeoPriorPC: Nadir-view to 3D Point Cloud Reconstruction for buildings via Two-Stage Diffusion Priors](https://elib.dlr.de/227279/) | 第一阶段从天底影像预测倾斜表面法线的潜表示，第二阶段DiPT同时以adaLN-Zero和局部交叉注意力注入先验，连接全局形状与局部空间关系。 | 固定点数与训练预算，比较像素法线、潜法线和单独注意力支路；按屋顶类别、视角与未见地点评价CD、EMD和固定阈值F1。 |
| [Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922) | 生成代理编写概率程序，判别代理编写批量约束检查，来源追踪把失败定位到程序行；编译后的程序按任务书、功能图、空间布局和家具资产逐级采样。 | 固定任务书、随机种子与资产库，比较逐场景代理和复用程序；联合记录有效输入覆盖、门图连通、家具通行、修改保持及开发成本摊销。 |
| [SharpSplat: Edge-Regularized 3D Gaussian Splatting for High Fidelity Urban Building Reconstruction from UAV images](https://arxiv.org/abs/2607.03872) | SAM3建筑掩码与Sobel边形成监督，让渲染RGB梯度对齐建筑边界；在既有3DGS结构上研究外观边界改善。 | 固定相机、分割掩码与迭代数，比较边损失权重及分割误差；同时加测深度、平面和网格误差，研究图像改善如何传递到几何。 |
| [SemLite-GS: Semantic-Selective Parallel Gaussian Splatting for Lightweight Building Reconstruction from UAV Oblique Imagery](https://arxiv.org/abs/2611.19773) | 正射参考图统一建筑身份并传播到斜视影像；并行PGSR仅更新目标高斯、保留上下文遮挡，再用建筑平面指导SDF优化和自适应面分配。 | 固定分辨率、相机与目标数，比较全场景、逐实例和选择性并行；按目标数绘制总时间、显存、边界和表面误差曲线，并计入共享初始化。 |


## 结构恢复、对齐与模型使用

| 研究 | 机制 | 比较设计 |
| --- | --- | --- |
| [3D building wireframe reconstruction via edge point regression](https://doi.org/10.1016/j.jag.2026.105645) | 自监督预训练后，以边点回归预测候选，再回归方向、偏移和长度；点到线及投影约束联合边匹配和NMS，形成结构化屋顶线框。 | 固定点数和标注预算，消融预训练、投影损失及NMS；按密度、缺角和屋顶复杂度分层，同时报告几何误差、连接正确率及内存。 |
| [OccuPoint2Roof: A progressive joint completion and reconstruction framework for 3D building roofs from occluded LiDAR point clouds](https://doi.org/10.1016/j.jfranklin.2026.109128) | 通道注意检测可见角点，Transformer根据全局上下文推断缺失角点，最后用边中点附近的点云支撑连接混合顶点集。 | 在同一完整屋顶上施加匹配遮挡，分别评价可见/缺失角点；改变遮挡形状、点密度及生成预算，联合报告闭合率和错误跨洞连接。 |
| [LCSR: Low-cost surface reconstruction for outdoor monolithic buildings based on Gaussian splatting](https://doi.org/10.1016/j.displa.2026.103478) | 密集高斯保留细节，双重过滤借助初始点云去除周边漂浮体，平面几何约束对齐建筑表面，连接高斯优化与网格提取。 | 固定视图、迭代和网格分辨率，逐项加入密集化、过滤和平面约束；保存内存峰值、总时长、几何F1和细部保持的Pareto曲线。 |
| [2 views to 3D: Spatially aligned structure reconstruction using large generative models](https://doi.org/10.1016/j.autcon.2026.107138) | 图像到triplane Transformer与混合triplane–NeRF渲染相连，通过极线引导的跨视图采样和注意聚合建立空间对应。 | 固定两张输入及相机，扫描基线距离和共同可见率；同时评价新视图质量、表面误差、尺度和完整度，将对齐增益定位到几何及外观。 |
| [Efficient multi-objective dynamic programming for building mesh optimization with 3D lines](https://doi.org/10.1016/j.isprsjprs.2026.02.033) | 沿三维线提取局部子网格，以动态规划联合周长和二面角重三角化；自适应目标权重与概率决策缩减搜索。 | 固定原网格及线约束，交叉消融自适应权重和概率剪枝；比较几何精度、边保持、拓扑有效率及时间，扫描线定位误差。 |
| [CityZen: LOD2 building reconstruction with a point cloud-free model-driven approach](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) | 单目高度估计、屋顶类型分类和模型驱动构造组成流水线；比较DSMNet、HTC-DC-Net和TSE-Net，轮廓限定几何范围，高度及语义驱动三维实例。 | 交叉替换参考/预测高度和屋顶类别，分解三维误差；按城区和建筑类型留出，记录高度误差、屋顶匹配、体积与有效实体率。 |
| [Assessing and fixing LOD2 building models for Urban Energy Digital Twin](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/) | 把网格连接写为图，以边界、邻接和局部几何定位缺陷，执行几何约束的修补，恢复水密和二维流形一致性。 | 保留修复前后模型，在统一容差下记录缺陷、体积、面积与可导入率；使用同一天气和热参数比较模拟变化及修复成本。 |
| [Multi-Source Fusion of Roof Skeletons, LiDAR and Street-View Imagery for Semi-Automated LoD-2 Building Modelling](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/) | 把HEAT屋顶骨架投影到地理坐标，分两阶段融合LiDAR确定屋顶并初始化地面；街景选择、分割和单应变换生成立面纹理。 | 匹配屋顶骨架及LiDAR，对比简单赋高、两阶段融合和地面初始化；分别统计屋顶误差、完整模型率、纹理覆盖及人工修订。 |
| [RoBus: A Multimodal Dataset for Controllable Road Networks and Building Layout Generation](https://www.mdpi.com/2073-431X/15/8/488) | 对齐六通道图像、道路图、带高度建筑及模板文本，支持条件布局生成；将重叠瓦片按空间连通分组后划分数据。 | 固定空间划分和训练预算，比较图像、图及文本条件；分别评价道路连通、建筑有效率、密度/高度分布、控制满足率及多样性。 |
| [LoD2-Former: Multi-Modal Transformer-Based 3D Building Wireframe Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/) | 双流Transformer融合LiDAR高度图与航片特征，再进行二维角点检测、三维提升及边预测；以同栋建筑标识对齐影像、点云及屋面标注。 | 固定训练建筑和标注预算，比较高度图、影像及双流融合；再施加配准偏移与LiDAR稀疏化，记录角点、边、闭合率及跨数据表现。 |
| [RoofVIP Benchmark Dataset: 2D Roof Planar Polygons and Very High-Resolution Digital Orthophotos Pairs for Building Roof Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) | 将高分辨率RGB正射影像与二维屋顶矢量配对，提供预定义训练、验证及测试划分，支持几何感知屋顶解析比较。 | 固定划分和输入分辨率，比较分割与矢量生成；按复杂度报告区域IoU、边界/角点及多边形有效率，再统一赋高评价三维误差传播。 |
| [From Pixels to Polylines: Extracting City-scale Vectorized Roof Structures with Line Segment Detection Networks](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/) | 比较ULSD、HAWP、F-Clip和L-CNN屋顶线段流程，将影像瓦片与GeoJSON标注对齐，并把预测线段转入地理坐标和矢量格式。 | 统一数据划分、像元尺度和后处理，保留线段/交点指标及矢量有效率；分开统计模型预测和拼接清理的增益与耗时。 |


## 几何先验、观测与可执行结构

| 研究 | 机制 | 可开展的比较 |
| --- | --- | --- |
| [Delaunay Canopy: Building Wireframe Reconstruction from Airborne LiDAR Point Clouds via Delaunay Graph](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33) | 面法向生成边二面角，邻边聚合形成顶点角点评分；按曲率缩小角点搜索空间，并以Delaunay最短路径评分调制线段查询。 | 固定点云和模型预算，交叉均匀采样、角点评分、路径先验及图连接；按噪声、密度、内角和复杂屋顶留出，分别评价顶点、边和拓扑。 |
| [Airborne LiDAR Point Cloud Building Reconstruction Based on Planar Optimal Combination and Feature Line Constraints](https://www.mdpi.com/2220-9964/15/2/92) | 自适应超体素与全局图割提取屋顶平面，投影轮廓及高度变化补足竖向结构，再以屋脊和谷线约束候选平面的假设—选择。 | 匹配候选平面数量和求解预算，交叉竖墙推断与特征线约束；同时报告点面拟合、独立几何参照、闭合性、面数和小结构保留。 |
| [Three-dimensional Building Reconstruction from Airborne Lidar and Optical Imagery with Optimized Energy Weighting](https://doi.org/10.14358/PERS.25-00218R3) | 区域生长和迭代投票改进平面分割，人工影像角点回投到物方以推断立面；二进制线性规划选择闭合多面体，贝叶斯优化调节能量项权重。 | 固定点密度、影像和人工角点数量，比较固定权重与贝叶斯调权；按建筑形状及遮挡留出，以几何误差、闭合性、复杂度和标注时间评价。 |
| [Region-aware neural radiance fields for three-dimensional building reconstruction and facade detail preservation](https://www.sciencedirect.com/science/article/pii/S2666165926001778) | 三维空间注意场提高复杂纹理区域采样，学习SDF提取网格并单独合成纹理；区域引导的局部细化保留关键立面几何。 | 固定视点、采样总数与训练预算，交叉区域采样、SDF解耦和局部细化；同时报告全局表面、关键区域细节与纹理指标。 |
| [An integrated damage-fidelity and geometry-enhancing Gaussian Splatting framework for post-earthquake building reconstruction](https://www.sciencedirect.com/science/article/pii/S2352710226017985) | SfM粗几何初始化后，用曲率与边界变化率驱动增密，分层颜色聚类及门控残差/视角注意融合缺陷信息；联合光度、感知和几何损失优化。 | 固定高斯数量、图像与优化轮数，对增密、颜色初始化和视角融合做消融；按裂缝宽度、遮挡与视点数量分层评价。 |
| [Pano2Cloud: enhancing street-view based point cloud by a dual-layer deep matching for 3D building façade reconstruction](https://doi.org/10.1080/13658816.2026.2682959) | 第一层按语义—空间聚类匹配相邻街景的注意框，第二层以注意约束的深度匹配连接特征点；轮廓驱动的点云增强改善立面完整性。 | 固定全景图数量与位姿条件，交叉框级匹配、点级匹配和轮廓增强；按基线、重复纹理及遮挡留出，报告米制几何与两种完整率。 |
| [Efficient UAV trajectory optimization for fine-detailed 3D building reconstruction](https://www.sciencedirect.com/science/article/pii/S0926580526000166) | 前端按可重建性安排观测路径，中间阶段转成空间导航约束，后端通过最优控制生成满足动力学与安全约束的连续轨迹。 | 固定重建器与允许飞行区域，匹配视图预算比较几何路径和动力学可执行轨迹；将覆盖、重建误差、距离、时间和转弯代价联合评价。 |
| [Building New York City with Agents](https://arxiv.org/abs/2612.07444) | 地图、街景、航拍和网页事实形成粗结构规格，代理用分层SDK编写立面、构件与形状，经几何和视觉检查修改；强模型运行中的重复结构合并为可调用技能，供低成本代理复用。 | 固定建筑证据和代理预算，比较基础SDK、强模型示范与技能库；按完整建筑和构件家族留出，评价几何一致性、关节有效性、技能复用与生成成本。 |
