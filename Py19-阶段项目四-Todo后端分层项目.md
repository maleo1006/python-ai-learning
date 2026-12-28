---
tags:
  - Python
  - FastAPI
  - SQLAlchemy
  - 项目实战
  - 后端分层
  - Pydantic
  - RESTful
---
# Py19 - 项目四：Todo 任务管理后端（FastAPI + SQLAlchemy 分层）

> 阶段项目四：一个标准的 RESTful 任务管理后端。FastAPI 提供接口，SQLAlchemy ORM 操作 SQLite，按 **routers → crud → models → schemas → config/database → core** 分层组织，统一响应体 + 全局异常体系。核心一句话：**接口层接请求、crud 操作数据库、models 描述表结构、schemas 做入参出参校验，core 横切统一响应和异常。**

## 一、技术栈与分层架构

**技术栈：** FastAPI + SQLAlchemy ORM + SQLite 文件数据库 + Pydantic 校验 + uvicorn。

**目录分层：**

```
app/
├── main.py            # 入口：生命周期、注册异常处理器、注册路由、健康检查
├── config.py          # 配置项（Pydantic Settings，读 .env）
├── database.py        # 引擎、会话工厂、Base、get_db 依赖注入
├── models.py          # ORM 模型：映射数据库表
├── schemas.py         # Pydantic 请求/响应模型：数据校验
├── crud.py            # 数据操作：增删改查、统计
├── routers/todos.py   # 接口路由：参数接收、调 crud、包响应
└── core/
    ├── response.py    # 统一响应体 success/error
    ├── exceptions.py  # 自定义业务异常 + 各异常处理器
    └── logger.py      # 日志
```

**分层职责对照（和 Java 后端三层思路一致）：**

| 层 | 职责 | 对应 Java 概念 |
|---|---|---|
| routers | 接收 HTTP 请求、参数校验、调业务、返响应 | Controller |
| crud | 数据库读写逻辑 | Service / DAO |
| models | 表结构映射 | Entity / DO |
| schemas | 接口出入参校验 | DTO / VO |
| core | 响应封装、异常、日志 | 公共组件 |

## 二、配置层 config.py

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    APP_NAME: str = "Todo List API"
    APP_VERSION: str = "1.0.0"
    DEBUG: bool = True
    DATABASE_URL: str = "sqlite:///./todo.db"
    HOST: str = "0.0.0.0"
    PORT: int = 8000

    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()   # 实例化，不能缩进到 class 里面
```

- `BaseSettings`：配置项默认值 + 从 `.env` 文件/环境变量覆盖
- 数据库地址、端口、调试开关集中在这里；换 MySQL 只改 `DATABASE_URL`，代码不动

## 三、数据库层 database.py

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from app.config import settings

engine = create_engine(
    settings.DATABASE_URL,
    connect_args={"check_same_thread": False} if settings.DATABASE_URL.startswith("sqlite") else {},
    echo=settings.DEBUG,
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    """依赖注入：每个请求拿一个会话，用完自动关闭"""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

**要点：**
- `engine`：数据库引擎；SQLite 加 `check_same_thread: False`（多线程访问文件库需要）
- `SessionLocal`：会话工厂，每次请求造一个 `Session`
- `Base`：所有 ORM 模型的父类
- `get_db()`：生成器依赖，`yield db` 把会话交给接口，`finally` 关闭；FastAPI 通过 `Depends(get_db)` 注入

**SQLite 特点：** 文件型数据库，Python 自带、不用装服务、不用账号密码，库就是项目下的 `todo.db`；表由 `Base.metadata.create_all(bind=engine)` 自动创建。

## 四、ORM 模型层 models.py

```python
from sqlalchemy import Column, Integer, String, Boolean, Enum, DateTime, Date
from sqlalchemy.sql import func
import enum
from app.database import Base

class TodoPriority(str, enum.Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"

class Todo(Base):
    __tablename__ = "todos"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(200), nullable=False, index=True)
    description = Column(String(1000), nullable=True)
    completed = Column(Boolean, default=False, nullable=False)
    priority = Column(Enum(TodoPriority), default=TodoPriority.MEDIUM, nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now(), nullable=False)
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False)
    due_date = Column(Date, nullable=True, index=True)
