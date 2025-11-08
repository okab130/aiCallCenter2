# LineBotを使ったコールセンターシステム データモデル設計書

## 概要

LineBotを使ったコールセンターにおける問い合わせ対応業務を管理するシステムのデータモデル設計

### 実装するテーブル

**マスタテーブル**
1. customers - 顧客マスタ 
2. users - ユーザ管理 
3. categories - 問い合わせカテゴリマスタ 
4. products - 製品・サービスマスタ 

**トランザクションテーブル**
5. inquiries - 問い合わせ管理 
6. inquiry_responses - 対応履歴 
7. inquiry_assignments - 担当者割当履歴 
8. sla_metrics - SLAメトリクス 
---

## テーブル一覧

### マスタテーブル
1. customers - 顧客マスタ
2. users - ユーザ管理（オペレーター・管理者）
3. categories - 問い合わせカテゴリマスタ
4. products - 製品・サービスマスタ

### トランザクションテーブル
5. inquiries - 問い合わせ管理
6. inquiry_responses - 対応履歴
7. file_uploads - アップロード管理
8. inquiry_assignments - 担当者割当履歴
9. inquiry_transfers - エスカレーション・転送履歴
10. sla_metrics - SLA（Service Level Agreement）メトリクス

---

## テーブル定義

### 1. customers（顧客マスタ）

顧客の基本情報を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| customer_id | 顧客ID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| line_user_id | LINE ユーザID | VARCHAR(100) | NOT NULL | - | LINE固有のユーザ識別子（一意制約） |
| display_name | 表示名 | VARCHAR(100) | NULL | - | LINEプロフィールから取得した名前 |
| email | メールアドレス | VARCHAR(255) | NULL | - | 顧客のメールアドレス |
| phone_number | 電話番号 | VARCHAR(20) | NULL | - | ハイフンなし形式推奨 |
| company_name | 会社名 | VARCHAR(200) | NULL | - | 法人顧客の場合 |
| customer_type | 顧客タイプ | ENUM('individual', 'corporate') | NOT NULL | 'individual' | 個人/法人区分 |
| customer_status | 顧客ステータス | ENUM('active', 'inactive', 'blocked') | NOT NULL | 'active' | アクティブ/非アクティブ/ブロック |
| registration_source | 登録経路 | VARCHAR(50) | NULL | - | LINE/Web/App等 |
| tags | タグ | JSON | NULL | - | 顧客セグメント用タグ（配列） |
| notes | 備考 | TEXT | NULL | - | 顧客に関する特記事項 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |
| last_inquiry_at | 最終問い合わせ日時 | TIMESTAMP | NULL | - | 最後に問い合わせした日時 |

**インデックス**
- PRIMARY KEY (customer_id)
- UNIQUE INDEX idx_line_user_id (line_user_id)
- INDEX idx_customer_status (customer_status)
- INDEX idx_email (email)

---

### 2. users（ユーザ管理）

コールセンターのオペレーターや管理者を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| user_id | ユーザID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| username | ユーザ名 | VARCHAR(50) | NOT NULL | - | ログイン用ユーザ名（一意制約） |
| email | メールアドレス | VARCHAR(255) | NOT NULL | - | ログイン・通知用（一意制約） |
| password_hash | パスワードハッシュ | VARCHAR(255) | NOT NULL | - | bcryptなどでハッシュ化 |
| full_name | 氏名 | VARCHAR(100) | NOT NULL | - | フルネーム |
| role | 役割 | ENUM('operator', 'supervisor', 'admin') | NOT NULL | 'operator' | オペレーター/スーパーバイザー/管理者 |
| department | 部署 | VARCHAR(100) | NULL | - | 所属部署 |
| skill_level | スキルレベル | TINYINT | NULL | - | 1-5段階のスキル評価 |
| specialties | 専門分野 | JSON | NULL | - | 得意なカテゴリのIDリスト |
| max_concurrent_inquiries | 最大同時対応数 | INT | NOT NULL | 5 | 同時に対応可能な問い合わせ数 |
| is_active | アクティブフラグ | BOOLEAN | NOT NULL | TRUE | アカウント有効/無効 |
| is_online | オンラインフラグ | BOOLEAN | NOT NULL | FALSE | 現在オンライン状態か |
| last_login_at | 最終ログイン日時 | TIMESTAMP | NULL | - | 最後にログインした日時 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (user_id)
- UNIQUE INDEX idx_username (username)
- UNIQUE INDEX idx_email (email)
- INDEX idx_role_active (role, is_active)
- INDEX idx_online (is_online)

