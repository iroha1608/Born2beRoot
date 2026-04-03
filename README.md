# **************************************************************************** #
#                                                                              #
#                                                         :::      ::::::::    #
#    README.md                                          :+:      :+:    :+:    #
#                                                     +:+ +:+         +:+      #
#    By: nsato <nsato@student.42tokyo.jp>           +#+  +:+       +#+         #
#                                                 +#+#+#+#+#+   +#+            #
#    Created: 2025/12/24 14:29:50 by nsato             #+#    #+#              #
#    Updated: 2025/12/30 17:36:16 by nsato            ###   ########.fr        #
#                                                                              #
# **************************************************************************** #

*This project has been created as part of the 42 curriculum by nsato.*

## Description 説明 (プロジェクトの目的と概要)
	1. Excerpt from Project PDF  PDFからの引用
> "A Project description section must also explain the choice of 
operating system(Debian or Rocky), with their respective pros and cons. 
It must indicate the main design choices made during the setup 
(partitioning, security policies, user management, services installed) 
as well as a comparison between:"

> "説明セクションで、選択したオペレーティングシステムと
その長所・短所について説明する必要がある。
セットアップ時に決定した主な設計選択
(パーテイション分割、セキュリティポリシー、ユーザー管理、インストールされたサービス)を
明記するとともに以下の比較を含めること。"

> Debian vs Rocky Linux
> AppArmor vs SELinux
> UFW vs firewalld
> VirtualBox vs UTM

	2. Decription - Partitioning パーティション分割

		LVMを使用したパーティション分割。
		Bonusパートでは手動でパーティションとマウントポイントを設定。

	3. Decription - Scurity Policies セキュリティポリシー

		一般ユーザー、rootユーザーに10文字以上、大文字、小文字、数字を1文字以上含むなど
		パスワードポリシーを設定。

	4. Description - User Management ユーザー管理

		42userグループに追加。

	5. Description - Services Installed インストールしたサービス

+ Virtual Box
+ Debian
+ SSH (Secure Shell)
+ sudo (Super User Do)
+ UFW (Uncomplicated Firewall)
+ PAM (Pluggable Authentication Modules)

	6. Description - Bonus Services Installed ボーナス用にインストールしたサービス
+ lighttpd
+ PHP
+ MariaDB
+ fail2ban

	7. Word Press インストール用
+ Webからファイルをダウンロードする為に使用するコマンドラインツール
wget
+ ZIP形式でファイルを圧縮、解凍するコマンドラインユーティリティ
zip

## Instruction 手順 (実行に関する手順)

	1. Debian, Virtual Boxのインストール

	2. 必要サービスのインストール、設定

	3. パスワードポリシーの設定

	4. スクリプト、クーロンタブの設定

	5. ボーナスパートの実装

