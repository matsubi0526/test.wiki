### <head> タグ部分を楽に書く方法を模索（2019-01-26）
- 必要な`CSSFILE`や`COMMONJS`を読むために相対パスが必要。これを簡便に取得できないか。
```
$ ruby stdout_html_head.rb
This is a test!
../html/src/test.css
../html/www/my_common.js
```
- とりあえず書いてみたコードが以下のとおり。
```
# -*- coding: utf-8 -*-
# 2019-01-26
# created by Fumitaka MATSUBA
# HTML5で必要なheadタグ部分を標準出力させるスクリプト

require 'define'
require 'pathname'

CSSFILE = "/home/matsuba/html/src/test.css"
MYCOMMONJS = "/home/matsuba/html/www/my_common.js"

module Define
  module_function
  def get_relative_path_from_pwd(path)
    pwd = Pathname.new(Dir.getwd)
    return Pathname.new(path).relative_path_from(pwd).to_s
  end
end

if __FILE__ == $0 then
  puts %Q{This is a test!}
  puts Define::get_relative_path_from_pwd(CSSFILE)
  puts Define::get_relative_path_from_pwd(MYCOMMONJS)
end
```