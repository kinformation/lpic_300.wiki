# 300試験 出題範囲（Ver1.0）

## 390 OpenLDAP の設定

### 390.1 OpenLDAPのレプリケーション

<details>
<summary>説明</summary>

OpenLDAPで利用可能なサーバのレプリケーションに習熟していること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* レプリケーションの概念
* Open LDAPのレプリケーションの設定
* レプリケーション ログファイルの分析
* レプリカ ハブの理解
* LDAPの参照
* LDAP同期のレプリケーション

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* マスターサーバとスレーブサーバ
* マルチマスターレプリケーション
* コンシューマー
* レプリカハブ
* ワンショットモード
* referral
* syncrepl
* PULL型レプリケーションとPUSH型レプリケーション
* refreshOnl

</details>

### 390.2 ディレクトリの保護

<details>
<summary>説明</summary>

LDAPディレクトリに対する暗号化アクセスを設定し、ファイアウォールレベルでアクセスを制限できること。
</details>

<details>
<summary>主要な知識範囲</summary>

* SSL/TLSを用いてLDAPディレクトリのセキュリティを保護
* ファイアウォール設定の考慮事項
* 非認証バインド
* ユーザ名／パスワード認証方式
* SASLユーザデータベースの保守
* クライアント／サーバ証明書

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* SSL / TLS
* セキュリティ強度係数 (SSF)
* SASL
* プロキシ認証
* StartTLS
* iptables

</details>

## 391：OpenLDAPの認証バックエンドとしての利用

### 391.1 PAMおよびNSSとLDAPの統合

<details>
<summary>説明</summary>

