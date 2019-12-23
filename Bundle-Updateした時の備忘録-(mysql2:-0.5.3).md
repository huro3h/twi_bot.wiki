Bundle Updateした時の備忘録
### 環境
- MacOS 10.14.6(Mojave)  
- Ruby 2.6.5
- Rails 6.0.2

### gem mysql2のアップデートに失敗しまくる
必要なもの  
gem  
- mysql 0.5.3  

brew経由でインストール  
- openssl@1.1  
  
↓ macの環境変数に設定して  
```
# .bash_prfile
export LDFLAGS="-L/usr/local/opt/openssl@1.1/lib"
export CPPFLAGS="-I/usr/local/opt/openssl@1.1/include"
```
↓ Bundlerで`mysql2`インストール時にビルドオプションを指定しても  
```
# ~/.bundle/config
BUNDLE_BUILD__MYSQL2: "--use-system-libraries"
```
失敗するので  
```
Installing mysql2 0.5.3 with native extensions
Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    current directory: /Users/satoshiii/myProjects/twi_bot/vendor/bundle/ruby/2.6.0/gems/mysql2-0.5.3/ext/mysql2
/Users/satoshiii/.rbenv/versions/2.6.5/bin/ruby -I /Users/satoshiii/.rbenv/versions/2.6.5/lib/ruby/site_ruby/2.6.0 -r
./siteconf20191224-47902-p4zk8w.rb extconf.rb --use-system-libraries
checking for rb_absint_size()... yes
checking for rb_absint_singlebit_p()... yes
checking for rb_wait_for_single_fd()... yes
-----
Using mysql_config at /usr/local/opt/mysql@5.7/bin/mysql_config
-----
checking for mysql.h... yes
checking for errmsg.h... yes
checking for SSL_MODE_DISABLED in mysql.h... yes
checking for SSL_MODE_PREFERRED in mysql.h... yes
checking for SSL_MODE_REQUIRED in mysql.h... yes
checking for SSL_MODE_VERIFY_CA in mysql.h... yes
checking for SSL_MODE_VERIFY_IDENTITY in mysql.h... yes
checking for MYSQL.net.vio in mysql.h... yes
checking for MYSQL.net.pvio in mysql.h... no
checking for MYSQL_ENABLE_CLEARTEXT_PLUGIN in mysql.h... yes
checking for SERVER_QUERY_NO_GOOD_INDEX_USED in mysql.h... yes
checking for SERVER_QUERY_NO_INDEX_USED in mysql.h... yes
checking for SERVER_QUERY_WAS_SLOW in mysql.h... yes
checking for MYSQL_OPTION_MULTI_STATEMENTS_ON in mysql.h... yes
checking for MYSQL_OPTION_MULTI_STATEMENTS_OFF in mysql.h... yes
checking for my_bool in mysql.h... yes
-----
Don't know how to set rpath on your system, if MySQL libraries are not in path mysql2 may not load
-----
-----
Setting libpath to /usr/local/opt/mysql@5.7/lib # ← ここ
-----
creating Makefile

current directory: /Users/satoshiii/myProjects/twi_bot/vendor/bundle/ruby/2.6.0/gems/mysql2-0.5.3/ext/mysql2
make "DESTDIR=" clean

current directory: /Users/satoshiii/myProjects/twi_bot/vendor/bundle/ruby/2.6.0/gems/mysql2-0.5.3/ext/mysql2
make "DESTDIR="
compiling client.c
compiling infile.c
compiling mysql2_ext.c
compiling result.c
compiling statement.c
linking shared-object mysql2/mysql2.bundle
ld: library not found for -lssl # ← ここ (もしくは ld: library not found for -lcrypto)

clang: error: linker command failed with exit code 1 (use -v to see invocation)
make: *** [mysql2.bundle] Error 1

make failed, exit code 2

Gem files will remain installed in /Users/satoshiii/myProjects/twi_bot/vendor/bundle/ruby/2.6.0/gems/mysql2-0.5.3 for inspection.
Results logged to
/Users/satoshiii/myProjects/twi_bot/vendor/bundle/ruby/2.6.0/extensions/x86_64-darwin-18/2.6.0/mysql2-0.5.3/gem_make.out

An error occurred while installing mysql2 (0.5.3), and Bundler cannot continue.
Make sure that `gem install mysql2 -v '0.5.3' --source 'https://rubygems.org/'` succeeds before bundling.

In Gemfile:
  mysql2
```

