# Arch Linuxシステム構成

ソフトウェアの構成要素/選択をまとめたドキュメントです。

---

## ハードウェア・周辺機器

| 部位                     | 構成                                                                                                  | 補足                                                                 |
| :----------------------- | :---------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------- |
| **マザーボード**         | ASRock B550M-ITX/ac                                                                                   | Mini-ITX / AM4                                                       |
| **CPU**                  | AMD Ryzen 5 5600X                                                                                     | 6C / 12T                                                             |
| **GPU**                  | NVIDIA GeForce RTX 3060 12GB (LHR)                                                                    | GA106 / VRAM 12 GiB                                                  |
| **メモリ**               | 16 GB RAM                                                                                             | —                                                                    |
| **メイン SSD (NVMe)**    | WD_BLACK SN850 500GB (`WDS500G1X0E-00AFY0`)                                                           | Arch Linux (`/`) + Windows デュアルブート                            |
| **データ HDD (SATA ×4)** | Seagate IronWolf 4TB (`ST4000VN008`)<br>Toshiba 1TB (`MQ01ABD100`)<br>Seagate 500GB (`ST500LT012`) ×2 | `/mnt/Data`<br>`/mnt/Archived`<br>`/mnt/Workspaces`, `/mnt/Windows2` |
| **外付けストレージ**     | 256GB クラス USB SSD (JMicron ケース)                                                                 | exFAT                                                                |
| **ディスプレイ**         | Philips `242E2F`                                                                                      | 23.8 インチ / 1920×1080 / DisplayPort 接続                           |
| **キーボード**           | NuPhy Air75 V2                                                                                        | —                                                                    |
| **マウス**               | Logitech G402                                                                                         | —                                                                    |
| **マイク**               | USB コンデンサーマイク                                                                                | DCMT Technology                                                      |
| **VR ヘッドセット**      | Oculus Quest 2                                                                                        |                                                                      |

---

## OS・カーネル・ブート

| 領域                        | 選択                                                            | 設定・補足                                                                                                    |
| :-------------------------- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **ディストリビューション**  | Arch Linux                                                      |                                                                                                               |
| **パッケージリポジトリ**    | CachyOS (`x86-64-v3`) + Arch 公式 (`core`, `extra`, `multilib`) | `cachyos-v3` / `cachyos-core-v3` / `cachyos-extra-v3` / `cachyos` を優先配置                                  |
| **AUR ヘルパー / 外部配布** | `yay` (`yay-bin`) のみ                                          | Flatpak / Snap は未使用                                                                                       |
| **カーネル**                | `linux-cachyos`                                                 | 標準 `linux` / `linux-lts` / `linux-zen` ではなく CachyOS カーネル                                            |
| **CPU スケジューラ**        | 標準スケジューラ（`sched_ext` 無効）                            | `scx-scheds` / `scx-tools` は導入済み（切替可能状態）                                                         |
| **GPU ドライバ**            | [`linux-cachyos-nvidia-open`](../software/nvidia.md)            | オープンカーネルモジュール版を採用。`mkinitcpio` で早期ロード (`nvidia nvidia_modeset nvidia_uvm nvidia_drm`) |
| **ブートローダー**          | [GRUB 2](../software/grub.md) (`os-prober` 有効)                | UEFI / Secure Boot 無効 / Windows デュアルブート（100 MiB 共有 ESP のため `ext4` 上の `/boot` を直接読める GRUB を維持） |

---

## 3. ストレージ・メモリ・カーネルチューニング

