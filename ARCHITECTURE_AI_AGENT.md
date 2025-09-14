# Tailspin Shelter アーキテクチャ解説（AIエージェント向け）

## 概要

Tailspin Shelterは、犬の保護施設を模したWebアプリケーションです。  
フロントエンド（Astro/Svelte）とバックエンド（Flask/Python）が分離されており、API通信によってデータ連携します。  
AIエージェントがこの構造を理解することで、データ取得・UI操作・API連携・テスト自動化などのタスクを効率的に実行できます。

---

## 1. 全体構成

```
[ユーザー]
   │
   ▼
[フロントエンド (Astro/Svelte)]
   │   └─ APIリクエスト（/api/dogs など）
   ▼
[バックエンド (Flask/Python)]
   │   └─ ORM（SQLAlchemy）でDBアクセス
   ▼
[SQLite データベース]
```

---

## 2. ディレクトリ構造

- `client` : フロントエンド（Astro, Svelte, Tailwind CSS, Playwrightテスト）
- `server` : バックエンド（Flask, SQLAlchemy, モデル, DB, シードスクリプト）
- `scripts` : 起動・テスト用スクリプト
- `.devcontainer` : VS Code用開発コンテナ設定

---

## 3. フロントエンド

- **Astro**: ページルーティング・レイアウト管理
- **Svelte**: 動的UIコンポーネント（例: `DogList.svelte`, `DogDetails.svelte`）
- **Tailwind CSS**: スタイリング
- **API通信**: `middleware.ts`でAPIリクエストをFlaskサーバーへプロキシ
- **テスト**: `e2e-tests/`でPlaywrightによるE2Eテスト

---

## 4. バックエンド

- **Flask**: Web APIサーバー（例: `app.py`）
- **SQLAlchemy**: ORMによるDB操作（例: `models/dog.py`, `models/breed.py`）
- **DB初期化/シード**: `utils/seed_database.py`でCSVからDBへデータ投入
- **APIエンドポイント**:
    - `/api/dogs` : 犬一覧取得
    - `/api/dogs/<id>` : 犬詳細取得
    - `/api/breeds` : 犬種一覧取得

---

## 5. データフロー例

1. ユーザーがWebページ（例: `/`）にアクセス
2. Svelteコンポーネントが `/api/dogs` へfetchリクエスト
3. AstroのミドルウェアがリクエストをFlaskサーバーへ転送
4. FlaskサーバーがDBから犬データを取得しJSONで返却
5. フロントエンドがデータを受け取り、UIに表示

---

## 6. AIエージェント活用ポイント

- **API連携**: API仕様を理解し、データ取得・更新・エラー処理を自動化
- **UI操作**: Svelteコンポーネントのpropsや状態管理を利用したUI制御
- **テスト自動化**: Playwrightテストを活用したUI/機能検証
- **データ管理**: DBシード・モデル構造を理解し、データ生成や分析を実施

---

## 7. 参考リンク

- `client/src/components/DogList.svelte`
- `client/src/components/DogDetails.svelte`
- `client/src/middleware.ts`
- `server/app.py`
- `server/models/dog.py`
- `server/models/breed.py`
- `server/utils/seed_database.py`
- `client/e2e-tests`

---

この構造を理解することで、AIエージェントはデータ取得・UI操作・API連携・テスト自動化などのタスクを効率的に実行できます。