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

# 更なる凶悪な発展
以下のコードによる。

    @powershell -NoProfile -ExecutionPolicy Unrestricted "$s=[scriptblock]::create((gc \"%~f0\"|?{$_.readcount -gt 1})-join\"`n\");&$s" %*&goto:eof
    
    $assemblies = (
     "System"
    )
    
    $src = @"
    
    using System;
    public static class cstest {
            public static void main(string[] args) {
                Console.WriteLine(args[0]);
            }
        }
    
    "@
    
    Add-Type -ReferencedAssemblies $assemblies -TypeDefinition $src -Language CSharp
    [cstest]::main('hello!')
「PowerShellスクリプトでC#コードを実行する」スクリプトを上記batに食わせてみたら問題無く稼働してしまった。  
わざわざ説明すれば「C# on PowerShell on bat」という事になっている。……多分。  
実行ポリシーだなんだどころかコンパイル要らずでC#コードを実行出来てしまった。くわばらくわばら。  
試しにWPF叩いてみたけど問題無くGUIアプリとして動く。マジかよ。

# どうヤバいのか
生でソース見える割に脆弱性レベルで見逃される可能性を感じる。試してないけど各種アンチウィルスソフトに対して極めて凶悪そう。  
実行権限はデフォルトで管理者ほどではないにせよ、「自身を管理者実行で再度呼び出すbat(※あります)」と組み合わせるともはや  
取り返しのつかない事になる気がする。  
利便性で言っても正直すんごい。ps1と違って確実にダブルクリックだけで動かせるし、何より.NET Frameworkのバージョンを気にした  
コンパイル作業が要らない。  
.NET Frameworkのバージョンは恐らく実行しているOS上でのPowerShellのバージョンに依存するはず。……んーがそもそも  
「実行時に自動的に判定される」という点だけで超便利。  
開発者にはきっと「3.5と4.xでコンパイル分けなくてええねん」て言えば「(@益@.:;)ﾉｼ なんだと」てなるのでは。

# 既知のデメリット
とりあえず各種エディタでデフォルトでbatとして認識されるので実に自動補完されないとかハイライトされないとかなる。  
一番外側がbatなせいで文字コード問題を抱えている。……ような気がする。  
凄すぎていずれHTAみたいに世界の敵みたいになっていかないか心配でならない。  

# これほんとに便利？
まともな開発者に業務用としてわざわざプッシュするほどでは無いと思います。  
アイコンがどうたらとか署名とか考えたらデメリットばかり出てくるはず。  
「ほんのちょっとした事をスクリプトでやりたいねん」てPythonとかRubyとか使ってた人には  
「何も弄っていない生のWindowsで動くんですよこれ」て思うとメリットが見えてくるかもしれません。
何ならVB.NETだとかJScriptも動くはずです。やべぇ。

# ToDo
+ csファイルを読み込んでそのまま実行出来るような予感がするので試す 文字コード的にもこのほうが良いのか
