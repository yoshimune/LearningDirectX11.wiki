Welcome to the LearningDirectX11 wiki!

# このプロジェクトは
DirectX11を理解し、DirectX11を利用したアプリケーションを作成出来るようになるための学習用プロジェクトです。

# 目標

1. 基本的なWindowsアプリケーションの作成方法を理解する
2. 

## 基本的なWindowsアプリケーションの作成方法を理解する

[Get Started with Win32 and C++](https://docs.microsoft.com/ja-jp/windows/desktop/learnwin32/learn-to-program-for-windows)  
この辺を参考に

1. アプリケーションの基本的なライフサイクル
2. ウィンドウの作成
3. ComPtr の使い方を学ぶ

をする。

## 基本的なDirectXの使い方を理解する

[Create your first Windows app using DirectX](https://docs.microsoft.com/ja-jp/windows/desktop/direct3dgetstarted/building-your-first-directx-app)  
この辺を参考に

やる
1. Input、VertexBuffer、IndexBuffer など各種バッファをバインドする
2. 自作のVertexShader・PixelShaderを適用させる
  1. Lambert、Phong、Ambient を実装
3. Update() でアニメーションさせる

やらない
* fbxなど3Dもでるファイルを読み込み
* PBR