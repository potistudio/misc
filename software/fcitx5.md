# fcitx5

## 選んだ理由
- Wayland ネイティブ対応（text-input v3）と入力メソッドの柔軟さから IBus ではなく `fcitx5` を採用。
- 入力メソッドとして `meltype`（既定）と `mozc` を併用。

## 導入・設定の要点
- パッケージ: `fcitx5`, `fcitx5-mozc`, `fcitx5-gtk`, `fcitx5-qt`, `fcitx5-configtool` + `meltype`
- 起動: [ShojiWM](shojiwm.md) 側から `fcitx5 -d` をセッション起動時に実行
- 環境変数:
  - `~/.config/environment.d/im.conf`:
    ```ini
    GTK_IM_MODULE=fcitx
    ```
  - ShojiWM 側（`~/.config/shojiwm/src/index.tsx`）:
    - `QT_IM_MODULE=fcitx`
    - `XMODIFIERS=@im=fcitx`
    - `SDL_IM_MODULE=fcitx`
- プロファイル (`~/.config/fcitx5/profile`):
  - レイアウト: `us`
  - 既定 IM: `meltype`
  - 登録順: `keyboard-us` → `meltype` → `mozc`

## キーバインド

| キー | 動作 |
| :--- | :--- |
| `Shift+Caps_Lock` | IM トグル (`[Hotkey/TriggerKeys]`) |

## ハマりどころ・メモ
- **VS Code / Electron アプリの Wayland IME**:
  - 既定だと Wayland ネイティブ実行時に日本語入力が効かないため、`~/.config/code-flags.conf` に以下を指定して `text-input-v3` を有効化している。
    ```text
    --enable-features=UseOzonePlatform
    --ozone-platform=wayland
    --enable-wayland-ime=true
    --wayland-text-input-version=3
    ```

## 参考
- https://wiki.archlinux.org/title/Fcitx5
