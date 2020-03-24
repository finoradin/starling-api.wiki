**About:** this provides you with a high level overview of your overall storage usage, and current activity as far as any jobs that are queued, are syncing to storage miners, or are being sealed and verified by miners.

**Path:** /api/monitor

**Input:** none

**Returns:**

| Name | Description |
| ------------- | ------------- |
| filesStored  | Files stored in the network  |
| totalMiners  | # of miners  |
| totalStorageUsed  | Storage space used  |
| walletBalance  | Wallet balance  |
| queuedJobs  | A JSON object that contains totalQued, and queued, which are described below  |
| queuedJobs - totalQueued  | A numerical count of how many jobs are currently in the “queue”, waiting for other jobs to complete before syncing to a storage miner can occur  |
| queuedJobs - queued  | A JSON list containing the following items below  |
| queuedJobs - queued - UUID  | A universally unique identifier, assigned by Starling to digital objects, for the purpose of having a reference that is more unique and reliable than a file name  |
| queuedJobs - queued - CID  | The content identifier assigned to a digital object by Filecoin  |
| queuedJobs - queued - NAME  | The filename of the digital object  |
| queuedJobs - queued - SIZE  | The size of the digital object in bytes  |
| queuedJobs - queued - STATE  | The stage in which the file is in the storage process (possible values are upload, sync, seal)  |
| queuedJobs - queued - COPY_NUMBER  | The stage in which the file is in the storage process (possible values are upload, sync, seal)  |
| activeJobs  | A JSON object that contains totalActive, and active, which are described below  |
| activeJobs - totalActive  | A numerical count of how many jobs are currently active  |
| activeJobs - active  | A JSON list containing the following items below  |
| activeJobs - active - UUID  | A universally unique identifier, assigned by Starling to digital objects, for the purpose of having a reference that is more unique and reliable than a file name  |
| activeJobs - active - CID  | The content identifier assigned to a digital object by Filecoin  |
| activeJobs - active - NAME  | The filename of the digital object  |
| activeJobs - active - SIZE  | The size of the digital object in human readable form (i.e. Bytes, MB, GB)  |
| activeJobs - active - STATE  | The stage in which the file is in the storage process (possible values are upload, sync, seal)  |
| activeJobs - active - COPY_NUMBER  | Starling provide users with the ability to store multiple redundant copies with different storage miners  |

# Monitor API Example

