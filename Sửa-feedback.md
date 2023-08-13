#  **API dùng để sửa feedback(dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /feedback/update
### ## request: 
        content : truyền Body
        BearerToken: token
### Success response : Status: 200

   {
    "message": "Success"
}
    

### Error : Status: 422
{
    "status": "error"
}
*note : 