# Getting Started with Hookers API

Protocol : **http**

Test host : **localhost**

Port : **8081** 

Client requests :
 
* [restaurantsList](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request)

* [makeOrder](https://github.com/istominaver/HookahsServer/wiki/makeOrder-request)

* [hookahMenu](https://github.com/istominaver/HookahsServer/wiki/hookahMenu-request)

* [ordersList](https://github.com/istominaver/HookahsServer/wiki/ordersList-request)

* [hookahMastersList](https://github.com/istominaver/HookahsServer/wiki/hookahMastersList-request)

* **estimate**

* **auth**

* [startWorkingDay](https://github.com/istominaver/HookahsServer/wiki/startWorkingDay-request)

* [endWorkingDay](https://github.com/istominaver/HookahsServer/wiki/endWorkingDay-request)

* [orderAmountCounting](https://github.com/istominaver/HookahsServer/wiki/orderAmountCounting-request)

Employee requests :

Every **response** contains next core parameters:

| Name        | Value           | Sample           |
| ------------- |:-------------:|:-------------:|  
| action     | string that indicates what kind of request was done | "mixesList" |
| result     | string that indicates if result of request execution was success or not | "ok" |
| reqId     | string with unique request identifier | "1540760755020" |
| data     | object that includes the results of request execution | _see sample of response data in any request description, for example_ [restaurantsList](https://github.com/istominaver/HookahsServer/wiki/restaurantsList-request) |







