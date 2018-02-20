_function_

``` C++
static void App::AddFont(const wchar_t* filePath);
```

### 概要
フォントを追加する。

### 引数
* filePath フォントファイル（以下のファイル形式）のパス
  * .fon
  * .fnt
  * .ttf
  * .ttc
  * .fot
  * .otf
  * .mmm
  * .pfb
  * .pfm

### 戻り値
なし

### 例

``` C++
App::AddFont(L"temp.ttf");
```
