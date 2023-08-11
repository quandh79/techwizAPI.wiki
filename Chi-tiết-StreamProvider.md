#  **API dùng để xem chi tiết provider(dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  provider/getById/
## ###  request: providerId


### Success response : Status: 200

  "data": {
        "isActive": true,
        "_id": "64d5d45641b2a71a66eb3989",
        "description": "live online",
        "isAction": true,
        "name": "Live",
        "packages": [
            "benwb"
        ],
        "thumbnail": "/uploads/streamprovider/anhLive.png"
    }
}

### Error : Status: 422
{
    "status": "error"
}