## Azure 踏み台経由 SSH 接続手順書   
### 1.目的

ローカル PC から直接接続できない Azure 仮想マシンへ、踏み台サーバー（Bastion 用 VM） を経由して SSH 接続する。

接続の流れは以下の通り。
```bash
ローカルPC
   ↓
踏み台サーバー（Public IPあり）
   ↓
接続先VM（Private IPのみ）
```

### 2.前提

今回の構成では、秘密鍵が 2 種類ある。

#### 2.1 踏み台接続用の鍵

ローカル PC から踏み台サーバーへ接続するための秘密鍵。

例:
```bash
/home/kakeru/.ssh/CL-sushi_key.pem
```

#### 2.2 接続先 VM 接続用の鍵

踏み台サーバーから接続先 VM へ接続するための秘密鍵。

例:
```bash
/home/kakeru/.ssh/CL-kosaka_azure_key.pem
```

### 3.用語整理   
#### 3.1 ユーザー名とは

SSH コマンドの @ の前に書く文字列のこと。
仮想マシン名とは別物であり、OS にログインするためのユーザー名である。

例:
```bash
ssh -i /home/kakeru/.ssh/CL-sushi_key.pem CL-sushi@4.216.181.33
```

この場合は以下の意味となる。

CL-sushi = ユーザー名   
4.216.181.33 = 踏み台サーバーの IP アドレス   

#### 3.2 scp でユーザー名を付ける理由

scp では、どのサーバーの、どのユーザーの領域にコピーするかを指定する必要がある。

書式は以下の通り。
```bash
ユーザー名@IPアドレス:保存先
```
```bash
CL-sushi@4.216.181.33:~/.ssh/
```

これは以下を意味する。

4.216.181.33 のサーバーに
CL-sushi ユーザーとして接続し
/home/CL-sushi/.ssh/ にコピーする

### 4.事前確認

以下の情報を事前に確認しておく。

#### 4.1 踏み台サーバー情報
Public IP: 4.216.181.33   
ログインユーザー: CL-sushi   
踏み台接続用秘密鍵: /home/kakeru/.ssh/CL-sushi_key.pem   

#### 4.2 接続先 VM 情報
Private IP: 192.168.0.4   
ログインユーザー: azureuser   
接続先 VM 用秘密鍵: /home/kakeru/.ssh/CL-kosaka_azure_key.pem

### 5.手順
#### 5.1 ローカル PC で踏み台用鍵の権限を設定する

まず、ローカル PC 上の踏み台接続用秘密鍵に権限を設定する。
```bash
chmod 600 /home/kakeru/.ssh/CL-sushi_key.pem   
```
補足

SSH は秘密鍵の権限が緩いと拒否する。
そのため、踏み台へ接続する前に必ず実施する。

#### 5.2 ローカル PC から踏み台へ接続先 VM 用鍵をコピーする

接続先 VM 用の鍵を、踏み台サーバーの .ssh ディレクトリへコピーする。
```bash
scp -i /home/kakeru/.ssh/CL-sushi_key.pem /home/kakeru/.ssh/CL-kosaka_azure_key.pem CL-sushi@4.216.181.33:~/.ssh/
```
コマンドの意味   
scp   
ファイルをリモートサーバーへコピーするコマンド   

-i /home/kakeru/.ssh/CL-sushi_key.pem   
踏み台へ接続するための秘密鍵   

/home/kakeru/.ssh/CL-kosaka_azure_key.pem   

コピー元のファイル（接続先 VM 用鍵）   
CL-sushi@4.216.181.33:~/.ssh/
コピー先   

→ 踏み台サーバーの CL-sushi ユーザーの .ssh ディレクトリ   

注意

コピー先を :~/.' にするとホームディレクトリ直下へ保存される。
今回のように SSH で ~/.ssh/鍵ファイル名 を指定する場合は、コピー先も ~/.ssh/ にすること。

### 5.3 ローカル PC から踏み台サーバーへ SSH 接続する
```bash
ssh -i /home/kakeru/.ssh/CL-sushi_key.pem CL-sushi@4.216.181.33
```

接続に成功すると、踏み台サーバーのシェルが開く。

例:
```bash
CL-sushi@CL-sushi:~$
```
#### 5.4 踏み台サーバー上で接続先 VM 用鍵の権限を設定する

踏み台サーバーにログインしたら、コピーした接続先 VM 用鍵に権限を設定する。
```bash
chmod 600 ~/.ssh/CL-kosaka_azure_key.pem
```
必要に応じて .ssh ディレクトリにも権限を設定する。
```bash
chmod 700 ~/.ssh   
```
補足