```

### Column 常用参数

| 参数 | 作用 |
|---|---|
| 类型 | `Integer/String/Boolean/DateTime/Date/Enum` |
| `primary_key=True` | 主键 |
| `nullable=False` | 不允许为空 |
| `index=True` | 建索引，常筛选字段加 |
| `default=xxx` | **Python 层**默认值 |
| `server_default=func.now()` | **数据库层**默认值 |
| `onupdate=func.now()` | 更新时自动刷新时间（仅数据库层支持） |

### `default` vs `server_default`

- `default=False`：Python 造对象时填好再发给数据库
- `server_default=func.now()`：INSERT 不带该字段，数据库自己填
- **时间字段用 `server_default`**：数据库时间更准、统一；`onupdate` 也只有数据库层面能生效

## 五、校验层 schemas.py（Pydantic）

### 1. 请求模型与响应模型分开

```python
class TodoCreate(BaseModel):
    """创建任务请求体"""
    title: str = Field(..., min_length=1, max_length=200, description="任务标题")
    description: Optional[str] = Field(None, max_length=1000)
    priority: PriorityEnum = Field(default=PriorityEnum.medium)
    due_date: Optional[date] = Field(None)

class TodoResponse(BaseModel):
    """返回给前端的任务数据"""
    id: int
    title: str
    description: Optional[str] = None
    completed: bool
    priority: PriorityEnum
    created_at: datetime
    updated_at: datetime
    due_date: Optional[date] = None

    class Config:
        from_attributes = True   # 允许从 ORM 对象读属性
```

- `TodoCreate/Update/Delete`：约束入参；`TodoResponse/StatsResponse`：约束出参
- `from_attributes = True`：响应模型能直接从 ORM 对象取值（`model_validate(db_todo)`）

### 2. Optional 规则

- 默认值是 `None` → 加 `Optional`（值可能不传）
- 默认值是具体值（`0`、`False`、枚举）→ 不用加

```python
completed: Optional[bool] = Query(default=None)   # 加，可能不传
skip: int = Query(default=0)                      # 不加，永远有值
```

### 3. `Field(...)` 里的省略号

- `...`（Ellipsis）只是**显式标记必填的记号**，提升可读性，不是必填开关
- **真正决定必填的是有没有默认值**：不给 default 就是必填，写不写 `...` 都一样
- 带 `default_factory` 的字段不能写 `...`，二者互斥

### 4. 自定义日期校验器（多种格式容错）

Pydantic 的 `date` 只认 ISO 格式（`2026-09-07`），斜杠、中文日期要自写解析：

```python
from pydantic import field_validator

def due_date_parser(value):
    if value is None or value == "":
        return None
    if isinstance(value, date):
        return value
    if isinstance(value, datetime):
        return value.date()
    formats = ["%Y-%m-%d", "%Y/%m/%d", "%Y年%m月%d日", "%Y-%m-%dT%H:%M:%S"]
    for fmt in formats:
        try:
            return datetime.strptime(str(value), fmt).date()
        except ValueError:
            continue
    raise ValueError(f"无法解析日期: {value}")

class TodoCreate(BaseModel):
    due_date: Optional[date] = Field(None)

    @field_validator("due_date", mode="before")
    @classmethod
    def validate_due_date(cls, value):
        return due_date_parser(value)
```

- `mode="before"`：在 Pydantic 类型转换之前先走自定义函数
- 遍历多种格式解析，都不匹配抛 `ValueError`，由校验异常处理器统一转 422

## 六、数据操作层 crud.py

### 1. 基础增删改查

```python
def create_todo(db: Session, todo: TodoCreate) -> Todo:
    db_todo = Todo(title=todo.title, description=todo.description,
                   priority=todo.priority.value if todo.priority else TodoPriority.MEDIUM,
                   due_date=todo.due_date)
    db.add(db_todo)
    db.commit()
    db.refresh(db_todo)      # 刷新拿回自增 id 等数据库生成字段
    return db_todo

def get_todo(db: Session, todo_id: int) -> Optional[Todo]:
    return db.query(Todo).filter(Todo.id == todo_id).first()
```

- `db.add` 入会话 → `commit` 提交 → `refresh` 刷新对象

### 2. 条件查询 + 分页

```python
def get_todos(db, completed=None, priority=None, over_due=None, skip=0, limit=100):
    query = db.query(Todo)
    if completed is not None:
        query = query.filter(Todo.completed == completed)
    if priority is not None:
        query = query.filter(Todo.priority == priority)
    if over_due:
        query = query.filter(Todo.due_date < date.today(), Todo.completed == False,
                              Todo.due_date is not None)
    return query.order_by(Todo.created_at.desc()).offset(skip).limit(limit).all()
