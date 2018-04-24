### <b>※ 以下の作業を行う際はレジストリのバックアップ(エクスポート)を行ったうえでお願いします。</b><br>
### 　　<b>何かあった際には自己責任となることをお忘れなく。</b><br>
<br>
1. 「Windowsキー + R 」で"regedit"と入力し実行<br>
2. 「HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer」配下の以下の値を変更<br>
  * link → , REG_BINARY(バイナリ値) , 「1E 00 00 00」 を 「00 00 00 00」にする <br>
<br>
完了<br>
