# API dùng để đăng nhập vào ứng dụng (dành cho user)
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /signup
### Parameters:
* email: string | required | : minLength:6
* password: string | required | : minLength:6
* passwordConfirm: string | required | : minLength:6
* name: string | required | : minLength:6
* birthday: date
* address: string | required | minLength:6
* city: string | required | minLength:6
* country: string | required | minLength:6


### Success response : Status: 200

"status": "success",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY0ZDRiYzA1ZTM1NTE0ZmJhNmQ3NTg2MCIsImlhdCI6MTY5MTY2MzM2NSwiZXhwIjoxNjk0MjU1MzY1fQ._88pxssIopQzJWOahodEM8CIY0o9A7OuHLfL-is3cE0",
    "data": {
        "user": {
            "email": "quandhte@gmail.com",
            "isActive": true,
            "_id": "64d4bc05e35514fba6d75860",
            "__v": 0
        },
        "up": {
            "name": "quan1234",
            "birthday": "2023-08-09T17:00:00.000Z",
            "address": "han noi",
            "city": "ha noinnn",
            "country": "viet nam",
            "userId": "64d4bc05e35514fba6d75860",
            "_id": "64d4bc05e35514fba6d75862",
            "__v": 0
        }
    }
}
### Error : Status: 422
{
    "status": "error"
}

### Note