# 簡単CRM
CRM欲しいですよね、CRM。ちょっとしたPBXシステムでもCRMが付いていると便利になるはずです。

簡単CRMというネーミングはアレなのですが、まあごくごく単純なCRMです。名刺にメモが書ける程度のCRMです。そんなもんCRMと呼ぶほどじゃないだろうってのは、その通りです。

<img width="690"  alt="Simple-CRMシステム - Google Chrome 2025_12_02 10_28_44" src="https://github.com/user-attachments/assets/8f89905f-a1c1-4852-be64-a911b80582c1" />

## 機能など

・電話+社名+住所とメモ記録程度

・CSV形式でのエクスポートとインポート

・ABSあるいは他のPBX(Asteriskベース)と組み合わせることで着信ポップアップ(ポップアップ処理用デーモンも添付)

・ダークモードとライトモード(ABSと統一デザイン)

・CRMのデータベースとしてSQLite3とMariaDB(MySQL)をサポート

・日本郵便のデータを取り込むことで郵便番号から住所検索

## 必要な環境
Webサーバ(Apache2),PHP,php-mbstring,php-sqlite3,php-pdo,php-mysql

ブラウザはChrome、Edgeなど。JavaScript対応していればOK