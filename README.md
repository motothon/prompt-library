# 依頼文と修正依頼のテンプレート

## 目的

このリポジトリは、AI実装への依頼文と修正依頼のテンプレートの正本です。
AI実装エージェントへ送る依頼文と修正依頼は、ここにあるスキルに沿って書いてください。

## 収録一覧

収録は次の12件です。

- `.claude/skills/prompt-task-request/SKILL.md` は、クラウドのAI実装エージェントへの依頼文を書くとき、人の数行の方針を依頼文に広げるとき、送る前に依頼文を自己点検するときに使います。
- `.claude/skills/prompt-fix-request/SKILL.md` は、プルリクエストへのレビューと検証の指摘を、AI実装エージェントへの1回の修正依頼にまとめるときに使います。
- `.claude/skills/prompt-task-contract-and-split/SKILL.md` は、1つの機能を複数のプルリクエストに分けて AI 実装エージェントに頼むとき、依頼文に入れるタスク間の契約・分割の順番・統合の完了条件を書くときに使います。
- `.claude/skills/prompt-agents-md/SKILL.md` は、リポジトリの AGENTS.md を新規作成または更新するよう AI 実装エージェントに頼むとき、prompt-task-request の骨組みに足す完了条件・節の一覧・よくある抜けを書くときに使います。
- `.claude/skills/prompt-feature-state-transition/SKILL.md` は、ワークフローやチケットの状態を変えるAPIをAI実装エージェントに頼むとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-crud-api/SKILL.md` は、REST の基本 API（登録・一覧・詳細）をAI実装エージェントに頼むとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-auth-oidc/SKILL.md` は、既存アプリに OIDC ログイン、BFF セッション、API 認可、画面のロール対応を追加するとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-db-migration/SKILL.md` は、Flyway 等のマイグレーションと DB 制約を AI 実装エージェントに頼むとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-openapi-codegen/SKILL.md` は、OpenAPI 仕様を正として backend と frontend の両側をコード生成するとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-web-ui/SKILL.md` は、一覧・絞り込み・ページング・登録・詳細・操作を含む Web 画面を AI 実装エージェントに頼むとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-dev-compose/SKILL.md` は、DB や認証サーバーなど開発用の外部サービスを compose で1コマンド起動する設定を AI 実装エージェントに頼むとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。
- `.claude/skills/prompt-feature-verification-and-checks/SKILL.md` は、リポジトリ用の検証スキル作成や再発する指摘の機械チェック（末尾改行・lint・未使用検出など）追加を AI 実装エージェントに頼むとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使います。

## 変更のしかた

変更はすべてプルリクエストで行ってください。`main` に直接 push しないでください。

## 書かないもの

このリポジトリは公開リポジトリです。公開リポジトリなので、特定のリポジトリ名、秘密情報、業務上の機密は特に書かないでください。
