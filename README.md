# takuhako-oss — 卓ハコで使用するオープンソース・ライブラリのソース

このリポジトリは、卓ハコで使用しているオープンソース・ライブラリのソースを提供するための専用リポジトリです。

- **卓ハコ本体のソースリポジトリではありません。** 卓ハコ本体のソースコードは含みません。
- **卓ハコ本体のダウンロード先ではありません。** ここにアプリ本体・インストーラー・実行ファイルはありません。
- 収録しているのは **卓ハコ v1.5.0 向け** の、Windows x64 版 Qt・PySide6・shiboken6 6.11.2 と Public Suffix List のソースです。
- 卓ハコ本体 v1.5.0 の正式配布は、このリポジトリとは別の工程で行います。
- 各ライブラリには、それぞれの原文の著作権表示とライセンスが適用されます。このリポジトリが一括の条件を追加することはありません。

ライブラリを調べたり変更・交換したりするための資料です。卓ハコを通常どおり使う際にダウンロードする必要はありません。

## 取得するファイル

1. このリポジトリの [Releases](https://github.com/yuyuyu0611/takuhako-oss/releases) で、卓ハコの版に対応するタグ **v1.5.0** を選びます。
2. **Assets** の **`Takuhako-OSS-Sources-1.5.0.zip`** と `SHA256SUMS.txt` を取得します。アカウント登録や追加料金は必要ありません。
3. ZIP を保存した場所で次のコマンドを実行し、表示されたハッシュが同じ版の `SHA256SUMS.txt` の ZIP の行と一致することを確認します。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Takuhako-OSS-Sources-1.5.0.zip
```

v1.5.0 の ZIP の SHA-256 は `f960b3bae58f08c514f4383850a6445846cf346fd434cb1283d901fd3ee16048`（57,326,343 bytes）です。

> **注意:** GitHub が自動で付ける「Source code (zip)」「Source code (tar.gz)」や「Code → Download ZIP」は、このリポジトリの案内文書とライセンス本文だけのスナップショットです。ライブラリのソース一式は入っていません。ライブラリのソースは、上記の `Takuhako-OSS-Sources-1.5.0.zip` に収録しています。別の版や最新タグで代用しないでください。

## このリポジトリの内容

|項目|場所|
|---|---|
|権利表示・元の書庫とバージョン|[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)|
|ビルド・導入・交換手順|[BUILD_INSTRUCTIONS.md](BUILD_INSTRUCTIONS.md)|
|ライセンス本文と第三者表示（ZIP 内の `notices/` と同一）|[notices/](notices/)：[LGPL-3.0](notices/LGPL-3.0.txt)、[GPL-3.0](notices/GPL-3.0.txt)、[MPL-2.0](notices/MPL-2.0.txt)、[Qt の第三者表示](notices/Qt-third-party.txt)、[Shiboken（PSF）](notices/Shiboken-PSF.txt)、[翻訳ファイル一覧](notices/translations.txt)|
|Release の各ファイルの SHA-256|[SHA256SUMS.txt](SHA256SUMS.txt)|

## ZIP の内容

|項目|ZIP 内の場所|
|---|---|
|Qt の主要ライブラリとプラグイン|`qtbase/`、`qtsvg/`、`qtimageformats/`|
|Qt の翻訳|`qttranslations/`|
|PySide6、Essentials、Addons、shiboken6 の共通ソースと生成処理|`pyside-setup/`|
|Qt Network が参照する固定版のドメイン一覧|`publicsuffix/public_suffix_list.dat`|
|権利表示・ライセンス本文|`THIRD_PARTY_NOTICES.md`、`notices/`|
|ビルド・導入・交換手順|`BUILD_INSTRUCTIONS.md`|
|ZIP 内の各ファイルの SHA-256|`SOURCES.sha256`（この一覧自身を除く）|

ZIP は Qt・pyside-setup の公式ソース書庫（`.tar.xz`）から、Windows x64 のライブラリに必要なファイルを内容を変えずに選んで再梱包したものです。上流のテスト・サンプル・CI 定義等は省いています。詳細と元の書庫の入手先・ハッシュは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) にあります。

卓ハコ本体、インストーラー、Microsoft ランタイムのバイナリは収録していません。
