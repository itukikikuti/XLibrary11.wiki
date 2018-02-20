_function_

``` C++
static bool App::GetKeyUp(int VK_CODE) const;
```

### 概要
特定のキーが入力開始した直後か取得する。

### 引数
* VK_CODE キーコード

### 戻り値
* true 入力開始した直後。
* false 入力開始した直後ではない。

### 例

``` C++
// スペースキー
if (App::GetKeyUp(VK_SPACE)) {
    // 何かの処理
}
// Aキー
if (App::GetKeyUp('A')) {
    // 何かの処理
}
// マウスの左クリック
if (App::GetKeyUp(VK_LBUTTON)) {
    // 何かの処理
}
```
