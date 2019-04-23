## LYZE API - (beta version)

```bash
API Endpoint

https://test-api.lyze.ai/
```

### BTC & ETH & ERC20
#### - token_list API : Get token list ```/token_list```
  * no parameters. Just return available token list.
  ```
  GET https://test-api.lyze.ai/token_list
  ```
  * result
  ```
  {
      #TODO IMPLEMENTED
  }
  ```

#### - Indicator API : Get indicator info ```/indicator```
  * Indicator 종류 (4가지)
  ```
   csi : 단위 시간 당, 온체인 종합지수 (LYZE에서 개발)
   account_activity : 단위 시간 당, 온체인 지갑(account) 활성도 지수 (LYZE에서 개발)
   transfer_cnt : 단위 시간 당, 온체인 전송 횟수 
   nvt : 단위 시간 당, Network / Value Transaction Ratio 

  *INDICATOR_ID = [csi, account_activity, transfer_cnt, nvt]
  ```
  * 서비스 가능 Coin/Token (추후 token_list API를 통해 제공)
  ```
  BTC, ETH, BNB, MKR, CRO, BAT, USDC, REP, TUSD, ZRX, ZIL, LINK, HOT, AE, NPXS, HT, PAX
  THETA, INB, SNT, DAI, WTC, GNT, PPT, WAS, MCO, GUSD, R, LRC, MANA, LOOM, ELF, POWR, 
  BNT, NEXO, DENT, STORJ, DGD, ODEM, POLY, EURS, LKY, VERI, QNT
  ```

  * parameters
  ```
  {
      token_id : TICKER (SNT, MKR ...),
      start_date : START_DAY_INFO (eg. 20190401),
      end_date : END_DAY_INFO (eg. 20190403),
      id : INDICATOR_ID* (eg. BNB,BAT,CRO...)
  }
  ```
  ```
  * example
  GET https://test-api.lyze.ai/indicator?token_id={$TICKER}&start_date={$START_DAY_INFO}&end_date={$END_DAY_INFO}&id={$INDICATOR_ID}

  GET https://test-api.lyze.ai/indicator?token_id=snt&start_date=20190401&end_date=20190403&id=account_activity
  ```
  * result
  ```
  {
    "statusCode": 200,
    "info": {
      "token_id": "snt",
      "start_date": "20190401",
      "end_date": "20190403",
      "id": "account_activity"
    },
    "data": [
      {
        "day_info": "20190401",
        "account_activity": 138.6
      },
      {
        "day_info": "20190402",
        "account_activity": 200.8
      },
      {
        "day_info": "20190403",
        "account_activity": 315.2
      }
    ]
  }
  ```
  * Limitation
    * FREE USER의 경우 Start date 와 End Date의 갭은 최대 1년입니다. (For free user, the maximum time frame between the start/end date is 365 days or 1 year. )