---

### 3. categories（問い合わせカテゴリマスタ）

問い合わせの分類を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| category_id | カテゴリID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| parent_category_id | 親カテゴリID | BIGINT | NULL | - | 階層構造用（自己参照外部キー） |
| category_name | カテゴリ名 | VARCHAR(100) | NOT NULL | - | カテゴリの名称 |
| category_code | カテゴリコード | VARCHAR(50) | NOT NULL | - | システム用コード（一意制約） |
| description | 説明 | TEXT | NULL | - | カテゴリの詳細説明 |
| display_order | 表示順序 | INT | NOT NULL | 0 | 表示時のソート順 |
| is_active | アクティブフラグ | BOOLEAN | NOT NULL | TRUE | 使用中/非使用 |
| sla_response_minutes | SLA応答時間（分） | INT | NULL | - | このカテゴリの目標応答時間 |
| sla_resolution_hours | SLA解決時間（時間） | INT | NULL | - | このカテゴリの目標解決時間 |
| auto_assign_enabled | 自動割当有効 | BOOLEAN | NOT NULL | TRUE | 自動割当を行うか |
| priority_level | 優先度レベル | ENUM('low', 'medium', 'high', 'urgent') | NOT NULL | 'medium' | デフォルト優先度 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (category_id)
- UNIQUE INDEX idx_category_code (category_code)
- INDEX idx_parent_category (parent_category_id)
- INDEX idx_active_order (is_active, display_order)

---

### 4. products（製品・サービスマスタ）

取り扱う製品やサービスを管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| product_id | 製品ID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| product_code | 製品コード | VARCHAR(50) | NOT NULL | - | 製品識別コード（一意制約） |
| product_name | 製品名 | VARCHAR(200) | NOT NULL | - | 製品・サービス名 |
| product_type | 製品タイプ | ENUM('product', 'service', 'subscription') | NOT NULL | 'product' | 製品/サービス/サブスクリプション |
| category_id | カテゴリID | BIGINT | NULL | - | 問い合わせカテゴリとの紐付け |
| description | 説明 | TEXT | NULL | - | 製品の詳細説明 |
| version | バージョン | VARCHAR(50) | NULL | - | 製品バージョン |
| release_date | リリース日 | DATE | NULL | - | 製品リリース日 |
| end_of_support_date | サポート終了日 | DATE | NULL | - | サポート終了予定日 |
| is_active | アクティブフラグ | BOOLEAN | NOT NULL | TRUE | 現在提供中か |
| support_url | サポートURL | VARCHAR(500) | NULL | - | 製品サポートページURL |
| faq_url | FAQ URL | VARCHAR(500) | NULL | - | よくある質問ページURL |
| manual_url | マニュアルURL | VARCHAR(500) | NULL | - | マニュアルURL |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (product_id)
- UNIQUE INDEX idx_product_code (product_code)
- INDEX idx_category (category_id)
- INDEX idx_active (is_active)

---

### 5. inquiries（問い合わせ管理）

