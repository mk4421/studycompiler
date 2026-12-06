# Week 02: 自分のコンパイラの第一歩（整数1個をコンパイルする）

目安: 1時間。compilerbook「電卓レベルの言語の作成」の **ステップ1：整数1個をコンパイルする言語の作成** を進める。

本では `9cc` というディレクトリを新しく作るが、このリポジトリの `mycc/` に作ることにする（`git init` は不要）。

## 1. 準備（5分）

WSL2 で:

```sh
git clone https://github.com/mk4421/studycompiler.git ~/studycompiler   # 初回のみ
cd ~/studycompiler && git pull
mkdir -p mycc && cd mycc
```

## 2. 本を読みながら4つのファイルを作る（35分）

本のステップ1をそのまま進める。ファイル名は本に合わせて `9cc.c` のままでよい。

| ファイル | 役割 |
|---|---|
| `9cc.c` | 引数の数字を受け取り、`mov rax, 数字` と `ret` を出力するコンパイラ本体 |
| `test.sh` | 期待値と実行結果を比べるテスト |
| `Makefile` | `make` / `make test` / `make clean` |
| `.gitignore` | 生成物（`9cc`, `tmp*` など）を除外 |

つまずきやすい点:

- `Makefile` のレシピ行のインデントは **タブ**。スペースだとエラーになる
- `test.sh` は `chmod a+x test.sh` で実行権限を付ける
- 先週見た `ret42.c` の gcc 出力と、自分の `9cc` の出力を見比べると、何を省略しているかがわかる

`make test` で `OK` と出れば完成。

## 3. コミットして push（10分）

```sh
cd ~/studycompiler
git add mycc
git commit -m "mycc: 整数1個をコンパイルする"
git push
```

## 4. ノート（10分）

### やったこと

-

### わかったこと

-

### 疑問

-

push したら声をかけてください。`9cc.c` と `test.sh` をレビューします。
