**About:** The Filecoin protocol has incredibly powerful, trustworthy, cryptographically vetted algorithms for verifying that a file is bit-for-bit still the same as the day it was stored – that it has not been modified, corrupted, or deleted – and that it has absolutely 100% been stored by the storage miner the entire time since the deal was made. This API call returns the originally calculated proofs at the time of the original deal, as well as the most recently re-calculated proofs, and the result of Starling’s cross comparison of these.

**Path:** /api/verify

**Input:** none

**Returns:**

| Name | Description |
| ------------- | ------------- |
| CID  | The content identifier assigned to a digital object by Filecoin  |
| NAME  | The filename of the digital object  |
| MINER_ID  | The storage miner with whom the given digital object is stored with  |
| DEAL_DATE  | The date and time when the original storage deal was made with the miner holding the object  |
| COMMD_ORIGINAL  | The original sector data commitment  |
| COMMR_ORIGINAL  | The original replica commitment  |
| COMMRSTAR_ORIGINAL  | [explanation of commrstar tk]  |
| COMMD_LATEST  | The sector data commitment recalculated for verification  |
| COMMR_LATEST  | The replica data commitment recalculated for verification  |
| COMMRSTAR_LATEST  | [explanation of commrstar tk]  |
| DATE_LAST_CHECK  | The date and time that the proofs (commD, commR, and commRstar) were most recently recalculated  |
| VERIFY_RESULT  | A pass/fail result of Starling’s comparison of the original and latest proofs  |

# Verify API Example

`GET /api/verify`

