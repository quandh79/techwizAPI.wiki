# API dùng để đăng nhập vào ứng dụng (dành cho user)
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /login
### Request:
* email: string | required | min: 6
* password: string | required | min: 6

### Success response : Status: 200


### Error : Status: 422
{
    "status": "error"
}

### Note

