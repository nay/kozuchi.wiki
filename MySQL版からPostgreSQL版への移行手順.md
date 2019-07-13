# 概要

MySQL版からPostgreSQL版への移行手順を説明します。大まかな手順は以下のとおりです。

1. MySQL版でデータをPostgreSQL向けにエクスポートする

> mysqldump -u[ユーザー名] -p [本番DB名] --compatible=postgresql  -t -c --skip-quote-names --skip-extended-insert --skip-add-locks --default-character-set=utf8  | sed "s/\\\'/\'\'/g" >  dump.sql

2. PostgreSQL版のアプリ環境を作り、最初のマイグレーション（20190712043808_initial_schema.rb）までが当たった状態にする

* ※このスキーマではエクスポートされたデータを受け取るために boolean カラムを integer カラムとしており、そのままではアプリで利用できません。

3. PostgreSQL版のマイグレーションを少なくとも 20190712111354_fix_id_seqs.rb まで当たった状態に進める

4. 必要な環境変数を設定する

※config/initializers/hosting.rb のデフォルト値の変更等でも同様のことができます。

|環境変数名|必須|デフォルト値|参照箇所|説明|
----|----|----|----|----
|SUPPORT_EMAIL_ADDRESS|☓|support@example.com|hosting.rb|問い合わせ先として使われるメールアドレス|
|ROOT_URL|☓|http://localhost:3000|hosting.rb|アプリケーションのルートURL|

* ※LOGIN_ENGINE_SALT は非常に古い時代のログインユーザーのログインを可能にする必要がなければ無視してOKです。