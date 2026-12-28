# カスタムフリックIME v35

## v35 での主なアップデート内容（変換精度・活用拡充・スレッド安全性・優先順位補正）
* **文節区切り・候補生成エンジンの全面改修（`KanaKanjiConverter.kt`）**
  * 助詞（`は`/`が`/`を`/`に` 等）を除外した安全な1文字日常名詞（`SAFE_ONE_CHAR_NOUNS`：`目`・`手`・`絵`・`血`・`湯`・`毛` 等）の文節変換に対応し、`目が痛い`・`手を洗う`・`絵を描く`・`お湯` 等を正しく変換できるようにしました。
  * 修飾語→1文字漢字名詞（`新しい車`・`大きい家`・`綺麗な花` 等）および2文字連体詞（`ATTRIBUTIVE_LEN2_WORDS`：`いい人`・`この店` 等）の接続を許可しました。
  * 接頭辞・敬称（`STATE_PREFIX`/`STATE_HONORIFIC`）から数字（`STATE_DIGIT`）への接続を許可し、`COMMON_PREFIXES` に `だい`→`第`、`SAFE_SUFFIXES` に `め`・`ご`・`まえ`・`かん`・`はん`・`ぶり`・`せい`・`ねんせい` を追加しました（`第1回`・`新1年生`・`全3回`・`お2人`・`3回目`・`10分後` 等に対応）。
  * `PURE_PARTICLES_AND_AUX` に `する`/`した`/`して`/`できる`/`できない`/`ない`/`すぎる`/`ですね`/`ますか` 等の高頻度助動詞・定型表現を追加しました。
  * `buildCoreCandidates()` の第2候補以降で全文節が一斉にズレる挙動を解消し、**1文節ずつ**同音異義語を差し替える方式＋別区切り候補1件へ刷新しました。また未使用だった `generateCompoundKanjiCandidates()` を「完全一致なし・2〜4文字・他候補が空のときのみ」の最終フォールバックとして接続しました。
* **動詞活用の大幅拡充と基本語・優先順位の補正（`KanaKanjiConverter.kt`）**
  * `registerVerb()` の全活用型に `〜ませんでした`・`〜たら`・`〜なかった`・`〜ないで`・`〜たくない`・`〜たかった`・`〜てない`・`〜てます`・`〜てた`・`〜てました`・`〜ちゃった` 等を追加しました。
  * `行く` の不規則活用を拡充（`行きたくない`・`行ったら`・`行ってない`・`行っちゃった` 等）し、`GODAN_N`（`死ぬ`）と `捕まえる`/`捕まる` を追加しました。
  * `loadCoreEverydayFixes()` を新設し、資産辞書（`japanese_dict.tsv` / `.gz`）読込後にも再適用することで、`する`・`して`・`した`・`行きたくない`・`薔薇`・`それでも`・`小さな`・`大きな`・`第1回`・`歯を磨く`・`気になる` 等を安定して上位表示できるようにしました。
  * **優先順位ズレ5点の修正**：
    * `でんわ` の先頭候補を `☎` から `電話`（次点 `☎`）に補正（`でんわをして` → `電話をして`）
    * `えをかく` 系（`えをかいた`/`えをかいて`/`えをかいている`/`えをかきます`）を `絵を描く` 系で登録
    * `かった` の先頭候補を `買った`（次点 `勝った`/`刈った`）に補正し、`試合に勝った`/`勝負に勝った` も登録
    * 単独入力の助詞（`は`・`が`・`を`・`に`・`で`・`と`・`も`・`の`・`へ`・`か`）でひらがなを最優先しつつ、`は` では漢字候補（`葉`/`歯`/`刃`）を直後に維持
  * `loadSingleKanjiPriorityWords()` の破壊的上書き代入を `promoteEntries()` へ置き換え、TSV由来候補の消失を防止しました。また漢字キーのまま残っていた不正エントリ4行（`抜粋`、`よろしくお願いします`、`よろしくお願いいたします`、`問題ありません`）を削除し、`CORE_PRIORITY_WORDS` に基本日常語を追加しました。
