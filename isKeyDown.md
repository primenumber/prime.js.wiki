isKeyDown関数

キーボードの各キーが押されているか取得する

## 引数

key: キーを表す文字列

### キーを表す文字列の例

for detail: [Key Values](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/key/Key_Values)

- "ArrowLeft" 左矢印キー
- "ArrowRight" 右矢印キー
- "ArrowUp" 上矢印キー
- "ArrowDown" 下矢印キー
- " " スペースキー
- "a" Aキー
- "A" Shift+Aキー
- "Shift" Shiftキー
- "Control" Controlキー
- "Alt" Altキー

## 動作

指定されたキーが押されているなら`true`, 押されていないなら`false`を返す