#### - dramatic difference value day. ```/sharp```
  
  * API 정의
  ```
  특정 암호 화폐의 온체인 활동이 급등/급락한 날짜를 반환해주는 API.
  ```
  * parameters
  ```
  {
      token_id : TICKER (SNT, MKR ...),
      start_date : START_DAY_INFO (eg. 20190401),
      end_date : END_DAY_INFO (eg. 20190403),
  }
  ```
  ```
  * example
  GET https://api.lyze.ai/sharp?token_id=BNB&start_date=20180405&end_date=20190410
  ```
  * 서비스 가능 Coin/Token (추후 token_list API를 통해 제공)
  ```
  BTC, ETH, BNB, MKR, CRO, BAT, USDC, REP, TUSD, ZRX, ZIL, LINK, HOT, AE, NPXS, HT, PAX
  THETA, INB, SNT, DAI, WTC, GNT, PPT, WAS, MCO, GUSD, R, LRC, MANA, LOOM, ELF, POWR, 
  BNT, NEXO, DENT, STORJ, DGD, ODEM, POLY, EURS, LKY, VERI, QNT
  ```

  * result
  ```
	{
	  "statusCode": 200,
	  "METHOD": "GET",
	  "job": "sharp",
	  "input": {
		"end_date": "20190410",
		"start_date": "20180405",
		"token_id": "BNB"
	  },
	  "data": [
		{
		  "day_info": "20180421",
		  "token_id": "BNB",
		  "diff_percent": 386.64,
		  "link": "https://lyze.ai/token?token_id=BNB",
		  "description": "2018년 4월 21일 BNB의 온체인 활동이 급격히(386%) 상승!"
		},
		{
		  "day_info": "20180422",
		  "token_id": "BNB",
		  "diff_percent": -83.7354,
		  "link": "https://lyze.ai/token?token_id=BNB",
		  "description": "2018년 4월 22일 BNB의 온체인 활동이 급격히(83%) 하락!"
		},
		{
		  "day_info": "20180515",
		  "token_id": "BNB",
		  "diff_percent": 423.077,
		  "link": "https://lyze.ai/token?token_id=BNB",
		  "description": "2018년 5월 15일 BNB의 온체인 활동이 급격히(423%) 상승!"
		},
		{
		  "day_info": "20180516",
		  "token_id": "BNB",
		  "diff_percent": -75.0,
		  "link": "https://lyze.ai/token?token_id=BNB",
		  "description": "2018년 5월 16일 BNB의 온체인 활동이 급격히(75%) 하락!"
		},
		{
		  "day_info": "20180518",
		  "token_id": "BNB",
		  "diff_percent": 217.699,
		  "link": "https://lyze.ai/token?token_id=BNB",
		  "description": "2018년 5월 18일 BNB의 온체인 활동이 급격히(217%) 상승!"
		},
  ```
