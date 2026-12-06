# Week 02 チュートリアル: 9cc ステップ1を1行ずつ読む

compilerbook「ステップ1：整数1個をコンパイルする言語の作成」のコードを解説する。
コードは本と同じ内容で、WSL2 と同じ Ubuntu 環境で `make test` が通ることを確認済み。

**おすすめの進め方**: コピペせず、解説を読みながら `~/studycompiler/mycc/` に自分で打ち込む。

---

## 全体像: このコンパイラは何をするか

```sh
$ ./9cc 42
.intel_syntax noprefix
.globl main
main:
  mov rax, 42
  ret
```

入力は「数字1個」というとても小さな言語。出力は、その数字を終了コードとして返すプログラムのアセンブリ。
先週見た gcc の出力から、決まり文句（`push rbp` など）を取り除いた最小版になっている。

---

## 1. 9cc.c

```c
#include <stdio.h>    // printf, fprintf
#include <stdlib.h>   // atoi

int main(int argc, char **argv) {
  if (argc != 2) {
    fprintf(stderr, "引数の個数が正しくありません\n");
    return 1;
  }

  printf(".intel_syntax noprefix\n");
  printf(".globl main\n");
  printf("main:\n");
  printf("  mov rax, %d\n", atoi(argv[1]));
  printf("  ret\n");
  return 0;
}
```

### `int main(int argc, char **argv)`

コマンドライン引数を受け取る main の書き方。`./9cc 42` と実行すると次のようになる。

| 変数 | 値 |
|---|---|
| `argc` | 2（引数の個数。プログラム名も1個として数える） |
| `argv[0]` | `"./9cc"` |
| `argv[1]` | `"42"`（**文字列**であって、数値ではない） |

`char **argv` は「文字列（`char *`）の配列」と読めばよい。

### 引数チェック

```c
if (argc != 2) {
  fprintf(stderr, "...");
  return 1;
}
```

C の定番パターンが2つ入っている。

- **エラーは `stderr` に出す**: `printf` は標準出力（stdout）に書く。このコンパイラは stdout をアセンブリの出力に使うので、エラーメッセージが混ざらないよう標準エラー出力（stderr）に分ける。`./9cc > tmp.s` としても、エラーは画面に表示される。
- **失敗したら 0 以外を返す**: 終了コード 0 が成功、それ以外が失敗というのが Unix の約束。`make` やシェルの `&&` はこの値を見て、次に進むかどうかを判断する。

### アセンブリを出力する5行

| 出力 | 意味 |
|---|---|
| `.intel_syntax noprefix` | Intel 記法で書くという宣言。`%` などの接頭辞は付けない |
| `.globl main` | `main` というラベルを外部（リンカ）から見えるようにする。これがないと、C の起動コード（`crt1.o`）が main を見つけられない |
| `main:` | ラベル。関数の入口の場所に名前を付ける |
| `mov rax, 42` | rax レジスタに 42 を入れる。関数の戻り値は rax に入れるという約束（呼び出し規約）がある |
| `ret` | 呼び出し元に戻る。結果として main が 42 を返す |

`atoi(argv[1])` は文字列 `"42"` を整数 42 に変換する。

> 補足: `atoi` は `"abc"` のような変換できない文字列でも黙って 0 を返す。実務では `strtol` を使ってエラーを検出することが多い。ここでは本に合わせて `atoi` のままにする。

---

## 2. test.sh

```bash
#!/bin/bash
assert() {
  expected="$1"
  input="$2"

  ./9cc "$input" > tmp.s   # コンパイル
  cc -o tmp tmp.s          # アセンブル＋リンク
  ./tmp                    # 実行
  actual="$?"              # 終了コードを取得

  if [ "$actual" = "$expected" ]; then
    echo "$input => $actual"
  else
    echo "$input => $expected expected, but got $actual"
    exit 1
  fi
}

assert 0 0
assert 42 42

echo OK
```

- `#!/bin/bash`: このファイルを bash で実行するという指定（シバン）
- `assert 期待値 入力`: 「入力をコンパイルして実行したら、期待値が返るはず」を確かめる関数
- `$1`, `$2`: 関数に渡された1番目、2番目の引数
- `"$input"` のように変数を `"` で囲むのはシェルの定番。空白を含む値でも1つの引数として扱われる
- 1つでも失敗したら `exit 1` で止まる。最後まで行けば `OK`

**テストを先に用意しておく** ことが、この本の大事な方針。機能を追加するたびに `assert` を1行足し、以前の機能が壊れていないかを毎回自動で確かめる。

---

## 3. Makefile

```make
CFLAGS=-std=c11 -g -static

9cc: 9cc.c

test: 9cc
	./test.sh

clean:
	rm -f 9cc *.o *~ tmp*

.PHONY: test clean
```

- `CFLAGS`: コンパイルオプション。`-std=c11` は C11 規格を使う、`-g` はデバッグ情報を付ける（gdb で使える）、`-static` は静的リンク
- `9cc: 9cc.c`: 「9cc は 9cc.c から作る」という依存関係。作り方は書いていないが、make が `cc $(CFLAGS) 9cc.c -o 9cc` を自動で推測してくれる
- `test: 9cc`: テストの前に 9cc を（必要なら）ビルドする
- `.PHONY`: `test` や `clean` は実際のファイル名ではない、という宣言
- **レシピ行（`./test.sh` や `rm ...`）の行頭は必ずタブ**。スペースだと `missing separator` エラーになる

---

## 4. .gitignore

```
*~
*.o
tmp*
a.out
9cc
```

ビルドで作られるファイルはリポジトリに入れない。ソースから再生成できるものは管理しない、というのが git の基本。

---

## 動かしてみる

```sh
cd ~/studycompiler/mycc
chmod a+x test.sh
make test
```

期待される出力:

```
cc -std=c11 -g -static    9cc.c   -o 9cc
./test.sh
0 => 0
42 => 42
OK
```

`/usr/bin/ld: warning: ... missing .note.GNU-stack section ...` という警告が出ることがあるが、無視してよい（新しいリンカがセキュリティ上の注意を出しているだけ）。

## 試してみよう

1. `assert 255 255` を追加すると通る。`assert 256 256` は? → 0 になって失敗する。終了コードは 0〜255 の8ビットしか使えないため（300 なら 300 − 256 = 44 が返る）
2. `./9cc` を引数なしで実行すると? → エラーメッセージが表示され、`echo $?` は 1 になる
3. `./9cc 42 > tmp.s` のあと `cat tmp.s` で、生成されたアセンブリを見る
