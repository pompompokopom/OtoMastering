# OtoMastering - Official Trial Releases & Support Hub (公式体験版配布・サポート窓口)

> [!IMPORTANT]
> **Proprietary Software Notice / ソースコード非公開のお知らせ**
> This repository is an **official distribution and issue-tracking hub** for **OtoMastering**, a proprietary desktop application.
> Source code is not published here. Please use the **[Releases](../../releases)** tab to download verified trial builds and **[Issues](../../issues)** for bug reports or environment feedback.
>
> 本リポジトリは、プロプライエタリ（ソースコード非公開）製品 **OtoMastering** の**公式体験版バイナリ配布およびバグ報告・サポート窓口**です。体験版のダウンロードは **[Releases](../../releases)** から、不具合報告や動作環境のご相談は **[Issues](../../issues)** よりお寄せください。

---

## Available Editions / 公開中の体験版

| Software / ソフト名 | Edition / 用途 | Download / ダウンロード | Product Page / 公式・販売ページ |
| :--- | :--- | :--- | :--- |
| **OtoMastering (Trial)** | Audio Mastering Trial (30秒制限・基本プリセット4種) | [OtoMastering_Trial_Setup_v2.2.0.zip](https://github.com/pompompokopom/OtoMastering/releases/download/2.2.0/OtoMastering_Trial_Setup_v2.2.0.zip) | [BOOTH/ぽむ工房](https://pomkobo.booth.pm/items/9201924) / [Official Site](https://otomastering.pages.dev/) |

---

## System Requirements / 動作環境

- **OS**: **Windows 11 (64-bit)** 公式対応（※Windows 10 64-bit でも稼働テスト済みですが、動作保証・サポート対象外となります / Official support applies to Windows 11 only）
- **GPU**: **不要**（CPU完結・ローカルオフライン動作 / No dedicated GPU required）
- **Input Formats**: MP3 / WAV / FLAC / M4A / OGG / AAC（DRM保護ファイル非対応）

---

## Windows 11 Smart App Control (SAC) Notice / 初回起動時のご注意

Because initial indie releases do not carry a paid EV code-signing certificate, Windows 11 **Smart App Control (SAC)** or **Microsoft Defender SmartScreen** may prompt or block unsigned executables.

個人開発の初期リリース版はデジタル署名未取得のため、Windows 11 の「スマート アプリ コントロール (SAC)」が**オン**の環境では起動時にブロックされる場合があります。

- **Windows 11 最新アップデート適用済み環境**: 「Windows セキュリティ ＞ アプリとブラウザー コントロール ＞ スマート アプリ コントロール」から一時的に「オフ」へ切り替え、確認後に「オン」へ戻すことが可能です。
- **Windows の最新アップデートを適用していない環境**: 一度オフにすると OS の再初期化までオンに戻せない仕様となっているため、Windows Update の適用状況をご確認の上でご判断ください。
- **SmartScreen 警告画面が出た場合**: 「詳細情報」→「実行」をクリックして起動してください。

---

## Checksum Verification / ファイル改ざん・破損チェック (SHA-256)

Download the `.zip` archive from **[Releases](../../releases)** and verify the SHA-256 hash in PowerShell before extracting: 

配布 ZIP の整合性を確認する場合は、PowerShell で以下のコマンドを実行し、リリースページのハッシュ値と一致することを確認してください。

```powershell
Get-FileHash .\OtoMastering_Trial_Setup_v2.2.0.zip -Algorithm SHA256
```

| File / ファイル名 | Edition / エディション | 備考 |
| :--- | :--- | :--- |
| `OtoMastering_Trial_Setup_v2.2.0.zip` | Trial Edition (無料体験版) | 展開後 `OtoMastering_Trial_Setup_v2.2.0.exe` を実行 |

---

## License & Third-Party Notices / 利用許諾・サードパーティ表記

All binaries provided in this repository are proprietary software. Redistribution, reverse engineering, or decompilation is prohibited. See [LICENSE](./LICENSE) for full terms.

なお、本ソフトウェアは波形MP4動画の書き出し処理などのため、外部プログラムとして **FFmpeg**（GPL/LGPL）を同梱・呼び出ししています。詳細はインストーラー同梱の `THIRD_PARTY_NOTICES.txt` および `FFMPEG_LICENSE.txt` をご確認ください。
