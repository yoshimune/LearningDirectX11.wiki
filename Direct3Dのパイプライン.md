Direct3D 11 のプログラマブルパイプラインは、リアルタイムゲームのグラフィックを生成するためにデザインされています。このセクションはDirect3D 11 のプログラマブルパイプラインの解説をします。

↓のダイアグラムは、入力から出力までの、それぞれのプログラマブルステージでのデータフローを表しています。  
![](images/Direct3DPipeline/1.jpg)
https://docs.microsoft.com/en-us/windows/desktop/direct3d11/overviews-direct3d-11-graphics-pipeline

Direct3D 11 のグラフィックスパイプラインは、Direct3D 10と同じステージサポートしています。また、追加されたステージもあります。  
Direct3D 11 APIを使って全てのステージの設定を行うことができます。シェーダーコア機能のブロック（ダイアグラム中で角丸長方形部分）はHLSLを使ってプログラミングすることができます。ご覧のように、これにより、パイプラインは非常に柔軟で適応性があります。

**参考**  
[Graphics Pipeline](https://docs.microsoft.com/en-us/windows/desktop/direct3d11/overviews-direct3d-11-graphics-pipeline)

## InputAssemblerStage

Direct3D 10 以上のAPIは、パイプライン中の機能部分と入力部分を分離しました。パイプライン最初のステージは入力アセンブラ(input-assembler(IA))ステージです。

入力アセンブラステージの目的は、プリミティブデータ（ポイント、ライン、三角形など）をユーザーが用意したバッファから読み込み、そのデータを他のパイプラインステージが使用するプリミティブにアセンブルすることです。入力アセンブラステージは、頂点をいくつかの異なるプリミティブタイプ（line list, triangle strips、隣接プリミティブなど）にアセンブルすることができます。新しいプリミティブタイプはジオメトリシェーダーサポートに含まれました。

隣接情報はアプリケーション中のジオメトリシェーダー内のみで確認することができます。もしジオメトリシェーダーが三角形の隣接情報とともに呼び出された場合、インスタンスでは、入力データに三角形毎の3つの頂点と三角形ごとの隣接情報データが含まれます。

プリミティブをアセンブルしている最中、入力アセンブラの２つ目の目的は、シェーダーを効率よく作成するためのセマンティクス（[system-genetrated values](https://msdn.microsoft.com/library/windows/desktop/bb509647)）をアタッチすることです。セマンティクスはテキスト文字列です。3つ全てのシェーダーステージはcommon shader core から構築されています。また、シェーダーコアはセマンティクス（例えば、プリミティブID・インスタンスID・頂点ID）を使用します。これによりシェーダーステージの加工されていないプリミティブ・インスタンス・頂点に限り処理不可を低減できます。

パイプラインダイアグラムで見たとおり、一つの入力アセンブラステージはメモリからデータを読み込みます。そのデータをプリミティブにアセンブルし、セマンティクスをアタッチして頂点シェーダステージへ渡します。

**参考**  
**[Input-Assembler Stage](https://docs.microsoft.com/en-us/windows/desktop/direct3d11/d3d10-graphics-programming-guide-input-assembler-stage)**

## 

## 参考

[Graphics Pipeline](https://docs.microsoft.com/en-us/windows/desktop/direct3d11/overviews-direct3d-11-graphics-pipeline)