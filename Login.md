# API dùng để đăng nhập vào ứng dụng (dành cho user)
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /login
### Parameters:
* username: string | required | min: 6
* password: string | required | min: 6

### Success response : Status: 200


### Error : Status: 422
{
    "status": "error"
}

### Note
#  **API dùng để lấy otp đăng ký ứng dụng (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /sent-otp
### Parameters:
* email: string | required | validator : isEmail
### Success response : Status: 200
{
otp: otp
}
### Error : Status: 422
{
    "status": "error"
}

#  **API dùng để đăng ký ứng dụng (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /signup
### Parameters:
* userName: string | required | : minLength:6
* password: string | required | : minLength:6
* passwordConfirm: string | required | : minLength:6
* name: string | required | : minLength:6
*  email: string | required | : validator: isEmail
* address: string | required | minLength:6
* city: string | required | minLength:6
* country: string | required | minLength:6
* zipcode: string | required | minLength:6


### Success response : Status: 201
{
status: "success",
      token,
      data: {
        user:user
      },
}
### Error : Status: 422
{
    "status": "error"
}
