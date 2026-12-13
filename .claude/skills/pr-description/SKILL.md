---
name: pr-description
description: 現在のブランチの差分から PR のタイトルと本文を作る。「PR の説明を書いて」「PR 本文作って」などで使う。
---

# PR 本文の作成

## 手順
1. `git diff main...HEAD` と `git log main..HEAD` で変更内容を確認する。
2. template.md の書式に当てはめる。
3. 動作確認の方法がわからない場合は推測せず「要確認」と書く。

## 注意
- push と PR の作成はユーザーの指示があるまで行わない（本文の作成まで）。
