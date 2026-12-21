# Changelog

本プロジェクトの変更履歴です。日付は Asia/Tokyo 基準です。

## [1.4.0] - 2026-12-21
- 既定モデル更新: `gpt-6-astra` から `gpt-6.3-astra` に変更。推論強度・詳しさの既定値はともに `medium` を維持
- 設定サンプル更新: 全3プロファイルを `gpt-6.3-astra` に更新。標準回答は `medium`、詳細分析は `high`、高速回答は `low` の推論強度・詳しさを維持
- 依存更新: `openai` を `7.12.1` から `7.80.0` に更新
- 依存更新: `yaml` を `2.9.0` から `2.9.1` に更新
- 依存更新: `@types/node` を `26.5.0` から `26.6.12` に更新
- 依存更新: `tsx` を `4.23.13` から `4.23.16` に更新
- 依存更新: `typescript` を `7.0.2` から `7.1.2` に更新
- テスト: GPT-6.3 Astra の既定値と全3ツールの回帰テストを更新し、旧モデルの明示指定と専用プロファイルの設定が維持されることを検証
- ドキュメント: 正準仕様、設定例、導入・検証手順を GPT-6.3 Astra に同期し、既存設定からの切り替え方法を明記

## [1.3.0] - 2026-09-09
- 既定モデル更新: `gpt-5.6-sol` から `gpt-6-astra` に変更。推論強度・詳しさの既定値はともに `medium`
- モデル対応: GPT-6 系にも `reasoning.effort` と `text.verbosity` の設定を送信するよう対応
- 設定サンプル更新: 全3プロファイルを `gpt-6-astra` に統一し、標準回答は `medium`、詳細分析は `high`、高速回答は `low` の推論強度・詳しさに設定
- 依存更新: `openai` を `7.10.0` から `7.12.1` に更新
- 依存更新: `@types/node` を `26.4.1` から `26.5.0` に更新し、間接依存の `undici-types` を `8.3.0` から `8.9.0` に更新
- テスト/CI: モデル対応の回帰テストを `test:models` に統一し、Astra の既定値、全3ツール、YAML / ENV のモデル指定、対応パラメーターの送信、実モデルIDを検証
- ドキュメント: 既定モデルの案内と設定例を Astra に同期し、既存スクリプトで実際に質問・回答を確認する手順を明記
- ドキュメント: Node.js の配布要件 `>=24` と、CI / Release の実行環境24系を区別して説明

## [1.2.2] - 2026-09-07
- 依存更新: `openai` を `7.4.0` から `7.10.0` に更新
- 依存更新: `@types/node` を `26.2.0` から `26.4.1` に更新
- 依存更新: `tsx` を `4.23.12` から `4.23.13` に更新し、間接依存の `esbuild` を `0.28.0` から `0.28.2` に更新
- 依存管理: `deps:check` / `deps:update` で直接・間接依存と脆弱性・スクリプト承認を確認し、直接依存に更新がない場合の間接依存の更新漏れを修正
- ビルド: `esbuild` / `fsevents` のスクリプト承認をパッケージ名単位に変更し、更新時の承認警告を解消。新規の未承認スクリプトは実行前に停止
- 開発環境: ソースからの導入・ビルドに必要な npm を 11.19.0 以上に変更
- CI/CD: 開発依存を含む脆弱性監査を追加し、High / Critical が残る場合は検証・公開を停止
- ドキュメント: 採番と変更履歴の基準を正準仕様に集約し、機能変更と保守修正の判断基準を整理

## [1.2.1] - 2026-08-15
- 依存関係: npm レジストリに依存する参照先 URL を `package-lock.json` に記録しない設定を追加
- リリース: npm 12 が別ホストの tarball URL を拒否して `npm ci` が失敗する問題を解消

## [1.2.0] - 2026-08-15
- 既定モデル更新: 単一プロファイルの既定値を `gpt-5.6-sol` / `medium` に更新
- 設定機能: `reasoning_effort` の許可値に `none` と `max` を追加し、定義と検証を一元化
- 応答契約: 要求したエイリアスではなく Responses API の `response.model` を優先して返し、実際に処理したモデルを記録
- 設定サンプル更新: 詳細分析=`gpt-5.6-sol`、標準回答=`gpt-5.6-terra`、高速回答=`gpt-5.6-luna` に同期。`gpt-5.6-pro` はモデルIDではないため使用しない
- テスト/CI: GPT-5.6 の既定値、全推論強度、3モデル、実モデルIDを API 通信なしで検証する回帰テストを追加
- ドキュメント: README、正準仕様、設定・導入・環境・クライアント・トランスポート・再現性・検証資料を GPT-5.6 仕様へ更新
- 依存関係: 現行 OpenAI SDK が必要な Responses API の型と値をサポート済みのため変更なし

