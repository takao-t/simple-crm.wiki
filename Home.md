# 簡単CRM
CRM欲しいですよね、CRM。ちょっとしたPBXシステムでもCRMが付いていると便利になるはずです。

簡単CRMというネーミングはアレなのですが、まあごくごく単純なCRMです。名刺にメモが書ける程度のCRMです。そんなもんCRMと呼ぶほどじゃないだろうってのは、その通りです。

<img width="800" alt="Simple-CRMシステム - Google Chrome 2026_01_09 8_04_07" src="https://github.com/user-attachments/assets/76bb56fa-6a43-49ec-8c6d-cf4f5e8a07d7" />


## 機能など

・電話+社名+住所とメモ記録程度

・CSV形式でのエクスポートとインポート

・ABSあるいは他のPBX(Asteriskベース)と組み合わせることで着信ポップアップ(ポップアップ処理用デーモンも添付)

・ダークモードとライトモード(ABSと統一デザイン)

・CRMのデータベースとしてSQLite3とMariaDB(MySQL)をサポート

・日本郵便のデータを取り込むことで郵便番号から住所検索

・ABSと連携させることでClick 2 Call、着信履歴からの参照

・超軽量のWebPhoneが付きました。CRMだけで通話が可能です。なお、この機能を使うには[ABS](https://github.com/takao-t/abs)と[GAG](https://github.com/takao-t/GoAstGateway)が必要です。

## 必要な環境
Webサーバ(Apache2),PHP,php-mbstring,php-sqlite3,php-pdo (オプション)php-mysql

ブラウザはChrome、Edgeなど。JavaScript対応していればOK

あたりまえですがDBとしてSQLite3かMariaDBは必要です。SQLite3自体はAsteriskのインストールにも必要なので、Asteriskがコンパイルできる環境なら問題はありません。

## インストール

### CRM自体

https://github.com/takao-t/simple-crm/tree/main/web

この下のファイル全てを適当なディレクトリにコピーします。/var/www/html/crm 等です。

Ubuntu等、一部のディストリビューションでは初期設定ではPHPが無効になっているものがありますので、PHPを有効にしてください。

データベースをSQLite3で使用する場合には、データベースのディレクトリを決めてください。例えば /var/lib/simple_crm/ 等にします。このディレクトリはWebからアクセスできない位置にしてください。ディレクトリを作成し、権限を適切に設定してください。通常は www-data:www-data です。

例
```
mkdir /var/lib/simple_crm
chown www-data:www-data /var/lib/simple_crm
```

config.phpを編集します。
```
<?php
/**
 * システム設定ファイル
 * データベースパス、機能フラグなど、インストール時に決定する値を定義する
 */

// --- データベース設定 ---
// CRMユーザー用データベースのパス
//define('USER_DB_PATH', __DIR__ . '/../db/crm_user_db.sqlite3');
define('USER_DB_PATH', '/var/lib/simple_crm/crm_user_db.sqlite3');
// CRM顧客用データベースのパス
//define('CRM_DB_PATH', __DIR__ . '/../db/crm_db.sqlite3');
define('CRM_DB_PATH', '/var/lib/simple_crm/crm_db.sqlite3');

// --- 機能フラグ ---
// CTIポップアップ機能の使用可否 (true: 有効 / false: 無効)
// インストール時にポップアップを使用しない場合は 'false' に設定
define('FEATURE_CTI_POPUP_ENABLED', true);
//define('FEATURE_CTI_POPUP_ENABLED', false);

// CTIタブローテーション設定
// 同時に開くCTIポップアップタブの最大数
define('MAX_CTI_TABS', 4);

//
// PBXにABSを使用する場合にはtrueを設定、使用しない場合にはfalse
//
define('USE_ABS', true);
```
SQLite3を使う場合にはデータベースのパスに注意してください。

ポップアップや、ABSとの連携機能は環境に応じて設定します。ポップアップの使用にはポップアップ通知用デーモンをインストールする必要があります(後で説明します)。ポップアップを使用しない、ABSと連携させない場合にはそれぞれの項目にfalseを設定してください。PBXはABSである必要はないのですが、ABSを使うとClick 2 Call (C2C)機能等が使えるようになります。

CRM自体のインストールはこれだけです。インストールと設定が終わったらアクセスすると、最初のユーザ登録画面になりますので、ユーザ登録を行います。この「最初の」ユーザは管理者になります。

なお、CTIタブローテショーン設定は、ポップアップの挙動に関係します。ポップアップするタブ数を制限しないと、無制限にタブが開いてしまうので、ここで設定した数のタブを開いたら、一番古いタブをポップアップ用に再利用します。4が設定されている場合には、最大で4タブが開き、ローテーションで使用されます。

### ABS連携

ABSと連携させて使用(Click 2 Call等)する場合には config.php のAMI関連設定を変更します。Asteriskの manager.conf に適切な設定がなされていることを確認の上、php/config.php を編集してください。添付のものは以下のようになっています。
```
//
// PBXにABSを使用する場合にはtrueを設定、使用しない場合にはfalse
//
define('USE_ABS', true);

// --- ABSログ設定 ---
// ABSの着信ログデータベースのパス (USE_ABS = true の場合のみ使用)
define('ABS_LOG_PATH', '/var/log/asterisk/abslog.sqlite3');

// --- AMI接続情報 ---
// ABS連携等でAMI接続が必要な場合以下を設定
define('AMI_HOST', 'localhost');
define('AMI_USER', 'abspadmin');
define('AMI_PASS', 'amipass1234');
define('AMI_PORT', '5038');
```
要するにAMIに接続できるホスト、ポート、ユーザ名とパスワードを設定します。

あわせて、ABS「が」簡単CRMのDB「を」参照し、電話機のCID名を表示させる機能(現バージョンのABSには組み込み済)を使うには、CID名参照用スクリプトをコピーしておく必要があります。

scrips/の下にある get_cidname_from_db.php を /var/lib/asterisk/scripts/ の下にコピーしておいてください。この機能を使うか使わないかはCRM側の設定ページで行えます。

### 郵便番号検索

郵便番号から住所検索を行うにはまず、日本郵便からCSVを入手します。

https://www.post.japanpost.jp/zipcode/dl/utf-readme.html

1行1レコードタイプの、utf_ken_all.csv を入手、展開しておいてください。

https://github.com/takao-t/simple-crm/tree/main/scripts

ここにある import-zip.php を編集し、ZipCodeDbDriver.php へのパスを正しく設定してください。

設定した上で php import-zip.php utf_ken_all.csv を実行すると郵便番号と住所がデータベースに登録されます。変更があった場合には再度この作業を行ってください。データベースの内容が更新されます。

### ポップアップ

ポップアップ処理用のデーモンを以下の README をよく読んでインストールしてください。

https://github.com/takao-t/simple-crm/tree/main/popup-notifier

ポップアップ処理のポート番号はポップアップ処理用デーモンの設定(popup-notifier.conf)と CRM の設定をあわせる必要がありますが、CRMの設定はWebUIのシステム設定から行えます。2種類のポート番号があるので注意してください。クライアント(Websocket)用がCRMとの連携用です。

当然ですが、ブラウザのポップアップを許可に設定してください。設定が正しいのにポップアップしない原因の第一はこれです。ポップアップ用デーモンとCRMが正しく通信しているかどうかはブラウザのコンソール(F12)で確認できます。コンソールメッセージで以下のように表示されていれば接続は正しく行われています。

<img width="427" height="359" alt="Simple-CRMシステム - Google Chrome 2025_12_03 3_38_58" src="https://github.com/user-attachments/assets/9e417dde-4abe-431a-a817-37b51c81f371" />

ポップアップを試すにはcurlでトリガーしてみてください。

```
curl -X POST "http://127.0.0.1:8989/api/trigger?phone=0312345678&exten=all&token=mytoken" -m 1
```

exten=all を指定すると全てのCRMが反応します。ポート番号とトークンは設定したものにあわせます。

ポップアップの連動は ABS の場合には、すでに処理が入っていますが、ABS以外で使う場合にはトリガーを自力で設定する必要があります。

## CRM設定

CRM自体の設定はあまりありません。

<img width="640" alt="キャプチャ - エクスプローラー 2025_12_03 3_45_37" src="https://github.com/user-attachments/assets/93b1b5ca-4912-4637-bc6a-6af65c676d34" />

管理者でログインすると「システム」設定が行えます。ABSとの連携機能を使っていないと設定項目はほとんど出ませんが、全設定項目は上の画面の通りです。トークン、ポートはポップアップデーモンの設定にあわせます。ポートのうちWebsocketポートがブラウザとの接続用です。トリガーポートはAsteriskが通知を送るために使用するポートなのですが、CRM側から設定することでABSがこのポートを使用して通知を行うため、CRM側に設定が設けられています。

ユーザ登録はCRMを使うユーザと、その内線を登録してください。内線番号の登録はポップアップ処理とClick 2 Call発信の際に使われます。

ABS連携の場合にはClick 2 Callで発信する際のダイヤルプレフィックスを設定しておいてください。ABS連携のClick 2 Callは『コールバック』式です。CRMのユーザ登録で設定した内線番号が呼び出されますので、これに応答すると外線に対して発信が行われます。

電話機に表示させるCIDnameをABSのAstDBのものを使うか、このCRMから取得するかを選べます。

## 使い方

使い方は特に難しいところはないと思います。『検索・編集』画面からデータの検索と更新が行えます。

<img width="640" alt="Simple-CRMシステム - Google Chrome 2025_12_03 3_56_08" src="https://github.com/user-attachments/assets/80ec097b-482c-40fc-aad0-d6651fecbd5c" />

検索は'*'の付いている項目が検索対象となる項目です。ただし、検索機能はちょっと変わった実装をしています。検索キーワードが「ひとつ」だけの場合には、「どこに入れても」かまわないようになっています。例えば電話番号のところに名前の読みを入れても検索されます。ふたつ以上の場合にはこのシート通りの検索が行えます。検索結果が複数ある場合には画面下方に候補が表示されます。

なお「電話番号」はキー値となっており、電話番号はユニークである必要があります。ポップアップ処理のためにも必要なためキーとして設定してあります。複数の電話番号を使い分けたい場合には「携帯」「FAX」などの項目を利用してください。このフォームのカスタマイズはそれほど難しくないと思います。

一覧表示は以下のようになります。

<img width="800" alt="キャプチャ - エクスプローラー 2025_12_03 4_03_05" src="https://github.com/user-attachments/assets/e49ea9b9-43ec-4583-a968-bb537a5a7e86" />

(注:表示されているデータはすべてダミーデータです。存在しません。)

一覧表示ではデータの一覧を見ることができます。各タブは名前の「読み」で分類されます。

## SSL使用時の注意点

SSLを使用する場合にはapache等を適切に設定し、CRMが正しくhttpsで通信できるようにするだけでなく、ポップアップ(使用しているなら)にも適用する必要があります。popup-notifier.confにapacheに設定したのと同じ証明書を設定する必要があります。ポップアップ処理のJavaScriptがwsかwssを利用するかはCRMの接続がhttpかhttpsかを自動判別して切り替えるようになっています。

## DBにMariaDBを使用する場合

DBにMariaDBを使用する場合、php/conrig_maria.php を編集します。

MariaDBを使用する場合にはDB_TYPEをmariadbにします(配布時にはコメントアウトされています)。

```
<?php
//define('DB_TYPE', 'mariadb');
define('CRM_DB_HOST', 'localhost');
define('CRM_DB_NAME', 'crm_db');
define('CRM_DB_USER', 'astmaria');
define('CRM_DB_PASS', 'astpass');
```

移行スクリプト等は用意していないので注意してください(エクスポート/インポートは使えます。後述)。DBを切り替えるとユーザ登録や設定もMariaDBを使用するようになります。使う前にデータベースの作成(上の例なら crm_db)とGRANTを行っておいてください。テーブルはDBのドライバが自動で作成します。

途中からデータベースを切り替えたい場合には、移行スクリプト等は用意していませんので、切り替える前に一旦、エクスポートでCSVとして出力し、切り替えた後にCSVインポートを行ってください。ただし、ユーザ登録等は移行できないので再度、登録しなおしてください。

# ブラウザフォン(WebPhone)

CRM組み込みのブラウザフォンを使いたい場合には、GoAstGateway(GAG)を正しくインストールしデーモン化しておいてください。加えてABS側でWebsocket内線を設定してください。

conifig.php で以下の個所を設定します。
```
// CRM組み込みブラウザフォン設定
//  注意:組み込みブラウザフォンを使うにはGAGが必要
// ブラウザフォン(左メニュー下)表示設定
define('FEATURE_WEBPHONE_ENABLED', true);
// JWT認証用のシークレット(GAGの設定とあわせる)
define('JWT_SECRET', "CHANGE_THIS_TO_A_VERY_LONG_RANDOM_STRING");
// GAG接続ポート
define('WEBPHONE_WS_PORT', '8766');
// GAG接続エンドポイント
define('WEBPHONE_WS_PATH', '/phone');
```
JWT認証のシークレット(鍵)はGAGに設定したものにあわせて設定します。なお、config.phpのブラウザフォンの使用可否(FEATURE_WEBPHONE_ENABLED)はグローバル設定です。この設定を true にした上で、各ユーザ毎に使用可否を設定してください。ブラウザフォンを使わず、ハードフォンを使うユーザではブラウザフォンの表示は「邪魔」になるので表示させません。

