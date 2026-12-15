# 第29ラウンド報告: upstream 1.7.186 取り込みと自動確定症状の切り分け

日付: 2026-12-15 から 2026-12-16
ブランチ: `zenz/npu-upstream-merge-20261216`
マージコミット: `a9e5a953a`

## 0. 前提

- 作業対象: `D:\ghq\github.com\yuubinnkyoku\JapaneseKeyboard-zenz-npu-20261117`
- 前回基点: `f96357a9c7b1af6503ac39744fcfdec729821ac1`
- 取り込み元: `c0d4dfb83f97ad0090b423c9e1d22c1d36a35513`(upstream dev, 1.7.186 / 951, PR #1545)
- `git merge-base HEAD FETCH_HEAD` = `f96357a9`。分岐点はきれいで、窓は閉じている
- 現行ビルド(端末導入済み)は `1.7.163-npu`(880) だった

## 1. 目標0: 事前ゲートと差分調査

### 1.1 zenz ゲート(初適用)

```text
$ git log --oneline f96357a9..FETCH_HEAD -- zenz/
166710d2b feat(nazuna): bundle nazuna-xsmall-q8_0 in Full APK and make zenz external-only
```

窓内で `zenz/` に触れたコミットはこの1本だけ。`--stat` は 14 ファイル +566/-82 だが、
**`zenz/` 配下で変わったのは `zenz/build.gradle` の1ファイル(+16/-4)だけ**だった。

```text
app/build.gradle                                   |  46 ++++-
.../software-licenses/nazuna-model-card.txt        |   4 +
.../joint_ime/CandidateRerankerProvider.kt (full)  | 177 +++++++++-
.../joint_ime/CandidateRerankerProvider.kt (lite)  |  17 +
.../ime_service/IMEService.kt                      |  10 +-
.../setting_activity/AppPreference.kt              |  24 +
.../ui/opensource/OpenSourceLicenses.kt            |   8 +
.../ui/setting/PurposePreferenceFragments.kt       | 199 ++++++++++---
.../ui/setting/ZenzPreferenceFragment.kt           |  76 +++--
.../res/values-ja/strings.xml                      |  25 +-
.../res/values/strings.xml                         |  25 +-
.../res/xml/pref_nazuna.xml                        |   5 +
.../res/xml/pref_zenz.xml                          |   4 +-
zenz/build.gradle                                  |  20 +-
```

`zenz/build.gradle` の変更内容は「zenz GGUF の同梱を既定 OFF にし、`-PbundleZenzModel=true` で opt-in」。
`zenz/src/main/cpp`(zenz_bridge.cpp、llama.cpp gitlink)にも Kotlin にも触っていない。
**つまり zenz 領域の「構造変更」はビルド設定1ファイルで、NPU 資産とは1行も重ならない。**

### 1.2 窓の規模

```text
$ git rev-list --count f96357a9..FETCH_HEAD
513
$ git rev-list --count f96357a9..FETCH_HEAD -- . ':!zenz'
385
```

指示書が名指しした修正はすべて窓内に存在する。

| 指示書の項目 | 対応コミット |
|---|---|
| 1.7.186 文節変換とライブ変換の併用で解除される | `e5b1e6841`, `28caef91f`, `5ed1b9571` |
| 1.7.184 長文編集中のカーソル飛び・文字重複 | `3c3a7ffb8`, `4ec2a0f28` |
| PreeditCompositionState の原子化 | `e2f15d06a`, `a60e477f0`, `aaf0b63d7` |
| 変換系メモリリーク | `e41d0a2e3`, `f84ceba31` |
| 12-03 nazuna / external-only | `166710d2b` |

### 1.3 submodule status

```text
 cd959bae99ff4bed22bef2604f45241c09bbb8c8 ai-runtime/src/main/cpp/llama.cpp (v0.9.0)
 4e7486362c82c0435ac2cf30bad415d13b784389 zenz/src/main/cpp/llama.cpp (heads/zenz/hexagon-skel-option)
```

| pin | ours (HEAD) | upstream (FETCH_HEAD) | 採用 |
|---|---|---|---|
| ai-runtime | `cd959bae9` | `cd959bae9` | 同一。更新不要 |
| zenz | `4e7486362` | `88b97a47d` | 所有 pin を維持 |
| `.gitmodules` zenz url | `yuubinnkyoku/llama.cpp` | `azooKey/llama.cpp` | 所有側を維持(窓内で upstream は未変更) |

## 2. 目標1: マージ方針

**案A(zenz/ 所有側維持、他領域は上流正)を採用した。**

根拠:

1. zenz ゲートの結果、上流の「構造変更」は `zenz/build.gradle` の同梱フラグだけ。NPU 資産
   (`ZenzEngine.kt`、`zenz_bridge.cpp`、htp 資産、GGUF 同梱)と衝突しない
2. **IME 修正群は zenz/ に一切触っていない**。指示書が懸念した「IME 修正が zenz に依存」は不成立
3. したがって案B(nazuna 取り込み + NPU 資産再適用)の工事量に見合う利点が今回は無い

預かり事項として、案A でも **npu flavor に新しい flavor 境界クラスが2つ必要**になった(後述 3.2)。
これは案Bの Nazuna 機能ではなく、上流が `main` から flavor 別クラスを呼ぶ設計に変えたため。

## 3. 目標2: マージ実行

### 3.1 コンフリクト

マージで衝突したのは3ファイルのみ。所有側の変更は70ファイル、上流は1178ファイル、
**両方に存在するのは12ファイル**だった。

| ファイル | 解決 |
|---|---|
| `app/build.gradle` | version のみ衝突。`1.7.187` / `952` にした(上流 951 より1つ上) |
| `zenz/build.gradle` | **所有側そのまま**(`git checkout --ours`)。HEAD とバイト一致を確認済み |
| `app/src/full/.../ZenzRuntimeService.kt` | 両取り。所有側の NPU 設定3行 + 上流の `engineHooks` 経由 init と epoch ガード |

自動マージされた所有側の追加(zenz NPU トグル、モデル選択、`libcdsprpc` 宣言、
`resolveZenzModelPath` の2モデル対応など)はすべて残存を grep で確認した。

削除2件(`.github/workflows/zenz-correction-performance.yml`, `app/src/main/res/xml/backup_rules.xml`)は
上流の正規削除。Manifest は `fullBackupContent="false"` + `data_extraction_rules` に更新済みで参照は残らない。

### 3.2 npu flavor に必要だった追加(案Aの副作用)

上流は `app/src/main` から flavor 別クラスを直接呼ぶようになっていた。

| クラス | full | lite | npu(今回追加) |
|---|---|---|---|
| `CandidateRerankerProvider` | 実装 | no-op | **no-op を新規追加** |
| `LexicalEdgeScorerProvider` | 実装 | no-op | **no-op を新規追加** |

npu は `:ai-runtime` を link していない(`fullImplementation project(':ai-runtime')` のみ)ため、
full 実装は使えない。lite と同じ no-op スタブにして挙動を変えない。
`com.kazumaproject.ai` を import するのは `full` と full のテストだけで、`main` には無いことを確認済み。

Nazuna 設定 UI は `CandidateRerankerProvider.isSupported` で全箇所ガードされているので、
npu では従来どおり非表示。`pref_nazuna.xml` は APK に入るが不活性。

### 3.3 ビルド再現性の修正(今回の実測で判明)

`zenz/build.gradle` の `prepareZenzModel` に潜在バグがあり、**ビルドディレクトリを消すと再ビルドできなかった**。

1. スクリプトパスを Windows のバックスラッシュのまま `bash` に渡していた(第1ラウンドの掃除で顕在化)
2. `bash` が PATH 上で WSL の bash に解決され、`D:/` が見えず exit 127
3. 2つ目の zenz モデル(73.8 MB)は手作業コピーでしか APK に入らない

対処:

- パスを forward slash に正規化(`posixPath`)
- 使う bash を `zenzModelBash`(gradle property / local.properties / `ZENZ_BASH`)で指定可能に
- `zenzSmallModel` を指すと `ggml-model-small-Q5_K_M.gguf` として同梱する Copy タスクを追加(未指定なら従来どおり)
- `.gradle/zenz-model-cache` に GGUF と stamp を置けば HF 変換をスキップする既存キャッシュ機構はそのまま

`local.properties`(非追跡)に以下を追加した。

```text
zenzModelBash=C:/msys64/usr/bin/bash.exe
zenzSmallModel=D:/ghq/github.com/yuubinnkyoku/llama.cpp-zenz-verify-20261116/models/zenz-small/ggml-model-Q5_K_M.gguf
```

### 3.4 ユニットテストのコンパイル修正

上流が窓内で追加した `ComprehensiveMemoryLeakRegressionTest` の `IZenzRuntime.Stub()` が、
所有側 AIDL の追加メソッド `setLogitDumpPath` を実装しておらずコンパイルできなかった。
`override fun setLogitDumpPath(path: String?) = Unit` を1行追加した。

## 4. 目標3: ビルドとAPK検査

### 4.1 ビルド結果

```text
:app:compileNpuStandardDebugKotlin            BUILD SUCCESSFUL in 3m 14s
:zenz:testDebugUnitTest
:app:assembleNpuStandardDebugAndroidTest      BUILD SUCCESSFUL in 1m 16s
:app:assembleNpuStandardRelease               BUILD SUCCESSFUL in 11m 12s
```

`core.autocrlf=false` は維持(変更なし)。

### 4.2 APK 検査

| 項目 | debug | release |
|---|---|---|
| ファイル | `app-npu-standard-debug.apk` | `app-npu-standard-release.apk` |
| サイズ | 247,781,938 B (236.3 MB) | 153,438,644 B (146.3 MB) |
| package | `com.kazumaproject.markdownhelperkeyboard.npu` | 同左 |
| versionName | `1.7.187-npu` | `1.7.187-npu` |
| versionCode | 952 | 952 |
| targetSdk | 37 | 37 |
| `libggml-htp-v81.so` | 1,072,612 B | 1,072,612 B |
| `libomp.so` | 973,944 B | 973,944 B |
| `libzenz.so` | 12,122,088 B | 6,411,928 B |
| `libcdsprpc.so` | **非同梱** | **非同梱** |
| GGUF | `ggml-model-Q5_K_M.gguf` 20,970,304 B + `ggml-model-small-Q5_K_M.gguf` 73,871,936 B | 同左 |
| 署名 | Android Debug | **CN=Sumire NPU**(sha256 `ee06e45c...`) |

release の `libzenz.so` は round28 の 6.11 MB から 6.41 MB に増えた。上流の converter/joint_ime 側で
zenz を呼ぶ経路が増えたためと思われる(未検証の推測)。

### 4.3 app ユニットテスト(未達)

`:app:testNpuStandardDebugUnitTest` は **多数 FAILED**。内訳は
`SQLiteCantOpenDatabaseException`(Room migration 系 7 クラス)と、
bundled 辞書アセットを読む `ClassifiedDictionaryTest` の AssertionError。

- これらは窓内の新規テストではなく、以前から存在するテスト
- 過去ラウンド(24-28)は `:app` のユニットテストを実行しておらず、比較できるベースラインが無い
- Robolectric が Windows 上で SQLite ファイルを開けないのは環境要因の典型

**PASS とは書かない。** ベースラインが取れていないので、マージ起因か環境起因かは断定していない。
`:zenz:testDebugUnitTest` は BUILD SUCCESSFUL。

## 5. 目標4: 実機チェック

端末は NX741J(`192.168.55.28:5555`)。すべて `gate.sh with --project zenz-verify` 経由で実施した。
スクリーンショットは `_artifacts/round29/`(非追跡)に置いた。

### 5.1 導入

| 項目 | 結果 |
|---|---|
| 変更前 | `1.7.163-npu` / 880 |
| 変更後 | **`1.7.187-npu` / 952** |
| 方法 | `adb install -r`(uninstall しない。学習データを保持) |
| debug APK | **導入不可**(`INSTALL_FAILED_UPDATE_INCOMPATIBLE`、署名不一致) |
| 復元 | 試験後に release APK へ戻した。最終状態は `1.7.187-npu`、DEBUGGABLE なし |

**注意点として残す**: release APK は R8 で縮小済みのため、そのままでは instrumentation が
全て `Process crashed`(shortMsg=Process crashed) になる。今回は debug APK と test APK を
release 鍵(`CN=Sumire NPU`)で再署名して試験し、終了後に release へ戻した。
`assembleNpuStandardReleaseAndroidTest` というタスクは存在しない(androidTest は debug のみ)。

### 5.2 small 既定ロードと NPU 実使用(PASS)

```text
00:22:38 D IMEService: Zenz default model prepared: .../files/ggml-model-small-Q5_K_M.gguf
00:22:38 I zenz-bridge: setNpuEnabled: 1
00:22:38 I zenz-bridge: initModel: .../files/ggml-model-small-Q5_K_M.gguf
00:22:38 I zenz-bridge: initModel: ADSP_LIBRARY_PATH=.../lib/arm64
00:22:39 I zenz-bridge: initModel: loaded use_npu=1
00:22:39 I zenz-bridge: prompt: profile=[職業:プログラマー] left=[] right=[] input=[アカサタ]
00:22:39 D IMEService: Zenz live result accepted: input=あかさた result=あかさた
```

`use_npu=1` は HTP バックエンドでロードされたことを示す。`ADSP_LIBRARY_PATH` に skel の
配置先が入っており、マージ後も NPU 経路が生きている。

### 5.3 せいどがたかい(PASS)

```text
ZenzRuntimeServiceNpuTest
Time: 3.242
OK (1 test)
```

このクラスは `セイドガタカイ -> 精度が高い` を assert している(`ZenzRuntimeServiceNpuTest.kt:22`)。
同時刻の logcat に `prompt: input=[セイドガタカイ]` と `input=[カンジヘンカン]` など4件が出ている。

### 5.4 その他の実機試験

| 試験 | 結果 | 備考 |
|---|---|---|
| `ZenzImeFourReadingInstrumentedTest` | **OK (10.791s)** | 実 IME 経由で4読み一発 |
| `ZenzImeStabilityInstrumentedTest` | **OK** | logcat に `live result accepted` が約6秒間隔で12回 |
| `BunsetsuAndConversionRangeDeviceTest` | **OK (168.396s)** | `-e bunsetsu_device_test true` で実行。文節+ライブ併用の実キー操作 |
| `ZenzImeSpeedInstrumentedTest` | 1回 OK (22.064s)、以降2回 FAILED | 失敗時は `round=N typed=[] SKIP`。入力が編集欄に届かない試験側の不安定さ |
| `PhysicalCandidateCompositionInstrumentedTest` | 18/18 FAILED | `A physical or emulator hardware keyboard is required`。前提未充足 |

`BunsetsuAndConversionRangeDeviceTest` は既定で `assumeTrue(... == "true")` によりスキップされる。
引数なしで流すと `OK (0.038s)` と表示されて「通った」ように見えるので注意。

### 5.5 自動確定症状の切り分け(未完了)

**結論から書く: 症状の再現も、修正後の非再現も、自動では確認できていない。**

- 対象アプリは端末に入っている(Tor Browser、Brave、Chrome、Aerium、`com.box.gallery.qwen4`)
- ただし「特定の入力欄でライブ変換中に勝手に確定する」を出すには、IME のキーボードを
  実際に叩いて未確定文字列を育てる必要がある
- `adb shell input text` は IME を迂回して編集欄に直接入るため、ライブ変換が動かない
- 試験側の IME 駆動も不安定で、`ZenzImeSpeedInstrumentedTest` は 2 回とも `typed=[]` で
  入力が成立しなかった
- zenz OFF / ライブ変換 OFF の比較試験は、所有者が使用中の端末の設定を触ることになるため
  実施していない(再現が取れていない段階で設定を切り替えても切り分けにならない)

切り分けは所有者の手動試験が要る。手順を 5.6 に残す。

### 5.6 所有者向けの切り分け手順

1. 症状が出る入力欄(X 検索欄、ブラウザ内の該当サイト、Qwen)を開く
2. ライブ変換 ON のまま、未確定のまま長めに入力する(例: `きょうはいいてんきですね`)
3. 「確定していないのに候補欄が消えて文字が確定する」瞬間の直後に次を取る
   - `adb shell logcat -d -t 2000 | grep -E "IMEService|zenz-bridge|candidate"`
   - 画面のスクリーンショット
4. 設定で zenz を OFF にして同じ操作を繰り返す
5. 設定でライブ変換を OFF にして同じ操作を繰り返す
6. 1.7.187-npu と 1.7.163-npu で結果が変わるかを記録する

1.7.187-npu には 1.7.184-186 の修正(`e2f15d06a` の PreeditCompositionState 原子化、
`3c3a7ffb8` の長文カーソル飛び、`e5b1e6841` の文節+ライブ自己キャンセル)が入っている。
`BunsetsuAndConversionRangeDeviceTest` が実機で通っていることは、その領域が少なくとも
壊れていないことの傍証になる。

### 5.7 ゲート記録

測定は `gate.sh with --project zenz-verify` で1回ずつ包んで実行した。測定終了後の status:

```text
== NPU gate status 2026-12-16 00:32:26 ==
lock:   HELD project=oasis pid=3116 since=2026-12-16 00:32:18 age=0s src=heartbeat
token:  oasis pid=3116 at=2026-12-16 00:32:18
mem:    MemAvailable=7 GB (7926064 kB)
```

待機中は oasis がロックを保持しており、`gate with` の中で待ってから取得した
(打ち切り報告はしていない)。最終状態: 端末は `1.7.187-npu` release、既定 IME は npu 版。

## 6. 申し送り

- 実機は `1.7.187-npu`(release 署名)に更新済み。学習データは保持(uninstall していない)。
  既定 IME も npu 版のまま
- 自動確定症状は**未再現・未切り分け**。5.6 の手順で所有者の手動試験が要る
- `BunsetsuAndConversionRangeDeviceTest` は引数なしだと assume スキップで「OK」に見える。
  CI や次回以降で回すときは `-e bunsetsu_device_test true` を必ず付ける
- release APK は R8 縮小済みで instrumentation が動かない。実機の計測は
  debug APK + test APK を release 鍵で再署名して行い、終了後に release へ戻す運用にした
- `app` ユニットテストのベースラインは未取得。Windows/Robolectric の SQLite 問題を切り分けるなら
  Linux かエミュレータ上の CI で回すのが早い
- 案B(Nazuna を npu に載せる)は round30 の候補。今回 npu は Nazuna 非対応のまま
  (`CandidateRerankerProvider` / `LexicalEdgeScorerProvider` は no-op スタブ)
- `TARGET_GGUF_FILENAME` は上流でも `nazuna-xsmall-q4_k_m.gguf` のまま(q8_0 同梱に合わせていない)。
  npu 側も同じ値をコピーしている。上流の不整合なので触っていない
- ビルド再現性のため `zenz/build.gradle` を修正した。`local.properties` に
  `zenzModelBash` と `zenzSmallModel` が要る(3.3 節を参照)
