This page refers to 【[Managing the Lifetime of an Object](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/managing-the-lifetime-of-an-object)】

まだ触れていないCOMインターフェースのルールがあります。全てのCOMインターフェースは、[IUnknown](https://msdn.microsoft.com/library/windows/desktop/ms680509)と呼ばれるインターフェースを直接的もしくは間接的に継承する必要があります。このインターフェイスは、COMオブジェクトがサポートしなければならないいくつかのベースライン機能を提供します。

IUnknownインターフェイスは以下のメソッドを定義します。

* [QueryInterface](https://msdn.microsoft.com/library/windows/desktop/ms682521)
  * プログラムが実行中に機能の照会を出来るようになります。詳細は次のセクションで扱います。
* [AddRef](https://msdn.microsoft.com/library/windows/desktop/ms691379)
* [Release](https://msdn.microsoft.com/library/windows/desktop/ms682317)
  * AddRef と Release はオブジェクトのライフタイムコントロールに使用されます。これはこのトピックで扱います。

# Reference Counting
プログラムが何をしているかにかかわらず、リソースの割当、解放は行われます。リソースの割当は簡単です。いつリソースが開放されるかを知ることは困難です。特に、リソースのライフタイムが現在のスコープを超えている場合はより困難となります。この問題はCOMに限ったことではありません。ヒープメモリに割り当てる形式のプログラムのうちいくつかは、同じ問題を解決しています。例えば、C++は自動デストラクタが使用され、C#とJavaではガベージコレクションが使用されます。COMは参照カウント(reference counting)という方法を用います。

全てのCOMオブジェクトは内部的なカウントを保持しています。これは参照カウントとして知られています。参照カウントは、いくつのアクティブなオブジェクトへの参照があったかを追跡しています。参照カウントが0になったとき、オブジェクトは自身を削除します。大事なことなので二回言います。オブジェクトは自身を削除します。プログラムは決して明示的にオブジェクトを削除することはありません。

ここでは、参照カウントのルールを説明します。

* 最初にオブジェクトを生成したとき、参照カウントは1となる。この時点でプログラムにはオブジェクトに対する単一のポインタがあります。
* プログラムは新しい参照をポインタから複製する。ポインタを複製するとき、**AddRef**をオブジェクトから呼び出す必要がある。このメソッドは参照カウンタを一つ増やす。
* ポインタを使い終えたら、[Release](https://msdn.microsoft.com/library/windows/desktop/ms682317)を呼び出す必要がある。**Release**メソッドは参照カウンタを1減らす。またポインタを無効にする。**Release**を呼んだ後に再びポインタを使用することはできない。
* 全てのポインタで**Release**を呼んだら、オブジェクトの参照カウンタは0となり、オブジェクトは自身を削除する



**Next:[[【Win32 App】Managing the Lifetime of an Object|【Win32 App】Managing the Lifetime of an Object]]**