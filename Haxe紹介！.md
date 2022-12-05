# HAXEでのゲーム開発とTranspilationの紹介

## Disclaimer

日本語はNativeじゃないので、不自然な日本語多いと思います。　それでも読んでいただけると嬉しいです。

## 前提情報

僕は一人でゲームを開発しているものです。　自分が大事にしている価値観があって、それに基づいて技術を考えた直したり、選び直したりしてます。「いろいろなPlatformに自分の作品を出したい」と思ってからUnityに移動しました（前はJavaでゲーム開発をしました）。

時間が経つにつれて、「複数のプラットフォームをサポートし、手間をかけずにアクセスできるゲームを作りたい」という価値観・ゴールに移動しました。それに伴って **Unity・C#** から **Haxe** に移動しました。なぜ？下を見たらわかるかと思います。

## HAXEとは

### 他の言語は？
Haxe（ヘックス、発音記号は /heks/）はオープンソースの高級プログラミング言語、もしくはそのコンパイラである。

言語にはいろいろあります。C、C++みたいにコンパイラー対象でPlatformを変えれる奴は一般的です。

Javaみたいな言語は、Virtual Machineの上で走って、一回しかコンパイルしなくっていい。Virtual Machine実態は色々なPlatformに向けてコンパイルされているはずだから成り立つものである。

Javascriptみたいに、BrowserはJavascript engineを持っていて実行する言語もいる。

C#を見ると、Monoというものを通して、色々なPlatformに出るようになっている。Unityはそれを使って、Platformが多いエンジーンを作りました。今はIL2CPPという技術もあって、Virtual Machineの色々な問題を回避している。

### Haxeは？

Haxeは色々なPlatformにコンパイルされているわけではない。Virtual Machineがあるわけでもない。
にも関わらず、Unityより数多くのPlatformを対象に色々な形でソフトを作ることができる。なぜ？

![HaxeLogo](https://haxe.org/img/share.jpg)

Haxeの仕組みはコンパイルではなく、トランスパイルです！　つまり、Haxeから別の言語に書き換えることは可能。Haxeで書いたコードをそのままC++、C#などに移動できる。つまり、Unityで動けるPlatformのであれば、コードは移動できる。Unrealでも。そして、Unityは現在WebAssemblyを使って、ブラウザーに動けるけど、Haxeを使えば直接Javascriptに書き換えることができて、**１００％nativeなJavascriptでブラウザーに動くことはできる**。ここは小さいゲームのであれば、秒でPlayerに体験を届くことができる。


## Game Development

Haxeでゲーム開発する場合は方法が豊富です。

- ゲームのコアなロジックだけをHaxeにして、C#にTranspile、Unityに移動
- HaxeをJavascriptにTranspileして、ブラウザーゲームを作る
- haxeフレームワークを使用して、多数のプラットフォームを同時にターゲットにします

これらの3つのオプションのいずれかに大きくコミットする必要はなく、それらの間を移動できます。
Haxeフレームワークについては、ヒープ、KHA、Haxeflixelなどの最も関連性の高いものについて少し説明します。

### Heaps

Haxe用のマルチプラットフォームグラフィックフレームワーク！ 複数のプラットフォームをサポートします。
```
PC, HTML5, Iphone, Android, PS4, XBOX, and Switch.
```

多くの有名なゲームがヒープで作られています： https://heaps.io/about.html  **Dead Cells** というIndie Hitも含めます！

<img width="547" alt="image" src="https://user-images.githubusercontent.com/81939707/205568052-cc4dcf4b-3b44-490d-aa93-89cac6bdf813.png">

![image](https://cdn2.unrealengine.com/egs-deadcells-motiontwin-s1-2560x1440-312502186.jpg)

### KHA

This is just my opinion, but KHA is amazing. KHA is also a multiplatform graphics framework/SDK, similar to HEAPS, but it supports a **lot** of platforms. Like, a lot. Supports 2D and 3D.

```
HTML5 (WebGL 2, WebGL and canvas)
Windows (Direct3D 12, Direct3D 11, Direct3D 9, Vulkan or OpenGL)
Universal Windows Platform (Direct3D 12 or Direct3D 11)
macOS (Metal or OpenGL)
Linux (Vulkan or OpenGL)
Android (via C++ or via Java)
iOS (Metal or OpenGL)
tvOS
Raspberry Pi
PlayStation 4
Xbox One
Nintendo Switch
Tizen
Unity 3D
Node.js (for automatically created server versions)
Java and AWT
C# and Windows Presentation Foundation
```

しかもUnityがそこにいる。もし社内engineを作るのであれば、KHAの上に作ることはとても魅力だと思います。CrosscodeというIndie RPGのコンソール版はKHAで作られています。

![Cross-code](https://cdn.akamai.steamstatic.com/steam/apps/368340/capsule_616x353.jpg?t=1631623508)

### Haxeflixel
作品紹介
https://haxeflixel.com/showcase/
これは、フラッシュに触発された2Dのみのフレームワークです。 小さなインディーズに人気。 

## Good points of Haxe

- さまざまな手段で多くのプラットフォームをターゲットにできる言語
- パフォーマンスの高い部分のネイティブコードとインターフェイスできます。 Haxe自体は、パフォーマンスの向上をある程度サポートしています。
- Unityのような重いエディターで立ち往生していません
- オープンソース


## Bad points of Haxe
- ユーザー数は多くありません
- フレームワークのドキュメントを見つけたり、ヘルプを入手したりするのは難しい
