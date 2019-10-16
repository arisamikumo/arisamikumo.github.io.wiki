# 「プラグインファイルの構造を知ろう」
## DocumentRootディレクトリの中身
### DocumentRootディレクトリとは

そもそもサーバーにはWordPress関係のファイルが格納されている「DocumentRoot」というフォルダがあります。
(フォルダは以下、ディレクトリと言い換えます)
<img width="500" alt="img" src="https://goodizer.jp/wp-content/uploads/2018/11/wordpress-plugin-develop.jpg">

### DocumentRootの中身
画像を見ていただけばわかりますが、DocumentRootディレクトリ内には多くのファイルやディレクトリが格納されています。

wp-contentsディレクトリの中にプラグインに関するディレクトリが格納されています。　　


## wp-contentsの中身
### wp-contentsディレクトリとは
DocumentRootディレクトリの中のwp-contentsの中身を見てみましょう。

テーマに関する「themes」ディレクトリや、画像を保管しておく「uploads」ディレクトリがあります。wp-contentsは主にこのようなコンテンツを管理しています。

### wp-contentsの中身
wp-contentsの中身は主に以下のファイル・ディレクトリで構成されています。

* plugins
* themes
* uploads
* ...

もうおわかりかもしれませんが、この**plugins**ディレクトリ内にプラグインが格納されています。

プラグインを管理画面からインストールする際、インストールボタンを押しますよね。　　

<img width="500" alt="plugin" src="https://goodizer.jp/wp-content/uploads/2018/11/wordpress-plugin-develop8.jpg">  

インストールボタンが押されると、WordPressが動いてこの「**plugins**」ディレクトリの中に、プラグインに関するファイルをダウンロードして格納しているイメージです。

<img width="500" alt="plugin" src="https://goodizer.jp/wp-content/uploads/2018/11/wordpress-plugin-develop14.jpg">    

## pluginsディレクトリの中身
### pluginsディレクトリとは
前述の通り、WordPressのプラグインに関するファイルやディレクトリが格納されているディレクトリです。

それではさらにpluginsディレクトリの中身を見ていきましょう。  

<img width="500" alt="plugin" src="https://goodizer.jp/wp-content/uploads/2018/11/wordpress-plugin-develop10.jpg"> 

### pluginsの中身
pluginsディレクトリには基本的に**ディレクトリ**が格納されています。

pluginsディレクトリ内にあるディレクトリはそれぞれ、各プラグインのモジュール(**phpファイル**(拡張子が.php))がまとまったディレクトリです。  

<img width="500" alt="plugin" src="https://goodizer.jp/wp-content/uploads/2018/11/wordpress-plugin-develop11.jpg">  

つまり、プラグインを自作していく場合、このpluginsディレクトリの中に、**自作phpファイルをまとめたディレクトリ**を格納することで、WordPressの管理画面からプラグインを確認することができるようになります。  

<img width="500" alt="plugin" src="https://goodizer.jp/wp-content/uploads/2018/11/wordpress-plugin-develop13.jpg">　　

## まとめ
### プラグインファイルの構造まとめ
サーバーが管理しているプラグイン関連のファイルが、どのようにサーバーに格納されているか、イメージできましたでしょうか。

今回の内容をまとめます。
* 「**DocumentRoot**」にはWordPress関係のファイルが格納されている
* 「**DocumentRoot**」ディレクトリ内には「**wp-contents**」ディレクトリがある
* 「**wp-contents**」ディレクトリ内には「**plugins**」ディレクトリがある
* 「**plugins**」ディレクトリ内にプラグインに関するファイルやディレクトリが格納されている
* 「**plugins**」ディレクトリ直下には各プラグインのディレクトリがあり、さらにその中にモジュール(phpファイル(拡張子が.php))がまとめられている。
 






