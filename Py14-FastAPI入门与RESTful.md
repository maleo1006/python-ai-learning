---
tags:
  - Python
  - FastAPI
  - Web框架
  - RESTful
  - uvicorn
---
# Py14 - FastAPI 入门与 RESTful 接口设计

> 前面学的都是控制台小程序，今天进入 Web 后端：用 **FastAPI** 简单起一个 HTTP 服务、定义 GET 接口，并用 **uvicorn** 跑起来；同时理解 RESTful 风格——URL 描述资源、HTTP 方法表达操作。这是后面汉字谜盒、todo-app、rag-project 三个后端项目的基础。

## 一、FastAPI 是什么

FastAPI 是现代、高性能的 Python Web 框架，自带接口文档、类型校验，适合快速写后端接口。最小流程：**创建应用实例 → 用装饰器注册接口 → uvicorn 启动服务**。

## 二、最小示例

```python
from fastapi import FastAPI

# 创建 FastAPI 实例
app = FastAPI()

# 注册 GET 接口：路径 "/"，返回字典/列表自动转 JSON
@app.get("/")
def root():
    return {"message": "Hello World"}

@app.get("/users")
def get_users():
    return [
        {"id": 1, "name": "张三"},
        {"id": 2, "name": "李四"},
        {"id": 3, "name": "王五"},
    ]

# 启动服务
if __name__ == '__main__':
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**逐段拆解：**

- `app = FastAPI()`：应用实例，所有接口都挂在它上面
- `@app.get("/")`：装饰器把下面的函数注册成一个 GET 接口，路径为 `/`
- 函数返回字典或列表，FastAPI 自动序列化成 JSON 响应
- `uvicorn.run(app, host="0.0.0.0", port=8000)`：uvicorn 是轻量级 ASGI 服务器，负责监听端口、把 HTTP 请求转给 FastAPI；`0.0.0.0` 表示允许外部访问，端口 8000

**启动后访问：**
- 接口地址 `http://127.0.0.1:8000/`、`http://127.0.0.1:8000/users`
- FastAPI 自动生成交互式文档：`/docs`（Swagger UI）、`/redoc`

## 三、RESTful 接口设计风格

RESTful 是一种接口命名和设计约定，核心两点：**URL 只描述资源，HTTP 方法表达对资源的操作**。

### 1. URL 描述资源（名词，不写动作）

| 不推荐（URL 里塞动作） | 推荐（URL 是资源） |
|---|---|
| `/getUsers` | `/users` |
| `/addUser` | `/users` |
| `/deleteUser?id=1` | `/users/1` |

### 2. HTTP 方法表达操作

| HTTP 方法 | 操作 | 示例 |
|---|---|---|
| `GET` | 查询 | `GET /users` 列表、`GET /users/1` 详情 |
| `POST` | 新增 | `POST /users` 创建 |
| `PUT` | 修改 | `PUT /users/1` 更新 |
| `DELETE` | 删除 | `DELETE /users/1` |

### 3. 路径里带资源标识

- `GET /users/1`：查编号 1 的用户
- `DELETE /users/1`：删除编号 1 的用户

**对比传统风格：** 传统写法把动作写进 URL（`/addUser`、`/getUserList`），靠路径区分操作；RESTful 把动作交给 HTTP 方法，URL 保持资源名，接口更规范、可读。

## 四、后续项目里会用到的扩展点（先有个印象）

- **路径参数：** `@app.get("/users/{user_id}")`，函数参数 `user_id` 接收路径值
- **请求体：** 用 Pydantic `BaseModel` 定义接收的字段，自动校验
- **依赖注入、路由拆分：** 复杂项目把接口按模块拆到 `routers`，再 `include_router` 挂到 app（todo-app、rag-project 里就是这么组织的）

---
## ⚠️ 避坑 Tips

### 1. 接口路径和方法要对应
- 查询用 GET、新增用 POST、修改用 PUT、删除用 DELETE；别所有操作都写成 GET

### 2. URL 用名词资源，不堆动词
- 路径描述"是什么资源"，操作交给 HTTP 方法；`/users` 而不是 `/getUsers`

### 3. 启动服务必须经过 uvicorn
- FastAPI 应用本身只是对象，要靠 uvicorn 监听端口；直接运行脚本走 `uvicorn.run(...)`

### 4. 改了代码确认服务在重载
- 开发时可用 `uvicorn main:app --reload` 启动，改代码自动重启；否则要手动停掉再跑

### 5. 返回值自动转 JSON
- 直接返回字典/列表即可；需要固定响应体结构时，再用 Pydantic 模型约束

---
**小结：**
- `FastAPI()` 建实例 → `@app.get(路径)` 注册接口 → 返回字典列表自动转 JSON → `uvicorn.run` 起服务
- RESTful：URL 是名词资源，HTTP 方法（GET/POST/PUT/DELETE）表达增删改查

Python基础py14，FastAPI 入门。
本篇进行第一次的python写 Web 后端，`app = FastAPI()` 创建实例，`@app.get("/")`、`@app.get("/users")` 注册 GET 接口，返回字典列表自动转 JSON；`uvicorn.run(app, host="0.0.0.0", port=8000")` 用 uvicorn 起服务。都是遵循RESTful 风格：URL 只描述资源（名词），HTTP 方法表达操作——GET 查、POST 增、PUT 改、DELETE 删，路径里带资源标识。FastAPI 还自带 `/docs` 交互文档。这篇是后面汉字谜盒、两个验收小项目后端的铺垫。
