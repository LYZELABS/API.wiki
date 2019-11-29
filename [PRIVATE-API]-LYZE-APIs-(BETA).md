## LYZE API - (beta version)

```bash
API Endpoint

https://apis.lyze.ai/
```

### BTC & ETH & ERC20
#### - token_list API : Get token list ```/token-list```
  * no parameters. Just return available token list.

  ```
import requests
import json
url = 'https://apis.lyze.ai/token-list'
req_header = {
    'x-api-key': 'OBFbJwlMp96I4VzWtuMvM9ej5vhClWErEOITNldh'
}
res = requests.get(url, headers = req_header, params = req_params)
print(json.dumps(json.loads(res.text), indent = 2))

  ```
  * result
  ```
{
  "statusCode": 200,
  "METHOD": "GET",
  "job": "token-list",
  "input": {
    "end_date": "20190621",
    "start_date": "20190620",
    "token_id": "USDT"
  },
  "data": {
    "counts": 62,
    "tokens": [
      {
        "id": "BTC",
        "name": "Bitcoin",
        "erc20_token_address": null
      },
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
      },
      {
        "id": "TUSD",
        "name": "TrueUSD",
        "erc20_token_address": "0x0000000000085d4780B73119b644AE5ecd22b376"
      },
      {
        "id": "HOT",
        "name": "Holo",
        "erc20_token_address": "0x6c6ee5e31d828de241282b9606c8e98ea48526e2"
      },
      {
        "id": "BAT",
        "name": "Basic Attention Token",
        "erc20_token_address": "0x0d8775f648430679a709e98d2b0cb6250d2887ef"
      },
      {
        "id": "LINK",
        "name": "Chainlink",
        "erc20_token_address": "0x514910771af9ca656af840dff83e8264ecf986ca"
      },
      {
        "id": "REP",
        "name": "Augur",
        "erc20_token_address": "0x1985365e9f78359a9B6AD760e32412f4a445E862"
      },
      {
        "id": "ZIL",
        "name": "Zilliqa",
        "erc20_token_address": "0x05f4a42e251f2d52b8ed15e9fedaacfcef1fad27"
      },
      {
        "id": "ZRX",
        "name": "0x",
        "erc20_token_address": "0xe41d2489571d322189246dafa5ebde1f4699f498"
      },
      {
        "id": "PAX",
        "name": "Paxos Standard Token",
        "erc20_token_address": "0x8e870d67f660d95d5be530380d0ec0bd388289e1"
      },
      {
        "id": "NPXS",
        "name": "Pundi X",
        "erc20_token_address": "0xa15c7ebe1f07caf6bff097d8a589fb8ac49ae5b3"
      },
      {
        "id": "AE",
        "name": "Aeternity",
        "erc20_token_address": "0x5ca9a71b1d01849c0a95490cc00559717fcf0d1d"
      },
      {
        "id": "GUSD",
        "name": "Gemini Dollar",
        "erc20_token_address": "0x056fd409e1d7a124bd7017459dfea2f387b6d5cd"
      },
      {
        "id": "DAI",
        "name": "Dai",
        "erc20_token_address": "0x89d24a6b4ccb1b6faa2625fe562bdd9a23260359"
      },
      {
        "id": "R",
        "name": "Revain",
        "erc20_token_address": "0x48f775efbe4f5ece6e0df2f7b5932df56823b990"
      },
      {
        "id": "THETA",
        "name": "THETA",
        "erc20_token_address": "0x3883f5e181fccaf8410fa61e12b59bad963fb645"
      },
      {
        "id": "SNT",
        "name": "Status",
        "erc20_token_address": "0x744d70fdbe2ba4cf95131626614a1763df805b9e"
      },
      {
        "id": "PPT",
        "name": "Populous",
        "erc20_token_address": "0xd4fa1460f537bb9085d22c7bccb5dd450ef28e3a"
      },
      {
        "id": "GNT",
        "name": "Golem",
        "erc20_token_address": "0xa74476443119A942dE498590Fe1f2454d7D4aC0d"
      },
      {
        "id": "HT",
        "name": "Huobi Token",
        "erc20_token_address": "0x6f259637dcd74c767781e37bc6133cd6a68aa161"
      },
      {
        "id": "INB",
        "name": "Insight Chain",
        "erc20_token_address": "0x17aa18a4b64a55abed7fa543f2ba4e91f2dce482"
      },
      {
        "id": "ODEM",
        "name": "ODEM",
        "erc20_token_address": "0xbf52f2ab39e26e0951d2a02b49b7702abe30406a"
      },
      {
        "id": "LRC",
        "name": "Loopring",
        "erc20_token_address": "0xef68e7c694f40c8202821edf525de3782458639f"
      },
      {
        "id": "QNT",
        "name": "Quant",
        "erc20_token_address": "0x4a220e6096b25eadb88358cb44068a3248254675"
      },
      {
        "id": "WTC",
        "name": "Waltonchain",
        "erc20_token_address": "0xb7cb1c96db6b22b0d3d9536e0108d062bd488f74"
      },
      {
        "id": "LKY",
        "name": "Linkey",
        "erc20_token_address": "0x49bd2da75b1f7af1e4dfd6b1125fecde59dbec58"
      },
      {
        "id": "CRO",
        "name": "Crypto.com Chain",
        "erc20_token_address": "0xa0b73e1ff0b80914ab6fe0444e65848c4c34450b"
      },
      {
        "id": "MANA",
        "name": "Decentraland",
        "erc20_token_address": "0x0f5d2fb29fb7d3cfee444a200298f468908cc942"
      },
      {
        "id": "EURS",
        "name": "STASIS EURS",
        "erc20_token_address": "0xdb25f211ab05b1c97d595516f45794528a807ad8"
      },
      {
        "id": "NEXO",
        "name": "Nexo",
        "erc20_token_address": "0xb62132e35a6c13ee1ee0f84dc5d40bad8d815206"
      },
      {
        "id": "VERI",
        "name": "Veritaseum",
        "erc20_token_address": "0x8f3470A7388c05eE4e7AF3d01D8C722b0FF52374"
      },
      {
        "id": "POWR",
        "name": "Power Ledger",
        "erc20_token_address": "0x595832f8fc6bf59c85c527fec3740a1b7a361269"
      },
      {
        "id": "WAX",
        "name": "WAX",
        "erc20_token_address": "0x39bb259f66e1c59d5abef88375979b4d20d98022"
      },
      {
        "id": "DGD",
        "name": "DigixDAO",
        "erc20_token_address": "0xe0b7927c4af23765cb51314a0e0521a9645f0e2a"
      },
      {
        "id": "MCO",
        "name": "Crypto.com",
        "erc20_token_address": "0xb63b606ac810a52cca15e44bb630fd42d8d1d83d"
      },
      {
        "id": "BNT",
        "name": "Bancor",
        "erc20_token_address": "0x1f573d6fb3f13d689ff844b4ce37794d79a7ff1c"
      },
      {
        "id": "ELF",
        "name": "aelf",
        "erc20_token_address": "0xbf2179859fc6d5bee9bf9158632dc51678a4100e"
      },
      {
        "id": "STORJ",
        "name": "Storj",
        "erc20_token_address": "0xb64ef51c888972c908cfacf59b47c1afbc0ab8ac"
      },
      {
        "id": "LOOM",
        "name": "Loom Network",
        "erc20_token_address": "0xa4e8c3ec456107ea67d3075bf9e3df3a75823db0"
      },
      {
        "id": "DENT",
        "name": "Dent",
        "erc20_token_address": "0x3597bfd533a99c9aa083587b074434e61eb0a258"
      },
      {
        "id": "POLY",
        "name": "Polymath",
        "erc20_token_address": "0x9992ec3cf6a55b00978cddf2b27bc6882d88d1ec"
      },
      {
        "id": "CRE",
        "name": "Carry",
        "erc20_token_address": "0x115ec79f1de567ec68b7ae7eda501b406626478e"
      },
      {
        "id": "CLB",
        "name": "Cloudbric",
        "erc20_token_address": "0xb1c1cb8c7c1992dba24e628bf7d38e71dad46aeb"
      },
      {
        "id": "TEMCO",
        "name": "TEMCO",
        "erc20_token_address": "0x2fc246aa66f0da5bb1368f688548ecbbe9bdee5d"
      },
      {
        "id": "CPT",
        "name": "Contents Protocol",
        "erc20_token_address": "0x9b62513c8a27290cf6a7a9e29386e600245ea819"
      },
      {
        "id": "COSM",
        "name": "Cosmo Coin",
        "erc20_token_address": "0xd1e10c37a27d95d95720291b1dc6f12f74c71443"
      },
      {
        "id": "ABL",
        "name": "Airbloc",
        "erc20_token_address": "0xf8b358b3397a8ea5464f8cc753645d42e14b79ea"
      },
      {
        "id": "BORA",
        "name": "BORA",
        "erc20_token_address": "0x26fb86579e371c7aedc461b2ddef0a8628c93d3b"
      },
      {
        "id": "ISR",
        "name": "Insureum",
        "erc20_token_address": "0xb16d3ed603d62b125c6bd45519eda40829549489"
      },
      {
        "id": "USDT",
        "name": "Tether",
        "erc20_token_address": "0xdac17f958d2ee523a2206206994597c13d831ec7"
      },
      {
        "id": "OST",
        "name": "OST",
        "erc20_token_address": "0x2c4e8f2d746113d0696ce89b35f0d8bf88e0aeca"
      },
      {
        "id": "HUM",
        "name": "Humanscape",
        "erc20_token_address": "0xb0514a5b4aa58ac6e954f537598dd42a71916581"
      },
      {
        "id": "GET",
        "name": "GET Protocol",
        "erc20_token_address": "0x8a854288a5976036a725879164ca3e91d30c6a1b"
      },
      {
        "id": "UCN",
        "name": "UChain",
        "erc20_token_address": "0xaaf37055188feee4869de63464937e683d61b2a1"
      },
      {
        "id": "BOLTT",
        "name": "Boltt Coin",
        "erc20_token_address": "0x688478f003b8d0f10b8af2122bf20378555ef958"
      },
      {
        "id": "ATLS",
        "name": "Atlas Token",
        "erc20_token_address": "0xd36e9f8f194a47b10af16c7656a68eba1dfe88e4"
      },
      {
        "id": "MATIC",
        "name": "Matic Network",
        "erc20_token_address": "0x7D1AfA7B718fb893dB30A3aBc0Cfc608AaCfeBB0"
      },
      {
        "id": "NPLC",
        "name": "Plus-Coin",
        "erc20_token_address": "0x97fb6fc2ad532033af97043b563131c5204f8a35"
      },
      {
        "id": "DACS",
        "name": "DACSEE",
        "erc20_token_address": "0xa31108e5bab5494560db34c95492658af239357c"
      }
    ]
  }
}

  ```

