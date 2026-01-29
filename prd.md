TL;DR: 本项目是一个面向AI产品经理面试的生产级技术原型，通过构建"应援物品供应链AI助手"展示对可治理RAG（BM25+HNSW+IVF-PQ+RFF多路召回）、渐进式披露Context Engineering（分层加载避免上下文溢出）、Manus-like三层记忆架构（短期/长期/永久知识管理）及脚本式Skills调用（Docker沙箱安全执行）的深度掌握。系统提供双模式Web UI（轮次演示模式与实时查询模式），通过单一entry.sh脚本在Mac环境一键启动，所有LLM交互真实调用Kimi SDK，代码以可读性优先原则编写，确保面试官能清晰追踪从数据合成到Context组装的全链路逻辑。
SupplyChainRAG: 应援物品供应链AI助手 PRD

1. 项目概述与产品定位

1.1 项目目标与核心价值

1.1.1 面试展示目标：AI Agentic技术能力全景呈现

本项目旨在构建一个可运行、可观测、可治理的AI Agent技术原型，全面展示候选人对现代大模型应用架构的深度理解与工程实现能力。与概念性演示不同，本系统要求所有技术环节真实可用：从合成数据生成到多路召回RAG检索，从渐进式披露Context组装到Docker沙箱工具执行，每个模块都具备生产级代码实现而非伪代码描述。
核心展示的技术维度包括：多算法融合RAG（同时实现BM25稀疏检索、HNSW图索引、IVF-PQ量化索引与RFF核方法融合，确保高召回率与低延迟的平衡）、渐进式披露架构（模拟Claude Skills设计理念，通过意图Embedding匹配→轻量级元数据加载→LLM决策→深度内容加载的分层策略，解决上下文窗口受限痛点）、Manus-like记忆治理（构建短期记忆支持100+轮对话、长期记忆跨会话摘要、永久知识库存储业务规则的三层架构，并实现Disk-offload持久化机制）以及脚本式工具安全执行（突破JSON调用限制，在Docker沙箱中执行Python脚本处理复杂供应链逻辑）。
代码设计遵循"可读性优先"原则：采用Python 3.11显式类型提示，避免过度封装与抽象，确保面试官能够逐行追踪从用户输入→意图解析→RAG检索→Context组装→LLM输出→工具执行的完整数据流。通过entry.sh统一入口实现Mac环境一键启动，自动分屏展示Web UI与Terminal日志，实时呈现Context组装过程中的算法参数、召回分数与记忆状态。
1.1.2 业务目标：应援物品供应链全链路智能决策支持

系统聚焦于粉丝经济中的应援物品供应链管理，覆盖从工厂物料采购、生产制造、质量验收、仓储管理、物流配送到粉丝签收及售后退换的完整业务链条。该场景具有强时效性（演唱会/见面会日期固定不可延期）、高波动性（订单量随艺人热度剧烈变化）、多SKU定制（不同场次、不同艺人的应援物设计频繁变更）的特点，对供应链的响应速度与风险预警能力提出极高要求。
系统定位为"智能供应链副驾"（Supply Chain Co-pilot），采用人机协作（Human-in-the-Loop）范式：对于标准化、低风险的固定审批流程（如库存充足时的常规发货、质检合格后的自动入库），系统可基于预设规则自主完成；对于高风险、非标准化的决策（如新供应商准入、大额采购审批、生产质量异常处置），系统仅提供数据驱动的风险分析与建议方案，最终决策权强制保留给人类运营人员。更重要的是，系统具备主动风险预警能力：通过实时监控生产进度、库存水位、物流状态，提前48-72小时识别潜在延误风险（如"某工厂生产进度落后15%，可能导致演唱会前无法到货"），并生成可执行的缓解建议（如"建议启动备选供应商B，预计可缩短2天交期"）。
1.1.3 技术目标：可治理RAG与渐进式披露架构验证

技术架构的核心目标是验证"可治理AI"（Governable AI）在复杂业务场景中的可行性，具体体现在三个维度：
可追溯性（Traceability）：每个LLM输出都必须能追溯到具体的原始数据来源。RAG检索记录完整的算法路径（BM25的TF-IDF分数、HNSW的图遍历节点、IVF-PQ的聚类扫描范围），Context组装记录每个token的来源标记（系统提示/用户输入/RAG引用/工具结果/记忆片段），工具执行记录Docker沙箱的完整输入输出与资源消耗。
可复现性（Reproducibility）：相同的用户输入与系统状态必然产生相同的Context组装结果。通过确定性算法（固定随机种子）、版本化组件（Prompt模板、RAG索引、Skills定义均带版本号）与状态快照（每轮对话后保存完整Context状态）确保结果一致。
渐进式披露验证（Progressive Disclosure Validation）：通过量化实验验证分层加载策略的有效性。相比传统"全量加载"（一次性注入所有检索结果与工具定义），渐进式披露将初始Context的token消耗降低60-70%，同时通过动态加载确保关键信息不丢失。系统实时显示每轮Context的token预算占用情况（如"已用2,340/8,000 tokens"），证明在有限上下文窗口内的信息密度优化。
1.2 产品形态与交互范式

1.2.1 三元交互模型：用户-模型-产品协同架构

系统采用创新的三元协同架构（Triadic Interaction Model），将传统"用户-系统"二元交互扩展为用户（User）-模型（LLM）-产品（Agent系统）三元协作：
用户层：供应链运营人员（采购员、仓储管理员、物流协调员）通过Web UI发起查询或接收风险预警。
模型层：基于Kimi SDK的大语言模型负责意图理解、推理规划、内容生成与工具选择决策。
产品层：作为智能中介（Intelligent Middleware），承担Context工程、记忆管理、RAG检索编排与工具执行沙箱管理，确保模型接收到的上下文经过精心筛选与组织。
这种架构实现了关注点分离：产品层处理所有工程细节（向量检索、记忆压缩、沙箱隔离），使模型层专注于推理任务；同时通过透明的日志输出（Terminal窗口实时打印Context组装过程），让用户理解模型的决策依据，建立信任。例如，当用户询问"演唱会T恤库存"时，产品层首先解析意图（库存查询）、检索短期记忆（该用户上周询问过同款）、执行RAG（检索库存记录与供应商信息）、渐进式加载工具（先匹配库存查询Skill，确认使用后再加载详细参数），最后组装Context发送给LLM生成回答。
1.2.2 双模式界面：轮次演示模式与实时查询模式

Web UI提供两种互斥但互补的交互模式，通过entry.sh的--rounds参数控制：
轮次模式（Round Mode）：专为技术演示与面试场景设计。当传入--rounds N参数时，系统将单次查询拆解为N个逻辑步骤（意图分析→RAG检索→工具匹配→Context组装→LLM推理→工具执行→结果生成），以轮次（Round）为单位逐步展示。每轮界面分为三栏：左侧显示当前步骤的输入数据（用户查询、系统状态），中间显示Context组装详情（以树状结构展示各组件的层级关系、token占用、来源标记），右侧显示算法追踪面板（BM25/HNSW/IVF-PQ的召回分数、RFF融合权重、记忆检索命中率）。这种模式将传统黑盒化的LLM推理过程白盒化，便于面试官观察渐进式披露的内部机制。
查询模式（Query Mode）：面向实际业务使用的生产界面。未设置--rounds参数时，系统表现为标准Chatbot界面，用户输入查询后快速返回结构化答案（自然语言总结+数据卡片+可视化图表）。后台仍执行完整的RAG与Context工程流程，但仅通过底部可折叠的Terminal窗口异步展示关键节点（如"已检索3条库存记录"、"已加载物流查询Skill"），平衡用户体验与系统可观测性。
1.2.3 人机协作边界：固定审批自动化 vs 风险决策人类介入

系统通过权限矩阵（Permission Matrix）严格定义AI自主性与人类控制的边界：
表格

复制
决策类型	自动化级别	典型场景	系统行为
全自动	Level 3	库存阈值内补货、常规质检合格入库、物流状态同步	自主执行，记录审计日志，事后可复核
辅助决策	Level 2	供应商选择建议、生产排期优化、物流路径规划	提供数据分析与方案对比，需人工点击确认后执行
人工主导	Level 1	新供应商准入、大额采购(>10万)、质量事故处理	仅提供风险预警与信息汇总，决策权完全在人类
边界判定基于风险评分模型：综合考量金额阈值、供应商历史评级、时间敏感度等因素。当检测到高风险操作时，系统在Context组装阶段注入human_approval_required标记，Web UI自动弹出审批卡片，展示相关数据可视化（如供应商评分对比雷达图、成本效益分析表），运营人员可一键批准、修改方案或拒绝并备注原因。所有审批记录持久化到长期记忆，用于后续模型优化。
2. 业务场景与流程设计（应援物品供应链）

2.1 业务总流程与核心实体

2.1.1 全链路覆盖：物料→生产→验收→仓储→物流→售后

应援物品供应链具有短周期、高定制、强时效的行业特性，系统覆盖的完整业务流程包括：
物料采购阶段：管理原材料（亚克力板材、LED灯珠、布料、印刷耗材）的供应商选择、采购订单（PO）下发、到货质检（IQC）。关键控制点包括长交期物料预警（如特定颜色的布料需提前30天采购）与供应商绩效评估（基于历史准时交付率、质量合格率动态评级）。
生产制造阶段：监控代工厂的生产排期（基于演唱会倒排期）、工序进度（裁剪→印刷→组装→包装）、在制品（WIP）跟踪与成品验收。应援物品常涉及定制化设计（如特定偶像的应援色、Logo），系统需严格管理设计稿版本与生产样确认流程。
仓储管理阶段：管理多仓网络（中央仓CDC、区域仓RDC、前置仓FDC）的入库验收、库位分配（ABC分类存储）、库存盘点与出库拣货。支持越库作业（Cross-docking）减少库存持有成本，以及效期管理（对于有保质期的应援食品）。
物流配送阶段：对接承运商API（顺丰、中通、韵达等）实现电子面单、在途跟踪与异常预警。关键功能包括智能路由（基于成本与时效平衡选择承运商）、时效监控（演唱会前48小时未签收订单自动升级为红色预警）与隐私保护（粉丝地址脱敏处理）。
粉丝交付与售后：管理订单履约、签收确认（本人签收/代签/拒收）、满意度回访与退换货处理。质量问题退换货需关联生产批次，实现质量追溯与供应商索赔。
2.1.2 核心实体定义：SKU、批次、工厂、仓库、物流单、粉丝订单

