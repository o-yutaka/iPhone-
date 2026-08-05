# Dataset and Evaluation Standard

## 1. Objective

学習アプリ用コンテンツに留めず、日本語理解AIの教師・評価データとして再利用できる品質を目指す。

対象は単なる対訳コーパスではない。**文脈によって意味が変わる日本語、抑揚・間・非言語、地域差、会社差、期待行動まで記録する。**

## 2. Dataset families

### ConversationEpisode

会話前状態から結果までを含む基本単位。

### ContrastPair

文字列を固定し、前発話・声・身振り・関係性など一要素だけ変更した対照ペア。

### ContextShiftSet

同じ発話を複数の場所、関係、目的へ置き、意味変化を評価する集合。

### ProsodyPair

同一テキスト・異なる意図の人間確認済み音声。

### SafeClarificationSet

曖昧または高リスクな場面で、断定せず確認できるかを評価する。

### KansaiStandardPair

標準語、関西での実際の表現、聞き取り上の変化、使用可能場面を接続する。

### CompanyTermEpisode

会社固有語を原資料、業務フロー、実際の期待行動へ結び付ける。

### LearnerErrorCause

誤答表面ではなく原因仮説、識別質問、修復結果を保存する。

### ExplanationEffectReceipt

どの説明方法が、どの学習者特性・概念で理解改善を生んだかを保存する。

## 3. Annotation layers

### Text

- 正規表記
- 実際の口語表記
- 読み
- モーラ分割
- 形態素
- 文構造
- 接続関係
- 省略要素

### Discourse

- 話題
- 未解決質問
- 発話行為
- 話者目的
- 依頼・命令の強さ
- 直前発話への応答関係

### Pragmatics

- 表面意味
- 実質意味候補
- 遠慮、含意、皮肉、婉曲
- 人間関係
- 場面適合
- 期待行動
- 誤解結果

### Audio

- 音素・モーラ
- アクセント核
- アクセント句
- 文末高低
- 速度
- 間
- 音量
- 強調
- 音質・収録条件

### Nonverbal

- 表情
- 視線
- うなずき
- 手のひら
- 身体距離

非言語が利用できないデータでは `NOT_OBSERVED` とし、推測で埋めない。

### Regional and organizational

- 標準語正本
- 地域
- 世代・場面上の制限
- 会社・職種
- 正式資料由来か実例由来か

## 4. Annotation workflow

```text
source acquisition
→ rights/consent check
→ primary annotation
→ independent second annotation
→ disagreement record
→ adjudication
→ contrast generation
→ automated consistency checks
→ gold freeze
```

一人の判断だけでGoldへ昇格しない。初期段階で単独レビュアーしかいない場合は `PROVISIONAL_HUMAN_VERIFIED` として正式Goldと分ける。

## 5. Disagreement is data

日本語の意味が一意でない場合、無理に単一ラベルへ潰さない。

保存するもの:

- 意味候補
- 各レビュアーの判断
- 判断根拠
- 地域・世代差
- 追加文脈があれば確定できるか
- 安全な確認方法

## 6. Quality score

各Episodeを以下で評価する。

```text
context completeness
annotation completeness
source reliability
review independence
meaning agreement
prosody agreement
expected-action agreement
rights clarity
contrast coverage
```

総合スコアだけでなく各軸を公開する。

## 7. Split policy

教師・評価データの漏洩を防ぐ。

- 同一会話の変形をtrain/testへ分割しない
- 同一話者の近似音声を跨がせない
- 同一会社の固有語を未知会社評価へ漏らさない
- ContrastPairは同じsplitへ置く
- 地域、母語、職種ごとにheld-out setを持つ

## 8. Evaluation suites

### Meaning resolution

- top-1 meaning
- candidate recall
- calibration
- abstention quality

### Context tracking

- 前発話参照
- 話題復帰
- 複数話者
- 省略補完

### Pragmatic action

- expected action accuracy
- safe clarification quality
- wrong-action severity

### Prosody

- intelligibility
- mora accuracy
- pitch/accent
- intent-prosody fit
- contrast separability

### Multilingual explanation

- naturalness
- structural fidelity
- learner comprehension gain
- back-translation preservation

### Regional

- Kansai comprehension
- standard/Kansai separation
- production suitability
- stereotype avoidance

### Company

- source fidelity
- provenance correctness
- cross-tenant leakage
- unsupported policy abstention

## 9. Minimum viable gold set

MVP開始前に最低50件。

- 大丈夫: 8
- いいです / いいよ: 6
- ちょっと: 6
- 一応 / なるべく / できたら: 8
- まで / までに: 4
- ので / から: 4
- 関西の省略・活用: 8
- 職場の曖昧指示: 6

各セットに標準語、関西理解、母語説明、誤解世界線、安全な返答を含める。

## 10. Data card requirements

データ公開・外部提供時は必ず記載する。

- 目的
- 収集方法
- 同意・権利
- 対象地域・母語・職種
- レビュアー構成
- ラベル定義
- 既知の偏り
- 不適切な用途
- 版履歴
- 削除・訂正方針

## 11. Teacher-data promotion gate

以下をすべて満たすまで学習用Goldへ昇格しない。

- 文脈が十分
- 意味候補が網羅
- 期待行動が評価済み
- 母語説明がネイティブ確認済み
- 音声利用時は抑揚と意図が確認済み
- 出所と権利が明確
- 反例・対照例が存在
- 高リスク誤用が記録済み
- schema validation PASS
- 独立レビューまたは暫定ラベル
