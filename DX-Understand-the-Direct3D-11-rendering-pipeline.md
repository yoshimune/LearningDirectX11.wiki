https://docs.microsoft.com/ja-jp/windows/desktop/direct3dgetstarted/understand-the-directx-11-2-graphics-pipeline

前回までで、DirectX device resouces を使って描画ができるウインドウをどうやって作成するか、を学びました。今回は、どうやってグラフィックスパイプラインを構築するか、グラフィックスパイプラインに接続する場所について学びます。

グラフィックスパイプラインを定義する２つのDirect3Dインターフェイスがあったことを思い出すでしょう。[ID3D11Device](https://msdn.microsoft.com/library/windows/desktop/dn280493)はGPUとリソースの仮想表現を提供します。[ID3D11DeviceContext](https://msdn.microsoft.com/library/windows/desktop/dn280498)はパイプラインのグラフィックスプロセス提供します。典型的には、**ID3D11Device**のインスタンスは、シーン上のグラフィックスプロセスの開始時に必要なGPUリソースの設定と取得に使います。また、**ID3D11DeviceContext**は、グラフィックスパイプライン上のそれぞれ適切なシェーダーステージのときにこれらのリソースの処理するためにつかいます。通常、シーンのセットアップ時、またはデバイスが変更されたときのみ**ID3D11Device**メソッドを呼びます。一方で、**ID3DDeviceContext**はフレームを表示するたび毎回呼ばれます。

この例では、簡単なvartex-shaded cubeの回転表示に合わせて最小のグラフィックスパイプラインの作成と設定をしています。表示に必要なリソースをおよそ最小のセットで例示します。ここでこの情報を呼んでいるときに、レンダリング死体シーンをサポートするためにそれを拡張しなければならない場合の例題の制限に注意してください。

この例は２つのグラフィックスC++クラスをカバーしています。デバイスリソース管理クラスと、3Dシーンレンダリングクラスです。このトピックは特に3Dシーンレンダラに焦点をあてています。

