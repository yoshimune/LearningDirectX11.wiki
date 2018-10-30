# D3D11CreateDevice でリンカエラー(LNK2019)がでる

* プロジェクト/プロパティ/リンカー/入力/追加の依存ファイル　を編集する
  ![1](images/Troubleshooting/1.png)
* 追加の依存ファイルに以下を入力
  ![2](images/Troubleshooting/2.png)

```
d3d11.lib
dxguid.lib
uuid.lib
kernel32.lib
user32.lib
gdi32.lib
winspool.lib
comdlg32.lib
advapi32.lib
shell32.lib
ole32.lib
oleaut32.lib
odbc32.lib
odbccp32.lib
```

※この値はWin32Gameテンプレートからコピペしたもの

-----

# WindowsSDKのバージョンが違う

他のプロジェクトを持ってきたときとかに起こる

プロジェクト/プロパティ/構成プロパティ/全般/WindowsSDKバージョン  
を変更する