# PHP Web/API framework "Phate"
〜C-Extention版〜

## "Phate" as "PHP http application thin engine"

<font color="BlueViolet">※注　まだDebugとAgingがやりきれていませんのでalpha版です</font>

Webフレームワーク"[Phate](https://github.com/Tsuchiy/Phate)"の実行部を[Zephir](https://zephir-lang.com/)に移植し、PHPのC-extention化できるようにしました。
Zephirの本家フレームワーク[Phalcon](https://phalconphp.com/ja/)より機能はシンプルになっています

Phateは設定ファイル・ディレクトリ構造・ファイル名などにコード実行のための幾つかのシンプルなルールがありますが、
それを除けばあなたのアプリケーションと非常に疎結合で利用することが出来ます。

また、コードジェネレータ機能をpharファイルにまとめました。
それほど多機能というわけではありませんが、幾つかの場面で貴方の煩わしさを解消してくれると信じています。


- インストール
  - 動作要件
  - C-extension
  - phar
- チュートリアル
  - プロジェクト作成
  - nginxの設定
  - Hello World!
  - PHPUnitテスト
  - データベース連携
- コンポーネント
