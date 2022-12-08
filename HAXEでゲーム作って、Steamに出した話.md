### 昨日の記事
昨日はUnrealの記事でしたね。「日本のどこかをUnrealに入れる」という話で、「発送すごい！」と思いました。写真も多くあって、完成度高いな〜

##  去年の記事はどうだったっけ？　（Advent Calendar)
前の記事では[Haxeのゲーム開発を紹介しました](https://github.com/pedrofonteles/WikiOnly/wiki/Haxe%E7%B4%B9%E4%BB%8B%EF%BC%81)。あの頃はゲームを作る途中でした。
今はもう１年間Haxeで頑張ってきました。その話です！！

## ゲーム作ったの？
はい。
ゲームを作る目的がありました。
「装備システムを実装して、選択した装備によって倒しやすいと倒しにくいボスがある。ボスの性能に合わせて装備を変えていく」
将来的に装備システムを将来のゲームに使うためです。
それだけだったはずですけど、その目的を達成してからゲームが膨らみました。

## Haxe UIの時代　(2021/08~2022/01)
自分のゲームは主にUIを使うから、プラットフォームのUIのFrameworkがあればいいかなと思いました。
なので、Haxe UIでゲームを作り始めました。
Haxe UIはKHAでも使えるはずなので、頑張ってみましょう。

当時のバージョンはこうでした

![image](https://user-images.githubusercontent.com/81939707/205570279-945d1127-e599-4938-bf4a-83422279d6a9.png)

今は懐かしいと思います。
このバージョンでHTMLのビルドをアウトプットして、毎週知らないプレイヤーから意見をもらってゲーム改善していきました。

最初の目的を果たすことはできました。装備の書類はいろいろ違いがあって、ボスとの兼ね合いにも満足しました。

ただ。。。その頃には「もっとSteamでゲームを出す経験が欲しいな」と思いました。
なので、Steamのページを作りました（バイバイ１万円）。発売するためではなく（どうせたいした発売しないだろう）、学習するためです。

## KHA era　（３週間ぐらい）
Steamのページを作ってから、「パソコンのビルドどうする？」と思いました。ウェッブページを[Electron](https://www.electronjs.org/)でパソコンに出すことはできます。
ただ、ElectronはNintendo Switch、Playstationには対応しないので、最終的な解決にはならない。

なので、KHAの力を召喚しました。KHAはすごい。どこでも動く神業！
https://github.com/Kode/Kha

とういうはずでした。。。


だが、KHAを作ってる人は一人しかいないらしい。使ってる人も少ない。セットアップやろうとしたら、いろいろ壊れてて。。。まー、でもうまくいきました。かな。。。？　HaxeUIには成功しなかったですが、シンプルなアップリケーションには成功しました。でも今のゲームをKHAに出すのは、めちゃくちゃ大変。しかも、HAXE UIをブラウザーで動かせるよりコンパイル時間が長い。嫌だな。。。どうしよう。

ここのへんではちょっと落ち込みました
![image](https://user-images.githubusercontent.com/81939707/205584727-e2eab7e5-f0d7-4d89-8994-923cfeb7b633.png)


やっぱやめましょう。ストレスしかないのだろう、KHAを使うのは。どうしよう。。。

ー　Web Browserで素早く動かしたい

ー　PC・Switch・Playstationで発売したい

という二つの願いをどう叶えればいいだろう？
別々で叶えた方がいいと思いました。
まずはJavascriptのゲームエンジンを調べました。調べた結果：JavascriptはPhaserにしました。

「PC・Switch・Playstation」は、Unityかな。

そして新しい時代が生まれました。

## Phaser / Unity era　(2022/01~現在)

２・３ヶ月ぐらいで前の状態のゲームをなんとなくPhaserとUnityで動かすことはできました。
以外と自分が最初に考えたレンダリングの構造で全部なんとなくうまくいきました。

<img width="547" alt="image" src="https://user-images.githubusercontent.com/81939707/205568218-c25187ef-385d-4ffa-900c-08a4b9e92727.png">

またプレイヤーにゲームを遊ばせて、ゲームの完成度を上がっていきました。
SteamにEarly Accessで出した頃はこうでした：
<img width="1422" alt="image" src="https://user-images.githubusercontent.com/81939707/205577174-cc4c2630-3942-4fcf-854e-6357356672a8.png">

現在はこうなってます:
![image](https://user-images.githubusercontent.com/81939707/205577344-3ec48efa-d61b-4ca5-ada7-60c8727f9dfa.png)

##　将来編
### レンダリングコードを書き直す

現在のレンダリングは、
```
https://docs.unity3d.com/ScriptReference/Graphics.DrawTexture.html
```
を使ってます。ゲームオブジェクトを作成せずにレンダリングしてます。いいところとして、Textureの一部だけ表示ができて、マスクとか、スクロールマスクは使えます。自分のゲームではスクロールUIが多いので、活躍してます。

こちらはコストが大きいです
- DrawTextureを呼ぶたびにDraw Callが発生します。Batchingはできない
　- 画面によってそのせいでFPSが落ちます（古いi5）
  - ゲーム中に３００Spriteを出すときは40FPSぐらい　
  - ８００Spriteだともっと落ちます
- URPとHDRPは使えない

最近はCanvasで[RectMask2D](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/UI.RectMask2D.html)を使ってレンダリングしてみました。
Batchingできるかなと思ったら、Batchingできないです。RectMask2DはBatchingを許さないみたいです。また８００ドローコールで死にます。

現在は[drawMesh](https://docs.unity3d.com/ScriptReference/Graphics.DrawMeshInstancedIndirect.html)を調べてます。パーフォンマンスはすごいです。

研究中の動画、１００００スプライトが動いてます
https://drive.google.com/file/d/1uzcamHv0kr1MIC3Tst9BjH9j5TY8GLcM/view?usp=share_link

自分はECS使いたくないからこれしかできないですが、ECSを使えばもっとできるらしいです。他の人は[こういう感じ](https://forum.unity.com/threads/1-0-3-nsprites-sprite-rendering-package.1367463/)です。
![image](https://user-images.githubusercontent.com/81939707/205582443-bf362da1-6d4b-4f1a-a634-7116252317de.png)



### 音もないぞ

現在音ないですね。音を依頼している途中です。今度実装する予定です。ブラウザーでは普通にHTMLのシンプルなAudioタグを使う予定です。Unityは普通のSFXなど。

### ロカライズシステム

システムは作りましたが、テキストが多いので、ロカライズを依頼するかどうかなのは現在迷い中。
想定の言語は

- 日本語　　　　（この言語でのロカライズの経験が欲しい）
- 中国語　　　　（この言語でのロカライズの経験が欲しい）
- ドイツ語　　　 (言語対応なしでも発売数が多い）
- ポルトガル語　（ゲームはブラジルと関係性があります）


### ３Dゲームは。。。？

今のゲームではなく、別のゲームで将来的に考えてます。同じくHaxeでいろいろやってて、レンダリングをUnityに任せる。
ただし、ブラウザーにもゲームを動かすかどうかなのは現在迷い中。
ブラウザーで動かすなら、Phaserではなく、[Three.js](https://threejs.org/)を使うと思います。
でもUnityだけの方が良さそう。。。わかりません。。。　Dragon　Quest XIみたいに、ブラウザーは２D、Steamとかは３D＋２D、もありかなと思いました。

### Switchいつ？

近いうちに任天堂に声かけたいなーーーーーーーーーーーーー