# 写真管理Webアプリ ドメイン・データモデル設計書

作成日: 2027-01-01
ステータス: 初版ドラフト
根拠資料:

- `docs/design-handoff.md`
- `docs/requirements.md`
- `docs/architecture.md`

## 1. 設計目的

本書は、表示上の「写真」と物理ファイルを分離し、NEF/JPEGの関連付け、削除、再スキャン、Finder復元を一貫して扱うためのモデルを定義する。

主原則:

- 写真原本をアプリ編集で変更しない。
- 写真識別子と物理ファイル識別子を分離する。
- ファイルはパスだけでなく存在状態と内容識別子を持つ。
- 自動関連付けと手動関連付けを区別する。
- 削除済みファイルは、再スキャンや復元前に識別できる状態を保持する。
- PhysicalFileは利用者が登録したフォルダー内の既存ファイルを参照し、アプリへ原本を移動・コピーしない。

## 2. ドメインエンティティ

### 2.1 Library

登録フォルダーを表す。

| 項目 | 型 | 説明 |
|---|---|---|
| id | UUID | ライブラリ識別子 |
| root_path | TEXT | 登録フォルダーの絶対パス |
| display_name | TEXT | 表示名 |
| scan_status | enum | 未スキャン、スキャン中、完了、失敗、切断 |
| last_scanned_at | timestamp | 最終スキャン時刻 |

### 2.2 Photo

利用者が選択・編集・検索する論理写真。

| 項目 | 型 | 説明 |
|---|---|---|
| id | UUID | 写真識別子 |
| preferred_file_id | UUID, nullable | 通常表示に使う代表ファイル |
| state | enum | active、missing、deleted、pending_review |
| favorite | boolean | 独立したお気に入りフラグ |
| title | TEXT, nullable | アプリ編集タイトル |
| description | TEXT, nullable | アプリ編集説明 |
| keywords | JSON/TEXT | アプリ編集キーワード |
| created_at | timestamp | レコード作成時刻 |
| updated_at | timestamp | レコード更新時刻 |

1つのPhotoは最大でNEF 1件、JPEG 1件を原則として関連付ける。片方のみは単独ファイルとして有効。

### 2.3 PhysicalFile

実ファイルを表す。パス移動・改名・復元を扱うため、写真とは別に管理する。

| 項目 | 型 | 説明 |
|---|---|---|
| id | UUID | 物理ファイル識別子 |
| library_id | UUID | 所属ライブラリ |
| absolute_path | TEXT | 現在認識している絶対パス |
| format | enum | jpeg、nef、unsupported |
| sidecar_status | enum | 不適用、候補あり、未確認 |
| state | enum | present、missing、deleted |
| content_hash | BLOB, nullable | 実ファイルの内容ハッシュ |
| size_bytes | integer | ファイルサイズ |
| modified_at | timestamp | ファイル更新時刻 |
| first_seen_at | timestamp | 初回検出時刻 |
| last_seen_at | timestamp | 最終検出時刻 |

content_hashは正確な移動・改名検出と再関連付けに使用する。計算コストはスキャン時に実測する。

### 2.4 PhotoFileLink

PhotoとPhysicalFileの関連付け。

| 項目 | 型 | 説明 |
|---|---|---|
| photo_id | UUID | 写真識別子 |
| file_id | UUID | ファイル識別子 |
| role | enum | representative、raw、secondary |
| match_type | enum | exact_name、manual、manual_override、single |
| state | enum | linked、unlinked、candidate |
| priority | integer | 表示・選択優先順位 |
| source | enum | scanner、user |
| updated_at | timestamp | 更新時刻 |

roleとmatch_typeは別の概念とする。

- role: 写真内での役割
- match_type: 関連付けの根拠
- source: 自動スキャンまたは利用者操作

### 2.5 PairCandidate

曖昧なNEF/JPEG関連付け候補。

| 項目 | 型 | 説明 |
|---|---|---|
| id | UUID | 候補識別子 |
| nef_file_id | UUID | 候補のNEF |
| jpeg_file_id | UUID | 候補のJPEG |
| confidence | enum | exact、same_folder_name、ambiguous |
| reason | TEXT | 候補理由 |
| status | enum | pending、approved、rejected |

同フォルダー・拡張子除外ファイル名完全一致以外は、原則としてcandidateとして保持し、自動確定しない。

