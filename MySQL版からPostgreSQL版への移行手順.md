# 概要

MySQL版からPostgreSQL版への移行手順を説明します。大まかな手順は以下のとおりです。

1. MySQL版でデータをPostgreSQL向けにエクスポートする

> mysqldump -u[ユーザー名] -p [本番DB名] --compatible=postgresql  -t -c --skip-quote-names --skip-extended-insert --skip-add-locks --default-character-set=utf8  | sed "s/\\\'/\'\'/g" >  dump.sql

