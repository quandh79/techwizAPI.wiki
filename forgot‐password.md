#  **API dùng để lấy otp reset mat khau (dành cho user)**
### Url:  /forgot-password
### Parameters:
* email: string | required | validator : isEmail
### Success response : Status: 200
{
    "resetToken": 868929,
    "status": "success",
    "message": "Mã token đã được gửi đến email của bạn"
}
### Error : Status: 422
{
    "status": "error"
}