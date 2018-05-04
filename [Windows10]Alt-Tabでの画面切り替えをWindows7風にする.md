1.ファイル名を指定して実行にて「regedit」を入力、レジストリエディタを起動<br>

2.以下のPathへ移動<br>
`HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer`

3.以下の設定を追加<br>
`編集 > 新規作成 > DWORD(32ビット)値`

4.名前を「AltTabSettings」にし、値を「1」に設定

5.Windowsを再起動し、完了