| 領域                        | 選択                                                                   | 設定・補足                                                                                                                                   |
| :-------------------------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **ルートファイルシステム**  | `ext4` (`noatime`)                                                     | Btrfs / XFS 等ではなく ext4                                                                                                                  |
| **NTFS マウント方式**       | カーネル `ntfs3` + `x-systemd.automount`                               | `nofail`, `windows_names`, `x-systemd.device-timeout=10s` でオンデマンド自動マウント                                                         |
| **EFI マウント方式**        | `/efi` + `x-systemd.automount`                                         | アイドル 1 分でアンマウント (`x-systemd.idle-timeout=1min`)                                                                                  |
| **スワップ構成**            | `zram` (RAM 等倍, `zstd`, 優先度 100) + `/swapfile` (8 GiB, 優先度 10) | カーネル引数 `zswap.enabled=0` で zswap を無効化し zram に一本化                                                                             |
| **OOM 対策**                | `earlyoom`                                                             | カーネル OOM Killer 発動前に早期回避                                                                                                         |
| **NVMe 省電力制御**         | `nvme_core.default_ps_max_latency_us=0`                                | 省電力ステート移行による遅延・フリーズ回避                                                                                                   |
| **GPU プロファイリング**    | `NVreg_RestrictProfilingToAdminUsers=0`                                | `/etc/modprobe.d/` で一般ユーザーからの Nsight 計測を許可                                                                                    |
| **sysctl（ネットワーク）**  | TCP BBR + `fq`                                                         | `tcp_fastopen=3`, `tcp_mtu_probing=1`, 送受信バッファ最大 16 MiB (`99-performance.conf`)                                                     |
| **sysctl（I/O・VM）**       | HDD 向け writeback 制限 + 開発向け VM 調整                             | `dirty_background_bytes=64MB`, `dirty_bytes=256MB`, `vfs_cache_pressure=50`, `compaction_proactiveness=0`, `inotify.max_user_instances=8192` |
| **sysctl（zram 最適化）**   | ArchWiki 推奨プロファイル                                              | `swappiness=180`, `watermark_boost_factor=0`, `watermark_scale_factor=125`, `page-cluster=0` (`99-vm-zram.conf`)                             |
| **sysctl（CPU・緊急復旧）** | NMI Watchdog / Split-Lock 緩和を無効化 + Magic SysRq 全許可            | `nmi_watchdog=0`, `split_lock_mitigate=0`, `kernel.sysrq=1` (`99-magic-sysrq.conf`)                                                          |

---

## 4. デスクトップ・GUI スタック

| 領域                          | 選択                                                                                  | 設定・補足                                                      |
| :---------------------------- | :------------------------------------------------------------------------------------ | :-------------------------------------------------------------- |
| **ログイン方式**              | ディスプレイマネージャなし (`getty@tty1` 自動ログイン)                                | `/etc/systemd/system/getty@tty1.service.d/autologin.conf`       |
| **ディスプレイ / コンポジタ** | Wayland + **[ShojiWM](../software/shojiwm.md)** (`shoji_wm --tty`)                    | バー: `shoji-bar-4` / X11 互換: `xorg-xwayland`                 |
| **XDG ポータル**              | `xdg-desktop-portal-shojiwm` + `xdg-desktop-portal-gtk`                               | —                                                               |
| **Qt 統合**                   | `qt6ct`                                                                               | `QT_QPA_PLATFORM=wayland;xcb`, `QT_QPA_PLATFORMTHEME=qt6ct`     |
| **日本語入力 (IME)**          | [`fcitx5`](../software/fcitx5.md) + `meltype` / `fcitx5-mozc`                         | `QT_IM_MODULE=fcitx` / `GTK_IM_MODULE=fcitx`                    |
| **サウンド**                  | PipeWire + WirePlumber                                                                | `pipewire-pulse` / `pipewire-alsa` / `pipewire-jack` 互換層あり |
| **ターミナル**                | `kitty`                                                                               | —                                                               |
| **スクリーンショット**        | `grim` + `slurp`                                                                      | —                                                               |
| **クリップボード**            | `wl-clipboard` + `cliphist`                                                           | —                                                               |
| **鍵管理 / 認可エージェント** | `gnome-keyring` + `polkit-gnome`                                                      | —                                                               |
| **フォント / カーソル**       | `ttf-udev-gothic`, `inter-font`, `noto-fonts-cjk`, `noto-fonts-emoji`, `apple_cursor` | —                                                               |

