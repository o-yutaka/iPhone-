# Implementation Guardrails

## 1. Non-negotiable rules

- 一文だけを切り出して最終意味を断定しない
- AIの生成文を無検証で教師データへ昇格しない
- 標準語、地域語、会社語を混ぜない
- 正式資料、実例、人間確認、推定を同じ確信度で扱わない
- 一回正解しただけで習得判定しない
- 学習者の母語・国籍から能力や性格を決めつけない
- 医療、法律、労働、安全上の判断を語学AIだけで完結させない
- 音声・家族共有・会社資料を用途横断で再利用しない

## 2. Build order

実装前に契約と評価データを作る。

```text
schema
→ fixtures
→ evaluation cases
→ minimal runtime
→ UI
→ provider integration
→ optimization
```

最初から大規模エージェント群やマイクロサービスへ分割しない。

## 3. Canonical contracts

最低限の契約:

- `ConversationEpisode`
- `MeaningCandidate`
- `ProsodyPlan`
- `LearnerState`
- `LanguagePack`
- `RegionalPack`
- `CompanyPack`
- `Mission`
- `EvaluationReceipt`
- `HumanReviewReceipt`

同じ概念を別モジュールで二重定義しない。

## 4. Provenance

全ての意味、説明、採点に出所を付ける。

```text
source_type
source_id
source_version
model_id
prompt_version
reviewer_id
confidence
created_at
supersedes
```

UI上でも確認済みと推定を区別する。

## 5. Confidence calibration

モデル自身の0〜1をそのまま信用しない。

- Goldデータで校正
- 発話行為別にしきい値を分ける
- 高リスク場面は確認へ倒す
- 複数モデル一致を真実扱いしない
- 過信率を主要KPIにする

## 6. Context integrity

### Required protections

- 会話順序を保持
- 話者を混同しない
- 会社Aの意味を会社Bへ漏らさない
- 地域パックの無断適用を防ぐ
- 古い会話を現在の意図へ誤適用しない
- 前提が変わったらMeaningを再計算

### Context window policy

長い履歴は要約だけに潰さず、意味決定に使った原発話参照を残す。

## 7. Company document compiler

### Ingestion

- ファイル種別、版、日付、所有者を保存
- OCR結果と原画像を紐付ける
- 会社機密を外部モデルへ送る場合は明示同意
- 個人情報を抽出・マスキング

### Extraction

抽出結果を次に分ける。

```text
FACT_FROM_SOURCE
NORMALIZED_TERM
MODEL_INFERENCE
QUESTION_REQUIRED
```

### No hallucinated policy

会社資料にない締切、禁止事項、権限、労働条件を生成しない。

## 8. Multilingual implementation

- UI文字列翻訳と教材説明を分離
- 逐語訳と自然訳を別フィールドにする
- ローマ字は補助であり正本にしない
- 母語レビュー前のパックはBeta表示
- RTL、分かち書き、文字サイズを考慮
- 一つの英語プロンプトを全言語へ流用しない

## 9. Voice implementation

- ASRの文字一致と自然さ判定を分離
- 録音環境差をスコアへ混ぜない
- ピッチ、音素、文脈適合を別評価
- 生成音声の意図ラベルを必須にする
- 人間音声クローンは明示同意・削除経路を持つ
- 外部音声Providerを交換可能にする

## 10. Learner adaptation

### Avoid false personalization

- 自己申告だけで難易度決定しない
- 直近1回の失敗だけで基礎へ戻さない
- 失敗原因を質問で識別する
- 説明方式の効果を測る
- 学習者の疲労と理解不足を区別する

### Mastery update

学習状態はEvidenceに基づき更新する。

```text
correctness
reasoning quality
hint usage
response latency
transfer
retention
confidence calibration
```

## 11. Safety boundaries

### High-risk topics

- 病院・薬
- 労働条件・在留資格
- 契約・借金・送金
- 災害・警察・事故
- 工場・建設・介護の危険作業

これらは「日本語の意味説明」と「実務判断」をUIで分離する。

```text
Language interpretation
Official source
Human/professional confirmation
Emergency action
```

を別表示する。

## 12. Privacy

- 最小収集
- 用途別同意
- 保存期間
- エクスポート
- 削除
- 家族共有の個別ON/OFF
- 会社資料のテナント分離
- 音声と個人識別子の分離
- ログの機密情報マスキング

## 13. Testing requirements

### Unit tests

- schema validation
- speech act mapping
- confidence gates
- pack fallback
- provenance rules

### Contract tests

- Provider交換
- LanguagePack交換
- RegionalPack優先順位
- CompanyPack isolation

### Adversarial cases

- 「大丈夫」の承諾・拒否反転
- 前発話だけ変更
- 声だけ変更
- 身振りだけ変更
- 関西・標準の混同
- 会社A/B用語衝突
- 長い会話の話題復帰
- AIが判断できないケース

### Human evaluation

- 自然さ
- 意図一致
- 母語説明の明瞭さ
- 次行動の妥当性
- 誤解リスク

## 14. Logging format

戦略判断と教材昇格はJSONログを残す。

```json
{
  "decision_id": "...",
  "mode": "...",
  "input_refs": [],
  "candidates": [],
  "selected": "...",
  "self_negation": "...",
  "evidence": [],
  "confidence": 0.0,
  "risk": 0.0,
  "human_review": null,
  "result": null
}
```

30件周期で誤判定、過信、母語差、地域差、説明効果を監査する。

## 15. Completion claims

禁止:

- 実装しただけで理解度が向上したと主張
- 自動テストだけで自然な日本語と主張
- モデル一致だけでGoldと主張
- 未実行の音声評価をPASSと記載

報告は必ず分ける。

```text
IMPLEMENTED
STATIC_VERIFIED
AUTOMATED_TESTED
HUMAN_VERIFIED
REAL_USER_VALIDATED
PRODUCTION_READY
```