ここでの chmod は、踏み台サーバー上にある接続先 VM 用鍵に対して実施する。
ローカル PC での chmod 600 とは対象が異なる。

#### 5.5 踏み台サーバーから接続先 VM へ SSH 接続する
```bash
ssh -i ~/.ssh/CL-kosaka_azure_key.pem azureuser@192.168.0.4
```

接続成功例:
```bash
azureuser@CL-kosaka:~$
```
### 6. 接続確認とトラブルシュート
#### 6.1 ローカル → 踏み台 が失敗する場合

以下を確認する。

踏み台用鍵の権限が 600 になっているか  
ユーザー名が正しいか   
Public IP が正しいか   
Azure 側で SSH 用の公開鍵が正しく登録されているか

代表的なエラー:
```bash
Permission denied (publickey)
```
主な原因:

鍵が違う   
ユーザー名が違う   
Azure 側の公開鍵登録が異なる

### 6.2 踏み台 → 接続先 VM が失敗する場合

以下を確認する。

踏み台に鍵ファイルが存在するか   
保存先が ~/.ssh/ か   
鍵ファイルの権限が 600 か   
接続先 VM のユーザー名が正しいか   
接続先 VM の秘密鍵がその VM と対応しているか   

代表的なエラー   
1:
```bash
Warning: Identity file /home/CL-sushi/.ssh/CL-kosaka_azure_key.pem not accessible: No such file or directory.
```

原因:

鍵ファイルがその場所にない   
コピー先がホーム直下になっている   
パス指定が誤っている

代表的なエラー   
 2:
```bash
Permission denied (publickey)
```
原因:

鍵は読めているが、認証できない
ユーザー名または鍵が違う
### 7. 今回のトラブル原因

今回の主な原因は、scp のコピー先が .ssh ではなくホーム直下になっていたことだった。

誤った例:
```bash
scp -i /home/kakeru/.ssh/CL-sushi_key.pem /home/kakeru/.ssh/CL-kosaka_azure_key.pem CL-sushi@4.216.181.33:~/.
```
この場合、ファイルは以下に置かれる。
```bash
/home/CL-sushi/CL-kosaka_azure_key.pem
```
しかし SSH では以下を見に行っていた。
```bash
/home/CL-sushi/.ssh/CL-kosaka_azure_key.pem
```
そのため、保存先と参照先が一致せずエラーとなっていた。

正しい例:
```bash
scp -i /home/kakeru/.ssh/CL-sushi_key.pem /home/kakeru/.ssh/CL-kosaka_azure_key.pem CL-sushi@4.216.181.33:~/.ssh/
```
### 8. 実行コマンドまとめ
#### 8.1 ローカル PC で実行
```bash
chmod 600 /home/kakeru/.ssh/CL-sushi_key.pem
scp -i /home/kakeru/.ssh/CL-sushi_key.pem /home/kakeru/.ssh/CL-kosaka_azure_key.pem CL-sushi@4.216.181.33:~/.ssh/
ssh -i /home/kakeru/.ssh/CL-sushi_key.pem CL-sushi@4.216.181.33
```
#### 8.2 踏み台サーバーで実行
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/CL-kosaka_azure_key.pem
ssh -i ~/.ssh/CL-kosaka_azure_key.pem azureuser@192.168.0.4
```
### 9.セキュリティ上の注意

今回の方法では、接続先 VM 用の秘密鍵を踏み台サーバーへ配置している。
学習・検証用途ではよくあるが、本番運用ではあまり推奨されない。

より安全な方法は、ローカル PC から ssh -J を使って踏み台経由で直接接続し、秘密鍵を踏み台に置かない構成とすることである。

例:
```bash
ssh -J CL-sushi@4.216.181.33 -i /home/kakeru/.ssh/CL-kosaka_azure_key.pem azureuser@192.168.0.4
```
### 10.最終結果

今回、以下の接続が成功した。

ローカル PC → 踏み台
ssh -i /home/kakeru/.ssh/CL-sushi_key.pem CL-sushi@4.216.181.33   
踏み台 → 接続先 VM
ssh -i ~/.ssh/CL-kosaka_azure_key.pem azureuser@192.168.0.4

接続成功後のプロンプト:

azureuser@CL-kosaka:~$

これにより、踏み台経由で Azure 仮想マシンへ SSH 接続できることを確認した。