---

## 5. ネットワーク・セキュリティ

| 領域                         | 選択                                       | 設定・補足                                                          |
| :--------------------------- | :----------------------------------------- | :------------------------------------------------------------------ |
| **ネットワーク管理**         | `NetworkManager`                           | `systemd-networkd` 単独ではなく NM を採用                           |
| **DNS / ローカル名前解決**   | `systemd-resolved` + `avahi-daemon` (mDNS) | Tailscale MagicDNS 連携                                             |
| **VPN / トンネル**           | **Tailscale** + **cloudflared**            | メッシュ VPN + Cloudflare Tunnel                                    |
| **ホスト側ファイアウォール** | なし（サービス無効）                       | `nft` / `iptables` パッケージのみ存在し、ルール適用サービスは未稼働 |

---

## 6. 開発ツールチェーン・ランタイム

| 領域                        | 選択                                                                   | 設定・補足                                        |
| :-------------------------- | :--------------------------------------------------------------------- | :------------------------------------------------ |
| **バージョン管理 (ツール)** | `mise`                                                                 | Node.js (LTS), `pnpm`, `biome` を管理             |
| **JS / TS エコシステム**    | Node.js + `pnpm` + `Biome`                                             | —                                                 |
| **C / C++ ビルド**          | GCC + Clang / CMake + Ninja / **`mold`**                               | 高速リンカとして `mold` を導入                    |
| **Rust**                    | `rustup`                                                               | —                                                 |
| **Python**                  | システム: `python` / 開発: `uv` ([方針](../software/python.md))        | システムは置換せず、venv・依存は `uv` 管理        |
| **GPU 開発 / 計測**         | [ホスト常駐なし（オンデマンド運用）](../software/nvidia.md#gpu-開発ツールチェーン方針) | Python は `uv`、軽量計算は Vulkan、`nvcc` 必須時のみ `pixi`（分割 CUDA）またはコンテナ。`cuda` / `nsight-*` は常駐しない |
| **VCS / GitHub**            | `git` + `git-lfs` + `gh` (GitHub CLI)                                  | —                                                 |
| **エディタ / AI 開発**      | VS Code / T3 Code / Claude Code / Antigravity (`agy`) / `llama-server` | クラウド系エージェント + ローカル推論サーバー併用 |
| **モバイル開発・連携**      | `android-tools` (`adb`) + `android-udev`                               | —                                                 |

---

## 7. アプリケーション・運用

| 領域                             | 選択                                                                            | 設定・補足                                  |
| :------------------------------- | :------------------------------------------------------------------------------ | :------------------------------------------ |
| **ブラウザ**                     | [Vivaldi](../software/vivaldi.md) (+ `vivaldi-ffmpeg-codecs`)                   | —                                           |
| **コミュニケーション**           | Vesktop                                                                         | 公式 Discord ではなく Vesktop を採用        |
| **メディア / 配信 / アーカイブ** | OBS Studio, [VLC](../software/vlc.md), FFmpeg (+ `libva-nvidia-driver`), PeaZip | —                                           |
| **互換**                         | Wine (+ `wine-nvidia-libs-bin`)                                                 | —                                           |
| **電源管理**                     | `power-profiles-daemon` + `nvidia-suspend/resume/hibernate`                     | —                                           |
| **定期メンテナンス**             | `paccache.timer` + `fstrim.timer`                                               | パッケージキャッシュ自動整理・週次 SSD TRIM |
| **メディアプレイヤー**           | [VLC media player](../software/vlc.md)                                          | -                                           |
| **CAD**                          | SolidCraft                                                                      | CAEとして、CalculiXを使用                   |
| **VR**                           | WiVRn                                                                           | -                                           |


### コミュニケーション

- Vesktop
- Slack
