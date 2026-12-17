# Windows x64 でのライブラリの変更・再構築・交換

対象は卓ハコ 1.5.0 用の Qt、PySide6、shiboken6 6.11.2 です。ソース ZIP を短いパス（例 `C:\src`）に展開し、`qtbase` 等が直下にあるディレクトリを起点にします。変更用のコピーを作り、元のソースとアプリは別に保管してください。

## 必要な構成

- x64、Release、共有 DLL、MSVC 2022 系互換、通常の CPython x64。公式 wheel は Python 3.10 を下限とする limited API（abi3）です。3.14.10 と 3.10.6 の両方で対象ファイルの読込を確認しています。アプリの Python とバイナリ互換の組み合わせを使います。
- Qt Core、Gui、Widgets、Network、OpenGL は `qtbase`、Svg は `qtsvg` です。Python バインディングは QtCore、QtGui、QtWidgets、QtNetwork、QtSvg と Shiboken。OpenGL はネイティブ DLL も必要です。
- プラグインは次表の19点です。ビルド後の DLL 名と配置を元のアプリと比較してください。

|ソース|`PySide6/plugins/` 内のディレクトリ|DLL 名（拡張子を省略）|
|---|---|---|
|qtbase|platforms|qwindows、qdirect2d、qminimal、qoffscreen|
|qtbase|generic、styles、networkinformation|qtuiotouchplugin、qmodernwindowsstyle、qnetworklistmanager|
|qtbase|tls|qcertonlybackend、qschannelbackend|
|qtbase|imageformats|qgif、qico、qjpeg|
|qtsvg|iconengines、imageformats|qsvgicon、qsvg|
|qtimageformats|imageformats|qicns、qtga、qtiff、qwbmp、qwebp|

## 一部だけを変更する場合

### Python ファイル

`pyside-setup/sources/pyside6/PySide6/support/` の `__init__.py` と `deprecated.py` はそのまま配置できます。パッケージ直下の2点は `PySide6/__init__.py.in` と `sources/shiboken6/shibokenmodule/__init__.py.in` をビルド時に生成します。テンプレートを編集した場合は、下記の PySide ビルドで再生成するか、書庫のルートで次の例を `init.cmake` として保存し、`cmake -P init.cmake` で生成します。出力先は隣の `regenerated` ディレクトリです。

この例では同版の公式 wheel のモジュール名一覧を使っています。これはロード候補の名前で、これらすべての DLL は必要ありません。バインディングの構成を変えた場合はそのビルドが生成した一覧を優先します。

```cmake
set(FINAL_PACKAGE_VERSION "6.11.2")
set(BINDING_API_MAJOR_VERSION 6)
set(BINDING_API_MINOR_VERSION 11)
set(BINDING_API_MICRO_VERSION 2)
set(shiboken_MAJOR_VERSION 6)
set(shiboken_MINOR_VERSION 11)
set(shiboken_MICRO_VERSION 2)
set(MINIMUM_PYTHON_VERSION "(3, 10)")
set(MAXIMUM_PYTHON_VERSION "(3, 14)")
set(init_modules [=["QtCore", "QtGui", "QtWidgets", "QtPrintSupport", "QtSql", "QtNetwork", "QtTest", "QtConcurrent", "QtDBus", "QtDesigner", "QtXml", "QtHelp", "QtMultimedia", "QtMultimediaWidgets", "QtOpenGL", "QtOpenGLWidgets", "QtPdf", "QtPdfWidgets", "QtPositioning", "QtLocation", "QtNetworkAuth", "QtNfc", "QtQml", "QtQuick", "QtQuick3D", "QtQuickControls2", "QtCanvasPainter", "QtQuickTest", "QtQuickWidgets", "QtRemoteObjects", "QtScxml", "QtSensors", "QtSerialPort", "QtSerialBus", "QtStateMachine", "QtTextToSpeech", "QtCharts", "QtSpatialAudio", "QtSvg", "QtSvgWidgets", "QtDataVisualization", "QtGraphs", "QtGraphsWidgets", "QtBluetooth", "QtUiTools", "QtAxContainer", "QtWebChannel", "QtWebEngineCore", "QtWebEngineWidgets", "QtWebEngineQuick", "QtWebSockets", "QtHttpServer", "QtWebView", "Qt3DCore", "Qt3DRender", "Qt3DInput", "Qt3DLogic", "Qt3DAnimation", "Qt3DExtras"]=])
configure_file(pyside-setup/sources/shiboken6/shibokenmodule/__init__.py.in ../regenerated/shiboken6/__init__.py @ONLY NEWLINE_STYLE LF)
configure_file(pyside-setup/sources/pyside6/PySide6/__init__.py.in ../regenerated/PySide6/__init__.py @ONLY NEWLINE_STYLE LF)
```

### 翻訳

`qttranslations/translations/` にある該当言語の .ts を変更し、Qt 6.11.2 の `lrelease` に渡します。出力名の例を示します。

```powershell
lrelease qttranslations/translations/qtbase_ja.ts -qm qtbase_ja.qm
```

書庫の `notices/translations.txt` は使用する96件のファイル名一覧です。`qt_en`、`qtbase_en`、`qt_help_en` の3件は同ディレクトリの CMakeLists.txt の generate_empty_ts_file が生成する `<TS language="en_US"></TS>` を入力にします。ほかは出力名に対応する .ts が入力です。`lrelease` は別途用意する Qt の翻訳ツールです。

