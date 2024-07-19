### Zennの記事

https://zenn.dev/norihashimo/articles/a72829faf4a0f1

### 記事とuserの紐付け
```
# Railsコンソールを開いた状態で実行
user = User.find(1)

# 新しい記事を作成
article = Article.new
article.title = 'Rails Tutorial'
article.content = 'This is a test article for Rails.'
article.user_id = user.id
article.save

# ユーザーの全記事を取得
user.articles

# 記事を削除
article.destroy
```
