# Voice, Prosody, and Human Review

## 1. Goal

音声を「文字の読み上げ」として扱わず、**解決済みの意味・場面・関係性から話し方を設計する**。

```text
conversation context
→ resolved meaning
→ prosody plan
→ voice generation
→ acoustic validation
→ contextual validation
→ confidence gate
→ playback / human review
```

## 2. Two-layer voice architecture

### Voice identity

声質、基本速度、発音傾向、息遣いなどを再現する。

### Meaning-to-prosody compiler

- 承諾
- 拒否
- 許可
- 安心
- 心配
- 遠慮
- 強調
- 上司向け
- 同僚向け
- 顧客向け
- 標準語
- 関西文脈

同じ文字列でも意図ごとに抑揚・間・速度を変える。

## 3. Recording plan

一人の声を教材正本に使う場合、普通の文章を長時間読むだけでは足りない。

### A. Neutral canonical Japanese

- 明瞭な標準日本語
- 日常語、接続詞、助詞、数字、日時、固有名詞
- 会社・生活の頻出文

### B. Meaning contrast set

同じ表現を異なる文脈と意図で収録する。

- 大丈夫
- いいです / いいよ
- 結構です
- ちょっと
- 一応
- なるべく
- できたら
- そうですね
- 考えておきます
- また今度

### C. Kansai context set

- 自然な大阪のテンポ
- 標準語との対照
- 聞き取り用の速い会話
- 友人、同僚、店員、上司
- 冗談・ツッコミ・柔らかい拒否

### D. Repair set

AI生成で失敗した表現だけを追加収録する。

## 4. Recording metadata

各音声に必ず付ける。

```text
text
previous_turns
intended_meaning
speech_act
relationship
location
region
emotion
pitch contour
ending movement
speed
pause before/after
emphasis
gesture hint
expected action
human approval
```

音声だけを保存し、意味ラベルを後付けする運用は禁止する。

## 5. Human review product

### Review target

- 音が聞き取れるか
- 別語へ誤認されないか
- モーラ、長音、促音
- 標準語アクセント
- 関西での自然さ
- 文末イントネーション
- 間、速度、強さ
- 文脈上の意図
- 相手が期待する次行動との整合

### Review request contract

ユーザー音声だけでは判定しない。

```text
直前の会話
本人が伝えたい意味
相手
場所
地域
重要度
実際に取る予定の行動
```

をセットで送る。

### Review output

```text
intelligibility
pronunciation
prosody fit
context fit
naturalness
misunderstanding risk
recommended expression
re-record required
reviewer note
```

## 6. Premium plan boundary

「暇な時に確認」ではなく、サービス契約として件数と回答期限を固定する。

例:

- Human Verified: 月4件、48時間以内
- Human Verified Pro: 月10件、優先確認、再録1回
- One-shot Critical Check: 面接・初出勤・重要連絡

価格は検証対象であり、設計に固定しない。

## 7. Active learning loop

```text
AI generates or evaluates audio
→ automated validators disagree / confidence low
→ human reviews only uncertain cases
→ decision is stored as Gold Episode
→ similar future cases are resolved automatically
→ human workload decreases
```

人間の時間を売るだけでなく、人間の判断を高品質教師データへ変換する。

## 8. Validators

### Acoustic validator

- ASR一致
- 音素・モーラ
- アクセント核
- 文末形
- 速度・間
- ノイズ

### Context validator

- 指定した発話行為に聞こえるか
- 前後の会話と矛盾しないか
- 期待行動と一致するか
- 地域・関係性に適合するか

### Contrast validator

同じ文字列の別意図音声と十分に区別できるか。

## 9. Consent and rights

- 声の収録、クローン、教材利用、外部提供を別同意にする
- 同意撤回と利用停止を可能にする
- 音声モデルID、元データ、派生物を追跡する
- 第三者の声を無断学習しない
- ユーザー音声を既定で共通モデル学習へ使わない
- 人間レビューデータは匿名化し、再利用範囲を明示する

## 10. Quality gate

音声をGold扱いする条件:

- 文脈ラベル完全
- 文字起こし確認済み
- 意図と抑揚の整合
- 地域ラベル妥当
- ノイズ基準通過
- 人間承認
- 反対意味との対照確認

## 11. Rejected patterns

- 声質クローンだけで自然な教師音声とみなす
- ピッチだけを合わせて高得点にする
- 文字列一致だけで発音合格にする
- イントネーションから本心を断定する
- 文脈なしで人間に音声確認させる
- 人間レビューを学習データへ戻さない
