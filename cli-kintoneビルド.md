## cli-kintone ビルド

cli-kintone：  
https://github.com/kintone/cli-kintone  

### Go ダウンロード / 配置
Goの最新版をダウンロードして/usr/local/に配置します。

```
# wget https://storage.googleapis.com/golang/go1.9.linux-amd64.tar.gz
# tar vzfx go1.9.linux-amd64.tar.gz
# sudo mv go /usr/local/
```

### 環境変数のパスを指定

環境変数のパスを設定します。

```
# vi /etc/profile
```

追記：

phpのexec機能で「cli-kintone」コマンドを実行できるように  
apacheユーザでアクセスできるディレクトリをGOPATHに指定して下さい。  

```
export GOPATH=/usr/local/go/work
export PATH=$PATH:$GOPATH/bin
export PATH=$PATH:/usr/local/go/bin
export PATH=$PATH:/usr/local/go/work/src/cli-kintone/
```
```
# source /etc/profile
```

### ビルドするディレクトリに移動

```
# cd  /usr/local/go/
# mkdir work
# cd ${GOPATH}
# mkdir src
# cd src
```

### Gitインストール

gitがない場合はインストールします。

```
$ yum -y install git
$ git --version
```

### cli-kintoneビルド

```
# git clone https://github.com/kintone/cli-kintone.git
# go get github.com/kintone/go-kintone
# go get github.com/howeyc/gopass
# go get golang.org/x/text/encoding
# cd ${GOPATH}/src/cli-kintone
# go build
```