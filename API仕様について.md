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

  
## 現在実装されているAPI
```
                    login POST   /login(.:format)                                            
            ポイントを増やす PUT    /users/:user_id/get_point(.:format)                         
   レンタルしている商品を見る POST   /users/:user_id/rental(.:format)                            
            お気に入りを見る GET    /users/:user_id/favorites(.:format)                         
            自分のカゴを見る GET    /users/:user_id/carts(.:format)                             
　　　　　　　お気に入りに追加 POST   /users/:user_id/baggages/:baggage_id/add_favorite(.:format) 
　　　     お気に入りから削除 POST   /users/:user_id/baggages/:baggage_id/remove_favorite
                 カゴに追加 POST   /users/:user_id/baggages/:baggage_id/add_cart(.:format)
               かごから削除 POST   /users/:user_id/baggages/:baggage_id/remove_cart    
       自分の預けた商品を見る GET    /users/:user_id/baggages(.:format)                          
                          POST   /users/:user_id/baggages(.:format)                          
       自分の預けた商品の詳細 GET    /users/:user_id/baggages/:id(.:format)                      
                          PATCH  /users/:user_id/baggages/:id(.:format)                      
                          PUT    /users/:user_id/baggages/:id(.:format)                      
                          DELETE /users/:user_id/baggages/:id(.:format)                      
                    users GET    /users(.:format)                                            
                          POST   /users(.:format)                                            
                     user GET    /users/:id(.:format)                                        
                 baggages GET    /baggages(.:format)                                         
                          POST   /baggages(.:format)                                         
                  baggage GET    /baggages/:id(.:format)                                     
                          PATCH  /baggages/:id(.:format)                                     
                          PUT    /baggages/:id(.:format)                                     
                          DELETE /baggages/:id(.:format)                                     
                   search GET    /search(.:format)                                           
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
    "points": 1000,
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
    "points": 10000,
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
    "updated_at": "2017-10-22T06:20:21.609Z",
    "points": 100003200
}
```
ユーザーのプロパティについては適宜増やします
    
  
とりあえずユーザー周りはこんなところで良いのでは

## Baggage 商品（服）周り
### 自分の服の登録
送信
```
PUT /baggages
{
    "baggage":
        {
	    "name": "test1",
	    "user_id": "1"
	}
}
```
レスポンス
```
{
    "id": 1,
    "name": "test1"
}
```
### 服の情報をみる
送信
```
GET /baggages/(:id)
```
レスポンス  
idあり
```
{
    "id": 1,
    "name": "test1",
    "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
    "rental_enabled": true
}
```
idなし
```

[
    {
        "id": 1,
        "name": "test1",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 2,
        "name": "test2",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 3,
        "name": "test3",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 4,
        "name": "test4",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    }
]
```
### 服を探す
送信
```
GET /search?size=hoge&genre=foo&sex=bar
```
レスポンス
```
[
    {
        "id": 1,
        "name": "test1",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 2,
        "name": "test2",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 3,
        "name": "test3",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 4,
        "name": "test4",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    }
]
```
### 自分の預けている服をみる
```
GET /users/:user_id/baggages
```
レスポンス
```
[
    {
        "id": 1,
        "name": "test1",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 2,
        "name": "test2",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 3,
        "name": "test3",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    },
    {
        "id": 4,
        "name": "test4",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true
    }
]
```
### 服をカートに入れる
送信
```
POST /users/:user_id/baggages/:baggage_id/add_cart
```
レスポンス
```
[
    {
        "id": 7,
        "name": "test2-1",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true,
        "points": 500,
        "sex": "men",
        "size": "s",
        "genre": null
    }
]
```
ちなみに、すでにお気に入りに追加されている奴を追加すると200が返るけどレスポンスは変わりません
### カートに入れた服をレンタルする
```
POST /users/:user_id/rental

↑これは結構ハードルが高くて,  
(カートの中にBaggageが１個以上入っている) and 
(その中にレンタル中のものがない(全てのbaggageについてrental_enabled: true)) and 
(User.points > カート中のBaggage.pointsの合計)
の時のみ200が返り、それ以外は500

考えとしてはポイントの合計が足りない時だけエラーハンドリングして、課金ページに飛ばすのが良い気がしている
```
レスポンス
```
[
    {
        "id": 1,
        "name": "test1",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": false
    },
    {
        "id": 2,
        "name": "test2",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": false
    },
    {
        "id": 3,
        "name": "test3",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": false
    },
    {
        "id": 4,
        "name": "test4",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": false
    }
]
```
### 服をお気に入りに追加
送信
```
POST /users/:user_id/baggages/:baggage_id/add_favorite
```
レスポンス
```
[
    {
        "id": 7,
        "name": "test2-1",
        "photo_url": "https://s3-ap-northeast-1.amazonaws.com/ateam-demoapp/22318900039_d7233ca6d1_q.jpg",
        "rental_enabled": true,
        "points": 500,
        "sex": "men",
        "size": "s",
        "genre": null
    }
]
```
ちなみに、すでにお気に入りに追加されている奴を追加すると200が返るけどレスポンスは変わりません