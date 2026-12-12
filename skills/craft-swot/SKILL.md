---
name: craft-swot
description: 'Use after gathering references and before deciding WHAT to make or where to stand (not how to build it), when a plan feels like "a slightly better version of what already exists", or when asked for SWOT, strengths and weaknesses, differentiation, positioning, or where the open space is. 強み弱み、勝ち筋、立ち位置、差別化、空いている所、何に賭けるかを決める時。'
license: MIT
compatibility: Plain text instructions; any agent that can read files. Sub-agents, if available, are optional (see references/harnesses.md in the craft skill folder).
metadata:
  family: craft
  language: ja (body), en+ja (triggers)
---

# SWOT: 空いている所を見つけ、一つに賭ける

ベンチマークで並べた物の上で、自分の物の位置を見る。目当ては表を埋める事ではない。まだ誰も届いていない所を見つけて、一つの賭けにする。

## 前に要る物

craft-benchmark の表。無いなら先にそちら。頭の中の世間で書くと、表は誰でも書ける言葉で埋まる。

## 四つの升

| | 内（自分の物、自分たち） | 外（世の中、先に居る物、道具） |
|---|---|---|
| 良い | **強み** 自分にしか無い物 | **機会** 新しい道具、変わった欲、空いた所 |
| 悪い | **弱み** 届かない所、天井 | **脅威** 先に居る物、すぐ追いつかれる事、権利と壁 |

書き方:

- 一行ごとに証拠を付ける（benchmark の行、測った数、資料）。無ければ **[読み]**。
- 強みは「少し上」ではなく、作りの違いで書く。作り方、材料、置き場所、持っている道具。「品質が高い」は強みの言葉ではない。
- 作り手どうしの違いも入れる。人と AI のように、出来る事が重ならない組は、それ自体が強み。互いに見えない所を相手の証拠で埋められる。
- 弱みは隠さない。天井の測り（craft-verify）を使う。

## 空いている所を探す

1. benchmark で効いた成分から、軸を二つ取る。
2. 並べた本物を、その上に置く。空いた升を見る。
3. 空いている訳を問う。
   - 誰も欲しがらないから空いている → 捨てる。
   - まだ届かないから空いている → 候補。
   - 届く道具が最近できた → 機会と重なる。
4. 強み × 機会 が重なる所が、賭けの候補。
5. 弱み × 脅威 が重なる所は、避けるか、先に手当てする。

軸は一組で終わらせない。二、三組を試すと、一組では見えない空きが出る。

## 一つの賭けにする

結論は一文:

> 〜に賭ける。なぜなら〜（強みと機会）。外れたら〜で分かる。

- 候補を並べたら、選ぶ。捨てた候補には理由を一行ずつ。一覧で終わると、決める仕事が人に戻る。
- 外れの印を先に書く。この賭けは「何を作るか」の賭け。どう作るかの賭けは craft-design が書き、craft-verify が受ける。
- 賭けは戻せる形で始める（試しの枝、小さな版）。

例: 「手描きの線を、写真をなぞらずに一から引く道に賭ける。本物を測る道具と、形を自分で組める事が強み。外れたら、並べて見た人が手で引いた線と機械の線を見分けられる事で分かる。」

## よくある外れ

| 外れ | 直し |
|---|---|
| benchmark 無しで書く | 先に本物を並べる |
| 四つの升を埋めて終わる | 一文の賭けまで書く |
| 強みを形容詞で書く | 作りの違いで書く |
| 空きを見つけて、訳を問わない | 欲しがられていないから空いている事がある |
| 賭けを三つ並べて選ばない | 選び、捨てた訳を書く |
