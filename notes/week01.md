# Week 01: chibicc を動かし、アセンブリを眺める

目安: 1時間（環境構築に手間取ったら、残りは来週でOK）

## 1. 道具をそろえる（10分）

WSL2 のターミナルで:

```sh
sudo apt update
sudo apt install -y build-essential git gdb
gcc --version
```

## 2. chibicc をビルドしてテストする（15分）

```sh
git clone https://github.com/rui314/chibicc.git ~/chibicc
cd ~/chibicc
make
make test
```

`make test` の最後に `OK` が並べば成功。失敗したらエラーをこのノートに貼っておく。

## 3. C がアセンブリになる様子を見る（20分）

作業用ディレクトリで `ret42.c` を作る:

```c
int main(void) {
  return 42;
}
```

※ `int main()` と空カッコで書くと、chibicc は「引数の数が不明（可変長引数）」として扱い、引数レジスタを保存するコードを大量に出力する。比べやすくするため `(void)` を付ける。

```sh
gcc -S -O0 -masm=intel ret42.c -o ret42_gcc.s   # gcc の出力
~/chibicc/chibicc -S ret42.c -o ret42_chibicc.s  # chibicc の出力
cat ret42_gcc.s ret42_chibicc.s

gcc ret42.c -o ret42 && ./ret42; echo $?          # 42 と表示される
```

見るポイント: gcc 側の `.cfi_...` と `endbr64` は読み飛ばしてよい。chibicc 側は AT&T 記法なので `mov $42, %rax` のようにオペランドの左右が逆になる。

余裕があれば `return 1 + 2 * 3;` や、別の関数を呼ぶ例に変えて、出力がどう変わるか見る。

## 4. 読む（残り時間）

compilerbook の「機械語とアセンブラ」の章（「CPUとメモリ」〜「Cとそれに対応するアセンブラ」）。
上で見た `mov` や `ret` が何をしているかを確認する。

## 5. ノート（10分）

以下を埋めて push する。

### やったこと

- chibicc を動かす
- 機械語とアセンブラの章を読む

### わかったこと

- C コンパイラの目標はアセンブラを出力すること
- アセンブラは機械語を人間にとって読みやすくしたもの
- 簡単なアセンブラ言語のプログラムの解読

### 疑問

- なし

### コメント（Claude）

- 用語の補足: 「アセンブリ（言語）」が人間向けに書かれた機械語、「アセンブラ」はそれを機械語に変換するツール（`as`）。compilerbook では両方を「アセンブラ」と呼ぶことがあるので、混乱したらこの区別を思い出す。
- 「C → アセンブリ（chibicc）→ オブジェクトファイル（as）→ 実行ファイル（ld）」の3段階を `chibicc -###` で確認した。
