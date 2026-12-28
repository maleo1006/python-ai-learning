---
tags:
  - Python
  - FastAPI
  - RAG
  - 大模型
  - 向量检索
  - Embedding
  - 项目实战
---
# Py20 - 项目五：RAG 知识库问答系统（检索增强生成全流程）

> phase2 验收项目：基于 **RAG（Retrieval-Augmented Generation，检索增强生成）** 的知识库问答系统。上传文档 → 切分 → 向量化 → 存储 → 语义检索 → 拼 Prompt → 大模型基于资料回答并标注来源，支持流式输出。核心一句话：**大模型不背所有知识，回答前先去知识库检索相关片段，只基于查到的内容作答，不知道就明说，不编造。**

## 一、RAG 核心思想与完整流程

```
用户提问
  ↓ 问题向量化（Embedding）
  ↓ 余弦相似度检索（从知识库取 Top K 相关片段）
  ↓ Prompt 拼接（系统提示 + 检索内容 + 用户问题）
  ↓ 大模型生成回答（基于检索内容，标注来源，防幻觉）
  ↓ 流式输出回答
```

**为什么需要 RAG：** 大模型参数里记不住、也不该记住你的私有资料；RAG 把"外部知识"在回答前临时检索出来喂给模型，回答有据可依，还能引用来源。

## 二、技术栈与三入口

**技术栈：** FastAPI（后端 API）+ Streamlit（前端界面）+ 通义千问（qwen 对话模型 + text-embedding-v3 向量模型）+ numpy 实现余弦相似度 + JSON 文件存向量。

**三个运行入口：**

| 入口 | 命令 | 说明 |
|---|---|---|
| Streamlit 前端 | `streamlit run streamlit_app.py` | 浏览器操作界面，上传文档、聊天 |
| FastAPI 后端 | `uvicorn app.main:app --reload` | RESTful API，`/docs` 看 Swagger 文档 |
| 命令行 | `python cli.py` | 终端交互测试 |

### 后端入口与 CORS

```python
app = FastAPI(title=settings.APP_NAME, description="基于 RAG 的知识库问答系统 API", version="1.0.0")

# CORS 跨域配置（前端调用需要）
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],      # 开发阶段允许所有，生产环境限制具体域名
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(knowledge.router)
app.include_router(chat.router)
```

- 前端（Streamlit / 浏览器）和后端不同端口时要解决跨域，`CORSMiddleware` 统一放行
- 生产环境 `allow_origins` 要改成具体域名，不要保持 `*`

## 三、配置 config.py

```python
class Settings(BaseSettings):
    DASHSCOPE_API_KEY: str = os.getenv("DASHSCOPE_API_KEY", "")
    BASE_URL: str = os.getenv("BASE_URL", "https://dashscope.aliyuncs.com/compatible-mode/v1")
    EMBEDDING_MODEL: str = os.getenv("EMBEDDING_MODEL", "text-embedding-v3")
    CHAT_MODEL: str = os.getenv("CHAT_MODEL", "qwen-turbo")

    CHUNK_SIZE: int = 500        # 每个文本块大小（字符数）
    CHUNK_OVERLAP: int = 65      # 相邻块重叠字符数
    TOP_K: int = 3               # 检索返回最相关的前 K 个块
    TEMPERATURE: float = 0.3      # 生成温度（RAG 用低温度，回答更确定）
```

- API Key、模型名走环境变量；切分大小、重叠、TopK、温度都是可调参数
- RAG 场景温度调低（0.3），减少自由发挥，回答更贴近资料

## 四、文档加载 document_loader

```python
class DocumentLoader:
    SUPPORTED_EXTENSIONS = {'.txt', '.md'}

    @staticmethod
    def load_file(file_path: str) -> str:
        ext = os.path.splitext(file_path)[1].lower()
        if ext not in DocumentLoader.SUPPORTED_EXTENSIONS:
            raise ValueError(f"不支持的文件格式: {ext}")
        try:
            with open(file_path, 'r', encoding='utf-8') as f:
                return f.read()
        except UnicodeDecodeError:
            # utf-8 解码失败回退 gbk（Windows 文件常见）
            with open(file_path, 'r', encoding='gbk') as f:
                return f.read()

    @staticmethod
    def load_directory(dir_path): ...   # 批量加载目录下支持的文件
```

- 只支持 `.txt` / `.md`；编码先按 utf-8 读，失败回退 gbk
- `load_directory` 遍历目录，返回 `[{"source": 文件名, "content": 文本}, ...]`

## 五、文本切分 text_splitter

