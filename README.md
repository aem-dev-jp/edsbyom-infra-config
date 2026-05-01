# aio-edsbyom-infra-config

AEM Edge Delivery Services BYOM パイプラインの Helix 5 Config API 設定リポジトリ。サイト設定の正本であり、`site` リポジトリは設定を持たない。

## 役割

- AEM EDS の site config（BYOM content source、コードリポジトリ参照、アクセス制御）を管理する
- `infra-config` が Helix 5 Config API 設定の正本

## ファイル構成

```
infra-config/
├── config.yaml         Helix 5 Config API 設定テンプレート
├── helix-query.yaml    クエリインデックス定義（任意）
├── paths.yaml          URL パスマッピング（任意）
└── .gitignore
```

## Site Config の適用方法

### 前提

- AEM Admin API Key が必要（`../site/eds_admin_api_key_runbook.md` 参照）
- Config API パス: `/config/{org}/sites/{site}.json`（`/sites/` あることに注意）

### config.yaml の適用

```bash
curl -X POST \
  -H "Authorization: token <AEM_ADMIN_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"version":1,"code":{"owner":"{githubOrg}","repo":"{siteRepo}","source":{"type":"github","url":"https://github.com/{githubOrg}/{siteRepo}"}},"access":{"admin":{"role":{"admin":["{adminEmail}"]},"requireAuth":"false"}},"content":{"source":{"url":"{AIO_ACTION_URL}","type":"markup"}}}' \
  "https://admin.hlx.page/config/{org}/sites/{site}.json"
```

プレースホルダーを実際の値に置き換えてください：

| プレースホルダー | 説明 | 例 |
|---------------|------|-----|
| `{org}` | AEM EDS org 名 | `aem-dev-jp` |
| `{site}` | AEM EDS site 名 | `aio-edsbyom-site` |
| `{githubOrg}` | GitHub org 名 | `aem-dev-jp` |
| `{siteRepo}` | site リポジトリ名 | `aio-edsbyom-site` |
| `{adminEmail}` | 管理者メールアドレス | `admin@example.com` |
| `{AIO_ACTION_URL}` | AIO Action の Web Action URL | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/orchestrator` |

### 設定の確認

```bash
curl -H "Authorization: token <AEM_ADMIN_TOKEN>" \
  "https://admin.hlx.page/config/{org}/sites/{site}.json"
```

## BYOM Content Source について

`content.source.url` には **AIO Action の URL** を指定します。

```json
"content": {
  "source": {
    "url": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/orchestrator",
    "type": "markup"
  }
}
```

**raw GitHub を使えない理由**: `raw.githubusercontent.com` は `Content-Type: text/plain` を返すため、AEM EDS の BYOM markup source として受け付けられません（Admin Preview API が 400 / `AEM_BACKEND_FETCH_FAILED` を返す）。AIO Action の GET エンドポイントは `eds-preview` ブランチの HTML を `Content-Type: text/html` で返すためこの問題を回避できます。

## Admin API のパス体系

Config Service と Admin API でパスが異なります。

| API | エンドポイントパス |
|-----|---------------|
| Site config 読み書き | `https://admin.hlx.page/config/{org}/sites/{site}.json` |
| API Key 発行 | `https://admin.hlx.page/config/{org}/sites/{site}/tokens.json` |
| Preview 実行 | `https://admin.hlx.page/preview/{org}/{site}/main/{path}` |
| Publish 実行 | `https://admin.hlx.page/live/{org}/{site}/main/{path}` |

Config Service には `/sites/` が含まれますが、Preview / Live API には含まれません。

## 注意事項

### Authorization ヘッダー

`Bearer` ではなく `token` を使います。

```
Authorization: token <AEM_ADMIN_TOKEN>
```

### Admin API Key の性質

- GitHub PAT とは別物
- `admin.hlx.page/login` の browser cookie token は bootstrap 用の一時トークン（自動化には使わない）
- 自動化には `tokens.json` endpoint で発行したサイトスコープの API Key を使う
- 発行手順は `../site/eds_admin_api_key_runbook.md` を参照