顧客からの問い合わせを管理するメインテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| inquiry_id | 問い合わせID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| inquiry_number | 問い合わせ番号 | VARCHAR(50) | NOT NULL | - | 表示用の問い合わせ番号（一意、INQ-YYYYMMDD-XXXX形式） |
| customer_id | 顧客ID | BIGINT | NOT NULL | - | 外部キー: customers |
| category_id | カテゴリID | BIGINT | NULL | - | 外部キー: categories |
| product_id | 製品ID | BIGINT | NULL | - | 外部キー: products |
| assigned_user_id | 担当ユーザID | BIGINT | NULL | - | 外部キー: users |
| subject | 件名 | VARCHAR(200) | NOT NULL | - | 問い合わせの件名 |
| description | 内容 | TEXT | NOT NULL | - | 問い合わせの詳細内容 |
| status | ステータス | ENUM('new', 'assigned', 'in_progress', 'pending', 'resolved', 'closed', 'reopened') | NOT NULL | 'new' | 問い合わせの状態 |
| priority | 優先度 | ENUM('low', 'medium', 'high', 'urgent') | NOT NULL | 'medium' | 優先度 |
| channel | 問い合わせ経路 | ENUM('line', 'email', 'phone', 'web', 'chat') | NOT NULL | 'line' | 受付チャネル |
| sentiment | 感情分析 | ENUM('positive', 'neutral', 'negative') | NULL | - | AI分析による顧客感情 |
| is_escalated | エスカレーション済み | BOOLEAN | NOT NULL | FALSE | 上位者へエスカレーション済みか |
| satisfaction_rating | 満足度評価 | TINYINT | NULL | - | 1-5の満足度スコア |
| satisfaction_comment | 満足度コメント | TEXT | NULL | - | 満足度評価のコメント |
| first_response_at | 初回応答日時 | TIMESTAMP | NULL | - | オペレーターが最初に応答した日時 |
| resolved_at | 解決日時 | TIMESTAMP | NULL | - | 問題が解決した日時 |
| closed_at | 完了日時 | TIMESTAMP | NULL | - | 問い合わせをクローズした日時 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 問い合わせ受付日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (inquiry_id)
- UNIQUE INDEX idx_inquiry_number (inquiry_number)
- INDEX idx_customer (customer_id)
- INDEX idx_assigned_user (assigned_user_id)
- INDEX idx_status_priority (status, priority)
- INDEX idx_category (category_id)
- INDEX idx_created_at (created_at)
- INDEX idx_status_created (status, created_at)

---

### 6. inquiry_responses（対応履歴）

問い合わせに対するやり取りの履歴を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| response_id | 応答ID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| inquiry_id | 問い合わせID | BIGINT | NOT NULL | - | 外部キー: inquiries |
| user_id | ユーザID | BIGINT | NULL | - | 外部キー: users（NULLは顧客からの応答） |
| response_type | 応答タイプ | ENUM('customer', 'operator', 'system', 'ai') | NOT NULL | 'operator' | 応答者の種別 |
| message | メッセージ | TEXT | NOT NULL | - | 応答内容 |
| message_format | メッセージ形式 | ENUM('text', 'html', 'markdown') | NOT NULL | 'text' | メッセージのフォーマット |
| is_internal_note | 内部メモフラグ | BOOLEAN | NOT NULL | FALSE | 顧客に非公開のメモか |
| is_auto_response | 自動応答フラグ | BOOLEAN | NOT NULL | FALSE | 自動応答（AI/Bot）か |
| sentiment | 感情分析 | ENUM('positive', 'neutral', 'negative') | NULL | - | AI分析による感情スコア |
| read_by_customer | 顧客既読フラグ | BOOLEAN | NOT NULL | FALSE | 顧客が既読したか |
| read_at | 既読日時 | TIMESTAMP | NULL | - | 既読になった日時 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 応答日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (response_id)
- INDEX idx_inquiry (inquiry_id)
- INDEX idx_user (user_id)
- INDEX idx_created_at (created_at)
- INDEX idx_inquiry_created (inquiry_id, created_at)

---

### 7. file_uploads（アップロードファイル管理）

