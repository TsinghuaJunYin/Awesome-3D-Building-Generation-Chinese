# Research Insights

## 1. 对象与程序：让设计修改有明确的保持对象

- **从点操作走向构件编辑。** [Drag2Build](https://doi.org/10.52842/conf.caadria.2024.1.169)编辑单图建筑点云；[CRAB](https://doi.org/10.1145/3829340.3842245)联合编码墙线、厚度、门窗宿主和邻接；[ARCH3D](https://arxiv.org/abs/2611.36220)用对象层级组织构件。连续移动窗、调整墙厚、删除附属物时，应检查目标实现、保留区域漂移和连接变化。
- **程序提供可复用的操作单元。** [Visual-to-Executable](https://arxiv.org/abs/2611.03143)把视觉结构转成可执行规则；[Building New York City with Agents](https://arxiv.org/abs/2612.07444)按场地、体量、楼层、立面等层级生成，并将重复构件汇集为参数化技能。程序长度、执行成功率、参数有效性和跨建筑技能迁移，比单次效果图更能说明复用价值。

## 2. 几何与拓扑：表征决定可生成和可修订的结构

- **候选空间决定错误出现在哪里。** [PolyFit](https://doi.org/10.1109/iccv.2017.258)选择候选面，PolyGNN选择候选体，[PC2Mesh](https://doi.org/10.1016/j.isprsjprs.2026.09.022)联合生成几何与拓扑token。候选召回、选择误差、最终闭合性应逐层报告；[Delaunay Canopy](https://doi.org/10.1007/978-3-032-37432-5_33)等几何先验还可分别加入采样和结构选择。
- **反馈粒度与监督来源需要分开比较。** [BuildingGPT](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_BuildingGPT_Auto-Regressive_Building_Wireframe_Reconstruction_Model_with_Reinforcement_Learning_CVPR_2026_paper.html)采用序列偏好，GREO使用边级反馈，BWFNet引入足迹弱标注。相同标注与候选预算下，漏边、伪边和拓扑有效率能更直接定位收益。
- **连接还要落到建筑用途。** [Building-GAN](https://openaccess.thecvf.com/content/ICCV2021/papers/Chang_Building-GAN_Graph-Conditioned_Architectural_Volumetric_Design_Generation_ICCV_2021_paper.pdf)、Building-Diffusion与MANSION分别连接功能图、体素和场景。多层测试应保留楼层对应、楼梯、门墙和孤立空间检查；参数化屋顶或网格转CAD还需检查操作可执行性及编辑后的实体有效性。

## 3. 观测与补全：给可见结构和推断结构保留来源

- **输入范围也是先验。** [开放边界补全研究](https://doi.org/10.1016/j.autcon.2026.107052)区分完整对象框、部分观测框和检测框。[OccuPoint2Roof](https://doi.org/10.1016/j.jfranklin.2026.109128)先检测可见角点，再补缺失角点并决定连接；合成遮挡实验的顶点F1与边F1为0.933和0.913。评价时分别保留缺失区域、原可见区域、闭合率和错误跨洞连接。
- **多模态收益受配准和尺度影响。** [LoD2-Former](https://doi.org/10.5194/isprs-annals-XI-2-2026-187-2026)融合航片与高度图，[双视图重建](https://doi.org/10.1016/j.autcon.2026.107138)通过极线采样建立对应。[多源LoD2融合](https://doi.org/10.5194/isprs-annals-XI-2-2026-127-2026)在1000栋建筑上报告0.445米屋顶表面RMSE，街景纹理另成分支。几何精度、配准误差和纹理覆盖应分别计量。
- **增加观测也有成本。** 补拍、[无人机轨迹规划](https://doi.org/10.1016/j.autcon.2026.106775)和[人工影像角点](https://doi.org/10.14358/PERS.25-00218R3)都会改变输入信息。记录实际视点、可见覆盖、人工修正时间及采集成本，才能与增加模型先验或合成训练样本公平比较。

## 4. 立面与细节：把开口、表面和资产信息分层量测

- **窗的语义要对应三维尺寸。** [SAAF](https://conf.dap.tuwien.ac.at/preprints/ecaade2025/ecaade2025_129.pdf)提供墙窗掩码，窗口条件方法引入窗墙比控制。分割IoU、渲染窗墙比、三维开口面积和现场尺寸各有量测对象；相机、朝向和遮挡误差会沿转换传播。[GT-LOD3](https://doi.org/10.5194/isprs-annals-XI-2-2026-293-2026)的32个成对建筑实例可支持屋顶、开口和语义层级检查。
- **图像边界的改进要追踪到网格。** [SharpSplat](https://arxiv.org/abs/2607.03872)监督RGB边界，[SF-Recon](https://doi.org/10.5194/isprs-annals-XI-2-2026-303-2026)利用法线梯度、跨视筛除和深度约束生成网格。保存边界图、高斯、深度与网格，分别检查图像质量、平面误差、接缝和实体有效率。
- **细节预算应服从用途。** [REUrbanGS](https://openaccess.thecvf.com/content/ICCV2025/html/Yuan_Robust_and_Efficient_3D_Gaussian_Splatting_for_Urban_Scene_Reconstruction_ICCV_2025_paper.html)控制LoD密度，[DGE-GS](https://doi.org/10.1016/j.jobe.2026.116976)沿缺陷边界增密。高斯数量、面数和局部修订成本应与巡检、测量或模拟精度成对报告；纹理、曝光和HBIM对象身份也应各自验收。

## 5. 城市生成：同时看条件控制、持续扩展与地域迁移

- **地理对齐与外观质量分开检查。** [Sat2City v2](https://arxiv.org/abs/2606.24138)从v1的合成高度图与随机外观扩展到真实影像、弱对齐纹理网格，并以生成几何锚定材质。评价应保留几何、纹理、地理对齐和整城留出结果。
- **扩展会改变已有区域。** [SynCity](https://openaccess.thecvf.com/content/ICCV2025/html/Engstler_SynCity_Training-Free_Generation_of_3D_Worlds_ICCV_2025_paper.html)逐块融合，Yo’City采用层次规划与场景图。逐轮记录旧区域漂移、接缝、实例重复和约束满足，比只评价最后一张城市图更能反映持续生成能力。
- **控制条件与迁移难度共同定义任务。** [RoBus](https://doi.org/10.3390/computers15080488)对齐道路、高度、影像和文本，以空间连通分组处理重叠瓦片；[ArchWorld](https://neurips.cc/virtual/2026/poster/149360)关注地域误差。按城市、建筑类型、遮挡和高度来源分组，分别报告控制满足、多样性与跨城误差。

## 6. 评价：同时报告表面、关系和全输入覆盖

- **几何贴近与工程通过率能给出不同排序。** [S2Bench](https://arxiv.org/abs/2611.28197)中，Sol的5厘米覆盖率为95.6%、mIoU为63.2%、全场景工程通过率为27.3%；Opus的工程通过率为37.5%。门窗宿主、墙缝、支撑路径和构件身份，应与表面误差并列。
- **有效率必须标明分母。** [APM的RPLAN实验](https://arxiv.org/abs/2611.40922)在1000输入上返回859布局，其中732有效：返回有效率85.2%，全输入有效覆盖73.2%。输入、返回、完成、有效与失败类型应同时列出；完整住宅的同任务书比较另有设置。
- **尺度与搜索预算属于结果条件。** [AstraLOD3](https://arxiv.org/abs/2609.28061)按每栋建筑的SfM尺度计算点云指标；[网格到CAD](https://doi.org/10.1016/j.jag.2026.105583)比较10、20、100条候选序列。比较前统一米制尺度、相机和采样，并列出候选数、修订次数与总时长。形态来源识别、形态相似和功能评价也应使用各自的标签。

## 7. 物理接口：沿几何转换追踪能耗、风与日照误差

- **明确哪些信息来自观测、推断或人工补充。** [Vector2BEM](https://doi.org/10.1016/j.autcon.2026.106882)需要人工补充竖向尺寸；[GEMA](https://doi.org/10.1016/j.autcon.2026.106981)检查重建与模拟使用。几何、空间拓扑、围护与HVAC信息应分别登记，Ideal Loads等系统假设也应保留。
- **修复收益用共同物理任务衡量。** [LoD2图修复](https://doi.org/10.5194/isprs-annals-XII-4-W1-2026-293-2026)连接水密性与流形一致性，[卫星风环境流程](https://doi.org/10.1016/j.buildenv.2026.114811)将规则化足迹送入CFD。保存原模型、修复模型和参考模型，在统一天气、材料、设备与时程下比较求解成功率、物理误差和修复量。
- **筛选、回灌与引导改变生成流程的不同环节。** [热舒适扩散](https://doi.org/10.1016/j.buildenv.2026.115368)将较优模拟样本回灌训练，[Text2BIM](https://doi.org/10.1061/JCCEE5.CPENG-6386)使用领域规则，[Sketch-to-Energy](https://doi.org/10.1016/j.enbuild.2026.117387)连接逐时负荷。比较best-of-N、数据回灌和条件引导时，共享生成与求解预算，并对选中方案独立复核。

## 8. 成本与方案覆盖：计入共享准备、重复输出和失败

- **指标空间的候选数可能高估设计选择。** [街区描述符投影研究](https://doi.org/10.1016/j.apenergy.2026.128733)把2000个NSGA-II指标候选投影为51个唯一可行街区。应报告唯一几何、可行覆盖和独立物理排序，再决定增加采样还是改进逆映射。
- **复用收益随实例数量变化。** [APM](https://arxiv.org/abs/2611.40922)复用代理开发出的程序，[SemLite-GS](https://arxiv.org/abs/2611.19773)共享初始化、选择性更新实例。累计成本应包含程序开发、SfM、分割、初始化、单次执行和人工修订；在相同有效覆盖与质量下，比较不同生产规模的平均成本。
