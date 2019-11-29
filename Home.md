# gitの説明
windows -> ネットからインストール  
linux -> デフォルトで入ってるはず  
　　　　　入ってなければaptで落とす  
mac -> 上のどれかかbrewとか(詳しくないです)  

https://git-scm.com/book/ja/v2/Git-のカスタマイズ-Git-の設定  
```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

## 注意
masterにコミットしないで

## コマンド
これだけは絶対覚えてほしい

### あげるとき
```
$ git add .
$ git commit -m "コミットメッセージ(編集の説明)"
$ git push origin ${ブランチ名}
```
### 落とす時
```
$ git pull
```