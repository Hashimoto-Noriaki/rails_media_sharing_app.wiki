webpacker.ymlファイルが見つからないため、webpackerのインストールが途中で失敗しているようです。以下の手順で問題を解決してみましょう。

手順
Gemfileの修正
Gemfileにwebpackerの依存関係が追加されていることを確認します：

ruby
コードをコピーする
gem 'webpacker', '~> 5.4'
依存関係のインストール
以下のコマンドを実行して依存関係をインストールします：

bash
コードをコピーする
bundle install
Webpackerのインストール
webpackerのインストールを実行します：

bash
コードをコピーする
rails webpacker:install
これでもうまくいかない場合は、以下の方法でWebpackerのインストールを手動で試してみましょう。