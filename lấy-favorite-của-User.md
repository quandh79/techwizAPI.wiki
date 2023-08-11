#  **API dùng để lấy danh sách  favorite  (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /favorite/create
### ## request: 
        
        BearerToken: token
### Success response : Status: 200

   {
    "data": {
        "_id": "64d603e17a5b1317da4426de",
        "userId": "64d5f9e705e673c55f58b567",
        "productId": [
            "64d5d8a08592d875fad24eb3"
        ],
        "__v": 4
    }
}
    

### Error : Status: 422
{
    "status": "error"
}