PAMとNSSを設定して、情報をLDAPディレクトリから取り出せること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* PAMを設定して、認証にLDAPを使用する
* NSSを設定して、情報をLDAPから取り出す
* PAMモジュールをさまざまなUNIX環境で設定する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* PAM
* NSS
* /etc/pam.d/*
* /etc/nsswitch.conf

</details>

### 391.2 アクティブディレクトリおよびKerberosとLDAPの統合

<details>
<summary>説明</summary>

LDAPとActive Directoryを統合できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* LDAPのKerberos認証との統合
* クロスプラットフォーム認証
* シングルサインオンの概念

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* Kerberos
* Active Directory
* シングル・サインオン
* DNS

</details>

## 392：Sambaの基礎

### 392.1 Sambaの概念とアーキテクチャ

<details>
<summary>説明</summary>

Sambaの本質的概念を理解していること。また、Samba3とSamba4の主な相違が分かっていること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* Sambaデーモンおよびコンポーネントの役割について理解する
* 異種ネットワークに関する問題について理解する
* SMB/CIFSで使用される主要なTCP/UDPポートの把握
* Samba3とSamba4の違いに関する知識

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* /etc/services
* Sambaのデーモン smbd、 nmbd、 samba、 winbindd

</details>

### 392.2 Sambaを設定する

<details>
<summary>説明</summary>

さまざまな目的に応じてSambaデーモンを設定できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* Sambaサーバの設定ファイルの構成に関する知識
* Samba変数と設定パラメータに関する知識
* Sambaに関する問題のトラブルシューティングとデバッグを行う

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* smb.confのパラメータ
* smb.confの変数
* testparm
* secrets.tdb

</details>

### 392.3 Sambaの保守

<details>
<summary>説明</summary>

Sambaのインストールに含まれている各種ツールおよびユーティリティについて知っていること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* 稼働中のSamba デーモンの監視および操作
* Samba設定および状態に関するデータの定期的なバックアップを行う

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smbcontrol
* smbstatus
* tdbbackup

</details>

### 392.4 Sambaのトラブルシューティング

<details>
<summary>説明</summary>

簡易データベース(TDB)ファイルの構造を理解し、TBD関連の問題のトラブルシューティング方法を知っていること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* Sambaのロギングを設定する
* TDBファイルをバックアップする
* TDBファイルを復元する
* TDBファイルの破損を検出する
* TDBファイルの内容を編集 / 一覧表示する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* /var/log/samba/*
* log level
* debuglevel
* smbpasswd
* pdbedit
* secrets.tdb
* tdbbackup
* tdbdump
* tdbrestore
* tdbtool

</details>

### 392.5 国際化

<details>
<summary>説明</summary>

国際化された文字コードとコードページに対処できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* 国際化された文字コードとコードページを理解する
* 非英語環境において、共有、ファイル、ディレクトリ名における、Windows と Linux / Unix の間での名前空間の相違を理解する
* 非英語環境におけるユーザとグループの名前付け規則における、WindowsとLinux/UNIXの間での名前空間の相違を理解する
* 非英語環境におけるコンピュータの名前付け規則における、WindowsとLinux/UNIXの間での名前空間の相違を理解する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* 国際化
* 文字コード
* コードページ
* smb.conf
* dos charset、 display charset および unix charset

</details>

## 393：Sambaの共有の設定

### 393.1 ファイルサービス

<details>
<summary>説明</summary>

混在環境においてファイル共有の作成と設定を行えること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* ファイル共有の作成と設定を行う
* ファイルサービスの移行を計画する
* IPC$の秘匿
* ユーザやグループがファイル共有を操作するためのスクリプトを作成する
* Sambaの共有アクセスの設定パラメータ

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* [homes]
* smbcquotas
* smbsh
* browseable、 writeable、 valid users、 write list、 read list、 read only および guest ok
* IPC$
* mount、 smbmount

</details>

### 393.2 Linuxファイルシステムと共有/サービスのパーミッション

<details>
<summary>説明</summary>

混在環境においてLinuxファイルシステムのファイル許可について理解すること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* ファイル / ディレクトリ許可の制御に関する知識
* SambaがLinuxファイルシステムのパーミッションおよび ACLを操作する方法について理解する
* Samba VFSを使用してWindows ACLを保存する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* chmod、 chown
* create mask、 directory mask、 force create mode、 force directory mode
* smbcacls
* getfacl、 setfacl
* vfs_acl_xattr、 vfs_acl_tdb および vfs objects

</details>

### 393.3 プリントサービス

<details>
<summary>説明</summary>

混在環境においてプリント共有の作成と管理を行えること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* プリンタ共有の作成と設定を行う
* SambaとCUPSの連携を設定する Windowsプリンタドライバの管理と、プリンタドライバをダウンロードするための設定を行う
* [print$]を設定する
* プリント共有に起因するセキュリティ問題を理解する
* Windows の Add Print Driver Wizard を使用して、Point'n'Print ドライバ インストール用のプリンタドライバをアップロードする

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* [print$]
* CUPS
* cupsd.conf
* /var/spool/samba
* smbspool
* rpcclient
* net

</details>

## 394：Sambaのユーザとグループの管理

### 394.1 ユーザアカウントとグループアカウントの管理

<details>
<summary>説明</summary>

混在環境においてユーザアカウントとグループアカウントを管理できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* ユーザアカウントとグループアカウントを管理する
* ユーザ名のマッピングおよびグループ名のマッピングを理解する
* ユーザアカウントの管理ツールに関する知識 
* smbpasswdプログラムの使用
* ファイルおよびディレクトリオブジェクトの所有者の強制的な設定

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* pdbedit
* smb.conf
* samba-tool userと、そのサブコマンド
* samba-tool groupと、そのサブコマンド
* smbpasswd
* /etc/passwd
* /etc/group
* force user、force group
* idmap

</details>

### 394.2 認証と許可およびWinbind

<details>
<summary>説明</summary>

さまざまな認証方法を理解し、アクセス制御を設定できること。Winbindサービスのインストールと設定を実行できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* パスワードデータベースをセットアップする
* パスワード同期を実行する
* 種々の passdbバックエンドに関する知識
* Samba passdbバックエンド間の変換
* SambaとLDAPを統合する
* Winbindを設定する　
* PAMおよびNSSの設定

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* smbpasswd、 tdbsam、 ldapsam
* passdb backend
* libnss_winbind
* libpam_winbind
* libpam_smbpass
* wbinfo
* getent
* SIDと外部のSID
* /etc/passwd
* /etc/group

</details>

## 395：Sambaのドメイン統合

### 395.1 SambaのPDCとBDC

<details>
<summary>説明</summary>

プライマリドメインコントローラとバックアップドメインコントローラのセットアップと保守を行えること。Windows/Linux のクライアントによる NT スタイルのドメインへのアクセスを管理できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* ドメインのメンバーシップと信頼関係を理解し設定する
* Samba3とSamba4によるプライマリドメインコントローラの構築と保守を行う
* Samba3とSamba4によるバックアップドメインコントローラの構築と保守を行う
* 既存のドメインにコンピュータを追加する
* ログオンスクリプトを設定する
* 移動（ローミング）プロファイルを設定する
* システムポリシーを設定する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* セキュリティモード
* サーバロール
* ドメインログオン
* ドメインマスター
* ログオンスクリプト
* ログオンパス
* NTConfig.pol
* net
* プロファイル
* add machine script
* プロファイルのACL

</details>

### 395.2 Samba4のAD互換ドメインコントローラ

<details>
<summary>説明</summary>

ADドメインコントローラとして Samba4 を設定できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* ADドメインコントローラ として Samba4 を設定およびテストする
* smbclient を使用して ADの稼働を確認する
* Samba がDNS、Kerberos、NTP、LDAP などの ADサービスと統合する方法について理解する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* server role
* samba-tool domainと、そのサブコマンド
* samba

</details>

### 395.3 Sambaをドメインメンバーサーバとして設定する

<details>
<summary>説明</summary>

Linuxサーバをアクティブディレクトリが存在する環境と連携できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* SambaをNT4ドメインに追加する
* SambaをADドメインに追加する
* KDCからTGTを得ることができる

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* サーバロール
* サーバのセキュリティ
* netコマンド
* kinitおよびTGTとREALM

</details>

## 396：Sambaのネームサービス

### 396.1 NetBIOSとWINS

<details>
<summary>説明</summary>

NetBIOS/WINSの概念に習熟し、ネットワークブラウジング機能を理解していること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* WINSの概念を理解する
* NetBIOSの概念を理解する
* ローカルマスタブラウザの役割を理解する
* ドメインマスタブラウザの役割を理解する
* SambaのWINSサーバとしての役割を理解する
* 名前解決を理解する
* SambaをWINSサーバとして設定する
* WINSレプリケーションを設定する
* NetBIOSブラウジングおよびブラウザ選定を理解する
* NetBIOS名の種類を理解する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* smb.conf
* nmblookup
* smbclient
* 名前解決順序
* lmhosts
* wins support、wins server、wins proxy、dns proxy
* domain master、os level、preferred master

</details>

### 396.2 アクティブディレクトリの名前解決

<details>
<summary>説明</summary>

社内のSamba4のDNSサーバを理解していること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* アクティブディレクトリドメインコントローラとしてSamba4のDNSを理解し管理できる
* 内部のSamba4のDNSサーバのDNSフォワーディング

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* samba-tool dnsと、そのサブコマンド
* smb.conf
* dns forwarder
* /etc/resolv.conf
* dig、host

</details>

## 397：LinuxおよびWindowsクライアントの操作

### 397.1 CIFS連携

<details>
<summary>説明</summary>

混在環境におけるCIFSの使い方に習熟している。 
</details>

<details>
<summary>主要な知識範囲</summary>

* SMB/CIFSの概念を理解する　
* LinuxクライアントからリモートCIFS 共有にアクセスしマウントする
* CIFS認証情報を安全に保存する
* CIFSの機能と利点を理解する
* リモートCIFS 共有のファイル所有権および許可について理解する

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* SMB/CIFS
* mount、 mount.cifs
* smbclient
* smbget
* smbtar
* smbtree
* findsmb
* smb.conf
* smbcquotas
* /etc/fstab

</details>

### 397.2 Windowsクライアントの操作

<details>
<summary>説明</summary>

リモートのWindowsクライアントとやりとりを行い、Linuxサーバのファイルサービスとプリントサービスにアクセスするために、Windowsワークステーションを設定できること。 
</details>

<details>
<summary>主要な知識範囲</summary>

* Windowsクライアントの知識
* WindowsのブラウズリストとSMBクライアントを表示する
* Windowsからファイル / プリントリソースを共有する
* smbclientプログラムの使用
* Windowsのnetユーティリティの使用

</details>

<details>
<summary>重要なファイル、用語、ユーティリティ</summary>

* Windowsのnetコマンド
* Smbclient
* コントロールパネル
* Rdesktop
* workgroup

</details>
