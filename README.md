# 招聘资料助手 · T01 发布版

Streamlit 网页应用：从 AI 提取招聘字段、入库、搜索、查看原文并提问。

## 启动

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

首次启动会自动创建空资料库（`data/jobs.db`），页面顶部会有两个视图切换。

## 配置密钥（AI 提取 / 问答功能）

两种方式任选其一，代码会自动按优先级读取：

**本地开发** — 在项目根目录新建 `.env` 文件（已被 .gitignore 忽略）：

```toml
COURSE_API_KEY = "你的测试密钥"
COURSE_BASE_URL = "课程接口地址"
COURSE_MODEL = "模型名称"
```

**Streamlit Community Cloud 部署** — 在平台的 **Advanced settings → Secrets** 区按上面三个变量名填写，不用上传 `.env`。

## 导入教学样例

AI 空库启动后，进入 **资料管理视图 → Excel 批量导入**，选取 `materials/01_教学模拟招聘资料_20条.xlsx`，确认后导入。

## 部署到 Streamlit Cloud

1. 把本目录推到 GitHub 私有仓库（不要包含 `.env`、`data/jobs.db`、`.git/`、`.venv/`）
2. 在 Cloud 新建应用，选仓库和分支，Main file path 填 `app.py`
3. 在 Secrets 填好上面三个 `COURSE_*` 变量，点 Deploy
4. 启动成功后去 **资料管理视图** 导入核准的教学样例

## 文件结构

| 路径 | 用途 |
| --- | --- |
| `app.py` | Streamlit 入口，两个视图 |
| `core/storage.py` | SQLite 资料库读写 |
| `core/extractor.py` | AI 字段提取 + 配置读取 |
| `core/excel_importer.py` · `excel_page.py` | Excel 导入校验与界面 |
| `core/qa.py` · `qa_page.py` | 原文提问界面 |
| `core/models.py` | 14 字段定义与格式检查 |
| `materials/` | 核准的教学 Excel 样例 |
| `data/` | 本地 SQLite（云端不会保留） |
