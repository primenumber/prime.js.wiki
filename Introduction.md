## 画像とサウンドのロード

詳しくは [loadImages](loadImages), [loadSounds](loadSounds)

```
loadImages([
    "image1.png",
    "image2.jpg"
]);
loadSounds([
    "sound1.wav",
    "sound2.mp3"
]);
```

## 初期化

画像とサウンドの読み込みが終わるとinit()が呼ばれる　詳しくは[init](init)
ここでSpriteの初期化をすると良い

```
function init() {
  // ここにコードを書く
}
```

## メインループ

毎フレームmainloop()が呼ばれる　詳しくは[mainloop](mainloop)
ゲームのメインルーチンを書くと良い

```
function mainloop(delta) {
  // ここにコードを書く
}
```