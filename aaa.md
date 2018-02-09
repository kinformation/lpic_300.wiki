## マシン信頼アカウント

[6. ドメインメンバーシップ - MicrosoftWindowsワークステーション/サーバーのマシン信頼アカウント](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/domain-member.html#machine-trust-accounts)<br>

マシン信頼アカウントは、クライアントマシンをドメインコントローラサーバに対して認証するために使われる。<br>
マシン信頼アカウントを作成する場合、NetBIOS名の末尾に`$`をつけてUNIXユーザとして登録する。<br>

### マシン信頼アカウントの作成

```
# Linuxアカウントへユーザ登録
useradd <NetBIOS名>$

# Sambaアカウントへマシン信頼アカウント登録
smbpasswd -a -m <NetBIOS名>
 または
pdbedit -a -m -u <NetBIOS名>
```

## ドメイン信頼アカウント

[第19章 ドメイン間の信頼関係](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/InterdomainTrusts.html)

Windowsのドメインは、ドメイン間で片方向の信頼関係を結ぶことができる。<br>
信頼関係を結ぶことで、信頼されているドメインのクライアントは別クライアントのリソースにアクセスできるようになる。

### Sambaドメインを相手ドメインに信頼させる手順

[第19章 ドメイン間の信頼関係 - 信頼されるドメインとしてのSamba](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/InterdomainTrusts.html#samba-trusted-domain)

```
# Linuxアカウントへ信頼してもらう相手ドメイン名のユーザを登録
useradd <相手ドメイン名>$

# Sambaへドメイン信頼アカウント登録
smbpasswd -a -i <相手ドメイン名>
```

### 相手ドメインをSambaドメインが信頼する手順

```
# 事前に相手ドメインにSambaドメインアカウントを追加してもらう
# Sambaサーバで相手ドメインを信頼
net rpc trustdom establish <相手ドメイン名>
```

## ドメインコントローラに関連する設定パラメータ

[SambaでPDC設定](http://www.geocities.jp/sugachan1973/doc/funto91.html)<br>
[17.5. Samba を PDC として使用する](http://www.turbolinux.co.jp/products/server/11s/user_guide/sambapdc.html)<br>

| パラメータ         | 値             | 説明                                                                                     |
|:-------------------|:---------------|:-----------------------------------------------------------------------------------------|
| server role        | 動作モード     | Samba4においてサーバの基本的な動作モードを指定                                           |
| domain logons      | yes/no         | `yes`の場合、所属するworkgroupに対するドメインログオン機能を提供<br>`yes`の場合、`domain master`と`preferred master`が自動的に`yes`に設定される |
| domain master      | yss/no         | `yes`の場合、SambaはPDCとして動作<br>`no`の場合、SambaはBDCとして動作                    |
| preferred master   | yes/no         | `yes`の場合、nmbd起動時にブラウザの選定を強制                                            |
| local master       | yes/no         | `yes`の場合、ローカルマスターブラウザの選定に参加                                        |
| os level           | 0-255          | ブラウザ選定時の優先度を指定                                                             |
| add machine script | スクリプトパス | マシン信頼アカウント作成時、一致するUNIXユーザが存在しない場合に実行するスクリプトを指定 |

* `server role`の動作モードについて

| 値                                 | 説明                                                                   |
|:-----------------------------------|:-----------------------------------------------------------------------|
| auto                               | `security`パラメータに従って動作を決定する<br>既定値                   |
| standalone                         | クライアントはマシンに保持されているユーザ名、パスワードでログオンする |
| member server                      | Windowsドメインに参加                                                  |
| classic primary domain controller  | NTタイプドメインのPDCとして動作                                        |
| classic backup domain controller   | NTタイプドメインのBDCとして動作                                        |
| active directory domain controller | Active Domainコントローラとして動作                                    |

## グローバルグループ

NTドメインでは、グローバルグループによりユーザリソースのアクセス権限を管理できる。<br>
NTドメインでは`Domain Admins`、`Domain Users`、`Domain Guest`のグローバルグループが必要。

| グローバルグループ | 説明                 |
|:-------------------|:---------------------|
| Domain Admins      | ドメイン管理者ユーザ |
| Domain Users       | 一般ユーザ           |
| Domain Guest       | ゲストユーザ         |

### net groupmap

[net(8)](http://www.samba.gr.jp/project/translation/4.6/htmldocs/manpages/net.8.html)

`net groupmap`は、NTドメインのWindowsグループIDとUNIXグループIDをマッピングするコマンド

* 書式

```
net groupmap <サブコマンド>
```

* サブコマンド

| サブコマンド | 説明                             |
|:-------------|:---------------------------------|
| add          | 新規グループマップエントリを作成 |
| delete       | グループマップエントリを削除     |
| modifyu      | グループマップエントリを更新     |
| list         | グループマップエントリ一覧表示   |

* オプション

| オプション | 説明                                           | 使用サブコマンド       |
|:-----------|:-----------------------------------------------|:-----------------------|
| unixgroup= | UNIXグループ名                                 | add,modify             |
| ntgroup=   | NTグループ名                                   | add,delete,modify,list |
| rid=       | rid                                            | add                    |
| sid=       | WindowsのSID                                   | add,delete,modify,list |
| type=      | グループタイプ<br>`domain`、`local`、`builtin` | add,modify             |
| comment=   | グループ説明                                   | add,modify             |

## Samba3とSamba4によるバックアップドメインコントローラの構築と保守を行う

### Samba3 でNTドメインのBDC構築

[第5章 バックアップドメインコントローラー](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/samba-bdc.html)

* Samba設定例

```
[global]
    workgroup = MIDEARTH
    passdb backend = ldapsam:ldap://slave-ldap.quenya.org
    domain master = no
    domain logons = yes
    ldap suffix = dc=admas,dc=biz
    ldap user suffix = ou=Users
    ldap group suffix = ou=Groups
    ldap machine suffix = ou=Computers
    ldap idmap suffix = ou=Idmap
    ldap admin dn = cn=sambaadmin,dc=quenya,dc=org
    idmap backend = ldap:ldap://master-lsap.quenya.org
    idmap uid = 10000-20000
    idmap gid = 10000-20000
```

特に重要なパラメータは、`domain master = no`。

* PDC から BDC へ同期が必要なもの

| データ                           | 同期方法         |
|:---------------------------------|:-----------------|
| UNIXユーザデータ<br>/etc/passwd  | rsync、NIS、LDAP |
| UNIXグループデータ<br>/etc/group | rsync、NIS、LDAP |
| Sambaユーザデータ                | rsync、LDAP      |
| 移動プロファイル(netlogon)       | rsync            |
| Windows SID                      | net rpc getsid   |

### Windows SIDに関連するコマンド

| コマンド              | 説明                        |
|:----------------------|:----------------------------|
| net getlocalsid       | 所属するドメインのSIDを取得 |
| net setlocalsid <SID> | 指定したドメインのSIDを設定 |
| net rpc getsid        | PDCのドメインSIDを取得      |

## 既存のドメインにコンピュータを追加する

### ドメインメンバーとは

ドメインメンバーは、ドメインコントローラに認証されドメインのセキュリティルールが適用される。<br>
Sambaでは、Active DirectoryドメインとWindwos NTドメインのドメインメンバーになることができる。

### Sambaをドメインに参加してドメインメンバーになる

| コマンド                                                                        | 説明                     |
|:--------------------------------------------------------------------------------|:-------------------------|
| net rpc join -S <PDCコンピュータ名> -w <ドメイン名> -U <ドメイン管理者ユーザ名> | NTドメインに参加         |
| net ads join -S <ドメインコントローラホスト> -U <ドメイン管理者ユーザ名>        | ADドメインに参加         |
| kinit administrator@<レルム>                                                    | ADドメインにKerberos認証 |

### Windows クライアントをドメインに参加させる

[SambaでPDC設定](http://www.geocities.jp/sugachan1973/doc/funto91.html)

1. 「マイコンピュータ」→「プロパティ」
2. 「コンピュータ名」タブ→「変更」ボタン
3. 「ドメイン」にsmb.confで設定したworkgroup名を指定
4. 認証ダイアログで管理者ユーザアカウントの情報を入力

### ドメイン参加確認コマンド

| コマンド         | 説明                             |
|:-----------------|:---------------------------------|
| net rpc testjoin | NTドメインへの参加状況問い合わせ |
| net ads testjoin | ADドメインへの参加状況問い合わせ |

## ログオンスクリプトを設定する

### [netlogon]共有

`[netlogon]`は、ログオンスクリプトを配置するための共有

### ログオンスクリプト関連設定パラメータ

| パラメータ   | 値               | 説明                                                                     |
|:-------------|:-----------------|:-------------------------------------------------------------------------|
| path         | ディレクトリパス | `[netlogon]`共有で設定した場合、ログオンスクリプト格納ディレクトリを指定 |
| logon script | ファイル名       | ユーザがログイン成功した際に実行するスクリプトファイルを指定             |
| logon path   | 共有名           | 移動プロファイルの位置を指定                                             |
| logon drive  | ドライブ名       | ホームディレクトリのドライブ名を指定                                     |
| logon home   | 共有名           | Sambaに対してログオンする際のホームディレクトリを指定                    |

* 設定例

[6.6 ログオンスクリプト](http://ppona.com/gpl/iodata/usl-5p/USLSRC100/daemon/samba/040924/samba-2.2.11-ja-1.0/docs/ja/htmldocs/using_samba/ch06_06.html)

```
[global]
    logon script = %U.bat
[netlogon]
    comment = The domain logon service
    path = /export/samba/logon
    public = no
    writeable = no
    browsable = no
```

### ログオンスクリプト設定コマンド

`pdbedit -S`でユーザへログオンスクリプト設定が行える

```
pdbedit -S <ログオンスクリプト名> <ユーザ名>
```

## 移動（ローミング）プロファイルを設定する

### 移動プロファイルとは

[6.6.1 移動プロファイル](http://ppona.com/gpl/iodata/usl-5p/USLSRC100/daemon/samba/040924/samba-2.2.11-ja-1.0/docs/ja/htmldocs/using_samba/ch06_06.html)
[移動プロファイル（移動ユーザープロファイル）とは？ ](https://awasirohs.blogspot.jp/2012/05/blog-post_23.html)

Windwos 95 やNT では、個々のデスクトップ環境設定(スタートメニュー、アプリケーション、壁紙など)のプロファイルを保持することができる。<br>
ローカルマシンではなくユーザがマシン間を移動しても利用可能なサーバ上に格納されているプロファイルを`移動プロファイル`と呼ぶ。<br>
移動プロファイルを利用することで、サーバにログオンする各クライアントマシンで同一のプロファイルをダウンロードして適用することが可能である。<br>
また、ユーザがログオフするとローカルのプロファイルをファイルサーバへ書き戻す。<br>
移動プロファイルは`NTUSER.DAT`という名前で保存される。<br>

### 移動プロファイルに関連する設定パラメータ

| パラメータ | 値                               | 説明                                                             |
|:-----------|:---------------------------------|:-----------------------------------------------------------------|
| logon path | \\<サーバ名>\<共有名>\<共有パス> | Windows NT系の移動プロファイル格納先を指定<br>値が空の場合は無効 |
| logon home | \\<サーバ名>\<共有名>\<共有パス> | Windows 9x系の移動プロファイル格納先を指定<br>値が空の場合は無効 |

* 設定例

```
[global]
    logon home = \\%N\%U
    logon paht = \\%N\%U\profile

[profiles]
   path = /var/samba/profiles
   blowseble = no
   read only = no
   profile acls = yes
   create mask = 0600
   directory mask = 0700
```

### 移動プロファイルパス設定コマンド

```
pdbedit -p \\<サーバ名>\<共有名>\<共有パス>  # Windows NT系の場合
pdbedit -h \\<サーバ名>\<共有名>\<共有パス>  # Windows 9x系の場合
```

### profiles

[profile(1)](http://www.samba.gr.jp/project/translation/4.6/htmldocs/manpages/profiles.1.html)

`profiles`は、移動プロファイルのレジストリファイルを編集、参照するためのコマンド

* 書式

```
profiles <レジストリファイル>
```

* オプション

| オプション            | 説明               |
|:----------------------|:-------------------|
| オプションなし        | レジストリ情報表示 |
| -v                    | 詳細情報を表示     |
| -c <旧SID> -n <新SID> | SIDを変更          |

### フォルダリダイレクトとは

[ActiveDirectory 移動プロファイル](http://www.unix-power.net/windows/profile.html)

`フォルダリダイレクト`とは、「ドキュメント」フォルダのようにユーザデータのサイズが大きくなるようなユーザプロファイルについて、ネットワーク上の共有フォルダにリダイレクトする機能のこと。<br>
ログオフ時のサーバデータコピーによる高負荷、パフォーマンス低下を防ぐ効果がある。<br>
フォルダリダイレクトには十分な空きディスクの容量のある、移動ユーザプロファイルとは別のサーバを指定することが推奨される。

## システムポリシーを設定する

### Config.pol

[第26章 システムとアカウントポリシー](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/PolicyMgmt.html)<br>

`Config.pol`は、Windows 9x形式のポリシーファイル。<br>
ファイルの編集には`poledit.exe`を使用する。<br>

### NTConfig.pol

[第26章 システムとアカウントポリシー](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/PolicyMgmt.html)<br>
[Windows NT4形式のポリシーファイル](http://www.samba.gr.jp/project/translation/4.6/htmldocs/Samba3-HOWTO/PolicyMgmt.html#idm139907876186576)

`NTConfig.pol`は、Windows NT4形式のポリシーファイル。<br>
ファイルの編集には`poledit.exe`を使用する。<br>