## [1.1.1] - 2026-05-10
- 依存更新: `openai` を `6.34.0` から `6.37.0` に更新
- 依存更新: `yaml` を `2.8.3` から `2.8.4` に更新
- 依存更新: `@types/node` を `25.6.0` から `25.6.2` に更新
- CI/CD: Dependabot の npm 依存更新確認を追加

## [1.1.0] - 2026-04-26
- 既定モデル更新: OpenAI 公式ドキュメントの GPT-5.5 案内に合わせ、`src/config/defaults.ts` の `model_profiles.answer.model` を `gpt-5.4` から `gpt-5.5` に更新
- 設定サンプル更新: `config/config.yaml.example` とドキュメント内の既定モデル例を `gpt-5.5` に統一
- 依存更新: `openai` を `6.27.0` から `6.34.0` に更新
- 依存更新: `yaml` を `2.8.2` から `2.8.3` に更新
- 依存更新: `@types/node` を `25.4.0` から `25.6.0` に更新
- 依存更新: `typescript` を `5.9.3` から `6.0.3` に更新

## [1.0.0] - 2026-03-12
- breaking: サポートする Node.js を 24 系へ引き上げ、`package.json` / `package-lock.json` の `engines.node` を `>=24 <25` に更新
- CI/CD: GitHub Actions を Node 24 系へ統一し、`actions/checkout@v6` / `actions/setup-node@v6` を使用
- docs: `README.md` / `docs/spec.md` / `docs/reference/client-setup-claude.md` / `docs/reference/environment-setup.md` / `docs/reference/installation.md` / `docs/reference/reproducibility.md` / `docs/verification.md` の Node 要件を 24 系へ更新

## [0.11.0] - 2026-03-12
- 既定モデル更新: `src/config/defaults.ts` の `model_profiles.answer.model` を `gpt-5.2` から `gpt-5.4` に更新
- 設定サンプル更新: `config/config.yaml.example` のモデル例を `gpt-5.4` / `gpt-5.3-codex` / `gpt-5-mini` に更新
- 依存更新: `openai` を `6.18.0` から `6.27.0` に更新
- 依存更新: `@types/node` を `25.2.2` から `25.4.0` に更新
- ドキュメントと補助コード: `README.md` / `docs/spec.md` / `docs/reference/config-reference.md` / `docs/reference/environment-setup.md` / `docs/reference/installation.md` / `docs/reference/reproducibility.md` / `docs/reference/transports.md` / `docs/verification.md` / `scripts/deps-check.js` / `scripts/deps-update.js` / `scripts/test-tools-list.js` / `src/mcp/server.ts` の冗長な「任意」「不要」表現を整理

## [0.10.1] - 2026-02-08
- 依存更新: `openai` を `6.17.0` から `6.18.0` に更新
- 依存更新: `@types/node` を `25.2.0` から `25.2.2` に更新
- 修正: `src/index.ts` の `--help` 表示を実装の受け付けオプションに一致させた
- ドキュメント: `docs/reference/client-setup-claude.md` のトラブルシュート記述を `npx` 前提と矛盾しない内容に修正
- ドキュメント: `README.md` / `docs/README.md` / `docs/reference/config-reference.md` / `docs/reference/environment-setup.md` / `docs/reference/installation.md` / `docs/reference/reproducibility.md` / `docs/reference/system-policy.md` / `docs/spec.md` / `docs/verification.md` を実装に合わせて更新

## [0.10.0] - 2026-02-05
- 依存更新: `openai` を `6.16.0` から `6.17.0` に更新
- 依存更新: `@types/node` を `25.0.10` から `25.2.0` に更新
- ドキュメント: `README.en.md` を削除し、`README.md` の英語リンクを削除
- ドキュメント: `docs/reference/reproducibility.md` の `sources.env` 記述を実装に合わせて修正
- ドキュメント: `docs/verification.md` に `jq` の前提を追記
- ドキュメント: `docs/reference/installation.md` の配置場所記述を修正
- breaking: tools/list の入力スキーマから `style` を削除

## [0.9.0] - 2025-12-21
- breaking: `citations[].url` は URL だけでなく、`oai-weather` 等の **情報源ID** を含み得る（「どこから検索したか」の証跡として採用）。
- fix(answer): `web_search_call` があるのに `url_citation` が 0 件で `citations=[]` になるケースを、`include:["web_search_call.action.sources"]` 由来の情報源（URL/情報源ID）で補完して解消。加えて `url_citation` が存在する場合も、URL が返らない `api` ソース（例: `oai-weather`）の情報源IDは併記して「どこから検索したか」を落とさない。
- fix(answer): `used_search=true` かつ `citations` が 1 件以上のとき、本文に `Sources:` が無い場合はサーバ側で自動付与し、出力契約を安定化。情報源は URL または情報源ID。
- feat(smoke): `scripts/mcp-smoke-apikey.js` に `--tool`（`answer`/`answer_quick`/`answer_detailed`）を追加し、`npm run mcp:answer` で `answer` を簡単に呼べるようにした（`answer_quick` との比較を容易化）。
- docs: 上記仕様（Sources=情報源、apiソース対応、Sources 自動付与）を `docs/spec.md` / `docs/reference/system-policy.md` / `docs/verification.md` / `docs/README.md` に反映。

