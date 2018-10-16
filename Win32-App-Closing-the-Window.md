This page refers to 【[Closing the Window](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/closing-the-window】

ユーザーがウィンドウを閉じるとき、アクションは一連のウィンドウメッセージをトリガーします。

ユーザーは「閉じるボタン」をクリックするか、キーボードのALT+F4を押すことにより、ウィンドウを閉じることができます。これらのアクションのうちいずれかが、ウインドウは[WM_CLOSE](https://msdn.microsoft.com/library/windows/desktop/ms632617)メッセージを受信させます。WM_CLOSEメッセージは、ウィンドウが閉じる前にユーザーに促す機会を提供します。もし本当にウィンドウを閉じたい場合は、[DestroyWindow](https://msdn.microsoft.com/library/windows/desktop/ms632682)関数を呼び出します。それ以外の場合、WM_CLOSEメッセージへ単純に0を返した場合、OSはメッセージとウィンドウの破棄命令を無視します。

以下は、VM_CLOSEを扱う例です。
```cpp
case WM_CLOSE:
    if (MessageBox(hwnd, L"Really quit?", L"My application", MB_OKCANCEL) == IDOK)
    {
        DestroyWindow(hwnd);
    }
    // Else: User canceled. Do nothing.
    return 0;
```

もし何もせずにウィンドウを閉じたい場合は、単純に[DestroyWindow](https://msdn.microsoft.com/library/windows/desktop/ms632682)を呼べばよいです。しかし、このケースは短縮する場合があります。[DefWindowProc](https://msdn.microsoft.com/library/windows/desktop/ms633572)はデフォルトのアクションを実行することを思い出してください。この例のWM_CLOSEは、DefWindowProcが自動的にDestroyWindowを呼び出します。

ウィンドウが破棄されるとき、[WM_DESTROY](https://msdn.microsoft.com/library/windows/desktop/ms632620)メッセージを受け取ります。このメッセージはウィンドウがスクリーンから除去されたあとに送信されます。しかし、デストラクタが実行される前（特に、子ウィンドウが破棄される前）です。

メインアプリケーションでは、通常、[PostQuitMessage](https://msdn.microsoft.com/library/windows/desktop/ms644945)を呼び出すことによってW<_DESTROYに応答します。


```cpp
case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
```


**Next:[[【Win32 App】Managing Application State|【Win32 App】Managing Application State]]**