#  **API dùng để lấy otp đăng ký ứng dụng (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /sent-otp
### Parameters:
* email: string | required | validator : isEmail
### Success response : Status: 200
{
otp: 159632
}
### Error : Status: 422
{
    "status": "error"
}