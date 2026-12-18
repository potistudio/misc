# ShojiWM

## 選んだ理由
- TypeScript / TSX でコンポジタ設定・装飾・アニメーションまで記述できる Wayland コンポジタ。
- シェル（[shoji-bar-4](https://github.com/bea4dev/shoji-bar-4)）と組み合わせて Material 3 Expressive ベースのデスクトップを構成。

## 導入・設定の要点

- 起動: `/usr/bin/shoji_wm --tty`（`getty@tty1` 自動ログインから直接起動）
- ユーザー設定: `~/.config/shojiwm/`（`src/index.tsx` エントリポイント、MD3E プリセットベース）
- シェル連携: `~/.config/shoji-bar-4/target/release/shoji-bar-4` を ShojiWM から起動し、IPC ソケット（`$XDG_RUNTIME_DIR/shojiwm-$WAYLAND_DISPLAY.sock`）経由でカラースキームを同期。
- サーバー側装飾: `COMPOSITOR.window.decoration.kdeDefaultMode(() => "server")`
- 自動起動プロセス:
  - `fcitx5 -d`（`QT_IM_MODULE=fcitx`, `XMODIFIERS=@im=fcitx`, `SDL_IM_MODULE=fcitx` を環境変数で設定）
  - `shoji-bar-4`（ログ出力先: `~/.local/state/shoji-bar-4/shell.log`）
- XDG ポータル (`~/.config/xdg-desktop-portal/portals.conf`):
  ```ini
  [preferred]
  default=gtk
  org.freedesktop.impl.portal.ScreenCast=shojiwm
  org.freedesktop.impl.portal.Screenshot=shojiwm
  ```

## メモ

- 画面共有やスクリーンショットを正常に動かすため、`xdg-desktop-portal` の `ScreenCast` / `Screenshot` を、明示的に `shojiwm` へ向ける必要がある。
- 背景ぼかし（ウィンドウ・レイヤー/ポップアップ背面・`ext-background-effect`）は、毎フレームのメインスレッド負荷が重いため、無効化している。

## 参考

- [bea4dev/ShojiWM - GitHub](https://github.com/bea4dev/ShojiWM)
- [bea4dev/shoji-bar-4 - GitHub](https://github.com/bea4dev/shoji-bar-4)
