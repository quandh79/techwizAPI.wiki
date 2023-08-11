#  **API dùng để xem danh sách chương trình nổi bật(dành cho user)**
## BaseUrl: https://appserviceccc.azurewebsites.net/api
### Url:  /product/get

### Success response : Status: 200

   [
    {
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
    {
        "_id": "64d5fd16c5b891c8d89e8fa0",
        "name": "test1",
        "description": "test des",
        "providers": [
            {
                "id": "64d454838709d6538880757c",
                "service": "ba"
            },
            {
                "id": "64d497b18709d6538880758a",
                "service": "pre"
            }
        ],
        "category": "channel",
        "__v": 0
    }
]

### Error : Status: 422
{
    "status": "error"
}