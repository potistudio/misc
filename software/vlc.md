# VLC media player

## 方針

- Arch Linux / CachyOSでは、VLCがプラグイン単位で分割パッケージ化されている。不要な依存を増やさないため、`vlc-plugins-all` を入れず、**`vlc-plugins-base` の最小依存構成**を維持している。
- HEVCをはじめ、幅広いコーデックの再生に対応するため、任意依存の `vlc-plugin-ffmpeg` をあわせて導入している。

## 統計

- **管理方法**: pacman (`cachyos-extra-v3`)
- **明示パッケージ**: `vlc` / `vlc-plugin-ffmpeg`
- **任意依存パッケージ**:
  - 明示導入:
    - `vlc-plugin-ffmpeg`: FFmpeg ベースの各種コーデック・デマルチプレクス・VDPAU・映像フィルタ用
  - 未導入:
    - `vlc-plugins-all` / `vlc-plugins-extra` / `vlc-plugins-visualization` ほか個別プラグイン群、計 49 パッケージ。使用しない機能のため不要。
- **合計パッケージ数**: 34パッケージ（`vlc*` + `libvlc`）
- **合計サイズ**: 59.22 MiB

## 参考

- [VLC media player - ArchWiki](https://wiki.archlinux.org/title/VLC_media_player)
