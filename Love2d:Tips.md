# Love2dプロジェクトのexe化

<https://love2d.org/wiki/Game_Distribution_(日本語)>

  * love2dプロジェクトを、フォルダ内のファイルをすべてZipに圧縮（プロジェクトフォルダは含めない）
  * Zipファイルの拡張子をloveに変更。
  * 以下のコードでexe化。`copy /b "C:\Program Files (x86)\love-0.10.2-win32\love.exe"+[project].love [project].exe`

dofileでLuaファイルを読み込む場合、exeと同じフォルダに読み込むLuaファイルを置く必要がある。

requireでLuaファイルを読み込む場合は不要。

# フルスクリーン対応

以下のコードをlove.loadに追加。

`love.window.setFullscreen( true, 'exclusive' )`

終了はAlt+F4。ESCキーで終了できるようにするには以下のコードを追加。

    function love.keypressed(key, scancode, isrepeat) 
      if key == 'escape' then
        love.event.quit( )
      end
    end

フルスクリーンをF4キーで切り替えるには以下のコードをlove.keypressedに追加。  
※ love.loadで変数fullScreenを初期化すること。

    if key == 'f4' then
      fullScreen = not fullScreen
      love.window.setFullscreen( fullScreen, 'exclusive' )
    end

# リソース自動読み込み
[Gist](https://gist.github.com/hiz1/8745f65b6b4a94b837107207ca9027e6)


# スプライト

# デバッグモード

`deug.debug()`でデバッグモードに入る。使い方は要調査。