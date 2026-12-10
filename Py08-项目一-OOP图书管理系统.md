---
tags:
  - Python
  - 项目实战
  - 面向对象
  - 抽象类
  - ABC
  - JSON持久化
---
# Py08 - 项目一：OOP 图书管理系统（抽象类 + JSON 持久化）

> phase1 第一个阶段验收项目，把 Py05–Py07 的 OOP 知识串起来落地：**会员登录、借书、还书、查看借阅**，普通会员和 VIP 会员借书权限不同。亮点是用 `ABC` 抽象类统一会员规范，数据从 JSON 文件加载成对象。核心一句话：**类描述实体、抽象类约束规范、JSON 文件负责持久化。**

## 一、业务规则与类设计

**借阅规则：**

- 普通会员最多借 3 本
- VIP 会员最多借 `6 + VIP等级` 本（等级默认 1）
- 卡号密码都正确才能登录
- 库存不足或已达上限，不能再借

**类划分：**

| 类 | 职责 |
|---|---|
| `Book` | 图书实体：编号、标题、作者、总数、可用余量；借/还/查余量 |
| `Member`（抽象类） | 会员公共逻辑：登录信息、已借列表、借书还书流程；规定 `get_max_books` |
| `NormalMember` | 普通会员，最大可借 3 |
| `VIPMember` | VIP 会员，最大可借 `6 + vip_level` |
| `BookManagement` | 系统入口：加载数据、登录、菜单调度 |

## 二、Book：图书实体与封装

可用余量用**双下划线**封装成私有属性，外部通过方法操作：

```python
class Book():
    def __init__(self, book_id, title, author, total_num):
        self.book_id = book_id
        self.title = title
        self.author = author
        self.total_num = total_num
        self.__available_num = total_num   # 私有：当前可借数量

    # 借书：有余量才扣减，返回是否成功
    def borrow_book(self):
        if self.__available_num > 0:
            self.__available_num -= 1
            return True
        return False

    def return_book(self):
        self.__available_num += 1

    def get_available_num(self):
        return self.__available_num
```

**封装体现：** 外部不能直接改 `__available_num`，只能走 `borrow_book` / `return_book` / `get_available_num`，余量增减不会被绕过。

## 三、抽象类 Member：用 ABC 约束子类规范

### 1. 抽象类是什么

**抽象类：** 只能被继承、不能直接实例化的类；作用是**规定子类必须实现哪些方法**，强制统一代码规范。

- 继承 `abc` 模块的 `ABC`
- 方法上加 `@abstractmethod` 标记为抽象方法
- 抽象方法在子类里必须实现，否则子类也无法实例化

```python
from abc import ABC, abstractmethod

class Member(ABC):
    def __init__(self, member_id, name, password):
        self.member_id = member_id
        self.name = name
        self.__password = password
        self.__borrowed_books = []

    def get_password(self):
        return self.__password

    def get_borrowed_books(self):
        return self.__borrowed_books

    # 抽象方法：只定规范，实现交给子类
    @abstractmethod
    def get_max_books(self) -> int:
        pass

    # 借书：公共流程写在父类，权限上限调抽象方法
    def borrow_book(self, book: Book):
        if len(self.__borrowed_books) >= self.get_max_books():
            print("借阅失败，您的借书数量已达最大限制！")
            return False
        if book.borrow_book():
            self.__borrowed_books.append(book)
            print(f"{self.name} 已成功借阅图书 {book.title}")
            return True
        else:
            print(f"借阅失败，图书 {book.title} 已被借完")
            return False

    def return_book(self, book: Book):
        if book in self.__borrowed_books:
            book.return_book()
            self.__borrowed_books.remove(book)
            print(f"{book.title} 还书成功！")
        else:
            print(f"还书失败！您没有借阅图书 {book.title}")
```

### 2. 父类怎么把"可变的部分"留给子类

借书流程（判上限 → 借库存 → 记列表）是所有会员共有的，写在父类；**唯一不同的"最大可借数"**抽成抽象方法 `get_max_books()`，由子类各自实现。这就是模板思路：固定流程父类写死，差异点子类填充。

### 3. 两个子类实现抽象方法

```python
class NormalMember(Member):
    def get_max_books(self) -> int:
        return 3


class VIPMember(Member):
    def __init__(self, member_id, name, password, vip_level):
        Member.__init__(self, member_id, name, password)   # 显式调父类构造
        self.vip_level = vip_level

    def get_max_books(self) -> int:
        return 6 + self.vip_level
```

