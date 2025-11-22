※ SiiD Learningはプライベートリポジトリのため、参加者のみリポジトリに招待します

# 環境
- Laravel Sailを利用しているため、 `docker compose up -d` で開始
- 起動後、 npm run build, sail artisan migrate を実行しておくこと

# Mail test
Send Gridでメール送信のテストをしたい場合は、.envの環境変数を有効にし、下記のコマンドを実行
`sail artisan app:send-test-mail {任意のアドレス}`

# 使用技術
- バックエンド
  - PHP 8.x
  - Laravel v12
  - 認証（breeze）
  - メール認証（SendGrid）
  - PostgreSQL
- フロントエンド
  - HTML/CSS
  - JavaScript
  - TailwindCSS
  - Laravel blade
- その他
  - Laravel Sail
- インフラ
  - Laravel Cloud
