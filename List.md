**About:** this call to the API is for retrieving a list of all of the files that you have stored in Filecoin via Starling.

**Path:** /api/list

**Returns:**

| Name | Description |
| ------------- | ------------- |
| data  | A JSON list that contains the below pieces of information for each file  |
| CID  | The content identifier assigned to a digital object by Filecoin  |
| SIZE  | The size of the digital object in human readable form (i.e. Bytes, MB, GB)  |
| SIZE_BYTES  | The size of the digital object, measured in bytes, returned as an integer  |
| NAME  | The filename of the digital object  |
| MINER_ID  | The storage miner with whom the given digital object is stored with  |
| DEAL_DATE  | The date and time when the original storage deal was made with the miner holding the object  |

# List API Example

`GET /api/list`

**Response:**
```
{
    "data": [
        {
            "CID": "QmSkBoZW7ZgSCwCgkEzvwGFezpbCZAyrgdWJ1iFrcmFHpr",
            "SIZE": "89 Bytes",
            "SIZE_BYTES": 89,
            "NAME": ".env",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 10:55:17"
        },
        {
            "CID": "QmSkBoZW7ZgSCwCgkEzvwGFezpbCZAyrgdWJ1iFrcmFHpr",
            "SIZE": "89 Bytes",
            "SIZE_BYTES": 89,
            "NAME": ".envj",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 10:54:46"
        },
        {
            "CID": "QmYJKh8X1UWkhGdT5rryBQX5z2qcbpdwp1uoote7HVUSeh",
            "SIZE": "9.13 KB",
            "SIZE_BYTES": 9353,
            "NAME": "functions.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:03:25"
        },
        {
            "CID": "QmYJKh8X1UWkhGdT5rryBQX5z2qcbpdwp1uoote7HVUSeh",
            "SIZE": "9.13 KB",
            "SIZE_BYTES": 9353,
            "NAME": "functions.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:03:56"
        },
        {
            "CID": "QmeyQv7xZRsZfGco697Aav4isBf5n45bBXwC2N1dg21aw9",
            "SIZE": "769 Bytes",
            "SIZE_BYTES": 769,
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:05:29"
        },
        {
            "CID": "QmeyQv7xZRsZfGco697Aav4isBf5n45bBXwC2N1dg21aw9",
            "SIZE": "769 Bytes",
            "SIZE_BYTES": 769,
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:06:00"
        },
        {
            "CID": "QmPaTP29vGpZ9aVQfcSqKZ31iX4jXWoEqHCTFE4DfPhcQz",
            "SIZE": "3.32 KB",
            "SIZE_BYTES": 3397,
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 16:51:23"
        },
        {
            "CID": "QmPaTP29vGpZ9aVQfcSqKZ31iX4jXWoEqHCTFE4DfPhcQz",
            "SIZE": "3.32 KB",
            "SIZE_BYTES": 3397,
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 16:51:54"
        },
        {
            "CID": "QmPhP5xcy7fZ8SdaYg1a5FRznEZ2Hc1YLSZC3a29R3hVUh",
            "SIZE": "70 Bytes",
            "SIZE_BYTES": 70,
            "NAME": "deals.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-04 17:20:25"
        },
        {
            "CID": "QmTsb11JbTLnLb8WNgBZ5tzq6MMq8ncgmkEr4R9DxUiwLp",
            "SIZE": "444 Bytes",
            "SIZE_BYTES": 444,
            "NAME": "paths.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-04 17:31:47"
        },
        {
            "CID": "QmTsb11JbTLnLb8WNgBZ5tzq6MMq8ncgmkEr4R9DxUiwLp",
            "SIZE": "444 Bytes",
            "SIZE_BYTES": 444,
            "NAME": "paths.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-04 17:32:18"
        },
        {
            "CID": "QmXHrsHXX1djZSd6uDBgcMRk7c6bvGf1FxiZUPfERS8d5G",
            "SIZE": "1.1 KB",
            "SIZE_BYTES": 1126,
            "NAME": "utils.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:12:09"
        },
        {
            "CID": "QmSgLUbxUqAPFpdKva4xVd2ExsjCRkYkPdgpqnoC2Sqovv",
            "SIZE": "325 Bytes",
            "SIZE_BYTES": 325,
            "NAME": "error-handler.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:12:09"
        },
        {
            "CID": "QmXx4TKA1j6GwW9pnt5hES7bbFzZHM5hxXTCXyDgkqWaNj",
            "SIZE": "604 Bytes",
            "SIZE_BYTES": 604,
            "NAME": "strategies.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:12:09"
        },
        {
            "CID": "QmRm2hjhQNPnc176mHq8Q9jLsy55pnGqX4Cn4xH92sRDSi",
            "SIZE": "439 Bytes",
            "SIZE_BYTES": 439,
            "NAME": "default.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:25:36"
        },
        {
            "CID": "QmRm2hjhQNPnc176mHq8Q9jLsy55pnGqX4Cn4xH92sRDSi",
            "SIZE": "439 Bytes",
            "SIZE_BYTES": 439,
            "NAME": "default.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:26:07"
        },
        {
            "CID": "QmWLYyVyCMXtN3AHSaZvFchhcoKdV1xMPJpcind8ZSjmjM",
            "SIZE": "1.12 KB",
            "SIZE_BYTES": 1151,
            "NAME": "authenticated.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:25:36"
        },
        {
            "CID": "QmWLYyVyCMXtN3AHSaZvFchhcoKdV1xMPJpcind8ZSjmjM",
            "SIZE": "1.12 KB",
            "SIZE_BYTES": 1151,
            "NAME": "authenticated.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:26:07"
        }
    ]
}
```
