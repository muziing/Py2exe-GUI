# 项目开发指南（AGENTS.md）

本文档约定 Py2exe-GUI 后续单人开发所使用的 Git 工作流、环境管理、代码风格与验证要求。

## 项目简介

Py2exe-GUI 是基于 PySide6 的 PyInstaller 图形界面，跨平台支持 Windows、Linux、macOS。
源码位于 `src/py2exe_gui/`，入口脚本为 `src/Py2exe-GUI.py`，开发脚本位于 `dev_scripts/`。

## 分支与 Git 工作流

### 分支模型

- `main` 是唯一长期主干分支，始终保持在可运行、可发布状态。
- **不保留长期 `dev`、`develop` 分支**；所有开发使用短生命周期主题分支，合并后立即删除。
- 分支命名约定：
  - `feat/<slug>`：新功能
  - `fix/<slug>`：缺陷修复
  - `refactor/<slug>`：重构
  - `docs/<slug>`：文档
  - `chore/<slug>`：杂项、配置、工具
  - `deps/<slug>`：依赖升级
- 发布通过 `main` 上的 tag/Release 完成，通常不建立长期 `release` 分支。

### 日常开发流程

```bash
# 开始工作前同步主干
git switch main
git pull --ff-only
git fetch --prune

# 创建主题分支
git switch -c fix/<slug>

# 完成修改后执行本地检查并提交
git add <files>
git commit -m "fix: 简要说明本次修改"

# 推送并创建 PR
git push -u origin fix/<slug>
gh pr create --fill

# 检查通过后合并：统一使用 squash，并自动删除分支
gh pr merge --squash --delete-branch

# 返回主干并同步
git switch main
git pull --ff-only
```

约定：

- 除极小的文档修正外，变更应通过主题分支 + PR 合入 `main`。
- PR 合并统一使用 **squash merge**，保持 `main` 线性、一个 PR 对应一个清晰提交。
- 合并后分支由 GitHub 自动删除（仓库已开启 `delete_branch_on_merge`），本地也要及时清理。
- 提交信息采用 Conventional Commits 风格：`feat:`、`fix:`、`refactor:`、`docs:`、`chore:`、`deps:`；描述使用简洁中文或英文均可，但需保持统一。
- 不重写已推送的公共分支历史，不对 `main` 强制推送。
- 依赖机器人（Dependabot）和 pre-commit.ci 的 PR 同样遵守“检查通过后 squash 合入、分支删除”的规则；长期失败或过期的机器人分支应关闭清理，不让其堆积。
- `.pre-commit-config.yaml` 中的工具版本应与 `poetry.lock` 中对应开发依赖版本保持同步，避免本地检查与 CI 结果不一致。

### 发布与版本

- 发布使用 annotated tag，从最新的 `main` 创建：

```bash
git switch main
git pull --ff-only
git tag -a vX.Y.Z-beta -m "Release vX.Y.Z-beta"
git push origin vX.Y.Z-beta
gh release create vX.Y.Z-beta --generate-notes
```

- 当前版本号同时存在于 `pyproject.toml`、`src/py2exe_gui/__init__.py` 和 `src/py2exe_gui/Constants/app_constants.py`，修改版本时三处必须一致，可用 `dev_scripts/check_funcs.py` 中的 `check_version_num()` 校验。

## 开发环境

- 使用 Poetry 管理依赖，Python 解释器使用项目允许范围内的版本（`>=3.9, <3.14`，本地开发推荐 Python 3.12）。
- 虚拟环境固定在项目目录的 `.venv`（`poetry.toml` 中的本地配置不提交；不要把它加入版本控制）。
- 安装依赖：

```bash
poetry install --with dev --extras "AddOns"
```

- 网络访问优先使用清华 PyPI 镜像；本机 GitHub 访问需要时显式设置代理：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890
```

- Git 访问 GitHub 时必须强制 HTTP/1.1：

```bash
git -c http.version=HTTP/1.1 fetch
git -c http.version=HTTP/1.1 push
```

- 已启用 pre-commit 钩子；修改代码后应保证钩子通过：

```bash
source .venv/bin/activate
pre-commit run --all-files
```

## 代码风格与质量要求

- 遵循 PEP 8；格式化使用 `black`（行宽 88），导入排序使用 `isort`（black profile），并使用 `ruff` 与 `mypy` 做静态检查。
- 所有模块、类、函数、方法需要有中文文档字符串；复杂逻辑添加中文行内注释。
- 公共接口应有完整的类型注解，修改后应尽量使 `mypy src` 保持通过。
- 新增 PyInstaller 参数或功能时必须考虑 Windows/Linux/macOS 跨平台差异；例如 `--add-data` / `--add-binary` 的路径分隔符必须使用 `os.pathsep`，不能硬编码 `:`。
- 不要在 Qt GUI 主线程中执行耗时的阻塞子进程（如 `pip list`、解释器探测等）；新增此类操作应异步处理并考虑异常兜底。
- 输入校验要明确：脚本、图标、数据文件、二进制文件、项目名称等选项在传给 PyInstaller 前应进行有效性检查。
- 使用 `pathlib.Path` 处理路径；用户可见文本尽量接入 Qt 翻译机制，不要新增无功能的占位菜单或按钮。
- 不要提交 `.venv/`、缓存目录、构建产物、临时文件或本地未跟踪的 `poetry.toml`。

## 验证要求

提交 PR 前至少执行：

```bash
source .venv/bin/activate
black --check src dev_scripts
isort --check-only src dev_scripts
ruff check src dev_scripts
mypy src
pre-commit run --all-files
```

GUI 冒烟测试（无显示环境）：

```bash
QT_QPA_PLATFORM=offscreen timeout 5 .venv/bin/python src/Py2exe-GUI.py
```

- 项目目前尚无自动化测试目录。新增非 GUI 核心逻辑（校验器、参数拼接、环境探测、文件读写等）时，应在 `tests/` 下补充 `pytest` 测试。
- 修改依赖或锁文件后，应同步更新本地 `.venv` 并验证程序可正常启动。
