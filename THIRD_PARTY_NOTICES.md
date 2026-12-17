# 第三者ソフトウェアの権利表示と入手元

卓ハコ 1.5.0 用のライブラリソース。各ファイルの著作権は元の権利者に帰属します。個別の著作権表示・SPDX 識別子・許諾文・第三者の条件を保持しています。書庫全体に一括の許諾条件を追加しません。

## 適用される条件

- Qt、PySide6、shiboken6 の対象ライブラリは GNU LGPL v3 を選択しています。GNU LGPL v3 と GNU GPL v3 の本文は ZIP 内の `notices/LGPL-3.0.txt` と `notices/GPL-3.0.txt` にあります。ライブラリの変更・交換と、その変更のデバッグに必要なリバースエンジニアリングを妨げません。
- ビルドツール・生成器・第三者コード・素材等はファイルごとに条件が異なります。各ディレクトリの `LICENSES/`、`REUSE.toml`、`qt_attribution.json`、ソースのヘッダーを参照してください。収録されているツールや別モジュールすべてが卓ハコの実行時に配布されるわけではありません。
- Qt の第三者表示には Apache Tika の MIME 定義に関係する NOTICE、PRONOM と Google の emoji-segmenter の表示を含みます。`notices/Qt-third-party.txt` と `notices/Shiboken-PSF.txt` も参照してください。
- Public Suffix List は Mozilla Public License 2.0 です。`publicsuffix/public_suffix_list.dat` が編集可能な原データ、`notices/MPL-2.0.txt` が本文です。libpsl の生成器のライセンスは `qtbase/src/3rdparty/libpsl/src/LICENSE.chromium` を参照してください。

## ソースの対応

Qt 4モジュールと pyside-setup は v6.11.2。以下のハッシュは上流の元の書庫に対する値です。再構成した提供用 ZIP の値は同じ Release の `SHA256SUMS.txt` を参照してください。

- [qtbase-everywhere-src-6.11.2.tar.xz](https://download.qt.io/official_releases/qt/6.11/6.11.2/submodules/qtbase-everywhere-src-6.11.2.tar.xz)
  - commit `ef55f427f2c8b410d34f8a7681020a3000cf6866`
  - SHA-256 `5b2e00eccaf5a4d8c14134ffa0ea8dfd0a35ae1ffc7f8d87fa4305a1ed23cf22`
- [qtsvg-everywhere-src-6.11.2.tar.xz](https://download.qt.io/official_releases/qt/6.11/6.11.2/submodules/qtsvg-everywhere-src-6.11.2.tar.xz)
  - commit `17ca512f903f935282ebeca496aac5d11ba4199a`
  - SHA-256 `d594337feca84c26fb67fe87b85e6a5c12fda404b611d905f9d138210c311876`
- [qtimageformats-everywhere-src-6.11.2.tar.xz](https://download.qt.io/official_releases/qt/6.11/6.11.2/submodules/qtimageformats-everywhere-src-6.11.2.tar.xz)
  - commit `47b6139dda3b84d1d3ec15caf8d04eff8d744c8d`
  - SHA-256 `cecd8900f34b6550076309bc94f62f828008b633a4239e0a08c86788f41001f8`
- [qttranslations-everywhere-src-6.11.2.tar.xz](https://download.qt.io/official_releases/qt/6.11/6.11.2/submodules/qttranslations-everywhere-src-6.11.2.tar.xz)
  - commit `570add0b7d3b1f2b7034b0bf41715456a238b29f`
  - SHA-256 `021684c1a7937a9fabc3b056a6698ad5978794caf9ac190fd6cc11399e67c014`
- [pyside-setup-everywhere-src-6.11.2.tar.xz](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.11.2-src/pyside-setup-everywhere-src-6.11.2.tar.xz)
  - commit `24627cd36e1593adf22eb1f2950e4248e7bcc1ec`
  - SHA-256 `cba47efbaad1bedd529725cbc14e21f156c7a19366f07b3edfbb076ffd7afdf8`
- [Public Suffix List 2026-05-14](https://raw.githubusercontent.com/publicsuffix/list/e452c7058d6946bd76952b128c12f5ce87a5acb8/public_suffix_list.dat)
  - commit e452c7058d6946bd76952b128c12f5ce87a5acb8
  - SHA-256 5c75b7ea88e26f7940a888a34872345cb85c9484a4d0056c4063525d8c8aa184

Qt 側は各書庫の `.tag`、pyside-setup は公式タグに基づいています。元のファイルは内容を保ったまま、Windows x64 のライブラリ向けに選択して再梱包しています。版名付きの先頭ディレクトリを短縮し、トップ階層のサンプル、不要な試験データ・試験ソース、CI 定義、Android 用 Gradle wrapper JAR、チュートリアルのアイコン ZIP を省いています。該当箇所のライセンス表示は保持しています。対象ライブラリに独自のソースパッチは適用していません。Windows 以外のビルド、全サンプルや上流テストの実行には上記の元の書庫を使用してください。

## 照合した Windows x64 の wheel

4つとも PyPI の `cp310-abi3-win_amd64` 版です。これらのファイル名とハッシュは版の対応確認用です。

- pyside6-6.11.2-cp310-abi3-win_amd64.whl  
  SHA-256 3201d67e3c10be2eaedd3910ff0f02351eca7e88c95a291cde5e7f2f55ef207f
- pyside6_essentials-6.11.2-cp310-abi3-win_amd64.whl  
  SHA-256 c8a29def77032773a30879f7f24415b5395ad08592d147c170824ef4c735dfc1
- pyside6_addons-6.11.2-cp310-abi3-win_amd64.whl  
  SHA-256 f449ea4431da20e7b86752cca8d166f93434516fe417f981c27e5f8e1b554407
- shiboken6-6.11.2-cp310-abi3-win_amd64.whl  
  SHA-256 6ab0eba1c904455df621f9a6df3ca2bb896bab8670572d2bc4e37804ae91f19a

Qt 6.11.2 の対象モジュール・プラグインとその構成は [ビルド手順](BUILD_INSTRUCTIONS.md) に記載しています。
