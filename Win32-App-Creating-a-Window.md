This page refers to 【[Creating a Window](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/creating-a-window)】

# Window Classes

_window class_ はいくつかのウィンドウが共通する可能背のある一連の動作を定義します。例えば、ボタングループでそれぞれのボタンがボタンクリックで似たような動作をする、などです。もちろん、ボタンは完全に同一ではありません。各ボタンは、それぞれのテキストを保持し、それぞれの座標を持っています。それぞれのウィンドウで固有のデータは_insatance data_と呼ばれます。

全てのウィンドウはウィンドウクラスと関連付けられていないといけません。たとえ、プログラムが一つのインスタンスのみを作成する場合でも同様です。理解する上で重要なのはウィンドウクラスC++で言うところの"class"と異なるものだということです。むしろ、OSによって内部的に使用されるデータ構造です。ウィンドウクラスは実行中にシステムに登録されます。新しいウィンドウクラスを登録する場合は、[WNDCLASS](https://msdn.microsoft.com/library/windows/desktop/ms633576)構造体を入力します。

```cpp
// Register the window class.
const wchar_t CLASS_NAME[] = L"Sample Window Class";

WNDCLASS wc = {};

wc.lpfnWndProc = WindowProc;
wc.hInstance = hInstance;
wc.lpszClassName = CLASS_NAME;
```

* `lpfnWndProc` はアプリケーション定義関数が_window procedure_または`WindowProc`を呼び出すためのポインタです。_window procedure_はほとんどのウィンドウの動作を定義します。_window procedure_については後で詳述します。
* `hInstance` はアプリケーションインスタンスのハンドルです。`wWinMain`の引数から取得してください。
* `lpszClassName` はウィンドウクラスを識別する文字列です。

クラス名は現在のプロセスに対してローカルとなっています。よって名前はプロセス内でユニークになっている必要があります。しかし、標準のWindowsコントロールにもクラスがあります。もし、このコントロールのうちいくつかを使用する場合、コントロールクラス名がコンフリクトしないように名前を取り上げる必要があります。例えば、ボタンを制御するウィンドウクラスは"Button"です。

[WNDCLASS](https://msdn.microsoft.com/library/windows/desktop/ms633576) 構造体は、ここでは表示されていない別のメンバーを持っています。今回はそれらのメンバーには0をセットしています。MSDNのドキュメントにこの構造体の詳細が説明されています。

次に、[WNDCLASS](https://msdn.microsoft.com/library/windows/desktop/ms633576)構造体のアドレスを[RegisterClass](https://msdn.microsoft.com/library/windows/desktop/ms633586)関数に渡します。この関数はウィンドウクラスをOSに登録します。

```cpp
RegisterClass(&wc);
```

# Creating the Window

新しいウィンドウインスタンスを作成するために、[CreateWindowEx](https://msdn.microsoft.com/library/windows/desktop/ms632680)関数を呼び出します。

```cpp
//Create the window.

HWND hwnd = CreateWindowEx(
	0,								// Optional window styles.
	CLASS_NAME,						// Window class
	L"Learn to Program Windows",	// Window text
	WS_OVERLAPPEDWINDOW,			// Window style

	// Size and position
	CW_USEDEFAULT, CW_USEDEFAULT, CW_USEDEFAULT, CW_USEDEFAULT,

	NULL,		// Parent Window
	NULL,		// Menu
	hInstance,	// Instance handle
	NULL		// Additional application data
);

if (hwnd == NULL)
{
	return 0;
}
```

各パラメータの詳細はMSDNのドキュメントを参考にしてください。ここでは簡単な紹介に留めます。

* 最初の引数は、ウィンドウにいくつかのオプションビヘイビア（例えば、透明なウィンドウ）を指定できます。この引数に0をセットするとデフォルトのビヘイビアになります。
* `CLASS_NAME` はウィンドウクラスの名前です。
* ウインドウテキストは異なる形式のウィンドウから異なる方法で使用されます。もしウィンドウがタイトルバーを持つ場合、テキストはタイトルバーで表示されます。
* ウインドウスタイルは、ウインドウのいくつかの[ルック・アンド・フィール](https://ja.wikipedia.org/wiki/%E3%83%AB%E3%83%83%E3%82%AF%E3%83%BB%E3%82%A2%E3%83%B3%E3%83%89%E3%83%BB%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB)を定義するフラグをセットします。定数**WS_OVERLAPPEDWINDOW**は実際にはいくつかのビット単位の**OR**と組み合わせたフラグです。これらのフラグと合わせてウインドウタイトルバー、ボーダー、システムメニュー、最小化最大化ボタンを提供します。このフラグの設定は、トップレベルアプリケーションでは最も一般的な形式になっています。
* ポジションとサイズは、デフォルトの定数**CW_USEDEFAULT**を指定しています。
* 次の引数は新しいウィンドウのParentWindow（もしくはOwnerWindow）を設定します。子ウィンドウを作る場合は設定します。トップレベルウィンドウの場合は**NULL**を指定します。
* アプリケーションウィンドウでは、次の引数がウィンドウのメニューを定義します。この例ではメニューは使用しません。よって値は**NULL**です
* _hInstance_はインスタンスハンドルです。参照：[WinMain: The Application Entry Point](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/winmain--the-application-entry-point)
* 最後の引数は**void* **形式の任意のポインタです。この値をwindow　procedureへデータ構造を渡すために使うことができます。使い方の例：[Managing Application State](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/managing-application-state-)

[CreateWindowEx](https://msdn.microsoft.com/library/windows/desktop/ms632680) は新しいウィンドウのハンドルか0を返します(関数がエラーを起こした場合は0を返す)。ウィンドウの表示するには[ShowWindow](https://msdn.microsoft.com/library/windows/desktop/ms633548)へウィンドウハンドルを渡します。

```cpp
ShowWindow(hwnd, nCmdShow);
```

_hwnd_ パラメーターは[CreateWindowEx](https://msdn.microsoft.com/library/windows/desktop/ms632680)から返されたウィンドウハンドルです。_nCmdShow_ パラメータはウィンドウの最小化・最大化に使用することができます。OSはこの値を**wWinMain**関数を通してプログラムに渡します。

これはウインドウを作成する完全なコードです。`WindowProc`を関数記述より先に宣言することを覚えておいてください。

```cpp
// Register the window class.
const wchar_t CLASS_NAME[] = L"Sample Window Class";

WNDCLASS wc = {};

wc.lpfnWndProc = WindowProc;
wc.hInstance = hInstance;
wc.lpszClassName = CLASS_NAME;

RegisterClass(&wc);

//Create the window.

HWND hwnd = CreateWindowEx(
	0,								// Optional window styles.
	CLASS_NAME,						// Window class
	L"Learn to Program Windows",	// Window text
	WS_OVERLAPPEDWINDOW,			// Window style

	// Size and position
	CW_USEDEFAULT, CW_USEDEFAULT, CW_USEDEFAULT, CW_USEDEFAULT,

	NULL,		// Parent Window
	NULL,		// Menu
	hInstance,	// Instance handle
	NULL		// Additional application data
);

if (hwnd == NULL)
{
	return 0;
}

ShowWindow(hwnd, nCmdShow);
```

# まとめ

**ウィンドウを表示する方法**
1. ウィンドウクラスを作成・登録する
2. ウィンドウのインスタンスを作成する
2. ウィンドウのインスタンスを表示する


ウィンドウは作成されました。ウィンドウにはなんのコンテンツも含まれていません。実際のGUIアプリケーションでは、ユーザーとOSからのイベントに反応を返します。次のセクションでは、ウィンドウメッセージがこの種の対話性を提供する方法について説明します。

**Next:[[【Win32 App】Window Messages|【Win32 App】Window Messages]]**
