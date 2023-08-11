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
*note : chạy hàm lần 1 sẽ thêm favorite, chạy lần 2 truyền vào productId giống lần 1 sẽ xóa productId khỏi favorite