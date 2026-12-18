# Vivaldi

## 方針

- メインブラウザとして、ChromiumベースのVivaldiを採用。
- H.264 / AACなどのプロプライエタリなコーデック再生に対応するため、任意依存の `vivaldi-ffmpeg-codecs` をあわせて導入している。

## 要点

- **Wayland 起動設定**:
  - `~/.config/vivaldi-stable.conf` は未使用
  - [ShojiWM](shojiwm.md)のブラウザ起動ショートカット(`Super+B`)に、以下を指定して起動している:
    ```text
    vivaldi-stable --enable-features=OzonePlatform --ozone-platform=wayland
    ```

## 統計

- **管理方法**: pacman (`cachyos-extra-v3`)
- **明示パッケージ**: `vivaldi` / `vivaldi-ffmpeg-codecs`
- **任意依存パッケージ**:
  - 明示導入:
    - `vivaldi-ffmpeg-codecs`: プロプライエタリなコーデック再生用
  - 他パッケージ依存:
    - `org.freedesktop.secrets`: シークレット保存用（`gnome-keyring` として導入済み）
    - `libnotify`: ネイティブ通知用（`visual-studio-code-bin` / `wivrn-server` の依存で導入済み）
    - `pipewire`: Wayland 環境での WebRTC 画面共有用（サウンド基盤として導入済み）
    - `gtk3`: GTK3 統合用（`xdg-desktop-portal-gtk` / `polkit-gnome` / Electron 系アプリの依存で導入済み）
    - `gtk4`: `--gtk-version=4` 指定時の GTK4 統合用（`zenity` / `libadwaita` の依存で導入済み）
    - `qt6-base`: Qt6 統合用（`obs-studio` / `vlc-gui-qt` / `fcitx5-qt` 等の依存で導入済み）
    - `upower`: Battery Status API サポート用（`power-profiles-daemon` の依存で導入済み）
  - 未導入:
    - `qt5-base`: Qt5 統合用。システム全体が Qt6 / `qt6ct` 構成であり Qt5 アプリも未使用のため不要。
- **合計パッケージ数**: 2パッケージ（`vivaldi*`）
- **合計サイズ**: 473.75 MiB

## 参考

- [Vivaldi - ArchWiki](https://wiki.archlinux.org/title/Vivaldi)
