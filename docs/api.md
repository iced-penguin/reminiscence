# 写真管理Webアプリ API設計書

作成日: 2027-01-01
ステータス: 初版ドラフト
根拠資料:

- `docs/requirements.md`
- `docs/architecture.md`
- `docs/domain-model.md`
- `docs/storage-recovery.md`

## 1. 設計方針

ローカルAPIは、ブラウザーのSPAから利用するREST形式のJSON APIとする。

- 写真原本のパスはレスポンスで必要な範囲だけ公開する。
- 確定ペアは`PhotoFileLink`として扱う。
- 曖昧なペアは`PairCandidate`として別管理する。
- 削除、一括編集、再スキャン、バックアップは部分成功または失敗を共通形式で返す。
- 非同期処理はジョブリソースで状態と進捗を提供する。
- 画像配信は同じ画像リソースをサムネイル、プレビュー、原本表示へ分ける。

## 2. 共通規約

### 2.1 ベースURL

開発時のローカルURLは実装時に確定する。外部ネットワークへ公開しないことを原則とする。

### 2.2 UUID

すべてのリソース識別子は文字列型のUUIDとする。

### 2.3 日時

タイムスタンプはISO 8601 UTC形式とする。

- 撮影日時は元画像のタイムゾーン情報を保持できる場合はその情報を保存する。
- タイムゾーン未確定の場合は欠損または不明として扱う。
- ソート基準は撮影日時、メタデータ更新日時、ファイル更新日時のいずれかを明示する。