### 2.6 ExternalMetadata

読み取った画像メタデータ。原本からは再生成可能なためSQLiteへキャッシュする。

| 項目 | 型 | 説明 |
|---|---|---|
| file_id | UUID | 対象ファイル |
| captured_at | timestamp, nullable | 撮影日時 |
| camera_make | TEXT, nullable | メーカー |
| camera_model | TEXT, nullable | カメラ |
| lens | TEXT, nullable | レンズ |
| orientation | integer, nullable | 表示向き |
| extracted_at | timestamp | 抽出時刻 |
| extraction_status | enum | ok、missing、failed |
| extraction_error | TEXT, nullable | 失敗理由 |

画像からの読み取り値とアプリ編集値は分離する。編集項目と優先順位は未確定で、実装時に明示する。

### 2.7 SimilarityAsset

類似検索用の特徴量または処理状態。

| 項目 | 型 | 説明 |
|---|---|---|
| photo_id | UUID | 対象写真 |
| model_id | TEXT | モデル識別子 |
| embedding | BLOB/TABLE | 特徴量 |
| status | enum | pending、processing、complete、failed |
| error | TEXT, nullable | 処理失敗理由 |
| generated_at | timestamp, nullable | 完了時刻 |

保存形式はSQLiteテーブルまたは専用ファイルとし、検索速度とバックアップ要件を検証後に確定する。

### 2.8 BackupRecord

DBバックアップの作成記録。

| 項目 | 型 | 説明 |
|---|---|---|
| id | UUID | バックアップ識別子 |
| path | TEXT | バックアップファイルパス |
| created_at | timestamp | 作成時刻 |
| status | enum | complete、failed |
| validation_status | enum | unverified、valid、invalid |
| original_db_hash | TEXT, nullable | 元DBの識別用ハッシュ |

## 3. 主キーと識別戦略

### 3.1 写真識別子

Photo.idは論理写真の安定した識別子とする。

- 同一フォルダー内の同名ファイルペアをスキャン時に1つのPhotoへ紛らわしなく関連付ける。
- 移動・改名後も可能な限りPhotoとPhysicalFileの紐づきを保持する。
- ペアが解除された場合、元Photoは残すか、片方を別Photoへ分割するかを明示した移行規則で処理する。

初期実装では、ペア解除時は各PhysicalFileごとに個別Photoを作成し、元Photoの編集値は代表ファイル側へ継承する案を採用する。

### 3.2 ファイル識別子

PhysicalFile.idは物理ファイルの安定した識別子とする。再スキャンでは次の優先順位で対応付ける。

1. 既知パスと完全一致
2. content_hash一致
3. 拡張子・名前・フォルダー・更新時刻を利用した候補一致
4. 候補なし

候補一致で曖昧な場合は自動確定せず候補レコードへ保存する。

## 4. ペア判定ルール

### 4.1 自動ペア

以下を満たす場合に自動ペアとする。

- 同一フォルダー
- ファイル名の拡張子を除いた部分が完全一致
- 対応するNEFとJPEGがそれぞれ1件

ただし、以下は自動確定しない。

- 同名候補が複数ある
- 大文字小文字が異なる
- 別フォルダーに存在する
- 既存の手動解除状態がある
- 同じファイルが既に別Photoへ関連付けられている

### 4.2 手動ペア

利用者は任意のNEF/JPEGペアを作成できる。手動関連付けは次の再スキャンでも優先する。

手動解除は以下を保存する。

- 対象のPhotoまたはファイルペア
- 解除時刻
- 再スキャン時に自動復活しないマーカー

解除済みペアを再スキャンで再関連付けしないルールは、特定のフォルダー・ファイル名ペアに対して有効とする。

## 5. 代表画像

通常はJPEGをrepresentativeにする。

優先順位:

1. 現在リンクがある有効JPEG
2. NEF埋め込みプレビュー
3. 単独JPEG
4. 処理不能の場合は未処理・エラー表示

NEF埋め込みプレビューは現像画像ではないため、画面とメタデータで区別する。

## 6. 状態遷移

### 6.1 PhysicalFile

```text
present
  -> missing (通常スキャンで見つからない)
  -> deleted (ゴミ箱移動成功)

missing
  -> present (再スキャンで再発見)
  -> excluded (通常一覧から除外)
```

