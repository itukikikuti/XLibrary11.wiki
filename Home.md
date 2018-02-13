### 自由で開放的

このライブラリは、配布しているヘッダファイルに  
すべての実装が書いてあるので、改変するのが簡単。

### 使い方

* [XLibrary11.hpp](https://raw.githubusercontent.com/itukikikuti/XLibrary11/master/XLibrary11.hpp)をダウンロードしてインクルードするだけ。
* [XModelLibrary11.hpp](https://raw.githubusercontent.com/itukikikuti/XModelLibrary11/master/XModelLibrary11.hpp)をインクルードすればFBXを読み込めます。（「FBX SDK」が必要です。）

### チュートリアル

以下のソースコードはマウスを左クリックしている間、カーソルの位置に画像が表示されます。
``` C++
#include "XLibrary11.hpp"
using namespace XLibrary11;

int Main() {
  Sprite sprite(L"temp.png");

  while (App::Refresh()) {
    if (App::GetKey(VK_LBUTTON)) {
      sprite.position = Float3(App::GetMousePosition().x, App::GetMousePosition().y, 0.0f);
      sprite.Draw();
    }
  }

  return 0;
}
```

### クラス

* [[Appクラス]]

### 拡張ライブラリ

* [XModelLibrary11](https://github.com/itukikikuti/XModelLibrary11)（FBXを読み込めます。「FBX SDK」が必要です。）
* ~XAudioLibrary11（Oggを読み込めます。「Ogg Vorbis SDK」が必要です。）~
* ~XPhysicsLibrary11（物理演算を行えます。「Bullet Physics SDK」が必要です。）~

#### ポリシー

* Header-only
* Keep it simple, stupid（シンプルにしておけバカ）
* Interface segregation principle（クライアントが利用しないメソッドへの依存を強制してはならない）
* Law of Demeter（直接の友達とだけ話すこと）
* Liskov substitution principle（派生型はその基本型と置換可能でなければならない）
* Dependency inversion principle（上位のモジュールは下位のモジュールに依存してはならない）
* You ain't gonna need it（そりゃ必要にならんよ）
* lazy initialization
* Resource Acquisition Is Initialization