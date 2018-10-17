Microsoft DirectX Graphics Infrastructure(DXGI) のルールを理解してください。DXGIは、低レベルグラフィックスとグラフィックスアダプターリソースの管理と設計に利用されるAPIセットです。これらなしにゲームグラフィックの描画はできません。

次のようにDXGIを考えてみましょう。直接GPUにアクセスし、そのリソースを管理するため、アプリケーションに記述する方法が必要です。GPUについて必要な情報で最も重要な点はピクセルを描画する場所です。これらのピクセルをスクリーンに送信できるようにするためです。典型的には、これは"back buffer"と呼ばれています。"flipped"または"swapped"させてリフレッシュシグナルで画面に送る、どこのピクセルに描画するのかを指定したGPUメモリの配置です。DXGIはその配置とバッファを使用する方法を取得できます。（swap chain と呼ばれています。）

このことを行うため、スワップチェーン書き込みのためアクセスする必要があります。そして、現在のスワップチェーンのバックバッファを表示するようウィンドウを操作します。また、この２つを接続して、OSが要求したときにバックバッファの内容でウィンドウを更新するようにする必要もあります。

スクリーンに描画するプロセスの全容は以下のとおりです。

* [CoreWindow](https://msdn.microsoft.com/library/windows/apps/br208225)を取得する
* Direct3Dデバイスとコンテキストのインターフェイスを取得する
* [CoreWindow](https://msdn.microsoft.com/library/windows/apps/br208225)内のレンダリングイメージを表示するためのスワップチェーンを作成する
* 描画するレンダーターゲットを作成し、ピクセルで描画する
* スワップチェーンを実行

# Create a window for your app
最初にすることは、ウィンドウを作成することです。最初は、[WNDCLASS](https://msdn.microsoft.com/library/windows/desktop/ms633576)のインスタンスを作成してウィンドウクラスを作成し。[RegisterClass](https://msdn.microsoft.com/library/windows/desktop/ms633586)を使って登録します。ウィンドウクラスはウィンドウの重要なプロパティを含みます。アイコン、静的メッセージの処理関数、ウインドウクラスの一意の名前などです。

```cpp
int WINAPI wWinMain(HINSTANCE hInstance, HINSTANCE, PWSTR pCmdLine, int nCmdShow)
{
	HRESULT hr = CoInitializeEx(nullptr, COINITBASE_MULTITHREADED);
	if (FAILED(hr)) { 
		return 1;
	}

	HICON hIcon = NULL;
	WCHAR szExePath[MAX_PATH];
	GetModuleFileName(NULL, szExePath, MAX_PATH);

	// Register class and create window
	{
		// Register class
		WNDCLASS wndClass;
		wndClass.style = CS_HREDRAW | CS_VREDRAW;
		wndClass.lpfnWndProc = WndProc;
		wndClass.cbClsExtra = 0;
		wndClass.cbWndExtra = 0;
		wndClass.hInstance = hInstance;
		wndClass.hIcon = hIcon;
		wndClass.hCursor = LoadCursor(nullptr, IDC_ARROW);
		wndClass.hbrBackground = (HBRUSH)GetStockObject(BLACK_BRUSH);
		wndClass.lpszMenuName = nullptr;
		wndClass.lpszClassName = L"SimpleWindowClass";

		if (!RegisterClass(&wndClass))
		{
			DWORD dwError = GetLastError();
			if (dwError != ERROR_CLASS_ALREADY_EXISTS)
			{
				return HRESULT_FROM_WIN32(dwError);
			}
		}
	}

	return 0;
}
```

```cpp
LRESULT CALLBACK WndProc(HWND, UINT, WPARAM, LPARAM);

// Windows procedure
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
{
	return DefWindowProc(hWnd, message, wParam, lParam);
}
```

次に、ウィンドウを作成します。ウィンドウサイズ情報とウィンドウクラスの名前を提供する必要があります。[CreateWindow](https://msdn.microsoft.com/library/windows/desktop/ms632679)を呼び出したとき、HWNDと呼ばれる不透明ポインタが返されます。HWNDポインタを保持しておくことと、必要なときに参照できるようにしておくことが必要です。削除、再生成、特に重要なのが、DXGIスワップチェーンの作成です。

```cpp
int x = CW_USEDEFAULT;
int y = CW_USEDEFAULT;

// This example uses a non-resizable 640 by 480 viewport for simplicity.
RECT rc;
rc.top = 0;
rc.left = 0;
rc.right = static_cast<LONG>(640);
rc.right = static_cast<LONG>(480);
AdjustWindowRect(&rc, WS_OVERLAPPEDWINDOW, FALSE);

// Create the window for our viewport.
HWND hwnd = CreateWindow(
	L"SimpleWindowClass",
	L"Cube11",
	WS_OVERLAPPEDWINDOW,
	x, y,
	(rc.right - rc.left), rc.bottom - rc.top,
	0,
	nullptr,
	hInstance,
	0
);

if (hwnd == nullptr)
{
	DWORD dwError = GetLastError();
	return HRESULT_FROM_WIN32(dwError);
}
```

ウィンドウデスクトップアプリモデルはWIndowsメッセージループのフックを含んでいます。"StaticWindowProc"関数を記述してウィンドウイベントを処理し、メインプログラムのループをループからはずす必要があります。これは必ず静的関数である必要があります。Windowsは外部クラスのコンテキストからこの関数を呼ぶためです。以下は、極力簡単にしたstatic message processing functionの例です。

```cpp
// Windows procedure
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
{
	switch (message)
	{
	case WM_DESTROY:
		PostQuitMessage(0);
		break;
	}
	return DefWindowProc(hWnd, message, wParam, lParam);
}
```

-----

# Get an interface for the Direct3D device and context

Direct3Dを使用する最初のステップはDirect3Dハードウェア（GPU）のインターフェイスを取得することです。[ID3D11Device](https://msdn.microsoft.com/library/windows/desktop/dn280493)と[ID3D11DeviceContext](https://msdn.microsoft.com/library/windows/desktop/dn280498)のインスタンスに代表されます。前者はGPUリソースの仮想表現であり、後者はデバイスに依存しない、レンダリングパイプラインとプロセスの抽象表現です。ここでは、簡単な方法を考えます。**ID3D11Device**は、稀に呼ばれるグラフィックスメソッドを含みます。通常はレンダリング発生前に、描画を開始するためにひつようなリソースの要求と設定を行います。  
一方、**ID3D11DeviceContext**は毎フレーム呼ばれます。バッファのロード、別のリソースの参照、合成方法の変更、ラスタライザステート、シェーダーの管理、これらのリソースがステートとシェーダを通過した結果を描画する、などです。

これらは、このfeature levelを設定するプロセスで最も重要なパートのうちの一つです。feature levelはDirectXにサポートする最小のハードウェアレベルを通知します。

Direct3Dデバイスとデバイスコンテキスト両方の参照(ポインタ)を入手し、それらをclass-level変数としてDeviceResourcesインスタンス(ComPtr)に格納してください。これらは、いつでも必要なときにDirect3Dデバイスかデバイスコンテキストを参照できます。