* **スレッド安全性・マイ辞書整理・Null安全強化**
  * `KanaKanjiConverter` の `ensureLoaded()` および公開 API 群に `@Synchronized` を付与しました。
  * 内蔵辞書に既に含まれる `DEFAULT_PRESET_WORDS` の `userDictMap` への自動シードと `KEY_PRESET_SEEDED` を廃止し、`collectPrefixPredictions()` のユーザー辞書枠に上限（最大12件）を設定しました。
  * `FlickKeyboardView.kt` の `activeKey!!` 強制アンラップ3か所を安全なローカル変数参照に置き換えました。
* **UI文言・バージョン統一（`MainActivity.kt` / ビルド・CI設定）**
  * プリセット一括登録ボタン・登録件数ヘッダーの文言を「内蔵辞書に収録済み」前提へ更新しました。
  * `versionCode = 35` / `versionName = "35.0.0"`、`MainActivity` 表示 `v35`、アーティファクト名 `CustomFlickIME-v35-debug-apk` に統一しました。

---

## v34 での主なアップデート内容（全コードエラーチェック＆堅牢性改善）
* **IME本体・削除・ライフサイクル整合性の強化（`CustomFlickImeService.kt`）**
  * `MODIFIER_DAKUTEN_MAP` でカタカナの `ヵ`・`ヶ` がひらがな側と重複していた不具合を修正し、ひらがな小書き `ゕ`（→`が`）・`ゖ`（→`げ`）を正しく割り当てました。
  * `onFinishInputView()` / `onFinishInput()` で `finishComposingText()` を呼んでエディタ側の未確定下線残留を防止し、`onUpdateSelection()` を追加して外部カーソル移動・選択範囲変更・入力欄クリア時の内部状態ズレを解消しました。
  * 絵文字などのサロゲートペア分断を防ぐ `deleteLastCodePoint()` を導入し、通常削除・一括削除の双方で安全に文字単位削除できるようにしました。
  * 一括削除（`deleteOneForBulk()` / `onBulkDeleteFinished`）で選択テキスト削除に対応し、確定済みテキストの削除分のみを `UndoAction.Delete` へ積むように修正しました。
  * `performCaseToggle()` で未変換バッファが残っている場合に先に確定して整合を保つようにし、`performEnter()` の `UndoAction.Insert(1)` 記録を複数行入力欄（`isMultiLine`）に限定しました。
* **キーボードUI・タッチ状態管理の堅牢化（`FlickKeyboardView.kt`）**
  * `onDetachedFromWindow()` を実装し、View破棄時に長押し・リピート・高さ調整タイマー（`Handler`）を確実にキャンセルするようにしました。
  * `overlayTouchArmed` を導入し、トップバー縦ドラッグ中断や「定型/貼付」トグル直後の `ACTION_UP` が下層オーバーレイ（`SYM` / `CLIP` / `CAND`）の項目誤タップに繋がる経路を遮断しました。
  * `BS` から中央促音スワイプへ移行した際に `bulkHoldProgress = 0f` をリセットし、`ACTION_CANCEL` 時にも一括削除済み分の Undo 履歴を確定させるようにしました。
  * `Mode.CAND` 展開中に候補が4件未満になっても上部 `▲` 閉じるボタンを維持し、`drawFlowerPopup()` の `k.dakuten` 配列境界チェック、クリップボード項目ラベルの改行サニタイズ、一括削除バナーのコードポイント単位カウントを追加しました。
* **かな漢字変換・辞書管理ロジックの修正（`KanaKanjiConverter.kt`）**
  * `segmentBestPath()` の先頭文節長（`firstClauseEnd`）算出を改善し、先頭が敬称（`お`/`ご`）・接頭辞（`副`/`新` 等）・数字の場合に直後の内容語までを1文節として扱うようにしました。
  * `isSmallKanaOrProlonged()` の重複 `ヵヶ` を整理し、ひらがな小書き `ゕ`/`ゖ` を追加しました。
  * `sanitizeStorageField()` を導入し、マイ辞書登録・学習履歴・bigram保存時のタブ／改行混入による永続化フォーマット崩れを防止しました。
  * `loadPresetGeneralAndHardWords()` を `parseBulkEntries(DEFAULT_PRESET_WORDS).asReversed()` に統一し、内蔵辞書（`baseDict`）側でもプリセット優先順（例：`しっこう`＝`執行`→`失効`）が反転しないよう修正しました。
  * `loadConjugatedVerbs()` で「行く」の誤活用（`行いた`/`行いて` 等）生成を解消し、「満たす」の送り仮名漏れ（`"みた" to "満"` → `"みた" to "満た"`）を修正しました。
  * `private val defaultPresetWordCount by lazy` と `fun getDefaultPresetWordCount()` のJVMシグネチャ衝突（Platform declaration clash）を解消しました。