系统数据模型围绕六个核心实体构建，形成供应链数字孪生：
SKU（Stock Keeping Unit）：最小库存管理单元，属性包括SKU编码、名称（如"演唱会应援灯牌-蓝色-大号"）、类别（灯牌/手幅/服装/配件）、规格参数（尺寸、重量、材质、电池类型）、BOM清单（物料组成）、标准成本与安全库存阈值。支持多规格变体（如应援棒分"基础版"与"豪华版"）。
批次（Batch/Lot）：追溯管理关键，属性包括批次号（规则：工厂代码+日期+流水号，如"F01-20260128-001"）、关联SKU、生产数量、计划/实际交期、质检状态（合格/待检/不合格）。批次为最小追溯单元，需记录完整生产履历（物料批次→生产设备→操作人员→质检记录）。
工厂（Factory）：生产主体，属性包括工厂编码、名称、地理位置、产能数据（日产能/月产能）、设备状态、认证资质（ISO9001等）、合作评级（A/B/C级，基于历史OTD与质量评分）。
仓库（Warehouse）：存储主体，属性包括仓库编码、类型（原材料仓/成品仓/中转仓）、地理位置、容量（总面积/已用面积/可用面积）、库位地图（支持可视化展示）。
物流单（Waybill）：配送凭证，属性包括运单号、承运商代码、关联批次/订单、收发货地址、货物明细（重量/体积）、服务类型（标准/加急/冷链）、路由节点（时间戳+地点+事件）与当前状态。
粉丝订单（Fan Order）：销售终端，属性包括订单号、粉丝ID（脱敏）、下单时间、关联活动（如"XX演唱会-上海站"）、商品明细（SKU+数量+单价）、期望到货时间（演唱会前N天）、配送地址（加密存储）与订单状态（待发货/已发货/已签收/售后中）。
2.2 六大业务模块详细设计

2.2.1 采购模块：供应商管理、物料采购、入库质检

供应商生命周期管理：建立供应商档案（资质证书、联系方式、银行账户），维护供应商评分卡（Scorecard），从质量（交货合格率）、成本（价格竞争力）、交付（准时率）、服务（响应速度）四个维度量化评估。系统基于评分自动分级：A级供应商优先分配订单并享受免检待遇，C级供应商限制订单量并触发整改流程。
物料采购流程：基于MRP（物料需求计划）自动计算采购建议量（公式：建议采购量 = 预测需求 + 安全库存 - 当前库存 - 在途库存）。支持预售驱动采购（根据预售订单量锁定原材料）与VMI（供应商管理库存）模式。采购审批流根据金额与供应商评级自动路由：标准采购（金额<5万且供应商为A/B级）自动审批，非标准采购触发人工审批。
入库质检（IQC）：根据物料类别执行AQL抽样标准（如电子元件全检，布料抽检）。质检员录入结果后，系统自动判定：合格→入库上架；不合格→退货/特采（需高级权限审批）。质检数据（不良率、不良原因分类）实时反馈至供应商绩效评估。
2.2.2 销售模块：粉丝订单处理、预售管理、发货策略

预售管理：应援物品常采用预售模式降低库存风险。系统支持定金预售（先收定金锁定需求，生产完成后收尾款）与全款预售。实时监控预售进度（达成率、地域分布、SKU热度），动态调整生产计划。当预售量远超产能时，触发产能瓶颈预警。
订单履约引擎：接收订单后执行智能分仓（基于库存分布与收货地址选择最优发货仓）、库存预占（防止超卖）与波次拣货（合并相同SKU订单优化拣货路径）。对于演唱会紧急订单（距演出<7天），触发加急发货流程（优先拣货+顺丰空运）。
发货策略：支持合并发货（同一粉丝的多SKU订单合并打包降低成本）与拆分发货（部分SKU缺货时先发有货部分）。系统实时计算订单满足率（Order Fill Rate），低于95%时预警库存不足。
2.2.3 物流模块：承运商对接、在途跟踪、异常预警

承运商管理：对接主流物流商API，维护承运商服务协议（价格、时效、覆盖范围）。基于智能路由算法自动选择承运商：标准件选通达系（成本优先），加急件选顺丰（时效优先），大件选德邦（重货优势）。
在途可视化：实时抓取物流轨迹，在供应链地图上展示货物当前位置与预计到达时间（ETA）。对于演唱会前48小时仍未签收的订单，自动升级为红色预警，启动人工介入（联系承运商加急或直接配送至场馆）。
异常处理：自动识别延误（超过承诺时效）、破损（签收反馈）、丢失（轨迹中断超48小时）、拒收（粉丝拒收）。异常事件自动生成工单并分配处理人员，延误订单自动触发补发流程（从备用库存重新发货）与赔偿流程。
2.2.4 仓储模块：库存可视化、出入库记录、包装管理

实时库存可视化：展示各仓库、各SKU、各批次的实时库存（可用库存/锁定库存/在途库存）。支持库存健康度分析：周转率、滞销品占比（库龄>90天）、缺货风险指数。
精细化出入库管理：入库时记录批次、生产日期、库位；出库遵循先进先出（FIFO）或先到期先出（FEFO）原则。生成完整出入库流水（时间、操作人、关联单据、数量变化），支持全链路追溯。
包装管理：定义各SKU的包装BOM（内包装、外包装、填充物）。针对应援物品的情感价值属性，支持增值服务（手写贺卡、定制贴纸、礼品包装）。易碎品（如亚克力立牌）强制使用加强包装（气泡膜+硬纸箱+易碎标签）。
2.2.5 生产模块：工厂排期、生产进度、质量验收

生产排期优化：基于约束满足问题（CSP）算法，综合考虑订单交期、物料齐套时间、工厂产能（设备+人员）、工作日历，生成生产甘特图。支持紧急插单（自动计算对后续订单的影响）与产能重新分配（设备故障时的应急调整）。
生产进度跟踪：工厂每日上报各工序（裁剪/印刷/组装/包装）完成数量，系统计算计划达成率与直通率（FPY）。进度落后时，触发生产异常预警，建议加班或协调其他工厂支援。
质量验收：执行首件检验（FAI，批量生产前确认）、巡检（IPQC，生产过程中）与完工检验（FQC，成品入库前）。质检数据（合格数/不良数/不良原因）关联至生产批次，用于质量追溯与供应商索赔。
2.2.6 用户模块：粉丝画像、签收记录、退换货处理

粉丝画像分析：基于RFM模型（最近购买时间、购买频率、消费金额）与偏好分析（喜欢的艺人、应援色、尺码），识别高价值粉丝与潜在流失风险。支持精准营销（向铁粉推送限量款预售）。
签收管理：记录签收状态（本人签收/代签/快递柜/拒收）与签收凭证（电子签名/照片）。对于多次拒收的地址，标记风险并触发电话确认。
退换货（RMA）：支持七天无理由退货与质量问题退货。质量问题退货需关联生产批次，触发供应商索赔与质量改进流程。退货入库执行质检（判断是否影响二次销售），通过后触发退款或换货。
2.3 合成数据生成策略

2.3.1 数据Schema设计：覆盖全链路的结构化数据定义

合成数据遵循第三范式（3NF）设计，确保业务逻辑一致性：
主数据表：suppliers（供应商档案）、skus（SKU主数据，含BOM清单）、factories（工厂产能与评级）、warehouses（仓库容量与库位）。
交易数据表：purchase_orders（采购订单，含交货期与质检结果）、production_batches（生产批次，含工序进度）、inventory_records（库存台账，支持实时库存计算）、fan_orders（粉丝订单，含期望到货时间）、shipments（物流单，含路由节点）、quality_inspections（质检记录，含AQL抽样数据）。
关系表：sku_bom（SKU物料清单）、supplier_sku_capability（供应商生产能力映射）。
2.3.2 数据生成逻辑：基于业务规则的合成数据构造

采用规则引擎+统计分布方法生成 realistic 数据：
时间序列：基于真实演唱会日程生成脉冲式需求（演唱会前30天订单激增），使用泊松分布模拟日订单量。
关联约束：确保数据逻辑一致性（如生产批次数量 ≥ 粉丝订单数量之和，考虑损耗率；采购订单交货期 ≥ 物料 lead time）。
异常注入：故意注入5%的供应商延迟、2%的质检不合格、3%的物流异常，用于测试系统预警能力。
2.3.3 数据清洗与入库流程：向量化与元数据提取

ETL流程：
清洗：格式标准化（ISO 8601日期）、完整性校验（必填字段非空）、一致性校验（外键关联有效）。
向量化：使用BGE-M3模型将文本字段（SKU描述、质检报告）转换为768维向量。
索引构建：同时构建BM25倒排索引（关键词匹配）、HNSW图索引（语义检索）与IVF-PQ量化索引（大规模存储）。
元数据提取：提取实体标签（地名、时间、产品类别）、生成文本摘要、标记敏感级别（PII脱敏）。
3. 系统架构与技术栈

3.1 整体架构设计

3.1.1 分层架构：数据层、RAG引擎、Context工程层、Agent层、UI层

系统采用五层分层架构，确保关注点分离与模块化测试：
表格

