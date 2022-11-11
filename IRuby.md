- 必要なパッケージが揃ったのでインストールを図る
```
matsuba@debian:~$ gem install cztop iruby
Fetching: ffi-1.9.25.gem (100%)
ERROR:  While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /var/lib/gems/2.3.0 directory.
```
- `sudo`で権限付けてインストール
```
matsuba@debian:~$ sudo gem install cztop iruby
Fetching: ffi-1.9.25.gem (100%)
Building native extensions.  This could take a while...
Successfully installed ffi-1.9.25
Fetching: czmq-ffi-gen-0.15.0.gem (100%)
Successfully installed czmq-ffi-gen-0.15.0
Fetching: cztop-0.13.1.gem (100%)
Successfully installed cztop-0.13.1
Parsing documentation for ffi-1.9.25
Installing ri documentation for ffi-1.9.25
Parsing documentation for czmq-ffi-gen-0.15.0
Installing ri documentation for czmq-ffi-gen-0.15.0
Parsing documentation for cztop-0.13.1
Installing ri documentation for cztop-0.13.1
Done installing documentation for ffi, czmq-ffi-gen, cztop after 21 seconds
Fetching: bond-0.5.1.gem (100%)
Building native extensions.  This could take a while...
Successfully installed bond-0.5.1
Fetching: multi_json-1.13.1.gem (100%)
Successfully installed multi_json-1.13.1
Fetching: mimemagic-0.3.3.gem (100%)
Successfully installed mimemagic-0.3.3
Fetching: data_uri-0.1.0.gem (100%)
Successfully installed data_uri-0.1.0
Fetching: iruby-0.3.gem (100%)
Consider installing the optional dependencies to get additional functionality:
  * pry
  * pry-doc
  * awesome_print
  * gnuplot
  * rubyvis
  * nyaplot

Successfully installed iruby-0.3
Parsing documentation for bond-0.5.1
Installing ri documentation for bond-0.5.1
Parsing documentation for multi_json-1.13.1
Installing ri documentation for multi_json-1.13.1
Parsing documentation for mimemagic-0.3.3
Installing ri documentation for mimemagic-0.3.3
Parsing documentation for data_uri-0.1.0
Installing ri documentation for data_uri-0.1.0
Parsing documentation for iruby-0.3
Installing ri documentation for iruby-0.3
Done installing documentation for bond, multi_json, mimemagic, data_uri, iruby after 1 seconds
8 gems installed
```
- `$ which iruby` で確認。`/usr/local/bin/iruby`が返ってくるのでOK。

- `$ iruby register --force`を実行し、`jupyter-notebook`で開いてみる