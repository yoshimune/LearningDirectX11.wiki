※建設中…

# SwapChain とは

スワップチェーンは、レンダリング結果と画面表示の切り替えを行って、レンダリング結果を画面に表示するために使う機能です。データ構造はレンダリングするためのバッファのコレクションとなっています。

今回のサンプルでは、スワップチェーンにフロントバッファとバックバッファの２つのバッファを設定します。フロントバッファはディスプレイデバイスに渡して画面表示に使います。バックバッファにはレンダリング結果を書き込みます。フロントバッファとバックバッファを切り替えることにより、レンダリング結果を次々と画面に表示することを実現します。

![](images/03_03_swapchain)

# SwapChain が定義するもの

SwapChain は以下の特性を定義します

* レンダーエリアサイズ
* 表示するリフレッシュレート
* ディスプレイモード
* サーフェイスフォーマット

# SwapChain の作成

とりあえず、SwapChainno

```cpp
// D3D Device から DXGI Device を検索します
ComPtr<IDXGIDevice1> dxgi_device;
DX::ThrowIfFailed(d3d_device_.As(&dxgi_device));

// 現在のデバイスで動作中の物理アダプタ(GPU またはカード)を初期化します。
ComPtr<IDXGIAdapter> dxgi_adapter;
DX::ThrowIfFailed(dxgi_device->GetAdapter(dxgi_adapter.GetAddressOf()));

// アダプタから親ファクトリを入手します
ComPtr<IDXGIFactory2> dxgi_factory;
DX::ThrowIfFailed(dxgi_adapter->GetParent(IID_PPV_ARGS(dxgi_factory.GetAddressOf())));

// スワップチェーン作成のためのディスクリプタを作成します。
DXGI_SWAP_CHAIN_DESC1 swap_chain_desc = {};
swap_chain_desc.Width = back_buffer_width;
swap_chain_desc.Height = back_buffer_height;
swap_chain_desc.Format = back_buffer_format;
swap_chain_desc.SampleDesc.Count = 1;
swap_chain_desc.SampleDesc.Quality = 0;
swap_chain_desc.BufferUsage = DXGI_USAGE_RENDER_TARGET_OUTPUT;
swap_chain_desc.BufferCount = back_buffer_count;

DXGI_SWAP_CHAIN_DESC fs_swap_chain_desc = {};
fs_swap_chain_desc.Windowed = TRUE;

// Win32 windowからスワップチェーンを作成します。
DX::ThrowIfFailed(dxgi_factory->CreateSwapChainForHwnd(
	d3d_device_.Get(),
	window_,
	&swap_chain_desc,
	&fs_swap_chain_desc,
	nullptr,
	dxgi_swap_chain_.ReleaseAndGetAddressOf()
));
```


# 参考
[How To: Create a Swap Chain](https://docs.microsoft.com/en-us/windows/desktop/direct3d11/overviews-direct3d-11-devices-create-swap-chain)
[DXGI プログラミング ガイド](https://msdn.microsoft.com/ja-jp/library/ee418147(v=vs.85).aspx)