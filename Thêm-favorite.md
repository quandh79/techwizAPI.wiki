#  **API dùng để thêm  favorite (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /favorite/create
### ## request: 
        data: productId
        BearerToken: token
### Success response : Status: 200

   {
    "message": "Success"
}
    

### Error : Status: 422
{
    "status": "error"
}
