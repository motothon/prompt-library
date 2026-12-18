---
name: "prompt-feature-openapi-codegen"
description: "OpenAPI 先行とコード生成の依頼文の書き方：OpenAPI 仕様を正として backend と frontend の両側をコード生成するとき、prompt-task-request の骨組みに機能ごとの完了条件・契約・よくある抜けを足すときに使う。"
---
# OpenAPI 先行とコード生成の依頼文

依頼文の骨組み、完了条件の書き方、自己点検は prompt-task-request に従う。ここには、OpenAPI を単一の正としてコード生成する作業に固有の**差分**（完了条件の型、契約に入れる項目、よくある抜け）だけを書く。
どのリポジトリでも使える形にしてある。リポジトリ固有の事実は、そのリポジトリの AGENTS.md を読ませる。

## いつ使う

- REST API の契約を OpenAPI（YAML または JSON）に書き、backend と frontend の型・クライアントをそこから生成するとき。
- 手書きの DTO とフロントの型定義がずれるのを防ぎ、仕様変更を1か所で両側に反映したいとき。
- CI で仕様と生成物の差分（drift）を検知したいとき。

## 骨組みへの足し方

prompt-task-request の骨組みの各節に、次を足す。

| 骨組みの節 | 足すもの |
|---|---|
| 完了条件 | 下の「完了条件の型」から、当てはまるものを項目ごとに具体的に書く |
| タスク間の契約（1タスクなら「前提の事実」か本文の契約） | 下の「契約に入れる項目」 |
| 範囲外 | 仕様にないエンドポイントの実装、生成物の手編集の恒久化、などこのタスクで許さないもの |

### 契約に入れる項目

- **仕様ファイルの正**：OpenAPI ファイルのパス（例：`openapi/api.yaml`）。API の形の正は**このファイルだけ**とし、重複する手書きの型定義を増やさない。
- **backend の生成**：ツール名（例：OpenAPI Generator、`openapi-generator-cli`）、ジェネレータ名、出力ディレクトリ、入力パス。生成したソースをリポジトリにコミットするか、ビルドのたびに生成するかを決める。
- **frontend の生成**：ツール名（例：openapi-typescript、Orval）、出力先、入力パス。コミットするかビルド時生成かを backend と揃える方針を書く。
- **生成物の編集禁止**：生成ディレクトリ内のファイルは**手で直さない**。変更は OpenAPI に書き、再生成する。どうしてもフックが必要なら、生成対象外の薄いラッパー層に書く。
- **再生成コマンド**：backend 用・frontend 用をそれぞれ1コマンドで書く（例：`./gradlew openApiGenerate`、`npm run openapi:generate`）。
- **差分検査（drift check）コマンド**：CI とローカルで同じコマンドを使い、仕様から再生成した結果とコミット済み生成物（または生成結果のハッシュ）を比べ、差分があれば非ゼロ終了するコマンドを書く。検査前に必要なら依存インストールをそのコマンドまたはドキュメント化された1段階に含め、**検査コマンド単体の手順**を完了条件に書く。
- **`nullable` と `required`**：JSON でキーは常に存在し値だけ `null` にするのか、キー自体を省略可にするのかを operation／schema ごとに決め、OpenAPI の `required` と `nullable`（または OpenAPI 3.1 の `type` 配列）をそれに合わせる。フロントの生成型（`| null` と optional `?`）が意図と一致することを書く。
- **エラー応答の共通スキーマ**：例：RFC 9457 の ProblemDetail を `#/components/schemas/ProblemDetail` に定義し、4xx／5xx で `$ref` する。生成されるエラー型を backend／frontend で共有する。

### 完了条件の型

