## 概要  
- Dockerコンテナ内で動いているMysqlサーバ  
- Rails標準のMigrationを使ってた  
- Rails5.2から入ったEncrypt Credentialsをまだ使っていなかった  
  - 今は `dotenv-rails`

  
ここから
- Rails標準のMigration → ridgepoleでスキーマ管理  
- Credentials使うようにした
  - dotenv-railsやめた  
- 

## 何してどこでつまった?  
- 既存のDBスキーマ情報をridgepole管理の `Schemafile` にエクスポートしようとした時に  
うまいこといかなかった  
  - `database.yml` に書いてた `<%= ENV['DB_NAME'] >` が読めない!  
  - ↑ 実行時にridgepoleがRailsをloadしてない  
  - 回避策 `YAML.load` で読み込んでるけどここなんとかしたい...:cry:  
  ```<%= YAML.load(`rails credentials:show`)['development']['db_name'] %>```  
  
- Schemafile書き換えて、マイグレーション(dryrun)実行しようとした際にエラー出た  
`bundle exec ridgepole -c db/Schemafile --apply --dry-run`  
=> [ERROR] (<unknown>): mapping values are not allowed in this context at line 1 column 47  
~わからん。オプションの渡し方変わったのか何かのエラーと格闘中~  
- 実行コマンド間違えてただけだった  
 `(bundle exec) ridgepole --config **DB情報定義ファイル** --file **スキーマ定義ファイル** --apply (--dry-run)`  
 `bundle exec ridgepole --config ./config/database.yml --file ./db/Schemafile --apply --dry-run`
  - ファイルのパスも間違えてた
  - 実行コマンド間違えても、出てくるエラーが一見別の箇所のエラーのように見えるので  
  わからんくなったら [公式](https://github.com/winebarrel/ridgepole) 見て解決した  
  - qiitaの記事は手っ取り早いが、ファイル置き場(ファイルパス)だのテーブル情報を  
  別ファイルに分けるだの、独自設定しているコマンドが出てくるのでその辺とか確認してから実行
### 備考  
#### ↑したときのコマンド一覧
- credentials.yml.enc開く  
`(bundle exec) rails credentials:edit`

- 既存のDBスキーマ情報をridgepole管理の `Schemafile` にエクスポート  
`bundle exec ridgepole -c config/database.yml -E development --export --output db/Schemafile`  

ridgepoleの紹介 - Qiita  
https://qiita.com/valley/items/d10570aeb028fc603b86  