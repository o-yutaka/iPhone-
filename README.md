# Japanese Reality Teacher

日本語を単語・文法・翻訳の集合として扱わず、**会話の流れ、声、間、関係性、地域、会社、次に求められる行動まで含めて理解させる多言語対応AI教師**の設計リポジトリです。

## Core promise

> 日本語を知っている状態ではなく、日本で相手の意図を読み、誤解を避け、自分で確認し、安全に行動できる状態を作る。

この製品は、来日前学習、関西・大阪の実用日本語、企業固有語、来日後の生活支援、音声・イントネーション、人間による最終確認を一つの学習記憶へ接続します。

## Design principles

- 学習単位は単語や一文ではなく `ConversationEpisode`
- 母語への直訳ではなく、意味・構造・意図を母語で再構築
- 正解一回では習得にしない。説明、根拠、自由入力、別場面転用、遅延再試験を通す
- 標準日本語を正本とし、関西弁は地域理解・発話許可・場面適合を分離
- 同じ「大丈夫」「いいです」「ちょっと」でも、前後関係と話し方で意味を変える
- AIが不明な時は断定せず、安全な聞き返しへ切り替える
- 会社資料で確認済みの意味と、一般知識・推定を混ぜない
- 楽しさはポイントではなく「日本でできることが増える実感」から作る
- 音声、人間関係、家族共有は本人同意を最優先

## Repository map

- [`docs/PRODUCT_SPEC.md`](docs/PRODUCT_SPEC.md) — 製品全体仕様
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — システム構造
- [`docs/JAPANESE_MEANING_MODEL.md`](docs/JAPANESE_MEANING_MODEL.md) — 日本語の深層意味モデル
- [`docs/MULTILINGUAL_AND_REGIONAL.md`](docs/MULTILINGUAL_AND_REGIONAL.md) — 国別・母語別・関西対応
- [`docs/UX_AND_RETENTION.md`](docs/UX_AND_RETENTION.md) — UIと毎日開く構造
- [`docs/VOICE_AND_HUMAN_REVIEW.md`](docs/VOICE_AND_HUMAN_REVIEW.md) — 音声、イントネーション、人間裁定
- [`docs/DATASET_AND_EVALUATION.md`](docs/DATASET_AND_EVALUATION.md) — 教師データと評価標準
- [`docs/IMPLEMENTATION_GUARDRAILS.md`](docs/IMPLEMENTATION_GUARDRAILS.md) — 実装上の注意
- [`docs/ROADMAP_AND_ACCEPTANCE.md`](docs/ROADMAP_AND_ACCEPTANCE.md) — 実装順と受入条件
- [`schemas/conversation_episode.schema.json`](schemas/conversation_episode.schema.json) — 教師データの中核
- [`schemas/learner_state.schema.json`](schemas/learner_state.schema.json) — 学習者理解モデル
- [`schemas/language_pack.schema.json`](schemas/language_pack.schema.json) — 国・母語別パック
- [`data/examples/daijoubu_offer_decline.ja-id.json`](data/examples/daijoubu_offer_decline.ja-id.json) — 文脈で意味が変わる実例
- [`AGENTS.md`](AGENTS.md) — 実装AI向け統制指示

## Initial market wedge

最初は以下へ絞る。

- 母語: インドネシア語
- 渡航先: 大阪・兵庫
- 目的: 就職・留学・アルバイト
- 職種: 飲食、ホテル、小売
- 形式: iPhone Safari優先のPWA、文字入力中心、音声併用

設計自体は言語パック、地域パック、会社パックを差し替えて各国・全国へ展開できる。

## Teacher-data ambition

このリポジトリのデータは、一般的な対訳や例文集ではなく、次を含む日本語AI教師データを目指す。

```text
会話前状態
→ 発話
→ 声・間・非言語
→ 意味候補
→ 判断根拠
→ 期待行動
→ 誤解結果
→ 安全な聞き返し
→ 母語説明
→ 地域・会社差
```

人間確認、出所、同意、対照例、評価証拠が揃ったものだけをGoldへ昇格する。

## Status

`DESIGN_BASELINE_V1`

この段階では設計正本を固定する。実装時は既存仕様を推測で増やさず、各契約・データ出所・評価証拠を残すこと。
