# AWS API KEY & USAGE management

### API KEY Structure
```json
{
    "id": "5nn2e1un6e",
    "value": "rLyqXeHKBx3GLuVYt8dNlaaadd2nxOMa3I5T3NBD",
    "name": "enoch@rootone.com",
    "enabled": true,
    "createdDate": 1559554969,
    "lastUpdatedDate": 1559554969,
    "stageKeys": []
},
...
```
* All function handled by **name**-> user's email address
* **name** must be unique value  -> function **is_exists()** will check.
### API KEY Management Functions : set `jobName`
---
### add
* **parameters**
    * **name** (`--Name`)
    * **plan-id** (`--Plan_Id`) *optional
* **description**
    * Add new API key. usually called When new member joined.
    * **name** is new member's email address
    * if **plan-id** is None, default is **FREE_USER** Usage plan
* **example** #TODO enhance to bash file
```bash
python run.py --jobName=add --Name=testman@test.kr
2019-07-23 14:48:26,289 - INFO - MainProcess - MainThread - Used 4.10 GB / Avail 1.25 GB / Total 5.50 GB / Current 55.76 MB
2019-07-23 14:48:26,291 - INFO - MainProcess - MainThread - Host Name : ['127.0.1.1']
2019-07-23 14:48:26,291 - INFO - MainProcess - MainThread - Host IP using gateway: ('172.29.106.53', 38657)
2019-07-23 14:48:29,589 - INFO - MainProcess - MainThread - User name testman@test.kr Has been uploaded.. ID : xcs3mqcq7c, and VALUE : RXtQqQe7de8WCV7df0qDy5dm08Miy4XXXXXXXXXX
```
---
### delete
* **parameters**
	* **name** (`--Name`)
* **description**
	* Delete API key from user info pool **※ CAN NOT BE UNDONE ※**
	* Usually called when **withdrawal** from Lyze.
* **example**
```bash
python run.py --jobName=delete --Name=testman@test.kr
2019-07-23 16:58:14,836 - INFO - MainProcess - MainThread - Used 4.04 GB / Avail 1.31 GB / Total 5.50 GB / Current 55.56 MB
2019-07-23 16:58:14,838 - INFO - MainProcess - MainThread - Host Name : ['127.0.1.1']
2019-07-23 16:58:14,838 - INFO - MainProcess - MainThread - Host IP using gateway: ('172.29.106.53', 40730)
2019-07-23 16:58:18,117 - INFO - MainProcess - MainThread - testman@test.kr HAS BEEN DELETED FROM API KEY POOL.
```
---
### update
* **parameters**
	* name (`--Name`)
	* plan-id (`--PlanID`)
* **description**
	* Update usage plan of API key.
	* upgrade usage plan or downgrade plan.
* **example**
	* \#TODO
---
### remove
* **parameters**
	* name (`--Name`)
	* plan-id (`--PlanID`)
* **description**
	* remove API key from usage plan, not from API pool.
	* It remains Key but no more previous usage plan.
* **example**
	* \#TODO
---
### get 
\#TODO
