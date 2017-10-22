# API仕様について
## 基本部分
ユーザーはログインするとアクセストークンが発行されます。ex.`"access_token": "1:VsJUbyYQiwn-LcR1Hma2"`  
これをAPIのヘッダーにつけることによって他のAPIを叩くことができるようになります
## User
### ユーザー登録
送信
```
POST /users  
{ 
    "user": {  
                "email": "hoge@hoge",
                "password": "hogehoge"
            }
}
```
レスポンス
```
{
    "email": "test@test",
    "token_type": "Bearer",
    "user_id": 1,
    "access_token": "1:VsJUbyYQiwn-LcR1Hma2"
}
```


