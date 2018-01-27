### 自由で開放的
このライブラリは、配布しているヘッダファイルに  
すべての実装が書いてあるので、読むのも改変するのも簡単。

### 緻密に作り、シンプルに使う
ヘッダファイルに実装を書くため、内部では多少無理をしているが  
使い勝手はシンプルになるように設計されている。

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