### 2.4 共通エラー

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "入力内容を確認してください",
    "details": [
      {
        "field": "favorite",
        "code": "TYPE_MISMATCH",
        "message": "booleanで指定してください"
      }
    ],
    "request_id": "..."
  }
}
```

エラーコードはクライアントが分岐に使える安定した文字列とする。

### 2.5 操作結果

部分成功を伴う操作は共通の操作結果を返す。

```json
{
  "operation_id": "uuid",
  "status": "completed",
  "success_count": 1,
  "failed_count": 1,
  "skipped_count": 0,
  "items": [
    {
      "subject_type": "physical_file",
      "subject_id": "uuid",
      "status": "success",
      "code": "TRASH_MOVED",
      "message": "ゴミ箱へ移動しました"
    },
    {
      "subject_type": "physical_file",
      "subject_id": "uuid",
      "status": "failed",
      "code": "TRASH_FAILED",
      "message": "ゴミ箱へ移動できませんでした"
    }
  ]
}
```

ステータス:

- `completed`: 対象をすべて処理完了
- `partial`: 一部成功、一部失敗
- `failed`: 成功件数ゼロ
- `cancelled`: 利用者またはシステムによる取消

### 2.6 ページング

一覧APIはカーソル方式またはオフセット方式を採用する候補とする。初期実装では`limit`と`cursor`のカーソル方式を採用する。

```text
GET /api/v1/photos?limit=50&cursor=...
```

レスポンス:

```json
{
  "items": [],
  "next_cursor": "..."
}
```

カーソル方式にするかオフセット方式にするかは実装時に確定する。内部フィールドをクライアントへ公開しすぎないことを優先する。

## 3. ライブラリ

### 3.1 ライブラリ一覧

```http
GET /api/v1/libraries
```

レスポンス例:

```json
{
  "items": [
    {
      "id": "uuid",
      "root_path": "/Users/example/Pictures",
      "display_name": "Pictures",
      "scan_status": "completed",
      "last_scanned_at": "2027-01-01T12:00:00Z"
    }
  ]
}
```

### 3.2 ライブラリ登録

```http
POST /api/v1/libraries
```

```json
{
  "root_path": "/Users/example/Pictures",
  "display_name": "Pictures"
}
```

フォルダー登録はブラウザーのファイル選択ではなく、ローカルアプリのフォルダー選択UIまたは許可済みフォルダー選択方式を使用する。ブラウザーから任意パスを受け取る場合はサーバー側で再検証する。

### 3.3 ライブラリ削除

```http
DELETE /api/v1/libraries/{library_id}
```

ライブラリ登録解除時は、原本を削除しない。

オプション:

- DBのスキャン情報のみ削除
- キャッシュのみ削除

原本削除とは別の操作として明示する。

### 3.4 再スキャン

```http
POST /api/v1/libraries/{library_id}/scan
```

レスポンスはジョブを開始する。

```json
{
  "job": {
    "id": "uuid",
    "type": "library_scan",
    "status": "queued",
    "progress": {
      "processed": 0,
      "total": null,
      "success": 0,
      "failed": 0,
      "candidate": 0
    }
  }
}
```

再スキャンは既存の手動関連付けと解除済みペアを優先する。

## 4. 写真

### 4.1 写真一覧

```http
GET /api/v1/photos
```

主要クエリ:

| パラメータ | 型 | 説明 |
|---|---|---|
| library_id | UUID | ライブラリ絞り込み |
| favorite | boolean | お気に入り |
| keyword | string | キーワード絞り込み |
| captured_from | ISO8601 | 撮影日時範囲の開始 |
| captured_to | ISO8601 | 撮影日時範囲の終了 |
| state | enum[] | active、missing等 |
| sort | enum | captured_at、updated_at、name |
| direction | enum | asc、desc |
| cursor | string | 続き位置 |
| limit | integer | 1〜200 |

レスポンス:

```json
{
  "items": [
    {
      "id": "uuid",
      "favorite": true,
      "title": "タイトル",
      "representative": {
        "file_id": "uuid",
        "format": "jpeg",
        "thumbnail_url": "/api/v1/files/uuid/thumbnail"
      },
      "files": [
        {
          "id": "uuid",
          "format": "jpeg",
          "role": "representative"
        },
        {
          "id": "uuid",
          "format": "nef",
          "role": "raw"
        }
      ],
      "state": "active"
    }
  ],
  "next_cursor": null,
  "total_known": 42
}
```

### 4.2 写真詳細

```http
GET /api/v1/photos/{photo_id}
```

レスポンスには論理写真、物理ファイル、アプリ編集メタデータ、読み取りメタデータ、関連付け状態を含める。

```json
{
  "id": "uuid",
  "favorite": false,
  "title": null,
  "description": null,
  "keywords": [],
  "state": "active",
  "metadata": {
    "captured_at": "2026-12-31T10:30:00Z",
    "camera_make": "NIKON",
    "camera_model": "Z fc",
    "lens": null,
    "orientation": 1,
    "extraction_status": "ok"
  },
  "files": [
    {
      "id": "uuid",
      "format": "jpeg",
      "state": "present",
      "role": "representative",
      "match_type": "exact_name"
    }
  ]
}
```

### 4.3 お気に入り更新

```http
PATCH /api/v1/photos/{photo_id}
```

```json
{
  "favorite": true
}
```

`favorite`は真偽値を受け付ける。星評価フィールドは定義しない。

個別メタデータ更新で採用する項目は`title`、`description`、`keywords`等として確定候補を型定義で限定する。

撮影日時の編集は未確定項目として、実装時に設計判断へ含める。

## 5. 物理ファイル

### 5.1 ファイル詳細

```http
GET /api/v1/files/{file_id}
```

レスポンスにはファイル形式、現在状態、サイズ、更新時刻、サムネイルURL、プレビューURLを含める。

絶対パスは削除確認など必要な場合のみ限定公開する。

### 5.2 サムネイル

```http
GET /api/v1/files/{file_id}/thumbnail
```

キャッシュがない場合はバックグラウンドまたは同期処理で生成する。失敗時は明示的な画像処理エラーを返す。

### 5.3 プレビュー

```http
GET /api/v1/files/{file_id}/preview
```

JPEGは画像本体または現像済みプレビュー、NEFは埋め込みプレビューを返す候補とする。

レスポンスヘッダーまたはメタデータに、NEF埋め込みプレビューであることを示す。

### 5.4 原本画像

```http
GET /api/v1/files/{file_id}/original
```

原本ファイルを直接配信する操作は、セキュリティとブラウザー互換性を確認して限定する。

## 6. ペア管理

### 6.1 ペア候補一覧

```http
GET /api/v1/pair-candidates
```

フィルター:

| パラメータ | 型 |
|---|---|
| status | pending、approved、rejected |
| library_id | UUID |

確定済みペアはこのAPIでは返さない。

### 6.2 ペア作成

```http
POST /api/v1/photos/{photo_id}/files
```

```json
{
  "nef_file_id": "uuid",
  "jpeg_file_id": "uuid"
}
```

サーバーは以下を検査する。

- 同一ライブラリか
- ファイルが存在するか
- 既に別Photoへリンクされていないか
- 手動解除済みか

成功時のリンクは以下を設定する。

- `match_type = manual`
- `source = user`
- `state = linked`

### 6.3 ペア解除

```http
DELETE /api/v1/photos/{photo_id}/files/{file_id}
```

解除時:

- リンクを`unlinked`へ更新する。
- 手動解除マーカーを保存する。
- 利用者承認なしに再スキャンで再リンクしない。
- 解除後の各ファイルは個別のPhotoへ分割するか、既存Photoへ再配置する。

分割・継承規則はドメイン設計を適用する。

### 6.4 候補承認

```http
POST /api/v1/pair-candidates/{candidate_id}/approve
```

承認時に確定ペアへ昇格し、`PhotoFileLink`を作成する。

承認時の`match_type`は、候補根拠に応じて`exact_name`または`manual`とする。

### 6.5 候補拒否

```http
POST /api/v1/pair-candidates/{candidate_id}/reject
```

拒否内容を再スキャン時の手動解除マーカーとして保存する。

## 7. メタデータ一括編集

### 7.1 一括更新

```http
PATCH /api/v1/photos/batch
```

```json
{
  "photo_ids": ["uuid", "uuid"],
  "updates": {
    "favorite": true
  },
  "mode": "set"
}
```

キーワード操作の例:

```json
{
  "photo_ids": ["uuid", "uuid"],
  "updates": {
    "keywords": ["旅行"]
  },
  "mode": "add"
}
```

モード候補:

- `set`: 指定値へ置換
- `add`: 追加
- `remove`: 削除
- `replace`: キーワード置換

置換形式の詳細は実装時に確定する。

部分成功時は共通操作結果を返す。

初期方針は部分成功を許容する。全体ロールバック方式は要確認事項として残す。

## 8. 検索

### 8.1 メタデータ検索

```http
POST /api/v1/search
```

```json
{
  "keywords": ["山", "旅行"],
  "favorite": true,
  "captured_at": {
    "from": "2026-01-01T00:00:00Z",
    "to": "2026-12-31T23:59:59Z"
  },
  "states": ["active"],
  "sort": "captured_at",
  "direction": "desc",
  "limit": 50
}
```

キーワードの一致方式、撮影日時のタイムゾーン、欠損値の扱いは設計確定後に実装する。

### 8.2 類似検索

```http
POST /api/v1/photos/{photo_id}/similar
```

リクエスト例:

```json
{
  "limit": 50,
  "exclude_photo_ids": []
}
```

レスポンス例:

```json
{
  "status": "complete",
  "items": [
    {
      "photo_id": "uuid",
      "score": 0.91,
      "representative_file_id": "uuid"
    }
  ]
}
```

特徴量未生成の場合はジョブ開始を提案するか、HTTP 202相当のジョブレスポンスを返す。

類似検索のスコアは表示可能な相対値とし、自動削除には使用しない。

## 9. 削除

### 9.1 削除確認

```http
POST /api/v1/photos/delete-preview
```

```json
{
  "photo_ids": ["uuid", "uuid"]
}
```

レスポンス例:

```json
{
  "items": [
    {
      "photo_id": "uuid",
      "files": [
        {
          "file_id": "uuid",
          "format": "jpeg",
          "absolute_path": "/Users/example/Pictures/photo.jpg",
          "state": "present"
        }
      ]
    }
  ],
  "sidecars": []
}
```

サイドカーは削除対象へ含めず、残存候補がある場合のみ別項目で通知する。

### 9.2 削除実行

```http
POST /api/v1/photos/delete
```

```json
{
  "photo_ids": ["uuid", "uuid"],
  "confirmed_file_ids": ["uuid", "uuid"]
}
```

サーバーは削除前に現在のパス、存在状態、登録ライブラリ、ゴミ箱移動可否を再検証する。

レスポンスは共通操作結果とする。

ゴミ箱移動失敗時は完全削除しない。

片方のみ削除する場合は、`confirmed_file_ids`に削除対象ファイルを明示する。

## 10. ジョブ

### 10.1 ジョブ一覧

```http
GET /api/v1/jobs
```

フィルター:

- `type`
- `status`
- ライブラリまたは対象リソース

### 10.2 ジョブ詳細

```http
GET /api/v1/jobs/{job_id}
```

レスポンス例:

```json
{
  "id": "uuid",
  "type": "embedding",
  "status": "running",
  "progress": {
    "processed": 120,
    "total": 500,
    "success": 118,
    "failed": 2
  },
  "started_at": "2027-01-01T12:00:00Z",
  "completed_at": null,
  "error": null
}
```

ジョブ種別:

- `library_scan`
- `thumbnail_generation`
- `embedding`
- `database_backup`
- `database_restore`

ジョブ状態:

- `queued`
- `running`
- `paused`
- `completed`
- `partial`
- `failed`
- `cancelled`

### 10.3 ジョブ取消

```http
POST /api/v1/jobs/{job_id}/cancel
```

取消可能なジョブだけを取消し、既に完了したファイルの処理結果は保持する。

### 10.4 ジョブ再試行

```http
POST /api/v1/jobs/{job_id}/retry
```

失敗した対象だけを再試行するか、ジョブ全体を再試行するかをレスポンスで選択できるようにする。

## 11. DBバックアップ・復元

### 11.1 バックアップ作成

```http
POST /api/v1/database/backups
```

```json
{
  "destination": "/Users/example/Backups/reminiscence"
}
```

レスポンスはジョブまたはバックアップレコードを返す。

バックアップ対象はDBだけとし、画像原本は含めない。

### 11.2 バックアップ一覧

```http
GET /api/v1/database/backups
```

### 11.3 復元プレビュー

```http
POST /api/v1/database/restores/preview
```

```json
{
  "backup_id": "uuid"
}
```

バックアップの整合性、スキーマバージョン、作成日時、復元後差分候補を確認できるレスポンスを返す。

### 11.4 復元実行

```http
POST /api/v1/database/restores
```

```json
{
  "backup_id": "uuid",
  "confirmed": true
}
```

復元は明示確認を必須とし、復元前の現在DBを安全なバックアップへ保存してから置換する。

## 12. エラーコード

| コード | 意味 |
|---|---|
| VALIDATION_ERROR | 入力検証失敗 |
| RESOURCE_NOT_FOUND | リソース不在 |
| FILE_NOT_PRESENT | ファイル不在 |
| VOLUME_UNAVAILABLE | 外付けボリューム切断 |
| PAIR_CONFLICT | 複数Photoまたは複数ファイルとの競合 |
| PAIR_NOT_FOUND | ペア未存在 |
| MANUAL_PAIR_LOCKED | 手動ペアまたは解除済み状態との競合 |
| TRASH_FAILED | ゴミ箱移動失敗 |
| PERMISSION_DENIED | アクセス権限不足 |
| SIDECAR_DELETE_BLOCKED | サイドカー削除要求を拒否 |
| JOB_NOT_CANCELLABLE | 実行中で取消不能 |
| DB_BUSY | DBロック競合 |
| DB_INTEGRITY_FAILED | DB整合性検査失敗 |
| BACKUP_FAILED | バックアップ失敗 |
| RESTORE_FAILED | 復元失敗 |
| EMBEDDING_FAILED | 特徴量生成失敗 |
| IMAGE_PROCESSING_FAILED | サムネイルまたはプレビュー処理失敗 |

## 13. 競合制御

更新処理には楽観的ロックまたは更新時刻を利用する。

利用者が編集中にファイルが移動・削除された場合:

- `409 CONFLICT`または操作結果の競合項目を返す。
- アプリ編集値を無断で破棄しない。
- 再スキャン候補として保持する。

ペア競合時は自動確定せず候補またはエラーとして返す。

## 14. セキュリティとパス検証

- 登録ライブラリ配下または利用者が明示許可したボリュームだけを対象にする。
- パストラバーサルを拒否する。
- シンボリックリンク先を削除対象へ含めない。
- サイドカーを削除対象へ含めない。
- `/original`へのアクセスは本当に必要な画面と実装方式を検証する。
- APIはローカルバインド範囲またはそれに準ずるアクセス制御を優先する。
