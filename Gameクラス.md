_class_

``` C++
class GameLibrary::Game
```

### 概要

各コンポーネントの初期化、更新、終了処理を行う。  
このクラスのインスタンスは生成できない。

### 関数
---
layout: post
title: My First Blog Post
---
<table>
<tr><td>[[Game::GetWindow]]</td><td>アプリケーションのウィンドウのHWNDを取得する。ウィンドウが作られていない場合は作成する。</td></tr>
<tr><td>[[Game::GetSize]]</td><td>ウィンドウのサイズを取得する。</td></tr>
<tr><td>[[Game::SetSize]]</td><td>ウィンドウのサイズを設定する。</td></tr>
<tr><td>[[Game::GetTitle]]</td><td>アプリケーション名を取得する。</td></tr>
<tr><td>[[Game::SetTitle]]</td><td>アプリケーション名を設定する。</td></tr>
<tr><td>[[Game::SetFullScreen]]</td><td>ウィンドウかフルスクリーンに設定する。</td></tr>
<tr><td>[[Game::GetDevice]]</td><td>ID3D11Deviceを取得する。</td></tr>
<tr><td>[[Game::GetSwapChain]]</td><td>IDXGISwapChainを取得する。</td></tr>
<tr><td>[[Game::GetDeviceContext]]</td><td>ID3D11DeviceContextを取得する。</td></tr>
<tr><td>[[Game::GetViewMatrix]]</td><td></td></tr>
<tr><td>[[Game::GetProjectionMatrix]]</td><td></td></tr>
<tr><td>[[Game::GetMousePosition]]</td><td>マウスカーソルの座標を取得する。</td></tr>
<tr><td>[[Game::GetKey]]</td><td>特定のキーが押下されているか取得する。</td></tr>
<tr><td>[[Game::GetKeyUp]]</td><td>特定のキーが離された直後か取得する。</td></tr>
<tr><td>[[Game::GetKeyDown]]</td><td>特定のキーが押された直後か取得する。</td></tr>
<tr><td>[[Game::GetTime]]</td><td>アプリケーションを起動時からの経過秒数を取得する。</td></tr>
<tr><td>[[Game::GetDeltaTime]]</td><td>前回のリフレッシュからの経過秒数を取得する。</td></tr>
<tr><td>[[Game::GetFrameRate]]</td><td>１秒に何回リフレッシュしたか取得する。</td></tr>
<tr><td>[[Game::AddFont]]</td><td>フォントを追加する。</td></tr>
<tr><td>[[Game::Refresh]]</td><td>OSからのメッセージの処理、描画、各コンポーネントの更新を行う。while文の中に書くことを想定されている。</td></tr>
</table>

### 例

なし