---
name: craft
description: 'Use when starting a non-trivial make or remake (a feature, a tool, a sound, a picture, a voice, a rule set, a piece of writing, a research approach) and unsure which stage comes next or how much process the job deserves. 作る仕事の入口: 新しく作る、作り直す、どの段から始めるか迷う、段取りを知りたい、作る時のワークフロー。Entry point to the craft-* stages: workflow, process, staging, what to do next.'
license: MIT
compatibility: Plain text instructions; any agent that can read files. Sub-agents, if available, are optional (see craft/references/harnesses.md).
metadata:
  family: craft
  language: ja (body), en+ja (triggers)
---

# 作る時の段（入口）

作る仕事は、段に分けると迷わない。この頁は順と戻り方だけを示す。中身は各段のスキルに在る。

## 段の順

| 段 | スキル | いつ |
|---|---|---|
| 1 本物を集める | craft-benchmark | 始める前。壁に当たった時 |
| 2 根を割る | craft-why-why | 足りない物の理由が言えない時 |
| 3 空きを見つける | craft-swot | 何に賭けるかを決める前 |
| 4 決める | craft-design | 作り方を一つに決める時 |
| 5 作る | craft-build | 手を動かす時 |
| 6 確かめる | craft-verify | 決めた事が効いたかを見る時 |
| 7 出す、受け取る（review） | craft-review | 人に出す前。役や仲間から戻った時 |
| ― 詰まった | craft-stuck | どの段でも |

## 戻る

段は一方通行ではない。

- 改善が目や耳に届かなくなったら、benchmark となぜなぜへ戻る。部品を磨き続けない。天井は、たいてい磨いている部品の外に在る。
- 確かめで賭けが外れたら、design へ戻る。外れは次の賭けの材料。
- 同じ所を二度戻ったら、stuck を開く。三度めを同じ形で回さない。

## 大きさに合わせる

段は道具で、儀式ではない。小さな仕事に全部をかけると、目的より段取りが前に出る。

| 仕事 | 使う段 |
|---|---|
| 数行の直し、場所の分かった不具合 | build、verify |
| 部品を一つ足す、決まった形の物を一つ作る | benchmark（本物を集め直さず、前の調べと決めを引くだけ）、design、build、verify |
| 新しい物、作り直し、二度戻った物 | 全部 |

## この一揃いの外

- 役（サブエージェント）の組み方、渡し方、帳面は、別の手引き（役を組む一揃い。あれば）に任せる。この一揃いは、渡す文の中身（何を調べ、何を決め、何で確かめるか）を決める。役を立てられない道具では、同じ内容を自分で順に行う。道具ごとの読み替えは [references/harnesses.md](references/harnesses.md)。
- コードの不具合の原因探しに、デバッグの手引きがあればそれも使える。なぜなぜは、出来の足りなさ（それらしくない、効かない）にも使う。
- 案を広げる会話、長い計画の紙、完了を言う前の確かめの手引きがあれば、それも使える。craft の段は、その中で何を調べ、何に賭け、何で確かめるかを決める。

## この一揃いの言葉

| 言葉 | 意味 |
|---|---|
| 役、役を立てる | サブエージェント（別の文脈で動く手伝い）を一人立てて、仕事を渡す事。立てられなければ自分でやる |
| 渡す文 | 役に渡す依頼の文。目的、見る場所、触らない所、止める条件、出来たと言える条件 |
| 新しい目（の役） | 前の経緯を何も知らない役。結論ではなく、実物と差分だけを渡して読ませる |
| 一皿 | 一つに決めた設計や答え。選択肢の一覧ではない |
| 冷めた皿 | 置きかえると決めた古い作り。直しを重ねても、置きかえる時に書き直しになる |
| 焦げた仕事 | 進まない、要らなくなった、結果を誰も読まない仕事 |
| 機械と作業場を空ける | 走っている処理を止め、使っていない作業用の枝やフォルダを片づける事 |
| 門 | 確かめの仕掛け（試験、検査の台本、触ってはいけない層の印） |
| 賭け | 変える前に書く、何が、どの向きに、どれくらい変わるかの予言。外れ得る形で書く |
| 天井 | その道を一番うまくやった時に届く高さ |
| 写し | 本物から測った値を、自分の作りに流して作った物。天井を測る道具 |
| 名刺 | 見れば誰でも元が分かる型（手本の特徴的な部分） |
| 依頼主 | 出来を最後に裁く人。自分の物を作る時は自分 |
