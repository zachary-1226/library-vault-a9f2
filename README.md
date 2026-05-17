# library-vault-a9f2

这是一个基于 Python 和 Django 构建的轻量级图书管理系统。该系统设计直观，支持图书的信息维护、状态追踪（可售、已售、可租赁、已租赁等状态切换）、报表分析以及数据统计功能，非常适合用于个人或小型图书馆的数据管理。

## 运行环境

- Python 3.9+
- SQLite (系统内置)

## 快速启动

1. **安装依赖**
   在终端中运行以下命令安装系统所需的全部 Python 库：
   ```bash
   pip install -r requirements.txt
   ```

2. **迁移数据库**
   执行数据库迁移，初始化本地数据表结构：
   ```bash
   python run_lms.py migrate
   ```

3. **运行服务**
   启动本地开发服务器：
   ```bash
   python run_lms.py runserver
   ```
   服务启动后，可在浏览器中访问 `http://127.0.0.1:8000/` 开启使用。
