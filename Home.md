# batでなんでもできそう

たまたまググッて出てきた幾つかの技術を組み合わせたら大変便利過ぎて危険だったので
githubに逐次メモる/どうせプライベートに出来ないなら盛大にメモっておくテスト

# 経緯と概要
きっかけはこの一行との出会い

    @powershell -NoProfile -ExecutionPolicy Unrestricted "$s=[scriptblock]::create((gc "%~f0"|?{$_.readcount -gt 1})-join"`n");&$s" %*&goto:eof
この一行を先頭に書いておくとPowerShellスクリプトをbat拡張子で実行出来る
仕組みとしては自身の再起呼び出しで、batとしては自身を再起呼び出し後即終了、PowerShellスクリプトとしては一行目はコメントアウトされる。……多分。
この時点で実行ポリシーもくそもあったもんじゃない危険な感じに。

    @powershell -WindowStyle Hidden -NoProfile -ExecutionPolicy Unrestricted "$s=[scriptblock]::create((gc "%~f0"|?{$_.readcount -gt 1})-join"`n");&$s" %*&goto:eof
こんな感じにすると起動時のconhostも非表示に出来る。

