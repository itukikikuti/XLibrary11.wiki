_function_

``` C++
static bool App::Refresh();
```

### 概要
アプリケーションを更新する。
while文の中に書いてください。

### 引数
なし

### 戻り値
* true アプリケーションを続行してください。
* false ウィンドウが閉じられたのでアプリケーションを終了してください。

### 例

``` C++
int main() {
    while (App::Refresh()) {
        // 何か
    }
}
```
