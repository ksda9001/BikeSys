# BikeSys · 共享单车管理系统

[English](README.en.md)

使用 Python Tkinter 和 SQLite3 实现的桌面端共享单车管理系统。无需独立数据库服务器，业务记录保存在本地 SQLite 数据库中。

## 功能

- 本地演示登录界面，读取工作目录中的 SQLite 数据库。
- 单车收入、状态和定位记录。
- 区域收入与客户信息管理。
- Tkinter 界面与 SQLite 表结构示例。

## 快速开始

需要 Python 3 与可用的 Tkinter（Python 标准库中的 SQLite3 已用于存储）。历史缓存文件显示原开发环境使用过 Python 3.8；其他版本尚未重新验证。

在仓库目录运行：

```bash
python loginpage.py
```

仓库包含 `bikesys.db`，请先复制备份，并在独立目录操作。不建议用源码中的演示账号或示例数据管理真实客户。现有数据库不需要重新建表即可用于适配性测试；运行建表或插入脚本前务必在数据库副本上核对行为。

## 项目结构

| 文件 | 用途 |
| --- | --- |
| [loginpage.py](loginpage.py) | 程序入口与登录界面 |
| [main_page.py](main_page.py) | 数据管理主界面 |
| [instructions.py](instructions.py) | 使用说明窗口 |
| [sqlite_check.py](sqlite_check.py) | SQLite 检查 |
| [sqlite_table_create.py](sqlite_table_create.py) | 表定义与创建 |
| [sqlite_table_input.py](sqlite_table_input.py) | 数据插入示例 |

## 操作示例（只用副本）

在工作目录先确认图形界面和 SQLite 支持：

```bash
python -c "import tkinter, sqlite3; print(sqlite3.sqlite_version)"
python loginpage.py
```

启动后的登录窗口带有本地演示账户提示，按界面提示输入即可；它不是可管理真实账号的认证系统。进入功能选择后，点击“车状态”等模块查看表格；用“查询”或“刷新”确认数据库副本可读。只在副本中练习“插入”“更新”或“删除”，并重新打开该表核对结果。

SQLite 文件相对当前工作目录读取。若看到 no such table 或空数据，首先检查是否在项目目录运行、是否复制了原 `bikesys.db`，以及是否选中了正确副本；不要立刻执行建表或重置。

## 状态与许可

旧版本地桌面项目，未重新运行 GUI 或修改数据库文件。真实客户信息应使用独立、受控的存储，且不应将现有演示认证直接用于生产。

[GPL-3.0 或后续版本](LICENSE)，详见 [COPYING](COPYING)。

