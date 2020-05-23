- PC: ローカルPC
- GCP: Google Cloud Platform

# 1. PC
PCの中で適当なディレクトリを作成してssh keyを作成するために以下を実行する

```
$ ssh-keygen -f ./circleci_pem -m pem -C "circleci"
```

# 2. GCP

 「Compute Engine > メタデータ > SSH 認証鍵 > 編集」に移動

- ユーザー名に`circleci`を入力
- 下記を実行して、1.で作成した鍵を貼り付ける

```
$ cat circleci_pem.pub | pbcopy
```

# 3. circleci

- GCP上のインスタンスの外部IPと上記で登録したユーザー名をcircleciに変数として登録
- 下記を実行して、`circleci_pem`をcircleciのsshパーミッションに登録

```
$ cat circleci_pem | pbcopy
```

# 4. PC

SSH接続しするとwordpressのシンボリックリンクが作成されるので一回SSH接続します。

```
$ sudo ssh -i circleci_pem circleci@{IP}
```

ついでに、ユーザー名「circleci」を「daemon」というグループにいれる。

```
$ sudo usermod -aG daemon circleci
```