問い合わせに関連するファイルを管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| file_id | ファイルID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| inquiry_id | 問い合わせID | BIGINT | NOT NULL | - | 外部キー: inquiries |
| response_id | 応答ID | BIGINT | NULL | - | 外部キー: inquiry_responses |
| uploaded_by_user_id | アップロードユーザID | BIGINT | NULL | - | 外部キー: users（NULLは顧客） |
| uploaded_by_customer_id | アップロード顧客ID | BIGINT | NULL | - | 外部キー: customers |
| file_name | ファイル名 | VARCHAR(255) | NOT NULL | - | オリジナルのファイル名 |
| file_path | ファイルパス | VARCHAR(500) | NOT NULL | - | ストレージ上のパス |
| file_size | ファイルサイズ | BIGINT | NOT NULL | - | バイト単位 |
| mime_type | MIMEタイプ | VARCHAR(100) | NOT NULL | - | ファイルのMIMEタイプ |
| file_type | ファイル種別 | ENUM('image', 'document', 'video', 'audio', 'other') | NOT NULL | 'other' | ファイルの種類 |
| storage_type | ストレージタイプ | ENUM('local', 's3', 'azure', 'gcs') | NOT NULL | 'local' | 保存先の種類 |
| is_scanned | ウイルススキャン済み | BOOLEAN | NOT NULL | FALSE | ウイルススキャン完了フラグ |
| scan_result | スキャン結果 | ENUM('clean', 'infected', 'error') | NULL | - | ウイルススキャン結果 |
| download_count | ダウンロード回数 | INT | NOT NULL | 0 | ダウンロードされた回数 |
| expires_at | 有効期限 | TIMESTAMP | NULL | - | ファイルの保持期限 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | アップロード日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (file_id)
- INDEX idx_inquiry (inquiry_id)
- INDEX idx_response (response_id)
- INDEX idx_created_at (created_at)
- INDEX idx_expires_at (expires_at)

---

### 8. inquiry_assignments（担当者割当履歴）

問い合わせの担当者割当の履歴を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| assignment_id | 割当ID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| inquiry_id | 問い合わせID | BIGINT | NOT NULL | - | 外部キー: inquiries |
| assigned_to_user_id | 割当先ユーザID | BIGINT | NOT NULL | - | 外部キー: users |
| assigned_by_user_id | 割当実行ユーザID | BIGINT | NULL | - | 外部キー: users（NULLは自動割当） |
| assignment_type | 割当タイプ | ENUM('auto', 'manual', 'escalation', 'transfer') | NOT NULL | 'manual' | 割当方法 |
| assignment_reason | 割当理由 | VARCHAR(500) | NULL | - | 割当の理由・コメント |
| is_active | アクティブフラグ | BOOLEAN | NOT NULL | TRUE | 現在の担当者か |
| accepted_at | 受諾日時 | TIMESTAMP | NULL | - | 担当者が受諾した日時 |
| completed_at | 完了日時 | TIMESTAMP | NULL | - | 対応完了日時 |
| created_at | 割当日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 割当実行日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (assignment_id)
- INDEX idx_inquiry (inquiry_id)
- INDEX idx_assigned_to (assigned_to_user_id)
- INDEX idx_active (is_active)
- INDEX idx_inquiry_active (inquiry_id, is_active)

---

### 9. inquiry_transfers（エスカレーション・転送履歴）

問い合わせのエスカレーションや部署間転送の履歴を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| transfer_id | 転送ID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| inquiry_id | 問い合わせID | BIGINT | NOT NULL | - | 外部キー: inquiries |
| from_user_id | 転送元ユーザID | BIGINT | NOT NULL | - | 外部キー: users |
| to_user_id | 転送先ユーザID | BIGINT | NULL | - | 外部キー: users |
| from_category_id | 転送元カテゴリID | BIGINT | NULL | - | 外部キー: categories |
| to_category_id | 転送先カテゴリID | BIGINT | NULL | - | 外部キー: categories |
| transfer_type | 転送タイプ | ENUM('escalation', 'transfer', 'reassign') | NOT NULL | 'transfer' | エスカレーション/転送/再割当 |
| transfer_reason | 転送理由 | VARCHAR(500) | NOT NULL | - | 転送の理由 |
| notes | 備考 | TEXT | NULL | - | 引継ぎメモ |
| urgency_level | 緊急度 | ENUM('normal', 'urgent', 'critical') | NOT NULL | 'normal' | 転送時の緊急度 |
| acknowledged_at | 確認日時 | TIMESTAMP | NULL | - | 転送先が確認した日時 |
| created_at | 転送日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 転送実行日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | レコード更新日時 |

