---
name: novel-init
description: Use when starting a brand-new novel project in this ai-writing repository — before the first chapter can be drafted, projects/<name>/ needs to be scaffolded with characters.yaml, plot.md, and one chapter file per planned chapter so /novel-write can generate output.
---

# novel-init

## Overview

`ai-writing` リポジトリで新しい小説プロジェクトを立ち上げる手順。`projects/<name>/` に置くファイルを利用者に聞きながら作り、`/novel-write` で全章を生成できる状態にするまでを扱う。既存プロジェクトへの章追加・再生成はこのスキルの対象外（`/novel-write` を直接使う）。

## Steps

1. **利用者に聞く**
   すでに分かっている項目は聞き直さない。欠けている項目を、まとめて 1 回で聞く。**推測で埋めない。**

   | 項目 | 使いみち |
   |------|----------|
   | フォルダ名 | `projects/<name>/` |
   | 題名 | `plot.md` |
   | 主人公（名前と一人称） | `plot.md`・`characters.yaml` |
   | 視点（例: 主人公の一人称、三人称で主人公に寄り添う） | `plot.md` |
   | あらすじと、主人公以外の登場人物 | `plot.md`・`characters.yaml` |
   | テーマ（この作品で描きたいこと。1〜2 文） | `plot.md` |
   | 章数と、各章の題名・主な出来事・登場人物 | `plot.md`・章ファイル |

   利用者が「任せる」と答えた項目は、案を示して了承を得てから使う。決まっていない項目は「（未定）」と書いておき、手順 6 で伝える。

2. **ディレクトリを作る**
   `projects/<name>/` が既にあれば、中身を上書きせず、別の名前にするかを利用者に確認する。
   ```bash
   mkdir -p projects/<name>/chapters
   ```

3. **`characters.yaml` を作る**（省略可、ただし精度のため強く推奨）
   登場人物名をトップレベルキーにし、属性は自由記述（`年齢`・`職業`・`性格`・`一人称`・`口調`・`外見` など）。属性名・内容はそのまま執筆時の設定として使われる。`一人称` は「私」「わたし」などの表記まで決める（章ごとに表記が揺れるのを防ぐため）。

4. **`plot.md` を作る**（省略可、ただし精度のため強く推奨）
   基本情報（題名・主人公・視点）・あらすじ・テーマ・章構成を書く。章構成は `### 第N章：タイトル` の形式で、**章の数だけ**書く。

5. **章ファイルを章の数だけ作る**
   `plot.md` の章構成の 1 章につき 1 つ、`chapters/chapter<N>.md` を作る。YAML Front Matter（`chapter`, `characters`）+ 本文（場面・出来事・情景・感情の指示）。`plot.md` を省略したときは、手順 1 で聞いた章数と各章の内容をもとに作る。`characters` に列挙する名前は `characters.yaml` のキーと**完全一致**させる。
   人物が嘘をつく、または勘違いしたまま話すと利用者から聞いていれば、その文のすぐ後ろに `（嘘: 本当のこと。明かす章）` `（勘違い: 本当のこと。明かす章）` と書き添える。明かす章が無ければ省く。明かす章があれば、その章の章ファイルにも、明かす場面の指示を書く。嘘かどうかを推測で決めない。

6. **過不足を確かめ、利用者に渡す**
   章構成の章（`plot.md` を省略したときは、手順 1 で聞いた章）と章ファイルが 1 対 1 で揃っているかを確かめる。作ったファイルの一覧と、「（未定）」のまま残した項目を報告し、生成の前に書き足してもらう。

7. **草案を生成する**
   「（未定）」が無くなり、利用者が望んだら実行する。
   ```
   /novel-write --project <name>
   ```
   `--file` を省略すると全章を生成する。1 章だけ生成する場合は `--file chapter1.md` を付ける。出力は `projects/<name>/output/<YYYYMMDD-HHMMSS>/chapter_<n>.txt`（実行ごとに日時フォルダが自動作成される。`.gitignore` 対象）。

## Templates

`characters.yaml`:
```yaml
キャラクター名:
  年齢: 28
  職業: ...
  性格: ...
  一人称: 私
  口調: ...
  外見: ...
```

`plot.md`:
```markdown
# 作品タイトル ― 作品全体のプロット

## 基本情報
- 題名: 作品タイトル
- 主人公: キャラクター名A
- 視点: 三人称。キャラクター名Aに寄り添い、他の人物の内心は書かない

## あらすじ
...

## テーマ
...

## 章構成

### 第1章：タイトル
...

### 第2章：タイトル
...
```

`chapters/chapter<N>.md`（章の数だけ作る）:
```markdown
---
chapter: 1
characters:
  - キャラクター名A
  - キャラクター名B
---

【第1章：タイトル】

場面・出来事・情景・感情の流れを記述する。
- 箇条書きで演出上の指示を追加してもよい
- キャラクター名Bは、昨夜は家にいたと言う（嘘: 港にいた。第3章で明かす）
```

## Common Mistakes

| 症状 | 原因 |
|------|------|
| キャラクターの口調・性格が草案に反映されない | `chapter*.md` の `characters` リストの名前が `characters.yaml` のキーと不一致（全角/半角スペースの混入、敬称の有無などの表記揺れも含む） |
| 草案の精度が低い | `plot.md`/`characters.yaml` を省略している。省略可だが、省略時はその旨とトレードオフをユーザーに伝える |
| 途中の章までしか生成されない | `plot.md` に章を書いただけで、章ファイルを作っていない。生成されるのは `chapters/` にファイルがある章だけ |
| 出力が見つからない | `output/` は自動作成・`.gitignore` 対象。生成コマンド実行後に確認する |

## Quick Reference

| 対象 | パス |
|------|------|
| プロジェクトルート | `projects/<name>/` |
| キャラクター設定 | `projects/<name>/characters.yaml` |
| 全体プロット | `projects/<name>/plot.md` |
| 章ファイル | `projects/<name>/chapters/<file>.md` |
| 出力 | `projects/<name>/output/<YYYYMMDD-HHMMSS>/chapter_<n>.txt` |
