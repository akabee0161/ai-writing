# ai-writing プロジェクト概要

Claude Code の skill を使用した小説の章草案生成ツール。

- 動作仕様（引数・パス規則・執筆ルール）の正典は各 `SKILL.md`
- `README.md`（英語版は `README.en.md`）は紹介と最短の使い方。`docs/usage.md` は人間向けの利用手順（何を用意し、どう実行するか）。詳細はスキルを参照させる
- このファイルには上記と重複する内容を書かない

## スキル

- `.claude/skills/novel-write/SKILL.md` — 既存プロジェクトの章草案を生成する
- `.claude/skills/novel-init/SKILL.md` — 新しいプロジェクトを立ち上げる（`projects/<name>/` の雛形作成）

どちらもこのリポジトリ内スコープのスキル。スキルの動作を変更したい場合（執筆指示・出力フォーマットなど）は該当ファイルを編集する。

## 変更時のルール

- 引数・ファイル形式・出力先など利用者の操作に関わる仕様を変えたら、該当する SKILL.md と `docs/usage.md` を同じコミットで更新する（紹介や最短の使い方も変わるなら、`README.md` と `README.en.md` も直す）
- `projects/` 配下はサンプルの `novel_A` のみ Git 管理対象（`output/` は novel_A も含め管理対象外）。サンプル以外のプロジェクトをコミットしない
