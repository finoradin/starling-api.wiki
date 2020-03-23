**About:** The call for storing files in Filecoin via Starling

**Path:** /api/store

**Input:** path to file or folder

**Returns:**

| First Header  | Second Header |
| ------------- | ------------- |
| dealID  | Identifier assigned by Filecoin to refer to the deal made between you and a Filecoin storage miner for the given file.  |
| name  | The filename of the digital object you have asked to store  |

**Example:**

`POST /api/store`

**Request Body:**
```
{
	"dataPath":"/Users/jadtermsani/Desktop/GitRepos/starling-api/lib/routers/"
}
```

**Response:**
```
{
    "data": {
        "message": "all storage deals successfully made!",
        "dealIDs": [
            [
                {
                    "dealID": "bafy2bzacebzfjtcenqwkzmo4ytcqnkwnnc4wlvueusppvue2zrsblizcrji7s",
                    "name": "authenticated.js"
                },
                {
                    "dealID": "bafy2bzacebbydr5zx2fqoigl5c5zt4rgtkrplyhekwmlspflxclwjj5apehvq",
                    "name": "default.js"
                }
            ],
            [
                {
                    "dealID": "bafy2bzaceby6xw5pfkx26hmbt43qukjmlh4mi2ewcshsargha3ftqwefw6oa4",
                    "name": "authenticated.js"
                },
                {
                    "dealID": "bafy2bzacebovkoi73yutlvlyys3lj3zdrjr6eyxrhowbvg5va6bak7bsoj5ca",
                    "name": "default.js"
                }
            ]
        ]
    }
}
```