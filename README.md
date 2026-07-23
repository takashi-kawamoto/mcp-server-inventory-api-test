# Product API

FastAPI と SQLite を利用した商品在庫管理用の REST API です。

本APIでは以下の機能を提供します。

- 商品検索
  - カテゴリによる検索
  - 在庫数による範囲検索
- 商品在庫数の更新

## 技術スタック

| 項目 | 技術 |
|---|---|
| API Framework | FastAPI |
| Validation | Pydantic |
| Database | SQLite |
| Language | Python |

---

# ディレクトリ構成

推奨するプロジェクト構成:

```
.
├── main.py
├── data
│   └── sample.db
└── README.md
```

| ファイル | 説明 |
|---|---|
| main.py | FastAPIアプリケーション |
| data/sample.db | SQLiteデータベース |

---

# 動作環境

## 必要環境

- Python 3.10以上

確認:

```bash
python --version
```

---

# セットアップ

## 1. 仮想環境作成

```bash
python -m venv .venv
```

## 2. 仮想環境有効化

### Windows PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
source .venv/bin/activate
```

---

## 3. 依存ライブラリインストール

本プロジェクトでは `requirements.txt` に必要なPythonライブラリを定義しています。

以下のコマンドでインストールしてください。

```bash
pip install -r requirements.txt
```

---

## インストール確認

以下のコマンドでインストール済みライブラリを確認できます。

```bash
pip list
```

または:

```bash
pip freeze
```

---

# 起動方法

以下のコマンドでAPIを起動します。

```bash
uvicorn main:app --reload
```

起動成功すると以下のように表示されます。

```
Uvicorn running on http://127.0.0.1:8000
```

---

# API仕様

## 1. 商品検索

### Endpoint

```
GET /products/search
```

商品情報を検索します。

---

## Query Parameters

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| category | string | No | 商品カテゴリ |
| stock_le | integer | No | 指定値以下の在庫 |
| stock_ge | integer | No | 指定値以上の在庫 |

---

## Request例

### カテゴリ検索

```http
GET /products/search?category=PC
```

---

### 在庫数検索

在庫10以下:

```http
GET /products/search?stock_le=10
```

在庫20以上:

```http
GET /products/search?stock_ge=20
```

---

## Response例

```json
[
  {
    "id": 1,
    "name": "Laptop",
    "category": "PC",
    "price": 120000,
    "stock": 10
  }
]
```

---

# 2. 在庫更新

## Endpoint

```
PUT /products/{product_id}/stock
```

指定した商品の在庫数を更新します。

---

## Path Parameter

| パラメータ | 型 | 説明 |
|---|---|---|
| product_id | integer | 商品ID |

---

## Request Body

Content-Type:

```
application/json
```

Body:

```json
{
  "stock": 100
}
```

---

## Response例

成功:

```json
{
  "id": 1,
  "stock": 100
}
```

---

## エラー例

存在しない商品IDを指定した場合:

HTTP Status:

```
404 Not Found
```

Response:

```json
{
  "detail": "Product not found"
}
```

---

# OpenAPIドキュメント

FastAPI標準のSwagger UIを利用できます。

## Swagger UI

```
http://127.0.0.1:8000/docs
```

## ReDoc

```
http://127.0.0.1:8000/redoc
```

---

# curlによる動作確認

## 商品検索

```bash
curl "http://127.0.0.1:8000/products/search?category=PC"
```

---

## 在庫更新

```bash
curl -X PUT \
http://127.0.0.1:8000/products/1/stock \
-H "Content-Type: application/json" \
-d "{\"stock\":50}"
```

---

# 実装ポイント

## SQLite接続

```python
def get_db():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn
```

`sqlite3.Row` を利用することで、検索結果を辞書形式へ変換できます。

例:

```python
dict(row)
```

結果:

```json
{
  "id":1,
  "name":"Laptop"
}
```

---

## Pydanticによる入力検証

在庫更新APIでは以下のバリデーションを実施しています。

```python
class StockUpdate(BaseModel):
    stock: int = Field(ge=0)
```

これにより:

- 数値以外は禁止
- 0未満は禁止

となります。

例:

NG:

```json
{
  "stock":-10
}
```

Response:

```
422 Validation Error
```

---

# 今後の拡張案

- 商品登録API追加
- 商品削除API追加
- SQLAlchemyへの移行
- DBマイグレーション導入
- 認証機能追加
- MCP Server化
- LLMからの商品検索・更新操作対応

---

# License

MIT License