### Public Suffix List

原データは `publicsuffix/public_suffix_list.dat` です。Qt Network のビルド前に、書庫ルートで次を実行して生成します。元の生成済みファイルを保持したい場合はコピーで作業します。

```powershell
python -B qtbase/src/3rdparty/libpsl/src/psl-make-dafsa publicsuffix/public_suffix_list.dat qtbase/src/3rdparty/libpsl/psl_data.cpp
```

元データからは SHA-256 `a062699453700cf0744f3c20a0d47618c9223841b69bf7b4a4620e19fda9b679` の psl_data.cpp が生成されます。編集後は値が変わります。

## ネイティブライブラリを再構築する場合

以下は公式手順から組み立てた互換ビルドの例です。前節の Python 4件、翻訳96件と PSL の再生成は確認済みです。ネイティブ DLL・pyd の全工程は未実証で、公式 wheel 製造時の全引数の記録ではありません。

1. Windows SDK と MSVC x64 の開発用シェル、CMake 3.22 以上、Ninja、Python、Git、必要な SDK を用意します。PySide の生成器には libclang 16〜22（Qt 6.11 では18以上推奨）を用い、`LLVM_INSTALL_DIR` をインストールルートに設定します。コンパイラ等の一般ツールには各提供元の利用条件が適用されます。
2. 元の Qt と同じ 6.11.2 を用います。編集したいライブラリのソースを変更し、新しい空のビルドディレクトリと専用インストール先を使います。以下は MSVC x64 環境の PowerShell 例です。各コマンドが成功したことを確かめて進め、設定時に適用されるライセンスを確認してください。

```powershell
$src = (Get-Location).Path
$install = 'C:\q6112'
$build = 'C:\build6112'
New-Item -ItemType Directory "$build\qtbase"
Set-Location "$build\qtbase"
& "$src\qtbase\configure.bat" -prefix $install -opensource -release -shared -schannel -nomake tests -nomake examples
cmake --build . --parallel 2
cmake --install .
foreach ($module in 'qtsvg','qtimageformats') {
    New-Item -ItemType Directory "$build\$module"
    Set-Location "$build\$module"
    & "$install\bin\qt-configure-module.bat" "$src\$module" -DQT_BUILD_TESTS=OFF -DQT_BUILD_EXAMPLES=OFF
    cmake --build . --parallel 2
    cmake --install .
}
Set-Location $src
```

3. Qt の構成サマリーで共有、GUI、Widgets、Network、OpenGL、Schannel、画像形式を確認します。プラグインの有無は SDK や依存の検出結果でも変わります。実際の必要ファイルを表と照合してください。翻訳は前節の方法で個別に生成できます。
4. PySide6・shiboken6 の編集は `pyside-setup/sources/` で行います。`shiboken6_generator/ApiExtractor`、`shiboken6_generator/generator` がバインディング生成用、`pyside6/PySide6/Qt*/typesystem_*.xml` が型情報です。専用の空の Python 仮想環境を有効にし、上記で使用した MSVC x64 のシェルで次を実行します。`requirements.txt` の依存は別途取得が必要です。

```powershell
Set-Location "$src\pyside-setup"
$env:Path = "$install\bin;$env:Path"
python -m pip install -r requirements.txt
python setup.py install "--qtpaths=$install\bin\qtpaths.exe" --ignore-git --limited-api=yes --module-subset=Core,Gui,Widgets,Network,Svg --parallel=2
```

上流のビルド処理は `setup.py`、`build_scripts/`、`sources/`、`coin/` を参照してください。公式 CI の例には standalone、unity、build-tests、package-timestamp があります。この書庫では上流の全テスト実行を想定していません。Qt SDK の `bin`・`plugins` と専用環境の `site-packages` を照合し、必要な DLL・pyd がすべて揃ってから交換します。コンパイラのランタイムやデバッグ用ファイルはコピー対象にしません。

## 交換と確認

1. アプリを完全に終了し、アプリのフォルダ全体と data をバックアップします。信頼できるビルドを別のテスト用コピーで試します。
2. `_internal/PySide6/` 以下の Qt6*.dll、Qt*.pyd、pyside6.abi3.dll、plugins/、translations/ と `_internal/shiboken6/` 以下の Shiboken.pyd、shiboken6.abi3.dll は、相対位置を保ちます。相互依存する DLL と pyd は互換の取れた組で交換します。DLL 内の補助処理は DLL ごと交換します。
3. 外部 Python ファイルは `_internal/PySide6/__init__.py`、同じフォルダの `support/__init__.py` と `support/deprecated.py`、`_internal/shiboken6/__init__.py` です。変更したファイルを対応する位置に置きます。EXE の書き換えや利用時の PATH・PYTHONPATH の変更は不要です。
4. Windows の安全な通信に Schannel が必要です。起動・表示・設定の変更と保存・通信・終了を確認します。起動できないときは安全機能を無効にせず、退避した一式を戻します。

参考資料は [Qt 6.11 Windows ビルド](https://doc.qt.io/qt-6.11/windows-building.html) と [Qt for Python 6.11 のビルド](https://doc.qt.io/qtforpython-6.11/building_from_source/index.html) です。