```

- 条件逐步拼到 query 上；`offset/limit` 分页；`order_by` 排序

### 3. 更新：只改传了的字段

```python
def update_todo(db, todo_id, todo: TodoUpdate):
    db_todo = get_todo(db, todo_id)
    if not db_todo:
        return None
    update_data = todo.model_dump(exclude_unset=True)   # 只保留用户实际传的字段
    if "priority" in update_data and update_data["priority"]:
        update_data["priority"] = update_data["priority"].value
    for key, value in update_data.items():
        setattr(db_todo, key, value)
    db.commit()
    db.refresh(db_todo)
    return db_todo
```

- `exclude_unset=True`：没传的字段不进字典，避免把可选字段覆盖成 None
- `setattr(对象, 字段名, 值)`：循环动态赋值

### 4. 聚合统计

```python
def get_todo_stats(db) -> dict:
    total = db.query(func.count(Todo.id)).scalar() or 0
    completed = db.query(func.count(Todo.id)).filter(Todo.completed == True).scalar() or 0
    uncompleted = total - completed
    priority_rows = db.query(Todo.priority, func.count(Todo.id)).group_by(Todo.priority).all()
    by_priority = {}
    for priority, count in priority_rows:
        by_priority[priority.value if priority else "unknown"] = count
    return {"total": total, "completed": completed, "uncompleted": uncompleted, "by_priority": by_priority}
```

- `func.count()` = SQL `COUNT()`；`.scalar()` 取单值；`.group_by()` = `GROUP BY`
- `query(A, B).group_by(A).all()` 返回 `[(A值, B值), ...]`，解包取列

### 5. 批量删除

```python
def batch_delete_todos(db, todo_ids: List[int]) -> int:
    existing = db.query(Todo).filter(Todo.id.in_(todo_ids)).all()  # 先查存在的
    count = len(existing)
    for todo in existing:
        db.delete(todo)
    db.commit()      # 一次提交，比逐条 commit 快
    return count
```

- `Todo.id.in_(ids)` = `WHERE id IN (...)`；先查再删能准确知道实际删了几条

## 七、接口层 routers/todos.py

```python
router = APIRouter(prefix="/todos", tags=["任务管理"])

@router.post("", response_model=ResponseModel)
def create_new_todo(todo: TodoCreate, db: Session = Depends(get_db)):
    db_todo = create_todo(db=db, todo=todo)
    return success_response(data=TodoResponse.model_validate(db_todo).model_dump(), message="创建成功")

@router.get("/stats", response_model=ResponseModel)
def get_stats(db: Session = Depends(get_db)): ...

@router.get("/{todo_id}", response_model=ResponseModel)
def get_single_todo(todo_id: int, db: Session = Depends(get_db)):
    db_todo = get_todo(db=db, todo_id=todo_id)
    if not db_todo:
        raise BusinessException(code=404, message="任务不存在")
    return success_response(...)
```

- `Depends(get_db)`：每个接口注入数据库会话
- 找不到资源抛 `BusinessException`，由异常处理器转统一响应
- ORM 对象用 `TodoResponse.model_validate(...).model_dump()` 转成响应字典

## 八、core：统一响应、异常、日志

### 1. 统一响应体

```python
class ResponseModel(BaseModel):
    code: int = 200
    message: str = "success"
    data: Optional[Any] = None

def success_response(data=None, message="success"):
    return ResponseModel(code=200, message=message, data=data)

def error_response(code=400, message="error", data=None):
    return ResponseModel(code=code, message=message, data=data)
```

所有接口返回同一套 `code/message/data`，前端解析稳定。

### 2. 异常体系

```python
class BusinessException(Exception):
    """自定义业务异常"""
    def __init__(self, code=400, message="业务异常"):
        self.code, self.message = code, message
```

四类处理器分别接管：
- `BusinessException`：业务异常（资源不存在等）
- `HTTPException`：FastAPI HTTP 异常
- `RequestValidationError`：参数校验失败（422，收集字段错误列表）
- `Exception`：未捕获兜底，返回 500，不把堆栈暴露给前端

### 3. 启动入口 main.py

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    setup_logger()
    Base.metadata.create_all(bind=engine)   # 启动自动建表
    logger.info(f"{settings.APP_NAME} v{settings.APP_VERSION} 启动成功")
    yield
    logger.info("应用关闭")

app = FastAPI(title=settings.APP_NAME, version=settings.APP_VERSION,
              debug=settings.DEBUG, lifespan=lifespan)

app.add_exception_handler(BusinessException, business_exception_handler)
app.add_exception_handler(HTTPException, http_exception_handler)
app.add_exception_handler(RequestValidationError, validation_exception_handler)
app.add_exception_handler(Exception, general_exception_handler)

app.include_router(todos.router, prefix="/api/v1")
```

