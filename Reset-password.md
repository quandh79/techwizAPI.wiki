#  **API dùng để lấy otp reset mat khau (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /reser-password
### Parameters:
* token: otp
* passWord: string | required | 
* confirmPassword: string | required | 
### Success response : Status: 200

   {
    "success": true,
    "message": "Đặt lại mật khẩu thành công"
}

### Error : Status: 422
{
    "status": "error"
}