* **設定画面の防御強化とバージョン統一（`MainActivity.kt` / ビルド・CI設定）**
  * `InputMethodManager` の安全キャスト化、設定画面遷移および振動プレビューの `runCatching` 保護、単語登録完了トーストのトリム表示を適用しました。
  * `versionCode = 34` / `versionName = "34.0.0"`、`MainActivity` 表示 `v34`、`KEY_PRESET_SEEDED = "preset_seeded_v34"`、アーティファクト名 `CustomFlickIME-v34-debug-apk` に統一しました。

---


## v33 での主なアップデート内容
* **確定済み直前文字の置換後に残る予測状態のリセット（`CustomFlickImeService.kt`）**
  * `performModifierAction()`（未変換バッファが空の状態で濁点・半濁点・小書き等へ置換する分岐）および `performCaseToggle()`（英字大小変換を実行した分岐）で、`lastCommittedWord = ""` と `clearNextWordPredictionsIfActive()` を呼び出すようにしました。これにより、直前文字を書き換えた後に古い語に基づく bigram 記録や次語予測候補が残留する不整合を解消しました。
* **バージョン統一**
  * `versionCode = 33` / `versionName = "33.0.0"`、`MainActivity` 表示 `v33`、`KEY_PRESET_SEEDED = "preset_seeded_v33"`、アーティファクト名 `CustomFlickIME-v33-debug-apk` に統一しました。

---

## v32 での主なアップデート内容（優先不具合修正）
* **オーバーレイモード遷移ロックの解消（`FlickKeyboardView.kt`）**
  * `isOverlayMode()` / `saveBaseModeIfNeeded()` / `restoreBaseMode()` を導入し、`Mode.CAND` ⇄ `Mode.CLIP` の往復による復帰不能ロックを解消しました。
  * `SYM` / `CLIP` / `CAND` を閉じた際、`EN` / `NUM` モードが強制的に `JA` に戻ってしまう不具合も修正しました。
* **誤入力・状態リセットの改善（`FlickKeyboardView.kt`）**
  * 左右外周キーから中央スワイプによる「っ」入力（`sokuonSwipeActive`）を `Mode.JA` 限定に制限し、`EN` / `NUM` モードでの誤入力を防止しました。
  * `BS` 処理内の不要な `modSwipeDir = FlickState.CENTER` を除去し、`ACTION_UP` での `modSwipeDir` リセットを追加しました。
  * `MODE` 切替で `EN` 以外へ移る際に `shiftNext` を `false` にリセットするようにしました。
* **文節確定・学習履歴・クリップボード防御（`CustomFlickImeService.kt`）**
  * `commitComposingIfNeeded()` が未変換の後続文節を強制変換・誤学習しないよう、変換中の先頭文節のみ確定して残りは `commitRawHiragana()` で未変換確定するように修正しました。
  * `onStartInputView()` で `undoStack` と `lastCommittedWord` をリセットし、`commitRawHiragana()` / `commitWithHistory()` / `performBackspace()` / `deleteOneForBulk()` / `performUndo()` / `performEnter()` / `onMoveCursor` で `lastCommittedWord` と残存する次語予測（`clearNextWordPredictionsIfActive()`）をクリアするようにしました。
  * `captureCurrentClipboard()` に `itemCount > 0` チェックと `runCatching` 例外防御を追加しました。
  * `launchVoiceInput()` は音声入力サブタイプが見つかった場合のみ `commitComposingIfNeeded()` を呼ぶように変更しました。