**インデックス**
- PRIMARY KEY (transfer_id)
- INDEX idx_inquiry (inquiry_id)
- INDEX idx_from_user (from_user_id)
- INDEX idx_to_user (to_user_id)
- INDEX idx_created_at (created_at)

---

### 10. sla_metrics（SLAメトリクス）

SLA（サービスレベル合意）の達成状況を管理するテーブル

| 項目名 | 日本語名 | データタイプ | NULL | デフォルト | 補足 |
|--------|----------|--------------|------|-----------|------|
| metric_id | メトリクスID | BIGINT | NOT NULL | AUTO_INCREMENT | 主キー |
| inquiry_id | 問い合わせID | BIGINT | NOT NULL | - | 外部キー: inquiries（一意制約） |
| category_id | カテゴリID | BIGINT | NULL | - | 外部キー: categories |
| sla_response_target_minutes | SLA応答目標（分） | INT | NULL | - | 目標初回応答時間 |
| sla_resolution_target_hours | SLA解決目標（時間） | INT | NULL | - | 目標解決時間 |
| actual_first_response_minutes | 実際の初回応答時間（分） | INT | NULL | - | 実際にかかった初回応答時間 |
| actual_resolution_hours | 実際の解決時間（時間） | DECIMAL(10,2) | NULL | - | 実際にかかった解決時間 |
| response_sla_met | 応答SLA達成 | BOOLEAN | NULL | - | 初回応答SLAを達成したか |
| resolution_sla_met | 解決SLA達成 | BOOLEAN | NULL | - | 解決SLAを達成したか |
| response_breach_minutes | 応答超過時間（分） | INT | NULL | - | SLA超過した時間（負の値は余裕時間） |
| resolution_breach_hours | 解決超過時間（時間） | DECIMAL(10,2) | NULL | - | SLA超過した時間（負の値は余裕時間） |
| business_hours_only | 営業時間のみ計算 | BOOLEAN | NOT NULL | TRUE | 営業時間のみでSLA計算するか |
| pause_time_minutes | 一時停止時間（分） | INT | NOT NULL | 0 | 顧客待ち等で一時停止した時間 |
| total_handle_time_minutes | 総対応時間（分） | INT | NULL | - | オペレーターの総対応時間 |
| created_at | 登録日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | 更新日時 | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP ON UPDATE | 最終更新日時 |

**インデックス**
- PRIMARY KEY (metric_id)
- UNIQUE INDEX idx_inquiry (inquiry_id)
- INDEX idx_category (category_id)
- INDEX idx_response_sla (response_sla_met)
- INDEX idx_resolution_sla (resolution_sla_met)
- INDEX idx_created_at (created_at)

---

## 外部キー制約