复制
架构层级	核心职责	关键技术组件	输出物
数据层	合成数据生成、清洗、持久化、向量化	SQLite/PostgreSQL、FAISS、Chroma	结构化数据表、向量索引、元数据
RAG引擎	多路召回、混合排序、引用溯源	BM25 (rank-bm25)、HNSW (FAISS)、IVF-PQ、RFF	检索结果列表（含分数、来源、置信度）
Context工程	渐进式披露、Context组装、Token预算管理	Context Builder、Token Budget Manager、优先级队列	组装好的Prompt（分阶段披露）
Agent层	意图识别、工具编排、记忆管理、LLM调用	Kimi SDK、Skills Registry、Memory Manager、Docker SDK	LLM输出、工具调用指令、记忆更新
UI层	双模式界面、可视化展示、Terminal日志	React + TypeScript、FastAPI、WebSocket、Xterm.js	Web界面、实时日志流、供应链仪表盘
层间交互原则：
单向依赖：上层可调用下层，下层通过事件总线解耦。
接口契约：每层通过Pydantic模型定义输入输出（如RAGResult、ContextChunk、ToolCall）。
可观测性：每层输出结构化日志（JSON格式），支持全链路追踪。
3.1.2 技术选型：Python 3.11 + uv + FastAPI + React + Kimi SDK

后端技术栈：
Python 3.11：利用模式匹配、类型提示增强与异步IO优化，确保代码简洁且类型安全。
uv：现代Python包管理器（Rust编写），提供极速依赖解析与确定性锁定（uv.lock），替代pip+venv。
FastAPI：高性能ASGI框架，支持WebSocket（实时日志推送）与Pydantic v2（类型安全）。
Kimi SDK：使用moonshot-ai官方SDK，支持128K/200K长上下文与Function Calling。
RAG技术栈：
BM25：rank-bm25库，实现稀疏检索与TF-IDF优化。
HNSW：faiss-cpu的IndexHNSWFlat，构建分层导航图（M=16, efConstruction=200）。
IVF-PQ：faiss的IndexIVFPQ（nlist=4096, m=16, nbits=8），支持百万级向量压缩存储。
RFF：自定义实现Random Fourier Features，用于多路召回分数融合。
前端技术栈：
React 18：函数组件+Hooks，使用Zustand管理状态。
TypeScript：严格类型检查，定义RoundStep、ContextAssemblyLog等接口。
Tailwind CSS + shadcn/ui：快速构建现代化供应链仪表盘。
Xterm.js：浏览器内嵌Terminal，实时显示Context组装日志。
3.1.3 部署架构：Docker Sandbox + Mac本地zsh orchestration

Docker Sandbox（工具执行环境）：
隔离性：每个工具调用在独立容器中执行，限制CPU（1核）、内存（512MB）、网络（白名单）。
安全性：基于python:3.11-slim镜像，非root用户运行，挂载只读卷，超时自动销毁（30秒）。
执行流程：LLM生成参数→渲染脚本模板→Docker执行→捕获stdout/stderr→返回结果。
本地Orchestration（entry.sh）：
进程管理：使用tmux或osascript分屏，左侧启动Web服务（FastAPI），右侧启动Terminal日志监控。
服务发现：Web服务监听localhost:8888，自动打开浏览器。
优雅关闭：捕获SIGINT信号，依次停止Web服务、Docker容器、清理临时文件。
3.2 核心组件交互流程

3.2.1 统一入口entry.sh：API Key注入与模式路由逻辑

entry.sh作为系统唯一入口，承担环境初始化与模式路由：
zsh

复制
#!/bin/zsh
# entry.sh - SupplyChainRAG统一入口脚本

KIMI_API_KEY=$1
ROUNDS=$2  # 可选，如果提供则进入轮次模式

# 环境检查与初始化
if [[ -z "$KIMI_API_KEY" ]]; then
    echo "Error: Kimi API Key is required"
    exit 1
fi

export KIMI_API_KEY=$KIMI_API_KEY
export UV_PYTHON=3.11

# 依赖检查与安装
if [[ ! -f ".venv/bin/activate" ]]; then
    uv venv --python 3.11
    uv pip install -e .
fi

# 数据初始化（懒加载）
if [[ ! -f "data/supply_chain.db" ]]; then
    python scripts/generate_synthetic_data.py --scale medium
    python scripts/build_indexes.py --algorithms bm25,hnsw,ivf_pq
fi

# 模式路由
if [[ -n "$ROUNDS" ]]; then
    export MODE="round"
    export MAX_ROUNDS=$ROUNDS
else
    export MODE="query"
fi

# 分屏启动（Mac OS）
tmux new-session -d -s supplychainrag
tmux split-window -h
tmux send-keys -t 0 "uvicorn src.api.main:app --host 0.0.0.0 --port 8000" C-m
tmux send-keys -t 1 "tail -f logs/context_assembly.log | python scripts/pretty_log.py" C-m
tmux attach-session
sleep 2 && open "http://localhost:8888?mode=${MODE}&rounds=${ROUNDS}"
关键设计点：
参数校验：确保API Key非空，避免运行时认证失败。
幂等初始化：数据生成与索引构建仅在首次运行时执行，后续启动复用已有数据（启动时间从3分钟缩短至10秒）。
环境隔离：使用uv创建独立虚拟环境，通过.env文件管理配置（不提交至Git）。
3.2.2 轮次模式（--rounds）：逐步展示Context组装与LLM推理

轮次模式将单次查询拆解为可观察的步骤：
Round 0 - 意图解析：展示用户输入的NLU结果（意图分类置信度、实体提取、情感分析）。
Round 1 - RAG检索：并行展示BM25（关键词匹配分数）、HNSW（图遍历节点数）、IVF-PQ（聚类扫描范围）的中间结果。
Round 2 - 混合排序：展示RFF融合后的最终排序与引用标记。
Round 3 - 工具匹配：展示Skills Embedding匹配过程（意图→候选Skills→LLM决策）。
Round 4 - Context组装：以树状结构展示各组件（系统提示、历史记忆、RAG结果、工具描述）的token占用与来源标记。
Round 5 - LLM输出：流式展示推理过程（CoT）与最终输出。
每轮结束后暂停，等待用户点击"Next Round"，便于面试官逐步观察渐进式披露机制。
3.2.3 查询模式：实时供应链查询与Terminal日志输出

查询模式提供生产级用户体验：
用户输入自然语言查询（如"检查应援棒A批次生产进度"）。
系统后台并行执行：意图解析、RAG三路召回、记忆检索、工具匹配。
前端显示加载状态与进度提示。
返回结构化答案（执行摘要+详细数据表格+风险提醒+操作按钮）。
Terminal窗口（可折叠）实时打印关键节点（如"[RAG] BM25召回3条，HNSW召回5条，融合后Top-1置信度0.92"）。
4. RAG系统实现（可治理检索增强）

4.1 多路召回技术实现

4.1.1 BM25稀疏检索：关键词匹配与TF-IDF优化

BM25（Best Match 25）适用于精确匹配场景（SKU编码、供应商名称、订单号）。系统使用rank-bm25库实现，针对供应链文本优化：
参数配置：
k1=1.5：控制词频饱和度，避免长文档（如详细生产报告）因词频累积获得不当高分。
b=0.75：文档长度归一化因子，平衡长文档与短文档（如SKU描述）的得分。
字段加权：供应商名称权重2.0，SKU描述权重1.0，质检报告权重0.5。
查询优化：
使用Jieba中文分词，维护供应链领域词典（如"应援棒"、"亚克力"、"MOQ"）。
同义词扩展（"灯牌"↔"应援灯"）与拼写纠错（编辑距离<2的候选词扩展）。
N-gram生成（对SKU编码生成字符级2-gram，增强容错性）。
性能指标：针对10,000条供应链记录，索引内存占用<50MB，检索延迟<20ms。
4.1.2 HNSW图索引：近似最近邻搜索与分层导航结构

HNSW（Hierarchical Navigable Small World）通过分层导航图实现对数级搜索复杂度（O(log N)），适合语义检索：
算法原理：
多层图结构：第0层包含所有节点，向上每层节点数指数减少（概率1/M）。
贪婪搜索：从顶层随机节点开始，寻找当前层最近邻，逐层下沉至第0层。
可导航性：通过控制M参数（每层最大连接数）确保"小世界"特性。
实现配置（使用FAISS）：
M=16：平衡搜索速度与召回率。
efConstruction=200：构建时搜索深度，影响索引质量。
efSearch=50-200：查询时搜索深度，动态调整（标准查询50，高精度查询200）。
向量生成：使用BGE-large-zh生成768维稠密向量，对SKU描述、供应商介绍、质检报告进行语义编码。
性能指标：10万条记录下，构建时间3-5分钟，查询延迟<20ms，Recall@10>95%。
4.1.3 IVF-PQ量化索引：倒排文件与乘积量化压缩

IVF-PQ适用于大规模向量存储（百万级历史记录），通过量化压缩将内存占用降低至原始大小的5-10%：
IVF（倒排文件）机制：
使用K-Means将向量空间划分为nlist个簇（Voronoi单元）。
查询时仅搜索最近的nprobe个簇，减少计算量。
PQ（乘积量化）机制：
将高维向量（768维）分割为m个子向量（如16段，每段48维）。
每段独立量化（256个质心，8位编码），原始3KB向量压缩至16字节。
配置参数：
nlist=4096：适用于50-100万向量。
nprobe=16：查询时扫描的簇数。
m=16, nbits=8：压缩比192:1。
适用场景：长期记忆检索、历史订单记录、大规模质检报告库。
4.1.4 RFF（Random Fourier Features）：核方法近似与向量映射

RFF通过随机傅里叶变换将核函数近似为线性内积，用于多路召回分数融合：
理论基础：基于Bochner定理，平移不变核可表示为傅里叶变换期望：
k(x,y)≈z(x) 
T
 z(y) 