* **マイ辞書表示ズレ修正・順序維持・貼付防御（`MainActivity.kt` / `KanaKanjiConverter.kt`）**
  * `MainActivity.kt` の一括登録クリップボード貼り付け処理に `itemCount > 0` チェックと `runCatching` を追加しました。
  * 固定表記だった `262語` の 2 箇所を `KanaKanjiConverter.getDefaultPresetWordCount()` による動的算出（実測 `282語`）へ統一しました。
  * `addBulkUserWords()` を `parseBulkEntries()`（重複除去）＋ `asReversed()` 登録に変更し、パック再登録時の優先順序反転（例：`しっこう` の `執行` → `失効`）を解消しました。
* **バージョン統一**
  * `versionCode = 32` / `versionName = "32.0.0"`、`MainActivity` 表示 `v32`、`KEY_PRESET_SEEDED = "preset_seeded_v32"`、アーティファクト名 `CustomFlickIME-v32-debug-apk` に統一しました。

---

## v31 での主なアップデート内容
* **変換エンジン（`KanaKanjiConverter.kt`）の抜本改善**
  * **接頭辞・接尾辞の安全な動的連結（造語抑止ルール維持）**：従来の「ランダムな1文字漢字結合を禁止」するルールを維持しつつ、接頭辞用 `STATE_PREFIX`（`副・元・新・旧・再・未・全・各・毎・超・非・現` → 3文字以上の実在語にのみ連結）と安全な接尾辞 `SAFE_SUFFIXES`（`数・率・量・額・力・式・型・以上・以下・以外・未満・向け・付き・入り・済み・加工・専用・対応・具合・心地・触り`）を追加しました。`副担任`・`副部長`・`年数`・`本数` などを動的に正しく変換できます。
  * **助詞・助動詞の拡充（`PURE_PARTICLES_AND_AUX`）**：`かな`・`よね`・`かも`・`かもしれない`・`ばかり`・`さえ`・`こそ`・`てみる`・`てみた`・`ちゃった`・`ではない`・`ましょう`・`んだ`・`んです` 等を追加し、`増すかな` のような口語文節が自然に変換されるようにしました。
  * **動詞活用テーブルの不具合修正と拡充**：一段動詞欄に誤登録されていた `"へり" to "減り"` や `"かか" to "かか"` の誤定義を修正し、`合わせ`・`超え`・`越え`・`増`（五段サ行）・`撥`（五段カ行）・`減`（五段ラ行）・`見直`・`施`・`覆`・`遡`・`すり減`・`取り付け`・`組み合わせ` 等の活用語幹と、`装着`・`着用`・`脱着`・`筆記`・`撥水` 等のサ変動詞を追加しました。
* **大規模辞書のクリーニングと重点補完（`assets/japanese_dict.tsv`：52,503読み / 62,263語）**
  * **破損エントリの除去**：`〜おうとしている` の「う」抜け破損（295件、`落としている` は保持）、副詞・ナ形容詞の誤活用（54読み）、送り仮名欠落の単漢字候補（48件、`あわせる → 併` 等）をクリーニングしました。
  * **重点語彙・日常語・チェーン店の追加**：`年数`・`増す`（`ます` の2番目に優先配置）・`増すかな`・`副担任`・`装着`・`筆記`・`合わせて`・`下妻`（`しもつま`／`しもづま` 両対応）・`超えている`・`中敷き`・`西松屋`・`撥水`・`具合` と関連語群、単漢字 `撥`（熟語内単漢字カバー率100%維持）、さらに `アカチャンホンポ`・`バースデイ`・`ジーユー`・`ニトリ`・`ダイソー`・`セリア`・`カインズ`・`コメリ`・`ジョイフル本田`・`ウエルシア`・`カワチ薬品`・`ベイシア`・`とりせん`・`カスミ` 等の主要チェーン店と不足日常動詞を収録しました。
* **バージョン統一**
  * `versionCode = 31` / `versionName = "31.0.0"`、`MainActivity` 表示 `v31`、`KEY_PRESET_SEEDED = "preset_seeded_v31"`、アーティファクト名 `CustomFlickIME-v31-debug-apk` に統一しました。
