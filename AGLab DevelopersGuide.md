こちらは開発者向けのドキュメントです。

## 仮想マシンへのログイン方法

### 方法1. `vagrant ssh`コマンドを使う

`vagrant up`を実行したときと同じディレクトリにて`vagrant ssh`コマンドを実行すると仮想マシンにsshで入れます。
```
$ vagrant ssh
Pseudo-terminal will not be allocated because stdin is not a terminal.
Welcome to Ubuntu 12.04 LTS (GNU/Linux 3.2.0-23-generic-pae i686)

 * Documentation:  https://help.ubuntu.com/
New release '14.04.1 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Welcome to your Vagrant-built virtual machine.
```

### 方法2. sshクライアントを使う

PuTTYなどフリーのsshクライアントを使ってログインすることも出来ます。

PuTTYを使う場合はppk形式に秘密鍵ファイルが必要となりますので、PuTTYgenを使って変換してください。  
変換元の秘密鍵ファイルは、"C:\Users\(あなたのユーザ名)\.vagrant.d\insecure_private_key"です。

ログインユーザ名は"vagrant"です。

## cakeコマンドの実行方法

`bake`等のcakeコマンドは以下のようにお使いください。

1. 仮想マシンにログインする。(ログイン方法は上記参照)
2. `sudo -i`でrootになる。
3. 以下のコマンドを実行する。
```
root@precise32:~# cd /vagrant/app
root@precise32:/vagrant/app# php -q Console/cake.php -working /vagrant/app (実行したいコマンド：bakeなど)
```

## DB(MySQL)へのログイン方法

以下のコマンドを実行する。
```
vagrant@precise32:~$ mysql -u root -p database_name
Enter password:
```

パスワードは、"/vagrant/app/Config/database.php"をご確認ください。
