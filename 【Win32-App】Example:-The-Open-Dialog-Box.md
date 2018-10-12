This page refers to 【[Example: The Open Dialog Box](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/example--the-open-dialog-box)】


`Shape` の例は幾分複雑になっていました。実際のWindowsプログラムで使用する可能性のあるCOMオブジェクト、Open dialog boxを見てみましょう

「Open dialog box」を見せるには、プログラムでCommon Item DialogオブジェクトとよばれるCOMオブジェクトを使用します。Common Item Dialogは[IFileOpenDialog](https://msdn.microsoft.com/library/windows/desktop/bb775834)と呼ばれるインターフェイスを実装しています。このインターフェイスはShobjid.hヘッダーファイルで宣言されています。

このプログラムでは、Open dialog boxをユーザーに表示します。もしユーザーがファイルを選択した場合、プログラムはファイル名を含めたダイアログボックスを表示します。

```cpp

```

**Next:[[【Win32 App】Creating an Object in COM|【Win32 App】Creating an Object in COM]]**