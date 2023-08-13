#  **API dùng để lấy Provider cung cấp phim (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /product/getProductProvider
### ## Request:
       productId
### Success response : Status: 200

   {
    "data": {#  **API dùng để lấy Provider cung cấp phim (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /product/getProductProvider
### ## Request:
       productId
### Success response : Status: 200

   {
    "data": {
        "product": {
            "_id": "64d5d8a08592d875fad24eb4",
            "name": "phim1",
            "description": "phim bom tan",
            "providers": [
                {
                    "id": "64d4c7f09ef9f5dc7191b3af",
                    "service": "ba"
                }
            ],
            "category": "phim",
            "__v": 0
        },
        "provider": {
            "_id": "64d4c7f09ef9f5dc7191b3af",
            "name": "Netflix",
            "description": "Chương trình truyền hình, phim không giới hạn và nhiều nội dung khác",
            "isActive": true,
            "thumbnail": "okhhhh",
            "packages": [
                {
                    "code": "ba",
                    "name": "basic",
                    "price": 300,
                    "depcription": "goi co ban",
                    "resolution": "420fullhd",
                    "equipment": [
                        "dien thoai"
                    ],
                    "numberOfEquipment": 1
                }
            ],
            "__v": 0
        }
    }
}

### Error : Status: 422
{
    "status": "error"
}
        "product": {
            "_id": "64d5d8a08592d875fad24eb4",
            "name": "phim1",
            "description": "phim bom tan",
            "providers": [
                {
                    "id": "64d4c7f09ef9f5dc7191b3af",
                    "service": "ba"
                }
            ],
            "category": "phim",
            "__v": 0
        },
        "provider": {
            "_id": "64d4c7f09ef9f5dc7191b3af",
            "name": "Netflix",
            "description": "Chương trình truyền hình, phim không giới hạn và nhiều nội dung khác",
            "isActive": true,
            "thumbnail": "okhhhh",
            "packages": [
                {
                    "code": "ba",
                    "name": "basic",
                    "price": 300,
                    "depcription": "goi co ban",
                    "resolution": "420fullhd",
                    "equipment": [
                        "dien thoai"
                    ],
                    "numberOfEquipment": 1
                }
            ],
            "__v": 0
        }
    }
}

### Error : Status: 422
{
    "status": "error"
}