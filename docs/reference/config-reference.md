
# 設定リファレンス — `docs/reference/config-reference.md`
最終更新: 2026-12-21 Asia/Tokyo

本ドキュメントは **openai-responses-mcp** の設定の参照資料です。  
設定の**優先順位**は **ENV > YAML > TS defaults**（後勝ち、オブジェクトは深いマージ／配列は置換）。

---

## 1. ロード順序と優先規則

1. **TS defaults**（ソース内の既定値）
2. **YAML**（`--config <path>` または既定パス）
3. **ENV**（環境変数）
4. **CLI**: `--config` は YAML の読込先指定。`--debug` は CLI > ENV > YAML の優先度で反映。`--show-config` は出力切替。

- **マージ規則**：オブジェクトは深いマージ。**配列は置換**（連結しない）。  
- 実際に適用された最終値は `--show-config` で確認できます（`sources` にどこから反映されたかも出力）。出力先はstderrです。

---

## 2. 既定の YAML パス

- 既定パス: `~/.config/openai-responses-mcp/config.yaml`  

`--config <path>` を指定すると、そのパスを使用します。指定しない場合は上記の既定パスを使用します。

---

## 3. 設定スキーマ（論理構造）

```yaml
openai:
  api_key_env: string              # 例: OPENAI_API_KEY（ENV名）
  base_url: string                 # 例: https://api.openai.com/v1

# マルチプロファイル設定
model_profiles:
  answer:                          # 実効設定で必須。YAML で省略すると既定値を使用
    model: string                  # 例: gpt-6.3-astra
    reasoning_effort: string       # none|low|medium|high|xhigh|max
    verbosity: string              # low|medium|high
  answer_detailed:                 # 詳細分析（オプション）
    model: string                  # 例: gpt-6.3-astra
    reasoning_effort: string
    verbosity: string
  answer_quick:                    # 高速回答（オプション）
    model: string                  # 例: gpt-6.3-astra
    reasoning_effort: string
    verbosity: string

request:
  timeout_ms: number               # 例: 300000（ms）
  max_retries: number              # 0..10 を推奨

policy:
  max_citations: number            # 1..10
  system:
    source: "builtin" | "file"     # 既定 builtin（YAMLのみで制御）
    path: string                   # 例: ~/.config/openai-responses-mcp/policy.md
    merge: "replace"|"prepend"|"append" # 既定 replace

search:
  defaults:
    recency_days: number           # >=0
    max_results: number            # 1..10
    domains: string[]              # 優先ドメイン（空可）

server:
  debug: boolean                   # 既定 false（ONで詳細ログ）
  debug_file: string|null          # 既定 null。debug=true のとき、パス指定でファイル＋画面ミラー。
  show_config_on_start: boolean    # 既定 false（起動時にstderrへ実効設定の要約を出力）
```

---

## 4. 既定値（TS defaults）

```yaml
openai:
  api_key_env: OPENAI_API_KEY
  base_url: https://api.openai.com/v1

# マルチプロファイル既定値
model_profiles:
  answer: { model: gpt-6.3-astra, reasoning_effort: medium, verbosity: medium }

request: { timeout_ms: 300000, max_retries: 3 }

policy:
  max_citations: 3
  system: { source: builtin, merge: replace }

search:
  defaults: { recency_days: 60, max_results: 5, domains: [] }

server: { debug: false, debug_file: null, show_config_on_start: false }
```

---

## 5. YAML の完全例

### 5.1 最小
```yaml
model_profiles:
  answer:
    model: gpt-6.3-astra
    reasoning_effort: medium
    verbosity: medium
```

