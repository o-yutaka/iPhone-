# Japanese Meaning Model

## 1. Thesis

日本語の意味は、単語・文法だけでは決まらない。

```text
utterance
+ previous discourse
+ speaker goal
+ relationship
+ prosody
+ pause
+ gesture
+ region
+ company convention
+ expected next action
= contextual meaning
```

したがって、教師データの最小単位は孤立文ではなく `ConversationEpisode` とする。

## 2. Meaning dimensions

各発話を次の軸で保持する。

- `literal_meaning`: 辞書的意味
- `natural_native_meaning`: 母語として自然な意味
- `syntax`: 文構造
- `connective_role`: 原因、逆接、条件、順序、限定など
- `ellipsis`: 省略された主語・目的語・時点
- `speech_act`: 依頼、拒否、許可、心配、指示など
- `intent`: 話者が実現したいこと
- `force`: 実質的な強さ
- `register`: 丁寧度、上下関係、距離
- `emotion`: 遠慮、怒り、親しさ、迷い
- `prosody`: 高低、終端、速度、間、強調
- `nonverbal`: 表情、視線、身振り
- `regional_variant`: 地域差
- `company_variant`: 会社固有意味
- `expected_action`: 次に求められる行動
- `consequence`: 誤解した場合の結果
- `safe_clarification`: 安全な聞き返し

## 3. Context-sensitive expressions

### 3.1 大丈夫

#### Offer decline

```text
店員: 袋はいりますか？
客: 大丈夫です。🖐️
```

- speech act: `DECLINE_OFFER`
- real meaning: 袋はいりません
- evidence: 提供への返答、手のひら、柔らかい下降
- expected action: 袋なしで会計
- clearer output: `袋はいりません。`

#### Ability acceptance

```text
上司: 一人でできますか？
本人: 大丈夫です。🙆
```

- speech act: `ABILITY_CONFIRMATION`
- real meaning: できます
- expected action: 一人で作業開始

#### Permission

```text
本人: ここに置いても大丈夫ですか？
相手: 大丈夫ですよ。
```

- speech act: `PERMISSION_GRANTED`
- real meaning: 置いてよい

#### Surface reassurance with possible hidden difficulty

```text
同僚: しんどくない？
本人: ……大丈夫です。
```

- literal: 問題ない
- alternate meaning: 無理している可能性
- evidence: 長い間、弱い声、視線
- rule: 本心を断定せず確認候補を出す

### 3.2 いいです / いいよ

```text
これ使っていい？ → いいよ = 許可
もう一個いりますか？ → いいです = 不要
手伝おうか？ → いや、いいよ = 辞退
今日中にできる？ → いいよ = 引受
```

前発話が `PERMISSION`, `OFFER`, `HELP_OFFER`, `REQUEST` のどれかを先に判定する。

### 3.3 ちょっと

候補:

- 少量・短時間
- 呼びかけ
- 柔らかい拒否
- 不満・注意の前置き
- 難しい／できないの省略
- 緊急ではないが確認してほしい

```text
今日はちょっと…
```

文法上未完でも、会話上は拒否として完結する場合がある。

### 3.4 一応 / なるべく / できたら / 手が空いたら

辞書的な任意性と、職場での実質的な指示を分離する。

```text
一応、今日中に見といて。
```

- surface: 念のため
- likely workplace force: 今日中の確認を求める
- unresolved: 完了報告が必要か、時刻はいつか
- safe reply: `今日の何時までに確認すればよいですか？`

## 4. Connective and structure teaching

接続詞・助詞・補助表現を母語に戻し、関係構造として教える。

### Example: ので

```text
電車が遅れているので、10分ほど遅れます。
```

```text
原因: 電車が遅れている
connector: ので = 原因を柔らかく接続
結果: 10分ほど遅れる
implicit speaker: 私
social action: 遅刻報告
missing practical element: 謝罪、到着予定
```

学習者は以下を行う。

1. 母語で因果を説明
2. `から` との違いを比較
3. 別場面で文を作成
4. 上司向けの完成報告へ修正

### Priority structures

- ので / から: 原因
- けど / が / しかし: 逆接・緩和
- のに: 予想との不一致
- なら / たら / れば / と: 条件
- まで / までに: 終点・期限
- だけ / しか: 限定
- ても: 許容・逆条件
- ておく: 事前準備
- てしまう: 完了、遺憾、不可逆
- ように / ために: 目的
- ことになっている: 規則・決定
- わけではない: 部分否定

## 5. Prosody model

### Required acoustic units

- モーラ長
- 長音・促音・撥音
- 無声化
- 単語アクセント核
- アクセント句境界
- 文末上昇・下降
- フォーカス強調
- 速度
- 音量
- 発話前後の間
- 語尾の伸長

### Interpretation rules

- 音響特徴単独で意図を断定しない
- 語尾上昇は質問だけでなく、迷い・反応待ちも候補
- 小声は不安、遠慮、体調、距離の全候補を残す
- 長い間は理解不足、拒否困難、感情調整を候補化
- 言葉と非言語が矛盾する時は確信度を下げる

## 6. One-variable contrast dataset

同じ表現で一要素だけ変え、意味の変化を教師データ化する。

```text
same text + different previous turn
same text + different ending pitch
same text + different gesture
same text + different relationship
same text + different location
same text + different company rule
```

学習課題:

- 意味は何か
- 根拠は何か
- 次に何をするか
- 誤解を防ぐ言い換え
- 確信できない場合の聞き返し

## 7. Mastery evidence

各概念に以下を保存する。

```json
{
  "recognition": 0.0,
  "native_explanation": 0.0,
  "structure": 0.0,
  "nuance": 0.0,
  "guided_output": 0.0,
  "free_output": 0.0,
  "context_transfer": 0.0,
  "delayed_retention": 0.0,
  "self_confidence": 0.0,
  "calibration_gap": 0.0
}
```

過信が大きい概念は優先再試験する。

## 8. Data quality tiers

- `GOLD_HUMAN_VERIFIED`: 文脈・音声・意味・行動が人間確認済み
- `VERIFIED_SOURCE`: 正式資料やレビュー済み言語資料に基づく
- `OBSERVED_REAL_EPISODE`: 現実例だが意味裁定が未完
- `MODEL_SYNTHETIC`: AI生成、検証待ち
- `REJECTED`: 誤り・不自然・根拠不足

教師データとして配布・再利用する対象は、原則 `GOLD_HUMAN_VERIFIED` と `VERIFIED_SOURCE` に限定する。

## 9. Completion definition

本システムが教えるのは「言葉の意味」ではない。

> 今この人が、なぜこのタイミングで、この声と関係性でその言葉を使い、こちらへ何を期待しているのかを読み、必要なら確認して行動できる力。
