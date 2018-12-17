# Getting Started with Hookers API

Protocol : **http**

Test host : **localhost**

Port : **8081** 

General requests :

* [restaurantsList](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request)

* [hookahMenu](https://github.com/istominaver/HookahsServer/wiki/hookahMenu-request)

* [ordersList](https://github.com/istominaver/HookahsServer/wiki/ordersList-request)

* [hookahMastersList](https://github.com/istominaver/HookahsServer/wiki/hookahMastersList-request)

Client requests :
 
* [makeOrder](https://github.com/istominaver/HookahsServer/wiki/makeOrder-request)

* **estimate**

* [clientAuth](https://github.com/istominaver/HookahsServer/wiki/clientAuth-request)

* [checkConfirmationCode](https://github.com/istominaver/HookahsServer/wiki/checkConfirmationCode-request)

* [orderAmountCounting](https://github.com/istominaver/HookahsServer/wiki/orderAmountCounting-request)

Employee requests :

* [startWorkingDay](https://github.com/istominaver/HookahsServer/wiki/startWorkingDay-request)

* [endWorkingDay](https://github.com/istominaver/HookahsServer/wiki/endWorkingDay-request)

* [hookahMix](https://github.com/istominaver/HookahsServer/wiki/hookahMix-request)

Every **response** contains next core parameters:

| Name        | Value           | Sample           |
| ------------- |:-------------:|:-------------:|  
| action     | string that indicates what kind of request was done | "mixesList" |
| result     | string that indicates if result of request execution was success or not | "ok" |
| reqId     | string with unique request identifier | "1540760755020" |
| data     | object that includes the results of request execution | _see sample of response data in any request description, for example_ [restaurantsList](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |


Response with query error:

    {
    "status": 400,
    "statusText": "Bad Request",
    "errors": [
        {
            "field": [
                "restaurantId"
            ],
            "location": "query",
            "messages": [
                "\"restaurantId\" is required"
            ],
            "types": [
                "any.required"
            ]
        }
    ]
    }


