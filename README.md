# AtCoder Java

AtCoder に Java で参加するための Dev Container 対応開発環境である。

Dev Container に対応したエディタでプロジェクトを開くと、Java、atcoder-cli、online-judge-tools など、競技プログラミングに必要なツールをコンテナ内で利用できる。

## 目次

- [必要なもの](#必要なもの)
- [セットアップ](#セットアップ)
- [AtCoder へのログイン](#atcoder-へのログイン)
- [基本的な使い方](#基本的な使い方)
- [開発環境](#開発環境)
- [プロジェクト構成](#プロジェクト構成)
- [Java テンプレート](#java-テンプレート)
- [Java 早見表](#java-早見表)
- [アルゴリズム集](#アルゴリズム集)
- [参考リンク](#参考リンク)

## 必要なもの

- Dev Container に対応したエディタ
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)などのコンテナ実行環境
- Git

## セットアップ

### 1. プロジェクトをクローンする

```bash
git clone https://github.com/willowtown0576/atcoder-java.git
```

### 2. Dev Container で開く

1. Dev Container に対応したエディタで、クローンした `atcoder-java` ディレクトリを開く。
2. エディタの Dev Container メニューまたはコマンドパレットから、コンテナで開く操作を選択する。
3. 初回は開発用イメージが自動的にビルドされる。ビルド完了後、ワークスペースがコンテナ内の `/workspace` として開かれる。

既存の Dev Container を更新する場合は、エディタからコンテナを再ビルドする。

以降、この README に記載するコマンドは、特記がない限り**エディタ上のコンテナ内ターミナル**で実行する。

## AtCoder へのログイン

コンテナ内ターミナルで `aclogin` を実行する。

```bash
aclogin
```

ログインには AtCoder の `REVEL_SESSION` Cookie が必要である。取得方法は [aclogin のドキュメント](https://github.com/key-moon/aclogin)を参照すること。

ログイン情報と atcoder-cli の設定は Docker ボリューム `atcoder-config` に保存される。コンテナを再作成しても保持されるが、関連ボリュームを削除すると失われる。

## 基本的な使い方

### 1. 問題をダウンロードする

コンテスト ID を指定して問題をダウンロードする。

```bash
acc new abc380
```

問題ごとにディレクトリと `Main.java`、サンプルケースが作成される。

```text
abc380/
└── a/
    ├── Main.java
    └── test/
```

`abc380/a/Main.java` をエディタで開いて実装する。

### 2. サンプルテストを実行する

問題ディレクトリを指定する。

```bash
make test abc380/a
```

`online-judge-tools` が `abc380/a/test/` にあるサンプルケースを使用して `Main.java` を実行する。

問題ディレクトリの指定がない場合や、対象ディレクトリが存在しない場合は、テストを開始せずエラーを表示する。

### 3. 提出する

```bash
make submit abc380/a
```

`abc380/a/Main.java` を Java 24 の AtCoder 言語 ID `6056` で提出する。提出前にサンプルテストが成功することを確認すること。

> [!WARNING]
> AtCoder 側の機械的アクセスに対する制限により、コンテスト時間外は `make submit` から提出できない場合がある。その場合、`AtCoder says: × Error.` および `submission failed` と表示される。これはソースコードや `Makefile` のエラーとは限らないため、AtCoder の Web サイトから手動で提出すること。コンテスト中のコマンド提出についても、事前に動作を保証するものではない。

### 4. コンテストディレクトリを削除する

```bash
make clean
```

プロジェクト直下にあり、atcoder-cli が生成する `contest.acc.json` を含むディレクトリをコンテストディレクトリと判定して削除する。ディレクトリ名には依存しないため、ABC、ARC、AGC、AHC などをまとめて削除できる。

この操作は対象ディレクトリ内の `Main.java` やサンプルケースも削除する。未コミットのファイルは復元できないため、必要なコードをコミットしたことを確認してから実行すること。

### Make ターゲットを確認する

```bash
make help
```

## 開発環境

| ツール             | バージョン・用途                    |
| ------------------ | ----------------------------------- |
| Java（競技用）     | Eclipse Temurin OpenJDK 24.0.2      |
| Java（開発ツール用） | Eclipse Temurin OpenJDK 25         |
| Python             | 3.12（online-judge-tools、aclogin） |
| Node.js            | 18.x（atcoder-cli）                 |
| atcoder-cli        | 問題のダウンロード・提出            |
| online-judge-tools | サンプルテストの実行                |
| GNU Make           | テスト・提出コマンドの統一          |

`make test` は `ATCODER_JAVA` で指定した Java 24 を使う。通常の `java` と `JAVA_HOME` は、開発ツール用の Java 25 を指す。

競技用 Java のバージョンは AtCoder のジャッジ環境である Java24（OpenJDK 24.0.2）に合わせている。[AtCoder 公式の言語・ライブラリ一覧](https://img.atcoder.jp/file/language-update/2025-10/language-list.html)

### AtCoder のメモリ単位への互換パッチ

`online-judge-api-client 10.10.1` はメモリ制限の `KB` / `MB` 表記に対応している。現在の AtCoder の `KiB` / `MiB` 表記では、問題情報を取得する際に `AssertionError` になるため、Docker ビルド時に `scripts/patch_onlinejudge_atcoder_units.py` を適用する。

スクリプトは、インストール済みライブラリの `atcoder.py` にある問題一覧・問題詳細のメモリ制限解析を修正する。`KB` / `MB` の1000進換算を維持し、`KiB` / `MiB` の1024進換算を追加する。再実行が可能で、想定外のソース構造の場合は書き込み前に失敗する。

既存のコンテナへ手動で適用する場合は、コンテナ内で次を実行する。

```sh
python scripts/patch_onlinejudge_atcoder_units.py
```

回帰テストはコンテナ内で `python -m unittest discover -s scripts -v` を実行する。各単位の換算、再適用、部分適用済み・未対応ソースの扱いを検証する。

依存更新時には、問題一覧・問題詳細の両方で `KiB` / `MiB` を正しく解析できるか確認する。依存ライブラリが両方の解析箇所に対応したら、このスクリプトと Dockerfile の適用処理を削除する。[依存ライブラリの AtCoder 解析処理](https://github.com/online-judge-tools/api-client/blob/master/onlinejudge/service/atcoder.py)

## プロジェクト構成

```text
atcoder-java/
├── .devcontainer/
│   └── devcontainer.json  # Dev Container 設定
├── Dockerfile             # 開発用・競技用 JDK を含むイメージ
├── docker-compose.yml     # コンテナと永続ボリュームの設定
├── Makefile               # テスト・提出・同期・クリーンコマンド
├── docs/
│   ├── algorithms.md      # 頻出アルゴリズムと実装例
│   └── java-cheatsheet.md # Java標準API・データ型の早見表
├── snippets/              # 必要なときにコピーするアルゴリズム
├── template/
│   ├── Main.java          # Javaテンプレート本体
│   └── template.json      # atcoder-cliテンプレート設定
└── abc380/                # acc new で作成されるコンテストディレクトリ
    └── a/
        ├── Main.java
        └── test/
```

## Java テンプレート

Java テンプレートはプロジェクト内の `template/` で管理する。

- `template/Main.java`: 標準入出力を備えた、`acc new` で生成する Java コード
- `template/template.json`: atcoder-cli のテンプレート設定

`Main.java` には、数値・文字列・配列・文字グリッドの入力、固定小数点・空白区切りの配列やコレクション・Yes/No の出力を用意している。標準入出力の補助機能を追加する場合は `template/Main.java` を編集し、次のコマンドで atcoder-cli の設定ディレクトリへ反映する。

```bash
make template-sync
```

同期後に実行した `acc new` から新しいテンプレートが使われる。すでに作成済みの問題にある `Main.java` は変更されない。

Dev Container の新規作成時にも `postCreateCommand` から自動同期されるため、通常は次の流れとなる。

1. `template/Main.java` を編集する。
2. `make template-sync` を実行する。
3. `acc new <コンテストID>` で問題を作成する。

テンプレート更新だけで Dev Container を再ビルドする必要はない。

### アルゴリズムのスニペット

アルゴリズムは `snippets/` の用途別クラスを使う。必要なクラスを問題の `Main.java` の末尾へコピーし、スニペットの `import` 文をファイル先頭へ追加する。提出する `Main.java` にクラスを含めることで、単一ファイルでコンパイルできる。

例えば、`BinarySearch` をコピーした場合は、`solve()` 内で次のように使える。

```java
int n = fs.nextInt();
int target = fs.nextInt();
int[] values = fs.nextIntArray(n); // 入力は昇順ソート済み
out.println(BinarySearch.lowerBound(values, target));
```

利用できるクラスと計算量は [スニペット索引](docs/algorithms.md#スニペット索引)を参照する。

## Java 早見表

[`docs/java-cheatsheet.md`](docs/java-cheatsheet.md) に、競技中に名前や使い方を忘れやすい Java 24 の標準 API とデータ型をまとめている。

対象は基本構文、型変換、配列、文字列、コレクション、キュー、優先度付きキュー、比較処理、`record`、`BigInteger`、`BitSet`、ビット演算、Stream API などである。

## アルゴリズム集

[`docs/algorithms.md`](docs/algorithms.md) に、競技プログラミングで頻出するアルゴリズムの採用条件、計算量、Java の実装例、注意点をまとめている。

各桁の和などの基本処理、BFS、DFS、Union-Find、Dijkstra 法、0-1 BFS、トポロジカルソート、二分探索、累積和、いもす法、尺取り法、座標圧縮、動的計画法、全探索、貪欲法、木の基本処理などを扱う。

## 参考リンク

- [Development Containers](https://containers.dev/)
- [AtCoder](https://atcoder.jp/)
- [atcoder-cli](https://github.com/Tatamo/atcoder-cli)
- [online-judge-tools](https://github.com/online-judge-tools/oj)
- [aclogin](https://github.com/key-moon/aclogin)
