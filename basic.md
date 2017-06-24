# Lua 基礎

## requireとmoduleの違い
  -「require では、モジュール名」・「dofile では、Lua ファイルの実ファイルパス」を指定
  - require では、どのモジュールがロード済みか管理しており、重複呼び出し時は、再度のロードは行わない。dofile は指定の都度ロードする。
  - require では、Lua ファイルだけでなく、DLLも同形式で扱える。
  - （love2dでexe化する場合、requireでLuaファイルを読み込まないとexeと同じフォルダにluaファイルを置く必要がある）