长文档不能整篇丢给模型，要切成带编号的小块（chunk）：

```python
class TextSplitter:
    def __init__(self, chunk_size=500, chunk_overlap=65):
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap

    def split(self, text: str, source: str = ""):
        # 先按换行分段落，避免把一句话切断
        paragraphs = [p.strip() for p in text.split('\n') if p.strip()]
        chunks, current_chunk, chunk_index = [], "", 0
        for para in paragraphs:
            if len(current_chunk) + len(para) + 1 > self.chunk_size and current_chunk:
                chunks.append({"id": ..., "text": current_chunk.strip(),
                               "source": source, "chunk_index": chunk_index})
                chunk_index += 1
                # 保留重叠：取当前块末尾 overlap 个字符作为下一块开头
                if self.chunk_overlap > 0 and len(current_chunk) > self.chunk_overlap:
                    current_chunk = current_chunk[-self.chunk_overlap:] + "\n" + para
                else:
                    current_chunk = para
            else:
                current_chunk = current_chunk + "\n" + para if current_chunk else para
        ...
        return chunks
```

**切分策略：**
- 先按段落分，再按大小攒块，尽量不切断句子
- `chunk_overlap` 重叠：相邻块共享一小段文本，避免上下文在切分点断裂
- 每个块带 `id / text / source / chunk_index`，来源可追溯

## 六、向量化 embedding

把文本转成数值向量，语义相近的文本向量距离也近：

```python
class EmbeddingService:
    def __init__(self):
        self.client = OpenAI(api_key=settings.DASHSCOPE_API_KEY, base_url=settings.BASE_URL)
        self.model = settings.EMBEDDING_MODEL

    def embed(self, text: str) -> list:
        response = self.client.embeddings.create(model=self.model, input=text)
        return response.data[0].embedding

    def embed_batch(self, texts: list) -> list:
        # 批量向量化，省 API 调用次数；通义批量一次最多 25 条，分批处理
        batch_size = 25
        all_embeddings = []
        for i in range(0, len(texts), batch_size):
            batch = texts[i:i + batch_size]
            response = self.client.embeddings.create(model=self.model, input=batch)
            all_embeddings.extend([item.embedding for item in response.data])
        return all_embeddings
```

- 单条 `embed`，批量 `embed_batch`；批量按 25 条分批，减少请求次数

## 七、向量存储 vector_store

学习阶段用 JSON 文件存向量和原文，支持增删查：

```python
class VectorStore:
    def __init__(self, store_path="app/data/knowledge_base.json"):
        self.store_path = store_path
        self.embedding_service = EmbeddingService()
        self.vectors = []
        self._load()

    def add_documents(self, chunks: list) -> int:
        texts = [chunk["text"] for chunk in chunks]
        embeddings = self.embedding_service.embed_batch(texts)
        for i, chunk in enumerate(chunks):
            chunk["vector"] = embeddings[i]
            self.vectors.append(chunk)
        self._save()
        return len(chunks)

    def get_all(self): return self.vectors
    def get_by_source(self, source): ...
    def delete_by_source(self, source): ...
    def clear(self): ...
```

- `_load` 启动从 JSON 读回；`_save` 写回（`ensure_ascii=False`）
- 每条记录：`id / text / source / chunk_index / vector`
- 可扩展替换为 Chroma / Milvus 等专业向量数据库

## 八、检索 retriever：余弦相似度 + Top K

```python
class Retriever:
    @staticmethod
    def cosine_similarity(vec1, vec2) -> float:
        a, b = np.array(vec1), np.array(vec2)
        dot_product = np.dot(a, b)
        norm_a, norm_b = np.linalg.norm(a), np.linalg.norm(b)
        if norm_a == 0 or norm_b == 0:   # 除零保护
            return 0.0
        return float(dot_product / (norm_a * norm_b))

    def retrieve(self, query: str, top_k=None) -> list:
        if not query or not query.strip():
            return []
        all_vectors = self.vector_store.get_all()
        if not all_vectors:
            return []
        query_vector = self.embedding_service.embed(query)
        scored_chunks = []
        for chunk in all_vectors:
            score = self.cosine_similarity(query_vector, chunk["vector"])
            scored_chunks.append({**chunk, "score": score})
        scored_chunks.sort(key=lambda x: x["score"], reverse=True)
        return scored_chunks[:k]
```

**余弦相似度：** 点积 /（两个向量模长之积），取值 -1~1，越接近 1 越相似；模长为 0 时返回 0 防除零。
**检索过程：** 问题向量化 → 和每个块算相似度 → 按分数降序 → 取前 Top K（默认 3）。

