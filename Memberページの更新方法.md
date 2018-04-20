## 管理画面へログイン
Code For YokohamaのウェブサイトはDBを使用しないCMS [GRAV](https://getgrav.org/) で動作しています。  
別途提供されたURL,ID,パスワードで管理画面へログインしてください。

## ページ一覧から対象ページを選択
"Pages"をクリックして、画面右に表示されるページリストから"Members"を展開します。編集したいユーザーをクリックしてください。

## エディタからメタデータと紹介文を入力
画面上側のメタデータリストに
```
metadata:
    position: 'Information Architect'
    twitter_url: 'https://twitter.com/iwao'
    facebook_url: 'https://www.facebook.com/iwao111'
    github_url: 'https://github.com/iwao'
```
の形式でposition(肩書), twitter_url(TwitterアカウントのURL), facebook_url(FacebookアカウントのURL), github_url(GithubアカウントのURL)を入力します。どれも任意です。  
  
画面下側にはMarkDownで自由に記述できます。記法は、[MARKDOWN SYNTAX](https://learn.getgrav.org/content/markdown) を参照ください。記法を気にせずテキストを書き流すだけでも問題ありません。

## 保存
画面右上の"Save"ボタンで保存し、ウェブサイトのMembersメニューから自身のアイコンをクリックすると表示が確認できます。

