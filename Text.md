for detail: [PIXI.Text](http://pixijs.download/release/docs/PIXI.Text.html)

## 作成

new Text

### 引数

text: 表示するテキスト

style: テキストのスタイル（この引数は省略可能）

### 動作

指定したスタイルのテキストを作成する。表示するにはstageやstageに追加されたContainerにaddChildする必要がある　詳しくは[stage](stage)

## プロパティ

- visible
可視（bool値）
- x
X座標（ピクセル）
- y
Y座標（ピクセル）
- width
幅（ピクセル）
- height
高さ（ピクセル）
- scale.x
幅の倍率（相対値 1.0: 等倍)
- scale.y
高さの倍率（相対値 1.0: 等倍)
- anchor.x
中心点の位置（相対値 0.0: 左端, 1.0: 右端）
- anchor.y
中心点の位置（相対値 0.0: 上端, 1.0: 下端）
- rotation
回転（ラジアン）