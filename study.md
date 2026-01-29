# SupplyChainRAG 深度源码解析

> 本文档面向希望深入理解 Agent 架构、准备技术面试的开发者。通过逐行解析核心代码，让你能够自信地向面试官解释每一个设计决策。

---

## 目录

1. [项目整体架构](#1-项目整体架构)
2. [核心数据模型 (models.py)](#2-核心数据模型-modelspy)
3. [Agent 编排器 (orchestrator.py)](#3-agent-编排器-orchestratorpy)
4. [上下文组装器 (assembler.py)](#4-上下文组装器-assemblerpy)
5. [RAG 检索系统](#5-rag-检索系统)
6. [记忆系统](#6-记忆系统)
7. [面试常见问题](#7-面试常见问题)

---

## 1. 项目整体架构

### 1.1 目录结构解析

```
src/
├── agent/              # Agent 核心
│   ├── orchestrator.py # 编排器 (核心协调者)
│   └── llm_client.py   # Kimi API 封装
├── context/            # 上下文工程
│   ├── assembler.py    # 上下文组装器
│   ├── token_budget.py # Token 预算管理
│   └── progressive_disclosure.py  # 渐进式披露
├── rag/                # RAG 检索
│   ├── retriever.py    # 统一检索入口
│   ├── bm25_retriever.py           # BM25 实现
│   ├── hnsw_pure.py    # 纯 Python HNSW
│   ├── ivf_pq_pure.py  # 纯 Python IVF-PQ
│   └── rff_fusion.py   # RFF 融合算法
├── memory/             # 记忆系统
│   ├── short_term.py   # 短期记忆
│   ├── long_term.py    # 长期记忆
│   └── offload.py      # 磁盘卸载
├── tools/              # 工具系统
│   ├── skill_manager.py
│   └── tool_executor.py
└── ui/                 # Web 界面
    ├── backend.py      # FastAPI 后端
    └── backend_demo.py # Demo 模式
```

### 1.2 关键设计模式

**模式 1：Pipeline 管道模式**
```python
# orchestrator.py 中的 process() 方法
async def process(self, query: str) -> AgentResponse:
    # 8 个明确的步骤，每个步骤有明确输入输出
    intent = await self._classify_intent(query)      # Step 1
    rag_results = self._retrieve_rag(query)          # Step 2
    memories = self._retrieve_memory(query)          # Step 3
    skills = self._match_skills(query)               # Step 4
    context = self._assemble_context(...)            # Step 5
    llm_response = await self._generate(context)     # Step 6
    tools = self._execute_tools(...)                 # Step 7
    return self._build_response(...)                 # Step 8
```

**模式 2：Strategy 策略模式**
```python
# retriever.py 中根据 query_type 选择不同权重
if query_type == "exact_lookup":
    weights = {"BM25": 0.6, "HNSW": 0.3, "IVF_PQ": 0.1}
elif query_type == "semantic_search":
    weights = {"BM25": 0.1, "HNSW": 0.6, "IVF_PQ": 0.3}
```

**模式 3：Builder 构建者模式**
```python
# assembler.py 中逐步构建上下文
assembler = ContextAssembler()
assembler.start_assembly()
assembler.add_system_prompt(...)
assembler.add_rag_results(...)
assembler.add_user_query(...)
context, log = assembler.finalize()
```

---

## 2. 核心数据模型 (models.py)

### 2.1 为什么用 Pydantic？

```python
from pydantic import BaseModel, Field

class RAGResult(BaseModel):
    doc_id: str = Field(..., description="Source document identifier")
    content: str = Field(..., description="Retrieved text content")
    confidence: float = Field(..., ge=0, le=1)  # 自动校验范围
```

**面试要点**：
- Pydantic 提供运行时类型检查，比 Python 原生类型提示更强
- `Field(..., ge=0, le=1)` 自动验证 confidence 必须在 [0,1] 区间
- 自动生成 JSON Schema，方便前后端对接

### 2.2 RAGResult 详解

```python
class RAGResult(BaseModel):
    doc_id: str
    content: str
    retrieval_algo: RetrievalAlgorithm  # Enum: BM25/HNSW/IVF_PQ/RFF_FUSION
    raw_score: float                    # 算法原始分数
    normalized_score: float             # 归一化到 [0,1]
    confidence: float                   # 综合置信度
    
    # 为什么分离这三个分数？
    # raw_score: BM25可能是2.5, HNSW可能是0.89，不可直接比较
    # normalized_score: 各自归一化到 [0,1]，用于单算法排序
    # confidence: 经过 RFF 融合后的最终分数
```

**面试问题**：为什么需要三个不同的分数字段？
**答案**：不同检索算法的分数分布不同（BM25 是 unbounded，向量相似度是 [0,1]），必须先归一化才能融合。

### 2.3 ContextChunk - 上下文的最小单元

```python
class ContextChunk(BaseModel):
    chunk_type: Literal["system", "rag", "memory", "tool", "user"]
    content: str
    tokens: int
    priority: int = Field(default=3, ge=0, le=3)  # 0最高，3最低
    source_id: str | None = None
    source_metadata: dict[str, Any] = Field(default_factory=dict)
```

**设计意图**：
- `priority` 字段用于预算不足时的淘汰决策
- `source_metadata` 记录来源，用于审计追溯
- `chunk_type` 用于最终渲染时的 XML 标签选择

---

## 3. Agent 编排器 (orchestrator.py)

### 3.1 AgentOrchestrator 类初始化

```python
class AgentOrchestrator:
    def __init__(self, session_id: str | None = None):
        self.session_id = session_id or f"sess_{datetime.now():%Y%m%d_%H%M%S}"
        
        # 核心组件初始化
        self.retriever = UnifiedRetriever()          # RAG 检索
        self.memory_manager = MemoryManager(session_id)  # 记忆
        self.skill_manager = get_skill_manager()     # 工具
        self.tool_executor = get_tool_executor()     # 执行器
        self.llm_client = get_kimi_client()          # LLM API
```

**面试要点**：为什么要用函数（get_skill_manager）而不是直接实例化？
**答案**：使用单例模式管理全局资源，避免重复加载 embedding 模型等大资源。

### 3.2 process() 方法逐行解析

```python
async def process(self, query: str, mode: str = "standard") -> AgentResponse:
    start_time = time.time()
    self.round_counter += 1
```

**Step 1: 意图分类**
```python
intent = await self.llm_client.classify_intent(query)
print(f"[Agent] Intent: {intent.get('primary_intent')} (confidence: {intent.get('confidence', 0):.2f})")
```
- 输出示例：`{"primary_intent": "inventory_query", "confidence": 0.92, "query_type": "exact_lookup"}`
- `query_type` 用于后续 RAG 权重调整

**Step 2: RAG 检索**
```python
query_type = intent.get("query_type", "hybrid")
rag_results, rag_log = self.retriever.retrieve(query, top_k=5, query_type=query_type)
```
- 为什么返回 tuple？结果是 list，日志是 log 对象，分开便于调试

**Step 3: 记忆检索**
```python
memories = self.memory_manager.retrieve_relevant_memories(query)
short_term_memories = memories.get("short_term", [])
long_term_memories = memories.get("long_term", [])
```
- 三级记忆：Short-term（当前会话）、Long-term（历史会话）、Permanent（知识库）

**Step 4: 工具匹配**
```python
matched_skills = self.skill_manager.match_skills(query, top_k=3)
print(f"[Agent] Matched {len(matched_skills)} skills: {[s[0].name for s in matched_skills]}")
```
- 返回的是 list[tuple[SkillDefinition, float]]，即（技能定义，匹配分数）

**Step 5: 上下文组装（核心）**
```python
assembler = ContextAssembler()
assembler.start_assembly(query_type=query_type)

# P0 - 固定最高优先级
system_prompt = self._build_system_prompt(matched_skills)
assembler.add_system_prompt(system_prompt, version="2.3")

# P1 - 短期记忆
if short_term_memories:
    assembler.add_short_term_memory(memory_entries, max_turns=5)

# P1 - RAG 结果
if rag_results:
    assembler.add_rag_results(rag_results, level="L2")

# P2 - 工具索引
if matched_skills:
    assembler.add_skills_index([s[0] for s in matched_skills])

# P0 - 用户查询（最后添加，保证在上下文末尾）
assembler.add_user_query(query)

# 最终组装
context, assembly_log = assembler.finalize()
```

**面试要点**：为什么用户查询最后添加？
**答案**：LLM 对上下文末尾的信息更敏感，把用户问题放在最后可以强调当前任务。

**Step 6: LLM 生成**
```python
llm_response = await self.llm_client.generate_with_rag(query=query, context=context)
content = llm_response.get("content", "")
```

**Step 7: 工具执行（条件触发）**
```python
tool_calls = []
if matched_skills and matched_skills[0][1] > 0.8:  # 置信度 > 0.8
top_skill = matched_skills[0][0]
    if top_skill.autonomy_level.value >= 2:  # 自治等级 >= 2
        tool_result = self.tool_executor.execute(...)
        tool_calls.append(tool_result)
```

**Step 8: 构建响应**
```python
response = AgentResponse(
    response_id=f"resp-{uuid.uuid4().hex[:8]}",
    session_id=self.session_id,
    content=content,
    reasoning=f"Intent: {intent.get('primary_intent')}, RAG: {len(rag_results)} results",
    citations=[...],
    risk_level="low" if not tool_calls else "medium",
    requires_approval=any(t.status == "pending" for t in tool_calls),
)
```

### 3.3 RoundModeOrchestrator - 用于演示的子类

```python
class RoundModeOrchestrator(AgentOrchestrator):
    """扩展编排器，支持分步骤演示"""
    
    async def execute_round(self, query: str, round_idx: int) -> dict:
        """执行单轮，捕获中间状态用于 UI 展示"""
        state = {
            "round": round_idx,
            "query": query,
            "steps": [],
        }
        
        # 每步都记录完整状态
        intent = await self.llm_client.classify_intent(query)
        state["steps"].append({"name": "intent_analysis", "intent": intent})
        
        rag_results, rag_log = self.retriever.retrieve(query, top_k=5)
        state["steps"].append({"name": "rag_retrieval", "results": [...]})
        
        return state
```

---

## 4. 上下文组装器 (assembler.py)

### 4.1 核心问题：为什么需要专门的组装器？

**面试答案**：
1. **Token 预算有限**：LLM 上下文窗口有限（8K/32K），不能塞入所有信息
2. **信息优先级不同**：系统指令 > 高置信 RAG > 低置信 RAG > 示例
3. **需要审计追溯**：每个 chunk 怎么来的、多少 tokens，都需要记录

### 4.2 ContextAssembler 类结构

```python
class ContextAssembler:
    def __init__(self):
        self.budget_manager = DynamicBudgetManager()
        self.disclosure_manager = ProgressiveDisclosureManager()
        
        # 组装状态
        self.budget: TokenBudget | None = None
        self.chunks: list[ContextChunk] = []
        self.assembly_log: ContextAssemblyLog | None = None
```

### 4.3 start_assembly() - 初始化预算

```python
def start_assembly(self, query_type: str = "general", max_tokens: int | None = None):
    self.budget = self.budget_manager.create_budget(query_type)
    if max_tokens:
        self.budget.max_tokens = max_tokens
    
    self.assembly_log = ContextAssemblyLog(
        assembly_id=f"ctx-{uuid.uuid4().hex[:8]}",
        timestamp=datetime.now(),
        max_tokens=self.budget.max_tokens,
    )
```

**面试问题**：为什么 budget 和 assembly_log 是 Optional？
**答案**：必须在 start_assembly() 后才能使用，通过类型系统强制调用顺序。

### 4.4 add_system_prompt() - 添加系统提示

```python
def add_system_prompt(self, prompt: str, version: str = "2.3") -> bool:
    tokens = self.budget.estimate_tokens(prompt)
    
    chunk = ContextChunk(
        chunk_type="system",
        content=prompt,
        tokens=tokens,
        priority=0,  # P0 最高优先级
        source_id=f"system-prompt-{version}",
    )
    
    self.budget.allocate(tokens, 0, "system_prompt")
    self.chunks.append(chunk)
    
    self.assembly_log.steps.append({
        "step": "add_system_prompt",
        "tokens": tokens,
        "priority": 0,
        "description": f"System prompt v{version}",
    })
```

### 4.5 add_rag_results() - 核心逻辑

```python
def add_rag_results(self, results: list[RAGResult], min_confidence: float = 0.7):
    for i, result in enumerate(results):
        # 动态分配优先级：前3个高置信度 = P1，其他 = P3
        if result.confidence >= min_confidence and i < 3:
            priority = 1
        else:
            priority = 3
        
        # 创建带引用的内容
        citation = f"[Source: {result.doc_id}, Confidence: {result.confidence:.2f}]"
        content = f"{citation}\n{result.content[:400]}..."
        
        tokens = self.budget.estimate_tokens(content)
        
        # 预算检查
        if not self.budget.can_allocate(tokens, priority):
            if priority == 3:
                continue  # P3 直接跳过
            # P1 尝试截断
            content = f"{citation}\n{result.content[:200]}..."
            tokens = self.budget.estimate_tokens(content)
        
        if self.budget.allocate(tokens, priority, f"rag_result_{i}"):
            chunk = ContextChunk(
                chunk_type="rag",
                content=content,
                tokens=tokens,
                priority=priority,
                source_id=result.doc_id,
                source_metadata={
                    "doc_type": result.doc_type,
                    "confidence": result.confidence,
                    "retrieval_algo": result.retrieval_algo.value,
                },
            )
            self.chunks.append(chunk)
```

**面试要点**：
1. **优先级动态分配**：不是固定优先级，而是基于置信度和排名
2. **自适应截断**：预算不足时，P1 内容从 400 字符截断到 200 字符
3. **完整元数据**：source_metadata 记录所有来源信息，用于审计

### 4.6 finalize() - 最终组装

```python
def finalize(self) -> tuple[str, ContextAssemblyLog]:
    # 按优先级排序
    sorted_chunks = sorted(self.chunks, key=lambda c: c.priority)
    
    # 根据 chunk_type 添加 XML 标签
    sections = []
    for chunk in sorted_chunks:
        if chunk.chunk_type == "system":
            sections.append(f"<system>\n{chunk.content}\n</system>")
        elif chunk.chunk_type == "rag":
            sections.append(f"<reference>\n{chunk.content}\n</reference>")
        elif chunk.chunk_type == "user":
            sections.append(f"<user>\n{chunk.content}\n</user>")
        # ...
    
    final_context = "\n\n".join(sections)
    
    # 更新日志
    self.assembly_log.used_tokens = self.budget.total_used
    self.assembly_log.remaining_tokens = self.budget.remaining
    self.assembly_log.chunks = sorted_chunks
    
    return final_context, self.assembly_log
```

**输出示例**：
```xml
<system>
你是应援物品供应链智能助手...
</system>

<reference>
[Source: INV-001, Confidence: 0.95]
灯牌SKU-LP-001库存: 850件
</reference>

<user>
查询灯牌SKU-LP-001的库存情况
</user>
```

---

## 5. RAG 检索系统

### 5.1 UnifiedRetriever - 统一入口

```python
class UnifiedRetriever:
    def __init__(self):
        # 三引擎并行
        self.bm25_retriever = BM25Retriever()
        self.hnsw_retriever = PureHNSWRetriever()      # 纯 Python
        self.ivf_pq_retriever = PureIVFPQRetriever()  # 纯 Python
        self.rff_fusion = RFFFusion()
```

### 5.2 retrieve() 方法详解

```python
def retrieve(self, query: str, top_k: int = 5, query_type: str = "hybrid"):
    # Step 1: 根据查询类型选择权重
    if query_type == "exact_lookup":
        weights = {"BM25": 0.6, "HNSW": 0.3, "IVF_PQ": 0.1}
    elif query_type == "semantic_search":
        weights = {"BM25": 0.1, "HNSW": 0.6, "IVF_PQ": 0.3}
    else:  # hybrid
        weights = {"BM25": 0.3, "HNSW": 0.4, "IVF_PQ": 0.3}
    
    # Step 2: 编码查询
    query_embedding = self.vectorizer.encode([query])[0]
    
    # Step 3: 三路并行检索
    bm25_results = self.bm25_retriever.search(query, top_k=top_k * 2)
    hnsw_results = self.hnsw_retriever.search(query_embedding, top_k=top_k * 2)
    ivf_pq_results = self.ivf_pq_retriever.search(query_embedding, top_k=top_k * 2)
    
    # Step 4: RFF 融合
    fused_results = self.rff_fusion.fuse([
        (bm25_results, weights["BM25"]),
        (hnsw_results, weights["HNSW"]),
        (ivf_pq_results, weights["IVF_PQ"]),
    ])
    
    return fused_results[:top_k]
```

### 5.3 为什么需要 RFF 融合？

**面试问题**：直接加权求和不行吗？

**答案**：
```python
# 问题：不同算法的分数分布不同
BM25_score = 2.5        # unbounded, 可能 0-10
HNSW_score = 0.89       # cosine similarity, 0-1
IVF_PQ_score = 0.75     # approximate distance, 0-1

# 错误：直接加权
fused = 0.3 * 2.5 + 0.4 * 0.89 + 0.3 * 0.75  # BM25 主导结果

# 正确：RFF 映射到同一空间
# 1. 各自归一化到 [0,1]
# 2. 用 Random Fourier Features 映射到高维空间
# 3. 在高维空间做加权平均
```

### 5.4 PureHNSWRetriever - 纯 Python HNSW

```python
class HNSWNode:
    """HNSW 图节点"""
    def __init__(self, node_id: int, vector: np.ndarray, level: int):
        self.node_id = node_id
        self.vector = vector
        self.level = level
        self.connections: dict[int, list[int]] = {}  # level -> list of neighbor ids

class PureHNSWRetriever:
    def __init__(self, dimension: int, m: int = 16, ef_construction: int = 200):
        self.dimension = dimension
        self.m = m  # 每层最大连接数
        self.ef_construction = ef_construction
        self.nodes: list[HNSWNode] = []
        self.entry_point: int = -1
        self.max_level: int = 0
    
    def _random_level(self) -> int:
        """随机分配层级，服从指数分布"""
        level = 0
        while random.random() < 0.5 and level < 16:
            level += 1
        return level
    
    def search(self, query: np.ndarray, top_k: int = 10) -> list[RAGResult]:
        """分层贪婪搜索"""
        # 从顶层开始
        curr_idx = self.entry_point
        for level in range(self.max_level, 0, -1):
            # 在当前层贪婪搜索最近的邻居
            curr_idx = self._search_layer(query, curr_idx, 1, level)[0][1]
        
        # 在第 0 层搜索 top_k
        return self._search_layer(query, curr_idx, top_k, 0)
```

**面试要点**：
- HNSW = Hierarchical Navigable Small World，分层可导航小世界
- 核心思想：上层稀疏图做「高速公路」，下层密集图做「精确搜索」
- 时间复杂度：O(log N)，比暴力搜索 O(N) 快得多

---

## 6. 记忆系统

### 6.1 三级记忆架构

```
┌─────────────────────────────────────────────────────────────┐
│                    MemoryManager                            │
├──────────────┬────────────────┬─────────────────────────────┤
│ Short-term   │ Long-term      │ Permanent                   │
│ (当前会话)    │ (历史会话)      │ (知识库)                    │
├──────────────┼────────────────┼─────────────────────────────┤
│ 3.2K tokens  │ Vector DB      │ Pre-defined                 │
│ In-memory    │ Semantic search│ Immutable                   │
│ Session scope│ Cross-session  │ Global                      │
└──────────────┴────────────────┴─────────────────────────────┘
```

### 6.2 ShortTermMemory - 滑动窗口 + Token 限制

```python
class ShortTermMemory:
    def __init__(self, session_id: str, max_tokens: int = 3200):
        self.session_id = session_id
        self.max_tokens = max_tokens
        self.entries: list[MemoryEntry] = []
        self.current_tokens = 0
    
    def add_entry(self, content: str, source: str) -> MemoryEntry:
        entry = MemoryEntry(
            memory_id=f"stm-{len(self.entries)}",
            content=content,
            tokens=self._estimate_tokens(content),
        )
        
        # 检查预算，必要时删除最老的
        while self.current_tokens + entry.tokens > self.max_tokens:
            removed = self.entries.pop(0)
            self.current_tokens -= removed.tokens
        
        self.entries.append(entry)
        self.current_tokens += entry.tokens
        return entry
```

### 6.3 Disk-offload 策略

```python
class DiskOffloadManager:
    """当短期记忆超限时，自动卸载到磁盘"""
    
    def check_and_offload(self, short_term: ShortTermMemory):
        if short_term.current_tokens > self.threshold:
            # 1. 摘要最老的对话轮次
            old_entries = short_term.entries[:5]
            summary = self._summarize(old_entries)
            
            # 2. 保存到磁盘
            self._save_to_disk(summary)
            
            # 3. 从内存移除
            for entry in old_entries:
                short_term.entries.remove(entry)
```

---

## 7. 面试常见问题

### Q1: 为什么不用 LangChain/LlamaIndex？

**A**: 
1. **可控性**：框架封装了太多黑盒，我们需要精确控制每个 token 的去向
2. **轻量**：框架通常引入 50+ 依赖，我们只需要 12 个
3. **学习价值**：自己实现才能真正理解 RAG 的每个环节

### Q2: Token 预算耗尽时怎么办？

**A**: 三级降级策略：
1. **截断**：P1 RAG 结果从 400 字符截断到 200 字符
2. **跳过**：P3 低置信度结果直接丢弃
3. **压缩**：使用 LLM 对历史对话做摘要

### Q3: 如何保证 RAG 结果的可靠性？

**A**: 三重保障：
1. **置信度过滤**：低于 0.7 的结果降级到 P3
2. **来源追溯**：每个 chunk 记录 doc_id、retrieval_algo、raw_score
3. **人工审批**：高风险工具调用需人工确认

### Q4: 为什么选择 FastAPI 而不是 Flask？

**A**: 
1. **异步原生**：`async/await` 支持高并发 SSE 流
2. **类型安全**：Pydantic 模型自动校验
3. **自动文档**：Swagger UI 自动生成

### Q5: 如何评估这个 Agent 的效果？

**A**: 三个维度：
1. **检索指标**：Recall@K、NDCG、MRR
2. **生成指标**：Answer Relevance、Faithfulness（基于 RAGAs）
3. **业务指标**：Token 消耗/次、平均延迟、人工介入率

---

## 附录：核心代码速查

### 启动流程
```python
# 1. 初始化 Orchestrator
orchestrator = AgentOrchestrator(session_id="demo")

# 2. 处理查询
response = await orchestrator.process("查询库存")

# 3. 获取上下文组装日志
print(response.tokens_used)  # {'prompt': 1200, 'completion': 350}
```

### Context Assembler 使用
```python
assembler = ContextAssembler()
assembler.start_assembly(query_type="hybrid")

assembler.add_system_prompt("你是助手...")
assembler.add_rag_results(results, level="L2")
assembler.add_user_query("查询")

context, log = assembler.finalize()
print(f"Used: {log.used_tokens}/{log.max_tokens}")
```

### RAG 检索
```python
retriever = UnifiedRetriever()
retriever.load_indices("data/indices")

results, log = retriever.retrieve("查询", top_k=5, query_type="exact_lookup")
for r in results:
    print(f"{r.doc_id}: {r.confidence:.2f} ({r.retrieval_algo})")
```

---

*文档版本: v1.0 | 最后更新: 2026-01-29*
