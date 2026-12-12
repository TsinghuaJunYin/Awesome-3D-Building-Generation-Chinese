# 数据、任务与评价单位

| 资源/原始出处 | 原文规模与用途 | 应独立核查 |
| --- | --- | --- |
| [MansionWorld](https://huggingface.co/datasets/superbigsaw/MansionWorld) | 卡片1000楼、2–10层、10000+房间 | 模板ID/变体分组；HF viewer7573行不等独立建筑数；外部AI2-THOR资产另备 |

Chamfer距离与F-score反映采样几何差异，依赖尺度、点密度和阈值；纹理图像指标不代替实体有效性。参数误差、网格合法性、建筑连通、局部修改保持率与物理模拟误差分别报告。

## 结构化生成与观测条件

| 数据/来源 | 规模与任务 | 比较条件 |
| --- | --- | --- |
| [Building-GAN](https://arxiv.org/abs/2104.13316) | 120000个参数化商业体量；功能图与体素图 | 合成规则、功能比例与允许设计体积；共享墙面的连接指标不代替实际开口路径 |
| [ProxyBuild](https://arxiv.org/abs/2609.23386) | 1000建筑、12角色，126K面槽与168K边槽 | 分面粒度、角色识别与装配碰撞分开；外部壳体来源为3DBAG及BuildAnyPoint |
| [CityLift-5K](https://arxiv.org/abs/2610.32728) | 4997合成场景，4497/250/250训练/验证/测试 | 测试场景和建筑资产均与训练隔离；外部场景经网格渲染输入，仍需真实相机/分割误差测试 |
| [BuildingWorld-Image](https://arxiv.org/abs/2611.23187) | 划分前1011196对、18城，测试2000建筑 | 未见城市与训练城市留出区域混合，宜分层报告；四种观测条件分别比较 |

CityLift的F@1/F@2按网格单元阈值，Any2Building在BuildingWorld-Image上的表面F-score阈值为归一化0.02，CD和EMD另有×1000缩放。统一坐标、采样和阈值后再跨方法比较。点云补全分数、最终低多边形表面分数和纹理指标分别报告。

## 从体量标签到性能接口

| 工作 | 输入与评价对象 | 推荐的独立检查 |
| --- | --- | --- |
| [Building-Diffusion](https://openaccess.thecvf.com/content/CVPR2026W/CV4AEC/html/Sehaba_Building-Diffusion_Graph_Discrete_Diffusion_Model_For_Architectural_Volumetric_Design_Generation_CVPRW_2026_paper.html) | Building-GAN数据、固定图上的类别去噪 | 计算图、生成的功能区域及可通行空间分别构图 |
| [Masked GS–BEM](https://doi.org/10.1016/j.jobe.2026.115418) | 多视图目标点云、几何特征与两案例能耗 | 点云尺度、窗墙比/层高、规范推定参数和实测能耗各自的误差 |
| [区域形态基因优化](https://doi.org/10.1016/j.apenergy.2026.128294) | 1km²、16个250m格、20指标代理 | 指标边缘/联合分布、显式几何实现和独立性能重算 |

## 三维街区检索与可模拟外壳

| 原始来源 | 任务与数据 | 评价重点 |
| --- | --- | --- |
| [SOM双向街区映射](https://doi.org/10.1016/j.scs.2025.106441) | 纽约OSM三维街区、形态指标编码与先例检索 | 模型库覆盖、指标残差与重复检索；跨城需重新检查指标 |
| [UAV矢量建模](https://doi.org/10.1016/j.scs.2023.105169) | UAV/GCS/GIS转SketchUp建筑及开口 | 尺寸与开口误差不等能耗误差 |
| [GaussianPro到CFD](https://doi.org/10.1016/j.scs.2025.106237) | UAV点云、几何清理及城市风模拟 | 分别评价观测条件、网格质量与物理量 |
| [GEMA](https://doi.org/10.1016/j.autcon.2026.106981) | 住宅外壳、视频分辨率/增密实验；三座独栋参考模型模拟对照 | 渲染/平面分数、封闭性、修复量、转换失败、模拟偏差；其他住宅无对应真值展示不当精度验证 |

## 线框、网格与卫星场景

| 资源 | 原研究用途 | 对照条件 |
| --- | --- | --- |
| [MunichWF](https://huggingface.co/datasets/zyl111/MunichWF) | 267K线框，262K训练/5K测试；BuildingGPT使用PSF偏好对 | 同一建筑与衍生数据隔离；几何指标偏好与建筑师判断分开 |
| [Building-PCC](https://github.com/tudelft3d/Building-PCC-Building-Point-Cloud-Completion-Benchmarks) | BuildAnyPoint的观测与LoD2基础 | ALS实测与模拟SfM/Sparse分开；补全误差与网格合法性分开 |
| [Sat3DGen附加资源](https://huggingface.co/datasets/qian43/VIGOR_SAT3DGEN_add_skymask_DSM_satdepth) | VIGOR天空掩码、DSM/深度资源 | 完整VIGOR另备；DSM高度误差不等建筑构件/能耗准确度 |

## 程序规则与城市装配

| 原始出处 | 原任务 | 应独立报告 |
| --- | --- | --- |
| [Ready2Sim](https://doi.org/10.1145/3770855.3819045) | 顶视图到UAR/DSL程序；作者摘要110栋/11类形态 | 编译、表示范围、网格与实际求解成功率 |
| [Proc-GS](https://arxiv.org/abs/2412.07660) | MatrixBuilding17栋及真实场景多视图资产提取 | 人工规则标注、共享资产泄漏、组合能力与物理实体有效性 |
| [MajutsuCity](https://arxiv.org/abs/2511.20415) | 语义布局/高度、建筑资产及PBR环境装配 | 视觉评分、全局尺度、冲突与功能分开 |
| [GREO](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html) | Building3D Entry-level与Tallinn边候选训练 | 基础重建器、提案数、训练预算与推理开销 |

## 关键前序的比较条件

| 原始来源 | 原任务 | 比较时保留的条件 |
| --- | --- | --- |
| [Point2Building](https://doi.org/10.1016/j.isprsjprs.2024.07.012) | 单栋点云到顶点/面序列 | 采样与拒绝预算、分栋成本、水密/流形检查；柏林/塔林分别重训练 |
| [CityDreamer](https://arxiv.org/abs/2309.00610) | 实例/背景神经场组合城市 | BEV高度表达、凹体结构限制与逐栋生成成本 |
| [GaussianCity](https://arxiv.org/abs/2406.06526) | 可见BEV点到高斯城市 | 固定相机覆盖、CPU/GPU挤出路径、生成与渲染耗时；单帧成本与全城驻留分开 |

## 城市语义与性能设计的相邻资源

- [CityGML 3.0行人可达性ADE，Cities2026](https://www.sciencedirect.com/science/article/pii/S0264275126005342)：连接物理、法律与监管条件的城市语义模式，可用于定义生成场景的可达性字段。
- [Urban Form and Climate，SCS2026](https://doi.org/10.1016/j.scs.2026.108092)：从道路、地块、功能到体量的分层参数化工作流，为学习型城市生成提供显式规则和环境评价的对照。
- [城市空间布局的领域知识编码，SCS2026](https://doi.org/10.1016/j.scs.2026.107592)：面向空间布局与领域知识，阅读时区分语义布局和三维建筑资产。
- [Facade-3DGS，JBE2026](https://doi.org/10.1016/j.jobe.2026.117254)：输出立面正射影像，可用于立面信息提取与重建输入。
- [VGGT建筑重建与损伤检测，JBE2026](https://doi.org/10.1016/j.jobe.2026.116066)：既有建筑多视图重建和损伤识别案例，可参考观测条件与结构检测评价。

这些资源分别服务语义表示、参数设计、二维立面与结构检测，适合与建筑生成的输出表示和用途逐项对应。

## 结构设计、窗景与观测规划的相邻对照

- [AutoStruct](https://doi.org/10.1016/j.aei.2025.103900)：条件对抗学习与后处理生成二维剪力墙布局，可作为结构协同的平面层接口。
- [ViewOpt](https://doi.org/10.1016/j.buildenv.2026.114538)：调整窗位置/尺寸以优化可见自然元素，并比较规则、贝叶斯和DRL优化；窗景代理与实际体验评价分开。
- [UAV重建轨迹协同优化](https://doi.org/10.1016/j.autcon.2026.106775)：联系摄影测量条件与飞行动力学，提供重建数据采集的成本对照。
- [ArchiLense](https://doi.org/10.1007/978-981-92-0615-5_1)与[ArchiExplain](https://doi.org/10.3390/buildings16122394)：分别面向风格识别和图像解释，可与形体相似评价共同讨论视觉语义；输出仍为图像理解信号。

## 几何接口的历史阅读

- [CityBES自动城市能耗模型，Applied Energy2017](https://doi.org/10.1016/j.apenergy.2017.07.128)：由城市记录与GIS构造模拟模型，为生成形态进入性能分析提供数据与假设管理的对照。
- [BIM到BEM综述，Applied Energy2019](https://doi.org/10.1016/j.apenergy.2019.01.032)：梳理IFC、gbXML、Modelica等信息基础设施，区分几何翻译与热工/运行数据补全。
- [典型街区体量生成，SCS2022](https://doi.org/10.1016/j.scs.2022.104267)：以调查聚类和模块单元构造建筑存量原型，用于形态因素的全局敏感性分析。

[IFC对象空间推理，ISARC2026](https://doi.org/10.22260/ISARC2026/0190)将保留坐标的潜表示用于门洞/楼板等空间交互分类，可与IFC构件插值研究比较表示用途；空间关系分类与新形体生成分别评价。

## 输入信息与评价单位

| 比较任务 | 应保留的信息条件 | 独立评价单位 |
| --- | --- | --- |
| [无界补全](https://doi.org/10.1016/j.autcon.2026.107052) | 部分输入的归一化边界，不能使用未知完整对象边界 | 完整对象及真实遮挡事件 |
| [尺寸图纸到BIM](https://doi.org/10.1016/j.autcon.2026.107204) | 尺寸标注的可用性、错误与冲突 | 整张图纸、建筑及标注来源 |
| [Scan-to-IFC精化](https://doi.org/10.1016/j.engappai.2025.112915) | 点密度、噪声、体素与房间类型 | 完整房间及构件实例 |
| [地域建筑重建](https://arxiv.org/abs/2610.22514) | 地域、建筑类型、视点数、场景规模与背景 | 整个地标/建筑，图像组不拆作独立建筑 |
| [基元与多面体](https://doi.org/10.1016/j.isprsjprs.2024.09.031) | 平面检测、候选生成与高度源 | 候选召回、选择准确性及最终实体分别评价 |
| [BIM转BEM质量](https://doi.org/10.1016/j.jobe.2026.115667) | 热区定义、空间边界及修复预算 | 几何错误、转换与求解结果分别报告 |

## 2026几何与物理接口的评价组合

| 任务 | 观测或表示 | 推荐保留的分项 |
| --- | --- | --- |
| [空中—街景重建](https://github.com/wangm-buaa/Urban-GS) | 覆盖与尺度不均衡的多视图 | 空中/街面分别评价，记录场景分区、存储和几何误差 |
| [建筑对称检测](https://hanyuc.com/archsym/) | 地标图像、预测几何与相对距离图 | 以整个地标留出；方向、平面定位与绝对尺度分开 |
| [光度一致重建](https://arxiv.org/abs/2605.16925) | LDR图像与逐视图曝光 | 曝光归一化、相对辐射和绝对照度分别检查 |
| [房间边界到负荷模型](https://doi.org/10.1016/j.enbuild.2026.118264) | BIM房间底面与归属信息 | 热区/表面数、严重错误、求解时间与负荷一致性 |
| [建筑遗产多表示关联](https://doi.org/10.1016/j.aei.2026.105042) | HBIM、智能点云与3DGS | 对象身份、语义覆盖、坐标参照和关联追溯 |

[Inverse Procedural Modeling of 3D Models for Virtual Worlds](https://doi.org/10.1145/2897826.2927323)为SIGGRAPH2016课程，可与规则程序经典一同阅读；课程资料不作为独立研究算法参与性能排名。

## 结构化研究协议

[JSON](../data/study-protocols.json) · [CSV](../data/study-protocols.csv)

按任务、输入输出、规模单位、来源标注、划分、泛化、泄漏、指标、基线、预算、版本、入口及许可组织；建筑、场景、房间、视图与候选方案分别计量。协议组对应研究设置，未知数值保留为空。


## 建筑几何与工程评价协议

场景、建筑、构件、运行和候选数量各有单位。混合领域基准保留建筑子集，论文、数据与软件权限分别组织。

| 研究 | 任务与参照 | 规模单位 | 指标 |
| --- | --- | --- | --- |
| [CRAB: Cuboid-based Representation for As-built BIM from Point Clouds](https://doi.org/10.1145/3829340.3842245) | 点云到可编辑体积构件与IFC; Structured3D衍生与程序扫描，真实扫描用于泛化 | 6500 scenes; 3000 Structured3D_training_scenes; 3000 procedural_training_scenes; 250 validation_scenes; 250 test_scenes | Match-F1; CL-Offset (cm); T-MAE (cm); T-Acc@3cm; opening H-MAE (cm) |
| [ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220) | 照片到层级建筑几何模型; 建筑照片与重建几何 |  | 2D IoU; pc-Dist (display ×1000); time; tokens |
| [From Point Clouds to Engineering Models: Benchmarking Agentic 3D Reconstruction in the Built Environment](https://arxiv.org/abs/2611.28197) | 扫描到工程构件模型的多轴评价; 公共与专有真实扫描，建筑子集单列 | 128 real_scenes; 73 interiors; 34 bridges; 10 tunnels; 7 facades; 4 heritage_scenes; 1028 reconstructions | R5 (5cm); mIoU; surface F1; ECR; time; cost |
| [AstraLOD3: Zero-shot multimodal agentic reconstruction of LOD3 building models](https://arxiv.org/abs/2609.28061) | 多视图与SfM条件下的LOD3重建; 多建筑摄影重建 | 24 benchmark_buildings; 35 total_runs | FRDS; symmetric squared Chamfer; IMF; time |
| [Point2WSS: Reconstructing LoD2 Buildings from Aerial LiDAR Data using Multimodal Learning and Weighted Straight Skeleton](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026) | 机载点云到参数化LoD2屋顶; 程序合成监督与HD LiDAR自监督 | 2048 input_points; 500000 additional_dVAE_clouds | Parameter errors; mesh reconstruction; validity |
| [Automated conversion of unstructured mesh models to structured parametric CAD models for architectural applications](https://doi.org/10.1016/j.jag.2026.105583) | 建筑网格到参数CAD操作序列; Fusion360与Rotterdam | 10 candidate_budget_level_1; 20 candidate_budget_level_2; 100 candidate_budget_level_3 | IoU; exact recovery; operation sequence success |
| [Closing the Loop: Perceptually-Guided Iterative Generation of LoD2.0 3D Building Meshes for Building Digital Cousin development](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) | 感知反馈下的LoD2建筑网格迭代生成; PLATEAU建筑 |  | BMQI; geometric proximity |
| [Towards AI-Generated 3D City Models: Bridging Research and Practice](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026) | 学习重建建筑的标准实体有效性评价; 原方法数据及ISPRS Vaihingen | 2 learning_methods | ISO19107 polygon/solid validity; val3dity; compute cost |
| [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386) | 自然语言到可编辑BIM构件; 领域工具与规则、专家评价 | 25 test_prompts; 3 LLM_variants; 75 expert_evaluated_IFC_models; 4 human_experts | Prompt adherence; design evaluation; rule checks |
| [Sketch-to-Energy model automation with multimodal LLMs and retrieval-augmented generation](https://doi.org/10.1016/j.enbuild.2026.117387) | 草图几何与检索参数到EnergyPlus; 早期建筑草图与EnergyPlus模型库 | 4 test_cases; 3 ASHRAE_climates | Wall-length error (m); room-function accuracy; hourly-load R²; modeling time |


## 几何、语义与生成协议

| 研究 | 样本与单位 | 输出 | 指标 |
| --- | --- | --- | --- |
| [PC2Mesh: Reconstruction of building polygonal meshes from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2026.09.022) | 28415 reported_building_instances; 25574 training_instances; 2841 test_instances | 多边形网格token序列 | MDE;HD;CD;edge precision;edge recall;solid validity |
| [Synthetic learning for primitive-based building model reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2025.12.012) | 100000 synthetic_buildings; 10 roof_primitive_classes; 6 measured_evaluation_datasets | 图元类别和参数化建筑 | Primitive classification;parameter error/point ground spacing;reconstruction validity |
| [GT-LOD3: LOD3 Semantic 3D Building Reconstruction Benchmark Dataset](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) | 32 ground_truth_building_instances; 2 countries; 2 subsets; 6 illustrated_evaluation_facades | LoD3语义建筑与开口投影 | Opening precision;recall;F1;projected geometry;semantic completeness;solid validity |
| [SF-Recon: Simplification-Free Lightweight Building Reconstruction via 3D Gaussian Splatting](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) |  | 结构化高斯、深度轨迹与轻量网格 | Geometric error;face count;vertex count;reconstruction time;closedness |
| [SVI2LoD3: Agent-Driven Reconstruction of LoD3 Façade Openings in Semantic 3D City Models from Volunteered Street View Imagery using Large Language and Visual Models](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026) |  | 窗门几何、语义层级与CityGML | mIoU;FRDS;FFD;opening precision/recall;CityGML validation |
| [Graph-Based Deep Learning for Mesh-Based 3D Building Reconstruction](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026) | 2 face_neighborhood_rings | 角点及简化建筑形体 | Corner localization;roof connectivity;surface error;mesh complexity |
| [Robust and Detailed 3D Building Model Generation from Airborne Laser Scanning Point Clouds via Piecewise Affine-Linear Mumford-Shah Segmentation](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-285-2026) | 109 Munster_evaluation_buildings; 3 global_parameters | 规整屋顶平面及多边形 | Planimetric RMSE;point-to-surface RMSE;seam continuity;watertightness |
| [A unified framework for 3D building surface reconstruction from fused LiDAR and photogrammetric data](https://link.springer.com/article/10.1007/s12518-026-00748-5) | 3 sensor_source_types | 增强点云与LoD2表面 | Completeness;M3C2 distance mean/SD;surface continuity |
| [GeoPriorPC: Nadir-view to 3D Point Cloud Reconstruction for buildings via Two-Stage Diffusion Priors](https://elib.dlr.de/227279/) | 2 diffusion_stages | 三维建筑点云 | CD;EMD;fixed-threshold F1;conditioning ablation |
| [Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922) | 1000 matched_brief_homes; 1000 separate_RPLAN_inputs; 859 RPLAN_returned_layouts; 732 RPLAN_valid_layouts | 住宅几何、家具、资产及约束检查 | Validity/returned;validity/all inputs;door graph;area;blocked passage;sample time;development cost |
| [SharpSplat: Edge-Regularized 3D Gaussian Splatting for High Fidelity Urban Building Reconstruction from UAV images](https://arxiv.org/abs/2607.03872) | 3 evaluation_scenes; 7000 short_training_iterations; 15000 long_training_iterations | 渲染图像与高斯场 | PSNR;SSIM;LPIPS;edge appearance;additional geometry checks proposed |
| [SemLite-GS: Semantic-Selective Parallel Gaussian Splatting for Lightweight Building Reconstruction from UAV Oblique Imagery](https://arxiv.org/abs/2611.19773) | 6 evaluation_scenes; 135 target_building_instances; 1 GPUs | 目标建筑高斯及轻量网格 | Surface distance;mesh complexity;instance selectivity;total time;GPU memory |


## 屋顶、网格与城市布局协议

| 研究 | 样本与单位 | 输出 | 指标 |
| --- | --- | --- | --- |
| [3D building wireframe reconstruction via edge point regression](https://doi.org/10.1016/j.jag.2026.105645) | 3 evaluation_datasets | 参数化边及屋顶线框 | Corner precision/recall/F1;edge precision/recall/F1;geometric error |
| [OccuPoint2Roof: A progressive joint completion and reconstruction framework for 3D building roofs from occluded LiDAR point clouds](https://doi.org/10.1016/j.jfranklin.2026.109128) | 3 progressive_modules | 可见与补全角点、屋顶边 | Vertex F1;edge F1;closure;false connections |
| [LCSR: Low-cost surface reconstruction for outdoor monolithic buildings based on Gaussian splatting](https://doi.org/10.1016/j.displa.2026.103478) | 3 main_components | 过滤高斯及建筑网格 | CPU peak memory;geometry accuracy;detail retention;time |
| [2 views to 3D: Spatially aligned structure reconstruction using large generative models](https://doi.org/10.1016/j.autcon.2026.107138) | 2 input_views; 2 evaluation_datasets | triplane场、渲染及结构 | Novel-view quality;surface error;completeness;alignment |
| [Efficient multi-objective dynamic programming for building mesh optimization with 3D lines](https://doi.org/10.1016/j.isprsjprs.2026.02.033) | 4 synthetic_datasets; 2 urban_scenes; 5 selected_complex_buildings | 局部重三角化网格 | Geometry error;edge retention;local topology;runtime |
| [CityZen: LOD2 building reconstruction with a point cloud-free model-driven approach](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) | 3 height_estimators | 高度、屋顶类型与LoD2模型 | Height error;roof-type accuracy;volume;solid validity |
| [Assessing and fixing LOD2 building models for Urban Energy Digital Twin](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/) |  | 拓扑修复的建筑模型 | Watertightness;2-manifold consistency;geometry change;simulation import |
| [Multi-Source Fusion of Roof Skeletons, LiDAR and Street-View Imagery for Semi-Automated LoD-2 Building Modelling](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/) | 1000 evaluated_buildings | 带立面纹理的LoD2建筑 | Roof-surface RMSE;completeness;texture coverage |
| [RoBus: A Multimodal Dataset for Controllable Road Networks and Building Layout Generation](https://www.mdpi.com/2073-431X/15/8/488) | 72400 reported_paired_samples; 256 tile_pixels_per_side; 5 raster_resolution_m; 20 tile_overlap_percent | 道路网络与带高度建筑布局 | FID;validity;diversity;density/height Wasserstein distance |
| [LoD2-Former: Multi-Modal Transformer-Based 3D Building Wireframe Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/) | 2 curated_datasets | 三维角点、边与LoD2线框 | Corner/edge precision/recall/F1;closure;cross-dataset transfer |
| [RoofVIP Benchmark Dataset: 2D Roof Planar Polygons and Very High-Resolution Digital Orthophotos Pairs for Building Roof Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/207/2026/) |  | 屋顶多边形或结构解析 | Region IoU;boundary/corner accuracy;polygon validity |
| [From Pixels to Polylines: Extracting City-scale Vectorized Roof Structures with Line Segment Detection Networks](https://isprs-annals.copernicus.org/articles/XI-2-2026/439/2026/) | 4 line_detection_workflows | 地理配准屋顶折线 | Segment/junction accuracy;vector validity;processing time |


## 重建与采集协议

平面、角点、建筑、城市与层级各有单位；点面拟合、独立几何、立面覆盖和轮廓完整率各自保留参照。

| 研究 | 规模单位 | 指标 |
| --- | --- | --- |
| [Delaunay Canopy: Building Wireframe Reconstruction from Airborne LiDAR Point Clouds via Delaunay Graph](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33) | 500 illustrated_sampling_candidates_before; 150 illustrated_sampling_candidates_after | Corner/edge precision,recall,F1;wireframe geometry;topology;compute |
| [Airborne LiDAR Point Cloud Building Reconstruction Based on Planar Optimal Combination and Feature Line Constraints](https://www.mdpi.com/2220-9964/15/2/92) | 3 evaluation_dataset_families | Plane completeness/correctness/quality;point-to-model RMSE;closure;face count |
| [Three-dimensional Building Reconstruction from Airborne Lidar and Optical Imagery with Optimized Energy Weighting](https://doi.org/10.14358/PERS.25-00218R3) | 2 city_benchmark_families | Geometric accuracy;model simplicity;watertightness;annotation cost;optimization cost |
| [Region-aware neural radiance fields for three-dimensional building reconstruction and facade detail preservation](https://www.sciencedirect.com/science/article/pii/S2666165926001778) |  | ROI image fidelity;local geometry;surface error;mesh regularity;training cost |
| [An integrated damage-fidelity and geometry-enhancing Gaussian Splatting framework for post-earthquake building reconstruction](https://www.sciencedirect.com/science/article/pii/S2352710226017985) | 2 real_damaged_masonry_building_cases | PSNR;SSIM;LPIPS;geometry;defect-region fidelity;view-budget sensitivity |
| [Pano2Cloud: enhancing street-view based point cloud by a dual-layer deep matching for 3D building façade reconstruction](https://doi.org/10.1080/13658816.2026.2682959) |  | Cloud-to-cloud distance;FRC;contour completeness;registration cost |
| [Efficient UAV trajectory optimization for fine-detailed 3D building reconstruction](https://www.sciencedirect.com/science/article/pii/S0926580526000166) | 3 planning_stages | Reconstruction quality;coverage;flight distance;duration;dynamic feasibility |
| [Building New York City with Agents](https://arxiv.org/abs/2612.07444) | 6 hierarchy_levels | Geometric/visual verification;articulation validity;program execution;skill transfer;cost |


## 表征、观测与输出的评价单位

以下比较分别计量图像、点云、标注和模型调用预算，将平面检测、三维几何、拓扑、程序执行与纹理作为不同评价阶段。比较列描述可开展的研究设计。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [Outdoor thermal comfort-guided automatic generation of 3D urban building layouts: A Classifier-free conditional diffusion model](https://doi.org/10.1016/j.buildenv.2026.115368) | 布局通道、形态条件及模拟反馈 → 布局条件保持、形态多样性与模拟UTCI | 3 cities; 8 test cases | Layout validity; UTCI distribution; diversity | 三城数据与八个测试案例构成概念验证。比较可固定气候、求解器和采样预算，分别改变模拟筛选、样本回灌与CFG强度，联合报告布局有效性、UTCI分布和多样性。 |
| [From roof structure to 3D building models: A RoofStructNet-Based framework for roof extraction towards multi-level 3D reconstruction](https://doi.org/10.1016/j.eswa.2026.133391) | 屋顶影像与DSM高程 → 屋顶节点线图及LoD1/LoD2建筑模型 |  | Node/line detection; roof topology; height error; closure | 屋顶节点、线及图合并属于平面结构层，DSM赋高形成LoD1/LoD2模型。比较可逐段报告节点与线检测、屋顶拓扑、高度误差和闭合面质量，并固定DSM版本。 |
| [Automatic scan-to-BIM framework for building structures with incomplete point cloud data](https://doi.org/10.1016/j.autcon.2026.107161) | 不完整钢筋混凝土框架点云 → 梁柱几何与结构BIM |  | Member detection; section/axis error; connectivity; missingness | 受控钢筋混凝土框架实验构成明确的评价场景。比较可分开改变缺失位置、遮挡比例和点密度，分别记录梁柱检出、截面尺寸、轴线与连接关系，并增加实楼外部测试。 |
| [Automated dimension-aware BIM reconstruction from annotated floorplans through optimization-based text–geometry matching](https://doi.org/10.1016/j.autcon.2026.107204) | 平面图像与局部尺寸文本 → 尺寸感知建筑几何 |  | Text/geometry matching; dimensional error; BIM geometry | 输入图纸包含部分可用尺寸标注，文字—几何匹配为绝对尺度提供观测依据。比较可固定标注预算，分别评价文字识别、匹配正确率、尺寸误差和最终BIM几何。 |
| [A multi-task network for building massing reconstruction based on a single image in early-stage design](https://doi.org/10.1016/j.aei.2026.105054) | 单幅建筑概念图像 → 体量、开口与Revit参数模型 |  | AP50; semantic accuracy; boundary/scale error; BIM geometry | 单图体量和开口识别分别采用实例与语义指标。比较可将AP50、边界误差、尺度恢复与Revit几何对应起来，并按可见面、遮挡面和开口类型分组。 |
| [Adapting occlusion completion methods for scan-to-BIM automation](https://doi.org/10.1016/j.autcon.2026.107052) | 局部建筑点云与归一化包围盒 → 补全点云、对象边界与点置信度 |  | EMD; Chamfer distance; extent error; confidence; connectivity | 归一化只使用部分观测，完整对象范围由模型推断。比较可固定点数与遮挡模式，联合报告EMD/CD、范围估计、置信度和几何连接，保留各步骤可见的信息。 |
| [Interpretable multimodal generative design of three-dimensional urban hub morphology for resilient and sustainable planning](https://doi.org/10.1016/j.scs.2026.107497) | 可达性、房价及人口活动条件 → 枢纽二维形态及三维体量 | 6 hub categories | Condition agreement; 2D morphology; 3D error; city transfer | 广州六类城市枢纽提供条件生成案例。单变量扰动用于分析模型响应；比较可分开记录条件符合度、二维形态、三维重建误差和跨城迁移，再以独立城市数据检验稳定性。 |
| [Ready to Sim? Inverse Parametric Building Modeling via Universal Anchor Representation for Urban Simulation](https://doi.org/10.1145/3770855.3819045) | 建筑观测及层级参数锚点 → 形态匹配、程序编译与参数编辑 |  | Compilation; connectivity; edit preservation; simulation-input completeness | 顶视影像与限定参数化表示构成输入条件。比较可依次检验锚点约束、程序编译、几何连接、编辑后保持性和模拟器输入完整度，分别记录人工提示与渲染反馈预算。 |
| [LLM-enabled multi-agent framework for automated Scan-to-BIM and Scan-to-Graph reconstruction](https://doi.org/10.1016/j.autcon.2026.107003) | 观测点云、用户查询与重建工具 → IFC模型及语义关系图 | 3 observation modalities | Room-area error; component geometry; IFC semantics; graph connectivity | 三种观测模态分别组织评价，墙—墙与墙—板连接单列。比较可固定工具、模型调用和人工预算，分开记录房间面积偏差、构件几何、IFC语义、关系图及验证修复的贡献。 |
| [Automated BIM generation from inconsistent multi-view raster architectural drawings with missing dimensions](https://doi.org/10.1016/j.autcon.2026.106971) | 存在不一致的多视图栅格图纸及尺度锚点 → 跨视图对象对应与建筑模型 |  | Correspondence F1; scale error; component/building geometry | 对象匹配F1属于多视图对应阶段。比较可固定可用视图、尺度锚点与人工输入，逐项改变方向、投影和缺失尺寸，再将对应错误传递到整楼几何与构件评价。 |
| [MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) | 语言设计条件与城市规划约束 → 布局、高度、建筑资产和装配城市场景 | 4 generation stages | Style/condition agreement; scale consistency; edit/assembly validity; calls | 四阶段规划、布局、资产与装配分别记录条件和输出。比较可沿城市到单楼检查风格符合、楼层视觉尺度、对象编辑和装配连接，并统计矛盾传播及模型调用成本。 |
| [MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) | 自然语言建筑要求及模拟器资产 → 垂直核心对齐布局、建筑构件/物体与跨层任务场景 |  | Vertical alignment; reachability; task success; geometric connectivity | 评价分别覆盖多层布局、竖向对齐、导航和长时域任务。比较可对齐门洞、楼梯及场景切换机制，联合检查连续几何、任务成功与可达性，并为工程用途增设专门协议。 |
| [Edges Compete for Trust: Group Relative Edge Optimization for Building Reconstruction from Point Clouds](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Edges_Compete_for_Trust_Group_Relative_Edge_Optimization_for_Building_CVPR_2026_paper.html) | 建筑点云与候选边 → 密集边监督与几何对齐 |  | Corner/edge metrics; wireframe topology; surface validity; compute | 训练策略依托基础重建器的边候选空间。比较可固定候选、训练数据与计算预算，分解几何奖励、组内归一化和熵正则，再分别评价边角、线框拓扑及后续曲面构造。 |
| [BuildingGPT: Auto-Regressive Building Wireframe Reconstruction Model with Reinforcement Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html) | 建筑点云及层级线框序列 → 角点、边与线框拓扑 |  | Edit distance; corner/edge F1; topology; enclosure closure | 偏好对由PSF几何评分构造，层级序列与后训练分别评价。比较可固定点云、候选和偏好预算，分开记录编辑距离、角点/边F1、拓扑及闭合围护结果。 |
| [BuildAnyPoint: 3D Building Structured Abstraction from Diverse Point Clouds](https://openaccess.thecvf.com/content/CVPR2026/html/Hua_BuildAnyPoint_3D_Building_Structured_Abstraction_from_Diverse_Point_Clouds_CVPR_2026_paper.html) | ALS及模拟SfM/Sparse条件下的建筑点观测 → 点云恢复、紧凑网格与结构抽象 |  | Completion distance; face count; mesh validity; input-domain transfer | 补全阶段与自回归网格阶段分别组织评价。比较可固定稀疏率、采样分布和噪声，区分模拟SfM与真实观测，再联报补全距离、面片数量、网格有效性和复杂屋顶表现。 |
| [BIMVLM: A vision-language model for iterative generation of component BIM models](https://doi.org/10.1016/j.eswa.2026.131765) | 语言描述和构件多视图图像 → 建模动作、代码及构件BIM |  | Execution; parameter error; component semantics; iterations; assembly | 任务单位为建筑构件，语言、多视图和执行反馈分别计入输入预算。比较可固定动作API，联合报告代码执行、参数误差、构件语义和迭代次数，再检查构件装配关系。 |
| [BWFNet: 3D building reconstruction via building wireframe from single off-nadir image with semi-weak supervision](https://doi.org/10.1016/j.eswa.2025.131047) | 建筑观测、关键点先验、完整及弱标注 → 屋顶/足迹关键点、线框与单幅三维重建 | 3 footprint points; 4 roof points | Keypoint/wireframe error; label cost; occlusion; roof complexity | 线框表示含三个足迹点与四个屋顶点，3%完整标签与其余弱标签分别计入标注预算。比较可固定总标注成本，检查遮挡、复杂屋顶、关键点误差及后续几何构造。 |
| [Para-Roof: High-quality parametric roof reconstruction via primitive proposal extraction from point cloud](https://doi.org/10.1016/j.eswa.2025.130760) | 建筑屋顶点云及平面提案 → 参数化屋顶基元与连接面 |  | Normal/parameter error; ridges; face connections; solid topology | 几何基元与平面假设定义屋顶表示。比较可固定提案和点云，逐项改变法线噪声、密度与遮挡，分别评价脊线、面连接、参数稳定性和实体拓扑。 |
| [An automated framework for converting point cloud data to building information modeling with segmentation and refinement](https://doi.org/10.1016/j.engappai.2025.112915) | 高密度住宅室内扫描及IFC构件 → 构件实例、几何参数及IFC | 145 residential indoor scenes; 15 room categories | Segmentation; instance detection; parameter error; IFC geometry/topology | 145个住宅室内场景和15类房间构成指定评价域。语义分割、实例聚类、参数提取及IFC精化逐段报告；比较可固定扫描密度，分析噪声、体素大小、几何与拓扑的变化。 |
| [Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) | 用户条件、场景图及已有城市区域 → 分层生成并扩展的三维城市场景 |  | Visual continuity; scene relations; duplication; drift; call budget | 城市—区域—网格三级规划与已有区域保持分别评价。比较可固定扩展次数、模型调用和图像预算，联合记录视觉连续、场景图关系、对象重复及既有区域漂移。 |
| [Visual-to-Executable Procedural Reconstruction of Buildings](https://arxiv.org/abs/2611.03143) | 视觉观测、布局树及CGA规则 → 结构化中间表示、确定性编译与可编辑程序 |  | Layout/parameter error; render fit; execution; edit consistency | 可见主立面与简化体量定义重建范围。比较可分别检查全局布局树、局部参数、渲染吻合和CGA执行，再在新增视角与编辑任务中评价结构保持和尺度一致性。 |
| [ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.html) | 道路图、三维框或文本条件 → 三维高斯场、渲染及增强视频 |  | 3D consistency; render/video quality; temporal stability; condition agreement | 三维高斯场、原始渲染和二维增强视频分别作为评价对象。比较可固定相机轨迹与道路/框/文本条件，联报几何一致性、时序稳定、条件符合度和视觉质量。 |
| [PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) | 街景语义布局及可编辑对象基元 → 混合向量/栅格三维语义场景 |  | Primitive/semantic accuracy; scale/contact; edit preservation | KITTI-360街景语义域中的向量对象基元与栅格地面分别评价。比较可固定对象类别和编辑预算，检查基元参数、语义分布、尺度、接触关系及编辑后的局部保持性。 |
| [From Orbit to Ground: Generative City Photogrammetry from Extreme Off-Nadir Satellite Images](https://openaccess.thecvf.com/content/CVPR2026F/html/Yu_From_Orbit_to_Ground_Generative_City_Photogrammetry_from_Extreme_Off-Nadir_CVPRF_2026_paper.html) | 稀疏偏轴卫星影像 → 高度场、建筑立面及恢复纹理 |  | Height/silhouette error; visible texture; completion; view budget | Z单调高度场和竖向立面限定几何表示。比较可分别评价高度、轮廓、可见面纹理与生成补全，并按卫星偏轴角、影像数量和侧向结构复杂度分组。 |
| [FACTS: Training-free zero-shot diffusion framework for facade texture restoration in 3D urban models](https://doi.org/10.1016/j.aei.2026.104385) | LoD1/LoD2几何、立面纹理及修补条件 → 修复和光照协调后的立面纹理 |  | Texture quality; edges/lines; illumination; cross-face consistency | LoD1/LoD2模型上的纹理修复、边缘保持与光照协调分别评价。比较可固定遮挡掩码、提示与输入几何，联报纹理质量、线条组织和跨面一致性，并为实体开口与构件几何设置独立评价。 |


## 可编辑几何、有效性与观测预算

以下比较分别计量图像、点云、标注和模型调用预算，将平面检测、三维几何、拓扑、程序执行与纹理作为不同评价阶段。比较列描述可开展的研究设计。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [CRAB: Cuboid-based Representation for As-built BIM from Point Clouds](https://doi.org/10.1145/3829340.3842245) | 彩色点云和可选粗构件编辑 → 语义长方体、连接关系和IFC | 6500 scenes; 3000 Structured3D_training_scenes; 3000 procedural_training_scenes; 250 validation_scenes; 250 test_scenes | Match-F1; CL-Offset (cm); T-MAE (cm); T-Acc@3cm; opening H-MAE (cm) | CrabSet共6500场景，训练使用3000个Structured3D场景与3000个程序场景，验证和测试各250。完整CrabSet训练的ProposalNet在匹配内墙上厚度MAE为2.80厘米、3厘米内比例79.50%；梁柱另用程序场景评价。 固定组件匹配规则，分别比较纯Structured3D和完整CrabSet训练、自动组装和人工粗初始化；连续修改开口后记录宿主保持、墙体厚度和邻接变化。 |
| [Point2WSS: Reconstructing LoD2 Buildings from Aerial LiDAR Data using Multimodal Learning and Weighted Straight Skeleton](https://doi.org/10.5194/isprs-annals-XI-2-2026-331-2026) | 机载建筑点云 → 数量可变轮廓、高度、坡度及LoD2网格 | 2048 input_points; 500000 additional_dVAE_clouds | Parameter errors; mesh reconstruction; validity | 原论文将点云截断或补齐到2048点，dVAE额外使用500000个HD LiDAR建筑点云；dVAE训练300轮、Point2WSS训练200轮，使用两张RTX4090。额外自监督云与有标签训练样本分列。 按真实测区和屋顶复杂度留出，分别记录轮廓、坡度、高度误差及实体有效率；在固定点数下改变稀疏度与遮挡，检验参数误差向网格和模拟输入的传播。 |
| [Automated conversion of unstructured mesh models to structured parametric CAD models for architectural applications](https://doi.org/10.1016/j.jag.2026.105583) | 无结构建筑网格 → 操作序列、显式剖面和参数CAD | 10 candidate_budget_level_1; 20 candidate_budget_level_2; 100 candidate_budget_level_3 | IoU; exact recovery; operation sequence success | Fusion360与Rotterdam端到端IoU分别为0.956和0.975。序列候选预算10、20、100另表比较；精确恢复率和整体体积重合分别计量，首发2026-09-18与11月卷期分列。 固定候选序列预算，比较几何重合、操作合法性与后续修改成功；对窗洞尺寸、屋顶坡度和构件高度进行相同幅度编辑，记录重新构造成功率与局部保持。 |
| [Closing the Loop: Perceptually-Guided Iterative Generation of LoD2.0 3D Building Meshes for Building Digital Cousin development](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-227-2026) | 图像条件与生成候选 → LoD2.0建筑网格 |  | BMQI; geometric proximity | LoD2.0实验报告几何接近性平均改善13%、BMQI接近0.99；这些结果对应PLATEAU及作者定义的感知评价。实体有效性、细部开口和物理接口可作为后续独立评价层。 在相同候选数与轮数下比较一次生成、BMQI筛选和迭代反馈；同时保存相似性、唯一几何数量和独立实体检查，按建筑类型报告收益。 |
| [Towards AI-Generated 3D City Models: Bridging Research and Practice](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-87-2026) | 原测试集与独立机载扫描 → 多边形与实体有效性结果 | 2 learning_methods | ISO19107 polygon/solid validity; val3dity; compute cost | 作者的线框后处理获得69.8%有效实体，直接网格方案为0.6%；该比较同时改变表征与后处理路径。评价还记录计算成本，适合连接重建精度、有效几何与下游用途。 同时评价原输出与统一修复后的模型，固定容差并公布有效率分母；将真值有效性、修复时间、体积偏差及模拟可导入率并列。 |
| [Text2BIM: Generating Building Models Using a Large Language Model-Based Multiagent Framework](https://doi.org/10.1061/JCCEE5.CPENG-6386) | 自然语言任务与BIM工具接口 → 可编辑建筑模型与IFC | 25 test_prompts; 3 LLM_variants; 75 expert_evaluated_IFC_models; 4 human_experts | Prompt adherence; design evaluation; rule checks | 正式卷期为JCCE40(2)、04025142、2026；首稿2024-08-15，v2为2025-07-11。专家评价包含25任务×3模型=75份IFC、4名专家，提示遵循和设计评价分别组织。 固定任务与规则集，比较单智能体、多角色和检查反馈；按楼层、尺寸、材料及开口逐项计分，再连续修改并记录人工干预和保持性。 |
| [PC2Mesh: Reconstruction of building polygonal meshes from airborne LiDAR point clouds](https://doi.org/10.1016/j.isprsjprs.2026.09.022) | 实例LiDAR点云 → 多边形网格token序列 | 28415 reported_building_instances; 25574 training_instances; 2841 test_instances | MDE;HD;CD;edge precision;edge recall;solid validity | 论文实现段报告28415建筑，25574训练、2841测试；Zurich与Tallinn上分别记录边精确率/召回率及MDE、HD、CD。 固定点密度、网格token预算与后处理，比较联合token和顶点—面分阶段生成；同时记录距离、边召回、实体有效率及复杂建筑分组结果。 |
| [Synthetic learning for primitive-based building model reconstruction from point clouds](https://doi.org/10.1016/j.isprsjprs.2025.12.012) | 合成与实测屋顶点云 → 图元类别和参数化建筑 | 100000 synthetic_buildings; 10 roof_primitive_classes; 6 measured_evaluation_datasets | Primitive classification;parameter error/point ground spacing;reconstruction validity | 六组实测数据评价跨平台鲁棒性；参数误差按点地面间距归一化，原文约50%→6%的量纲随该间距定义。 同预算比较均匀采样、边角强化与混合噪声；按屋顶组合、密度与传感平台留出，分别评价类别、参数及组合后几何有效性。 |
| [GT-LOD3: LOD3 Semantic 3D Building Reconstruction Benchmark Dataset](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026) | UAS点云、影像与实例标签 → LoD3语义建筑与开口投影 | 32 ground_truth_building_instances; 2 countries; 2 subsets; 6 illustrated_evaluation_facades | Opening precision;recall;F1;projected geometry;semantic completeness;solid validity | 两个国家、两个子集构成高精度评价集；实楼实例、开口实例及二维立面投影分别计量，论文另展示六个测试立面的逐面差异。 按建筑及地点留出，固定坐标配准和投影规则，联合报告窗门实例F1、表面误差、语义完整率及水密/拓扑有效率。 |
| [SF-Recon: Simplification-Free Lightweight Building Reconstruction via 3D Gaussian Splatting](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026) | 多视图影像与COLMAP相机 → 结构化高斯、深度轨迹与轻量网格 |  | Geometric error;face count;vertex count;reconstruction time;closedness | 2025年11月首稿与2026年7月正式论文合并一条；高斯训练、筛除、轨迹生成及表面构造分阶段评价，面数、顶点数与几何误差共同记录。 固定影像、相机和面数预算，比较边引导、剪枝及深度约束的组合；绘制几何误差—面数—总耗时曲线并检查闭合性。 |
| [SVI2LoD3: Agent-Driven Reconstruction of LoD3 Façade Openings in Semantic 3D City Models from Volunteered Street View Imagery using Large Language and Visual Models](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-203-2026) | 街景、已有建筑模型及分割掩码 → 窗门几何、语义层级与CityGML |  | mIoU;FRDS;FFD;opening precision/recall;CityGML validation | 原始分割mIoU0.7221、细化FRDS0.7654与FFD0.4945分别记录；窗门计数和标注差异按实例分析，二维外观与三维有效性各有接口。 在同一掩码下比较分割、语言细化及规则投影，按楼与街景来源留出；联合记录实例精确率/召回、FFD、三维位置误差和CityGML校验。 |
| [Graph-Based Deep Learning for Mesh-Based 3D Building Reconstruction](https://doi.org/10.5194/isprs-annals-X-4-W8-2025-861-2026) | 带法线与面邻域的城市网格 → 角点及简化建筑形体 | 2 face_neighborhood_rings | Corner localization;roof connectivity;surface error;mesh complexity | 原会期2025年12月，正式上线为2026年5月；输入单位是三角面与邻接关系，角点定位和最终建筑表面分别评价。 固定三角网格与特征，比较一环、二环及跨尺度邻域；扫描三角密度和噪声，联合评价角点召回、屋脊连接与表面距离。 |
| [3D building wireframe reconstruction via edge point regression](https://doi.org/10.1016/j.jag.2026.105645) | 屋顶点云与部分结构标注 → 参数化边及屋顶线框 | 3 evaluation_datasets | Corner precision/recall/F1;edge precision/recall/F1;geometric error | 在Dense、Building3D和Tallinn三组数据评价；标注比例作为独立变量，角点和边分别计算精度、召回及F1。 固定点数和标注预算，消融预训练、投影损失及NMS；按密度、缺角和屋顶复杂度分层，同时报告几何误差、连接正确率及内存。 |
| [OccuPoint2Roof: A progressive joint completion and reconstruction framework for 3D building roofs from occluded LiDAR point clouds](https://doi.org/10.1016/j.jfranklin.2026.109128) | 合成遮挡屋顶点云 → 可见与补全角点、屋顶边 | 3 progressive_modules | Vertex F1;edge F1;closure;false connections | 合成遮挡实验的顶点F1为0.933、边F1为0.913；可见角点、生成角点和连接属于三个评价环节。 在同一完整屋顶上施加匹配遮挡，分别评价可见/缺失角点；改变遮挡形状、点密度及生成预算，联合报告闭合率和错误跨洞连接。 |
| [LCSR: Low-cost surface reconstruction for outdoor monolithic buildings based on Gaussian splatting](https://doi.org/10.1016/j.displa.2026.103478) | 多视图图像与初始点云 → 过滤高斯及建筑网格 | 3 main_components | CPU peak memory;geometry accuracy;detail retention;time | 低内存与高质量两种设置分别讨论CPU内存和重建质量，输入图像及迭代预算是比较条件。 固定视图、迭代和网格分辨率，逐项加入密集化、过滤和平面约束；保存内存峰值、总时长、几何F1和细部保持的Pareto曲线。 |
| [2 views to 3D: Spatially aligned structure reconstruction using large generative models](https://doi.org/10.1016/j.autcon.2026.107138) | 两张图像与相机几何 → triplane场、渲染及结构 | 2 input_views; 2 evaluation_datasets | Novel-view quality;surface error;completeness;alignment | 在Objaverse和Building3D分别评价插值与外推视角；极线采样和聚合组件有独立消融。 固定两张输入及相机，扫描基线距离和共同可见率；同时评价新视图质量、表面误差、尺度和完整度，将对齐增益定位到几何及外观。 |
| [Efficient multi-objective dynamic programming for building mesh optimization with 3D lines](https://doi.org/10.1016/j.isprsjprs.2026.02.033) | 原网格与三维建筑线 → 局部重三角化网格 | 4 synthetic_datasets; 2 urban_scenes; 5 selected_complex_buildings | Geometry error;edge retention;local topology;runtime | 评价包含四组合成数据、两处大规模城市场景和五栋复杂建筑；局部拓扑保持及线/面几何分别检查。 固定原网格及线约束，交叉消融自适应权重和概率剪枝；比较几何精度、边保持、拓扑有效率及时间，扫描线定位误差。 |
| [CityZen: LOD2 building reconstruction with a point cloud-free model-driven approach](https://isprs-archives.copernicus.org/articles/XLIX-B2-2026/351/2026/) | RGB正射影像及建筑轮廓 → 高度、屋顶类型与LoD2模型 | 3 height_estimators | Height error;roof-type accuracy;volume;solid validity | 输入包含RGB正射影像及建筑轮廓，依次评价推断高度、屋顶类别和最终模型。 交叉替换参考/预测高度和屋顶类别，分解三维误差；按城区和建筑类型留出，记录高度误差、屋顶匹配、体积与有效实体率。 |
| [Assessing and fixing LOD2 building models for Urban Energy Digital Twin](https://isprs-annals.copernicus.org/articles/XII-4-W1-2026/293/2026/) | LoD2建筑网格及连接图 → 拓扑修复的建筑模型 |  | Watertightness;2-manifold consistency;geometry change;simulation import | 针对开边、非流形、面方向及退化几何组织修复，工程用途连接到物理模拟和语义分析。 保留修复前后模型，在统一容差下记录缺陷、体积、面积与可导入率；使用同一天气和热参数比较模拟变化及修复成本。 |
| [Multi-Source Fusion of Roof Skeletons, LiDAR and Street-View Imagery for Semi-Automated LoD-2 Building Modelling](https://isprs-annals.copernicus.org/articles/XI-2-2026/127/2026/) | 屋顶骨架、LiDAR、正射与街景 → 带立面纹理的LoD2建筑 | 1000 evaluated_buildings | Roof-surface RMSE;completeness;texture coverage | 几何评价覆盖1000栋建筑，屋顶表面与LiDAR参考的RMSE为0.445m；纹理可用性取决于街景覆盖和遮挡。 匹配屋顶骨架及LiDAR，对比简单赋高、两阶段融合和地面初始化；分别统计屋顶误差、完整模型率、纹理覆盖及人工修订。 |
| [RoBus: A Multimodal Dataset for Controllable Road Networks and Building Layout Generation](https://www.mdpi.com/2073-431X/15/8/488) | 六通道瓦片、图、建筑高度及文本 → 道路网络与带高度建筑布局 | 72400 reported_paired_samples; 256 tile_pixels_per_side; 5 raster_resolution_m; 20 tile_overlap_percent | FID;validity;diversity;density/height Wasserstein distance | 论文报告72400配对样本；256×256瓦片、5m像元、20%重叠，组级8:1:1划分；高度来源及邻域补值分开保存。 固定空间划分和训练预算，比较图像、图及文本条件；分别评价道路连通、建筑有效率、密度/高度分布、控制满足率及多样性。 |
| [LoD2-Former: Multi-Modal Transformer-Based 3D Building Wireframe Reconstruction](https://isprs-annals.copernicus.org/articles/XI-2-2026/187/2026/) | 对齐航片、高度图及点云 → 三维角点、边与LoD2线框 | 2 curated_datasets | Corner/edge precision/recall/F1;closure;cross-dataset transfer | 两组数据分别组织；Tallinn包含屋顶线框，配对数据还包含高度图、点云及像素级屋面标注，数据版本为1.0.0.0。 固定训练建筑和标注预算，比较高度图、影像及双流融合；再施加配准偏移与LiDAR稀疏化，记录角点、边、闭合率及跨数据表现。 |
| [Delaunay Canopy: Building Wireframe Reconstruction from Airborne LiDAR Point Clouds via Delaunay Graph](https://link.springer.com/chapter/10.1007/978-3-032-37432-5_33) | 机载LiDAR点云及Delaunay图 → 建筑角点与结构边 | 500 illustrated_sampling_candidates_before; 150 illustrated_sampling_candidates_after | Corner/edge precision,recall,F1;wireframe geometry;topology;compute | ECCV2026正式论文582–599页；首稿2026-04-02，正式在线2026-09-11。作者项目展示500点到150点的角点评分采样示例。 固定点云和模型预算，交叉均匀采样、角点评分、路径先验及图连接；按噪声、密度、内角和复杂屋顶留出，分别评价顶点、边和拓扑。 |
| [Airborne LiDAR Point Cloud Building Reconstruction Based on Planar Optimal Combination and Feature Line Constraints](https://www.mdpi.com/2220-9964/15/2/92) | 稀疏机载点云、投影轮廓及屋顶特征线 → 紧凑建筑平面与多面体 | 3 evaluation_dataset_families | Plane completeness/correctness/quality;point-to-model RMSE;closure;face count | 三类公开机载数据分别评价平面分割与重建。重建RMSE按输入点到模型表面的距离计算；平面完整率、正确率及质量保留独立标签参照。 匹配候选平面数量和求解预算，交叉竖墙推断与特征线约束；同时报告点面拟合、独立几何参照、闭合性、面数和小结构保留。 |
| [Three-dimensional Building Reconstruction from Airborne Lidar and Optical Imagery with Optimized Energy Weighting](https://doi.org/10.14358/PERS.25-00218R3) | 机载LiDAR、光学影像及人工角点 → 闭合紧凑建筑多面体 | 2 city_benchmark_families | Geometric accuracy;model simplicity;watertightness;annotation cost;optimization cost | 2026年11月正式刊于PERS92(11):969–980；两个城市数据集作为参照。人工角点标注属于输入预算，能量项指重建目标函数。 固定点密度、影像和人工角点数量，比较固定权重与贝叶斯调权；按建筑形状及遮挡留出，以几何误差、闭合性、复杂度和标注时间评价。 |
| [Region-aware neural radiance fields for three-dimensional building reconstruction and facade detail preservation](https://www.sciencedirect.com/science/article/pii/S2666165926001778) | 多视角建筑影像及相机姿态 → 显式纹理网格与立面局部几何 |  | ROI image fidelity;local geometry;surface error;mesh regularity;training cost | UAV建筑实验以ROI指标和局部几何细节评价网格规则性与纹理清晰度；摄影测量及神经方法构成比较对象。 固定视点、采样总数与训练预算，交叉区域采样、SDF解耦和局部细化；同时报告全局表面、关键区域细节与纹理指标。 |
| [An integrated damage-fidelity and geometry-enhancing Gaussian Splatting framework for post-earthquake building reconstruction](https://www.sciencedirect.com/science/article/pii/S2352710226017985) | 震后建筑多视角影像和SfM几何 → 缺陷细节与建筑三维表示 | 2 real_damaged_masonry_building_cases | PSNR;SSIM;LPIPS;geometry;defect-region fidelity;view-budget sensitivity | 两处真实震后砌体案例与ETH3D基准分组评价；裂缝、剥落边界的视觉保真与几何精度分别记录。 固定高斯数量、图像与优化轮数，对增密、颜色初始化和视角融合做消融；按裂缝宽度、遮挡与视点数量分层评价。 |
| [Pano2Cloud: enhancing street-view based point cloud by a dual-layer deep matching for 3D building façade reconstruction](https://doi.org/10.1080/13658816.2026.2682959) | 街景全景图、注意框与点匹配 → 增强点云与立面三维几何 |  | Cloud-to-cloud distance;FRC;contour completeness;registration cost | 平均C2C为1.85m；立面重建完整率FRC95.96%与增强后轮廓完整率93.16%对应不同评价对象。 固定全景图数量与位姿条件，交叉框级匹配、点级匹配和轮廓增强；按基线、重复纹理及遮挡留出，报告米制几何与两种完整率。 |
