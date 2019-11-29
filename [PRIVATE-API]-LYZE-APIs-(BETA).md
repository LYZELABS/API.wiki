## LYZE API - (beta version)

```bash
API Endpoint

https://apis.lyze.ai/
```

### BTC & ETH & ERC20
#### - token_list API : Get token list ```/token-list```
  * no parameters. Just return available token list.
  ```
  GET https://api.lyze.ai/token-list
  ```
  * result
  ```
  "tokens": [
      {
        "id": "ETH",
        "name": "Ethereum",
        "erc20_token_address": null
      },
      {
        "id": "BNB",
        "name": "Binance Coin",
        "erc20_token_address": "0xB8c77482e45F1F44dE1745F52C74426C631bDD52"
      },
      {
        "id": "MKR",
        "name": "Maker",
        "erc20_token_address": "0x9f8f72aa9304c8b593d555f12ef6589cc3a579a2"
      },
      {
        "id": "USDC",
        "name": "USD Coin",
        "erc20_token_address": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"
      } ...

  ```

#### - Indicator API : Get indicator info ```/indicator/{$INDICATOR_ID}```
  * Indicator 종류 (8가지) Types of indicator (8)
  ```
   csi : 단위 시간 당, 온체인 종합지수 (LYZE에서 개발) | On-Chain Comprehensive Index Per Unit Time
   account_activity : 단위 시간 당, 온체인 지갑(account) 활성도 지수 (LYZE에서 개발) | On-Chain Account Activity Index Per Unit Time
   transfer_count : 단위 시간 당, 온체인 전송 횟수 | Number of On-Chain transactions Per Unit time
   transfer_volume : 단위 시간 당, 온체인 전송 총량 | Total Amount of On-Chain transactions Per Unit Time
   nvt : 단위 시간 당, Network / Value Transaction Ratio | Network to Value Ratio (Per Unit Time)
   newbie_account : 단위 기간 동안 처음으로 등장한 어카운트의 숫자 | Number of newly created accounts per unit period
   active_account : 단위 기간 동안 활동한 어카운트의 숫자 | Number of active accounts per unit period
  ```


> INDICATOR_ID = [csi, account_activity, transfer_count, transfer_volume, nvt, newbie_account, active_account]

  * 서비스 가능 Coin/Token (List of supported cryptos)
  ```
  ETH, BNB, MKR, CRO, BAT, USDC, REP, TUSD, ZRX, ZIL, LINK, HOT, AE, NPXS, HT, PAX
  THETA, INB, SNT, DAI, WTC, GNT, PPT, WAS, MCO, GUSD, R, LRC, MANA, LOOM, ELF, POWR, 
  BNT, NEXO, DENT, STORJ, DGD, ODEM, POLY, EURS, LKY, VERI, QNT
  ```

  * parameters
  ```
  {
      token_id : TICKER (SNT, MKR ...),
      start_date : START_DAY_INFO (eg. 20190401),
      end_date : END_DAY_INFO (eg. 20190403)
  }
  ```
  ```
  * example
  GET https://api.lyze.ai/indicator/{$INDICATOR_ID}?token_id={$TICKER}&start_date={$START_DAY_INFO}&end_date={$END_DAY_INFO}

  GET https://api.lyze.ai/indicator/account_activity?token_id=snt&start_date=20190401&end_date=20190403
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
  * BTC와 ETH의 경우는 현재 Weekly로 제공됩니다. Parameter에 day_info로 입력된 날짜가 포함된 주차의 데이터를 제공합니다.
  * BTC와 ETH에서 리턴된 날짜는 해당 주의 첫 날짜를 나타냅니다. eg) "day_info": "20190403" 는 20190403 ~ 20190409의 주간 데이터를 의미합니다.
  * Limitation
    * FREE USER의 경우 Start date 와 End Date의 갭은 최대 1년입니다. (For free user, the maximum time frame between the start/end date is 365 days or 1 year. )