**Response:**
```{
    "data": [
        {
            "CID": "QmSkBoZW7ZgSCwCgkEzvwGFezpbCZAyrgdWJ1iFrcmFHpr",
            "NAME": ".env",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 10:55:17",
            "COMMD_ORIGINAL": "9lRYeEqL4azGfoMudlkjXrQoSaq9pRZ+q7gu9rZ+2WY=",
            "COMMR_ORIGINAL": "jh+uVR5xvyGiH8DNk4LfDfy5/jBk4zZfbdEKU9oEXjY=",
            "COMMRSTAR_ORIGINAL": "ND/RhlaXEfR7zDiqBYPkBfg4AqIcHRzwj91I8om3DkI=",
            "COMMD_LATEST": "9lRYeEqL4azGfoMudlkjXrQoSaq9pRZ+q7gu9rZ+2WY=",
            "COMMR_LATEST": "jh+uVR5xvyGiH8DNk4LfDfy5/jBk4zZfbdEKU9oEXjY=",
            "COMMRSTAR_LATEST": "ND/RhlaXEfR7zDiqBYPkBfg4AqIcHRzwj91I8om3DkI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmSkBoZW7ZgSCwCgkEzvwGFezpbCZAyrgdWJ1iFrcmFHpr",
            "NAME": ".envj",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 10:54:46",
            "COMMD_ORIGINAL": "9lRYeEqL4azGfoMudlkjXrQoSaq9pRZ+q7gu9rZ+2WY=",
            "COMMR_ORIGINAL": "jh+uVR5xvyGiH8DNk4LfDfy5/jBk4zZfbdEKU9oEXjY=",
            "COMMRSTAR_ORIGINAL": "ND/RhlaXEfR7zDiqBYPkBfg4AqIcHRzwj91I8om3DkI=",
            "COMMD_LATEST": "9lRYeEqL4azGfoMudlkjXrQoSaq9pRZ+q7gu9rZ+2WY=",
            "COMMR_LATEST": "jh+uVR5xvyGiH8DNk4LfDfy5/jBk4zZfbdEKU9oEXjY=",
            "COMMRSTAR_LATEST": "ND/RhlaXEfR7zDiqBYPkBfg4AqIcHRzwj91I8om3DkI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:12",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmYJKh8X1UWkhGdT5rryBQX5z2qcbpdwp1uoote7HVUSeh",
            "NAME": "functions.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:03:25",
            "COMMD_ORIGINAL": "rf8I4ppt/3wG0FwZvHsO5DwfVtGmCzKNsZnujuqOOzc=",
            "COMMR_ORIGINAL": "tpj3JOlsYOYhFWQDis0ZaS+FfBNk4cllg5qu4RK0PAA=",
            "COMMRSTAR_ORIGINAL": "eF58/I8lYKi60fTdaVRPDQoGyQRJDkgrDgNpJOx1gkU=",
            "COMMD_LATEST": "rf8I4ppt/3wG0FwZvHsO5DwfVtGmCzKNsZnujuqOOzc=",
            "COMMR_LATEST": "tpj3JOlsYOYhFWQDis0ZaS+FfBNk4cllg5qu4RK0PAA=",
            "COMMRSTAR_LATEST": "eF58/I8lYKi60fTdaVRPDQoGyQRJDkgrDgNpJOx1gkU=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmYJKh8X1UWkhGdT5rryBQX5z2qcbpdwp1uoote7HVUSeh",
            "NAME": "functions.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:03:56",
            "COMMD_ORIGINAL": "6IoOWd8FhcxADcSKMwBhp69MVZz3B/fz1EHycAy24zQ=",
            "COMMR_ORIGINAL": "GcN7sAtefbg2fWMWuuMAy7YIl88GFUNgi4ziYOXtZyE=",
            "COMMRSTAR_ORIGINAL": "8jMkGqojJGLzR2rY1vcKdOXq3Law2GB/rPOmWDKJAVI=",
            "COMMD_LATEST": "6IoOWd8FhcxADcSKMwBhp69MVZz3B/fz1EHycAy24zQ=",
            "COMMR_LATEST": "GcN7sAtefbg2fWMWuuMAy7YIl88GFUNgi4ziYOXtZyE=",
            "COMMRSTAR_LATEST": "8jMkGqojJGLzR2rY1vcKdOXq3Law2GB/rPOmWDKJAVI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmeyQv7xZRsZfGco697Aav4isBf5n45bBXwC2N1dg21aw9",
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:05:29",
            "COMMD_ORIGINAL": "6IoOWd8FhcxADcSKMwBhp69MVZz3B/fz1EHycAy24zQ=",
            "COMMR_ORIGINAL": "GcN7sAtefbg2fWMWuuMAy7YIl88GFUNgi4ziYOXtZyE=",
            "COMMRSTAR_ORIGINAL": "8jMkGqojJGLzR2rY1vcKdOXq3Law2GB/rPOmWDKJAVI=",
            "COMMD_LATEST": "6IoOWd8FhcxADcSKMwBhp69MVZz3B/fz1EHycAy24zQ=",
            "COMMR_LATEST": "GcN7sAtefbg2fWMWuuMAy7YIl88GFUNgi4ziYOXtZyE=",
            "COMMRSTAR_LATEST": "8jMkGqojJGLzR2rY1vcKdOXq3Law2GB/rPOmWDKJAVI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmeyQv7xZRsZfGco697Aav4isBf5n45bBXwC2N1dg21aw9",
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 14:06:00",
            "COMMD_ORIGINAL": "PJ2qsuD6X9Jc73HAuZqVOYW89pdV7UcXLpasUfHPX18=",
            "COMMR_ORIGINAL": "bDQivP3siFr6hA7vQ5JkPw9fDqcn3tROivaC+bKFZCA=",
            "COMMRSTAR_ORIGINAL": "uGi3cFN4HN+7FJDXnIHYe6nf8Z2lCiy7PXsReumDHWU=",
            "COMMD_LATEST": "PJ2qsuD6X9Jc73HAuZqVOYW89pdV7UcXLpasUfHPX18=",
            "COMMR_LATEST": "bDQivP3siFr6hA7vQ5JkPw9fDqcn3tROivaC+bKFZCA=",
            "COMMRSTAR_LATEST": "uGi3cFN4HN+7FJDXnIHYe6nf8Z2lCiy7PXsReumDHWU=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmPaTP29vGpZ9aVQfcSqKZ31iX4jXWoEqHCTFE4DfPhcQz",
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 16:51:23",
            "COMMD_ORIGINAL": "dE1BgMxK4alxjAl/UUK/hL5WWZ0zxaRvilRV2n9cwmw=",
            "COMMR_ORIGINAL": "dgz3Z+1ha+w6w101y2s1qvlUoUaKXHAP+nzmFEs5ES4=",
            "COMMRSTAR_ORIGINAL": "5DSRF/FbgEB9dWquBXM8R1Rg3qIubxFOq70fQThhyWw=",
            "COMMD_LATEST": "dE1BgMxK4alxjAl/UUK/hL5WWZ0zxaRvilRV2n9cwmw=",
            "COMMR_LATEST": "dgz3Z+1ha+w6w101y2s1qvlUoUaKXHAP+nzmFEs5ES4=",
            "COMMRSTAR_LATEST": "5DSRF/FbgEB9dWquBXM8R1Rg3qIubxFOq70fQThhyWw=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmPaTP29vGpZ9aVQfcSqKZ31iX4jXWoEqHCTFE4DfPhcQz",
            "NAME": "index.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-01-28 16:51:54",
            "COMMD_ORIGINAL": "dE1BgMxK4alxjAl/UUK/hL5WWZ0zxaRvilRV2n9cwmw=",
            "COMMR_ORIGINAL": "dgz3Z+1ha+w6w101y2s1qvlUoUaKXHAP+nzmFEs5ES4=",
            "COMMRSTAR_ORIGINAL": "5DSRF/FbgEB9dWquBXM8R1Rg3qIubxFOq70fQThhyWw=",
            "COMMD_LATEST": "dE1BgMxK4alxjAl/UUK/hL5WWZ0zxaRvilRV2n9cwmw=",
            "COMMR_LATEST": "dgz3Z+1ha+w6w101y2s1qvlUoUaKXHAP+nzmFEs5ES4=",
            "COMMRSTAR_LATEST": "5DSRF/FbgEB9dWquBXM8R1Rg3qIubxFOq70fQThhyWw=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmPhP5xcy7fZ8SdaYg1a5FRznEZ2Hc1YLSZC3a29R3hVUh",
            "NAME": "deals.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-04 17:20:25",
            "COMMD_ORIGINAL": "Pi5npRq3MeCTvmVvxJ522YuSUH2RWjPuTDxnipfOx2U=",
            "COMMR_ORIGINAL": "kMMZUkYqQqYllCqRZlIgRiJdgHyND96MQEevWmoTDFI=",
            "COMMRSTAR_ORIGINAL": "blbjOPzOPr/lZY3IWUt2AiQpgOSulJ/iQ+n6Br0t70Q=",
            "COMMD_LATEST": "Pi5npRq3MeCTvmVvxJ522YuSUH2RWjPuTDxnipfOx2U=",
            "COMMR_LATEST": "kMMZUkYqQqYllCqRZlIgRiJdgHyND96MQEevWmoTDFI=",
            "COMMRSTAR_LATEST": "blbjOPzOPr/lZY3IWUt2AiQpgOSulJ/iQ+n6Br0t70Q=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmTsb11JbTLnLb8WNgBZ5tzq6MMq8ncgmkEr4R9DxUiwLp",
            "NAME": "paths.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-04 17:31:47",
            "COMMD_ORIGINAL": "y7Z6jIq8X6KMka7wUtNp7GEIQPF9W6VpVz7mVWkf5kI=",
            "COMMR_ORIGINAL": "+IrecMu224/bAAG0sxRCCvMKx3FyB7xn6uY55z2iCDc=",
            "COMMRSTAR_ORIGINAL": "+V/PnzZu+SlkYUymNj2Po55Wm0AH0vKy36AAeacExwQ=",
            "COMMD_LATEST": "y7Z6jIq8X6KMka7wUtNp7GEIQPF9W6VpVz7mVWkf5kI=",
            "COMMR_LATEST": "+IrecMu224/bAAG0sxRCCvMKx3FyB7xn6uY55z2iCDc=",
            "COMMRSTAR_LATEST": "+V/PnzZu+SlkYUymNj2Po55Wm0AH0vKy36AAeacExwQ=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmTsb11JbTLnLb8WNgBZ5tzq6MMq8ncgmkEr4R9DxUiwLp",
            "NAME": "paths.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-04 17:32:18",
            "COMMD_ORIGINAL": "y7Z6jIq8X6KMka7wUtNp7GEIQPF9W6VpVz7mVWkf5kI=",
            "COMMR_ORIGINAL": "+IrecMu224/bAAG0sxRCCvMKx3FyB7xn6uY55z2iCDc=",
            "COMMRSTAR_ORIGINAL": "+V/PnzZu+SlkYUymNj2Po55Wm0AH0vKy36AAeacExwQ=",
            "COMMD_LATEST": "y7Z6jIq8X6KMka7wUtNp7GEIQPF9W6VpVz7mVWkf5kI=",
            "COMMR_LATEST": "+IrecMu224/bAAG0sxRCCvMKx3FyB7xn6uY55z2iCDc=",
            "COMMRSTAR_LATEST": "+V/PnzZu+SlkYUymNj2Po55Wm0AH0vKy36AAeacExwQ=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmXHrsHXX1djZSd6uDBgcMRk7c6bvGf1FxiZUPfERS8d5G",
            "NAME": "utils.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:12:09",
            "COMMD_ORIGINAL": "G0GoOABUZVwdqmBayQg6Xz7rv+FiqrHI1SSgkRlCmwA=",
            "COMMR_ORIGINAL": "25OR1jiHSZ5v2kEFtpkWiFn/MVql/Jf0z2lkmsluLgY=",
            "COMMRSTAR_ORIGINAL": "Y4qnVNB4Mlz7rwVU/UTKPTRK45aAswQ9MGqYMkYYMiI=",
            "COMMD_LATEST": "G0GoOABUZVwdqmBayQg6Xz7rv+FiqrHI1SSgkRlCmwA=",
            "COMMR_LATEST": "25OR1jiHSZ5v2kEFtpkWiFn/MVql/Jf0z2lkmsluLgY=",
            "COMMRSTAR_LATEST": "Y4qnVNB4Mlz7rwVU/UTKPTRK45aAswQ9MGqYMkYYMiI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmSgLUbxUqAPFpdKva4xVd2ExsjCRkYkPdgpqnoC2Sqovv",
            "NAME": "error-handler.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:12:09",
            "COMMD_ORIGINAL": "G0GoOABUZVwdqmBayQg6Xz7rv+FiqrHI1SSgkRlCmwA=",
            "COMMR_ORIGINAL": "25OR1jiHSZ5v2kEFtpkWiFn/MVql/Jf0z2lkmsluLgY=",
            "COMMRSTAR_ORIGINAL": "Y4qnVNB4Mlz7rwVU/UTKPTRK45aAswQ9MGqYMkYYMiI=",
            "COMMD_LATEST": "G0GoOABUZVwdqmBayQg6Xz7rv+FiqrHI1SSgkRlCmwA=",
            "COMMR_LATEST": "25OR1jiHSZ5v2kEFtpkWiFn/MVql/Jf0z2lkmsluLgY=",
            "COMMRSTAR_LATEST": "Y4qnVNB4Mlz7rwVU/UTKPTRK45aAswQ9MGqYMkYYMiI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmXx4TKA1j6GwW9pnt5hES7bbFzZHM5hxXTCXyDgkqWaNj",
            "NAME": "strategies.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:12:09",
            "COMMD_ORIGINAL": "G0GoOABUZVwdqmBayQg6Xz7rv+FiqrHI1SSgkRlCmwA=",
            "COMMR_ORIGINAL": "25OR1jiHSZ5v2kEFtpkWiFn/MVql/Jf0z2lkmsluLgY=",
            "COMMRSTAR_ORIGINAL": "Y4qnVNB4Mlz7rwVU/UTKPTRK45aAswQ9MGqYMkYYMiI=",
            "COMMD_LATEST": "G0GoOABUZVwdqmBayQg6Xz7rv+FiqrHI1SSgkRlCmwA=",
            "COMMR_LATEST": "25OR1jiHSZ5v2kEFtpkWiFn/MVql/Jf0z2lkmsluLgY=",
            "COMMRSTAR_LATEST": "Y4qnVNB4Mlz7rwVU/UTKPTRK45aAswQ9MGqYMkYYMiI=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmRm2hjhQNPnc176mHq8Q9jLsy55pnGqX4Cn4xH92sRDSi",
            "NAME": "default.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:25:36",
            "COMMD_ORIGINAL": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_ORIGINAL": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_ORIGINAL": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "COMMD_LATEST": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_LATEST": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_LATEST": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmRm2hjhQNPnc176mHq8Q9jLsy55pnGqX4Cn4xH92sRDSi",
            "NAME": "default.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:26:07",
            "COMMD_ORIGINAL": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_ORIGINAL": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_ORIGINAL": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "COMMD_LATEST": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_LATEST": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_LATEST": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmWLYyVyCMXtN3AHSaZvFchhcoKdV1xMPJpcind8ZSjmjM",
            "NAME": "authenticated.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:25:36",
            "COMMD_ORIGINAL": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_ORIGINAL": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_ORIGINAL": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "COMMD_LATEST": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_LATEST": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_LATEST": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        },
        {
            "CID": "QmWLYyVyCMXtN3AHSaZvFchhcoKdV1xMPJpcind8ZSjmjM",
            "NAME": "authenticated.js",
            "MINER_ID": "t2q3dh6boy444s7op7byt6rflczyxtydp5upydqka",
            "DEAL_DATE": "2020-02-06 15:26:07",
            "COMMD_ORIGINAL": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_ORIGINAL": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_ORIGINAL": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "COMMD_LATEST": "Bizms3WNM0tIx7JmmlfSJfdAUjDadzm621o06CVjvmI=",
            "COMMR_LATEST": "Lwu18XiQsqq+iXjsLfoaqbnOhFB9llYHUIWzLR/w32k=",
            "COMMRSTAR_LATEST": "yIkPfHWA5L3BCYxJB4pB4blivzo0ralNNabZm4Y/gVU=",
            "DATE_LAST_CHECK": "2020-02-06 16:16:13",
            "VERIFY_RESULT": "pass"
        }
    ]
}
```
