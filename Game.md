_class_
``` C++
class GameLibrary::Game
```
### 概要
各コンポーネントの初期化、更新、終了処理を行う。  
このクラスのインスタンスは生成できない。
### 例
なし
<table>
<tr><td>[[Game::GetWindow]]</td><td>アプリケーションのウィンドウのHWNDを取得する。ウィンドウが作られていない場合は作成する。</td></tr>
<tr><td>[[Game::GetSize]]</td><td></td></tr>
<tr><td>[[Game::SetSize]]</td><td></td></tr>
<tr><td>[[Game::GetTitle]]</td><td></td></tr>
<tr><td>[[Game::SetTitle]]</td><td></td></tr>
<tr><td>[[Game::SetFullScreen]]</td><td></td></tr>
<tr><td>[[Game::GetDevice]]</td><td></td></tr>
<tr><td>[[Game::GetSwapChain]]</td><td></td></tr>
<tr><td>[[Game::GetDeviceContext]]</td><td></td></tr>
<tr><td>[[Game::GetRenderTargetView]]</td><td></td></tr>
<tr><td>[[Game::GetViewMatrix]]</td><td></td></tr>
<tr><td>[[Game::GetProjectionMatrix]]</td><td></td></tr>
<tr><td>[[Game::GetMousePosition]]</td><td></td></tr>
<tr><td>[[Game::GetKey]]</td><td></td></tr>
<tr><td>[[Game::GetKeyUp]]</td><td></td></tr>
<tr><td>[[Game::GetKeyDown]]</td><td></td></tr>
<tr><td>[[Game::GetTime]]</td><td></td></tr>
<tr><td>[[Game::GetDeltaTime]]</td><td></td></tr>
<tr><td>[[Game::AddFont]]</td><td></td></tr>
<tr><td>[[Game::CharToWideString]]</td><td></td></tr>
<tr><td>[[Game::Loop]]</td><td>OSからのメッセージの処理、描画、各コンポーネントの更新を行う。while文の中に書くことを想定されている。</td></tr>
</table>