# fcitx5

## 選んだ理由
- Wayland ネイティブ対応（text-input v3）と入力メソッドの柔軟さから IBus ではなく `fcitx5` を採用。
- 入力メソッドとして `meltype`（既定）と `mozc` を併用。

## 導入・設定の要点
- パッケージ: `fcitx5`, `fcitx5-mozc`, `fcitx5-gtk`, `fcitx5-qt`, `fcitx5-configtool` + `meltype`
- Meltype の導入方針:
  - `meltype` は Arch 公式・AUR ではなく **Meltype 公式の pacman リポジトリ** (`https://pkg.meltype.moe/arch/$arch`) から導入する（手動配置 `/opt/meltype` は使わない）
  - 初回のみ公開鍵 (`6841 1765 5A8D 1861 B301  E549 A8D0 AA87 CA89 20F5`) を `pacman-key --add` → `--lsign-key` で登録し、`/etc/pacman.conf` に `[meltype]` を追加する
    ```ini
    [meltype]
    Server = https://pkg.meltype.moe/arch/$arch
    ```
  - 更新は通常の `pacman -Syu` で行う。`ibus` / `fcitx5` は optdepends なので、この構成では `fcitx5` のみ入れる
  - 旧手動配置から移行する場合は `--overwrite` でファイルを置き換える
    ```text
    /opt/meltype/*,/usr/bin/meltype-settings,/usr/share/applications/ibus-setup-meltype.desktop,/usr/share/ibus/component/meltype.xml,/usr/lib/fcitx5/meltype.so,/usr/share/fcitx5/*/meltype.conf
    ```
  - アドオン更新後は `fcitx5 -d -r` で再起動（または再ログイン）し、新しい `meltype.so` を読み込ませる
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
