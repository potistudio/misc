# pikaur

## 方針

- **メインの AUR ヘルパー兼 `pacman` ラッパーとして `pikaur` を採用する。**
  - `pacman` と同じフラグ体系（`-Syu`, `-Ss`, `-S`, `-Rns` 等）を保ったまま公式リポジトリと AUR を一元管理できる。
  - 更新・インストール前の色付き一覧が見やすく、PKGBUILD の確認・編集をビルド前に一括で済ませてから実行に進めるため途中で止まりにくい。
  - Python 製で依存が `pyalpm` と `git` のみと軽く、コンパイル不要で導入・再構築が速い。
- **パッケージ管理は pacman リポジトリ（CachyOS + Arch 公式 + Meltype）＋ AUR に集約する。**
  - Flatpak / Snap などの別系統パッケージマネージャーは導入しない。
  - 同じソフトウェアが公式リポジトリにある場合は AUR より公式を優先する。
  - AUR で大規模アプリを導入する場合は、ビルド時間を避けるため原則 `-bin` パッケージを選ぶ。
  - AUR のインストール・更新時は PKGBUILD の diff レビューを省略せず確認する。
- **既存の `yay-bin` は当面共存させ、問題なければ整理する。**

## 導入・設定の要点

- **パッケージ**: `pikaur`（AUR、`1.34-1` / 依存: `pyalpm`, `git`）
- **設定ファイル**: `~/.config/pikaur.conf`
- **デフォルトから変更した点**:
  - `[sync]`
    - `alwaysshowpkgorigin = yes` — 公式リポジトリ / AUR の出自を常に表示
    - `showdownloadsize = yes` — 更新・インストール前にダウンロードサイズを表示
    - `develpkgsexpiration = 7` — `-git` 等の開発版 AUR パッケージは 7 日ごとに更新確認
  - `[review]`
    - `donteditbydefault = yes` — PKGBUILD 編集確認の既定を `[N]` にし、diff 確認のみなら Enter で進めやすくする
  - `[ui]`
    - `requireenterconfirm = no` — `y` / `n` の 1 キー入力で確定
    - `displaylastupdated = yes` — AUR 検索時に最終更新日を表示し、放置パッケージを見分けやすくする
    - `reversesearchsorting = yes` — 検索結果の関連度・人気が高いものを一番下に表示
    - `warnaboutpackageupdates = linux-cachyos,linux-cachyos-nvidia-open,systemd` — カーネル・NVIDIA ドライバ・systemd 更新時に警告表示
- **シェルエイリアス**（`~/.bashrc`）:
  ```bash
  alias p='pikaur'
  alias pu='pikaur -Syu'
  ```

## よく使う操作

| コマンド | 内容 |
| :--- | :--- |
| `pu` / `pikaur -Syu` | 公式リポジトリ＋AUR をまとめて更新 |
| `p -Ss <keyword>` | 公式＋AUR から検索（AUR 限定は `--aur`） |
| `p -S <pkg>` | パッケージをインストール |
| `p -Rns <pkg>` | パッケージと不要な依存を削除 |
| `p -Sc` | パッケージキャッシュを整理 |
| `p -G <pkg>` | AUR の PKGBUILD をカレントディレクトリへ取得 |

## ハマりどころ・メモ

- `warnaboutpackageupdates` はカンマ区切り（`fnmatch` グロブ対応）で空白をトリムしないため、要素間にスペースを入れずに列挙する。
- パッケージキャッシュの定期整理は `pacman-contrib` の `paccache.timer` を併用している。
- `yay-bin` が不要になったら `pikaur -Rns yay-bin` で削除できる。

## 参考

- [actionless/pikaur (GitHub)](https://github.com/actionless/pikaur)
- [AUR helpers - ArchWiki](https://wiki.archlinux.org/title/AUR_helpers)
