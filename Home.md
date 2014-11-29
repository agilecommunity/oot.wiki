# 環境の構築から、アプリの起動まで

## 必要なもの

### JDK

1.7以上

### Git

[Git - Gitのインストール](http://git-scm.com/book/ja/v1/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB) を参考に。

### Node.js

[node.js](http://nodejs.org/download/) のインストーラーを利用。

インストール後、レジストリを登録。(いらないかも?)

    npm config set registry http://registry.npmjs.org/

## Step-1 Play Frameworkのインストール

以下のURLからPlay Frameworkをダウンロード。

 * [play-2.2.2.zip](http://downloads.typesafe.com/play/2.2.2/play-2.2.2.zip)  
   (現在2.2.2でしかビルドが上手く動作しません…)

適当なフォルダに解凍。

[解凍したフォルダ]に、パスを通す。

Windows(32Bit)の場合は、Play Frameworkのメモリ使用量を変更する。(しなくてもいいかも?)  
[解凍したフォルダ]\framework\build.bat の -Xmx1024M を -Xmx512M などにする。(メモリの空きと相談して)

## Step-2 Bower, Gruntのインストール

    npm install -g grunt-cli
    npm install -g bower

以前は npm install -g yo で上手くいってたんだけども…。

## Step-3 コードのクローン

現時点ではdevelopブランチが最新。(masterブランチ使ってない…)

    git clone http://github.com/nobiinu-and/oot
    cd oot
    git checkout develop

## Step-4 ビルド (JavaScript)

    cd oot/ui
    npm install
    bower install
    grunt dev

## Step-5 ビルド (Play Framework)

    cd oot
    play compile

## Step-6 アプリの起動 (デバッグモード)

    cd oot
    set SS_SMTP_FROM=test@foo.baa
    play "run -Dsmtp.mock=true"

通常Play Frameworkのアプリケーションは "play run" で起動する。  
が、このアプリでは、メール送信用の設定がないと起動できないので、上記のように起動する。

 * SS_SMTP_FROM -> 送信元の設定
 * smtp.mock -> メール送信の際、モックを利用する  
   (標準出力にメールの内容が表示されるだけになります)

初めてアクセスした場合、 **"Database 'default' needs evolution"** というメッセージが表示されるので、
そのすぐ下にあるボタン **"Apply this script now"** をクリックする。

※ これはデータベースのスキーマを変更する必要がある場合に表示される画面で、初回だけに限らず、スキーマを変更する必要がある場合は、必ず表示される。

### 利用できるアカウント

デフォルトで、以下の管理者アカウントが作成される。

 * admin@localhost ( パスワード: adminadmin )

開発モードで起動している場合は、追加で以下のアカウントを利用することができる。

 * user1@foo.baa / ( パスワード: hoehoehoe ) - 利用者
 * user2@foo.baa / ( パスワード: hoehoehoe ) - 利用者
 * admin1@foo.baa / ( パスワード: hoehoehoe ) - 利用者

## 備考

### IDEで開発する

#### Eclipse

以下のコマンドを実行した後、プロジェクトをインポートすればOK。

    play "eclipse with-source=true"

#### IntelliJ IDEA

以下のコマンドを実行した後、IDEAでプロジェクトを開くことができるようになる。  

    play "idea with-sources=yes"

インストールするプラグインは以下の2つ。  

 * [JetBrains Plugin Repository :: Play 2.0 Support](https://plugins.jetbrains.com/plugin/7080?pr=)
 * [JetBrains Plugin Repository :: Scala](https://plugins.jetbrains.com/plugin/?id=1347)

起動オプションを設定する場合は、 Run -> Edit Configurations -> Play 2 App -> Play2 -> JVM Options に設定する。

※ 2014/11/28現在だと、IDEA14では使えない模様。13を使おう。

### プロキシの設定方法

#### Java

    JAVA_OPTS=-Dhttp.proxyHost=http://[proxyserver] -Dhttp.proxyPort=[proxyport]

#### Git

    git config --global http.proxy http://[proxyserver]:[proxyport]
    git config --global https.proxy https://[proxyserver]:[proxyport]

gitプロトコルが使えない場合

    git config --global url."https://".insteadOf git://

#### Node.js

    npm config set proxy http://[proxyserver]:[proxyport]

#### Bower

.bowerrcに以下を記述  
OSによって場所は異なる。

 * Linux: ~/.bowerrc
 * Windows: %USERPROFILE%\.bowerrc

~~~
    {
      "proxy" : "http://[proxyserver]:[proxyport]",
      "https-proxy" : "http://[proxyserver]:[proxyport]" 
    }
~~~
