#  **API dùng để xem profile của user (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /userProfile/getUserProfile
## ## request: BearerToken: token
### Success response : Status: 200

   {
    "userProfile": {
        "_id": "64d5b04139ad426756e00e18",
        "name": "quan1234",
        "birthday": "1990-08-09T00:00:00.000Z",
        "address": "han noi",
        "city": "ha noinnn",
        "country": "viet nam",
        "userId": "64d5b04139ad426756e00e16",
        "__v": 0
    },
    "services": []
}

### Error : Status: 422
{
    "status": "error"
}