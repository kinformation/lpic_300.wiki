# 主題392：Sambaの基礎

## 392.1 Sambaの概念とアーキテクチャ(重要度:2) 

### Sambaデーモンおよびコンポーネントの役割について理解する

#### smbd デーモン

`smbd`は、Windowsクライアントにファイル共有と印刷サービスを提供する。<br>
ユーザ認証、リソースのロック、SMBプロトコルでのデータ共有も行う。<br>
SMB通信で使用するポートは、139/tcp、445/tcp。<br>

[smbd(8) man page](http://www.samba.gr.jp/project/translation/3.6/htmldocs/manpages-3/smbd.8.html)

#### nmbd デーモン

`nmbd`は、Windowsベースのシステム(Windows 95/98/ME、Windows NT、Windows 2000、Windows XP、LanManager など)でSMB/CIFSクライアントによる NetBIOS over TCP/IP のネームサービスのリクエストを認識し、応答する。<br>
さらに、WINS サーバーやWINS proxy としても利用できる。<br>
SMB通信で使用するポートは、137/udp。<br> 

[nmbd(8) man page](http://www.samba.gr.jp/project/translation/3.5/htmldocs/manpages-3/nmbd.8.html)

#### winbindd デーモン

`winbindd`は、NSS(Name Service Switch)機能、PAM(Pluggable Authentication Modules)を利用する任意のアプリケーション、ntlm_auth およびSamba 自身に対する各種サービスを提供する

[winbindd(8) man page](http://www.samba.gr.jp/project/translation/3.6/htmldocs/manpages-3/winbindd.8.html)

#### samba デーモン

Active Directoryのドメインコントローラ(Samba4のみ)

### 異種ネットワークに関する問題について理解する

### SMB/CIFSで使用される主要なTCP/UDPポートの把握

#### Samba関連ポート

| ポート  | 概要                          |
|:--------|:------------------------------|
| 137/udp | 名前解決、ブラウジング        |
| 138/udp | 名前解決、ドメインログオン    |
| 139/tcp | ブラウジング、ファイル共有    |
| 445/tcp | ダイレクトホスティング of SMB |

#### AD関連ポート

| ポート      | 概要                          |
|-------------|:------------------------------|
| 53/tcp,udp  | DNS                           |
| 88/tcp,udp  | Kerberos                      |
| 135/tcp     | MS RPC マッパー               |
| 389/tcp,udp | LDAP                          |
| 464/tcp,udp | Kerberos パスワード管理       |
| 636/tcp     | LDAP over SSL                 |

### Samba3とSamba4の違いに関する知識

[Samba4の概要](http://www.unix-power.net/linux/samba4.html)

#### SMB サポート

Samba3はSMB2、Samba4はSMB2、SMB3サポート

#### ドメインコントローラ 

Samba3のDCは、Windows NT互換。<br>Samba4のDCは、Windows ActiveDirectory互換。<br>
Samba4ではAD機能実現のため、DNS(名前解決)、LDAP(ディレクトリサービス)、Kerberos(認証)機能を内蔵している。<br>
Kerberosについて、Samba3ではADと連携する場合に`MIT Kerberos`が必要だったが、Samba4ではAD互換のため`Heimdal Kerberos`を組み込んでいる。<br>

#### プロセスモデル

Samba3では、`smbd`、`nmbd`、`winbind`のように役割ごとに動作するプロセスが異なっていた。<br>
Samba4では、`samba`プロセスに統一され、smbd、nmbd、winbind相当の機能をsambaプロセスから呼び出す。<br>

## 392.2 Sambaを設定する(重要度:4)

### Sambaサーバの設定ファイルの構成に関する知識

#### Sambaサーバの設定ファイル

smb.conf

#### 設定ファイルの構成

[セクション名]
パラメーター名 = パラメーター値（値）

`;`や`#`で始まる行はコメント行とみなされる。<br>
`\`で終わる行は次の行へ継続する。<br>

#### 特殊なセクション

`[global]`セクション
本セクションの設定はサーバ全体の既定値として反映される。<br>

`[homes]`
接続してきたユーザ固有のセクションが無い場合のデフォルトとして使用される。<br>

`[printers]`
`[homes]`のプリンター版

### Samba変数と設定パラメータに関する知識

[smb.conf(5) man page](http://www.samba.gr.jp/project/translation/3.5/htmldocs/manpages-3/smb.conf.5.html)

#### 主なSamba変数

| %U | セッションユーザ名 |
| %G | %Uのプライマリグループ名 |
| %h | Sambaサーバホスト名 |
| %m | クライアントマシンのNetBIOS名 |
| %L | サーバのNetBIOS名 |
| %M | クライアントマシンホスト名 |
| %d | サーバプロセスのPID |
| %I | クライアントマシンのIPアドレス |
| %T | 現在時刻 |

### Sambaに関する問題のトラブルシューティングとデバッグを行う

#### smb.confの正当性確認コマンド

`testparm [-s] [-h] [-v] [-L <servername>] [-t <encoding>] {config filename} [hostname/hostIP]`

[testparm(1)](http://www.samba.gr.jp/project/translation/3.5/htmldocs/manpages-3/testparm.1.html)

#### secrets.tdb

[samba.tips](https://net-newbie.com/samba/samba-tips.html)

`secrets.tdb`は、LDAP の管理者パスワードDBファイル。<br>

secrets.tdb の作成および管理者パスワードの保存
`smbpasswd -w LDAPの管理者パスワード`

secrets.tdb の中身確認
`tdbdump /etc/samba/secrets.tdb`