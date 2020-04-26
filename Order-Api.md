## New Order
**[Http Hook]**: `YourUrl?type=NewOrder`

Body:
```json
{
      "shopLocation":{
        "latitude":23.83991683987838,
        "longitude":90.37606490552253
      },
      "shopperLocation":{
        "latitude":0,
        "longitude":0
      },
      "_id":"5e8b73af5c4f0300160b3dae",
      "deliverymanId":"5e76187e37939f001692bc10",
      "orderNumber":"ord-006729",
      "shopId": "5e3b1dabe991a22c1f3a098c",
      "address":"House: 1,Flat: 1,Avenue: 1,Road: 1,Area:Anwar General Store (Rupnagar Abashik)",
      "totalPrice":794,
      "shopName":"Anwar General Store (Rupnagar Abashik)",
      "productCount":3,
      "shopperName":"shuvo",
      "deliveryTime":"12:53 am",
      "__v":0
    }
```
## Order Update
**[Api Http Post]**: `api/ordertracking/app/order/update`

Request Payload at body:
```json
{ 
    "date" : "2020-04-30T07:10:00.000+0000", 
    "orderNumber" : "ord-006812", 
    "orderItems" : [
        {
            "name" : "Chicken Eggs (Deshi)", 
            "quantity" : 1, 
            "unitPrice" : 133, 
            "packName" : "12pcs", 
            "packId" : "5e47d71ca02d891390c4d098", 
            "productCode" : "vri-019775"
        }, 
        {
            "name" : "Chicken Eggs (Layer)", 
            "quantity" : 2, 
            "unitPrice" : 114, 
            "packName" : "12pcs", 
            "packId" : "5e47d71aa02d891390c4d06e", 
            "productCode" : "vri-019774"
        }, 
    ], 
    "isScheduleDelivery" : true, 
    "scheduleDeliveryTime" : 1587808778878.0
}
```

**[Http Hook]**: `YourUrl?type=OrderUpdated`

Body:
```json
{ 
    "orderNumber" : "ord-006812", 
}
```
## Order Cancel 

**[Api Http Post]**: `api/ordertracking/app/cancel`

Request Payload at body:

```json
{ 
    "orderNumber" : "ord-006812"
}
```
**[Http Hook]**: `YourUrl?type=OrderCanceled`

Body:
```json
{ 
    "orderNumber" : "ord-006812" 
}
```

## Order State Change
**[Api Http Post]**: `api/ordertracking/app/changeState`

Body:
```json
{ 
    "orderNumber" : "ord-006812", 
    "state" : "buying"
}
```
Allowed Status:

* `pickup`
* `buying`
* `OnTheWay`

## Order Accept
**[Api Http Post]**: `/api/work/app/accept`

Request Payload at body:
```json
{ 
    "orderNumber" : "ord-006812" 
}
```

## Accepted Order List
**[Api Http Get]**: `/api/ordertracking/app/deliveryman/accepted`

Body:
```json
{
  "isSuccess":true,
  "data":[
    {
      "orderNumber":"ord-006729",
      "status":"pickup",
      "address":"House: 1,Flat: 1,Avenue: 1,Road: 1,Area:Anwar General Store (Rupnagar Abashik)",
      "deliveryTime":"12:53 am",
      "instructions":"",
      "payToShop":794,
      "shopperWillPay":814,
      "discount":0,
      "deliveryFee":20,
      "orderItems":[
        {
          "_id":"5e8b73af5c4f0300160b3da7",
          "name":"Bangla Product Name",
          "quantity":1,
          "unitPrice":665,
          "packName":"Bangla Pack Name",
          "packId":"5e47d6faa02d891390c4ccb5",
          "productCode" : "vri-019775"
        },
        {
          "_id":"5e8b73af5c4f0300160b3da6",
          "name":"Bangla Product Name",
          "quantity":1,
          "unitPrice":48,
          "packName":"Bangla Pack Name",	
          "packId":"5e47d6f7a02d891390c4cc68",
          "productCode" : "vri-019775"
        },
        {
          "_id":"5e8b73af5c4f0300160b3da5",
          "name":"Bangla Product Name",
          "quantity":1,
          "unitPrice":81,
          "packName":"Bangla Pack Name",
          "packId":"5e47d6f9a02d891390c4cc99",
          "productCode" : "vri-019775"
        }],
      "shopperName":"shuvo",
      "shopperPhone":"01756192523",
      "shopName":"Anwar General Store (Rupnagar Abashik)",
      "shopPhone":"01719321589",
      "shopLocation":{
        "latitude":23.83991683987838,
        "longitude":90.37606490552253
      },
      "shopperLocation":{
        "latitude":0,
        "longitude":0
      }
    }]
}
```
## Order Complete
Api [Http Post]: `/api/ordertracking/app/complete`

