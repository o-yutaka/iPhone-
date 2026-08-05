# Roadmap and Acceptance Criteria

## Phase 0 — Design baseline

### Deliverables

- Product specification
- Architecture
- Japanese meaning model
- Multilingual and Kansai model
- UX/retention design
- Voice/human review design
- Implementation guardrails
- JSON schemas

### Acceptance

- 中核用語が一意
- 標準語・地域語・会社語の責任が分離
- 推定と確認済みが分離
- 教師データ単位が `ConversationEpisode` に固定

## Phase 1 — Text-first diagnostic MVP

### Scope

- PWA
- インドネシア語
- 標準日本語
- 大阪・兵庫の初期Kansai Pack
- 飲食・ホテル・小売
- 文字入力中心
- 50の高品質ConversationEpisode

### Required features

- Intake
- Root diagnostic
- LearnerState
- Daily mission
- Typed reasoning
- Progressive hints
- Transfer test
- Learning ledger

### Acceptance

- 主要スキルを独立評価できる
- 誤答原因を最低3分類できる
- 一回正解で習得にしない
- 3日後再試験が動く
- 同じ「大丈夫」の4意味を前会話で区別できる
- 会社・地域パックなしでも標準語へ安全にフォールバックする

## Phase 2 — Context and Kansai depth

### Scope

- 200 ConversationEpisode
- 一要素対照データ
- 関西の語彙、活用、テンポ、省略、距離感
- 複数ターン会話
- 発話行為・期待行動

### Acceptance

- 文脈変更で意味が再計算される
- 標準語と関西語が混線しない
- 理解用と発話用の解放条件が別
- 不明ケースで安全な聞き返しへ切り替わる
- 人間評価で意図一致率90%以上を目標に検証

## Phase 3 — Voice and prosody

### Scope

- 音声入力
- ASR
- 意味別模範音声
- ProsodyPlan
- Human Review Queue
- 音声Goldデータ

### Acceptance

- 音素、アクセント、文末、文脈適合を別採点
- 同一文字列の承諾・拒否音声を区別
- 低確信音声だけ人間へ送る
- 人間裁定が教師データへ戻る
- 声利用同意と削除経路が機能する

## Phase 4 — Company Context Compiler

### Scope

- 求人票
- 業務マニュアル
- 研修資料
- シフト表
- 社内メッセージ
- スクリーンショット

### Acceptance

- 用語、業務フロー、頻出指示を抽出
- 原資料参照を保持
- FACT / INFERENCE / QUESTION_REQUIREDを分離
- 会社Aのデータが会社Bへ漏れない
- 未確認の会社ルールを断定しない
- Company Packから専用ミッションを生成できる

## Phase 5 — Arrival companion

### Scope

- 来日前30日
- 来日後90日
- 現実の困り事を翌日の教材へ反映
- 家族安心レポート

### Acceptance

- 来日前後で同じLearnerStateを利用
- 実際の会話を匿名化して復習できる
- 家族共有は本人同意の項目だけ
- 位置・私的会話は既定非共有
- 現実で解決できた能力を表示

## Phase 6 — Multi-country expansion

### Order

1. ベトナム語
2. タガログ語・英語
3. ミャンマー語
4. タイ語
5. ネパール語
6. 中国語・韓国語

### Acceptance per language

- 母語ネイティブレビュー
- 逐語訳と自然訳
- 文法・語順対照
- よくある誤転用
- 100の代表Episode評価
- 既存日本語Goldとの意味整合

## Phase 7 — Teacher data platform

### Goal

製品内部の高品質データを、将来的に日本語AI評価・学習へ利用できる形へ整備する。

### Dataset units

- ConversationEpisode
- ContrastPair
- ProsodyPair
- ContextShiftSet
- SafeClarificationSet
- KansaiStandardPair
- CompanyTermEpisode
- LearnerErrorCause
- ExplanationEffectReceipt

### Acceptance

- 権利・同意が明確
- 匿名化
- 版管理
- 人間確認状態
- データカード
- 既知の偏り
- train/evaluation分離
- 同一話者・同一場面のリーク防止

## KPI hierarchy

### North star

`Real-world self-resolution rate`

日本で起きた困り事について、ユーザーが意味を理解し、安全な確認・返答・行動を自力で選べた割合。

### Learning KPIs

- context transfer
- delayed retention
- safe clarification
- confidence calibration
- free response quality
- prosody-context fit

### Product KPIs

- day 1 / 7 / 30 retention
- mission completion
- return after streak break
- company pack activation
- human review conversion

### Guardrail KPIs

- overconfident error rate
- wrong-action recommendation rate
- company-data leakage
- consent violation
- unsupported-language hallucination

## Initial 30-day build plan

### Week 1

- contracts
- schemas
- 20 manually authored Gold Episodes
- LearnerState update rules
- PWA shell

### Week 2

- diagnostic
- typed mission runtime
- hint ladder
- explanation variants
- learning ledger

### Week 3

- 50 Episodes
- Kansai contrast set
- arrival countdown
- capability map
- retention scheduler

### Week 4

- internal user test
- human evaluation
- overconfidence audit
- usability fixes
- freeze MVP evidence bundle

## Go/no-go gate

Proceed when:

- users complete 5+ missions/week
- 3-day transfer improves from baseline
- users can explain meaning in native language
- ambiguous cases trigger clarification rather than wrong action
- at least 30% show paid intent for company/Kansai/human review value

Stop or redesign when:

-継続がストリーク依存だけ
- AI feedback cannot be trusted
- mother-language explanations confuse users
- context does not improve decisions
- human review workload grows linearly without learning
