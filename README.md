# Python-Templater

給要開新 Python 專案、並使用 Claude Code 協作的人：從這個範本建立 repo，就有虛擬環境腳本、`pytest` 範例、GitHub Actions 與 AI 協作規範。

[![PyTest](https://github.com/JW-Albert/Python-Templater/actions/workflows/pytest.yaml/badge.svg)](https://github.com/JW-Albert/Python-Templater/actions/workflows/pytest.yaml)

## 快速開始

需求：Linux 需要 Python 3.10 以上，含 `venv`；Windows 需要 [uv](https://docs.astral.sh/uv/getting-started/installation/)。

### Linux

```bash
git clone https://github.com/JW-Albert/Python-Templater.git
cd Python-Templater
bash python/Linux_venv.sh
bash PyTest/Linux.sh
```

最後一行應顯示 `9 passed`。

若偏好 uv，把第三行換成 `bash python/Linux_uv.sh`。它會使用 Python 3.10，沒有時由 uv 下載。

### Windows

```bat
python\Windows.bat
PyTest\Windows.bat
```

`Windows.bat` 每次都會刪除並重建 `venv\`。

### 執行範例程式

```bash
source venv/bin/activate
python src/main.py
```

會印出 `Hello, World!`。

## 建立專案後要改什麼

在 GitHub 頁面按 **Use this template** 建立新 repo，然後修改：

| 檔案 | 要改的內容 |
|---|---|
| `pyproject.toml` | `name`、`version`、`requires-python` 與相依套件 |
| `LICENSE` | 著作權人與年份 |
| `README.md` | 全部內容 |
| `src/main.py`、`tests/test_main.py` | 換成自己的程式與測試 |
| `docs/rule/README.md` | 填入專案說明，供 Claude Code 讀取 |
| `docs/rule/` 其他檔案、`CLAUDE.md` | 確認規則符合你的團隊 |
| `python/`、`PyTest/` | 刪除不使用的平台腳本 |

## 關鍵設計決策

- **設定集中在 `pyproject.toml`。** 相依套件與 `pytest` 設定都在同一個檔案，不需要 `requirements.txt` 或 `pytest.ini`。代價是要以可編輯模式安裝專案本身。
- **Linux 同時提供 venv 與 uv。** 沒有安裝 uv 也能使用，CI 就是走 venv。代價是兩支腳本要同步維護。
- **Windows 每次重建環境。** 避免殘留舊套件。代價是每次都要重新安裝。

## 驗證狀態

| 路徑 | 狀態 |
|---|---|
| `Linux_venv.sh` 與測試 | 由 CI 在 `ubuntu-latest`、Python 3.10 執行 |
| `Linux_uv.sh` 與測試 | 2026-12-30 於 macOS、Python 3.10.19 手動執行通過；Linux 尚未驗證 |
| Windows 腳本 | 尚未驗證 |

## 限制

- `docs/rule/` 的部分規範以 GitLab 流程撰寫，但 CI 使用 GitHub Actions。
- `docs/LOCAL/` 是規範中放個人筆記的位置，但 `.gitignore` 沒有排除它，提交前請自行確認。
- 安裝時會把 `src`、`python`、`PyTest` 與 `docs` 都視為頂層套件。要發佈套件前，請先調整 `pyproject.toml` 的 `packages.find`。

## 文件

- [開發環境與新增套件](docs/development.md)
- [專案說明範本與規範](docs/rule/README.md)

## 授權

[MIT](LICENSE)
