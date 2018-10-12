This page refers to 【[Initializing the COM Library?](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/initializing-the-com-library)】


COMを使うWindowsプログラムのうちいくつかは、COMライブラリを[CoInitializeEx](https://msdn.microsoft.com/library/windows/desktop/ms695279)を呼び出して初期化する必要があります。COMインターフェイスを使用するスレッドは、それぞれ個別にこの関数を呼び出す必要があります。**CoInitializeEx**は以下のとおりです。
```cpp
HRESULT CoIntializeEx(LPVOID pvReserved, DWORD dwCoInit);
```

最初の引数は予約済みで、必ずNULLとなります。二番目の引数は、プログラムが使用するスレッディングモデルを指定します。COMは２つの異なるスレッディングモデルをサポートします。_apartment threaded_と_multithreaded_です。もしapartment threadingを指定した場合、以下のような制約があります。

* シングルスレッドでそれぞれのCOMオブジェクトにアクセスします。複数のスレッド感でCOMインターフェイスポインタの共有はできません。
* スレッドはメッセージループを持ちます

もしいずれかの制約が守られない場合、multithreadedモデルを使用します。スレッディングモデルを支持する場合は_dwCoInit_引数内のフラグのうち一つをセットします。

|Flag|Description|
|---|---|
|COINIT_APARTMENTTHREADED|Apartment threaded.|
|COINIT_MULTITHREADED|Multithreaded.|

これらのフラグのうち一つを正確にセットする必要があります。一般的に。ウィンドウを作成するスレッドは**COINIT_APARTMENTTHREADED**フラグを使用すべきです。それ以外のスレッドは**COINIT_MULTITHREADED**を使用すべきです。しかし、いくつかのCOMコンポーネントは、特定のスレッディングモデルを要求します。そのような場合は、MSDNドキュメント
を参照してください。

> 実際、たとえapartment threadingを支持したとしても、_marshaling_というテクニックを使えば、スレッド間でインターフェイスの共有が可能です。マーシャリングはこのモジュールの責任範囲を超えています。重要なポイントは、apartment threadingでは、インターフェイスのポインタを単純に別のスレッドにコピーしないということです。より詳細は以下を参考にしてください[Processes, Threads, and Apartments](https://msdn.microsoft.com/library/windows/desktop/ms693344)、[Understanding and Using COM Threading Models](http://go.microsoft.com/fwlink/p/?linkid=155119)

既に言及したフラグに加えて、_dwCoInit_の引数の**COINIT_DISABLE_OLE1DDE**フラグをセットすると良いでしょう。このフラグの設定は、いくつかの古い技術である「OLE（Object Linking Embedding）1.0」に関するオーバーヘッドを回避します。

```cpp
HRESULT hr = CoInitializeEx(NULL, COINIT_APARTMENTTHREADED | COINIT_DISABLE_OLE1DDE);
```
**HRESULT**はエラーまたは成功コードを含むタイプを返します。COMのエラーハンドリングは次のセクションで取り扱います。


# Uninitializing the COM Library

CoInitilizeExが成功した場合は、[CoUnInitialize](https://msdn.microsoft.com/library/windows/desktop/ms688715)をスレッド終了前に呼び出す必要があります。この関数は引数も戻り値もありません

```cpp
CoUninitialize();
```

**Next:[[【Win32 App】Error Codes in COM|【Win32 App】Error Codes in COM]]**