> 注意：`VIPMember` 有新属性 `vip_level`，先把父类构造器调一遍把继承来的字段初始化好。

## 四、JSON 持久化：把文件数据加载成对象

系统启动时从 JSON 文件读出数据，循环取字段、传构造器生成实例，**以编号为 key 存进字典**。

```python
class BookManagement():
    def __init__(self):
        self.members = {}   # {"V005": Member(), ...}
        self.books = {}     # {"AI001": Book(), ...}
        self.current_member: Member | None = None
        self.load_members_data()
        self.load_books_data()

    def load_books_data(self):
        with open("../../data/books.json", "r", encoding="utf-8") as f:
            books_data = json.load(f)          # JSON 列表 → Python 字典列表
            for book in books_data:
                self.books[book["编号"]] = Book(
                    book["编号"], book["标题"], book["作者"], book["数量"])

    def load_members_data(self):
        with open("../../data/members.json", "r", encoding="utf-8") as f:
            members_data = json.load(f)
            for member in members_data:
                if member["卡号"].startswith("V"):
                    self.members[member["卡号"]] = VIPMember(
                        member["卡号"], member["姓名"], member["密码"], member["会员等级"])
                elif member["卡号"].startswith("N"):
                    self.members[member["卡号"]] = NormalMember(
                        member["卡号"], member["姓名"], member["密码"])
```

**拆解：**
- `json.load(f)`：把 JSON 文本反序列化成 Python 对象；最外层是 `[]` 就是列表、是 `{}` 就是字典
- 会员按卡号前缀 `V/N` 区分该造 VIP 还是普通会员
- 字典存对象：`self.members[卡号] = 实例`，后续按编号 O(1) 查到人/书

## 五、登录与菜单调度

```python
def login(self):
    while True:
        member_id = input("请输入会员卡号：")
        password = input("请输入密码：")
        if member_id not in self.members:
            print("登录失败，会员不存在！")
            continue
        member = self.members[member_id]
        if password == member.get_password():
            print(f"登录成功，欢迎您，{member.name}")
            self.current_member = member
            return True
        else:
            print("登录失败，密码错误！")
            continue

def run(self):
        if self.login():
            while True:
                print("\n1. 借阅图书")
                print("2. 归还图书")
                print("3. 查看借阅")
                print("4. 退出系统")
                
                choice = input("请选择操作（1-4）")
                match choice:
                    case "1":
                        self.borrow_book()
                    case "2":
                        self.return_book()
                    case "3":
                        self.show_borrowed_books()
                    case "4":
                        print("Bye~")
                        break
                    case _:
                        print("无效选项，请重新选择！")
                        
```

```python
# 测试
b = BookManagement()
b.run()

```
- 登录成功才把当前会员挂到 `current_member`，后续借书还书都作用在他身上
- 菜单用 `match-case` 分发到各方法

---
## ⚠️ 避坑 Tips

### 1. 抽象类不能直接实例化，子类必须实现抽象方法
- `Member()` 直接造对象会报错；子类没实现 `get_max_books()` 同样无法实例化——这正是抽象类强制规范的作用

### 2. 先看 JSON 最外层符号决定遍历方式
- 最外层 `[]` 是列表要 `for` 遍历；`{}` 是字典按键取值。读数据前先确认结构

### 3. 私有属性靠方法访问，别在外部直接取
- `__password`、`__available_num` 外部取不到，通过 `get_password()`、`get_available_num()` 暴露只读接口

### 4. 子类有新属性时先调父类构造器
- VIPMember 先 `Member.__init__(self, ...)` 初始化继承字段，再挂自己的 `vip_level`

### 5. 加载数据用 `with open(...)`，离开块自动关文件
- `encoding="utf-8"` 显式指定，避免 Windows 下默认编码乱码



依旧图书管理系统（项目一）。
Python 基础 py8 项目练习。这一篇整理把 OOP 落地成图书管理系统：Book 类用双下划线封装可借余量；Member 继承 `ABC`、`@abstractmethod` 定义 `get_max_books` 抽象方法，普通会员 3 本、VIP `6+等级`；父类写死借还公共流程，差异点交给子类实现。数据从 books.json、members.json 读出来循环造对象，按卡号/编号存进字典；按卡号 V/N 前缀区分会员类型。抽象类不能实例化，子类不实现抽象方法也造不了对象；读 JSON 先看最外层是列表还是字典。