其中z(x)= 
D
2
​	
 
​	
 [cos(w 
1
T
​	
 x+b 
1
​	
 ),...,cos(w 
D
T
​	
 x+b 
D
​	
 )] 。
融合策略：
将BM25分数（标量）、HNSW余弦相似度（[-1,1]）、IVF-PQ距离（[0,∞]）通过RFF映射到256维统一空间。
在RFF空间中进行加权求和（权重通过验证集调优：BM25=0.3, HNSW=0.4, IVF-PQ=0.3）。
相比简单线性加权，RFF能捕捉非线性关系（如BM25高分且HNSW高分的文档应获得超线性boost）。
4.2 混合检索与重排序（RFF融合）

4.2.1 多路召回分数归一化与权重分配策略

归一化方法：
表格

复制
召回路径	原始范围	归一化方法	归一化后范围
BM25	0-∞	Min-Max缩放（基于历史最大值）	[0,1]
HNSW Cosine	[-1,1]	线性映射 (x+1)/2	[0,1]
IVF-PQ L2	[0,∞]	倒数转换 1/(1+distance)	[0,1]
动态权重分配：
精确查找型查询（含SKU编码、订单号）：BM25权重提升至0.6，HNSW降至0.3。
语义描述型查询（自然语言描述）：HNSW权重提升至0.6，BM25降至0.2。
混合型查询：均等权重0.33:0.33:0.33。
融合流程：
各路召回Top-20结果去重，形成候选池。
三路分数分别通过RFF映射到256维。
加权求和得到最终融合分数。
Top-5候选送入Cross-Encoder（如BGE-Reranker）精排。
4.2.2 引用溯源机制：每个chunk的来源标记与置信度评分

Chunk级元数据：
每个检索结果附带元数据标签：
source_id：来源文档唯一标识（如数据库记录ID）。
doc_type：文档类型（生产报告/物流记录/质检报告）。
retrieval_algo：召回算法（BM25/HNSW/IVF-PQ）。
score：原始分数与归一化分数。
timestamp：数据生成时间（用于时效性加权）。
confidence：综合置信度（计算方式见下文）。
置信度评分模型：
Confidence=0.4×NormScore+0.3×TemporalWeight+0.2×SourceAuthority+0.1×ConsistencyCheck 
NormScore：融合后的归一化检索分数。
TemporalWeight：时效性权重，使用指数衰减函数e 
−λ×(current_date−doc_date)
  ，越新的文档权重越高。
SourceAuthority：数据源权威性（官方ERP数据>邮件>Excel表格）。
ConsistencyCheck：与其他召回结果的一致性（多路召回均命中的文档置信度更高）。
引用格式：在Context中标记为[Source: PROD-2025-001, Type: 生产报告, Date: 2025-01-15, Confidence: 0.92]，LLM生成回答时需显式引用。
4.2.3 动态重查询策略：LLM判断数据不匹配时的自动扩检

触发条件：
LLM生成的答案置信度低于阈值（0.7）。
LLM输出包含"信息不足"、"无法确定"等不确定性表达。
用户明确反馈答案未解决问题。
重查询策略：
查询扩展（Query Expansion）：使用伪相关反馈（PRF）从初始结果中提取高频术语，与原查询组合（如"应援棒包装问题"扩展为"应援棒包装问题+纸箱破损+防潮措施"）。
跨库检索：从当前库（如生产库）扩展至其他库（如物流库、供应商库）。
时间范围扩展：从近期数据（7天）扩展至30天、90天或历史归档。
索引切换：从HNSW切换至BM25尝试精确匹配，或从IVF-PQ切换至HNSW提高精度。
迭代控制：最多3次重查询，超过上限转为"人工协助模式"，提示用户当前知识库无法回答。
4.3 数据治理与可观测性

4.3.1 数据血缘追踪：从合成数据到向量索引的全链路追踪

血缘图谱构建：
记录数据从生成到使用的完整生命周期：
生成阶段：记录随机种子、生成规则版本、业务约束条件。
清洗阶段：记录应用的清洗规则（去重、格式标准化）、规则应用时间戳。
向量化阶段：记录使用的嵌入模型（BGE-M3）、模型版本、向量维度。
索引阶段：记录索引算法参数（HNSW的M/ef、IVF-PQ的nlist/m）。
应用场景：
影响分析：当发现某批次向量检索结果异常时，快速定位问题环节（如特定版本的清洗脚本错误）。
合规审计：证明决策依据的数据处理流程符合内部控制标准。
版本管理：支持索引的版本控制与增量更新（如"更换嵌入模型后仅重建受影响的分片"）。
4.3.2 检索过程日志：记录每次召回的算法参数与中间结果

日志结构：
JSON

复制
{
  "query_id": "rag-20240128-001",
  "timestamp": "2026-01-28T14:32:01Z",
  "query_text": "亚克力钥匙扣供应商质量",
  "embedding": [0.023, -0.156, ...],
  "retrieval_paths": [
    {
      "algo": "BM25",
      "params": {"k1": 1.5, "b": 0.75},
      "recall_count": 5,
      "latency_ms": 12,
      "top_results": [{"doc_id": "doc_42", "score": 8.5}]
    },
    {
      "algo": "HNSW",
      "params": {"ef": 64, "M": 16},
      "recall_count": 5,
      "latency_ms": 8,
      "visited_nodes": 120
    }
  ],
  "fusion": {
    "method": "RFF",
    "weights": [0.3, 0.4, 0.3],
    "top_k": 5
  }
}
可观测性价值：
性能监控：识别慢查询（如IVF-PQ的nprobe设置过大导致延迟高）。
质量优化：通过分析"高分数但低相关性"案例，调整索引参数（如HNSW的M值过小导致图断裂）。
业务洞察：识别高频查询模式（如"库存查询"占60%），针对性优化索引结构。
4.3.3 引用准确性验证：检索结果与原始数据的交叉验证

三层验证机制：
存在性验证：确认引用的文档ID与段落位置确实存在，防止LLM虚构来源。
内容一致性验证：使用轻量级模型（如DeBERTa-base）计算LLM总结与原文的语义相似度（阈值0.7），检测"无中生有"或"扭曲原意"。
时效性验证：确保引用的数据在时间逻辑上合理（如不能引用未来的生产报告解释当前库存）。
幻觉防控：
低置信度（<0.8）的生成内容标记为"待验证"，以黄色警告框展示。
关键决策（如"暂停供应商资格"）强制要求至少两个独立来源交叉验证。
验证失败时触发"重新检索"或"人工审核"流程。
5. Context Engineering（可治理组装工程）

5.1 Context组装架构设计

5.1.1 可复现性保障：确定性组装流程与版本控制

确定性保障：
纯函数设计：所有组件（检索器、记忆管理器、工具选择器）均为纯函数，给定相同输入必然产生相同输出。
固定随机种子：在涉及随机性的操作（如RFF映射）中使用固定种子。
版本控制：Prompt模板、RAG索引版本、Skills定义Schema均纳入Git版本控制，使用语义化版本号（SemVer）。
组装指纹（Assembly Fingerprint）：
每次Context组装生成唯一哈希值（SHA-256），基于输入参数与组件版本。当用户重复询问相同问题时，若知识库未更新且历史对话一致，系统识别相同指纹，直接返回缓存结果，避免重复计算。
5.1.2 可追溯性机制：每个token的来源标记与组装日志

Token级来源标记：
在Context中为每个文本片段附加XML标签：
<source type="system" version="2.3">：系统提示词。
<source type="rag" doc_id="PROD-001" chunk_idx="3" algo="HNSW" score="0.89">：RAG检索结果。
<source type="memory" memory_type="short_term" turn_idx="5">：短期记忆。
<source type="tool" tool_name="query_inventory" exec_time="0.45s">：工具执行结果。
组装日志（Assembly Log）：
记录从空Context到最终Prompt的完整决策树：

复制
[Step 1] 添加System Prompt：450 tokens（优先级P0，必须包含）
[Step 2] 添加Short-term Memory：980 tokens（最近5轮对话，优先级P1）
[Step 3] 添加RAG Results：1,200 tokens（Top-5 chunks，按相关性排序，优先级P1）
[Step 4] 添加Tool Definitions：200 tokens（渐进加载inventory_query Skill，优先级P2）
[Step 5] 添加User Input：45 tokens（当前查询）
[Budget Check] 总计2,875/8,000 tokens（剩余5,125 tokens）
5.1.3 可治理性约束：上下文窗口预算管理与优先级排序

Token预算管理：
为Kimi模型设置软限制8K与硬限制12K（预留安全余量）。采用分层优先级队列：
表格

复制
优先级	组件类型	预算上限	截断策略
P0	系统提示词、用户当前查询	固定600 tokens	不可截断
P1	短期记忆（最近N轮）、高置信度RAG结果	3,000 tokens	记忆压缩（摘要化）、RAG截断至Top-3
P2	工具描述（渐进加载）、长期记忆摘要	2,000 tokens	仅加载激活的Skill，长期记忆按相关性筛选
P3	低置信度RAG结果、辅助示例	剩余预算	优先丢弃
动态预算调整：
根据查询类型自动调整分配：
事实查询（如"订单状态"）：增加RAG预算至4,000 tokens。
工具调用：增加工具描述预算至1,500 tokens。
总结报告：增加记忆与RAG预算，允许更长上下文。
5.2 组装流程与组件

5.2.1 系统提示词（System Prompt）模板化

模板结构（使用Jinja2语法）：
jinja2

复制
你是应援物品供应链智能助手，专注于物料采购、生产监控、仓储管理、物流配送与售后服务的决策支持。