### 5.2 代表例（推奨）
```yaml
openai:
  api_key_env: OPENAI_API_KEY
  base_url: https://api.openai.com/v1

# マルチプロファイル設定（v0.4.0+）
model_profiles:
  answer_detailed:
    model: gpt-6.3-astra
    reasoning_effort: high
    verbosity: high
  answer:
    model: gpt-6.3-astra
    reasoning_effort: medium
    verbosity: medium
  answer_quick:
    model: gpt-6.3-astra
    reasoning_effort: low
    verbosity: low

request:
  timeout_ms: 300000
  max_retries: 3

policy:
  max_citations: 3

search:
  defaults:
    recency_days: 60
    max_results: 5
    domains: []

server:
  debug: true
  debug_file: ./_debug.log
  show_config_on_start: true
```

### 5.3 モデルと推論強度の選択

既定モデルは `gpt-6.3-astra`。推論強度と詳しさの既定値はともに `medium`。ツールごとに別のモデルを使う場合は、YAML の `model_profiles.*.model` にモデルIDを指定する。`answer_detailed` と `answer_quick` は、それぞれのプロファイルを省略すると `answer` の設定を使う。

#### 既存の設定から GPT-6.3 Astra に切り替える場合

モデルの優先順位は ENV > YAML > TS defaults。モデルを指定していなければ、更新後の起動時に新しい既定モデルが適用される。明示したモデルは更新後も維持される。

- 旧版の設定例をコピーした場合、切り替える各プロファイルの `model` を `gpt-6.3-astra` に変更する。推論強度と詳しさの `low` / `medium` / `high` はそのまま使える。
- `MODEL_ANSWER` を設定している場合は、値を `gpt-6.3-astra` に変更するか、指定を解除して YAML または既定値を使う。`MODEL_ANSWER` が上書きするのは `model_profiles.answer.model` のみ。専用プロファイルで指定したモデルは変わらない。
- 設定変更後は MCP サーバを再起動する。`--show-config` の `effective.model_profiles` で適用された設定を確認できる。

#### モデルごとの対応範囲

- Responses API と `web_search` に対応するモデルを使用する。
- GPT-6.3 Astra の推論強度は `low` / `medium` / `high` / `xhigh` / `max`。`none` は非対応のため、独自に指定している場合は対応する値へ変更する。設定値の自動変換は行わない。
- `text.verbosity` は `gpt-5` / `gpt-6`、`reasoning.effort` は `gpt-5` / `gpt-6` / `o3` / `o4` の接頭辞を持つモデルに送信する。それぞれ対象外のモデルには送信しない。モデルだけを `gpt-4.1` に指定した場合も推論用パラメーターを送信せず、追加の `null` 設定は不要。
- 系列判定は本製品の機能適用規則。モデルごとの対応値・制約は公式資料で確認する。`reasoning.mode` は設定項目として公開していない。
- MCP 応答の `model` は Responses API の `response.model` を返す。エイリアス指定時も実際に処理したモデルを確認できる。

