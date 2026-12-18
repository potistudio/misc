# Python 環境

## 方針

- **システム Python (`/usr/bin/python3`) は pacman 管理のまま維持し、uv 管理へ移行しない。**
  - Arch のシステムパッケージ（`gdb`, `kitty`, `obs-studio`, `python-gobject`, `vapoursynth` 等）が `/usr/bin/python3` に依存している。
  - システム側の site-packages には `gi` (`python-gobject`) などシステム固有のパッケージがあり、uv 管理 Python へ置き換えるとシステムツールやスクリプトが壊れる。
- **開発・アプリケーション用の Python は uv で管理する。**
  - インタープリタ（`uv python install`）・仮想環境（`uv venv`）・依存解決（`uv add` / `uv run`）・CLI ツール（`uv tool`）を uv に集約する。
  - uv 管理 Python は `~/.local/share/uv/python/` に自己完結で配置されるため、pacman 更新と衝突しない。
- **システム Python への pip 導入は行わない。**
  - Arch は PEP 668 に従い `EXTERNALLY-MANAGED` を設定しており、`pip` 自体も未導入。`--break-system-packages` で破らない。

## 役割分担

| 用途 | 使用する Python | 管理 |
| :--- | :--- | :--- |
| システムツール・pacman フック・`gi` 等のシステムパッケージ利用 | `/usr/bin/python3` (3.14.10) | pacman (`python`) |
| 開発プロジェクトの venv・スクリプト・依存 | uv 管理 CPython (3.14.11) | `uv` |
| 開発用 CLI ツール（ruff 等） | `uv tool` またはプロジェクトの dev 依存 | `uv` |

## 現状

- **システム Python**: `python 3.14.10-4`（`/usr/bin/python` → `python3` → `python3.14`）
  - `python-gobject 3.58.2-1` 導入済み（`import gi` 動作）
  - `pip` 未導入 / サードパーティパッケージは実質なし
- **uv**: `uv 0.13.17-1.1`（pacman）
  - uv 管理 CPython **3.14.11**（`~/.local/share/uv/python/cpython-3.14.11-linux-x86_64-gnu`）
  - `~/.local/bin/python3.14` が uv 管理 3.14.11 への symlink
  - uv 管理側には `pip 26.3.1` のみ導入済み
  - uv tools: なし
- **未使用のバージョン管理ツール**: `pyenv` / `conda` / `pipx` は未導入。`mise` は導入済みだが管理対象は Node.js / pnpm / biome のみで Python は対象外。
- **システム Python のパッケージ依存先**（`pacman -Qi python` Required By）:
  `gdb`, `gdb-common`, `kitty`, `kitty-shell-integration`, `llvm-lit`, `obs-studio`, `python-gobject`, `vapoursynth`

## 導入・設定の要点

- プロジェクト作業:

  ```bash
  uv init
  uv venv --python 3.14
  uv add <package>
  uv run python script.py
  ```

- 別バージョンの追加: `uv python install 3.13` など（`uv python list` で利用可能バージョンを確認）
- CLI ツール: `uv tool install <tool>`（例: `uv tool install ruff`）
- キャッシュ:
  - 通常は `~/.cache/uv`
  - `~/.bashrc` で USB SSD (`/mnt/Hot`) 接続時に `UV_CACHE_DIR=/mnt/Hot/cache/uv` へ切替（未接続時はローカルにフォールバック）

## やらないこと

- `/usr/bin/python3` の symlink 差し替え・uv 管理インタープリタへの置換
- `sudo pacman -S python-pip` / `uv pip install --system` / `pip install --break-system-packages`
- `python` / `python3` を uv 管理側へ symlink してデフォルト化（`gi` などシステムパッケージ利用やシステムスクリプトと衝突し得る）

## ハマりどころ・メモ

- **`python` / `python3` と `python3.14` で解決先が異なる**:
  - `PATH` では `~/.local/bin` が `/usr/bin` より先だが、`~/.local/bin` にあるのは `python3.14` のみ。
  - `python` / `python3` → `/usr/bin/python3` (システム 3.14.10)
  - `python3.14` → `~/.local/bin/python3.14` (uv 管理 3.14.11)
  - プロジェクトでは `uv run` や `.venv/bin/python` を明示する。
- システム Python には `numpy` 等の開発用パッケージはほぼ入っていないため、必要な依存は必ず uv の venv 側へ入れる。
- `~/.pi-lens/pip-tools/` は pi-lens 用のツール専用 venv（base はシステム 3.14.10、`ruff` / `jedi-language-server` / `yamllint` 等）。開発プロジェクトには使わない。
- GPU 開発との整合: PyTorch / JAX / CuPy 等は uv（wheel 同梱 CUDA ランタイム）、`nvcc` 必須時は `pixi`、重い CUDA ビルドは Podman コンテナ（詳細は [nvidia.md](nvidia.md#gpu-開発ツールチェーン方針)）。

## 参考

- [Python - ArchWiki](https://wiki.archlinux.org/title/Python)
- [uv documentation](https://docs.astral.sh/uv/)
- [PEP 668](https://peps.python.org/pep-0668/)
