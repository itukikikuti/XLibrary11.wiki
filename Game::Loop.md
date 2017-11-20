_function_
``` C++
public: static bool Loop();
```
### 概要
OSからのメッセージの処理、描画、各コンポーネントの更新を行う。
while文の中に描くことを想定されている。
### 引数
なし
### 戻り値
アプリケーションを終了すべき時はfalse、それ以外はtrueを返す。
### 例
``` C++
#include "GameLibrary.h"
using namespace GameLibrary;

int main() {
    while (Game::Loop()) {
        // something
    }
    return 0;
}
```