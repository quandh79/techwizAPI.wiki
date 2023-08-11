#  **API dùng để lấy danh sách dịch vụ của nhà cung cấp(dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /provider/get-service/
## ###  Params : name


### Success response : Status: 200

   {
   {
    "packages": [
        "{quan:1}"
    ]
}
    
}

### Error : Status: 422
{
    "status": "error"
}