Request Payload at body:
```json
{ 
    "orderNumber" : "ord-006812", 
}
```
## Order History

Api [Http Post]: `/api/orderhistory/app/history`

Request Payload at body:
```json
{ 
    "date" : 1587737477265
}
```

Response :
```json
{
  "isSuccess":true,
  "data":{
    "orders":[
      {
        "orderNumber":"ord-006724",
        "status":"completed",
        "address":"House: 1179,Flat: 05,Avenue: 12,Road: 10,Area:Anwar General Store (Rupnagar Abashik)",
        "deliveryTime":"09:55 pm",
        "instructions":"",
        "payToShop":1170,
        "shopperWillPay":1190,
        "discount":0,
        "deliveryFee":20,
        "orderItems":[
          {
            "_id":"5e88a700ce00d600165a09c2",
            "name":"Fresh Soyabean Oil,,",
            "quantity":1,
            "unitPrice":220,
            "packName":"2ltr",
            "packId":"5e47d6d8a02d891390c4c8e1",
            "productCode" : "vri-019775"
          },
          {
            "_id":"5e88a700ce00d600165a09c1",
            "name":"Rupchanda Soyabean Oil (poly)..",
            "quantity":1,
            "unitPrice":120,
            "packName":"1ltr",
            "packId":"5e47d6d6a02d891390c4c8b0",
            "productCode" : "vri-019775"
          }],
        "shopperName":"Plabon",
        "shopperPhone":"01708459008",
        "shopName":"Anwar General Store (Rupnagar Abashik)",
        "shopPhone":"01719321589",
        "shopLocation":{
          "latitude":23.83991683987838,
          "longitude":90.37606490552253
        },
        "shopperLocation":{
          "latitude":23.8397743,
          "longitude":90.3757784
        },
        "shopId":"5e3b1dabe991a22c1f3a098c"
      }],
    "totalPayToShop":9150,
    "totalDiscount":0,
    "totalDeliveryFee":280,
    "totalShopperWillPay":9430,
    "amountByShop":[
      {
        "key":"Anwar General Store (Rupnagar Abashik)",
        "value":"6481"
      }]
  }
}
```

## Single Order

Api [Http Get]: `/api/ordertracking/app/details?orderNumber=ord-006812`

Request Payload at body:
Body:
```json
{
  "isSuccess":true,
  "data": {
      "orderNumber":"ord-006729",
      "status":"pickup",
      "address":"House: 1,Flat: 1,Avenue: 1,Road: 1,Area:Anwar General Store (Rupnagar Abashik)",
      "deliveryTime":"12:53 am",
      "instructions":"",
      "payToShop":794,
      "shopperWillPay":814,
      "discount":0,
      "deliveryFee":20,
      "orderItems":[
        {
          "_id":"5e8b73af5c4f0300160b3da7",
          "name":"Bangla Product Name",
          "quantity":1,
          "unitPrice":665,
          "packName":"Bangla Pack Name",
          "packId":"5e47d6faa02d891390c4ccb5",
          "productCode" : "vri-019775"
        },
        {
          "_id":"5e8b73af5c4f0300160b3da6",
          "name":"Bangla Product Name",
          "quantity":1,
          "unitPrice":48,
		  "packName":"Bangla Pack Name",	
          "packId":"5e47d6f7a02d891390c4cc68",
          "productCode" : "vri-019775"
        },
        {
          "_id":"5e8b73af5c4f0300160b3da5",
          "name":"Bangla Product Name",
          "quantity":1,
          "unitPrice":81,
          "packName":"Bangla Pack Name",
          "packId":"5e47d6f9a02d891390c4cc99",
          "productCode" : "vri-019775"
        }],
      "shopperName":"shuvo",
      "shopperPhone":"01756192523",
      "shopName":"Anwar General Store (Rupnagar Abashik)",
      "shopPhone":"01719321589",
      "shopLocation":{
        "latitude":23.83991683987838,
        "longitude":90.37606490552253
      },
      "shopperLocation":{
        "latitude":0,
        "longitude":0
      }
    }
}
```