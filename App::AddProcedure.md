_function_

``` C++
static void App::AddProcedure(Window::Proceedable* const procedure);
```

### 概要
ウィンドウプロシージャを実装したクラスを追加する。

### 引数
* procedure プロシージャを実装したクラス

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
App::AddProcedure(&test);
```
