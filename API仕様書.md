# API仕様書

## 銘柄関連

### GET `/api/stocks`
- 銘柄一覧を取得

### POST `/api/stocks`
- 銘柄の新規登録

```json
{
  "ticker": "7203",
  "name": "トヨタ自動車"
}
