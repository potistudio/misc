# misc

雑多なドキュメント・システム構成メモ・スニペット・調査ログなどをまとめて管理するリポジトリです。

## ディレクトリ方針

必要になったタイミングでトップレベルに分類フォルダを増やします。

- `system/` — マシン単位の全体構成（選択・設計の一覧）
- `software/` — 個別ソフトウェアの設定要点・キーバインド・ハマりどころ（詳細を書きたいものだけ切り出す）
- `notes/` — 調査メモ・手順書・備忘録
- `snippets/` — 小さなスクリプトやワンライナー
- `configs/` — 共有可能な設定断片（※機密情報は含めないこと）

## 収録ファイル

### `system/`
- [`system/archlinux.md`](system/archlinux.md) — Arch Linux ワークステーションの選択・設計一覧

### `software/`
- [`software/_template.md`](software/_template.md) — 新規ページ用テンプレート
- [`software/shojiwm.md`](software/shojiwm.md) — ShojiWM + `shoji-bar-4` 設定・キーバインド
- [`software/fcitx5.md`](software/fcitx5.md) — fcitx5 + `meltype`・Wayland IME 設定
- [`software/grub.md`](software/grub.md) — GRUB 2 採用理由・Windows デュアルブート (100 MiB ESP) での構成メモ
- [`software/nvidia.md`](software/nvidia.md) — NVIDIA ドライバ・VA-API・電源管理・GPU 開発方針 (CUDA / Vulkan / OpenCL)
- [`software/vlc.md`](software/vlc.md) — VLC の最小プラグイン構成 (`vlc` + `vlc-plugin-ffmpeg`)
- [`software/vivaldi.md`](software/vivaldi.md) — Vivaldi ブラウザ構成 (`vivaldi` + `vivaldi-ffmpeg-codecs`)・Wayland 起動設定
- [`software/python.md`](software/python.md) — Python 環境方針（システム Python は pacman 管理、開発は `uv` 管理）
- [`software/pikaur.md`](software/pikaur.md) — pikaur 導入方針・設定要点・シェルエイリアス
- [`software/fontconfig.md`](software/fontconfig.md) — Fontconfig / フォントレンダリング設定（`hintnone` + グレースケールAA）
- [`software/vite-plus.md`](software/vite-plus.md) — Vite+ 環境方針（Node/PM 管理は mise に一本化、Vite+ はツールチェーン用途・`vp env off` で system-first）

> **Note**: このリポジトリは Public です。トークン・認証情報・プライベートなホスト名や IP 等はコミットしないよう注意してください。
