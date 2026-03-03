# WordPressセキュリティ対策ガイド

## 📋 目次
1. [セキュリティ診断の実施](#セキュリティ診断の実施)
2. [WordPressのバージョン更新](#wordpressのバージョン更新)
3. [プラグインの脆弱性確認](#プラグインの脆弱性確認)
4. [サーバー設定の見直し](#サーバー設定の見直し)
5. [その他の重要な対策](#その他の重要な対策)

---

## 🔍 セキュリティ診断の実施

### 診断の頻度
- **推奨**: 3ヶ月ごと（最低でも半年に1回）
- **緊急時**: セキュリティインシデント発生時

### 診断項目チェックリスト

#### 1. 自動診断ツールの使用
- [ ] **WPScan** を使用した脆弱性スキャン
- [ ] **Wordfence Security** プラグインでの診断
- [ ] **Sucuri SiteCheck** での外部スキャン
- [ ] **Google Search Console** でのセキュリティ問題確認

#### 2. 手動チェック項目
- [ ] 不正なファイルの有無を確認
- [ ] データベースの異常な変更を確認
- [ ] アクセスログの異常なアクセスを確認
- [ ] 管理画面への不正ログイン試行を確認

### 診断ツールの使い方

#### WPScanの実行方法
```bash
# WPScanのインストール（Dockerを使用）
docker run -it --rm wpscanteam/wpscan --url https://your-site.com

# プラグインの脆弱性をスキャン
docker run -it --rm wpscanteam/wpscan --url https://your-site.com --enumerate p

# テーマの脆弱性をスキャン
docker run -it --rm wpscanteam/wpscan --url https://your-site.com --enumerate t
```

#### Wordfence Securityプラグインの設定
1. プラグインをインストール
2. 初回スキャンを実行
3. 自動スキャンのスケジュール設定（毎日推奨）
4. リアルタイム保護を有効化

---

## 🔄 WordPressのバージョン更新

### 更新の重要性
- 古いバージョンには既知の脆弱性が存在する可能性が高い
- セキュリティパッチは最新版に含まれる

### 更新手順

#### 1. 更新前の準備（必須）
- [ ] **データベースのバックアップ**を取得
- [ ] **ファイルのバックアップ**を取得
- [ ] メンテナンスモードを有効化（オプション）

#### 2. 更新の実行
- [ ] 管理画面 → ダッシュボード → 更新
- [ ] 「WordPressを更新」をクリック
- [ ] 更新完了を確認

#### 3. 更新後の確認
- [ ] サイトが正常に表示されるか確認
- [ ] 管理画面にアクセスできるか確認
- [ ] 主要な機能が動作するか確認
- [ ] エラーログを確認

### 自動更新の設定

#### wp-config.phpに追加
```php
// マイナーアップデートを自動化
define('WP_AUTO_UPDATE_CORE', true);

// セキュリティアップデートのみ自動化（推奨）
define('WP_AUTO_UPDATE_CORE', 'minor');
```

### 更新スケジュール
- **メジャーアップデート**: 手動で確認してから実施
- **マイナーアップデート**: 自動更新を推奨
- **セキュリティアップデート**: 即座に適用

---

## 🔌 プラグインの脆弱性確認

### 確認の頻度
- **推奨**: 毎週1回
- **最低**: 月に1回

### 確認手順

#### 1. インストール済みプラグインのリストアップ
- [ ] 管理画面 → プラグイン → インストール済みプラグイン
- [ ] 各プラグインのバージョンを記録

#### 2. 脆弱性情報の確認
- [ ] **WPScan Vulnerability Database** で確認
- [ ] **Wordfence Security** プラグインで確認
- [ ] プラグイン開発者の公式サイトで確認
- [ ] **CVE Database** で確認

#### 3. 不要なプラグインの削除
- [ ] 使用していないプラグインを削除
- [ ] 更新が停止しているプラグインを確認
- [ ] 脆弱性が報告されているプラグインを削除または更新

### プラグインの更新手順

#### 更新前
- [ ] バックアップを取得
- [ ] ステージング環境でテスト（可能な場合）

#### 更新実行
- [ ] 管理画面から一括更新または個別更新
- [ ] 更新ログを確認

#### 更新後
- [ ] サイトの動作確認
- [ ] プラグイン固有の機能をテスト

### 安全なプラグインの選び方
- [ ] 公式リポジトリからインストール
- [ ] 最終更新日が最近であることを確認
- [ ] 評価とレビューを確認
- [ ] アクティブインストール数を確認
- [ ] 開発者の対応状況を確認

---

## ⚙️ サーバー設定の見直し

### 確認項目

#### 1. ファイル権限の設定
```bash
# ディレクトリの権限（755）
find /path/to/wordpress -type d -exec chmod 755 {} \;

# ファイルの権限（644）
find /path/to/wordpress -type f -exec chmod 644 {} \;

# wp-config.phpの権限（600）
chmod 600 wp-config.php
```

#### 2. .htaccessの設定

##### ディレクトリブラウジングの無効化
```apache
Options -Indexes
```

##### PHPファイルの実行制限
```apache
# wp-content/uploads ディレクトリでPHP実行を禁止
<Directory /path/to/wordpress/wp-content/uploads>
    php_flag engine off
</Directory>
```

##### ファイル編集の無効化
```apache
# wp-config.phpへの直接アクセスを制限
<Files wp-config.php>
    order allow,deny
    deny from all
</Files>
```

#### 3. wp-config.phpのセキュリティ設定

##### データベース接続情報の保護
```php
// データベース名
define('DB_NAME', 'your_database_name');

// データベースユーザー名
define('DB_USER', 'your_username');

// データベースパスワード（強力なパスワードを使用）
define('DB_PASSWORD', 'your_strong_password');

// データベースホスト
define('DB_HOST', 'localhost');
```

##### セキュリティキーの設定
```php
// 必ずユニークな値を設定
define('AUTH_KEY',         'put your unique phrase here');
define('SECURE_AUTH_KEY',  'put your unique phrase here');
define('LOGGED_IN_KEY',    'put your unique phrase here');
define('NONCE_KEY',        'put your unique phrase here');
define('AUTH_SALT',        'put your unique phrase here');
define('SECURE_AUTH_SALT', 'put your unique phrase here');
define('LOGGED_IN_SALT',   'put your unique phrase here');
define('NONCE_SALT',       'put your unique phrase here');
```

##### その他のセキュリティ設定
```php
// ファイル編集の無効化
define('DISALLOW_FILE_EDIT', true);

// プラグイン/テーマのインストールを制限（必要に応じて）
define('DISALLOW_FILE_MODS', false);

// デバッグモードの無効化（本番環境）
define('WP_DEBUG', false);
define('WP_DEBUG_LOG', false);
define('WP_DEBUG_DISPLAY', false);
```

#### 4. サーバーレベルの設定

##### PHPの設定（php.ini）
```ini
# エラー表示を無効化
display_errors = Off
display_startup_errors = Off

# ログを有効化
log_errors = On
error_log = /path/to/error.log

# ファイルアップロードの制限
upload_max_filesize = 10M
post_max_size = 10M

# 実行時間の制限
max_execution_time = 30
```

##### ファイアウォール設定
- [ ] 不要なポートを閉じる
- [ ] SSHアクセスを制限（鍵認証の使用）
- [ ] FTP/SFTPのアクセスを制限
- [ ] レート制限の設定

#### 5. SSL/TLSの設定
- [ ] HTTPSを有効化
- [ ] 証明書の有効期限を確認
- [ ] 強力な暗号化プロトコルを使用
- [ ] HTTPからHTTPSへのリダイレクト設定

---

## 🛡️ その他の重要な対策

### 1. 強力なパスワードの使用
- [ ] 管理ユーザーのパスワードを強力なものに変更
- [ ] パスワードマネージャーの使用を推奨
- [ ] 定期的なパスワード変更（3-6ヶ月ごと）

### 2. 二要素認証（2FA）の有効化
- [ ] **Wordfence Login Security** プラグインを使用
- [ ] **Google Authenticator** などのアプリを使用
- [ ] 管理ユーザー全員に2FAを適用

### 3. ログイン試行の制限
```php
// functions.phpに追加
// ログイン試行回数の制限
add_filter('authenticate', 'limit_login_attempts', 30, 3);
function limit_login_attempts($user, $username, $password) {
    // 実装はプラグインを使用することを推奨
}
```

### 4. バックアップの自動化
- [ ] 毎日の自動バックアップを設定
- [ ] バックアップの保存先を外部に設定
- [ ] バックアップの復元テストを定期的に実施

### 5. セキュリティプラグインの導入
推奨プラグイン：
- **Wordfence Security** - 総合セキュリティ
- **Sucuri Security** - マルウェアスキャン
- **iThemes Security** - 多機能セキュリティ
- **All In One WP Security** - 無料の総合セキュリティ

### 6. ファイルの整合性チェック
- [ ] WordPressコアファイルの変更を監視
- [ ] プラグイン/テーマファイルの変更を監視
- [ ] 不正なファイルの検出

### 7. データベースのセキュリティ
- [ ] データベースユーザーの権限を最小限に
- [ ] データベースのバックアップを定期的に取得
- [ ] SQLインジェクション対策の確認

---

## 📅 定期メンテナンススケジュール

### 毎日
- [ ] セキュリティプラグインのログ確認
- [ ] バックアップの確認

### 毎週
- [ ] プラグインの更新確認
- [ ] セキュリティログの確認

### 毎月
- [ ] WordPressコアの更新確認
- [ ] テーマの更新確認
- [ ] 不要なプラグイン/テーマの削除

### 3ヶ月ごと
- [ ] セキュリティ診断の実施
- [ ] パスワードの変更
- [ ] サーバー設定の見直し

### 6ヶ月ごと
- [ ] 包括的なセキュリティ監査
- [ ] バックアップの復元テスト
- [ ] セキュリティポリシーの見直し

---

## 🚨 緊急時の対応手順

### 1. サイトが侵害された場合
1. サイトをメンテナンスモードに切り替え
2. すべてのパスワードを変更
3. マルウェアスキャンを実行
4. バックアップから復元（クリーンなバックアップがある場合）
5. セキュリティ専門家に相談

### 2. 脆弱性が発見された場合
1. 影響範囲を確認
2. パッチが利用可能か確認
3. 即座に更新を適用
4. サイトの動作確認

---

## 📚 参考リソース

- [WordPress公式セキュリティガイド](https://wordpress.org/support/article/hardening-wordpress/)
- [WPScan Vulnerability Database](https://wpscan.com/vulnerabilities/)
- [CVE Database](https://cve.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## ✅ チェックリストまとめ

### 初回セットアップ時
- [ ] WordPressを最新版に更新
- [ ] すべてのプラグイン/テーマを更新
- [ ] セキュリティプラグインをインストール
- [ ] wp-config.phpのセキュリティ設定
- [ ] .htaccessのセキュリティ設定
- [ ] 強力なパスワードの設定
- [ ] 二要素認証の有効化
- [ ] SSL/TLS証明書の設定
- [ ] バックアップの自動化設定

### 定期メンテナンス
- [ ] WordPressコアの更新
- [ ] プラグイン/テーマの更新
- [ ] セキュリティ診断の実施
- [ ] バックアップの確認
- [ ] ログの確認
- [ ] 不要なファイルの削除

---

**重要**: このガイドは基本的なセキュリティ対策を網羅していますが、サイトの規模や用途に応じて追加の対策が必要な場合があります。定期的な見直しと更新を心がけましょう。
