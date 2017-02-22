## Rouge API interface

以下 APPID / APPSECRET 僅供參考，Basic Authorization 值為 \[APPID\]:\[APPSECRET\] 轉為 Buffer 後的 Base64 字串

APPID: AdeEXU7u

APPSECRET: 3rzyWInw72pLVrDPDsUaQYUs



### 註冊 Rouge 帳號

POST [https://api.rougevideo.com/register?from=ikuuu](https://api.rougevideo.com/register?from=ikuuu)

HEADER

```
Content-Type: application/json
```

BODY

```
{
    "email": "test@rougevideo.com",
    "password": "asdf1234"
}
```

RESPONSE

```
{
    "result": 1,
    "message": "",
    "data": {
        "uid": "58abf83fcc3d459442f1f521",
        "token": "cuI9x2fWoibRkJfNRllA6QID483619e6",
        "ctime": 1487665215580,
        "lifetime": 86400000,
        "destroytime": 2592000000,
        "expire": 1487751615580,
        "destroy": 1490257215580,
        "password": "qso2FH3I"
    },
    "cost": 894
}
```

ERROR RESPONSE

```
{
    "result": 0,
    "errorcode": "19102",
    "message": "無效的註冊資料"
}
```



### 贈與 Rouge 獎勵點數

POST [https://api.rougevideo.com/ikuuu/reward](https://api.rougevideo.com/ikuuu/reward)

HEADER

```
Content-Type: application/json
Authorization: Basic enBUYU5McDA1RGozaGdweDhOdGNxeFpTRGxiWDczTk0
```

BODY

```
{
    "uid": "58abf83fcc3d459442f1f521",
    "value": 1570,
    "detail": {
        "event": "watchcm",
        "time": 94200000    // mili second
    }
}
```

RESPONSE

```
{
    "result": 1,
    "message": "",
    "data": {}
}
```

ERROR RESPONSE

```
{
    "result": 0
    "errorcode": "10201",
    "message": "認證失敗"
}

{
    "result": 0
    "errorcode": "10301",
    "message": "獎勵資訊異常 - 資料不足"
}

{
    "result": 0
    "errorcode": "10302",
    "message": "獎勵資訊異常 - 規則不符"
}

{
    "result": 0
    "errorcode": "10303",
    "message": "獎勵資訊異常 - 超過額度上限"
}
```



## ikuuu API interface

API 實際路徑與 errorcode 由 ikuuu 另行制定

以下 APPID / APPSECRET 僅供參考，Basic Authorization 值為 \[APPID\]:\[APPSECRET\] 轉為 Buffer 後的 Base64 字串

APPID: 4XNr0I4o

APPSECRET: KVvkDZ5OAwXOAgBkqvYVzmbo



### 取得 ikuuu 特定時間點後新增或修改的節目清單

GET /programlist?updateafter=1487674100000

HEADER

```
(empty) 
```

BODY

```
(empty)
```

RESPONSE

```
[{
    "id": "589d6e4b057a855f59e7406a",
    "title": "黃昏之戀",
    "description": "餘命所剩無幾的省吾與看護女之間的糾葛。透過紙相撲，兩人心靈終於能夠溝通",
    "banner": "//api.rougevideo.com/content/hero001",
    "cover": "//api.rougevideo.com/content/type001",
    "thumbnail": ['//ikuuu.com/content/thumbnail001', '//ikuuu.com/content/thumbnail002', '//ikuuu.com/content/thumbnail003'],
    "stream": "//ikuuu.com/589d6e4b057a855f59e7406a/preview/master.m3u8",
    "duration": 1800000,
    "preview": {"duration": 60000, stream: "//ikuuu.com/589d6e4b057a855f59e7406a/preview/master.m3u8"},
    "director": ["三木克彥"],
    "actor": ["三上優雅", "三下智久"],
    "category": ["劇情", "護士"],
    "update": 1487674544869
},{
    "id": "589d6e4b057a855f59e7406b",
    "title": "愛人的時候與被愛的時候",
    "description": "佑子是平凡的上班族，但是她卻擁有誰都不知道的另一種面目。",
    "banner": "//api.rougevideo.com/content/hero001",
    "cover": "//api.rougevideo.com/content/type001",
    "thumbnail": ['//ikuuu.com/content/thumbnail001', '//ikuuu.com/content/thumbnail002', '//ikuuu.com/content/thumbnail003'],
    "stream": "//ikuuu.com/589d6e4b057a855f59e7406a/preview/master.m3u8",
    "duration": 1800000,
    "preview": {"duration": 60000, stream: "//ikuuu.com/589d6e4b057a855f59e7406a/preview/master.m3u8"},
    "director": ["三木克彥"],
    "actor": ["愛川香織", "加藤清正"],
    "category": ["OL"],
    "update": 1487674544869
}
]

id: 影片識別碼
title: 片名
description: 影片簡介
banner: 全版橫幅圖片（畫面解析度較高，構圖細緻，盡可能無文字）
cover: 影片封面（構圖細緻，盡可能無文字）
thumbnail: 影片截圖
stream: 影片位置
duration: 影片長度
preview: {stream: 預覽影片路徑, duration: 預覽長度}
director: [導演一, 導演二...]
actor: [演員一, 演員二...]
category: [分類一, 分類二...]
```

ERROR RESPONSE

```
{
    "result": 0,
    "errorcode": "00000",
    "message": "未知的錯誤"
}
```



### 取得 ikuuu 暫時性授權代碼

get /accesstoken

HEADER

```
Authorization: Basic NFhOcjBJNG86S1Z2a0RaNU9Bd1hPQWdCa3F2WVZ6bWJv
```

BODY

```
(empty)
```

RESPONSE

```
{
    "result": 1,
    "data": {
        "token": "W3wqBrM9WyETfwmBAQ2PpBKJolt1V8vz",
        "expire": 1487733000000
    }
}
```

ERROR RESPONSE

```
{
    "result": 0,
    "errorcode": "00000",
    "message": "未知的錯誤"
}
```



### 讀取 ikuuu 影片

憑 accesstoken 使用記錄即可統計 Rouge 影片租用數量

get /path/to/ikuuu/video/stream?accesstoken=W3wqBrM9WyETfwmBAQ2PpBKJolt1V8vz

HEADER

```
(empty)
```

BODY

```
(empty)
```

RESPONSE

```
(FILE STREAM)
```

ERROR RESPONSE

```
(404 ERROR)
```



