# GaNRAC とは

GaNRAC は、実数体上の限量子消去 (real Quantifier Elimination) の実装です。

GaNRAC は、[Go言語](https://go.dev/)で記述した、[OSS (MIT ライセンス)](https://github.com/hiwane/ganrac/blob/main/LICENSE) です。

GaNRAC は、数式処理演算の一部を外部の数式処理システムに任せています。

GaNRAC は、開発途上であるため、破壊的な仕様変更があるかもしれません。多分ありません。

GaNRAC へのバグや要望は、[issue](https://github.com/hiwane/ganrac/issues) に報告をお願いします。特にバグ報告は喜びます。解けない問題もご連絡いただけるとなんとかするかもしれません。例題の登録も喜びます。

## 表記

- `>` はシェルのプロンプトを表す。
- `»` は GaNRAC のプロンプトを表す。

## インストール方法

GaNRAC は単一のバイナリファイルからなるが、数式処理演算を外部に投げるため、それらのインストールが必要となる。
なお、ox-asir は OpenXM プロトコルで通信しているため、asir と同様の I/F を用意できれば asir 以外の数式処理ソフトとも連携可能である。

GaNRAC は外部数式処理システムに依存するため、その外部数式処理システムにより実行環境が制限される。
開発者は Ubuntu/CentOS で動作確認をしている。
Windows では、SageMath や OpenXM が動作しない（はず）だが、Windows System for Linux (WSL) を用いれば動くかもしれない。

https://github.com/hiwane/ganrac/releases ([トップ](https://github.com/hiwane/ganrac) の右側にリンク）


- バイナリをダウンロードする (Go は不要)
- ソースをコンパイルする (Go が必要)
- ソースから実行する (Go が必要)


### SageMath 版バイナリの場合

1. 事前に SageMath をインストールする。
2. [releases](https://github.com/hiwane/ganrac/releases) から `ganrac-linux-amd64-sage.tar.gz` をダウンロードし、任意の場所に伸長する。
3. `ganrac-sage` を起動する。

起動メッセージの revision は git の revision を表す.

```
> ldd ./ganrac-sage 
        linux-vdso.so.1 (0x00007ffcb78f0000)
        libpython3.10.so.1.0 => /lib/x86_64-linux-gnu/libpython3.10.so.1.0 (0x00007f5582200000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f5581e00000)
        libexpat.so.1 => /lib/x86_64-linux-gnu/libexpat.so.1 (0x00007f55821cf000)
        libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f55821b3000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f55820cc000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f5582805000)
> ./ganrac-sage
GaNRAC [cas=SageMath, revision=3abbf53d0949def821ee4ad4ae22eeaa64fc2f45] see help();
START!!!!
» time(cad("adam3"));
x-4>0
time: 13.560 sec
```

ただし、SageMath 版はコンパイル時にリンクした python のバージョン (v0.0.5 は python3.10) に依存するため、異なるバージョンの python を使用している場合にはエラーとなり起動しないと想像。その場合はソースからコンパイルする必要がある。

### OpenXM 版バイナリの場合

バイナリを落としてきて、任意の場所に保存し、起動する。

1. 事前に [OpenXM をインストール](https://github.com/hiwane/ganrac#install-ox-asir)する。
2. [releases](https://github.com/hiwane/ganrac/releases) から `ganrac-linux-amd64-ox.tar.gz` をダウンロードし、任意の場所に伸長する。
3. `ox-asir` を起動する。
4. `ganrac-ox` を起動する。`ox-asir` のコントロールポートとデータポートを指定する必要がある。

ここで、3. の手順が面倒である場合は、[README](https://github.com/hiwane/ganrac#install-ox-asir) に記載しているようにすれば良い。

```sh
# 別の terminal で ox-asir を起動する
> while :; do ox -ox ox_asir -control 1234 -data 4321; done
```

```sh
> ldd ./ganrac-ox
        linux-vdso.so.1 (0x00007ffe5a1c3000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fbf1fa00000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fbf1fc71000)
> ./ganrac-ox -ox
GaNRAC [cas=OX, revision=3abbf53d0949def821ee4ad4ae22eeaa64fc2f45] see help();
connect OX!!!!
START!!!!
» time(cad("adam3"));
x-4>0
time: 14.117 sec
```

`-ox` オプションを指定しているのに、ox-asir が起動していない場合、エラーとなり起動できません。

```sh
> ./ganrac-ox -ox
GaNRAC [cas=OX] see help();
connecting OX!!!!
connect control [localhost:1234] failed: dial tcp 127.0.0.1:1234: connect: connection refused
exit status 1
```

`-ox` オプションを指定しない場合、OXサーバには接続しません。この場合、利用可能な機能が制限されます。

```sh
> ./ganrac-ox
GaNRAC [cas=OX] see help();
» (x+3)^2;
x^2+6*x+9
» qe("quad");
error: required OX server: function qe()
» cad("quad");
error: required OX server: function cad()
```

### ソースからバイナリを作成する場合

1. [Go](https://go.dev/doc/install) (>= 1.18) をインストールする
2. ソースコードをダウンロードする.
    - それなりに安定版：https://github.com/hiwane/ganrac/releases から
    - 最新版：https://github.com/hiwane/ganrac の緑色のボタン `<> Code ▼` から `git` を利用(下記参照)、または、 `.zip` ファイルを取得
```sh
> # git で clone する
> git clone git@github.com:hiwane/ganrac.git
> # revision を埋め込む場合は事前に実行する
> export OPT="-ldflags  -X main.gitCommit=`git rev-list -1 HEAD`"
```
3. 展開したディレクトリに `cd` した後、`go build` によりコンパイルする


```sh
> # SageMath 版
> # Python.h のある場所を設定する (環境依存)
> export CGO_CFLAGS=-I/usr/include/python3.8/
> # libpython*.so のある場所を設定する (環境依存)
> export CGO_LDFLAGS="-L/usr/lib/x86_64-linux-gnu/ -lpython3.8"
> go build ${OPT} -o ./ganrac-sage cmd/ganrac-sage/sagemain.go
```

```sh
> # OpenXM 版
> go build ${OPT} -o ./ganrac-ox cmd/ganrac-ox/oxmain.go
```

`go install` を使用する方法もある。
https://github.com/hiwane/ganrac#compiling-from-source-code

### ソースから実行する場合

```sh
> # SageMath 版
> # 環境変数 CGO_CFLAGS, CGO_LDFLAGS の設定が必要. 前節を参照
> go run cmd/ganrac-sage/sagemain.go -history boo ... 
```

```sh
> # OpenXM  版
> go run cmd/ganrac-ox/oxmain.go -history boo ... 
```

## コマンドライン

### Usage

```
-color=WHEN         {never|auto|always} 括弧などに色をつける
-history filename   コマンドの実行履歴をファイルに保存する。複数の GaNRAC を起動すると後者の履歴を保存
-conc    num        並行処理の goroutine 数 (デフォルトは 0 = goroutine を使わない)
-q                  静かなモード. 起動時の出力を抑止
-verbose level      実行ログを出力する      1. 最小限, 2. QEアルゴの入出力まで, 3. より詳細
-cad-verbose level  CADの実行ログを出力する 1. 最小限, 2. どのセルを持ち上げているかまで, 3. より詳細                  

# 以下, ox 用
-ox
-data                データポート
-control             コントロールポート
-ox-verbose          デバッグ用
```

コマンド履歴や色付けを利用するなら、シェルの alias 機能を使用すると良い。

```sh
alias ganrac=$DOKOKA/ganrac-sage -color=auto -history $HOME/.ganrac.history -conc=4
```

以下、GaNRAC は alias により `ganrac` で実行できる状態とする。

#### `-conc` オプション

`1` 以上の数を指定すると並行処理を行う. `1` を指定すると、並行処理によるオーバーヘッドが確認できる。`2` 以上を指定しないと高速化に対して意味がない。

```sh
> ganrac
GaNRAC [cas=SageMath] see help();
» time(cad("adam3"));
x-4>0
» time: 13.397 sec

> ganrac -conc 5                                                                                                                       
GaNRAC [cas=SageMath] see help();
» time(cad("adam3"));
time: 9.971 sec
```

#### `-history` オプション

実行履歴をファイルに保存する。GaNRAC 再起動後に前回のコマンドを再利用したい場合に利用する。
履歴の使用は `-history` オプションがなくても良い

```sh
> ganrac
» 1+2;
3
» 1+2;  # 何も入力していない状態で Ctrl-p をすると、前回実行したコマンドが表示される
» quit();  # GaNRAC を停止
> ganrac
» # ここで Ctrl-p をしても何もでない
```

```sh
> ganrac --history /tmp/boo
» 1+2;
3
» quit();  # GaNRAC を停止
> ganrac
» quit();  # 何も入力していない状態で Ctrl-p をすると、前回実行したコマンドが表示される
           # もういちど Ctrp-p をすると `1+2;` が表示される 
```

### ラインエディタ

GaNRAC のプロンプトでは行編集が行える。

| ショートカット | 機能 |
| :--: | :-- |
| `Ctrl-A` | カーソルを行の先頭に移動する |
| `Ctrl-E` | カーソルを行の最後に移動する |
| `Ctrl-D` | 現在の文字を削除する |
| `Ctrl-P` | 直前のコマンドを表示する |

より詳細な説明は、[chzyer/readline](https://github.com/chzyer/readline/blob/master/doc/shortcut.md) を参照されたい。

### 補完

タブで補完できる。（適当実装）

```ganrac
» ex<tab>
ex(   example(

» example("<tab>
"adam1"  "adam2-1" ... 略

» cad("<tab>
"adam1"  "adam2-1" ... 略

» qe("adam1", {
equuad:   eqlin: .... 略
```

## 文法

`#` から行の最後までがコメントとして扱われます

式の終端には `;` または `:` をつける. `;` の場合には評価結果を出力する.

```ganrac
» # コメントのみ
» 1+2;  # ここはコメント
3
» (x+    # 式の途中でもコメントは書ける。行末までがコメント扱いになる
1)^2;
x^2+2*x+1
» (x-1)^2:    # 終端がコロンだと何も表示されない
»          
```


### 字句 (TBC)

```EBNF
any    = /* 改行と " を除いた任意の文字 */
letter = "0" ... "9" | "A" ... "Z" | "a" ... "z" | "_"
upper  = "A" ... "Z"
lower  = "a" ... "z"

decimal = ("0" ... "9") { 
string = `"` { any } `"`
```

|  | EBNF | 例
| :--: | :-- | :--
| 文字列 | `"[^"]*"` |  `"文字列"`
| リスト |

- `[1, 2, "a", x]`: リスト. インデックスは 0 から始まる
- `{"a": 1, "b": 2}`: 辞書。キーには文字列のみ指定可能。関数のオプションで使用する
- `1235`: 整数
- `xAA123`: 変数、英子文字で始まる英数字
- `@@`, `@1`, `@2`, ...: 履歴

### 履歴

`@N` (`N` は正の整数）で、`N` 個前の評価結果を表す。
`@@` は `@1` の別名である。

```ganrac
» (x+1)^2:
» @@;
x^2+2*x+1
» F = @2:
» F;
x^2+2*x+1
```


### ユーザ変数（プログラム変数）

大文字英字ではじまる英数字はユーザ変数として扱う。
ユーザ変数へは、`=` 演算子により代入できる。

```ganrac
» F = x^2-1:
» F
x^2-1
» G = [x, y, 0, 1, 2]:
» G[1];
y
```


### 変数（不定元）

不定元は `$0`, `$1`, ... で定義される。
この変数には別名を `vars()` によりつけることができる。
別名は小文字英字で始まる英数字で表す。

```ganrac
» vars();  # デフォルトの値
[x, y, z, w, a, b, c, d, e, f, g, h]
» x;     # x は $0 の別名である
x
» $0;    # $0 は x と別名がついている
x
» u;     # u は未定義である
error: undefined variable `u`.
» F = ex([x], a*x^2+b*x+c == 0 && a != 0):
» vars(a,b,c,d,x,y,z):  # 名前を付けなおす
» F;
ex([a], z+a*y+a^2*x==0 && x!=0)
» vars(a,b,c):
» F;  # $4, $5, $6 は名前が付けられていないので, $ 表示になる
ex([a], $6+a*$5+a^2*$4==0 && $4!=0)
» vars();  # 現在の別名列
[a, b, c]
```

## 演算子

### 算術演算子

|  | 機能 |
|:--:|:--- |
| `+` | 和 |
| `-` | 差 |
| `*` | 積 |
| `^` | 冪 |

### 比較演算子

|  | 機能 |
|:--:|:--- |
| `==` | 等しい |
| `!=` | 等しくない |
| `<` | より小さい |
| `>` | より大きい |
| `<=` | より小さいか等しい |
| `>=` | より大きいか等しい |

### 論理演算子

|  | 機能 |
|:--:|:--- |
| `&&` | 論理積 |
| `\|\|` | 論理和 |


### 演算子の優先度

| 順位 | 演算子 |
| --: | :-- |
| 1 | `^` |
| 2 | `*`, `/` |
| 3 | `+`, `-` |
| 4 | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| 5 | `&&` |
| 6 | `\|\|` |
| 7 | `=` |

```ganrac
» F = x^2+y >= 0 && z * y^2*3 + 5 != 0 ||  x+3 < 0

» F = (((x^2)+y >= 0) && (z * (y^2)*3 + 5 != 0)) ||  (x+3 < 0)
```

## 論理式

| 関数 | 機能 | 例 |
| :--  | :--  | :-- |
| `ex` | 存在限量子 | `ex([x, y], fml)`
| `all` | 全称限量子 | `all([x, y], fml)`
| `not` | 否定 | `not(fml)`
| `impl` | 含意 | `impl(fml1, fml2)`
| `equiv` | 同値 | `equiv(fml1, fml2)`

## 関数

以下の関数がある。他にも用意しているが、開発者のデバッグ用であり、仕様変更がある。

### help()

```ganrac
» help():  # 一覧表示
» help("qe"):  # qe に関するヘルプを表示
```

### example()

QE/CAD の例

```ganrac
» example():  # 一覧表示
» F = example("adam1");  # [入力, 出力, 出典]
[all([....), true, "Adam W. S...."]
» G = qe(F[0]):
» qe(equiv(F[1], G));
true
```

### time()

実行時間の計測

```ganrac
» time(cad("adam1"));
true
time: 0.278 sec
```
### qe()

QE の実行. 第１引数に一階述語論理式を与える。第２引数に辞書形式で使用する/しないアルゴリズムを指定できる。
QE アルゴリズムについては, [qe.md](https://github.com/hiwane/ganrac/blob/main/doc/qe.md) を参照。
使用可能なオプションについては、`help("qe")` で確認されたい。

```ganrac
» qe(ex([x], x^2+b*x+c == 0));
c<=0 || 4*c-b^2<=0
» qe(ex([x], x^2+b*x+c == 0), {vsquad: 0});   # 2次VSは使用しない 
c<=0 || 4*c-b^2<=0
» qe("quad"):  # 例を使う
» qe(example("quad")[0]):  # 例を使う
```

### cad()

CADの実行。第１引数は `qe()` と同じ。

変数順序が適切（自由変数→一番外側の限量子→・・・・→一番内側の限量子）に設定されていなければならない点に注意する。
間に使用していない変数があってもエラーになる。

CAD アルゴリズムについては, [cad.md](https://github.com/hiwane/ganrac/blob/main/doc/cad.md) を参照。
使用可能なオプションについては、`help("cad")` で確認されたい。


```ganrac
» vars(x,y,z);
» cad(ex([x], all([y], x > y)));  # 後方に使用していない変数 `z` があるのは良い
false
» cad(ex([y], all([x], x > y)));  # `y` -> `x` でなければならない
error: CAD: invalid variable order [0,1,1]
» vars(y,x,z);
» cad(ex([y], all([x], x > y)));
false
» vars(y,z,x);
» cad(ex([y], all([x], x > y)));  # `z` を使用していない
error: CAD: invalid variable order [0,1,1]
```

他に、CAD を各段階毎に実行する手段として、 `cadinit()`, `cadproj()`, `cadlift()`, `cadsfc()` がある。
それぞれ、初期化、射影段階、持ち上げ段階、式構築段階を実行する。

```ganrac
» C = cadinit(ex([x], x^2+b*x+c == 0));
» error: CAD: invalid variable order [1,0]
» vars(b,c,x);
0
» C = cadinit(ex([x], x^2+b*x+c == 0));
CAD[x^2+b*x+c==0]
» cadproj(C);
[[], [4*c-b^2], [x^2+b*x+c]]
» cadlift(C);
CAD[x^2+b*x+c==0]
» cadsfc(C);
4*c-b^2<=0
```

#### ls オプション

持ち上げ段階のセルの持ち上げ戦略を選択する。
2023/10/17 現在 `0` (インデックス順) or `1` (隣のセルを利用) の２通り。

`1` の場合でも、効果があるのは
- 限量子が 2 つ以上
- 変数が 3 つ以上

```
» cad("xaxix", {stat: 1, ls: 0}):  # インデックス順
  ・・・
CAD cell stat....
=====================================================
LV |    cell |    true |   false |    lift |   rlift
---+---------+---------+---------+---------+---------
 0 |      15 |       0 |       8 |       1 |       0 |       0
 1 |      93 |       0 |      44 |       7 |       0 |       0
 2 |     635 |       0 |       0 |      49 |       0 |       0
 3 |    6975 |    3906 |       0 |     635 |       0 |       0
 4 |    7927 |    6961 |     966 |    1115 |       0 |       0
---+---------+---------+---------+---------+---------
-1 |   15645 |   10867 |    1018 |    1807 |       0
  ・・・
» cad("xaxix", {stat: 1, ls: 1}):  # 隣のセル情報を利用
  ・・・
CAD cell stat....
=====================================================
LV |    cell |    true |   false |    lift |   rlift
---+---------+---------+---------+---------+---------
 0 |      15 |       0 |       8 |       1 |       0 |       0
 1 |      93 |       0 |      44 |       7 |       0 |       0
 2 |     635 |       0 |       0 |      49 |       0 |       0
 3 |    6975 |    3906 |       0 |     635 |       0 |     699
 4 |    7099 |    6133 |     966 |    1023 |       0 |       0
---+---------+---------+---------+---------+---------
-1 |   14817 |   10039 |    1018 |    1715 |       0
  ・・・
```

#### well-oriented on McCallum projection operator

McCallum projection operator を使用する場合、well-oriented という条件を満たさない場合、エラーになります。
この条件を満たすかどうかは、入力からはわかりません。
エラーになった場合は、Hong projection operator を利用する、変数順序を変えるなどしてください。

Hong projection operator を使う場合

```ganrac
» cad("wo3");
error: NOT well-oriented: [1 1]
» cad("wo3", {proj: "h"}); # Hong projection operator を使う
x<0 || (4*x*z^3-y^2*z^2-18*x*y*z+4*y^3+27*x^2<0 && z<=0) || (4*x*z^3-y^2*z^2-18*x*y*z+4*y^3+27*x^2<0 && y<=0) || (z<0 && y^3+216*x^2==0)
```  

変数順序を変える場合

```ganrac
» F = ex([w], w>=0 && w^3+z*w^2+y*w+x<0):
» cad(F);
error: NOT well-oriented: [1 1]
» vars(z,y,x,w):
» F;
ex([w], w>=0 && w^3+x*w^2+y*w+z<0)
» cad(F);  # これでは表示が変わっているだけで、内部の変数順序が変わっていない
error: NOT well-oriented: [1 1]
» F = ex([w], w>=0 && w^3+z*w^2+y*w+x<0):  # 再定義すると内部の変数順序が変わる
» cad(F);  # 変数順序が変わったことで、well-oriented の条件を満足した
x<0 || (z<=0 && x==0 && 4*y-z^2<0) || (z<=0 && 27*x^2+(-18*z*y+4*z^3)*x+4*y^3-z^2*y^2<0) || (y<=0 && 27*x^2+(-18*z*y+4*z^3)*x+4*y^3-z^2*y^2<0)
```

### simpl()

論理式の簡単化を実行する。論理式の簡単化は、入力の論理式と等価でより簡単な表現の論理式に変換することである。
なお、本コマンドでは重い計算を避けた方法での簡単化を行う。変数が少なく、計算が停止する場合、`cad()` のほうがより簡単な論理式が得られることが多い。

```ganrac
» simpl(x^2 > 0);
x!=0
» simpl(x^4 * (y+1)^3 == 0);
x==0 || y+1==0
» simpl(x^4 * (y+1)^3 > 0);
y+1>0 && x!=0
» simpl(x^2+y^2 <= 1 && x  < 2);
y^2+x^2-1<=0
```

### print()

第1引数の情報を第2引数以降の指示に従い表示する.

```ganrac
» F = example("quad")[0];
ex([w], x*w^2+y*w+z==0)
» print(F);
ex([w], x*w^2+y*w+z==0)
» print(F, "tex");   # TeX形式で出力
\exists w x w^2+y w+z = 0
» print(F, "qepcad");   # QEPCAD形式で出力
(x,y,z,w)
3
(E w) [ x w^2+y w+z = 0 ].
» print(F, "src");   # ソース
NewQuantifier(false, []Level{3}, NewAtom(NewPolyCoef(3, NewPolyCoef(2, 0, 1), NewPolyCoef(1, 0, 1), NewPolyCoef(0, 0, 1)), EQ))
» print(F, "dump");   # デバッグ用
(ex [3], (atom 1 ((poly 3 3 ((poly 2 2 (0 1 )) (poly 1 2 (0 1 )) (poly 0 2 (0 1 )) ))) ==))
```

### verbose()

ログレベルを変更する。

### quit()

終了する.

### vars()

[上](#変数（不定元）)に書いた。

## Tips

### `panic` しました。

バグです。再現手順を [issue](https://github.com/hiwane/ganrac/issues) に登録してください。
- 入力した内容
- GaNRAC の revision (起動時に表示されます)

### `cad()` が停止しないとき.

```ganrac
» verbose(2, 2):
» cad(FOF):
```

または

```ganrac
» verbose(2, 2):
» C = cadinit(FOF):
» cadproj(C):
» print(C, "stat"):  # 射影因子の数を確認する
    ...
CAD proj. stat....
===============================
LV | # proj | deg | tdeg | npr
 3 |      2 |   4 |    0 |   0
 2 |      5 |   4 |    0 |   0
 1 |     11 |   8 |    0 |   2
 0 |     34 |   9 |    0 |   0
    ...
» cadlift(C):
» cadsfc(C):
```

として、どこで停止しているか様子をみる。

`cadproj()` で停止しているなら、CAD で扱える規模ではないので、基本、その入力は諦めるしかない。

射影因子の数が多すぎる場合は、持ち上げ段階で構築するセルの数が爆発するので解けません。～100 くらいまで。
射影因子の数が大きすぎる場合は、変数順序を変えて、小さくなるか試してみる。

`cadlift()` で、
- 持ち上げているセルの情報が流れているなら、セルの分割数が多くて終わっていないが順調に進んでいるので待つしかないでしょう。
- どこかのセルで止まっているなら、そのセルの持ち上げで事故が起きている可能性があります。issue で教えてください.



その入力は諦めた場合...
- より簡単な定式化がないか。冗長な制約条件がないか
- パラメータを固定できないか
- special QE を適用できる形にならないか

CAD のアルゴリズムを考えると、
- `cad(ex([x], a*x^2+b*x+c == 0)) && a != 0` より, `cad(ex([x], a*x^2+b*x+c == 0 && a != 0))` のほうが高速.
- `cad(ex([x], a*x^2+b*x+c == 0 && a > 1))` より, `cad(ex([x], a*x^2+b*x+c == 0 && a > 0)) && a > 1` のほうが高速.
違いは、射影因子の数と持ち上げるセルの数。


### 論理式を TeX 形式で出力したい.

実験していた時と TeX 化するときの変数名を変更したいときに `vars()` が便利.

```ganrac
» F = example("adam1")[0];
all([x,y], x>=0 || 50000*y^2+50000*x^2-49719>=0 || y^12+(6*x^2+10*x-25)*y^10+(15*x^4+50*x^3-25*x^2-350*x+225)*y^8+(20*x^6+100*x^5+150*x^4-600*x^3-1900*x^2+2000*x-200)*y^6+(15*x^8+100*x^7+350*x^6+300*x^5-2250*x^4-6000*x^3+3000*x^2)*y^4+(6*x^10+50*x^9+275*x^8+1000*x^7+2100*x^6+1200*x^5-3000*x^4)*y^2+x^12+10*x^11+75*x^10+450*x^9+2225*x^8+9200*x^7+32200*x^6+96000*x^5+240000*x^4+480000*x^3+720000*x^2+720000*x<0)
» print(F, "tex");  # TeX 形式で表示
\forall x \forall y x \geq 0 \lor 50000 y^2+50000 x^2-49719 \geq 0 \lor y^{12}+(6 x^2+10 x-25) y^{10}+(15 x^4+50 x^3-25 x^2-350 x+225) y^8+(20 x^6+100 x^5+150 x^4-600 x^3-1900 x^2+2000 x-200) y^6+(15 x^8+100 x^7+350 x^6+300 x^5-2250 x^4-6000 x^3+3000 x^2) y^4+(6 x^{10}+50 x^9+275 x^8+1000 x^7+2100 x^6+1200 x^5-3000 x^4) y^2+x^{12}+10 x^{11}+75 x^{10}+450 x^9+2225 x^8+9200 x^7+32200 x^6+96000 x^5+240000 x^4+480000 x^3+720000 x^2+720000 x < 0
» vars(x_1, x_2):  # 変数名を変更 x -> x_1, y -> x_1
» print(F, "tex");
\forall x_1 \forall x_2 x_1 \geq 0 \lor 50000 x_2^2+50000 x_1^2-49719 \geq 0 \lor x_2^{12}+(6 x_1^2+10 x_1-25) x_2^{10}+(15 x_1^4+50 x_1^3-25 x_1^2-350 x_1+225) x_2^8+(20 x_1^6+100 x_1^5+150 x_1^4-600 x_1^3-1900 x_1^2+2000 x_1-200) x_2^6+(15 x_1^8+100 x_1^7+350 x_1^6+300 x_1^5-2250 x_1^4-6000 x_1^3+3000 x_1^2) x_2^4+(6 x_1^{10}+50 x_1^9+275 x_1^8+1000 x_1^7+2100 x_1^6+1200 x_1^5-3000 x_1^4) x_2^2+x_1^{12}+10 x_1^{11}+75 x_1^{10}+450 x_1^9+2225 x_1^8+9200 x_1^7+32200 x_1^6+96000 x_1^5+240000 x_1^4+480000 x_1^3+720000 x_1^2+720000 x_1 < 0
```