- `lifespan`：生命周期钩子，启动建表、初始化日志，关闭记日志
- 异常处理器逐个 `add_exception_handler` 注册
- `include_router` 把 todos 路由挂到 `/api/v1` 前缀下

## 九、关键踩坑与取舍

### 1. 固定路由必须排在动态路由前面
- `GET /stats` 被 `GET /{todo_id}` 抢走：`"stats"` 被当成 `todo_id` 转 int 失败 → 422
- 规则：字面量路径（`/stats`、`/batch`、`/toggle`）放前面，`/{todo_id}` 放后面；GET/PUT/PATCH/DELETE 都适用

### 2. 改了 models 字段，旧表不会自动加列
- SQLite 不会自动迁移表结构；学习阶段删 `todo.db` 重启，`create_all` 按新模型重建
- 正式项目用 Alembic 做数据库迁移
### 3. 同步 vs 异步取舍
- 本项目用同步 SQLAlchemy：学习阶段流程线性、好调试，SQLite 对异步支持有限，小项目并发低够用
- 异步优势在高并发、大量 I/O 等待（如等大模型 API 几秒）；RAG 项目接口层用了异步
### 4. `__init__.py` 标记包
- 文件夹里放 `__init__.py`（空文件即可），才能 `from app.xxx import xxx`；相当于 Java 的 package 声明
### 5. IDE 标红但终端能跑
- `from app.config import settings` 报波浪线通常是没把项目根标记为 Sources Root；终端能跑说明代码没问题，是 IDE 提示配置问题
## 十、启动方式

```bash
cd todo-app
uvicorn app.main:app --reload
# 访问 http://127.0.0.1:8000/docs 查看交互式接口文档
```
## ⚠️ 避坑 Tips

### 1. 路由顺序：固定路径在前、动态路径在后
- 否则字面量被路径参数吞掉，转类型失败报 422；`/stats`、`/batch`、`/toggle` 都要让在 `/{todo_id}` 前面
### 2. 入参出参用独立 Pydantic 模型
- 别直接把 ORM 对象返给前端；Create/Update/Response 分开，字段约束清晰，也避免泄露内部字段
### 3. 更新接口用 `exclude_unset` 防覆盖
- `model_dump(exclude_unset=True)` 只取传了的字段，避免部分更新把可选字段写成 None
### 4. 时间默认值用 `server_default`
- `default` 是 Python 层填，`server_default` 是数据库层填；创建/更新时间走数据库 `func.now()` 更统一
### 5. 业务错误抛自定义异常，别在接口里拼 JSON
- `raise BusinessException(...)`，统一由处理器转成标准响应；前端和日志口径一致
### 6. 数据库会话靠 `get_db` 管理生命周期
- `yield db` + `finally close`，每个请求独立会话，用完即关，别全局复用一个 Session

---
**小结：**
- config 集中配置、database 提供引擎与会话依赖、models 映射表、schemas 校验出入参、crud 封装数据操作、routers 接请求、core 统一响应/异常/日志
- 这是第一个按后端分层规范落地的 Python 项目，结构和 Java 三层后端一一对应

py19,Todo任务管理后端（项目四）
本篇整理第一个完整的 FastAPI + SQLAlchemy 后端项目，按 routers / crud / models / schemas / config / database / core 分层。config 用 BaseSettings 读 .env；database 建 engine、SessionLocal、Base，`get_db` 生成器依赖注入会话；models 用 Column 映射 todos 表，区分 `default`（Python 层）和 `server_default`（数据库层）、`onupdate` 自动更新时间；schemas 分 Create/Update/Delete/Response 模型，Optional 按是否默认 None 决定，`Field(...)` 只是必填记号，`@field_validator(mode="before")` 自写日期解析兼容斜杠/中文格式；crud 封装增删改查、条件分页、`model_dump(exclude_unset)` 部分更新、`func.count/group_by` 聚合、`in_` 批量删；routers 靠 `Depends(get_db)` 接会话，找不到抛 BusinessException；core 有统一响应体、四类异常处理器、日志；main 用 lifespan 启动建表、注册处理器和路由。避坑重点：固定路由必须排在 `/{todo_id}` 前，否则 422；改字段旧表不加列，学习阶段删 todo.db 重建，正式用 Alembic；小练习项目同步够用，慢 I/O 高并发要上异步。
