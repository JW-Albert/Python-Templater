# 開發環境與新增套件

這份文件給要修改專案或新增套件的開發者。

## 安裝工具

Ubuntu / Debian：

```bash
sudo apt update && sudo apt install -y python3 python3-pip python3-venv
```

Windows PowerShell 安裝 uv：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Windows 腳本固定使用 Python 3.10.19，由 uv 下載，不需要另外安裝。

## 新增套件

執行時需要的套件寫在 `pyproject.toml` 的 `[project]`：

```toml
[project]
dependencies = ["requests"]
```

只在開發時使用的套件加到 `dev`：

```toml
[project.optional-dependencies]
dev = ["pytest"]
```

修改後重新安裝。

Linux（venv）：

```bash
venv/bin/pip install -e ".[dev]"
```

Linux（uv）：

```bash
uv pip install --python venv/bin/python -e ".[dev]"
```

Windows：

```bat
uv pip install --python venv\Scripts\python.exe -e ".[dev]"
```

## 測試

`pytest` 的設定在 `pyproject.toml` 的 `[tool.pytest.ini_options]`：`src` 會加入匯入路徑，所以測試可以直接寫 `from main import ...`。

推送到 `main`，或對 `main` 開啟、更新 Pull Request 時，[GitHub Actions](../.github/workflows/pytest.yaml) 會執行 `python/Linux_venv.sh` 與 `PyTest/Linux.sh`。
