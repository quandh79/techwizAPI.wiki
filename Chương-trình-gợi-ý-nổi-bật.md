#  **API dùng để lấy danh sách chương trình nổi bật(dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /provider/get

### Success response : Status: 200

   {
   {
    {
        "_id": "64d4c8484687c8bcda4f0843",
        "name": "HBO",
        "description": "okokok",
        "isActive": true,
        "thumbnail": "okhhhh",
        "packages": [
            "[1,2,3}"
        ],
        "__v": 0
    },
    {
        "_id": "64d4cc107d9be7a02d25ea1c",
        "name": "VTV",
        "description": "okokok",
        "isActive": true,
        "thumbnail": "okhhhh",
        "packages": [
            "[1,2,3}"
        ],
        "__v": 0
    },
    {
        "_id": "64d5b304682758d10c8259e8",
        "name": "VTC37",
        "description": "okokok",
        "isActive": true,
        "thumbnail": null,
        "packages": [
            "[{quan},{mui}]"
        ],
        "__v": 0
    },
    {
        "_id": "64d5b307682758d10c8259ec",
        "name": "VTC37",
        "description": "okokok",
        "isActive": true,
        "thumbnail": null,
        "packages": [
            "[{quan},{mui}]"
        ],
        "__v": 0
    },
    {
        "_id": "64d5b340682758d10c8259ef",
        "name": "VTC37",
        "description": "okokok",
        "isActive": true,
        "thumbnail": null,
        "packages": [
            "quan,mui"
        ],
        "__v": 0
    },
    {
        "_id": "64d5b365682758d10c8259f2",
        "name": "VTC37",
        "description": "okokok",
        "isActive": true,
        "thumbnail": null,
        "packages": [
            "{quan:1},{mui:2}"
        ],
        "__v": 0
    }
]
    
}

### Error : Status: 422
{
    "status": "error"
}