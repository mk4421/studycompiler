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
int main() {
  return 42;
}
```

```sh
gcc -S -O0 -masm=intel ret42.c -o ret42_gcc.s   # gcc の出力
~/chibicc/chibicc -S ret42.c -o ret42_chibicc.s  # chibicc の出力
cat ret42_gcc.s ret42_chibicc.s

gcc ret42.c -o ret42 && ./ret42; echo $?          # 42 と表示される
```

余裕があれば `return 1 + 2 * 3;` や、別の関数を呼ぶ例に変えて、出力がどう変わるか見る。

## 4. 読む（残り時間）

compilerbook の「機械語とアセンブラ」の章（「CPUとメモリ」〜「Cとそれに対応するアセンブラ」）。
上で見た `mov` や `ret` が何をしているかを確認する。

## 5. ノート（10分）

以下を埋めて push する。

### やったこと

-

### わかったこと

-

### 疑問

-
