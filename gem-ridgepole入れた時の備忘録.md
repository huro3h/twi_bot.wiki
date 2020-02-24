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

### 備考  
#### ↑したときのコマンド一覧
- credentials.yml.enc開く  
`(bundle exec) rails credentials:edit`

- 既存のDBスキーマ情報をridgepole管理の `Schemafile` にエクスポート  
`bundle exec ridgepole -c config/database.yml -E development --export --output db/Schemafile`
