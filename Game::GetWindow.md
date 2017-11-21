_function_
``` C++
static HWND GetWindow();
```
### 概要
アプリケーションのウィンドウのHWNDを取得する。  
ウィンドウが作られていない場合は作成する。
### 引数
なし
### 戻り値
アプリケーションのウィンドウのHWND
### 例
``` C++
#include "GameLibrary.h"
using namespace GameLibrary;

int Main() {
    // ウィンドウの座標とサイズの変更
    SetWindowPos(Game::GetWindow(), HWND_TOP, 0, 0, 320, 240, SWP_FRAMECHANGED);
    return 0;
}
```