### BTC & ETH realtime onchain data 
#### - token_list API : Get token list ```/token-list```
 * parameters
  ```
  {
      token: TICKER (BTC or ETH)
  }
  ```
 * example
  ```
import requests
import json
url = 'https://apis.lyze.ai/onchain_realtime'
req_header = {
    'x-api-key': 'OBFbJwlMp96I4VzWtuMvM9ej5vhClWErEOITNldh'
}
req_params = {
    'token':'BTC'
}
res = requests.get(url, headers = req_header, params = req_params)
print(json.dumps(json.loads(res.text), indent = 2))
  ```
 * result
```
{
  "statusCode": 200,
  "Calculation time": "1.11 Secs",
  "body": {
    "inputs": {
      "token": "BTC"
    },
    "result": {
      "ts": "2019-11-29 06:04:05",
      "block_num": 605859.0,
      "active24h_count": 711559.0,
      "newbie24h_count": 368225.0,
      "tx24h_count": 310015.0,
      "tx24h_volume": 500523.69481916
    }
  }
}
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
  * example
  ```
import requests
import json
url = 'https://apis.lyze.ai/indicator/csi'
#url = 'https://apis.lyze.ai/indicator/account_activity'
#url = 'https://apis.lyze.ai/indicator/transfer_count'
#url = 'https://apis.lyze.ai/indicator/transfer_volume'
#url = 'https://apis.lyze.ai/indicator/nvt'
#url = 'https://apis.lyze.ai/indicator/newbie_account'
#url = 'https://apis.lyze.ai/indicator/active_account'
req_header = {
  'x-api-key': 'OBFbJwlMp96I4VzWtuMvM9ej5vhClWErEOITNldh'
}
req_params = {
  'token_id':'BNB',
  'start_date' : '20190620',
  'end_date' : '20190621'
}
res = requests.get(url, headers = req_header, params = req_params)
print(json.dumps(json.loads(res.text), indent = 2))  
```

  * result
```
{
  "statusCode": 200,
  "METHOD": "GET",
  "job": "csi",
  "input": {
    "end_date": "20190621",
    "start_date": "20190620",
    "token_id": "BNB"
  },
  "data": [
    {
      "day_info": "20190620",
      "csi": 52.2274539701
    },
    {
      "day_info": "20190621",
      "csi": 52.0760260473
    }
  ]
}
```

  * BTC와 ETH의 경우는 현재 Weekly로 제공됩니다. Parameter에 day_info로 입력된 날짜가 포함된 주차의 데이터를 제공합니다.
  * BTC와 ETH에서 리턴된 날짜는 해당 주의 첫 날짜를 나타냅니다. eg) "day_info": "20190403" 는 20190403 ~ 20190409의 주간 데이터를 의미합니다.
  * Limitation
    * FREE USER의 경우 Start date 와 End Date의 갭은 최대 1년입니다. (For free user, the maximum time frame between the start/end date is 365 days or 1 year. )


