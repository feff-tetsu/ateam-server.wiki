# API仕様について
## 基本部分
ユーザーはログインするとアクセストークンが発行されます。  
ex.`"access_token": "1:VsJUbyYQiwn-LcR1Hma2"`  
これをAPIのヘッダーにつけることによって他のAPIを叩くことができるようになります
API Header
```
Authorization: user_id:hogehoge
Content-Type: application/json
```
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
### ログイン
送信
```
POST /login?email=hogehoge&password=my_password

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
### ユーザー情報の取得
送信
```
GET /users/:id
```
レスポンス
```
{
    "id": 1,
    "email": "test@test",
    "created_at": "2017-10-22T02:20:33.265Z",
    "updated_at": "2017-10-22T06:20:21.609Z"
}
```
ユーザーのプロパティについては適宜増やします
    
  
とりあえずユーザー周りはこんなところで良いのでは

