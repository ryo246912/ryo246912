---
root: true
targets:
  - claudecode
  - codexcli
description: "プロフィール README を編集するときのルール"
globs:
  - "**/*"
---

# プロフィール README の作業ルール

`README.md` は GitHub のプロフィールに表示されます。

`CLAUDE.md` と `AGENTS.md` は `.rulesync/rules/CLAUDE.md` から `rulesync generate` で生成します。生成ファイルは直接編集しません。

## 構成

- 短くする。ハイライト、原則・こだわりの節、構成図は、依頼がなければ入れない
- 使っているものは主要なものに絞り、今使っていないツールは載せない

## アイコン

- ロゴが入った正方形のアイコンを、48px にそろえて分類ごとに並べる。ターミナルのアプリは Terminal の分類に入れる
- 画像生成サービスに頼らず、アイコンを `assets/icons/` に置く。アイコン集にあるロゴは SVG を使う。取得元は `LelouchFR/skill-icons`（MIT、ライセンス文は `assets/icons/LICENSE`）
- アイコン集にないロゴだけは公式の画像（PNG など）を使い、他のアイコンと同じ濃色の角丸正方形にする
- 取り込む SVG は `<script` を含まないことを確かめ、改行は LF にする
- 使わなくなったアイコンのファイルは削除する

## 確認

- 画像が表示されることを実際に確かめる。外部の画像サービスは、エラーや空の画像になっていないかを確かめる
