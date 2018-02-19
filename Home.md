### 自由で開放的

このライブラリは、配布しているヘッダファイルに  
すべての実装が書いてあるので、改変するのが簡単。

### 使い方

* [XLibrary11.hpp](https://raw.githubusercontent.com/itukikikuti/XLibrary11/master/XLibrary11.hpp)をダウンロードしてインクルードするだけ。
* [XModelLibrary11.hpp](https://raw.githubusercontent.com/itukikikuti/XModelLibrary11/master/XModelLibrary11.hpp)をインクルードすればFBXを読み込めます。（「FBX SDK」が必要です。）

### チュートリアル

``` C++
#include "XLibrary11.hpp"

int Main() {

  // スプライトを画像ファイルから読み込む
  XLibrary11::Sprite sprite(L"temp.png");

  while (XLibrary11::App::Refresh()) {

    // 左クリックされていたら
    if (XLibrary11::App::GetKey(VK_LBUTTON)) {

      // スプライトをマウスカーソルの位置に移動する
      sprite.position.x = XLibrary11::App::GetMousePosition().x;
      sprite.position.y = XLibrary11::App::GetMousePosition().y;

      // スプライトを描画する
      sprite.Draw();
    }
  }

  return 0;
}
```

### クラス

* [[Appクラス]]
* [[Geometryクラス]]
* [[Textureクラス]]
* [[Materialクラス]]
* [[Cameraクラス]]
* [[Meshクラス]]
* [[Spriteクラス]]
* [[Textクラス]]
* [[Voiceクラス]]

### 拡張ライブラリ

* [XModelLibrary11](https://github.com/itukikikuti/XModelLibrary11)（FBXを読み込めます。「FBX SDK」が必要です。）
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