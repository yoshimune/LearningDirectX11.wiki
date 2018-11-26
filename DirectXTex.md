DirectX 11 には画像ファイルからテクスチャを読み込む関数がありません。そこで、 **[DirectXTex](https://github.com/Microsoft/DirectXTex)** というライブラリを使用して、DirectX11に適した画像ファイルの生成とテクスチャの読み込みを行います。

DirectXTexは`.DDS`ファイルの作成・読み込みをおこなうためのライブラリです。値サイズ、フォーマット変換、ミップマップ生成、Direct3Dのためのブロック圧縮、ハイトマップをノーマルマップに変換する、なども行います。このライブラリはWindows Image Component(WIC)APIを使用しています。

# DirectXTex vs DirectX Tool Kit

_DirectXTex_ ライブラリは、洗練されたDDSファイルを読み込む機能を含んだ完全なテクスチャプロセッシングライブラリとしてデザインされいます。この読み込み機はいくつかの古いフォーマットを読み込み、自動で必要な変換を行うことができます。これはツールとコンテンツパイプライン内で極めて有用です。しかし、ゲームや他のアプリケーションの実行時に本当に必要なのは「調理済みの」テクスチャです。

代わりに、ゲームまたはアプリケーションは**DDSTextureLoader**または**WICTextureLoader**の使用が推奨されます。これらのモジュールは、`.dds`、`.bmp`、`.png`、`.gif`、`.jpg`、`.tif`とJPEG-XR / HDPhotoの軽いバージョンのテクスチャ生成を提供します。

これらのモジュールは_DirectX Tool Kit_と_DirectXTex_に含まれています。

# DirectXTexの使い方

## DirectXTexライブラリをダウンロードする

https://github.com/Microsoft/DirectXTex  
上記のプロジェクトをクローンします。

## DirectXTexライブラリをビルド

クローンしたプロジェクトにはいくつかのVisualStudioソリューションファイルが含まれています。自身の環境にあったソリューションファイルを開きます。

ビルドが成功すると、`DirectXTex/Bin`フォルダ配下に **DirectXTex.lib** ファイルが作成されます。


## 自身のプロジェクトへライブラリを追加

VisualStudioでプロジェクトを開き、[プロジェクト(P)]→[プロパティ(P)]を開きます。 **[C/C++]→[全般]→[追加のインクルードディレクトリ]** を編集し、**DirectXTex.h** があるフォルダを追加します。

![](images/DirectXTex/1.png)

次に、 **[リンカー]→[全般]→[追加のライブラリディレクトリ]** に **DirectXTex.lib** があるフォルダを追加します

![](images/DirectXTex/2.png)

## テクスチャを用意する(Texconv)

ゲームに合わせたテクスチャを作成する方法について述べます。DirectXTexプロジェクトに含まれる**Texconv**という機能を使います。

Texconvは、ランタイム中で使われるテクスチャファイルのロードと用意を行います。リサイズ、フォーマット変換、ミップマップ生成、ブロック圧縮、ランタイムで使用するのに適した形式にテクスチャを書き出す、などを行います。

キューブマップ、ボリュームマップ、テクスチャ配列を個別のファイルから生成する場合は **[Texassemble](https://github.com/Microsoft/DirectXTex/wiki/Texassemble)** を使用します。

### Texconv をダウンロードする

[Microsoft/DirectXTex/Releases](https://github.com/Microsoft/DirectXTex/releases/tag/aug2018b)から **[texconv.exe](https://github.com/Microsoft/DirectXTex/releases/download/aug2018b/texconv.exe)** をダウンロードします。

### .DDS ファイルを作成する

とりあえず、今回は`.DDS`ファイルの作成だけやってみます

```cmd
texconv -r sample.png -f RGBA
```

* `texconv.exe`にパスを通すか、`texconv.exe`ファイルがある場所で実行してください。
* `-r sample.png` : 変換元のファイルを指定しています
* `-f RGBA` : 変換後のフォーマットを指定しています。

変換に成功したら`sample.DDS`ファイルが生成されていると思います。このファイルをVisualStudioプロジェクトに追加してください。

## 参考

DirectXTex  
[Microsoft/DirectXTex](https://github.com/Microsoft/DirectXTex)  
[～プログラミング～ DirectXTexライブラリを導入しよう](https://araramistudio.jimdo.com/2017/10/13/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0-directxtex%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%97%E3%82%88%E3%81%86/)  


Texconv  
[Texconv](https://github.com/Microsoft/DirectXTex/wiki/Texconv)