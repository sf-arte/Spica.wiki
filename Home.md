## インターンシップで実施したこと
### GitHubSearch
<https://github.com/hatena/swift-Sample-GitHubSearch-2015>

GitHubリポジトリを検索するアプリケーションのコードを使って、Swift 3の文法とライブラリの使い方を練習した。

#### GitHubSearch2
<https://github.com/sf-arte/GitHubSearch2>

まず、元のコードはSwift 2で書かれていたので、それを読みながらSwift 3に対応するように書き換えた。([issue](https://github.com/sf-arte/GitHubSearch2/issues/3))
ここでは、CocoaPodsというライブラリ管理ツールを使ってAFNetworkingというネットワークライブラリを導入した。

#### GitHubSearchCart
<https://github.com/sf-arte/GitHubSearchCart>

一通り動くようになったところで、ライブラリ管理ツールをCarthageに切り替え、
ネットワークライブラリもよりSwiftにマッチした、Alamofireに切り替えた。
また、SwiftyJSONというJSONファイルを扱うライブラリを用いて、コードを書き換えてシンプルにした。
Xcode 8 betaのバグでビルドが通らず苦労した。([issue](https://github.com/sf-arte/GitHubSearchCart/issues/2))

### Stanford
<http://web.stanford.edu/class/cs193p/cgi-bin/drupal/>

<https://github.com/sf-arte/Stanford>

スタンフォード大のiOS開発のチュートリアルを用いて、Swiftの文法やXcode(開発用のIDE)の使い方を練習した。Swift 2で書かれていたが全てSwift 3に書き直した。([issue](https://github.com/sf-arte/Stanford/issues/2))([issue](https://github.com/sf-arte/Stanford/issues/4))

#### Calculator
![Calculator](https://github.com/sf-arte/Spica/blob/master/doc_files/internship/calculator.png)
最初に電卓のアプリを作成した。  
Swiftの基本的な文法と、XcodeでのUIのデザインの基本、MVC(Model View Controller)の考え方を学んだ。

#### FaceIt
![FaceIt](https://github.com/sf-arte/Spica/blob/master/doc_files/internship/faceit.png)
顔をベジェ曲線で描画し、それをアニメーションで動かすアプリを作成した。  
タップや長押しなどのジェスチャーに反応するコードの書き方や、Segueを使った画面遷移の方法を学んだ。

#### Cassini
![Cassini](https://github.com/sf-arte/Spica/blob/master/doc_files/internship/cassini.png)
サイズの大きい画像をネットからダウンロードし、それを表示するアプリを作成した。  
画像を取得する際に、Grand Central Dispatchと呼ばれるマルチスレッドの仕組みを用いて、画面が固まらないように工夫した。([GCD in Swift 3](https://github.com/sf-arte/Stanford/wiki/GCD-in-Swift-3))

#### Smashtag
![Smashtag](https://github.com/sf-arte/Spica/blob/master/doc_files/internship/smashtag.png)
TwitterのAPIを使ってツイート検索するアプリを作成した。  
Table Viewを使ったUIのデザインの仕方や、データベースを使ってツイートとユーザーの情報を保存することを行った。

#### DropIt
![DropIt](https://github.com/sf-arte/Spica/blob/master/doc_files/internship/dropit.png)
Viewを衝突させたり重力に従わせて落とすアプリを作成した。  
加速度センサーを使って、傾けた方向に重力がはたらくようにした。

#### Trax
![Trax](https://github.com/sf-arte/Spica/blob/master/doc_files/internship/trax.png)
GPXファイルを読み込んで、地図上にピンを立てるアプリを作成した。  
画面遷移のSegueの種類やピンのカスタマイズの方法を学んだ。

### Spica
<https://github.com/sf-arte/Spica>
![Map View](https://github.com/sf-arte/Spica/blob/master/doc_files/mapview.png)
![Image View](https://github.com/sf-arte/Spica/blob/master/doc_files/imageview.png)

自主課題でFlickrから画像と場所の情報を取得し、地図上に表示するアプリを作成した。  
FlickrのAPIを使うために、OAuthSwiftというライブラリを用いてOAuth認証を簡単にした。地図に表示されている範囲に対応する位置情報付きの写真を取得し、サムネイルで表示した。
サムネイルをタップすると、大きな画像とその情報が表示される。
テキスト検索や経路検索などの機能も追加した。
