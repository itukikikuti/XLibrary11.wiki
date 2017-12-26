_function_
``` C++
static bool Refresh()
```
### 概要
OSからのメッセージの処理、描画、各コンポーネントの更新を行う。  
while文の条件式中に書くことを想定されている。
### 引数
なし
### 戻り値
アプリケーションを終了すべき時はfalse、それ以外はtrueを返す。
### 例
``` C++
#include "GameLibrary.h"
using namespace GameLibrary;

int Main() {
    while (Game::Refresh()) {
        // something
    }
    return 0;
}
```