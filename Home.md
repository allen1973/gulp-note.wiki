[Gulp 學習 1 - 安裝與執行](http://www.oxxostudio.tw/articles/201503/gulp-install-webserver.html)
1. 下載安裝 ( http://nodejs.org/download/ )
2. Gulp 安裝到全域的環境( 在 Mac 要加 sudo  )`npm install -g gulp`
3.'npm install gulp -save-dev'
    -save-dev，加到package.json的devDependencies
    -save，加到dependencies


[Gulp 學習 2 - 打包壓縮 CSS 與 JS](http://www.oxxostudio.tw/articles/201503/gulp-2-compress-js-css.html)
[Gulp 學習 3 - 打包壓縮 HTML](http://www.oxxostudio.tw/articles/201503/gulp-3-compress-html.html)
[Gulp 學習 4 - 建立 SCSS/SASS 編輯環境](http://www.oxxostudio.tw/articles/201503/gulp-4-scss-sass.html)

[SCSS 安裝與執行](http://www.oxxostudio.tw/articles/201406/scss-01-install.html)


[解決中文註解發生錯誤](http://jsnwork.kiiuo.com/archives/1723/sass-scss-compass-susy2-ruby-%E8%A7%A3%E6%B1%BA%E4%B8%AD%E6%96%87%E8%A8%BB%E8%A7%A3%E7%99%BC%E7%94%9F%E9%8C%AF%E8%AA%A4)

設定檔 config.rb 打開，在最前端添加'Encoding.default_external = 'utf-8''


在ruby的安装目录下找到engine.rb文件，目录格式如D:\ruby\Ruby21\lib\ruby\gems\2.1.0\gems\sass-3.4.15\lib\sass在文件中添加一行Encoding.default_external = Encoding.find('utf-8')
在require语句结束处，如：