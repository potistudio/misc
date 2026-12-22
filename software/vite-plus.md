# Vite+ 環境

## 方針

- **Node.js・パッケージマネージャのバージョン管理は mise に一本化する。Vite+ の env 管理 (`vp env`) には移行しない。**
  - Vite+ は既定で managed mode だが、`vp env off` で **system-first** にし、mise 管理の Node.js / パッケージマネージャへ委譲する。
  - Vite+ はプロジェクトのツールチェーン用途に限定する（グローバル CLI `vp` + プロジェクトローカルの `vite-plus` パッケージ）。
- 理由:
  - **二重管理になる**: managed mode の Vite+ は独自に Node.js を `~/.local/share/vite-plus/js_runtime/` へダウンロードし、`~/.config/vite-plus/env` が PATH 先頭に Vite+ のシムを追加する。その結果、対話シェルでは Vite+ 管理の Node / pnpm が mise の指定より優先される。
  - **mise への依存範囲が広い**: この環境では mise が Node.js だけでなく `pi-coding-agent`（npm バックエンド）や `biome` も管理している。Node の所有者を Vite+ に移すと影響範囲が大きい。
  - **成熟度・追随性**: `vp env` はグローバル CLI 側の比較的新しい機能。Arch の AUR `vite-plus-bin` は 1.9.0 で上流最新 (1.11.1) より遅れている。
- 再検討条件: mise をやめて JS/TS 専用環境に一本化する場合に限り、Vite+ managed への移行を検討する。その場合も mise 管理の npm ツールを先に移行し、pnpm の `runtimeOnFail` / `pmOnFail` を `ignore` に設定して二重管理を防ぐ。

## 役割分担

| 用途 | 担当 | 備考 |
| :--- | :--- | :--- |
| Node.js のバージョン管理 | `mise` | `mise use -g node@...`、プロジェクトは `mise.toml` / `.node-version` |
| パッケージマネージャ (pnpm 等) | `mise` + プロジェクト宣言 | Vite+ は system-first でシステムツールに委譲 |
| JS/TS ツールチェーン | Vite+ (`vite-plus` devDependency) | `vp create` / `vp dev` / `vp build` / `vp test` / `vp lint` / `vp fmt` |
| グローバル `vp` CLI | AUR `vite-plus-bin` (`/usr/bin/vp`) | 最新版が必要なら AUR `vite-plus` (source) か公式インストーラー |
| その他 CLI (`biome`, `pi-coding-agent`) | `mise` | — |

## 現状 (2026-12-22)

- **グローバル CLI**: `vite-plus-bin 1.9.0-1`（AUR）。`/usr/bin/vp`・`/usr/bin/vpr`・`/usr/bin/vpx`。
- **Vite+ env**: `vp env off` 済み。
  - `~/.config/vite-plus/config.json` の `nodeShimMode` と全 `packageManagerShimModes` が `system_first`。
  - `vp env current`: Node.js `26.15.1` / Source `system PATH` / Mode `system_first` → mise の `/home/poti/.local/share/mise/installs/node/latest/bin/node` を解決。
  - `~/.config/vite-plus/env` は `~/.bashrc` と `~/.profile` から source されている。
- **mise**: `node = "latest"` (26.15.1)、`npm:@earendil-works/pi-coding-agent = "latest"` (1.10.0)。`pnpm` 12.x は `mise ls` にインストール済みだが現在のグローバル設定では inactive。
- **残存データ**: Vite+ 管理の Node.js 26.15.1 が `~/.local/share/vite-plus/js_runtime/node/26.15.1` に残っている（約 233 MB、mise 側と重複）。

## やること

```bash
# 状態確認
vp env current          # Mode が system_first か
vp env doctor

# 重複した Vite+ 管理 Node.js の掃除
vp env uninstall 26.15.1
vp env clean
```

- Vite+ の更新は AUR 管理下では pacman / pikaur で行う（`pikaur -Syu vite-plus-bin` 等）。`vp upgrade` に任せない。
- プロジェクトで Node.js のバージョンを固定するときは mise 側で行う（`mise use node@...` / `mise.toml` / `.node-version`）。
  - `.node-version` は Vite+ も読むため共有自体は問題ないが、**Vite+ にインストールを任せず、`mise install` で先に入れておく**。

## やらないこと

- `vp env on` で Vite+ の managed mode に戻す。
- Vite+ managed の Node.js / pnpm へ依存する（Vite+ の env 管理をグローバル CLI の必須機能として使う）。
- 公式インストーラー (`curl -fsSL https://vite.plus | bash`) を AUR パッケージと混在させる。導入した場合は再度 `vp env off` を確認する。
- `vp env pin` を Node.js バージョンの主管理手段にする（真実源は mise 側に置く）。

## ハマりどころ・メモ

- **PATH 順序**: `~/.config/vite-plus/env` が対話シェルの PATH 先頭に `~/.local/share/vite-plus/bin` と `fallback-bin` を追加する。system-first ではシムがシステムツールへ委譲するが、PATH 上は mise より前に並ぶため、`type -a node` で挙動を確認する。
- **Vite+ は二部構成**: グローバル CLI `vp` とプロジェクトローカル `vite-plus`。`vp env` はグローバル CLI 側にのみ含まれ、プロジェクトローカルパッケージには無い。
- **pnpm 11+ の独自 runtime 管理**: `devEngines.runtime` を宣言するプロジェクトでは pnpm が独自に Node.js をダウンロード・切替し得る。mise に一本化するなら `pnpm-workspace.yaml` に以下を置くことを検討する:

  ```yaml
  runtimeOnFail: ignore
  pmOnFail: ignore
  ```

- `vp env off` しても managed 用のディレクトリは残る。`vp env clean` または `vp env uninstall <version>` で削除する。
- AUR `vite-plus-bin` は x86_64 のみ。aarch64 が必要ならソース版 `vite-plus`（1.11.1）を使う。

## 参考

- [Environment | Vite+](https://viteplus.dev/guide/env)
- [Global CLI | Vite+](https://viteplus.dev/guide/global-cli)
- [Installation via mise-en-place · voidzero-dev/vite-plus#943](https://github.com/voidzero-dev/vite-plus/issues/943)
- [AUR: vite-plus-bin](https://aur.archlinux.org/packages/vite-plus-bin)
