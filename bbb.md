## smbmount コマンド

[smbmount](https://linux.die.net/man/8/smbmount)

`smbmaount`は、Windows の共有ディレクトリをマウントするコマンド。<br>
本コマンドはSamba3.2で廃止されており、代わりに`mount.cifs`を使用する。<br>

* 書式

```
smbmount //<接続先サーバアドレス>/<ディレクトリ> <マウントポイント> [ -o オプション ]
```

* オプション

| オプション             | 説明                         |
|:-----------------------|:-----------------------------|
| username=<ユーザ名>    | 接続ユーザのユーザ名         |
| password=<パスワード>  | 接続ユーザのパスワード       |
| uid=<UID/ユーザ名>     | マウント時のユーザ           |
| gid=<GID/グループ名>   | マウント時のグループ         |
| fmask=<NNNN>           | マウント時のファイル権限     |
| dmask=<NNNN>           | マウント時のディレクトリ権限 |
| codepage=<文字コード>  | 接続先の文字コード           |
| iocharset=<文字コード> | マウント時の文字コード       |
| guest                  | ゲストユーザで接続           |
| ro                     | 読み取り専用でマウント       |
| rw                     | 読み書き可能でマウント       |

* コマンド実行例

```
smbmount //example.com/backup /mnt/smb -o username=testuser,codepage=cp932,iocharset=utf8,uid=localuser,gid=localuser
```

## mount -t cifs コマンド

[mount.cifs](http://www.samba.gr.jp/project/translation/3.5/htmldocs/manpages-3/mount.cifs.8.html)<br>
[Windows上のファイルにLinuxからアクセスするには（mount.cifs編）](http://www.atmarkit.co.jp/flinux/rensai/linuxtips/a004mountcifs.html)

`mount -t cifs`は、Windowsの共有ディレクトリをマウントするコマンド<br>
`mount -t cifs`は`mount.cifs`コマンドと等価であり、`mount -t smbfs`、`mount.smbfs`でもWindows共有ディレクトリをマウントできる
* 書式

```
mount -t cifs //<接続先サーバアドレス>/<ディレクトリ> <マウントポイント> [ -o オプション ]
mount -t smbfs //<接続先サーバアドレス>/<ディレクトリ> <マウントポイント> [ -o オプション ]
mount.cifs //<接続先サーバアドレス>/<ディレクトリ> <マウントポイント> [ -o オプション ]
mount.smbfs //<接続先サーバアドレス>/<ディレクトリ> <マウントポイント> [ -o オプション ]
```

* オプション

