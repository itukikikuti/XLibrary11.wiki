_function_

``` C++
static void App::RemoveProcedure(Window::Proceedable* const procedure);
```

### 概要
ウィンドウプロシージャを実装したクラスを削除する。

### 引数
* procedure 削除するクラス

### 戻り値
なし

### 例

``` C++
class Test : public Window::Proceedable {
    void OnProceed(HWND, UINT, WPARAM, LPARAM) {
        // 何かの処理
    }
};

Test test;
App::RemoveProcedure(&test);
```