## 核心能力
- 你只能主动完成固定格式的审批工作流（如入库单确认、发货单生成）。
- 其他决策（如供应商更换、价格谈判、风险应对策略）必须提示人类介入确认。
- 你的回答必须基于提供的引用数据，禁止推测未经验证的信息。

## 当前可用工具
{{ available_tools | join(", ") }}

## 业务规则
- 安全库存阈值：{{ safety_stock_threshold }}
- 高风险供应商评级：{{ high_risk_suppliers }}

当前时间：{{ current_time }}
用户角色：{{ user_role }}
版本管理：
模板存储于prompts/v2.3/supply_chain_assistant.jinja2。
支持A/B测试与灰度发布（通过环境变量切换模板版本）。
修改模板需记录变更理由（如"增加禁止推测指令以减少幻觉"）。
5.2.2 历史对话注入：短期记忆的Context占位

滑动窗口机制：
保留最近N轮对话（N根据每轮长度动态调整，确保总token<2,000）。更早的对话通过摘要压缩：
摘要生成：
使用轻量级LLM（或本地小模型）将早期对话（如Round 1-10）压缩为关键事件列表：

复制
[Summary] 用户之前询问了批次A的生产进度（系统回复：延迟2天），
随后要求联系供应商（系统建议：发送催促邮件）。
关键实体：批次A、供应商X、延迟风险。
结构化格式：
xml

复制
<turn index="n" timestamp="2026-01-28T10:30:00Z" tokens="245">
  <user>查询订单O1001</user>
  <assistant>订单O1001当前处于"运输中"状态...</assistant>
</turn>
5.2.3 RAG检索结果注入：带引用的知识块组装

组装格式：
xml

复制
<reference id="ref_1" source="factory_report_20250120.pdf" 
           type="production" confidence="0.92" 
           retrieval_method="rrf_bm25_hnsw">
  批次B20250120已完成亚克力立牌生产1000件，质检合格率98%，预计1月25日发往仓库...
</reference>
去重与冲突检测：
去重：若两个chunk语义相似度>0.95，仅保留置信度较高的一个。
冲突检测：若两个chunk存在矛盾（如一个说"库存100件"，另一个说"库存50件"），标记冲突并保留两者供LLM判断，或根据数据源权威性自动选择（官方ERP数据优先于工厂邮件）。
5.2.4 工具描述注入：Skills与工具签名的动态加载

渐进式加载策略：
L1（初始阶段）：仅注入工具索引（Tool Index），包含工具名称、简短描述、类别（如<tool_index><tool name="query_inventory" category="warehouse" description="查询指定SKU的库存状态"/></tool_index>）。
L2（决策阶段）：LLM确认使用某工具后，注入该工具的完整JSON Schema（参数定义、必填字段、示例）。
L3（执行阶段）：如需复杂操作，注入Best-examples（历史成功案例）与关联文档。
Token节省效果：
传统方式加载50个工具完整定义：50×4,500=225,000 tokens（远超128K窗口）。
渐进式披露：初始仅加载50×100=5,000 tokens，确认使用后加载3×4,500=13,500 tokens，总计约18,500 tokens（节省92%）。
5.3 渐进式披露在RAG中的实现

5.3.1 意图分析阶段：轻量级embedding匹配获取候选chunk

轻量级匹配：
使用小型嵌入模型（如all-MiniLM-L6-v2，384维）对用户查询进行快速编码，与预定义的意图类别向量（库存查询、物流跟踪、生产进度、质检问题）计算相似度，确定查询的意图分布（如"库存查询: 0.8, 物流跟踪: 0.15"）。
候选集筛选：
基于意图识别结果，从庞大知识库中筛选相关候选集合（如"库存查询"意图仅加载仓储模块索引），避免在不确定用户意图前加载大量无关数据。
5.3.2 初步召回阶段：仅加载高recall分数的核心metadata

Metadata-only召回：
执行BM25与HNSW检索，但仅召回chunk的元数据（文档标题、段落摘要前50字、关键字段、置信度分数），而非完整内容。
示例：
xml

复制
<chunk_preview id="chunk_123" score="0.95">
  <title>仓库日报_20250127</title>
  <summary>亚克力立牌（SKU: YKL-001）当前库存500件，位于A区-03货架...</summary>
  <key_fields>
    <sku>YKL-001</sku>
    <qty>500</qty>
    <location>A区-03</location>
  </key_fields>
</chunk_preview>
优势：每个chunk的Context占用从300-500 tokens降至50-80 tokens，相同预算下可召回更多候选（Top-20 vs Top-5），提高覆盖率。
5.3.3 深度披露阶段：LLM判断需要时加载完整内容与best-examples

触发条件：
LLM基于metadata判断需要更详细信息时（如"需要查看chunk_123的完整内容以获取精确库存数"），系统触发深度披露。
加载内容：
完整文本：文档的完整段落、表格数据。
Best-examples：历史成功案例（如"2024年12月批次B20241201发现色差问题，处理方案：返工200件，报废50件"）。
关联数据：跨模块关联文档（如查看库存时关联采购订单）。
预算控制：深度披露总token预算限制在3,000 tokens以内，防止过度加载。
5.3.4 重新查询触发：上下文相关性不足时的迭代检索

自评估机制：
LLM分析初始检索结果后，输出相关性评分（sufficiency_score）与缺失信息类型（missing_information）。
重查询执行：
若sufficiency_score<0.7，系统自动：
扩展查询关键词（同义词、相关术语）。
调整检索参数（降低HNSW的相似度阈值、增加IVF-PQ的nprobe）。
切换检索算法（如从HNSW切换至BM25尝试精确匹配）。
查询不同数据集合（从生产库切换至物流库）。
迭代限制：最多2-3次重查询，避免无限循环。每次重查询记录日志，展示系统的自我纠错能力。
6. 工具系统与Skills架构

6.1 Skills定义与渐进式加载

6.1.1 Skill Chunk设计：名称+基础描述+参数schema的轻量级定义

三层Skill结构：
L1（Metadata）：工具名称、基础描述、类别、权限级别（auto/manual）。
JSON

复制
{
  "name": "query_inventory",
  "description": "查询指定仓库的实时库存状态",
  "category": "warehouse",
  "autonomy_level": "auto"
}
L2（Core Instructions）：详细参数Schema、业务规则、错误处理示例。
JSON

复制
{
  "parameters": {
    "warehouse_id": {"type": "string", "required": true},
    "sku": {"type": "string", "required": true}
  },
  "business_rules": ["只能查询用户有权限的仓库"],
  "examples": [{"input": {"sku": "YKL-001"}, "output": {"qty": 500}}]
}
L3（Detailed Resources）：API文档、SQL查询模板、历史案例库。
6.1.2 意图匹配：用户输入与Skill embedding相似度计算

匹配流程：
预计算所有L1 Skill的embedding向量，存储于FAISS索引。
用户查询实时编码，计算余弦相似度。
返回Top-K（K=5）候选Skills，阈值0.7。
动态权重：
高风险操作（如修改订单状态）：阈值提升至0.85。
信息查询：阈值0.60，允许更广泛候选。
6.1.3 动态加载：LLM决策后加载完整Skill定义与best-examples

加载流程：
初始Context仅包含L1 Skill索引（约500 tokens）。
LLM决定调用query_inventory后，下一轮组装注入L2定义（约800 tokens）。
执行前如需复杂判断，注入L3 Best-examples（约1,200 tokens）。
Context效率：相比静态加载所有Skills（50×4,500=225,000 tokens），渐进加载仅需500+800=1,300 tokens（节省99.4%）。
6.2 脚本式工具调用

6.2.1 脚本vs JSON：强制脚本执行的动作类型定义

脚本式调用优势：
复杂逻辑：处理条件分支、循环、数据转换（如生成PDF报告）。
安全性：在沙箱中执行，隔离风险。
可审计：完整记录脚本执行日志。
定义方式：
Skills定义中标记execution_mode: script，LLM生成的是脚本参数（如{"batch_id": "A", "report_type": "pdf"}），而非直接生成结果。
6.2.2 脚本沙箱：Docker Sandbox中的安全执行环境

沙箱配置：
镜像：python:3.11-slim，预装pandas、requests。
资源限制：CPU 1核，内存512MB，网络白名单（仅允许访问内部ERP API）。
超时：30秒自动终止。
隔离：非root用户，只读卷挂载（除/tmp外）。
执行流程：
Python

复制
# 示例：生产进度查询脚本
import sys
import json
from supply_chain_db import query_production_status

params = json.loads(sys.stdin.read())
result = query_production_status(params["batch_id"])
print(json.dumps(result))
6.2.3 执行结果回传：stdout/stderr捕获与Context注入

输出格式：
JSON

复制
{
  "status": "success",
  "data": {"batch_id": "A", "completion_rate": 0.85},
  "metadata": {"exec_time_ms": 450, "container_id": "abc123"}
}
错误处理：
可恢复错误（网络超时）：重试3次。
不可恢复错误（参数无效）：返回错误详情供LLM修正。
严重错误（沙箱崩溃）：触发告警并切换至降级模式。
6.3 工具调用Context组装

6.3.1 工具决策阶段：仅注入工具名称与描述

初始组装：
xml

复制
<available_tools>
  <tool name="query_inventory" description="查询库存状态"/>
  <tool name="track_logistics" description="跟踪物流单"/>
</available_tools>
LLM决策：
输出JSON决策：{"thought": "用户询问库存，需要调用query_inventory", "action": "use_tool", "tool": "query_inventory"}。
6.3.2 参数生成阶段：注入参数schema与示例

Schema注入：
xml

复制
<tool name="query_inventory">
  <description>查询指定仓库的实时库存状态</description>
  <parameters>
    <param name="warehouse_id" type="string" required="true" description="仓库代码，如SH-01"/>
    <param name="sku" type="string" required="true" description="物料编码"/>
  </parameters>
  <examples>
    <example>{"warehouse_id": "SH-01", "sku": "YKL-001"} -> {"qty": 500, "location": "A-03"}</example>
  </examples>
