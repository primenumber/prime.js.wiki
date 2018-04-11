## Google Chromeでローカルで開発している時にサウンドがロードできない

仕様です。いくつか回避策があります。

- 他のブラウザを使う

FireFox, Edgeなどを使えば大丈夫です

- Chromeのcross origin policyを無効にしてChromeを起動する

[【解説付き】chromeでXMLHttpRequestをローカルのファイルで行う方法 - Qiita](https://qiita.com/growsic/items/a919a7e2a665557d9cf4)

- ローカルにHTTPサーバーを立てる

python3がインストールされているなら、prime.jsのあるディレクトリで

```
$ python3 -m http.server
```

でHTTPサーバーが立つ。あとは `localhost:8000` にブラウザでアクセスすれば良い

## game.jsを更新したのに反映されない

ブラウザにキャッシュされている可能性があります。キャッシュをクリアしてリロードしてみてください。
[キャッシュクリアでサイトの修正を反映させる方法（OS/ブラウザ別）](http://liginc.co.jp/web/tool/browser/47339)