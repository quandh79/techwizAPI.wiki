#  **API dùng để lấy danh sach phim (dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /product/get?page=1&limit=1

### Success response : Status: 200

   [
    {
        "_id": "64d5d8a08592d875fad24eb4",
        "name": "Spider-Man: Space Travel Spider",
        "description": "Spider-Man: Across the Spider-Verse (2023) Miles Morales reappears in the sequel to the Oscar-winning animated blockbuster - Spider-Man: Across the Spider-Verse. After meeting Gwen Stacy again, the friendly Spider-Man from Brooklyn must travel through the multiverse and meet a group of Spider-Man responsible for protecting parallel worlds.",
        "providers": [
            {
                "id": "64d6f0ac04ca1d55a0fef5c0",
                "service": "ba"
            }
        ],
        "category": "movie",
        "__v": 0,
        "thumbnail": "/uploads/streamprovider/po1.jpg",
        "actor": "QuanKun"
    }
]

### Error : Status: 500
{
    "status": "error"
}