</tool>
6.3.3 执行反馈阶段：注入执行结果与后续建议

结果注入：
xml

复制
<tool_result name="query_inventory" exec_time="0.45s" status="success">
  {"warehouse_id": "SH-01", "sku": "YKL-001", "qty": 500, "location": "A-03"}
</tool_result>
后续建议：
LLM基于结果生成建议（如"库存充足，建议维持当前补货节奏"或"库存低于安全水位，建议立即采购"）。
7. 记忆管理系统（Manus-like架构）

7.1 三层记忆架构

7.1.1 短期记忆（Short-term Memory）：当前会话的100+轮对话历史

存储内容：
完整对话历史（用户输入+助手输出）。
工具调用记录（参数与结果）。
关键决策点（如"用户批准了供应商切换"）。
管理策略：
滑动窗口：保留最近20轮完整对话，更早的压缩为摘要。
Token预算：短期记忆占用不超过Context总预算的40%（约3,200 tokens）。
关键实体保留：即使摘要化，也保留提到的订单号、SKU、供应商名称等关键实体，防止指代歧义。
7.1.2 长期记忆（Long-term Memory）：跨会话的摘要与关键事件

摘要生成：
每轮对话后，使用轻量级LLM生成结构化摘要：
JSON

复制
{
  "session_id": "sess_20240128_001",
  "summary": "用户关注批次A的生产进度，系统发现延迟风险并建议联系供应商。用户最终批准了加急生产方案。",
  "key_entities": ["批次A", "供应商X", "延迟风险"],
  "decisions": [{"type": "approval", "content": "加急生产", "timestamp": "2026-01-28T15:30:00Z"}],
  "embedding": [0.23, -0.15, ...]
}
向量存储：
摘要文本转换为embedding，存储于专用FAISS索引，支持跨会话语义检索。
7.1.3 永久知识（Permanent Knowledge）：供应链知识库与业务规则

内容类型：
业务规则文档（如"安全库存计算公式"、"AQL抽样标准"）。
SOP（标准作业程序）（如"质检不合格品处理流程"）。
历史案例库（如"2024年Q2供应商延迟事件处理记录"）。
存储方式：
向量化后存储于IVF-PQ索引（大规模、低更新频率），或作为结构化数据存储于SQLite（频繁查询的业务规则）。
7.2 记忆持久化与Offload机制

7.2.1 Disk-offload策略：内存压力时的自动持久化

触发条件：
当短期记忆token数超过阈值（如6,000 tokens）时，触发Disk-offload。
Offload流程：
将最早10轮对话摘要化（压缩率80%）。
将摘要写入磁盘文件（memory/sessions/sess_xxx_summary.json）。
从Context中移除原始对话，仅保留摘要与关键实体。
记录offload日志：[Memory] Offloaded rounds 1-10 to disk, saved 2,400 tokens。
恢复机制：
当用户提及历史话题（如"我之前问过的那个批次"），系统基于embedding相似度从磁盘召回相关摘要，重新注入Context。
7.2.2 记忆压缩：对话历史的摘要生成与向量化存储

压缩算法：
提取式摘要：保留关键句子（如用户决策、系统警告）。
抽象式摘要：使用LLM生成简短概括（如"讨论了批次A的延迟问题并决定加急"）。
向量化：
摘要文本转换为768维向量，支持基于语义的相似度检索（如"查找之前讨论过的类似延迟问题"）。
7.2.3 记忆检索：基于相关性的记忆召回与Context注入

检索策略：
短期记忆：按时间倒序全量保留（最近N轮）。
长期记忆：基于当前查询的embedding相似度，召回Top-3相关历史会话摘要。
永久知识：基于关键词匹配（BM25）与语义匹配（HNSW）混合检索。
注入格式：
xml

复制
<long_term_memory>
  <session id="sess_20240120_001" relevance="0.89">
    <summary>用户曾询问类似的生产延迟问题，当时建议启动备选供应商。</summary>
    <key_decision>批准了备选供应商B</key_decision>
  </session>
</long_term_memory>
7.3 记忆治理与可追溯

7.3.1 记忆版本控制：关键决策点的记忆快照

快照机制：
在关键决策点（如用户批准供应商切换）自动保存完整Context状态（包括对话历史、检索结果、工具执行记录），存储于memory/snapshots/decision_xxx.json。
用途：
审计：追溯"为什么系统给出此建议"。
回滚：如发现决策错误，可恢复到之前状态重新推理。
7.3.2 记忆来源标记：区分LLM生成、工具执行、用户输入

标记体系：
source="user"：用户原始输入。
source="llm"：LLM生成的推理过程或建议。
source="tool"：工具执行返回的客观数据。
source="rag"：从知识库检索的事实。
重要性：
在生成回答时，优先引用source="tool"与source="rag"的客观数据，谨慎使用source="llm"的生成内容，防止幻觉累积。
7.3.3 记忆清理策略：过期短记忆的归档与长记忆的合并

清理规则：
短期记忆：会话结束后7天自动归档至长期记忆库。
长期记忆：30天内无访问的摘要合并为月度总结。
永久知识：年度审计，删除过时业务规则（如已废止的供应商）。
8. Web UI设计与交互实现

8.1 双模式界面架构

8.1.1 轮次模式（Round Mode）：逐步展示输入→Context组装→LLM输出

界面布局：
左侧面板：当前轮次的输入数据（用户查询、系统状态、记忆摘要）。
中央面板：Context组装树（树状结构展示各组件：系统提示、历史对话、RAG结果、工具定义，可展开查看详情与token占用）。
右侧面板：算法追踪面板（实时显示BM25召回分数、HNSW访问节点数、IVF-PQ量化误差、RFF融合权重）。
底部区域：Terminal日志流（彩色编码：蓝色=系统提示，绿色=RAG引用，橙色=工具调用，紫色=记忆内容）。
交互流程：
每轮结束后暂停，显示"Next Round"按钮，用户点击后触发下一轮Context组装与LLM推理，便于逐步观察渐进式披露机制。
8.1.2 查询模式（Query Mode）：实时供应链查询与即时反馈

界面布局：
左侧边栏：供应链仪表盘（库存热力图、物流地图、风险预警卡片）。
中央区域：类ChatGPT对话界面（用户输入+助手回复+引用来源标注）。
右侧边栏：可折叠的技术详情面板（显示当前Context占用、检索算法耗时、激活的Skills列表）。
响应流程：
用户输入后2-3秒内返回结构化答案（执行摘要+数据表格+可视化图表），后台异步打印关键节点日志。
8.1.3 Terminal窗口：Context组装过程的实时打印与算法标注

日志格式：

复制
[2026-01-28 14:32:01] [ContextEngine] Budget: 8000 tokens, Used: 2340 (29%)
[2026-01-28 14:32:01] [RAG:BM25] Query: "亚克力立牌库存" -> 3 chunks (scores: [0.81, 0.79, 0.75])
[2026-01-28 14:32:01] [RAG:HNSW] efSearch=64, Visited nodes: 120, Recall: 5 chunks (max sim: 0.89)
[2026-01-28 14:32:01] [RFF:Fusion] Weights: [BM25:0.3, HNSW:0.7], Top-1: chunk_042 (score: 0.92)
[2026-01-28 14:32:02] [Skill:Load] Matched: "inventory_query" (similarity: 0.94), Loading L2 definition...
[2026-01-28 14:32:02] [Memory:ShortTerm] Loaded: 5 recent turns (980 tokens)
[2026-01-28 14:32:02] [LLM:Call] model=kimi-v1-128k, input_tokens=2340, streaming=True
8.2 核心界面组件

8.2.1 Context可视化：组装过程的树状展示与引用高亮

树状结构：
根节点：Context Window (2340/8000 tokens)
子节点1：System Prompt (450t) [蓝色]
子节点2：Short-term Memory (980t) [紫色]
孙节点：Turn 5: 用户询问库存...
子节点3：RAG Results (600t) [绿色]
孙节点：[ref_1] 仓库日报 (confidence: 0.92)
子节点4：Tool Definitions (200t) [橙色]
孙节点：inventory_query (L2 loaded)
引用高亮：
LLM生成的回答中，引用标记（如[1][2]）悬停时显示对应chunk的完整内容与来源信息。
8.2.2 算法追踪面板：BM25/HNSW/IVF-PQ召回分数实时显示

面板内容：
表格

复制
算法	召回数	延迟	最高分数	关键参数
BM25	5	12ms	8.5	k1=1.5, b=0.75
HNSW	5	8ms	0.89	ef=64, M=16
IVF-PQ	5	15ms	0.87	nprobe=16, m=16
RFF融合	5	-	0.92	weights=[0.3,0.7]
8.2.3 记忆状态看板：短期/长期/永久记忆的占用与内容预览

看板布局：
短期记忆：显示当前会话轮数（如"12/100 rounds"）、token占用（"1,200/3,200t"）、最近3轮对话预览。
长期记忆：显示已归档会话数（"45 sessions"）、磁盘占用（"12MB"）、最近3个摘要预览。
永久知识：显示知识库文档数（"1,200 docs"）、向量索引大小（"450MB"）、最近更新日期。
8.2.4 工具执行监控：Skills调用链与Docker沙箱状态

监控内容：
调用链：显示当前激活的Skill（如query_inventory→check_supplier_rating）、调用顺序、参数传递。
沙箱状态：容器ID、CPU/内存占用、执行时间、stdout/stderr实时输出。
历史记录：最近10次工具调用的成功率、平均延迟、错误类型分布。
8.3 供应链业务视图

8.3.1 全链路仪表盘：物料→生产→仓储→物流→签收的可视化

