# Love2dプロジェクトのexe化

<https://love2d.org/wiki/Game_Distribution_(日本語)>

  * love2dプロジェクトを、フォルダ内のファイルをすべてZipに圧縮（プロジェクトフォルダは含めない）
  * Zipファイルの拡張子をloveに変更。
  * 以下のコードでexe化。
    >copy /b "C:\Program Files (x86)\love-0.10.2-win32\love.exe"+[project].love [project].exe

dofileでLuaファイルを読み込む場合、exeと同じフォルダに読み込むLuaファイルを置く必要がある。

requireでLuaファイルを読み込む場合は不要。

# フルスクリーン対応

# ダイアログ作成