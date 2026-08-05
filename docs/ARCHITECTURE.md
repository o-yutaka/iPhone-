# System Architecture

## 0. Architecture principle

```text
Architecture serves decisions.
Decisions serve truth.
Truth serves reality.
Nothing serves architecture.
```

本システムでは、モデル出力より現実の会話・正式資料・人間確認を上位に置く。

## 1. End-to-end flow

```text
User Goal / Arrival Context
        ↓
Intake & Consent
        ↓
Root Diagnostic Engine
        ↓
Learner Knowledge Graph
        ↓
Daily Mission Compiler
        ↓
Conversation Episode Runtime
        ↓
Meaning Candidate Arena
        ↓
Reality / Safety Judge
        ↓
Personalized Explanation Arena
        ↓
Typed Response + Voice Practice
        ↓
Transfer / Retention Verification
        ↓
Learning Ledger
        ↓
Next Mission + Human Review Gate
```

## 2. Layered architecture

### Layer 0: Official Reality

唯一の現実入力。

- 実際の会話
- ユーザーが提供した資料
- 会社の正式文書
- 地域・公共機関の一次資料
- 人間レビュアーの裁定
- 実際に取った行動と結果

### Layer 1: Intake and Consent

保持する情報:

- 母語・併用言語
- 渡航先、渡航日、目的
- 職種、会社、学校
- 日本語歴、自己申告
- 音声利用・家族共有・会社資料利用への同意

同意は用途別に分離し、後から撤回可能にする。

### Layer 2: Observation Adapter

入力を共通形式へ正規化する。

- テキスト
- 音声
- 画像・スクリーンショット
- PDF・業務資料
- 会話履歴
- 非言語ラベル

### Layer 3: Conversation State

一文だけを評価せず、会話状態を保持する。

```text
current_topic
open_question
previous_turns
speaker_roles
speaker_goals
location
relationship
urgency
regional_context
company_context
```

### Layer 4: Sound and Prosody State

- 音素・モーラ
- 無声化、促音、長音
- 単語アクセント
- アクセント句
- 文末上昇・下降
- 強調
- 音量
- 発話速度
- 間
- 語尾の伸ばし
- 感情候補

音響特徴だけで意味を断定しない。会話文脈と統合する。

### Layer 5: Meaning Candidate Graph

同一表現へ複数の意味候補を持つ。

例: `大丈夫です`

- 問題ない
- できる
- 許可する
- 不要である
- 心配しなくてよい
- 本当は困っているが隠している

各候補に根拠、反証、確信度、期待行動を持たせる。

### Layer 6: Speech Act and Force Compiler

発話の機能を判定する。

- OFFER
- REQUEST
- PERMISSION
- CONCERN
- ABILITY_CHECK
- INSTRUCTION
- WARNING
- AGREEMENT
- DECLINE
- REPAIR

さらに命令・依頼・提案・希望の実質的な強さを推定する。

### Layer 7: Context Resolver

以下を統合して候補を絞る。

- 直前の発話
- 会話目的
- 人間関係
- 声・間・身振り
- 地域
- 会社文化
- 時刻・期限
- 次に可能な行動

### Layer 8: Expected Action Simulator

候補意味ごとに次の行動を予測する。

```text
meaning_candidate
→ expected_action
→ likely_response_from_other_party
→ consequence
→ misunderstanding_risk
```

### Layer 9: Ambiguity and Safety Gate

```text
high confidence + low consequence
→ 自然な返答候補

medium confidence
→ 推定 + 短い確認

low confidence or high consequence
→ 断定せず明確な聞き返し
```

高リスク領域ではしきい値を厳しくする。

### Layer 10: Learner Mind Model

知識を一つのスコアへ潰さず、依存グラフとして保持する。

```text
concept
├─ recognition
├─ native_language_explanation
├─ structure
├─ nuance
├─ guided_output
├─ free_output
├─ transfer
├─ retention
├─ self_confidence
└─ evidence_count
```

### Layer 11: Root Cause Diagnostic

誤答から直接教材を決めない。

```text
observed_error
→ possible_causes
→ minimal_disambiguation_questions
→ causal diagnosis
→ prerequisite node
→ repair lesson
```

### Layer 12: Explanation Arena

複数の説明生成器を競わせる。

- 母語構造
- 文法構造
- 時系列
- 比較対照
- 誤解世界線
- 実務場面
- 地域表現
- 音声・非言語

Judge は過去の理解改善率、現在の負荷、誤解原因で選ぶ。

### Layer 13: Mission Compiler

ユーザーの期限、目的、弱点、昨日の続きから3〜5分のミッションを生成する。

ミッションは以下を含む。

- 現実場面
- 到達目的
- 会話履歴
- 文字入力課題
- 音声課題
- 一段ずつのヒント
- 次行動
- 別場面転用

### Layer 14: Regional Language Layer

標準日本語を上書きしない。

```text
Canonical Standard Japanese
        ↓
Regional Comprehension Mapping
        ↓
Regional Production Permission
        ↓
Situation Suitability
```

関西弁は語彙だけでなく、音、テンポ、省略、距離感、冗談、柔らかさまで扱う。

### Layer 15: Company Context Compiler

会社資料を以下へ変換する。

- 固有語
- 略語
- 業務フロー
- 頻出指示
- 禁止事項
- 報告方法
- 緊急時表現
- 役割関係
- 期限表現
- ロールプレイ

全項目に provenance を付ける。

```text
OFFICIAL_COMPANY_SOURCE
HUMAN_CONFIRMED
GENERAL_INDUSTRY_PATTERN
INFERRED_FROM_EPISODES
UNVERIFIED
```

### Layer 16: Voice Runtime

```text
resolved_meaning
→ prosody_plan
→ voice_model
→ acoustic_validation
→ context_validation
→ confidence_gate
→ playback or human_review
```

声質クローンと意味から話し方を決める機能を分離する。

### Layer 17: Human Verification

AIが迷った音声・意味・自然さだけを人間へ送る。

人間裁定は一回限りの添削ではなく、匿名化されたGold Episodeへ変換する。

### Layer 18: Learning Ledger

不変ログとして保存する。

- 問題
- 回答
- 誤答原因
- 説明方式
- 理解改善
- 転用結果
- 遅延再試験
- モデル・プロンプト・データ版
- 人間確認

### Layer 19: Evaluation and Evolution

- 学習成果
- 誤判定率
- 過信率
- 聞き返し成功率
- 現実場面での自己解決率
- 日次継続率
- 説明方式ごとの改善量

30件ごとにメタ監査し、重大変化時は Mode を再判定する。

## 3. Service boundaries

```text
apps/web-pwa
services/intake
services/diagnostic
services/conversation-runtime
services/meaning-resolver
services/learner-model
services/mission-compiler
services/company-compiler
services/voice-runtime
services/human-review
services/learning-ledger
packages/contracts
packages/language-packs
packages/regional-packs
packages/company-packs
packages/evaluation
```

初期実装では分散サービス化せず、モジュール境界として保持する。利用量と責任境界が明確になるまでモノリスでよい。

## 4. Provider abstraction

LLM、音声認識、TTS、翻訳、埋め込みは交換可能にする。

各Providerは共通契約を実装し、以下を返す。

- output
- confidence
- model_id
- provider
- latency
- cost
- safety flags
- raw evidence reference

一社依存を避けるが、抽象化のためだけの抽象化は行わない。

## 5. Source-of-truth order

```text
Human-approved gold data
> official company/public source
> verified user episode
> reviewed linguistic source
> model inference
```

下位情報が上位情報を無断で上書きしてはならない。