## [0.8.0] - 2025-12-20
- feat(config): `model_profiles.answer.model` の既定値を `gpt-5.2` へ更新。
- feat(config): `reasoning_effort` に Extra high（API表記 `xhigh`）を追加し、`low`/`medium`/`high`/`xhigh` を許容。
- deps: OpenAI JS SDK `openai` を `^6.16.0` へ更新（`xhigh` を型定義に反映）。
- fix(protocol): `@types/node` の型変更に合わせ、stdin の chunk を Buffer に正規化して TypeScript ビルドを安定化。
- fix(cli): `--help` の既定パス表記でバックスラッシュが欠落する問題を修正。
- fix(smoke): `mcp:quick` が `tools/call(answer_quick)` の応答を受け取るまで待機して終了するよう改善（web_search で 4 秒超となるケースに対応）。

## [0.7.0] - 2025-11-19
- feat(config): `model_profiles.answer.model` の既定値を `gpt-5.1` へ更新し、Responses API で標準的に GPT-5.1 を利用。
- docs: `docs/spec.md` / `docs/reference/*` / `README.*` / `docs/verification.md` など全体の設定例・期待値を `gpt-5.1` 系に刷新し、新バージョン表記へ統一。
- config: `config/config.yaml.example` の `model_profiles` サンプルを `gpt-5.1` / `gpt-5.1-codex` / `gpt-5.1-chat-latest` に合わせて更新。

## [0.6.0] - 2025-08-27
- feat(logging): デバッグ判定を単一化。CLI/ENV/YAML を同義化し、優先度を CLI > ENV > YAML に統一（起動時に最終決定→以降は isDebug() を参照）。
- refactor(logging): `src/debug/state.ts` を追加し、stderr→ファイルTEEミラーを含むデバッグ出力経路を一元化。
- breaking(logging): `DEBUG_MCP` / `MCP_DEBUG` 環境変数のサポートを削除（今後は `DEBUG=1|true|<path>` のみ）。
- docs: `docs/spec.md` / `docs/reference/*` / `README.*` を単一判定・同義化仕様へ更新。`server.log_level` の記述を削除。
- config: `config/config.yaml.example` を `server.debug` / `server.debug_file` / `show_config_on_start` に更新。

## [0.5.0] - 2025-08-24
- feat(protocol): MCP キャンセルに対応（`notifications/cancelled`）。該当 `requestId` の処理を中断し、以後は `result/error` を送らない。未登録/完了済みは無視。
- feat(runtime): OpenAI 呼び出しに `AbortSignal` を伝搬。キャンセル時はリトライを行わず即中断。
- fix(server): キャンセル直後の例外でもエラー応答を抑止するよう実行順序と in-flight 管理を調整。
- feat(tests/ci): `scripts/test-*.js` を追加（tools-list, cancel-noinflight, cancel-during-call）。CI に常時/条件テストを組み込み。
- docs: `docs/spec.md` に「6.1 キャンセル」を追加、`docs/verification.md` に自動テスト手順を追記。

## [0.4.8] - 2025-08-23
- fix(protocol): `initialize` 応答から `capabilities.roots` を削除（`roots/list` 呼び出しによる切断を予防）。
- feat(protocol): `ping` を最小実装（ヘルスチェック用、空オブジェクトで成功応答）。
- feat(logging): デバッグ指定の統一（CLI/ENV/YAML 同義）。`--debug` / `DEBUG=1|<path>` / `server.debug(.debug_file)` の優先度を CLI > ENV > YAML で統一。`DEBUG_MCP` は廃止。
- docs: `protocolVersion` を `2025-06-18` に統一。トランスポート/仕様の該当セクション更新。
- chore: スモークに `scripts/mcp-smoke-ping.js` を追加（`ping` 確認用）。

## [0.4.7] - 2025-08-19
- docs: 表現を統一（「薄い/Thin MCP server」→「軽量な/Lightweight MCP server」）
  - 対象: `README.md`, `docs/spec.md`, `package.json(description)`
- meta: `docs/spec.md` の版数・最終更新日を更新
- note: 機能・API・設定仕様に変更なし（ドキュメントのみ）

## [0.4.6] - 2025-08-19
- 初回正式リリース（First official release）
- 特長:
  - OpenAI Responses API 準拠（公式JS SDK `openai`）
  - `web_search` を常時許可し、実際の検索実行はモデルの判断に委ねる
  - 構造化出力（`answer`（本文）・`used_search`・`citations[]`・`model`）
  - System Policy の参照先: `src/policy/system-policy.ts`
  - MCP stdio 実装（`initialize` / `tools/list` / `tools/call`）
