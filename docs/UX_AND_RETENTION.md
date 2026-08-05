# UX and Daily Retention

## 1. UX thesis

毎日開かせる理由を、ポイントやキャラクターだけに置かない。

> 自分の未来に必要な能力が、毎日一つずつ完成していく感覚を主報酬にする。

## 2. Design target

- iPhone Safari最優先のPWA
- 片手操作
- 3〜5分で一つ完了
- 文字入力中心、音声は必要時に追加
- AI感の強い装飾や過剰な動きを避ける
- 人が細部まで考えた静かな商用品質
- 低読解力でも迷わない階層
- 母語と日本語を混線させない

## 3. Home screen

```text
大阪へ行くまで 43日
初出勤まで 51日

今日の3分
「大丈夫」の意味を会話から見抜く

昨日できるようになったこと
✓ 店員の提案を断る
✓ 上司へ期限を確認する

今日できるようになること
→ 同じ言葉の承諾と拒否を区別する

[今日の日本を始める]
```

表示するのは抽象的なXPより、現実の能力。

## 4. Daily mission structure

### Step 1: Scene

- 場所
- 相手
- 今日の目的
- 所要時間

### Step 2: Conversation

直前までの流れを保持する。必要に応じて音声、表情、身振りを提示する。

### Step 3: Typed reasoning

本人に文字を打たせる。

- 相手は何を聞いているか
- この言葉は何を意味するか
- 何を根拠に判断したか
- 次に何をするか
- より明確な返答

### Step 4: Progressive hint

答えを即表示せず、誤答原因に合うヒントを一段だけ出す。

```text
店員は何かを提供していますか？
それとも許可を求めていますか？
```

### Step 5: Layer reveal

一度に長文を見せない。

```text
表面の意味
→ 文の構造
→ 会話の目的
→ 声と身振り
→ 本当の意味
→ 次の行動
→ 誤解した場合
```

### Step 6: Transfer

条件を一つだけ変えた別場面を出す。

### Step 7: Capability reward

```text
今日からできること:
提供を断る「大丈夫」と、能力を示す「大丈夫」を区別できる。
```

## 5. Input difficulty ladder

### Level 0: Meaning selection

選択肢で概念を確認する。

### Level 1: Reordering

文の部品を正しい順へ並べる。

### Level 2: Partial typing

接続詞・助詞・語尾を入力する。

### Level 3: Intent-to-sentence

母語または状況から日本語を作る。

### Level 4: Register switch

友人、上司、顧客向けを書き分ける。

### Level 5: Ambiguity reasoning

意味、根拠、次行動、不明点を書く。

### Level 6: Regional/company reality

関西語、省略、会社固有語を会話全体から判断する。

### Level 7: Multi-party discourse

複数人、話題変更、離れた前提情報を追跡する。

### Level 8: Free execution

本人が自然な返答、確認、報告を自由入力する。

難易度は難語だけでなく、手掛かりの少なさ、会話長、曖昧性、登場人物、音声速度、地域差で調整する。

## 6. Motivation system

### Future countdown

- 渡航日
- 初出勤日
- 面接日
- 学校開始日

### Real-world capability map

```text
交通
生活
仕事
人間関係
契約・お金
健康・緊急
地域理解
会社理解
```

### Narrative continuity

昨日のミッションが今日へ続き、明日の予告が残る。

### Soft streak

連続記録は補助。途切れても罰しない。

```text
戻ってきました。
前回の大事なところだけ30秒で思い出します。
```

### Personal relevance

本人の会社、地域、実際に困った会話を翌日へ反映する。

### Family purpose

本人が希望した場合のみ、家族のために達成したい生活能力を目標へ接続する。罪悪感を煽らない。

## 7. Failure language

禁止:

- 初級に戻ります
- 全然分かっていません
- 連続記録を失いました
- あなたの日本語は悪い

推奨:

```text
単語の意味は合っています。
前の会話とのつながりだけ補修します。
```

```text
この意味を完全にするため、必要な土台を一つ追加します。
```

## 8. Adaptive lesson selection

ミッション選択は以下を統合する。

- 現実で必要になる期限
- 弱点の因果重要度
- 忘却予測
- 本人の集中可能時間
- 最近の成功・失敗
- 説明方式の適合
- 同じ形式の連続回避
- 感情的負荷

## 9. Daily loop

```text
open
→ future relevance
→ 30-second recall
→ one focused mission
→ typed reasoning
→ targeted repair
→ transfer test
→ capability unlocked
→ tomorrow continuation
```

## 10. UI states

### Confidence display

AIの判断を以下で表示する。

- 確認済み
- 有力
- 可能性あり
- 判断材料不足

### Source display

会社語では以下を区別する。

- 会社資料で確認済み
- 人間確認済み
- 業界で一般的
- 会話から推定
- 未確認

### Accessibility

- 母語表示切替
- ふりがな段階表示
- 音声速度変更
- 前の会話へ即戻る
- 色だけに意味を依存しない
- 重要操作を画面下部へ置く

## 11. Metrics

継続率だけでなく以下を測る。

- 3分ミッション完了率
- 自由入力率
- ヒント後の理解改善
- 3日後・14日後保持
- 別場面転用率
- 安全な聞き返し生成率
- 現実で自己解決できた報告
- 過信減少
- 不安の自己評価変化

## 12. Rejected patterns

- XP・ガチャだけで継続を作る
- 長いAIチャット画面をホームにする
- 毎日バラバラの問題を出す
- 不正解直後に長文解説を出す
- 初心者へ自由会話だけを要求する
- アニメ風キャラクターへ依存する
- 通知で不安や罪悪感を煽る