可视化组件：
生产甘特图：展示各工厂的生产排期与进度（绿色=正常，黄色=延迟<3天，红色=延迟≥3天）。
库存热力图：地图形式展示各仓库的库存水位（颜色深浅表示库存量）。
物流轨迹图：实时展示运输中的货物位置与预计到达时间。
签收状态饼图：展示今日签收/拒收/异常的比例。
8.3.2 风险预警卡片：主动识别的供应链风险与建议

卡片内容：
风险标题："批次A生产进度延迟风险"
风险等级：高（红色）/中（黄色）/低（蓝色）
数据依据："当前完成率65%，计划完成率80%，延迟2天"
影响范围："可能影响演唱会前到货，涉及订单500件"
建议措施："1. 启动备选供应商B（缩短2天）；2. 升级物流至顺丰空运（缩短1天）"
操作按钮："批准方案1"、"批准方案2"、"忽略预警"、"查看详情"
8.3.3 审批工作流：固定审批任务的自动化界面

工作流展示：
待审批列表：显示需要人工确认的决策（如"新供应商C准入审批"、"大额采购订单PO-2025-001"）。
审批详情：展示决策依据的数据可视化（如供应商评分对比雷达图、成本效益分析表）。
操作选项："批准"、"拒绝"、"退回补充资料"、"转交他人审批"。
审计日志：记录审批人、审批时间、审批意见。
9. 工程实现与代码规范

9.1 项目结构与文件组织

9.1.1 目录结构：data/、rag/、context/、tools/、memory/、ui/、docs/


复制
SupplyChainRAG/
├── data/                      # 数据生成与存储
│   ├── synthetic_generator.py # 合成数据生成器
│   ├── vectorizer.py          # 文本向量化
│   ├── supply_chain.db        # SQLite数据库
│   └── indices/               # 向量索引（FAISS）
├── rag/                       # RAG引擎
│   ├── retriever.py           # 统一检索接口
│   ├── bm25_retriever.py      # BM25实现
│   ├── hnsw_retriever.py      # HNSW实现
│   ├── ivf_pq_retriever.py    # IVF-PQ实现
│   └── rff_fusion.py          # RFF融合
├── context/                   # Context工程
│   ├── assembler.py           # Context组装器
│   ├── progressive_disclosure.py # 渐进式披露
│   └── token_budget.py        # Token预算管理
├── tools/                     # 工具与Skills
│   ├── skill_manager.py       # Skills管理
│   ├── tool_executor.py       # 工具执行器
│   └── scripts/               # 脚本模板
├── memory/                    # 记忆管理
│   ├── short_term.py          # 短期记忆
│   ├── long_term.py           # 长期记忆
│   └── offload.py             # Disk-offload
├── ui/                        # Web界面
│   ├── frontend/              # React前端
│   └── backend/               # FastAPI后端
├── scripts/                   # 工具脚本
│   ├── entry.sh               # 统一入口
│   └── build_indexes.py       # 索引构建
├── docs/                      # 文档
│   ├── README.md              # 项目说明
│   └── STUDY.md               # 学习指南
└── pyproject.toml             # uv依赖配置
9.1.2 代码可读性优先：显式逻辑流与详细注释（非过度封装）

编码原则：
显式优于隐式：避免魔法方法与复杂的继承链，关键逻辑使用纯函数实现。
详细注释：每个函数包含Docstring（参数、返回值、异常），关键算法步骤添加行内注释。
类型提示：使用Python 3.11的类型提示（list[str]、dict[str, Any]），配合Pydantic模型确保类型安全。
避免过度封装：不创建不必要的抽象基类，业务逻辑直接可见（如RAG检索流程在retrieve()函数中清晰展示，而非隐藏在多个私有方法中）。
示例：
Python

复制
def retrieve(query: str, top_k: int = 10) -> list[RAGResult]:
    """
    执行多路召回检索，融合BM25、HNSW、IVF-PQ结果。
    
    Args:
        query: 用户查询字符串
        top_k: 返回结果数量
        
    Returns:
        按融合分数排序的RAG结果列表，包含来源标记与置信度
    """
    # 1. BM25稀疏检索（关键词匹配）
    bm25_results = bm25_search(query, top_k=20)
    
    # 2. HNSW语义检索（向量相似度）
    query_vec = embed(query)
    hnsw_results = hnsw_search(query_vec, ef=64, top_k=20)
    
    # 3. IVF-PQ量化检索（大规模数据）
    ivf_results = ivf_pq_search(query_vec, nprobe=16, top_k=20)
    
    # 4. RFF融合与重排序
    fused = rff_fusion(bm25_results, hnsw_results, ivf_results, weights=[0.3, 0.4, 0.3])
    
    return fused[:top_k]
9.1.3 类型提示与文档字符串：确保无编译错误的Python 3.11特性

强制类型检查：
使用mypy进行静态类型检查，确保无类型错误。
关键数据结构使用Pydantic模型定义（如class RAGResult(BaseModel)）。
异步函数使用async def与Awaitable类型标注。
9.2 依赖管理与环境配置

9.2.1 uv依赖管理：pyproject.toml与lock文件

配置示例（pyproject.toml）：
toml

复制
[project]
name = "supplychainrag"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.104.0",
    "uvicorn[standard]>=0.24.0",
    "pydantic>=2.5.0",
    "faiss-cpu>=1.7.4",
    "rank-bm25>=0.2.2",
    "sentence-transformers>=2.2.2",
    "openai>=1.0.0",  # Kimi SDK兼容OpenAI接口
    "docker>=7.0.0",
    "sqlalchemy>=2.0.0",
    "rich>=13.0.0",  # Terminal美化
]

[tool.uv]
python-version = "3.11"
锁定机制：
使用uv pip compile生成uv.lock文件，确保依赖版本严格锁定。
提交uv.lock至GitHub，确保任何环境均可复现相同依赖树。
9.2.2 Docker配置：工具沙箱的Dockerfile与compose

Dockerfile（tools/Dockerfile）：
dockerfile

复制
FROM python:3.11-slim

# 安装依赖
RUN pip install pandas requests numpy

# 创建非root用户
RUN useradd -m -u 1000 appuser
USER appuser

# 设置工作目录
WORKDIR /app

# 默认命令
CMD ["python", "-c", "print('Sandbox ready')"]
资源限制（docker-compose.yml）：
yaml

复制
services:
  tool_sandbox:
    build: ./tools
    cpu_count: 1
    mem_limit: 512m
    network_mode: none  # 默认无网络，需白名单开启
    read_only: true
    tmpfs:
      - /tmp:noexec,nosuid,size=100m
9.2.3 环境隔离：Kimi API Key的安全注入与配置管理

安全实践：
API Key通过entry.sh参数注入，存储于环境变量KIMI_API_KEY，不硬编码于代码。
使用.env文件管理本地配置（添加至.gitignore，不提交至GitHub）。
提供.env.example模板，指导用户配置。
9.3 入口脚本与运行流程

9.3.1 entry.sh设计：参数解析（api_key, rounds）与进程管理

完整脚本：
zsh

复制
#!/bin/zsh
# entry.sh - SupplyChainRAG统一入口脚本

set -e  # 遇到错误立即退出

KIMI_API_KEY=$1
ROUNDS=$2

# 参数校验
if [[ -z "$KIMI_API_KEY" ]]; then
    echo "❌ 错误：请提供Kimi API Key作为第一个参数"
    echo "用法：./entry.sh <api_key> [--rounds <number>]"
    exit 1
fi

# 环境变量设置
export KIMI_API_KEY=$KIMI_API_KEY
export PYTHONPATH="${PWD}:${PYTHONPATH}"
export UV_PYTHON=3.11

echo "🔧 检查依赖环境..."

# 检查uv安装
if ! command -v uv &> /dev/null; then
    echo "❌ 未检测到uv，请先安装：https://github.com/astral-sh/uv"
    exit 1
fi

# 检查Docker
if ! docker info &> /dev/null; then
    echo "❌ Docker守护进程未运行，请启动Docker Desktop"
    exit 1
fi

# 初始化虚拟环境
if [[ ! -d ".venv" ]]; then
    echo "📦 创建虚拟环境..."
    uv venv --python 3.11
fi

source .venv/bin/activate

# 安装依赖（若lock文件变化）
if [[ ! -f ".venv/installed" ]] || [[ "pyproject.toml" -nt ".venv/installed" ]]; then
    echo "📥 安装依赖..."
    uv pip install -e .
    touch .venv/installed
fi

# 数据初始化（懒加载）
if [[ ! -f "data/supply_chain.db" ]]; then
    echo "🗄️  生成合成数据..."
    python data/synthetic_generator.py --batches 100 --orders 5000
    
    echo "🔍 构建RAG索引..."
    python scripts/build_indexes.py --algorithms bm25,hnsw,ivf_pq
fi

# 模式设置
if [[ -n "$ROUNDS" ]]; then
    export MODE="round"
    export MAX_ROUNDS=$ROUNDS
    echo "🎬 启动轮次模式（最大轮次: $ROUNDS）"
else
    export MODE="query"
    echo "💬 启动查询模式"
fi

# 创建日志目录
mkdir -p logs

# 使用tmux分屏（Mac OS）
if command -v tmux &> /dev/null; then
    tmux new-session -d -s supplychainra
    
    # 左屏：后端服务
    tmux send-keys -t supplychainrag:0.0 "uvicorn ui.backend.main:app --host 0.0.0.0 --port 8000 --reload 2>&1 | tee logs/backend.log" C-m
    
    # 右屏：Terminal日志监控
    tmux send-keys -t supplychainrag:0.1 "tail -f logs/context_assembly.log | python scripts/pretty_log.py" C-m
    
    # 附加到会话
    tmux attach-session -t supplychainrag
else
    # 无tmux时顺序启动
    uvicorn ui.backend.main:app --host 0.0.0.0 --port 8000 &
    tail -f logs/context_assembly.log
fi