`Setting libpath to /usr/local/opt/mysql@5.7/lib`  
  
`/usr/local/opt/mysql@5.7/lib` 以下にあるはずの `libssl.dylib` または  
  
`libcrypto.dylib` がないので、シンボリックリンクを貼る  

```
[sato@ lib]$ pwd
/usr/local/opt/mysql@5.7/lib
[sato@ lib]$ ls -la
total 79192
drwxr-xr-x  10 satoshiii  staff       320 12 24 05:11 ./
drwxr-xr-x  14 satoshiii  staff       448 12  4 06:16 ../
-rw-r--r--   1 satoshiii  staff   3767076 12  4 06:16 libmysqlclient.20.dylib
-r--r--r--   1 satoshiii  staff   4287512  9 27 16:10 libmysqlclient.a
lrwxr-xr-x   1 satoshiii  staff        23  9 27 16:10 libmysqlclient.dylib@ -> libmysqlclient.20.dylib
-r--r--r--   1 satoshiii  staff  32476376  9 27 16:10 libmysqld.a
-r--r--r--   1 satoshiii  staff      9744  9 27 16:10 libmysqlservices.a
lrwxr-xr-x   1 satoshiii  staff        47 12 24 05:11 libssl.dylib@ -> /usr/local/opt/openssl@1.1/lib/libssl.1.1.dylib
drwxr-xr-x   3 satoshiii  staff        96 12  4 06:16 pkgconfig/
drwxr-xr-x  53 satoshiii  staff      1696  9 27 16:10 plugin/
```
ない:cry:

### libssl.dylib と libcrypto.dylib の場所  
brew経由でopenssl@1.1入れてるなら `/usr/local/opt/openssl@1.1/lib` 以下にある  
```
[sato@ lib]$ pwd
/usr/local/opt/openssl@1.1/lib
[sato@ lib]$ ls -la
total 14472
drwxr-xr-x  10 satoshiii  staff      320  9 10 22:13 ./
drwxr-xr-x  14 satoshiii  staff      448 12 24 03:43 ../
drwxr-xr-x   4 satoshiii  staff      128  9 10 22:13 engines-1.1/
-r--r--r--   1 satoshiii  staff  2265596 12 24 03:43 libcrypto.1.1.dylib
-r--r--r--   1 satoshiii  staff  3930864  9 10 22:13 libcrypto.a
lrwxr-xr-x   1 satoshiii  staff       19  9 10 22:13 libcrypto.dylib@ -> libcrypto.1.1.dylib
-r--r--r--   1 satoshiii  staff   485860 12 24 03:43 libssl.1.1.dylib
-r--r--r--   1 satoshiii  staff   720400  9 10 22:13 libssl.a
lrwxr-xr-x   1 satoshiii  staff       16  9 10 22:13 libssl.dylib@ -> libssl.1.1.dylib
drwxr-xr-x   5 satoshiii  staff      160 12 24 03:43 pkgconfig/
```

### シンボリックリンクを貼る  
```
ln -s /usr/local/opt/openssl@1.1/lib/libssl.1.1.dylib /usr/local/opt/mysql@5.7/lib/libssl.dylib
```
  
```
ln -s /usr/local/opt/openssl@1.1/lib/libcrypto.1.1.dylib /usr/local/opt/mysql@5.7/lib/libcrypto.dylib
```
  
これで `/usr/local/opt/mysql@5.7/lib/`　以下を見に行った時に  
  
シンボリックリンク経由で `/usr/local/opt/openssl@1.1/lib/` 以下のライブラリを見に行ってくれる  
  
mysql2が無事にインストールできる
  



