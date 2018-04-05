for detail: [PIXI.Sprite](http://pixijs.download/release/docs/PIXI.Sprite.html)

## 作成

ImageObject関数

### 引数

image_url: 画像のURL

### 動作

指定した画像のテクスチャを持つSpriteを作成する。
予めloadImages関数で画像を読み込んでおく必要がある。
表示するにはstageやstageに追加されたContainerにaddChildする必要がある　詳しくは[stage](stage)

## プロパティ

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