公式仕様は [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra)、[推論強度と詳しさの設定](https://developers.openai.com/api/docs/guides/deployment-checklist)、[Web 検索](https://developers.openai.com/api/docs/guides/tools-web-search)、[GPT-4.1 の移行ガイド](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-4.1#migration-quickstart)を参照。

---

## 6. 環境変数（ENV）

> ここに列挙される ENV がセットされている場合、対応する項目は **YAML より優先**されます。

| ENV 名 | 型/範囲 | 反映先 | 説明 |
|---|---|---|---|
| `OPENAI_API_KEY` | string | OpenAI 認証 | **必須**。`openai.api_key_env` が指す ENV 名（変更可能）。 |
| `OPENAI_API_TIMEOUT` | number(ms) | `request.timeout_ms` | >0 |
| `OPENAI_MAX_RETRIES` | integer | `request.max_retries` | 0..10 |
| `SEARCH_MAX_RESULTS` | integer | `search.defaults.max_results` | 1..10 |
| `SEARCH_RECENCY_DAYS` | integer | `search.defaults.recency_days` | >=0 |
| `MAX_CITATIONS` | integer | `policy.max_citations` | 1..10 |
| `DEBUG` | 1/true/path | `server.debug`/`server.debug_file` | `1|true` で有効化。`<path>` 指定時は `server.debug=true` と `server.debug_file=<path>` を同時に適用。送受信 JSON が出力されるため回答本文が含まれる。 |
| `MCP_LINE_MODE` | 1 | MCP stdio の送信形式 | `1` の場合、サーバ応答を `JSON + \n` で送信する |
| `MODEL_ANSWER` | string | `model_profiles.answer.model` | クイック上書き（恒久はYAMLで設定） |
| `ANSWER_EFFORT` | enum | `model_profiles.answer.reasoning_effort` | `none`/`low`/`medium`/`high`/`xhigh`/`max` |
| `ANSWER_VERBOSITY` | enum | `model_profiles.answer.verbosity` | `low`/`medium`/`high` |

> `openai.api_key_env` を `MY_KEY` に変えた場合、**`MY_KEY`** を設定してください。`OPENAI_API_KEY` は見られません。

補足: デバッグ有効化の単一判定
- デバッグは CLI / ENV / YAML を同義とし、優先度は **CLI > ENV > YAML**。
- アプリ起動時に最終状態（enabled/file）を確定し、以降は共通判定（`isDebug()`）に従う。
- YAML のみで `server.debug: true` が指定された場合でも、すべてのモジュールで等しくデバッグログが有効になる。

---

## 7. CLI オプション（設定関連）

```text
--show-config [--config <path>]
--config <path>     : YAML の明示パス（省略時は既定パス）
```

出力はstderrです。例：
```bash
node build/index.js --show-config 2> effective-config.json
```

---

## 8. 実効設定の確認（出力例）

YAML を読み込んだ場合、`sources.yaml` は `--config` で指定した YAML のパス、または既定パスで読み込んだ YAML のパスになる。既定パスは `~/.config/openai-responses-mcp/config.yaml`。

```json
{
  "version": "<pkg.version>",
  "sources": {
    "ts_defaults": true,
    "yaml": "<path to loaded config.yaml>",
    "env": [],
    "cli": []
  },
  "effective": {
    "openai": { "api_key_env": "OPENAI_API_KEY", "base_url": "https://api.openai.com/v1" },
    "model_profiles": { "answer": { "model": "gpt-6.3-astra", "reasoning_effort": "medium", "verbosity": "medium" } },
    "request": { "timeout_ms": 300000, "max_retries": 3 },
    
    "policy": { "max_citations": 3 },
    "search": { "defaults": { "recency_days": 60, "max_results": 5, "domains": [] } },
    "server": { "debug": true, "debug_file": "./_debug.log", "show_config_on_start": true }
  }
}
```

---

## 9. 制約（バリデーションの目安）
- `request.timeout_ms` > 0  
- `request.max_retries` ∈ [0,10]  
- `policy.max_citations` ∈ [1,10]  
- `search.defaults.max_results` ∈ [1,10]  
- `search.defaults.recency_days` ≥ 0  
  

現在は `model_profiles.*.reasoning_effort` のみ起動時にバリデーションします。その他の値はエラーにならず、そのまま適用される場合があります。CI で `--show-config` の JSON（stderr）を検査することを推奨します。
`reasoning_effort` の許可値は `none` / `low` / `medium` / `high` / `xhigh` / `max` です。指定モデルが個別の値に対応するかは Responses API 側でも検証されます。

---

## 10. セキュリティ注意
- **API キーは YAML に書かない**。常に ENV（`openai.api_key_env` が指す変数）から取得。
- `base_url` を私設プロキシに向ける場合は、組織のセキュリティ方針に従ってください。

---

## 11. よくある質問（抜粋）
- **Q: YAML が無くても動く？** → はい。TS defaults と ENV/CLI だけでも動作します。  
- **Q: `domains` を複数入れたら？** → ヒントとして渡され、モデルの検索判断に影響します（強制フィルタではありません）。  
- **Q: `web_search` を常時許可するのはなぜ？** → 「必要と判断したら実行」をモデルに委ね、**時事性**の取りこぼしを防ぐためです。