## Resources リソース (参考文献、AIの使用タスク)
	[README.md作成参考サイト](https://zenn.dev/n_haru2/articles/8443eea376ff53)

## Commands to use 使用コマンド
	1. 確認
> ホストネームの確認

		hostname
> ポートの確認

		sudo ss -tunlp
> パーティションの確認

		lsblk

	2. IP
> アドレス確認
		ip a
> 内部IPアドレス
		hostname -I

	3. sudo
> システムアップデート、アップグレード

		sudo apt apdate

		sudo spt upgrade
> デフォルトで15分間パスワードを要求されない。

		sudo -v

	4. SSH
> 再起動

		sudo service ssh restart

		sudo systemctl restart ssh
> 状態確認

		sudo service ssh status

		sudo systemctl status ssh

	5. UFW
> ポートを開放

		sudo ufw allow <number>(/tcp, /udp)
> ポートを閉じる

		sudo ufw delete allow <number>
> 状態確認

		sudo service ufw status

		sudo systemctl status ufw
> 許可しているポートの確認

		sudo ufw status

	6. crontab
> 編集

		sudo contab -u root -e

		(*/10 * * * * sh /usr/local/bin/monitoring.sh)*

	7. lighttpd
> ファイル名を変更する

		/var/www/html/wp-config-sample.php

		→/var/www/html/wp-config.php
>  wp-config.phpファイルのDB_NAME, DB_USER, DB_PASSWORDを変更

> /etc/lighttpd/lighttpd.conf ファイル

		server.document-rootの欄を "/var/www/html"に指定。
> サーバー上のWebアプリケーションのパフォーマンスと速度を向上

		sudo lighty-enable-mod fastcgi
> サーバー上のPHPベースのWebアプリケーションのパフォーマンスと速度を向上

		sudo lighty-enable-mod fastcgi-php
> 適用できたか確認

		ls /etc/lighttpd/conf-enabled/ | grep fastcgi
> 状態確認

		sudo service lightpd status

		sudo systemctl status lightpd
> 設定を適用

		sudo service lighttpd force-reload

	8. Maria DB
> インストール

		sudo apt unstall mariadb-server
> デフォルトの設定からスクリプトを実行して変更

		sudo mysql_secure_installation

		→sudo mariadb-secure-installation

> Change the root password? → N
> Switch to unix_socket autentication? → N
> Remove anonymous users? → Y
> Disallow root login remotely? → Y
> Remove test database and access to it? → Y
> Reload privilege tables now? → Y

> ルートパスワードを変更しますか?
> ユニックスソケット認証に切り替える?
> 匿名ユーザーを削除する?
> ルートログインをリモートで許可しますか?
> テストデータベースを削除してアクセスしますか?
> 今すぐ特権テーブルをリロードしますか?

> mariadb, mysqlに入る

		sudo mysql -u <username> -p
> ユーザーとホストの確認

		SELECT user, host FROM mysql.user;
> ユーザーの追加

		CREATE USER '<username>'@'localhost' IDENTIFIED BY '<Password>';
> パスワードの変更

		use mysql;
		ALTER USER '<username>'@'localhost' IDENTIFIED BY "<Password>";
> データベースの作成

		CREATE DATABASE <databasename>;
> データベースの確認

		SHOW DATABASES;
> ユーザーとホストの確認

		SELECT User, Host FROM mysql.user WHERE User = 'nsato';
> ユーザーの権限を確認

		SHOW GRANTS FOR 'nsato'@'localhost';
> ユーザーをデータベースにバインドし、必要な権限を付与。

		(GRANT ALL PRIVILEGES ON <databasename>.* TO '<username>'@'localhost';)*
> 変更を更新し、有効にする。

		FLUSH PRIVILEGES;
> ?

		SHOW GRANTS FOR '<username>'@'localhost';

	9.  PHP
> PHPは動的にWebアプリケーションやインタラクティブなWebサイトの開発に使用される。
> PHPはサーバー側で動作する。

> Webアプリケーションを実行するために必要なパッケージ

		sudo apt install php-cgi php-mysql

	10. WordPress
> PHPconfig設定

		wp-config-sample.php を　wp-config.php　に変更、コピー。
> wp-config.php　ファイルを編集

		define( 'DB_NAME', 'wp_database' );

		define( 'DB_USER', 'nsato' );

		define( 'DB_PASSWORD', 'Nsato980520,.' );

		define( 'DB_HOST', 'localhost' );

	11. fail2ban
> "ログファイルを監視し不正なアクセス試行を自動的に検出して
IPアドレスをブロックするセキュリティツール、
SSHへのブルートフォース攻撃に対して効果的。
システムが出力するログファイルを常時監視し、
SSHログイン失敗などを検出すると、
該当するIPアドレスを自動的にファイアウォールルールに追加してアクセスを遮断。"

> "Jail(jail.conf, jail.local)フィルタとアクションを組み合わせ、
どのサービスをどのログで監視するか、
何回失敗したらどのくらいの時間ブロックするかを設定。"

> "Filter(filter.d)ログファイル内の
特定パターンを見つけるための条件を正規表現で定義。"

> "Action(action.d)不正なIPアドレスが検出されたときに実行すべきコマンド
（ファイアウォールへのルール追加など）を定義。"

> ".confファイルは直接編集せず、対応する.localファイルを作成して
カスタム設定を記述する。fail2banのアップデート時に設定が上書きされるのを防ぐ。"

> 状態を確認

		sudo systemctl status fail2ban
> jail.localの設定 [DEFAULT] に追加。
> 除外するIPアドレス（自分のIPやローカルネットワーク）

		ignoreip = 127.0.0.1/8 ::1 192.168.1.0/24
> BANする期間（秒単位）
> 3600 = 1時間、86400 = 1日、−1で永久BAN

		bantime = 86400
> 監視する時間枠（秒単位）
> 600 = 10分

		findtime = 600
> BANするまでの失敗回数

		maxretry = 3
> 使用するbanaction（Debianの場合）

		banaction = iptables-multiport

12. その他
> ホストPCからバーチャルマシンにファイルを送信 

		scp -P 4241 ファイル名 ユーザー名@ip:バーチャルマシンの配置したい場所


## Bonusパート　lighttpd, mariaDB, PHP, WordPressについて
1. 関係  
    + クライアント側
    ブラウザ

    + サーバ側
    lighttpd (80/443)

    　↓ FastCGI

    PHP-FPM (php-fpm.sock)

    　↓ MySQLプロトコル

    MariaDB (3306)

    + アプリケーションレイヤ

    WordPress (PHP コード, /var/www/html/wordpress/)

+ HTTP リクエストの流れ：

	1. ブラウザ → lighttpd（HTTP）

	2. lighttpd → PHP-FPM（FastCGI）

	3. PHP（WordPress） → MariaDB（SQL）

	4. MariaDB → PHP（結果セット）

	5. PHP → lighttpd（FastCGI で HTML）

	6. lighttpd → ブラウザ（HTTP で HTML)

