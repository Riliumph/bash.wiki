# command_not_found_handle

Bashのリファレンスは[ここ](https://www.gnu.org/software/bash/manual/html_node/Command-Search-and-Execution.html#Command-Search-and-Execution-1)

項目3に書かれている。

> 名前がシェル関数でもシェル組み込みコマンドでもなく、かつスラッシュ (/) を含まない場合、Bash はその名前の実行可能ファイルを探すために $PATH に含まれる各ディレクトリを検索する。Bash は複数回の PATH 検索を避けるため、実行可能ファイルの完全パスをハッシュテーブルに記憶する（hash 組み込みコマンドの説明を参照）。コマンドがハッシュテーブルに見つからなかった場合のみ、Bash は $PATH 全体を再検索する。検索に失敗した場合、シェルは command_not_found_handle という名前のシェル関数が定義されているかを調べる。  
> その関数が存在する場合、Bash は元のコマンド名とその引数を引数として、その関数を独立した実行環境 (separate execution environment) で実行する。また、その関数の終了ステータスがその実行環境の終了ステータスとなる。  
> その関数が定義されていない場合、シェルはエラーメッセージを表示し、終了ステータス 127 を返す。

## Bashの親子関係を整理する

Bashには[PIDを取得する方法](https://qiita.com/laikuaut/items/1daa06900ad045d119b4)が多数ある。

|手法|説明|
|:--:|:--|
|_**特殊パラメータ**_||
|`$$`|シェルのPIDに展開される。ただし、サブシェルでは「top-level-pid」に置き換わって展開されるので注意。|
|`$!`|最後に実行されたBG非同期コマンドのPIDに展開される|
|_**シェル変数**_||
|`$BASHPID`|現在の`bash`のPIDに展開される。サブシェルでも「サブシェルのPID」に置き換わって展開される。素直。|
|`$PPID`|発呼シェルの親のPIDに展開される。ReadOnly|

## 今回使った関数の改造

```bash
command_not_found_handle()
{
  printf 'handler: BASHPID=%s $$=%s SUB=%s\n' "$BASHPID" "$$" "$BASH_SUBSHELL"
  （省略）
}
---
$ hogehoge
handler: BASHPID=122240 $$=121991 SUB=0
hogehoge: command not found
```

この結果から、`command_not_found_handle`関数は確かにサブシェルで動いていることが分かる。

サブシェルで動いているので、`history -d 2`してもターミナルの履歴に影響はないし、`export COMMAND_NOT_FOUND=1`を定義しても親に戻れば消えてしまう。
