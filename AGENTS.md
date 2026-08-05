# AGENTS.md

## Mission

このリポジトリを、外国人が日本語の表面だけでなく、会話の流れ・声・関係性・地域・会社・次行動まで理解できる「Japanese Reality Teacher」へ実装する。

## Priority

```text
USER_OUTCOME
> REALITY
> EVIDENCE
> EXISTING_CONTRACT
> PRIVACY_AND_SAFETY
> REVERSIBILITY
> MINIMAL_DIFF
> SPEED
```

Architecture serves decisions. Decisions serve truth. Truth serves reality. Nothing serves architecture.

## Before changing code

1. READMEとdocs全体を読む
2. 対象schema・caller・testを確認
3. 存在しない仕様、API、ファイルを推測で作らない
4. 変更の責任境界を明示
5. 受入条件を先に固定
6. 最小差分で実装

## Core contracts

以下を二重定義しない。

- ConversationEpisode
- MeaningCandidate
- LearnerState
- LanguagePack
- RegionalPack
- CompanyPack
- ProsodyPlan
- Mission
- EvaluationReceipt
- HumanReviewReceipt

## Product truths

- 学習単位はConversationEpisode
- 意味は文脈条件付き
- 標準日本語が正本
- 関西弁は理解層・発話層・場面Gateを分離
- 会社語は出所を必須にする
- 一回正解では習得にしない
- 不明な時は断定より安全な聞き返し
- 母語説明は直訳ではなく構造対応
- UI報酬は実生活でできること
- 音声は声質と意味プロソディを分離
- 人間確認をGoldデータへ戻す

## Required evidence labels

```text
IMPLEMENTED
STATIC_VERIFIED
AUTOMATED_TESTED
HUMAN_VERIFIED
REAL_USER_VALIDATED
PRODUCTION_READY
```

上位状態を下位証拠だけで主張しない。

## Data provenance

全出力に可能な限り以下を保持する。

```text
source_type
source_id
source_version
model_id
prompt_version
confidence
reviewer_id
created_at
```

`MODEL_SYNTHETIC` を `GOLD_HUMAN_VERIFIED` と混ぜない。

## Safety

- 医療、法律、在留資格、労働条件、危険作業は語学説明と実務判断を分離
- 会社資料にないルールを生成しない
- 音声、家族共有、会社文書は用途別同意
- 会社・ユーザー間のデータを分離
- 低確信または高影響では確認へ倒す

## UI

- iPhone Safari最優先
- モバイルファースト
- 3〜5分ミッション
- 文字入力中心
- 長いAIチャット画面へ逃げない
- AI感の強い装飾、過剰アニメーション、情報過多を避ける
- 階層、余白、タップ領域、戻りやすさを商用品質にする
- 母語、日本語、解説、根拠を視覚的に分離する

## Tests required for each semantic change

- 通常例
- 反対意味例
- 前発話だけ変えた例
- 関係性だけ変えた例
- 地域差
- 低確信・聞き返し
- 会社Pack分離
- LearnerState更新
- 遅延再試験

## Validation log

重要判断は次のJSON形で記録する。

```json
{
  "decision_id": "",
  "objective": "",
  "candidates": [],
  "selected": "",
  "rejected_worldlines": [],
  "self_negation": "",
  "evidence": [],
  "risk": 0.0,
  "confidence": 0.0,
  "tests": [],
  "status": ""
}
```

30件ごとにメタ監査し、過信、誤意味、母語差、関西差、説明効果に重大変化があればModeを再判定する。

## Completion report

```text
SUMMARY
CHANGED_FILES
CONTRACT_CHANGES
TESTS_RUN
HUMAN_VERIFICATION
KNOWN_LIMITATIONS
RISKS
NEXT_HIGHEST_VALUE_STEP
```

長いコード全文を報告へ貼らず、実ファイルと証拠を示す。