+ 詳細なlighttpd, PHP, MariaDB, WordPress の連携フロー

	1. ブラウザ → lighttpd（Webサーバ）

		ユーザがブラウザで
		http://your-vm-ip/wordpress/ にアクセスする。
		TCP レベルで、ブラウザは VM 上の your-vm-ip:80（もしくは 443）に接続し、
		HTTP リクエストを送る。
		lighttpd は server.port（デフォルト 80）で待ち受けており、
		そのリクエストを受信する。

	2. lighttpd → PHP-FPM（動的処理の委譲）

		リクエストされたパスが .php を含む、
		または WordPress 用に index.php にリライトされる場合
		（/wordpress/ → /wordpress/index.php など）、
		lighttpd は 自分で中身は解釈せず PHP に丸投げする。

		mod_fastcgi（または mod_proxy 経由）が有効になっていて、
		fastcgi.server で PHP-FPM のソケット/ポートが設定されている：
		lighttpd は、受け取ったリクエスト情報（URI, ヘッダ, POST データなど）を
		FastCGI プロトコルで PHP-FPM プロセスに送る。

		この時点で lighttpd は「PHP スクリプトの実行結果
		（= HTML 等）を待っているだけ」の状態になる。

	3. PHP-FPM → WordPress コードの実行

		PHP-FPM は、FastCGI 経由でもらったリクエストを PHP 実行エンジンに渡す。
		SCRIPT_FILENAME=/var/www/html/wordpress/index.php
		REQUEST_URI=/wordpress/
		といった情報が環境変数として渡される。

		index.php がロードされ、WordPress のブートストラップ処理が走る。

		wp-config.php を読み込み、
		DB 接続情報（DB 名、ユーザ、パスワード、ホスト名など）を取得。

		wp-settings.php を通して、プラグインやテーマなどの初期化が行われる。

		表示対象のページ（トップページ、記事ページ、管理画面など）に応じて、
		WordPress コアが適切な PHP コードを実行する。

		ここで MariaDB に対するクエリ発行 が行われる
		（投稿一覧、固定ページ、設定値、ユーザ情報など）。


	4. PHP → MariaDB（データ取得）

		mysqli または pdo_mysql 拡張を経由して、
		localhost:3306 の MariaDB に接続する（多くの場合 Unix ドメインソケット）。

		SELECT * FROM wp_posts WHERE ... 等のクエリを発行し、
		記事本文やタイトル、スラッグ、メタ情報などを取得する。

		MariaDB は該当データを返し、PHP 側で配列などの形に展開される。
		この往復はユーザの1リクエストの中で複数回行われることもある
		（カテゴリ一覧、タグクラウド、ウィジェットなど）。

	5. PHP で HTML を組み立て → lighttpd に返却

		 PHP（WordPress）は、取得したデータとテーマのテンプレートファイル
		（header.php, single.php, footer.php 等）を組み合わせて、
		最終的な HTML を生成します。

		FastCGI のレスポンスとして、
		ステータス行（Status: 200 OK）
		ヘッダ（Content-Type: text/html; charset=UTF-8 等）
		本文（組み立てた HTML）
		をlighttpd に返す。

		lighttpd はこのレスポンスを、
		そのままクライアント（ブラウザ）に TCP 経由で転送します。

	6. ブラウザでレンダリング

		ブラウザは受け取った HTML をパースし、
		CSSやJS、画像などの追加リソースを必要に応じて再度
		lighttpdに取りにいく。

		画面が描画され、ユーザは WordPress サイトとしてページを閲覧できるようになる。