## 九、Prompt 拼接 prompt：约束回答、防幻觉

```python
class PromptBuilder:
    SYSTEM_PROMPT = """你是一个专业的知识库问答助手。请严格遵守以下规则：
1. 只能根据【参考资料】中的内容回答问题，不要使用你自己的知识
2. 如果【参考资料】中没有相关内容，请明确回答"根据知识库中的内容，无法回答这个问题"，不要编造答案
3. 回答要准确、简洁、有条理
4. 如果参考资料中有多个相关内容，请综合后回答
5. 回答时可以引用资料来源，格式如：[来源:文件名]
"""

    @staticmethod
    def build_context(retrieved_chunks) -> str:
        if not retrieved_chunks:
            return "（无相关参考资料）"
        parts = ["【参考资料】"]
        for i, chunk in enumerate(retrieved_chunks, 1):
            parts.append(f"\n--- 资料 {i} (来源: {chunk.get('source')}, 相关度: {chunk.get('score', 0):.2f}) ---\n{chunk.get('text', '')}")
        return "\n".join(parts)

    @staticmethod
    def build_messages(query, retrieved_chunks) -> list:
        user_prompt = f"{build_context(...)}\n\n【用户问题】\n{query}\n\n【请回答】..."
        return [
            {"role": "system", "content": PromptBuilder.SYSTEM_PROMPT},
            {"role": "user", "content": user_prompt}
        ]
```

**防幻觉设计：**
- system 明确"只能依据参考资料"，资料没有就明说无法回答
- 检索到的片段连同来源、相关度拼进上下文
- 要求回答标注来源，便于追溯

## 十、生成 generator：非流式 / 流式 / 带来源

```python
class AnswerGenerator:
    def generate(self, query, retrieved_chunks) -> str:
        messages = PromptBuilder.build_messages(query, retrieved_chunks)
        response = self.client.chat.completions.create(
            model=self.model, messages=messages,
            temperature=self.temperature, stream=False)
        return response.choices[0].message.content

    def generate_stream(self, query, retrieved_chunks):
        messages = PromptBuilder.build_messages(query, retrieved_chunks)
        response = self.client.chat.completions.create(
            model=self.model, messages=messages,
            temperature=self.temperature, stream=True)
        for chunk in response:
            if chunk.choices and chunk.choices[0].delta.content:
                yield chunk.choices[0].delta.content

    def generate_with_sources(self, query, retrieved_chunks) -> dict:
        answer = self.generate(query, retrieved_chunks)
        sources, seen = [], set()
        for chunk in retrieved_chunks:
            source = chunk.get("source", "")
            if source and source not in seen:
                sources.append(source); seen.add(source)
        return {"answer": answer, "sources": sources, "retrieved_count": len(retrieved_chunks)}
```

- `generate`：非流式整段返回；`generate_stream`：生成器逐片 yield
- `generate_with_sources`：回答同时去重提取来源文件列表

## 十一、rag_service：整合全流程

```python
class RAGService:
    def __init__(self):
        self.text_splitter = TextSplitter(chunk_size=settings.CHUNK_SIZE, chunk_overlap=settings.CHUNK_OVERLAP)
        self.vector_store = VectorStore()
        self.retriever = Retriever(vector_store=self.vector_store, top_k=settings.TOP_K)
        self.generator = AnswerGenerator()
    def add_document(self, file_path) -> int:
        content = DocumentLoader.load_file(file_path)
        source = file_path.split("/")[-1].split("\\")[-1]
        chunks = self.text_splitter.split(content, source=source)
        return self.vector_store.add_documents(chunks)
    def query(self, question: str) -> dict:
        retrieved = self.retriever.retrieve(question, top_k=settings.TOP_K)
        result = self.generator.generate_with_sources(question, retrieved)
        return {"answer": result["answer"], "sources": result["sources"],
                "retrieved_count": result["retrieved_count"], "retrieved": retrieved}
    def query_stream(self, question: str):
        retrieved = self.retriever.retrieve(question, top_k=settings.TOP_K)
        yield from self.generator.generate_stream(question, retrieved)
    def clear_knowledge_base(self): ...
    def delete_document(self, source): ...
    def get_knowledge_base_info(self): ...
```

- 入口方法把加载→切分→存储、检索→生成串起来；接口层只调这些方法

## 十二、接口层

### 知识库管理 knowledge.py

