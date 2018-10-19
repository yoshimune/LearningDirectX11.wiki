https://docs.microsoft.com/ja-jp/windows/desktop/direct3dgetstarted/understand-the-directx-11-2-graphics-pipeline

前回までで、DirectX device resouces を使って描画ができるウインドウをどうやって作成するか、を学びました。今回は、どうやってグラフィックスパイプラインを構築するか、グラフィックスパイプラインに接続する場所について学びます。

グラフィックスパイプラインを定義する２つのDirect3Dインターフェイスがあったことを思い出すでしょう。[ID3D11Device](https://msdn.microsoft.com/library/windows/desktop/dn280493)はGPUとリソースの仮想表現を提供します。[ID3D11DeviceContext](https://msdn.microsoft.com/library/windows/desktop/dn280498)はパイプラインのグラフィックスプロセス提供します。典型的には、**ID3D11Device**のインスタンスは、シーン上のグラフィックスプロセスの開始時に必要なGPUリソースの設定と取得に使います。また、**ID3D11DeviceContext**は、グラフィックスパイプライン上のそれぞれ適切なシェーダーステージのときにこれらのリソースの処理するためにつかいます。通常、シーンのセットアップ時、またはデバイスが変更されたときのみ**ID3D11Device**メソッドを呼びます。一方で、**ID3DDeviceContext**はフレームを表示するたび毎回呼ばれます。

この例では、簡単なvartex-shaded cubeの回転表示に合わせて最小のグラフィックスパイプラインの作成と設定をしています。表示に必要なリソースをおよそ最小のセットで例示します。ここでこの情報を呼んでいるときに、レンダリング死体シーンをサポートするためにそれを拡張しなければならない場合の例題の制限に注意してください。

この例は２つのグラフィックスC++クラスをカバーしています。デバイスリソース管理クラスと、3Dシーンレンダリングクラスです。このトピックは特に3Dシーンレンダラに焦点をあてています。

# What does the cube renderer do?
グラフィックスパイプラインは3Dシーンレンダラークラスによって定義されます。シーンレンダラーは以下のことが可能です。

* Uniform dataを保持するためのコンスタントバッファを定義する
* 頂点シェーダが三角形を正しく走査できるようにするために、オブジェクトの頂点情報と対応するインデックスバッファを保持しておくためのvertex buffer を定義する。
* テクスチャリソースとリソースビューを作成する
* シェーダーオブジェクトをロードする
* それぞれのフレームを表示するためにグラフィックスデータを更新する
* スワップチェーンにグラフィックスを描画する

最初の4つのプロセスは典型的には[ID3D11Device](https://msdn.microsoft.com/library/windows/desktop/dn280493)インターフェイスメソッドをグラフィックリソースの初期化と管理のために使用します。そして、最後の2つは[ID3D11DeviceContext](https://msdn.microsoft.com/library/windows/desktop/dn280498)インターフェイスメソッドをグラフィックスパイプラインの管理と実行のために使います。

**Renderer**クラスのインスタンスはメインプロジェクトクラスのメンバー変数として作成され管理されます。**DeviceResources**インスタンスはいくつかのクラス（メインプロジェクトクラス、App viewprovider クラス、Renderer）と共有するポインターとして管理されます。もし、Rendererを自作のクラスと交換した場合、共有ポインタメンバーとして**DeviceResources**インスタンスの宣言とアサインを考慮してください。

```cpp
std::shared_ptr<DX::DeviceResources> m_deviceResources;
```

**DeviceResources**インスタンスが**App**クラスの**Initialize**メソッド内で作成された後に、クラスコンストラクタ（または初期化メソッド）にポインタを渡してください。もし代わりにメインクラスが完全に**DeviceResources**インスタンスを所有したい場合は、**weak_ptr**参照を渡すこともできます。

# Create the cube renderer
この例では、シーンレンダラークラスを以下のメソッドを使って整理します。

* **CreateDeviceDependentResources**: シーンが初期化されるまたは再起動する必要があるときに呼び出されます。このメソッドはinitial vertexデータ、テクスチャ、シェーダー、他のリソースをロードし、initial constantとvertex バッファを構築します。典型的には、ここでのほとんどの作業は[ID3DDevice](https://msdn.microsoft.com/library/windows/desktop/dn280493)メソッドを用いて完了しています。([ID3D11DeviceContext](https://msdn.microsoft.com/library/windows/desktop/dn280498)ではなく)
* **CreateWindowSizeDependentResources**: ウィンドウステートが変更されたときに呼ばれます。リサイズの発生時、回転の変更時のようなときです。このメソッドは変換行列を再構築します。これらはカメラのようなものです。
* **Update**: 典型的には、即時的なゲームステートを管理するプログラムの一部から呼ばれます。この例では、**Main** クラスからのみ呼ばれます。このメソッドには、いくつかのレンダリングに影響を与えるゲームステート情報（オブジェクトの位置、アニメーションフレームの更新、ライトレベルやゲーム物理の変更などのグローバルなゲームデータなど）を読みこませます。これの入力はフレームごとのコンスタントバッファとオブジェクトデータの更新に使われます。
* **Render**: 典型的には、ゲームループを管理するプログラムの一部から呼ばれます。このケースでは、**Main**クラスから呼ばれます。このメソッドはグラフィックスパイプラインを構築します。シェーダーのバインド、バッファーとリソースをシェーダーステージにバインド、現在のフレームに描画を発生させる、などです。

これらのメソッドはアセットを使用したDirect3Dでシーンをレンダリングするためのビヘイビア本体を含みます。もしこの例を新しいレンダリングクラスに拡張する場合は、メインプロジェクトクラスに以下を宣言してください。

```cpp
std::unique_ptr<Sample3DSceneRenderer> m_sceneRenderer;
```

を以下に変更してください

```cpp
std::unique_ptr<MyAwesomeNewSceneRenderer> m_sceneRenderer;
```

もう一度、この例はメソッドが同じシグネチャを実装していることを前提としています。もしシグネチャが変わっていた場合、**Main**ループを確認し、それに応じて変更します。

# Create device dependent resources

**CreateDeviceDependentResources** は、[ID3D11Device](https://msdn.microsoft.com/library/windows/desktop/dn280493)呼び出しを使ってシーンとリソース初期化のための全てのオペレーションを統合します。このメソッドは、Direct3Dデバイスがシーンの初期化がされた（または再生成された）ことを前提としています。全てのシーンの特定のグラフィックリソースを再生成または再ロードします。vertex,pixelシェーダー、頂点・インデックスバッファ、その他のリソース（例えば、テクスチャとそれに対応するビュー）などです。

**CreateDeviceDependentResources**を見てみましょう
