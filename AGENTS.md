# AGENTS.md

## Cursor Cloud specific instructions

### 产品形态

本仓库是 **Python 库** `langgraph-checkpoint-mysql`，不是 Web 应用或多服务 monorepo。没有 `npm run dev` 或长期运行的开发服务器；本地开发 = 安装依赖 +（集成测试时）启动 MySQL + 运行 pytest 或 Python 脚本。

### 依赖与工具

- **包管理**：`uv`（`uv.lock`）。CI 使用 `uv sync --frozen --group dev`。
- **Python**：`>=3.10`（当前 VM 常用 3.12）。
- **集成测试**：需要 **Docker** 与 **Docker Compose**（`tests/compose-mysql.yml`）。

### Docker（Cloud VM 注意）

- 测试用 MySQL 通过 `make start-mysql` 启动，映射到 **`localhost:5441`**（不是 README 示例里的 3306）。
- 测试连接串见 `tests/conftest.py`：`mysql://mysql:mysql@localhost:5441/`。
- 若出现 `permission denied` 访问 `docker.sock`，需确保 `dockerd` 已运行且当前用户可访问 socket（例如 `chmod 666 /var/run/docker.sock` 或将用户加入 `docker` 组）。
- 本环境曾使用 `fuse-overlayfs` 存储驱动与 `iptables-legacy`；若 Docker 拉镜像失败，先检查 `docker info` 与 daemon 日志。

### 常用命令（详见 `Makefile` / `README.md`）

| 任务 | 命令 |
|------|------|
| Lint（包） | `make lint_package` |
| Lint（测试） | `make lint_tests` |
| 全量测试（MySQL 8） | `make test`（自动 `start-mysql` → pytest → 失败时 `stop-mysql`） |
| 仅启动 MySQL | `make start-mysql` |
| 停止 MySQL | `make stop-mysql` |
| 构建发行包 | `uv build` |
| MariaDB 矩阵（可选） | `make test-mariadb` |

### 核心功能验证（hello-world）

在 MySQL 已监听 5441 时，可用 README 中的 `PyMySQLSaver` 示例，将 `DB_URI` 改为 `mysql://mysql:mysql@localhost:5441/mysql`，调用 `.setup()` 后 `put` / `get` / `list` 验证 checkpoint 往返。

### 服务一览

| 服务 | 何时需要 |
|------|----------|
| MySQL（Docker，:5441） | `make test`、`make test_watch`、任何依赖 `tests/conftest.py` 的 pytest |
| MariaDB（Docker，:5441） | 仅 `make test-mariadb`（与 MySQL compose 同端口，勿同时启动） |