# 打开浏览器（延迟确保服务启动）
(sleep 3 && open "http://localhost:8888?mode=${MODE}&rounds=${ROUNDS:-}") &
9.3.2 Mac OS适配：zsh脚本与终端分屏（Web UI + Terminal日志）

适配要点：
使用zsh语法（关联数组、进程替换），确保与Mac默认shell兼容。
使用osascript或tmux实现终端分屏，左侧Web服务，右侧日志监控。
使用open命令自动打开Safari/Chrome访问Web UI。
捕获SIGINT信号（Ctrl+C），优雅停止所有子进程（FastAPI、Docker容器、日志监控）。
9.3.3 启动流程：数据初始化→RAG索引构建→服务启动→浏览器打开

启动时序：
环境检查（0-5s）：检查uv、Docker、Python 3.11。
依赖安装（5-30s）：使用uv安装Python依赖（首次运行）。
数据生成（30-60s）：生成合成数据（100批次，5000订单）。
索引构建（60-120s）：构建BM25、HNSW、IVF-PQ索引。
服务启动（120-125s）：启动FastAPI后端与React前端。
浏览器打开（125s+）：自动打开http://localhost:8888。
优化策略：
懒加载：数据与索引仅在首次运行时生成，后续启动复用（启动时间<10s）。
并行构建：三路索引并行构建，缩短初始化时间。
10. 文档体系与知识传递

10.1 README.md（面试官导向）

10.1.1 架构理念阐述：RAG可治理性、渐进式披露、Manus记忆

核心段落：
本项目展示了可治理RAG（Governable RAG）的完整实现，通过多路召回（BM25+HNSW+IVF-PQ）与RFF融合确保检索准确性，同时引入引用溯源机制使每个LLM输出均可追溯至原始数据源。为解决大模型上下文窗口限制，我们实现了渐进式披露（Progressive Disclosure）架构：初始仅加载工具元数据（50 tokens/工具），LLM决策后动态加载详细定义（500 tokens/工具），相比全量加载节省90%以上Context空间。记忆管理借鉴Manus AI理念，构建短期（100+轮对话）、长期（跨会话摘要）、永久（知识库）三层架构，并支持Disk-offload持久化。
10.1.2 技术实现详解：bm25/rff/hnsw/ivf-pq的融合策略

技术细节：
BM25：使用rank-bm25库，k1=1.5，b=0.75，针对SKU编码与供应商名称优化。
HNSW：使用FAISS，M=16，efConstruction=200，支持10万级向量毫秒级检索。
IVF-PQ：nlist=4096，m=16，压缩比192:1，适用于百万级历史数据。
RFF：通过随机傅里叶特征将异构分数（BM25/余弦/L2）映射到统一空间，实现非线性融合。
10.1.3 运行指南与演示脚本：快速验证项目功能

快速开始：
bash

复制
# 1. 克隆仓库
git clone https://github.com/yourusername/SupplyChainRAG.git
cd SupplyChainRAG

# 2. 运行入口脚本（替换your_api_key）
./entry.sh your_api_key --rounds 5

# 3. 自动打开浏览器，观察轮次模式演示
验证清单：
[ ] Terminal显示Context组装日志（BM25/HNSW召回分数）。
[ ] Web UI展示三轮对话：意图分析→RAG检索→工具调用。
[ ] 检查Docker沙箱执行记录（docker ps -a）。
[ ] 验证引用溯源（点击回答中的引用标记查看原文）。
10.2 STUDY.md（学习者导向）

10.2.1 文件级详解：每个Python模块的设计逻辑与修改点

模块映射：
表格

复制
文件路径	核心功能	面试考点	修改建议
rag/bm25_retriever.py	稀疏检索实现	关键词匹配、TF-IDF优化	调整k1/b参数观察召回率变化
rag/hnsw_retriever.py	图索引实现	分层导航、ef参数调优	修改M值观察构建时间与查询速度权衡
context/progressive_disclosure.py	渐进式披露逻辑	分层加载、Token预算	调整L1/L2/L3的阈值观察Context占用
tools/tool_executor.py	Docker沙箱执行	安全隔离、资源限制	修改内存限制观察OOM处理
memory/short_term.py	短期记忆管理	滑动窗口、摘要压缩	调整窗口大小观察长对话稳定性
10.2.2 技术点映射：代码如何体现渐进式披露、Context工程

代码走读路径：
渐进式披露：从context/assembler.py的assemble_context()函数开始，观察如何根据disclosure_level参数分层加载数据。
RAG融合：阅读rag/rff_fusion.py的fuse()函数，理解如何将BM25/HNSW/IVF-PQ分数通过RFF映射到统一空间。
记忆管理：查看memory/offload.py的offload_to_disk()函数，理解Manus-like的持久化机制。
10.2.3 面试准备指南：关键概念的解释话术与代码走读路径

高频问题与回答：
Q: 如何解决大模型上下文窗口限制？
A: 我们采用渐进式披露策略。以工具调用为例，传统方式一次性加载所有工具定义（50个工具×4,500 tokens=225,000 tokens），远超128K窗口。我们的方案分三层：L1仅加载工具名称与描述（50×100=5,000 tokens），LLM确认使用某工具后，L2加载该工具的详细Schema（500 tokens），L3按需加载Best-examples。这样初始Context仅需5,000 tokens，节省97%空间。
Q: 如何确保RAG检索的准确性？
A: 我们实现多路召回+融合策略。BM25擅长精确匹配（SKU编码），HNSW擅长语义匹配（自然语言描述），IVF-PQ适合大规模历史数据。通过RFF（Random Fourier Features）将三路分数映射到统一空间进行加权融合（权重通过验证集调优），相比单一算法，Recall@10提升15-20%。同时引入引用溯源，每个chunk标记来源算法与置信度，确保可验证性。
代码走读建议：
从entry.sh开始，理解启动流程与环境配置。
阅读rag/retriever.py，理解多路召回的 orchestration。
重点研究context/progressive_disclosure.py，掌握分层加载逻辑。
查看tools/skill_manager.py，理解Skills的动态加载机制。
10.3 代码注释与文档生成

10.3.1 关键算法注释：RAG召回、Context组装、记忆管理

注释规范：
算法原理：在函数Docstring中说明算法来源（如"HNSW: Malkov et al., 2016"）。
参数说明：解释每个超参数的业务含义（如"efSearch: 查询时搜索深度，增大提高召回但增加延迟"）。
复杂度分析：标注时间/空间复杂度（如"BM25检索: O(N) N为文档数，实际因倒排索引优化为O(V) V为查询词项数"）。
10.3.2 架构决策记录（ADR）：技术选型的权衡与理由

ADR示例：
标题：选择FAISS而非Pinecone作为向量数据库
背景：需要支持BM25、HNSW、IVF-PQ多种索引算法，且要求本地部署（面试场景无网络依赖）。
选项：
Pinecone：托管服务，易用但需网络，不支持IVF-PQ。
Milvus：功能丰富但部署复杂。
FAISS：Facebook开源，支持所有所需算法，纯本地，C++底层性能高。
决策：选择FAISS。
后果：
正面：零网络依赖，支持IVF-PQ量化，性能极高。
负面：需自行管理索引持久化，无自动扩缩容。
11. 验证与测试策略

11.1 功能验证

11.1.1 RAG准确性测试：引用召回率与答案相关性评估

测试方法：
合成查询集：生成100个供应链相关查询（如"查询批次A生产进度"、"评估供应商X风险"）。
人工标注：标注每个查询的相关文档（Golden Set）。
指标计算：
Recall@K：Top-K结果中包含相关文档的比例（目标>90%）。
NDCG@K：考虑排序质量的相关性指标（目标>0.85）。
引用准确率：LLM生成回答中的引用是否确实支持该陈述（目标>95%）。
11.1.2 渐进式披露验证：Context窗口使用效率与信息完整性

对比实验：
基线组：一次性加载所有RAG结果与工具定义（全量加载）。
实验组：使用渐进式披露（分层加载）。
评估指标：
Token效率：初始Context占用（实验组应<基线组30%）。
信息完整性：LLM回答的准确率（实验组不应低于基线组5%）。
延迟：端到端响应时间（实验组应更快，因初始传输数据少）。
11.1.3 长对话稳定性：100+轮对话的记忆一致性与性能

压力测试：
模拟100轮连续对话，每轮包含用户查询、RAG检索、工具调用。
监控指标：
记忆一致性：第100轮是否能正确引用第1轮提到的批次号（目标>95%准确率）。
Context溢出：是否发生Token超出限制错误（目标0次）。
性能衰减：第100轮响应时间 vs 第1轮（目标延迟增加<50%）。
11.2 技术约束检查

11.2.1 编译与运行时错误：静态类型检查与异常处理

检查清单：
[ ] 使用mypy --strict进行静态类型检查，确保无Any类型滥用。
[ ] 所有异步函数正确标注async/await。
[ ] 关键路径（RAG检索、工具执行）添加try-except块，捕获异常并记录日志。
[ ] Docker沙箱执行添加超时控制（timeout=30s），防止死循环。
11.2.2 依赖兼容性：uv锁定版本与Python 3.11特性验证

验证方法：
在干净环境（Docker容器）中运行uv sync，确保lock文件包含所有依赖。
验证Python 3.11特性使用（如match-case语法、list[str]类型提示）。
检查依赖许可证，确保无GPL等传染性许可证（优先MIT/Apache）。
11.2.3 API集成测试：Kimi SDK的真实调用与错误重试

测试用例：
正常调用：验证Kimi API Key有效，能正常返回结果。
错误处理：模拟API限流（429错误），验证指数退避重试机制（Retry: 1s, 2s, 4s）。
长上下文：测试128K tokens输入，确保无截断错误。
工具调用：验证Function Calling格式正确，参数能正确传递给Docker沙箱。