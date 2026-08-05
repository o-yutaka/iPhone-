# Multilingual and Regional Design

## 1. Goal

同じ日本語教材を各国語へ直訳するのではなく、**母語ごとの構造・文化・誤解傾向から、日本語の意味へ橋を架ける**。

## 2. Language Pack

各母語は `LanguagePack` として分離する。

```text
language identity
writing system
phonology contrast
word order contrast
grammar contrast
politeness contrast
implicit subject handling
common transfer errors
natural native explanation templates
cultural scenario notes
review status
```

### Required pack fields

- BCP-47 locale
- 表記体系、ふりがな・ローマ字支援方針
- 日本語にない音、日本語から区別しにくい音
- 語順対応
- 助詞・接続詞の対応方法
- 時制・相・敬語・主語省略の差
- 直訳すると危険な表現
- 母語での自然な説明
- ネイティブレビュアーと版

## 3. Native-language bridge

一つの文を最低4種類に分ける。

1. 日本語原文
2. 形を保った逐語対応
3. 母語として自然な訳
4. 日本語の構造・意図説明

例:

```text
日本語: 電車が遅れているので、10分ほど遅れます。
逐語: train / delayed / because / about 10 minutes / be late
自然訳: 母語として自然な遅刻報告
構造: 原因 → 柔らかい接続 → 結果 → 暗黙の話者
```

直訳と自然訳の差そのものを教材にする。

## 4. Country rollout

### Phase 1

- インドネシア語
- 大阪・兵庫
- 飲食、ホテル、小売

### Phase 2

- ベトナム語
- タガログ語・英語
- ミャンマー語

### Phase 3

- タイ語
- ネパール語
- 中国語
- 韓国語

展開順は市場規模だけでなく、母語監修者、決済、現地販売経路、渡航導線、サポート可能性で決める。

## 5. Regional Pack architecture

```text
Standard Japanese Canon
        ↓
Regional Listening Mapping
        ↓
Regional Pragmatic Mapping
        ↓
Regional Production Policy
        ↓
Situation Gate
```

### Canon rule

- 標準語: 公的・正式な正本
- 地域語: 理解用、関係形成用、場面別発話用
- 会社語: 会社資料と実例に基づく局所層

地域語が標準語の文法説明や正式文面を上書きしてはならない。

## 6. Kansai Pack

関西弁を単語置換にしない。

### Dimensions

- 語彙: あかん、ほんま、ほかす、ちゃう
- 活用: けえへん、こーへん、せえへん
- 文末: や、ねん、やろ、で、わ
- 音: 高低、母音、子音、速度
- リズム: 標準語とのテンポ差
- 省略: 目的語・助詞・動詞の短縮
- 距離感: 親しさ、柔らかさ、強さ
- 冗談・ツッコミ: 文字通りでない機能
- 商売会話: 店員・客の自然なやり取り
- 職場: 上司・同僚・現場ごとの差

### Example mapping

```text
ちゃちゃっと片付けといて
```

- canonical: 短時間で片付けておいてください
- literal risk: 雑にしてよい、と誤解する可能性
- likely intent: 速く、手際よく終える
- unresolved: 優先順位、締切、完了報告
- safe question: `何時までに終わらせればよいですか？`

```text
それ、先にいっといて
```

候補:

- 行っておいて
- 言っておいて
- 実施しておいて

音だけでなく、対象物、前会話、場所、次の作業から判断する。

### Production policy

```text
面接・役所・契約・顧客対応
→ 標準語優先

同僚・友人・地域生活
→ 理解を先に、軽い発話を段階解放

冗談・強い地域表現
→ 関係性と誤解リスクを通過後に解放
```

初期比率は `理解100 : 発話30` を目安にする。

## 7. Cross-language validation

各教材は次を通す。

- 母語ネイティブが自然に理解できる
- 日本語の構造を壊していない
- 逐語訳と自然訳が明確に分離
- 文化説明が固定観念になっていない
- 同じ日本語表現の複数意味を保持
- 母語からの誤転用例を含む
- 逆翻訳で意味・意図・強さを再現できる

## 8. Pack versioning

```text
language_pack_version
regional_pack_version
reviewer_id
reviewed_at
source_refs
known_limitations
breaking_changes
```

学習履歴には利用したPack版を必ず記録し、後から説明や採点の変更を追跡できるようにする。

## 9. Unsupported worldlines

- 一つの英語説明を全言語へ機械翻訳
- 国籍だけで性格や文化を決めつける
- 関西弁を笑い・珍語として扱う
- 初心者へ無条件で方言を発話させる
- ネイティブ未確認の母語説明をGold扱いする
- 地域差を固定ルールとして断定する