`GET /api/monitor`

 
**Response:**
```
{
    "filesStored": 18,
    "totalMiners": 20,
    "totalStorageUsed": "32.63 KB",
    "walletBalance": "999.999999661290501",
    "queuedJobs": {
        "totalQueued": 0,
        "queued": []
    },
    "activeJobs": {
        "totalActive": 18,
        "active": [
            {
                "UUID": "a7d1e6dc-2221-47c5-8f10-28dfb5a5a9adf",
                "CID": "QmSkBoZW7ZgSCwCgkEzvwGFezpbCZAyrgdWJ1iFrcmFHpr",
                "NAME": ".env",
                "SIZE": "89 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 10:55:17",
                "DEAL_ID": "bafy2bzaceax5deuvjykzorf6lkl27rn3ovejqc55gwip6lj24qzvxz4y2gtza",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-01-28 13:06:04"
            },
            {
                "UUID": "a7d1e6dc-2221-47c5-8f10-28dfb5a5a9ad",
                "CID": "QmSkBoZW7ZgSCwCgkEzvwGFezpbCZAyrgdWJ1iFrcmFHpr",
                "NAME": ".envj",
                "SIZE": "89 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 10:54:46",
                "DEAL_ID": "bafy2bzacea55yzvy544llekd4mpnfhm6qa6tlfqmvd45gafr5xremymotffwe",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-01-28 13:06:04"
            },
            {
                "UUID": "d8a6c8ee-8123-472a-a8f0-e5dfa1c4349f",
                "CID": "QmYJKh8X1UWkhGdT5rryBQX5z2qcbpdwp1uoote7HVUSeh",
                "NAME": "functions.js",
                "SIZE": "9.13 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 14:03:25",
                "DEAL_ID": "bafy2bzacecthiex2xwz7agcwmrirmj7xrgrfcn4nimwirkqnbqwf6jmz733tw",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-04 12:07:59"
            },
            {
                "UUID": "4482fa91-bb14-4f1c-8a92-4c82b1dad41b",
                "CID": "QmYJKh8X1UWkhGdT5rryBQX5z2qcbpdwp1uoote7HVUSeh",
                "NAME": "functions.js",
                "SIZE": "9.13 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 14:03:56",
                "DEAL_ID": "bafy2bzacea6vazglk2evzyn4bner76lfwcaae7jntx5lqmjcdnfgfcscfthfa",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-02-04 12:07:59"
            },
            {
                "UUID": "9a652b83-3734-44d1-bae2-88e718609e8e",
                "CID": "QmeyQv7xZRsZfGco697Aav4isBf5n45bBXwC2N1dg21aw9",
                "NAME": "index.js",
                "SIZE": "769 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 14:05:29",
                "DEAL_ID": "bafy2bzacedz66gkr3mvx4a7zmi3o4h2rgbylochzysgk5oet7ii3553drfvg4",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-04 12:07:59"
            },
            {
                "UUID": "e8f6df7c-23c4-4b85-b8cf-83839be140d6",
                "CID": "QmeyQv7xZRsZfGco697Aav4isBf5n45bBXwC2N1dg21aw9",
                "NAME": "index.js",
                "SIZE": "769 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 14:06:00",
                "DEAL_ID": "bafy2bzacedbqxgrc7lrjp3q7e5zkx6zi5id3kxawy7bx3anb6kwtuflx2owiw",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-02-04 12:07:59"
            },
            {
                "UUID": "a172e722-cdf4-4979-8341-ee4a3d6e871a",
                "CID": "QmPaTP29vGpZ9aVQfcSqKZ31iX4jXWoEqHCTFE4DfPhcQz",
                "NAME": "index.js",
                "SIZE": "3.32 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 16:51:23",
                "DEAL_ID": "bafy2bzaceaghq5lxfrca5tx4ikkwrricszlgegrmjxcjvbeusek3eukb4gafc",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-04 12:07:59"
            },
            {
                "UUID": "d00b0cd6-b158-4205-9c4a-e4e311209399",
                "CID": "QmPaTP29vGpZ9aVQfcSqKZ31iX4jXWoEqHCTFE4DfPhcQz",
                "NAME": "index.js",
                "SIZE": "3.32 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-01-28 16:51:54",
                "DEAL_ID": "bafy2bzaceck23x3fjhnj5pplzz3wsrbxkt2mlvp7u2v2tnpveaqvv6dfnmp4e",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-02-04 12:07:59"
            },
            {
                "UUID": "5412a6a3-92a0-490d-b52c-907905f9cf07",
                "CID": "QmPhP5xcy7fZ8SdaYg1a5FRznEZ2Hc1YLSZC3a29R3hVUh",
                "NAME": "deals.js",
                "SIZE": "70 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-04 17:20:25",
                "DEAL_ID": "bafy2bzaceavkifc6ee5vx764pbgs4ohygyif5z4wk6zbjx3lze6azswoc6zic",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-05 12:08:30"
            },
            {
                "UUID": "4596d8c7-6fc5-4af2-a0cb-d38ac7b3ca97",
                "CID": "QmTsb11JbTLnLb8WNgBZ5tzq6MMq8ncgmkEr4R9DxUiwLp",
                "NAME": "paths.js",
                "SIZE": "444 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-04 17:31:47",
                "DEAL_ID": "bafy2bzacebkxot2z4fbrzh3fzkmsefd4cft3zmj7bksvagzyrnjj4cwfofde2",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-05 12:08:30"
            },
            {
                "UUID": "8230c16d-7b65-4a3e-b46d-0920a4158edf",
                "CID": "QmTsb11JbTLnLb8WNgBZ5tzq6MMq8ncgmkEr4R9DxUiwLp",
                "NAME": "paths.js",
                "SIZE": "444 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-04 17:32:18",
                "DEAL_ID": "bafy2bzacec7xvawrblf6loclwn7aopt5bm5dp5wkdo4xj22yncflk5vi7lmag",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-02-05 12:08:32"
            },
            {
                "UUID": "19ff3af1-5f10-4af9-b9a9-b907ccc8aad3",
                "CID": "QmXHrsHXX1djZSd6uDBgcMRk7c6bvGf1FxiZUPfERS8d5G",
                "NAME": "utils.js",
                "SIZE": "1.1 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:12:09",
                "DEAL_ID": "bafy2bzacecmawi3xl6qjx4m7n4xgl66itgxh6fgigxcmcnxx74ru4664ygpvs",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-06 16:06:13"
            },
            {
                "UUID": "fce3a688-0bfe-47c2-a7a2-e46606b294a4",
                "CID": "QmSgLUbxUqAPFpdKva4xVd2ExsjCRkYkPdgpqnoC2Sqovv",
                "NAME": "error-handler.js",
                "SIZE": "325 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:12:09",
                "DEAL_ID": "bafy2bzacedjwaauowwbtkfgvjj74tt735egqyyxekncscst3kjf47rtpvgn5e",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-06 16:06:13"
            },
            {
                "UUID": "b1d3fbd3-b2a8-47b1-a650-e2f374cb0eeb",
                "CID": "QmXx4TKA1j6GwW9pnt5hES7bbFzZHM5hxXTCXyDgkqWaNj",
                "NAME": "strategies.js",
                "SIZE": "604 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:12:09",
                "DEAL_ID": "bafy2bzacebe7krue77ozsakya4sqm3o52f4nwubt3ahvrh77amxhcaadaj6gg",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-06 15:28:29"
            },
            {
                "UUID": "1e6192c2-1cf5-450a-9ebc-1ecf1c4f28d3",
                "CID": "QmRm2hjhQNPnc176mHq8Q9jLsy55pnGqX4Cn4xH92sRDSi",
                "NAME": "default.js",
                "SIZE": "439 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:25:36",
                "DEAL_ID": "bafy2bzacebbydr5zx2fqoigl5c5zt4rgtkrplyhekwmlspflxclwjj5apehvq",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-06 16:06:12"
            },
            {
                "UUID": "1ebb9afe-5ada-4cae-aa01-66fe9d7f5fe9",
                "CID": "QmRm2hjhQNPnc176mHq8Q9jLsy55pnGqX4Cn4xH92sRDSi",
                "NAME": "default.js",
                "SIZE": "439 Bytes",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:26:07",
                "DEAL_ID": "bafy2bzacebovkoi73yutlvlyys3lj3zdrjr6eyxrhowbvg5va6bak7bsoj5ca",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-02-06 16:06:13"
            },
            {
                "UUID": "d7c083e2-3cd3-465e-b034-cf96e1362436",
                "CID": "QmWLYyVyCMXtN3AHSaZvFchhcoKdV1xMPJpcind8ZSjmjM",
                "NAME": "authenticated.js",
                "SIZE": "1.12 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:25:36",
                "DEAL_ID": "bafy2bzacebzfjtcenqwkzmo4ytcqnkwnnc4wlvueusppvue2zrsblizcrji7s",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 1,
                "DATETIME_STARTED": "2020-02-06 16:06:12"
            },
            {
                "UUID": "dec96f03-0615-4d93-83cc-2ed3f543f1b8",
                "CID": "QmWLYyVyCMXtN3AHSaZvFchhcoKdV1xMPJpcind8ZSjmjM",
                "NAME": "authenticated.js",
                "SIZE": "1.12 KB",
                "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
                "DEAL_DATE": "2020-02-06 15:26:07",
                "DEAL_ID": "bafy2bzaceby6xw5pfkx26hmbt43qukjmlh4mi2ewcshsargha3ftqwefw6oa4",
                "VERIFY_RESULT": "pass",
                "STATE": "upload",
                "STATUS": "seal",
                "COPY_NUMBER": 2,
                "DATETIME_STARTED": "2020-02-06 16:06:12"
            }
        ]
    }
}
```