ゴミ箱へ移動したファイルはdeletedとして保持し、再スキャンでFinder復元された場合は新しいpresent状態へ移行できる。
移動・改名・復元候補を利用者承認状態として保持しない。再スキャン時に一致する既存写真へリンクを更新するか、新しいPhysicalFileとして登録する。

### 6.2 Photo

```text
active
  -> pending_review (NEF/JPEGペア候補が曖昧)
  -> missing (関連ファイルが一時的に見つからない)
  -> deleted (関連する全ファイルが削除済み)

pending_review
  -> active (候補承認または再スキャンで自動解決)

missing
  -> active (ファイル再発見)
  -> deleted (利用者削除またはすべてのファイルが削除済み)
```

片方のみ削除した場合、残存ファイルがあるPhotoはactiveまたはpending_reviewとし、deleted_photoへ更新しない。

### 6.3 SimilarityAsset

```text
pending
  -> processing
  -> complete
  -> failed

failed
  -> pending (再試行)

processing
  -> pending (中断)
```

中断時は再開可能な箇所または再計算対象をジョブが保持する。

## 7. 削除モデル

削除操作は、対象Photoではなく対象PhysicalFileへ展開する。

### 7.1 通常削除

- ペアPhotoを削除する場合、NEFとJPEGの両方を候補として提示する。
- ファイルごとにゴミ箱へ移動する。
- 移動成功時はPhysicalFile.state=deletedへ更新する。
- 移動失敗時はpresentまたはmissingを維持し、失敗理由を返す。
- 一つのファイルのみ成功した場合、Photoは片方残存状態へ更新する。
- 完全削除へ自動切り替えない。

### 7.2 片方のみ削除

片方のみ削除する操作は設計候補として残し、実装時に確認する。

- 削除対象を明示的に選択する。
- 残存ファイルを新しい代表画像へ設定する。
- 元Photoとの編集メタデータを残存写真へ継承する。
- ペア解除履歴を記録する。

### 7.3 削除結果

操作ごとにファイル単位の結果を保持する。

| 項目 | 値 |
|---|---|
| file_id | 対象ファイル |
| path | 削除時のパス |
| status | success、failed、skipped |
| reason_code | not_found、trash_failed、permission_denied等 |
| trash_result | moved、not_moved |

## 8. 移動・改名・復元モデル

### 8.1 移動・改名検出

再スキャン時に次の優先順位で照合する。

1. 既知の絶対パス
2. 完全一致するcontent_hash
3. 同フォルダー・類似ファイル名
4. 候補なし

1または2で確定できる場合、既存の論理Photoのメタデータとお気に入りを維持し、PhysicalFileのパスを更新する。
手動ペア情報も維持できる場合は維持する。
一致根拠がない場合は、既存ファイルを削除または変更前の状態として扱い、新しいPhysicalFileとして登録する。
移動・改名の承認画面や候補レコードは設けない。

### 8.2 Finder復元

ゴミ箱から復元されたファイルは再スキャンで新しいpresentファイルとして再認識できる。

- 既存PhysicalFileと一意に一致する場合は現在のパスへ復帰させる。
- 一致根拠がない場合は新しいPhysicalFileとして登録する。
- 利用者承認は不要で、復元後のメタデータ・お気に入りの扱いは一致判定の基準に従う。

## 9. 一括編集モデル

一括編集は操作単位ではなく写真単位の結果を保持する。

初期方針:

- デフォルトは部分成功を許容する。
- メタデータ項目ごとに検証を行う。
- 更新成功、更新失敗、対象外を区別する。
- トランザクションは項目または写真単位で扱う。

全体ロールバックを採用するかは要確認事項として残す。

## 10. 不変条件

実装・テストで常に満たすべき不変条件:

1. 1つのPhysicalFileは同時に複数のPhotoへ関連付けない。
2. active Photoには少なくとも1つのpresent PhysicalFileを持つ。
3. deleted Photoにはpresent PhysicalFileを持たない。
4. representativeはpresentかつPhotoに関連付けられたPhysicalFileである。
5. 手動解除済みペアは自動スキャンで再リンクしない。
6. 削除操作でサイドカーをPhysicalFile対象へ含めない。
7. ゴミ箱移動失敗時にstate=deletedへ変更しない。
8. 曖昧なファイル対応付けを自動確定しない。