```sql
-- customers
-- なし（最上位テーブル）

-- users
-- なし（最上位テーブル）

-- categories
ALTER TABLE categories
  ADD CONSTRAINT fk_categories_parent
  FOREIGN KEY (parent_category_id) REFERENCES categories(category_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- products
ALTER TABLE products
  ADD CONSTRAINT fk_products_category
  FOREIGN KEY (category_id) REFERENCES categories(category_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- inquiries
ALTER TABLE inquiries
  ADD CONSTRAINT fk_inquiries_customer
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_inquiries_category
  FOREIGN KEY (category_id) REFERENCES categories(category_id)
  ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT fk_inquiries_product
  FOREIGN KEY (product_id) REFERENCES products(product_id)
  ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT fk_inquiries_assigned_user
  FOREIGN KEY (assigned_user_id) REFERENCES users(user_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- inquiry_responses
ALTER TABLE inquiry_responses
  ADD CONSTRAINT fk_responses_inquiry
  FOREIGN KEY (inquiry_id) REFERENCES inquiries(inquiry_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_responses_user
  FOREIGN KEY (user_id) REFERENCES users(user_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- file_uploads
ALTER TABLE file_uploads
  ADD CONSTRAINT fk_files_inquiry
  FOREIGN KEY (inquiry_id) REFERENCES inquiries(inquiry_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_files_response
  FOREIGN KEY (response_id) REFERENCES inquiry_responses(response_id)
  ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT fk_files_user
  FOREIGN KEY (uploaded_by_user_id) REFERENCES users(user_id)
  ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT fk_files_customer
  FOREIGN KEY (uploaded_by_customer_id) REFERENCES customers(customer_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- inquiry_assignments
ALTER TABLE inquiry_assignments
  ADD CONSTRAINT fk_assignments_inquiry
  FOREIGN KEY (inquiry_id) REFERENCES inquiries(inquiry_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_assignments_assigned_to
  FOREIGN KEY (assigned_to_user_id) REFERENCES users(user_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_assignments_assigned_by
  FOREIGN KEY (assigned_by_user_id) REFERENCES users(user_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- inquiry_transfers
ALTER TABLE inquiry_transfers
  ADD CONSTRAINT fk_transfers_inquiry
  FOREIGN KEY (inquiry_id) REFERENCES inquiries(inquiry_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_transfers_from_user
  FOREIGN KEY (from_user_id) REFERENCES users(user_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_transfers_to_user
  FOREIGN KEY (to_user_id) REFERENCES users(user_id)
  ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT fk_transfers_from_category
  FOREIGN KEY (from_category_id) REFERENCES categories(category_id)
  ON DELETE SET NULL ON UPDATE CASCADE,
  ADD CONSTRAINT fk_transfers_to_category
  FOREIGN KEY (to_category_id) REFERENCES categories(category_id)
  ON DELETE SET NULL ON UPDATE CASCADE;

-- sla_metrics
ALTER TABLE sla_metrics
  ADD CONSTRAINT fk_sla_inquiry
  FOREIGN KEY (inquiry_id) REFERENCES inquiries(inquiry_id)
  ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT fk_sla_category
  FOREIGN KEY (category_id) REFERENCES categories(category_id)
  ON DELETE SET NULL ON UPDATE CASCADE;
```

---

## 主要なビジネスルール

### 問い合わせステータス遷移
- new → assigned → in_progress → resolved → closed
- pending: 顧客からの追加情報待ち
- reopened: クローズ後に再オープン

### SLA計算ルール
- 営業時間: 平日9:00-18:00（business_hours_onlyがTRUEの場合）
- 初回応答時間: 問い合わせ受付から最初のオペレーター応答まで
- 解決時間: 問い合わせ受付から解決（resolved）まで
- 一時停止時間は除外（顧客からの返信待ち等）

### 自動割当ルール
- オペレーターのスキルレベルと専門分野を考慮
- 現在の同時対応数を確認
- オンラインステータスのオペレーターのみ
- カテゴリの優先度に基づく割当

### ファイル管理ルール
- アップロード後は必ずウイルススキャン実施
- 有効期限を設定し、自動削除
- 画像は自動でサムネイル生成を推奨

---

## 補足事項

### セキュリティ考慮事項
- パスワードは必ずハッシュ化（bcrypt推奨）
- 個人情報（メール、電話番号）は暗号化を検討
- アクセスログの記録を別テーブルで管理推奨
- ファイルアップロードは厳格なバリデーション必須

### パフォーマンス最適化
- 頻繁に検索される項目にインデックス設定済み
- 大量データが蓄積されるテーブルは定期的なパーティショニング検討
- 古いデータはアーカイブテーブルへ移動を推奨

### 将来的な拡張性
- タグ機能（JSON型）で柔軟なカテゴライズ
- 感情分析フィールドでAI活用の準備
- マルチチャネル対応（LINE以外も追加可能）
- 多言語対応の場合は翻訳テーブル追加を検討

---

## LINE連携の実装ガイド

### LINEユーザIDとの紐付け方法

#### 1. LINE Webhook受信時の処理フロー

