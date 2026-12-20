# Fontconfig / フォントレンダリング

## 選んだ理由
- Arch Linux 既定の `hintslight`（`/etc/fonts/conf.d/10-hinting-slight.conf`）では FreeType が縦方向だけピクセルグリッドにスナップするため、Windows / macOS と同じフォントを使っていても縦長に見えていた。
- 現行 macOS と同じく **`hintnone` + グレースケールAA（`rgba=none`）** に統一することで、縦長感と RGB サブピクセル由来の色滲みを両方解消できたためこの構成を採用。
- 現行の FreeType（interpreter v40 / Adobe CFF エンジン標準搭載）で十分な品質が出るため、Infinality 等の非公式パッチは使わず標準の `freetype2` + `fontconfig` のみで設定する。

## 導入・設定の要点
- パッケージ: `fontconfig`, `freetype2`, `inter-font`, `noto-fonts-cjk`, `noto-fonts-emoji`, `ttf-udev-gothic`
- 設定ファイル: `~/.config/fontconfig/fonts.conf`
- デフォルトフォント割り当て:
  - `sans-serif`（`lang=ja` 含む）: `Inter` → `Noto Sans CJK JP`
  - `serif`: `Noto Serif CJK JP`
  - `monospace`: `UDEV Gothic 35NF` → `Noto Sans Mono CJK JP`
- デフォルトから変えた点:
  - `hinting=false` / `hintstyle=hintnone`: 縦方向だけのグリッドスナップによる縦長化を防止
  - `rgba=none`: サブピクセルAAによる色滲みを防ぎグレースケールAAに統一
  - `embeddedbitmap=false`: 古いフォントの埋め込みビットマップを無効化（`color=true` の絵文字フォントのみ `true` を維持）

### `~/.config/fontconfig/fonts.conf`
```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <alias binding="same"><family>sans-serif</family>
    <prefer><family>Inter</family><family>Noto Sans CJK JP</family></prefer></alias>
  <alias binding="same"><family>serif</family>
    <prefer><family>Noto Serif CJK JP</family></prefer></alias>
  <alias binding="same"><family>monospace</family>
    <prefer><family>UDEV Gothic 35NF</family><family>Noto Sans Mono CJK JP</family></prefer></alias>
  <match target="pattern">
    <test name="lang" compare="contains"><string>ja</string></test>
    <test name="family"><string>sans-serif</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Inter</string><string>Noto Sans CJK JP</string></edit>
  </match>

  <match target="font">
    <edit name="antialias" mode="assign"><bool>true</bool></edit>
    <edit name="hinting" mode="assign"><bool>false</bool></edit>
    <edit name="hintstyle" mode="assign"><const>hintnone</const></edit>
    <edit name="rgba" mode="assign"><const>none</const></edit>
    <edit name="embeddedbitmap" mode="assign"><bool>false</bool></edit>
  </match>

  <match target="font">
    <test name="color" compare="eq"><bool>true</bool></test>
    <edit name="embeddedbitmap" mode="assign"><bool>true</bool></edit>
  </match>
</fontconfig>
```

### GNOME / GTK 同期 (`gsettings`)
スタンドアロン Wayland 環境（[ShojiWM](shojiwm.md)）で GTK アプリ側が `hintslight` のままズレないよう、`gsettings` も揃えておく。

```bash
gsettings set org.gnome.desktop.interface font-hinting 'none'
gsettings set org.gnome.desktop.interface font-antialiasing 'grayscale'
gsettings set org.gnome.desktop.interface font-rgba-order 'rgb'
```

## よく使う確認コマンド
| コマンド | 内容 |
| :--- | :--- |
| `fc-match -f "%{family} \| hinting=%{hinting} hintstyle=%{hintstyle} rgba=%{rgba} embeddedbitmap=%{embeddedbitmap}\n" sans-serif` | 適用されているフォントとレンダリング属性を確認 |
| `gsettings list-recursively org.gnome.desktop.interface \| grep font-` | GTK 側のフォント設定を確認 |

## ハマりどころ・メモ
- **`hintslight` による縦長化（実測）**:
  - 1920×1080（Philips `242E2F`）環境で Pango/Cairo/FreeType の実描画サイズを比較したところ、`hintslight` では TrueType に Light Auto-hinter、CFF に垂直グリッドスナップが掛かり、以下のように縦だけ +1px（約 6〜10%）伸びていた。
    - `UDEV Gothic 35LG` 15px「H」: `7×11` → `7×12`
    - `Inter` 14px「H」: `8×10` → `8×11`
    - `Noto Sans CJK JP` 14px「あ」: `12×12` → `12×13`
    - `Noto Sans CJK JP` 15px「漢」: `14×14` → `14×15`
  - `hintnone` にすることでいずれも本来の比率に戻った。
- **検証して不採用にした設定**:
  - `hintnone` + `rgba=rgb` + `lcddefault`: 縦長感は解消したが、`lcddefault` のフィルタによる色滲み・ふわつきが気になったため `rgba=none` に戻した。
  - TrueType のみ `hintfull`（FreeType v40）+ CFF は `hintnone`: エッジはくっきりする一方、`Inter` 14px 等の TrueType 内蔵ヒント自体が縦に +1px スナップして縦長感が再発したため不採用。
- **反映タイミング**:
  - `fonts.conf` の変更は、起動済みの VS Code・ブラウザ・各種アプリを再起動すると反映される。

## 参考
- https://wiki.archlinux.org/title/Font_configuration