| 方法     | 路径                           | 说明                  |
| ------ | ---------------------------- | ------------------- |
| GET    | `/api/v1/knowledge/info`     | 知识库信息（文档数、块数、来源列表）  |
| POST   | `/api/v1/knowledge/upload`   | 上传 `.txt/.md`，保存后入库 |
| DELETE | `/api/v1/knowledge/{source}` | 按来源删除文档             |
| DELETE | `/api/v1/knowledge/clear`    | 清空知识库               |

### 问答 chat.py
```python
@router.post("/query")
def chat_query(request: ChatRequest, rag: RAGService = Depends(get_rag_service)):
    result = rag.query(request.question)
    return success_response(data={"answer": ..., "sources": ..., "retrieved_count": ...}, message="回答生成成功")

@router.post("/stream")
async def chat_stream(request: ChatRequest, rag: RAGService = Depends(get_rag_service)):
    async def generate():
        for chunk in rag.query_stream(request.question):
            yield chunk
    return StreamingResponse(generate(), media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "Connection": "keep-alive", "X-Accel-Buffering": "no"})

@router.post("/retrieve")
def retrieve_only(request, rag): ...   # 仅检索不生成，调试检索效果
```
- `/query` 普通问答；`/stream` 用 `StreamingResponse` 走 SSE 逐字返回；`/retrieve` 只看检索结果调试
- `get_rag_service` 依赖注入拿到 RAG 服务实例
## 十三、学习阶段的局限与扩展方向
**当前实现的取舍：**
- 向量存 JSON 文件：简单可跑，不适合大规模；生产换 Chroma / Milvus 向量库
- 只支持 `.txt/.md`：可扩展 PDF / Word 解析
- 单次问答，未做多轮对话记忆；检索是纯语义相似度，可加 BM25 关键词混合检索
- 可补检索质量评估（召回率、准确率）、Docker 部署、用户认证多租户
## ⚠️ 避坑 Tips

### 1. RAG 温度要调低
- 知识库问答要忠于资料，`temperature` 设 0.3 左右；温度高容易脱离参考资料自由发挥
### 2. 切分要保留重叠，别硬切断上下文
- 块太小语义不全、太大噪声多；`chunk_overlap` 让相邻块共享一段，降低切分点丢失信息的概率
### 3. 检索结果为空也要有兜底回答
- system 提示词约束"资料没有就明说无法回答"；代码里空检索返回"（无相关参考资料）"，避免模型瞎编
### 4. 相似度计算要做除零保护
- 向量模长为 0 时直接返回 0.0，别让除法抛异常
### 5. 来源信息跟着块走
- 每个 chunk 带 `source`，生成回答后按来源去重返回；没有来源标注，答案无法追溯
### 6. 流式接口用 StreamingResponse + SSE 媒体类型
- `media_type="text/event-stream"`，关缓存、长连接；后端 `yield from` 把模型分片透传给前端

---
**小结：**
- RAG 链路：加载文档 → 按段落/大小切分带重叠 → Embedding 向量化 → JSON 存向量 → 余弦相似度检索 Top K → Prompt 拼资料和问题 → 低温度生成、标注来源 → 非流式/流式输出
- 模块化解耦：加载、切分、向量化、存储、检索、提示词、生成各自独立，rag_service 编排，FastAPI/Streamlit/CLI 三入口复用同一套服务

py20验收项目：RAG 知识库问答系统
phase2 项目 rag-project，主要作为学习验收，按照RAG流程完成问答。文档加载支持 txt/md、utf-8 失败回退 gbk；文本切分先按段落再按大小，chunk_size 500、overlap 65 保留重叠；通义 text-embedding-v3 批量向量化（每批 25）；向量和原文存 knowledge_base.json；检索用 numpy 算余弦相似度（点积/模长积，除零保护），排序取 Top K=3；Prompt 的 system 约束只按参考资料回答、无内容明说无法回答、标注来源，防幻觉；生成用 qwen 模型、温度 0.3，支持非流式、流式 yield、带来源去重；rag_service 把各模块编排成 add_document/add_text/query/query_stream/clear/delete/get_info。接口分 knowledge（上传/删除/清空/状态）和 chat（query/stream SSE/retrieve 调试），FastAPI 加了 CORS 中间件，另有 Streamlit 前端和 cli 命令行两个入口。学习阶段向量存 JSON、只支持纯文本，后续可换向量库、接 PDF、加混合检索和多轮记忆。
ai应用开发前一部分笔记就到这里了，后面我就把这几天自己的项目开发的笔记整理整理，和企业项目的RAG融合一下，写一写简历投实习了。