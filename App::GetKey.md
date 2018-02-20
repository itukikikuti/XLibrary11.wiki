_function_

``` C++
static bool App::GetKey(int VK_CODE) const;
```

### 概要
特定のキーが取得す入力されているか取得する。

### 引数
* VK_CODE キーコード

### 戻り値
* true 入力されている。
* false 入力されていない。

### 例

``` C++
// スペースキー
if (App::GetKey(VK_SPACE)) {
    // 何かの処理
}
// Aキー
if (App::GetKey('A')) {
    // 何かの処理
}
// マウスの左クリック
if (App::GetKey(VK_LBUTTON)) {
    // 何かの処理
}
```