```javascript
// Webhook エンドポイント
app.post('/webhook/line', async (req, res) => {
  const events = req.body.events;
  
  for (const event of events) {
    if (event.type === 'message') {
      await handleMessage(event);
    } else if (event.type === 'follow') {
      await handleFollow(event);
    }
  }
  
  res.status(200).send('OK');
});

// メッセージ受信処理
async function handleMessage(event) {
  const lineUserId = event.source.userId;
  
  // 顧客の取得または作成（べき等性を保証）
  const customer = await getOrCreateCustomer(lineUserId);
  
  // 問い合わせの作成
  await createInquiry(customer.customer_id, event.message);
}

// 友だち追加時の処理
async function handleFollow(event) {
  const lineUserId = event.source.userId;
  await getOrCreateCustomer(lineUserId);
}
```

#### 2. 顧客情報の取得・作成（べき等な実装）

```javascript
async function getOrCreateCustomer(lineUserId) {
  // トランザクション開始
  const connection = await db.getConnection();
  await connection.beginTransaction();
  
  try {
    // 既存顧客を検索
    let [customer] = await connection.query(
      `SELECT customer_id, line_user_id, display_name, customer_status
       FROM customers 
       WHERE line_user_id = ?`,
      [lineUserId]
    );
    
    if (!customer) {
      // LINEプロフィール情報を取得
      const profile = await lineClient.getProfile(lineUserId);
      
      // 新規顧客を登録
      const [result] = await connection.query(
        `INSERT INTO customers (
          line_user_id, display_name, customer_type, 
          customer_status, registration_source, created_at
        ) VALUES (?, ?, 'individual', 'active', 'line', NOW())`,
        [lineUserId, profile.displayName]
      );
      
      customer = {
        customer_id: result.insertId,
        line_user_id: lineUserId,
        display_name: profile.displayName,
        customer_status: 'active'
      };
    }
    
    await connection.commit();
    return customer;
    
  } catch (error) {
    await connection.rollback();
    throw error;
  } finally {
    connection.release();
  }
}
```

#### 3. 問い合わせの自動生成

```javascript
async function createInquiry(customerId, message) {
  // 問い合わせ番号の生成
  const inquiryNumber = generateInquiryNumber(); // INQ-20250108-0001
  
  // AIによるカテゴリ分類（オプション）
  const categoryId = await classifyCategory(message.text);
  
  // 感情分析（オプション）
  const sentiment = await analyzeSentiment(message.text);
  
  const [result] = await db.query(
    `INSERT INTO inquiries (
      inquiry_number, customer_id, category_id, subject, 
      description, status, priority, channel, sentiment, created_at
    ) VALUES (?, ?, ?, ?, ?, 'new', 'medium', 'line', ?, NOW())`,
    [
      inquiryNumber,
      customerId,
      categoryId,
      extractSubject(message.text), // 最初の50文字等
      message.text,
      sentiment
    ]
  );
  
  const inquiryId = result.insertId;
  
  // 顧客からの最初のメッセージを応答履歴に記録
  await db.query(
    `INSERT INTO inquiry_responses (
      inquiry_id, user_id, response_type, message, 
      message_format, is_internal_note, created_at
    ) VALUES (?, NULL, 'customer', ?, 'text', FALSE, NOW())`,
    [inquiryId, message.text]
  );
  
  // 自動割当処理
  await autoAssignInquiry(inquiryId, categoryId);
  
  return inquiryId;
}
```

#### 4. LINE への返信送信

```javascript
async function sendLineReply(customerId, message) {
  // 顧客情報からLINE User IDを取得
  const [customer] = await db.query(
    'SELECT line_user_id FROM customers WHERE customer_id = ?',
    [customerId]
  );
  
  if (!customer?.line_user_id) {
    throw new Error('LINE User ID not found');
  }
  
  // LINE Messaging APIで送信
  await lineClient.pushMessage(customer.line_user_id, {
    type: 'text',
    text: message
  });
}

// オペレーターが応答を送信した時
async function handleOperatorResponse(inquiryId, userId, message) {
  // 問い合わせ情報と顧客情報を取得
  const [inquiry] = await db.query(
    `SELECT i.inquiry_id, i.customer_id, c.line_user_id
     FROM inquiries i
     JOIN customers c ON i.customer_id = c.customer_id
     WHERE i.inquiry_id = ?`,
    [inquiryId]
  );
  
  // 応答履歴に保存
  await db.query(
    `INSERT INTO inquiry_responses (
      inquiry_id, user_id, response_type, message, created_at
    ) VALUES (?, ?, 'operator', ?, NOW())`,
    [inquiryId, userId, message]
  );
  
  // LINEに送信
  await lineClient.pushMessage(inquiry.line_user_id, {
    type: 'text',
    text: message
  });
  
  // ステータス更新
  if (inquiry.status === 'new') {
    await updateInquiryStatus(inquiryId, 'in_progress');
  }
}
```

