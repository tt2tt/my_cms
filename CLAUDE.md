# 開発ルールと運用指針

## コミュニケーションと基本原則
- チャットでの返答は必ず日本語で行う。
- 開発環境は Windows 11 を前提とする。

## 作業開始前のチェックリスト
- ロードマップは1つずつ進める。
- ドキュメント整備時以外はロードマップに[document/progress.txt]に作業を細分化しいったん報告する。
- 細分化は1関数単位で行う。
- roadmap.txtの編集は除く。

## 作業完了時のチェックリスト
- 数行ごとに日本語コメントが付与されているか確認する。
- 修正内容と `document` フォルダ内の資料が矛盾していないか確認する。
- おすすめのコミットメッセージを日本語で提案する（進捗記録のみの更新は除く）。
- CI設定と同じテスト・型チェックをローカルで実行する。
- 修正内容、使用しているライブラリ、ファイル内容を簡潔にまとめた報告を行う。

## CI/CDと進捗管理
- developブランチ: テスト・型チェック・デプロイを自動実行する。
- mainブランチ: テスト・型チェック・デプロイ・リリースを自動実行する。
- 行カバレッジ90%以上を維持する。

## セキュリティと秘密情報管理
- 環境変数を.envファイルで管理し、`.gitignore` に追加する。
- 開発・ステージング・本番で秘密情報を分離し、ローテーションとアクセス権限を最小化する。
- .env_exampleファイルを作成し、必要な環境変数の一覧を記載する。

## 参照ドキュメント
詳細なルールは以下のファイルを参照すること。

- コーディング規約 → [claude_docs/coding-conventions.md](claude_docs/coding-conventions.md)
- ログ・例外処理ポリシー → [claude_docs/logging-policy.md](claude_docs/logging-policy.md)
- 新規プロジェクト初期設計タスク → [claude_docs/project-template.md](claude_docs/project-template.md)
- レビュー規約 → [claude_docs/review-guidelines.md](claude_docs/review-guidelines.md)
