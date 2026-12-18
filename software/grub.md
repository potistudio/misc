# GRUB 2

## 選んだ理由

- Windows デュアルブート環境で共有している ESP (`/efi`) が Windows 標準の **100 MiB** しかないのに対し、`linux-cachyos` のカーネル・initramfs（`vmlinuz` 約 17 MiB + `initramfs` 約 194 MiB = 合計約 211 MiB）が ESP に収まらない。
- GRUB 2 であれば `/efi` には軽量な EFI バイナリ (`grubx64.efi`) のみを配置し、カーネルや initramfs は `ext4` ルート上の `/boot` から直接読み込めるため、パーティションを切り直すリスクを取らずに安全に共存できる。

### 他の候補を見送った理由
- **`systemd-boot`**: 構造はシンプルだが、原則 FAT パーティション（ESP または別途作成した XBOOTLDR）にカーネルと initramfs を配置する必要がある。現行の 100 MiB ESP には収まらず、Windows 同居ディスクでのパーティション変更リスクに見合わないため見送り。
- **`Limine`**: モダンで軽量だが、既存の 100 MiB ESP 構成から移行するメリットが薄いため見送り。
- **`rEFInd`**: ext4 ドライバで `/boot` を直接読め GRUB との共存も可能だが、現行の GRUB 運用で困っておらず乗り換える理由が薄いため見送り。

## 導入・設定の要点

- **管理方法**: pacman (`cachyos-core-v3`, `cachyos-extra-v3`)
- **明示パッケージ**: `grub`, `efibootmgr`, `os-prober`
- **配置**:
  - ESP: `/efi` (`vfat`, 100 MiB, `x-systemd.automount`) — `GRUBX64.EFI` のみ配置
  - `/boot`: `ext4` ルートパーティション内 — `vmlinuz-linux-cachyos`, `initramfs-linux-cachyos.img`, `amd-ucode.img`, `grub/grub.cfg`
- **設定ファイル**: `/etc/default/grub`
  - `GRUB_DISABLE_OS_PROBER=false`: Windows デュアルブートエントリを自動検出
  - `GRUB_CMDLINE_LINUX="zswap.enabled=0 rootfstype=ext4 nvme_core.default_ps_max_latency_us=0"`
  - `GRUB_TIMEOUT=5` / `GRUB_DISABLE_RECOVERY=true`
- **設定反映**:
  ```bash
  sudo grub-mkconfig -o /boot/grub/grub.cfg
  ```

## ハマりどころ・メモ

- Windows の大型アップデート等で UEFI の `BootOrder` が `Windows Boot Manager` 優先に書き換わることがある。GRUB が消えたわけではなく、UEFI 設定または `efibootmgr` で起動順を戻せば復旧する。
- 将来クリーンインストール等で ESP を 512 MiB〜1 GiB 以上確保できる構成にする場合は、`systemd-boot` 等のシンプルなブートローダーへの移行も現実的な選択肢になる。

## 参考

- [GRUB - ArchWiki](https://wiki.archlinux.org/title/GRUB)
- [Arch boot process - ArchWiki](https://wiki.archlinux.org/title/Arch_boot_process)