- **生成とビルド**：契約どおりのコマンドで backend と frontend の両方を生成し、それぞれのビルド・型チェック（例：compile、`tsc --noEmit`）が通ること。
- **CI の drift 検査**：差分検査コマンドが CI で実行され、仕様と生成物が一致しているときは成功、一致しないときは失敗すること。
- **検査コマンド自体の確認**：**わざと生成物を1行だけ手で変えた一時コピー**（または作業ツリーのコピー）に対して、**CI と同じ**差分検査コマンドを実行し、**失敗することを確認**する。確認後は作業ツリーを元に戻し、手編集の差分をコミットに残さない。別の `diff` コマンドで代用して検査コマンドの不備を見逃さない。
- **手編集差分の禁止**：`git diff` 上、生成対象ディレクトリに OpenAPI 再生成では説明できない手編集の差分がないこと。
- **仕様変更時の同期**：OpenAPI を変えた PR では、**同じ PR 内**で backend と frontend の再生成（と必要なら実装の追従）をまとめて直し、片側だけ更新して型ずれを残さないこと。
- **既存チェック**：リポジトリの既存テスト・lint が通ること。

### よくある抜け

- **検査のすり替え**：検証で CI と同じ drift 検査コマンドを呼ばず、手元の `git diff` だけで合格にする。→ 完了条件に「CI と同一コマンドで、改ざんコピーが失敗する」ことを書く。
- **存在確認の固定名依存**：生成物の確認を特定クラス名・ファイル名（例：`DefaultApi.ts`）の有無だけにし、OpenAPI の tag 変更でパスが変わると検知できない。→ 検査は drift コマンドに任せ、個別ファイル名の存在チェックだけにしない、と書く。
- **`nullable` と `required` のずれ**：値が `null` になりうる項目を `required` に含め忘れ、フロントが「キー省略」と「キーあり null」を同じ型で扱う。→ 契約で「常にキーがあり null 可」などを書き、生成型をテストまたは型チェックで確かめる。
- **不要な依存の残骸**：以前の手書き用プラグインや、生成設定と矛盾する依存が pom／package.json に残る。→ 範囲外または完了条件で、使わない生成ステップを削除する。
- **検査の暗黙前提**：drift 検査が、文書に書いていない事前ビルドや `npm ci` 済みにだけ動く。→ 検査手順を README または契約に1本化し、クリーン環境でも再現できるように書く。

## チェックリスト

- [ ] OpenAPI ファイルのパスを正として、backend／frontend のツールと出力先を書いたか。
- [ ] 生成物をコミットするかビルド時生成か、手で直さないルールを書いたか。
- [ ] 再生成コマンドと、CI と同じ drift 検査コマンドを書いたか。
- [ ] `nullable` と `required` の方針と、ProblemDetail 等の共通エラースキーマを書いたか。
- [ ] 両側生成後にビルド・型チェックが通る、と書いたか。
- [ ] CI で drift 検査が走り、差分で落ちる、と書いたか。
- [ ] 改ざんコピーに対して CI と同じ検査コマンドが失敗することを確認させたか。
- [ ] 仕様変更は同一 PR で両側の生成物を揃える、と書いたか。
- [ ] 検査コマンドが単体手順で再現できる（暗黙の事前ビルドに依存しない）、と書いたか。
- [ ] prompt-task-request の自己点検チェックリストも通したか。

## 例

**人が書いた方針（数行）**
> `openapi/api.yaml` を正にして、Spring のサーバー stub と React の API クライアントを生成したい。CI で仕様と生成物がずれたら落としてほしい。

**AI（リード）が足した差分の要点**
- 契約：正は `openapi/api.yaml`。backend は OpenAPI Generator `spring` → `backend/build/generated/`、frontend は openapi-typescript → `frontend/src/api/generated/`。生成物はコミットする。再生成は `./gradlew openApiGenerate` と `npm run openapi:generate`。drift は `npm run openapi:check`（内部で再生成して `git diff --exit-code`）。`description` は required で nullable true（キー必須・値は null 可）と明記。エラーは `#/components/schemas/ProblemDetail`。
- 完了条件：両コマンドで生成し backend の testCompile と frontend の `tsc` が通る。`openapi:check` が CI で実行される。検証として `generated` 内の1ファイルに空行を足したコピーで `openapi:check` が非ゼロ終了することを確認し、元に戻す。OpenAPI を変えた PR では yaml と両生成物の diff が同じ PR にある。
- よくある抜け：`DefaultApi` の存在だけ見ない。手の `diff` で drift コマンドの成否を代替しない。

## 更新履歴

- 2026-12-18 初版。