#### 5. 重複防止とエラーハンドリング

```javascript
// UNIQUE制約違反のハンドリング
async function safeCreateCustomer(lineUserId, profile) {
  try {
    const [result] = await db.query(
      `INSERT INTO customers (line_user_id, display_name, registration_source)
       VALUES (?, ?, 'line')`,
      [lineUserId, profile.displayName]
    );
    return result.insertId;
    
  } catch (error) {
    // 既に存在する場合（ER_DUP_ENTRY）
    if (error.code === 'ER_DUP_ENTRY') {
      const [existing] = await db.query(
        'SELECT customer_id FROM customers WHERE line_user_id = ?',
        [lineUserId]
      );
      return existing.customer_id;
    }
    throw error;
  }
}
```

#### 6. LINE Rich Menu との連携（オプション）

```javascript
// Rich Menuから特定のアクションを受信
app.post('/webhook/line', async (req, res) => {
  const event = req.body.events[0];
  
  if (event.type === 'postback') {
    const data = new URLSearchParams(event.postback.data);
    const action = data.get('action');
    
    const customer = await getOrCreateCustomer(event.source.userId);
    
    switch (action) {
      case 'new_inquiry':
        // 新規問い合わせフロー開始
        await startInquiryFlow(customer.customer_id, event.source.userId);
        break;
        
      case 'check_status':
        // 問い合わせ状況確認
        await sendInquiryStatus(customer.customer_id, event.source.userId);
        break;
        
      case 'faq':
        // FAQ表示
        await sendFAQ(event.source.userId);
        break;
    }
  }
  
  res.status(200).send('OK');
});
```

### データ整合性の保証

#### 1. 定期的な同期処理

```javascript
// LINEプロフィール情報の定期更新（日次バッチ）
async function syncLineProfiles() {
  const customers = await db.query(
    `SELECT customer_id, line_user_id 
     FROM customers 
     WHERE registration_source = 'line' 
     AND updated_at < DATE_SUB(NOW(), INTERVAL 7 DAY)`
  );
  
  for (const customer of customers) {
    try {
      const profile = await lineClient.getProfile(customer.line_user_id);
      
      await db.query(
        `UPDATE customers 
         SET display_name = ?, updated_at = NOW()
         WHERE customer_id = ?`,
        [profile.displayName, customer.customer_id]
      );
      
    } catch (error) {
      if (error.statusCode === 404) {
        // ブロックまたは友だち削除
        await db.query(
          `UPDATE customers 
           SET customer_status = 'inactive', updated_at = NOW()
           WHERE customer_id = ?`,
          [customer.customer_id]
        );
      }
    }
  }
}
```

#### 2. ブロック・友だち削除の検出

```javascript
// Webhook - unfollow イベント
async function handleUnfollow(event) {
  const lineUserId = event.source.userId;
  
  await db.query(
    `UPDATE customers 
     SET customer_status = 'inactive', updated_at = NOW()
     WHERE line_user_id = ?`,
    [lineUserId]
  );
}
```

### セキュリティ考慮事項

1. **LINE署名検証**: Webhookリクエストの正当性を必ず検証
2. **レート制限**: LINE API呼び出しの制限に注意
3. **個人情報保護**: LINE User IDは個人を特定できる情報として適切に管理
4. **アクセス制御**: オペレーターは自分の担当する問い合わせのみアクセス可能に
