# 第29ラウンド報告: upstream 1.7.186 取り込みと自動確定症状の切り分け

日付: 2026-12-15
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

(実行後に追記)

## 6. 申し送り

- 案B(Nazuna を npu に載せる)は round30 の候補。今回 npu は Nazuna 非対応のまま
- `app` ユニットテストのベースライン取得は未実施。Windows/Robolectric の SQLite 問題を切り分けるなら
  Linux かエミュレータ上の CI で回すのが早い
- `TARGET_GGUF_FILENAME` は上流でも `nazuna-xsmall-q4_k_m.gguf` のまま(q8_0 同梱に合わせていない)。
  npu 側も同じ値をコピーしている。上流の不整合なので触っていない
