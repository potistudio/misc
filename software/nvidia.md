# NVIDIA (ドライバ / VA-API / 電源管理)

## 選んだ理由
- RTX 3060 (Ampere) 向けにオープンカーネルモジュール版 (`linux-cachyos-nvidia-open`) を採用し、`linux-cachyos` カーネルと整合させている。

## 導入・設定の要点
- パッケージ: `linux-cachyos-nvidia-open`, `nvidia-utils`, `libva-nvidia-driver`
  - Vulkan 基盤（`vulkan-icd-loader`, `spirv-tools`, `glslang` 等・合計 30〜40 MiB 程度）および `ocl-icd`（`ffmpeg` の必須依存・約 0.5 MiB）はそのまま維持。
- 早期 KMS ロード (`/etc/mkinitcpio.conf`):
  ```bash
  MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
  ```
- 一般ユーザーからの GPU プロファイリング許可 (`/etc/modprobe.d/`):
  ```conf
  options nvidia NVreg_RestrictProfilingToAdminUsers=0
  ```
- VA-API ハードウェアデコード (`~/.config/environment.d/nvidia-vaapi.conf`):
  ```ini
  LIBVA_DRIVER_NAME=nvidia
  NVD_BACKEND=direct
  ```
- サスペンド / ハイバネート対応（systemd）:
  - `nvidia-suspend.service`
  - `nvidia-resume.service`
  - `nvidia-hibernate.service`

## GPU 開発・ツールチェーン方針
`/`（95 GB）の容量圧迫と `pacman -Syu` ごとの大容量更新を避けるため、ホスト OS にはドライバと軽量基盤のみを置き、巨大な開発ツールキットは常駐させない。

- **ホスト常駐させないもの**:
  - `cuda`（約 6 GiB）・`nsight-compute`（約 1.5 GiB）・`nsight-systems`（約 1.2 GiB）は `pacman` で常駐させない。
  - OpenCL ドライバ（`opencl-nvidia`・約 92 MiB）も通常は不要とし、OpenCL 依存アプリを使うときだけ都度導入する。
- **開発時の使い分け（軽い順に採用）**:

| 用途 | 採用する手段 | 理由 |
| :--- | :--- | :--- |
| **Python / AI 開発**（PyTorch, JAX, CuPy 等） | `uv`（OS 側 CUDA なし） | wheel 同梱の CUDA ランタイムで完結する |
| **汎用 GPU 計算・ローカル推論**（`llama.cpp` 等） | Vulkan バックエンド / Vulkan Compute | 開発ツール込みでも数十 MiB で軽量・ベンダー非依存 |
| **`nvcc` / CUDA ヘッダ必須の開発**（CUDA カーネル・C 拡張ビルド等） | `pixi`（`conda-forge` の分割 CUDA） | `cuda-nvcc` + `cuda-cudart-dev` なら数百 MiB。プロジェクトごとにバージョン固定でき、不要時は `.pixi/` 削除で戻せる |
| **フル CUDA 環境・隔離が必要な重いビルド** | Podman + `nvidia-container-toolkit` | ホストを汚さず、使い終わったらイメージごと破棄できる |

- **キャッシュ配置**:
  - 膨らみやすい開発キャッシュやモデル重みは `/mnt/Hot/cache/`（外付け SSD・未接続時はローカルへフォールバック）へ逃がす（`UV_CACHE_DIR` 等を設定済み。必要に応じて `PIXI_CACHE_DIR` / `HF_HOME` / コンテナ保存先も同様に配置）。

## ハマりどころ・メモ
- Nsight Compute / Nsight Systems を一般ユーザーで動かすには `NVreg_RestrictProfilingToAdminUsers=0` が必須（都度導入した際もそのまま効くよう設定を残している）。
- GPU ハング時の緊急復旧手段として `/etc/sysctl.d/99-magic-sysrq.conf` で `kernel.sysrq = 1` を有効化している（`Alt+SysRq+R,E,I,S,U,B`）。

## 参考
- https://wiki.archlinux.org/title/NVIDIA
- https://github.com/elFarto/nvidia-vaapi-driver
