## LYZE 4 indices - (beta version)

```bash
API Endpoint

https://apis.lyze.ai/
```

### ERC20 ONLY 
LYZE 플랫폼에서 서비스하고 있는 ERC20 토큰만 가능.
ERC20 토큰 추가는 LYZE에게 문의 바랍니다.

#### - token_list API : Get token list ```/lyze_4indices```
  * parameters
  ```
  {
      contract_address : Token contract address (0xf8b358b3397a8ea5464f8cc753645d42e14b79ea ...),
  }
  ```

  * Sample Code
  ```
import requests
import json
url = 'https://apis.lyze.ai/lyze_4indices'
req_header = {
    'x-api-key': 'API TOKEN'
}
req_params = {
    'contract_address' : '0xf8b358b3397a8ea5464f8cc753645d42e14b79ea'
}
res = requests.get(url, headers = req_header, params = req_params)
print(json.dumps(json.loads(res.text), indent = 2))

  ```
  * result
  ```
{
    "statusCode": 200,
    "Calculation time": "15.99 Secs",
    "body": {
        "inputs": {
            "contract_address": "0xf8b358b3397a8ea5464f8cc753645d42e14b79ea"
        },
        "result": {
            "ADI": 2.842203808921002,
            "ADI Grade": "C",
            "TDI": 22.132482423400777,
            "TDI Grade": "A",
            "OAI": 0.02775385204325773,
            "OAI Grade": "F",
            "TAI": 2,
            "TAI Grade": "D",
            "Total Account Count": 10449,
            "Active Account Count": 290,
            "Total Transaction Count": 22424
        }
    }
}
  ```


  * ERC20 토큰의 규모와 활동도에 따라 return 시간이 달라질 수 있습니다. 


