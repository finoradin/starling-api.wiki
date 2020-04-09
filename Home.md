**Starling is a storage application** that makes preserving and safeguarding digital assets easy. It does this by providing users and developers with a very simplified and user-friendly interaction with the power of the [Filecoin](https://filecoin.io/) decentralized storage network.
 
**This wiki** describes Starling’s RESTful API, which provides developers a straightforward and standardized means by which to integrate the use of Starling into custom applications, scripts, and infrastructure. The Starling API can be hosted anywhere, but generally speaking the best experience will be had by hosting the API as close as possible to the data that is being stored.
 
**There are six basic actions** that can be conducted via the Starling API, which are essentially identical to what can be done via the [command line interface](https://starlingstorage.io/commands.html). These are described below, including examples of expected output.

# Store
**About:** The call for storing files in Filecoin via Starling

**Path:** /api/store

**Input:** path to file or folder

**Returns:**

| Name | Description |
| ------------- | ------------- |
| dealID  | Identifier assigned by Filecoin to refer to the deal made between you and a Filecoin storage miner for the given file.  |
| name  | The filename of the digital object you have asked to store  |

## Store API Example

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

# Get
**About:** The call for downloading a file that you have previously stored

**Path:** /api/get

**Input:** minerID and contentID

**Returns:** tk

# Job Status

**About:** The call for checking on the status of a previously made request to store or download a file

**Path:** /api/jobStatus

**Input:** jobID

**Returns:** tk

[Monitor](https://github.com/smalldata-industries/starling-api/wiki/Monitor)

[List](https://github.com/smalldata-industries/starling-api/wiki/List)

[Verify](https://github.com/smalldata-industries/starling-api/wiki/Verify)