---
name: rails-feature
description: Rails の新しい機能（モデル・コントローラー・ビュー・テスト）を追加する。「〇〇機能を作って」「〇〇の CRUD を追加して」「〇〇モデルを作りたい」などで使う。
---

# Rails 機能追加

## 手順
1. 現在のブランチを確認する。main なら作業を止め、ブランチ名をユーザーに相談する。
2. 要件から、モデル名・カラム・関連・画面（一覧/詳細/作成/編集/削除）を箇条書きで整理し、ユーザーに確認する。
3. `bin/rails generate` でモデル・マイグレーションを作り、`bin/rails db:migrate` を実行する。
4. コントローラーとルーティングを追加する（`resources` を基本にする）。
5. ビューは erb で作る。動きが必要な場合は Stimulus コントローラーを `app/javascript/controllers/` に追加する。
6. モデルテストとコントローラーテストを `test/` に追加する。
7. 最後に checklist.md を確認し、`bin/rails test` と `bin/rubocop` を実行する。

## 注意
- Gemfile・Ruby/Rails のバージョン・config/ の環境設定は変更しない。
- 新しい gem が必要そうなら追加せず、ユーザーに提案だけする。
- コミットはユーザーの指示があるまで行わない。
