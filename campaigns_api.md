**API URL https://campaigns.webstreak.com/api**

#### Clients
Params: api_key(required)  
GET /clients?api_key=apikey  
##### Response example:  
```json
[
 {
   "id": 1123,
   "name": "Car Dealer Name",
   "city":"Raleigh",
   "state":"NC",
   "street":"1 Fayetteville Rd.",
   "zip":"27510",
   "phone":"919-123-1212",
   "created_at":"2016-05-06T15:19:28.741-04:00",
   "site_url":"example.com"
 }
]

```

#### Campaigns
Params: api_key(required), client_id(required), start_date(optional), end_date(optional)
##### Date Format: YYYYMMDD
GET /clients/client_id/campaigns?api_key=apikey  

##### Response example:  
```json
[
  {
    "id":17667,
    "white_label_id": "1234ABC",
    "start_date":"2014-09-04",
    "end_date":"2014-09-30",
    "budget":"3000.0",
    "name":"NewCar",
    "product_type": "Search",
    "utm_campaign_name": "UsedCar"
  },
  {
    "id":17668,
    "white_label_id": "1235ABC",
    "start_date":"2014-10-01",
    "end_date":"2014-10-30",
    "budget":"2000.0",
    "name":"UsedCar",
    "product_type": "Search",
    "utm_campaign_name": "UsedCar"
  }
]
```

#### Campaigns Results
Params: api_key(required), client_id(required), campaign_id || white_label_id (required), start_date(optional), end_date(optional)
##### Date Format: YYYYMMDD    
GET /clients/client_id/campaigns/campaign_id/campaign_results?api_key=apikey&start_date=20160501&end_date=20160530

##### Response example:  
```json
[
  {
    "impressions": 1406,
    "clicks": 1,
    "date": "2016-05-08"
  }
]
```