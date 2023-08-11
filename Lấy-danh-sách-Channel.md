#  **API dùng để lấy danh sách Channel(dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /channel/get
## ###  Request:


### Success response : Status: 201

   {
   {
        "_id": "64d5bc8486c20833565815e4",
        "name": "HBO1",
        "description": "phim bom tan",
        "providers": [
            "TV"
        ],
        "category": "phim",
        "__v": 0
    },
    {
        "_id": "64d5bce68fa027924c933c15",
        "name": "VTC",
        "description": "phim bom tan",
        "providers": [
            "TV"
        ],
        "category": "phim",
        "__v": 0
    }
    
}

### Error : Status: 422
{
    "status": "error"
}