This page refers to 【[What Is a COM Interface?](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/what-is-a-com-interface-)】

もしC#にかJavaについて知っているなら、インターフェイスについて知っているはずです。インターフェイスはオブジェクトがサポートするメソッドセットを、実装を抜きにして定義します。インターフェイスはメソッドを呼び出すコードとメソッドを実装するコードの教会を明確に示します。コンピュータ・サイエンスのテーマでは、呼び出し側は実装から分離されています。

C++では、インターフェイスに近いものは純粋なvirtualクラス（純粋なvirtualメソッドのみを含むクラス）です。以下はインターフェイスの仮説的な例です。

```cpp
// The following is not actual COM.

// Pseudo-C++:

interface IDrawable
{
    void Draw();
};
```

この例のアイディアはいくつかの描画可能グラフィックスライブラリ内のオブジェクトセットです。`IDrawable`インターフェイスはいくつかの描画可能オブジェクトがサポートしなくてはならないオペレーションを定義します。（規約では、インターフェイス名は"I"から始めます。）この例では、`IDrawble`インターフェイスは単一のオペレーション`Draw`を定義しています。

全てのインターフェイスは _abstract_ ですよってプログラムは`IDrawable`のインスタンスを作成できません。例えば、以下のコードはコンパイルエラーになります。

```cpp
IDrawable draw;
draw.Draw();
```

代わりに、グラフィックライブラリは`IDrawable`インターフェイスが実装されたオブジェクトを提供します。例えば、ライブラリはshapeオブジェクトとbitmapオブジェクトを描画のために提供します。C++では、共通のベースクラスを継承することにより実現します。

```cpp
class Shape : public IDrawable
{
public:
    virtual void Draw();    // Override Draw and provide implementation.
};

class BitMap : public IDrawable
{
public:
    virtual void Draw();    // Override Draw and provide implementation.
};
```

`Shape`と`Bitmap`クラスはdrawableオブジェクトの２つの明確な形式を定義します。各々のクラスは`IDrawable`から継承されます。また、各自の`Draw`メソッドの実装を提供します。当然、２つの実装はかなり違っているかもしれません。例えば、`Shape:Draw`メソッドは線のラスタライズをし、一方で`Bitmap::Draw`はピクセル配列をblitするかもしれません。

プログラムはグラフィックスライブラリを使って`Shape`と`Bitmap`オブジェクトを通して、`Shape`や`Bitmap`のポインタを直接扱うのではなく、`IDrawable`ポインタを操作します。

```cpp
IDrawable *pDrawable = CreateTriangleShape();

if(pDrawable)
{
    pDrawable->Draw();
}
```

ここでは、IDrawableポインタの配列をループする例を示します。配列は