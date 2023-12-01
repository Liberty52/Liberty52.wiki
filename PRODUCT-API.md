# PRODUCT

PRODUCT 서버와 관련된 API 문서입니다.

PRODUCT 서버는 GUEST 및 USER의 상품 및 주문, 결제, 리뷰 등 상품과 관련된 서비스를 제공합니다.

<br>
<br>
<br>


## 장바구니


<details>
  <summary>장바구니 추가</summary>
<br>

DEPRECATED

author: @안수민

```
POST/cart-items/
Status: 
  201: 추가 성공
  404: productId에 해당하는 Product가 없거나 관련된 옵션이 없음

Request Header: {
 "authId" : ${userId}
}
POST /product/carts/custom-products
Request Header: AUTHORIZATION
Request body: {
      "dto": {
         "productId": string,
         "optionDetailIds": string[],
         "quantity": number
      },
    "imageFile": MultipartFile
}
```

바꾸는 중!

author: @안수민

```
POST /product/carts/custom-products
Request Header: AUTHORIZATION
body: {
	"dto": {
		"productName": string,
		"optionDetailIds": string[],
		"quantity": number
	},
	"imageFile": MultipartFile
}
```

</details>

<details>
  <summary>라이선스 상품 장바구니 추가</summary>
<br>

DEPRECATED

author: @안수민

```
POST/cart-items/
Status: 
  201: 추가 성공
  404: productId에 해당하는 Product가 없거나 관련된 옵션이 없음

Request Header: {
 "authId" : ${userId}
}
POST /product/carts/license-products
Request Header: AUTHORIZATION
Request body: {
      "dto": {
         "productId": string,
         "optionDetailIds": string[],
         "licenseOptionDetailId" : String,
         "quantity": number
      },
}
```
</details>






<details>
  <summary>장바구니 조회</summary>
<br>

DEPRECATED

author: @안수민


```
GET//product/carts
Status: 
  200: 조회 성공
  404: authId에 해당하는 cartItem이 없음

Request Header: {
 "authId" : ${userId}
}
```

바꾸는 중!

author: @안수민


```
GET /product/carts
Request Header: AUTHORIZATION
Response: {
    "customProdusts": [
        {
            "id": string, # 커스텀 프로덕트 아이디
            "productId": string, 상품아이디
            "name":    string,
            "imageUrl": string,
            "price": number,
            "quantity": number,
            "courierName" : string,
            "deliveryFee" : number,
            "isCustom" : boolean,
            "options": [
                {
                    "optionId": string, 
                    "optionName": string, 
                    "detailId": string, 
                    "detailName": string, 
                    "price": number,
                    "require": boolean
                }
             "license": [
                {
                    "optionId": string, 
                    "optionName": string, 
                    "detailId": string, 
                    "detailName": string, 
                    "price": number,
                }
            ]
              
        }
    ]
}
```
</details>







<details>
  <summary>장바구니 수정</summary>
<br>

author: @박찬길


```
PATCH /carts/custom-products/{customProductId}
Request Header: AUTHORIZATION 액세스 토큰 //authId
 {
	"dto": 
		{
		"optionDetailIds": string[],
		"quantity": number
		},
	"file": 
	{
	imageFile : MultipartFile,
	}
}
```

</details>

<details>
  <summary>장바구니 이미지 수정</summary>
<br>

author: @박찬길


```
PATCH /carts/custom-products/image/{customProductId}
Request Header: AUTHORIZATION 액세스 토큰 //authId

	"file": 
	{
	imageFile : MultipartFile,
	}
```

</details>

<details>
  <summary>라이선스 상품 장바구니 수정</summary>
<br>

author: @박찬길


```
PATCH /carts/license-products/{customProductId}
Request Header: AUTHORIZATION 액세스 토큰 //authId
 {
	"dto": 
		{
		"optionDetailIds": string[],
                "licenseOptionId" : String,
		"quantity": number
		},
	
}
```

</details>



<details>
  <summary>장바구니 삭제 - 장바구니 단건 삭제</summary>
<br>

author: @Jin Lee (Unlicensed)


```
DELETE /product/carts/custom-products/{customProductId}
Request Header: AUTHORIZATION
Status:
  204: 성공
  404: customProductId에 해당하는 리소스가 없음
  403:
    - 해당 CustomProduct가 요청자의 것이 아니어서 삭제할 수 없음
    - 해당 CustomProduct가 CartItem이 아니라 OrderItem이라 삭제할 수 없다
```  
</details>






<details>
  <summary>장바구니 삭제 - 장바구니 복수건 삭제</summary>
<br>

author: @Jin Lee (Unlicensed)


```
DELETE /product/carts/custom-products
Request Header: AUTHORIZATION
body: {
  "ids": string[] // ids of cartItems. not empty
}
Status:
  204: 성공
  400: validation error. ids에는 최소 하나의 요소가 있어야 한다.
  404: customProductId에 해당하는 리소스가 없음
  403:
    - 해당 CustomProduct가 요청자의 것이 아니어서 삭제할 수 없음
    - 해당 CustomProduct가 CartItem이 아니라 OrderItem이라 삭제할 수 없다
```

</details>







<details>
  <summary>비회원 장바구니 추가 - API 작성 필</summary>

</details>






<details>
  <summary>비회원 장바구니 조회 - API 작성 필</summary>

</details>






<details>
  <summary>비회원 장바구니 수정</summary>
<br>

author: @박찬길


```
PATCH /product/carts/customProducts/{customProductId}
Request Header: AUTHORIZATION 액세스 토큰 //guestId
 {
	"dto": 
		{
		"options": string[],
		"quantity": number
		},
	"file": 
	{
	imageFile : MultipartFile,
	}
}
```
</details>







<details>
  <summary>비회원 장바구니 삭제 - 장바구니 단건 삭제</summary>
<br>

author: @Jin Lee (Unlicensed)


```
DELETE /product/guest/carts/custom-products/{customProductId}
Request Header: {
  "Authorization": string // id of guset
}
Status:
  204: 성공
  400: 요청 헤더 Authorization 파싱 에러
  404: customProductId에 해당하는 리소스가 없음
  403:
    - 해당 CustomProduct가 요청자의 것이 아니어서 삭제할 수 없음
    - 해당 CustomProduct가 CartItem이 아니라 OrderItem이라 삭제할 수 없다
```
</details>






<details>
  <summary>비회원 장바구니 삭제 - 장바구니 복수건 삭제</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
DELETE /product/guest/carts/custom-products
Request Header: {
  "Authorization": string // id of guset
}
body: {
  "ids": string[] // ids of cartItems. not empty
}
Status:
  204: 성공
  400: validation error. ids에는 최소 하나의 요소가 있어야 한다.
  404: customProductId에 해당하는 리소스가 없음
  403:
    - 해당 CustomProduct가 요청자의 것이 아니어서 삭제할 수 없음
    - 해당 CustomProduct가 CartItem이 아니라 OrderItem이라 삭제할 수 없다
```
</details>






<details>
  <summary>장바구니 상품 정보(옵션) 조회</summary>
<br>

author: @안수민



```
GET /product/carts/productOptionInfo
Request Header: {
  "Authorization": string // id of guset
}
body: {
  [
        "productId": String,
        "isCustom" : boolean 
        "productOptionList": [
                "optionId": String,
                "optionName": String,
                "require": boolean,
                "optionDetailList": [
                        "optionDetailId": String,
                        "optionDetailName": String,
                        "price": int
                         ]
            ]
        "licenseOption": {
                 "licenseOptionId" : String 옵션ID
                 "optionName" :  String 옵션이름
                 "licenseOptionDetailList": [  
                          "licenseOptionDetailId" : String 라이센스 이미지 id
	                  "artName" : String 작품 이름
                          "artistName" : String 작가 이름
	                  "stock" : int 작품 수량
                          "price" : int 작품 가격
	                  "artUrl" : String 작품 이미지 url

                                ]
                       }
   ]
}
Status:
  200: 성공
```
</details>







<br>
<br>
<br>


## 주문 및 결제



<details>
  <summary>주문 - 가상계좌 리스트 조회</summary>
<br>

@황승호 (Unlicensed) 



```
GET /product/vbanks

>> REQUEST
<<

>> REPSONSE
data:
{
  "vbanks": [
    {
      "vbankId": string,            // 가상계좌 ID
      "bankOfVBank": string,        // 가상계좌 은행
      "accountNumber": string,      // 가상계좌 계좌번호
      "holder": string,             // 가상계좌 예금주명
      "vbank": string,              // 가상계좌 정보 ("{은행} {계좌번호} {예금주명}")
      "createdAt": string,          // 생성 일시
      "updatedAt": string           // 수정 일시
    }
  ]
}

status:
200: OK
<<
```
</details>














<details>
  <summary>주문 - 단건 카드결제 주문 - 주문 데이터 생성</summary>
<br>

@황승호 (Unlicensed) 



```
POST /product/orders/card

>> REQUEST
headers:
  Authorization: {jwt token}
  Content-Type: 'multipart/form-data'
  
data:
{
  "dto": {
    "productDto": {
      "productName": string,          // 상품 이름
      "optionDetailIds": string[],    // 옵션 디테일 아이디 배열.
      "quantity": number,             // 수량
      "orderOptions": string[]        // 주문 옵션 이름 배열. (현재 사용 X)
    },
    "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    }
  },
  "imageFile": File                   // 커스텀 이미지 파일
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
401: Unauthorized.    인증 실패.
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>








<details>
  <summary>주문 - 복수건(장바구니) 카드결제 주문 - 주문 데이터 생성</summary>
<br>

@황승호 (Unlicensed) 



```
POST /product/orders/card/carts

>> REQUEST
headers:
  Authorization: {jwt token}
  
data:
{
  "customProductIdList": string[],    // 장바구니의 커스텀 상품 ID 배열
  "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    }
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
401: Unauthorized.    인증 실패.
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>








<details>
  <summary>주문 - 카드결제 주문 - 카드결제 최종승인 확인</summary>
<br>
@황승호 (Unlicensed) 


```
GET /product/orders/card/{orderId}/confirm

>> REQUEST
Path Variable
  "orderId": 주문 ID
headers:
  Authorization: {jwt token}
<<

>> RESPONSE
data:
{
  "orderId": string,      // 주문 ID
  "orderNum": string      // 주문 번호
}

status:
200: OK.            카드결제 최종 승인 확인.
400: Bad Request.   잘못된 요청. (요청자체가 잘못되었거나, 위조된 결제를 요청한 경우)
401: Unauthorized.  토큰 인증 실패.
404: Not Found.     리소스 없음.
500: Internal Server Error.
<<
```
</details>








<details>
  <summary>주문 - 단건 가상계좌 결제 주문 </summary>
<br>

@황승호 (Unlicensed) 





```
POST /product/orders/vbank

>> REQUEST
headers:
  Authorization: {jwt token}
  Content-Type: 'multipart/form-data'
  
data:
{
"dto": {
    "productDto": {
      "productName": string,          // 상품 이름
      "optionDetailIds": string[],    // 옵션 디테일 아이디 배열.
      "quantity": number,             // 수량
      "orderOptions": string[]        // 주문 옵션 이름 배열. (현재 사용 X)
    },
    "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    },
    "vbankDto": {
      "vbankInfo": string,            // 가상계좌 정보 (ex. "하나은행 123xxxx 리버티")
      "depositorName": string,        // 입금자명. (미입력 시 주문자명으로 기본 설정)
      "isApplyCashReceipt": boolean   // 현금영수증 신청 여
    }
  },
  "imageFile": File                   // 커스텀 이미지 파일
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
401: Unauthorized.    인증 실패.
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>










<details>
  <summary>주문 - 복수건(장바구니) 가상계좌 결제 주문</summary>
<br>

@황승호 (Unlicensed) 




```
POST /product/orders/vbank/carts

>> REQUEST
headers:
  Authorization: {jwt token}
  
data:
{
  "customProductIdList": string[],    // 장바구니의 커스텀 상품 ID 배열
  "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    },
    "vbankDto": {
      "vbankInfo": string,            // 가상계좌 정보 (ex. "하나은행 123xxxx 리버티")
      "depositorName": string,        // 입금자명. (미입력 시 주문자명으로 기본 설정)
      "isApplyCashReceipt": boolean   // 현금영수증 신청 여
    }
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
401: Unauthorized.    인증 실패.
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>










<details>
  <summary>주문 내역 조회 - 주문 리스트</summary>
<br>
author : @규현 (Unlicensed) 

user : @최선정 (Unlicensed)


```
[GET] /product/orders
header : {
Authorization  : 엑세스 토큰
}

-------------------------------------------------
response
[
   {
      "orderId" : "string",
      "orderDate":"string",
      "orderStatus":"string",
      "address":"string",
      "receiverEmail":"string",
      "receiverPhoneNumber":"string",
      "receiverName":"string",
      "productRepresentUrl":"string",
      "products":[
         {
            "name":"string",
            "quantity":"number",
            "price":"number"
         }
      ]
   }
]
```
</details>











<details>
  <summary>주문 내역 조회 - 주문 단건 상세정보 조회</summary>
<br>
author : @규현 (Unlicensed) 

user : @최선정 (Unlicensed)


```
[GET]/product/orders/{orderId} <- 주문 리스트에서 전달받은 ID
header{
 Authorization : 엑세스 토큰
}

{
   "orderId" : "string",
   "orderDate":"string",
   "orderStatus":"string",
   "address":"string",
   "receiverEmail":"string",
   "receiverPhoneNumber":"string",
   "receiverName":"string",
   "productRepresentUrl":"string",
   "products":[
      {
         "name":"string",
         "quantity":"number",
         "price":"number",
         "productUrl":"string",
         "options" : [
            "string" ...
         ]
      }
   ],
   "totalProductPrice":"number",
   "deliveryFee":"number",
   "totalPrice":"number",
   "orderNum": "string",
   "paymentType": "string",
   "paymentInfo": "object",
   "customerName": "string",
   "orderDelivery": {
     "id": "string",
     "code": "string", // 택베사 코드
     "name": "string", // 택배사 이름
     "trackingNumber": "string", // 운송장번호
     "createdAt": "datetime",
     "updatedAt": "datetime"
   }
}
```
</details>











<details>
  <summary>주문 - 비회원 단건 카드결제 주문 - 주문 데이터 생성</summary>
<br>

@황승호 (Unlicensed) 




```
POST /product/guest/orders/card

>> REQUEST
headers:
  Authorization: {receiverPhoneNumber} // 수취자 휴대폰 번호
  
data:
{
  "dto": {
    "productDto": {
      "productName": string,          // 상품 이름
      "options": string[],            // 옵션 이름 배열. (ex. "이젤 거치형", "1mm ...", "...")
      "quantity": number,             // 수량
      "orderOptions": string[]        // 주문 옵션 이름 배열. (현재 사용 X)
    },
    "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    }
  },
  "imageFile": File                   // 커스텀 이미지 파일
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>










<details>
  <summary>주문 - 비회원 복수건(장바구니) 카드결제 주문 - 주문 데이터 생성</summary>
<br>

@황승호 (Unlicensed) 



```
POST /product/guest/orders/card/carts

>> REQUEST
headers:
  Authorization: {guest UUID}         // Cookie's guest 값.
  
data:
{
  "customProductIdList": string[],    // 장바구니의 커스텀 상품 ID 배열
  "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    }
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>










<details>
  <summary>주문 - 비회원 카드결제 주문 - 카드결제 최종승인 확인</summary>
<br>

@황승호 (Unlicensed) 




```
GET /product/guest/orders/card/{orderId}/confirm

>> REQUEST
Path Variable
  "orderId": 주문 ID
headers:
  Authorization: {receiverPhoneNumber}      // 수취자 휴대폰 번호.
<<

>> RESPONSE
data:
{
  "orderId": string,      // 주문 ID
  "orderNum": string      // 주문 번호
}

status:
200: OK.            카드결제 최종 승인 확인.
400: Bad Request.   잘못된 요청. (요청자체가 잘못되었거나, 위조된 결제를 요청한 경우)
404: Not Found.     리소스 없음.
500: Internal Server Error.
<<
```

</details>









<details>
  <summary>주문 - 비회원 단건 가상계좌 결제 주문 - 주문 데이터 생성</summary>
<br>

@황승호 (Unlicensed) 



```
POST /product/guest/orders/vbank

>> REQUEST
headers:
  Authorization: {receiverPhoneNumber} // 수취자 휴대폰 번호
  Content-Type: 'multipart/form-data'
  
data:
{
"dto": {
    "productDto": {
      "productName": string,          // 상품 이름
      "optionDetailIds": string[],    // 옵션 디테일 아이디 배열.
      "quantity": number,             // 수량
      "orderOptions": string[]        // 주문 옵션 이름 배열. (현재 사용 X)
    },
    "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    },
    "vbankDto": {
      "vbankInfo": string,            // 가상계좌 정보 (ex. "하나은행 123xxxx 리버티")
      "depositorName": string,        // 입금자명. (미입력 시 주문자명으로 기본 설정)
      "isApplyCashReceipt": boolean   // 현금영수증 신청 여
    }
  },
  "imageFile": File                   // 커스텀 이미지 파일
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```

</details>









<details>
  <summary>주문 - 비회원 복수건(장바구니) 가상계좌 결제 주문 - 주문 데이터 생성</summary>
<br>
@황승호 (Unlicensed) 




```
POST /product/guest/orders/vbank/carts

>> REQUEST
headers:
  Authorization: {guest UUID}         // Cookie's guest 값.
  
data:
{
  "customProductIdList": string[],    // 장바구니의 커스텀 상품 ID 배열
  "destinationDto": {
      "receiverName": string,         // 수취자 이름
      "receiverEmail": string,        // 수취자 이메일
      "receiverPhoneNumber": string,  // 수취자 휴대폰번호
      "address1": string,             // 수취자 도로명주소
      "address2": string,             // 수취자 상세주소
      "zipCode": string               // 수취자 우편번호
    },
    "vbankDto": {
      "vbankInfo": string,            // 가상계좌 정보 (ex. "하나은행 123xxxx 리버티")
      "depositorName": string,        // 입금자명. (미입력 시 주문자명으로 기본 설정)
      "isApplyCashReceipt": boolean   // 현금영수증 신청 여
    }
}
<<

>> RESPONSE
data:
{
  "merchantId": string,               // 주문 ID
  "orderNum": string,                 // 주문 번호
  "amount": number                    // 주문 수량
}

status:
201: Created.         주문 성공.
400: Bad Request.     잘못된 요청. (Request Header 및 Data 요청 불충분)
404: Not Found.       리소스 없음. (Product 정보가 없을 경우 등)
500: Internal Server Error.
<<
```
</details>










<details>
  <summary>주문 - 비회원 주문 조회</summary>
<br>
author : @규현 (Unlicensed) 

사용자 : @최선정 (Unlicensed)



```
[GET] /product/guest/orders/{orderId}

header AUTHORIZATION : 연락처

{
   "orderId" : "string",
   "orderDate":"string",
   "orderStatus":"string",
   "address":"string",
   "receiverEmail":"string",
   "receiverPhoneNumber":"string",
   "receiverName":"string",
   "productRepresentUrl":"string",
   "products":[
      {
         "customProductId" : "string",
         "name":"string",
         "quantity":"number",
         "price":"number",
         "productUrl":"string",
         "options" : [
            "string" ...
         ]
      }
   ],
   "totalProductPrice":"number",
   "deliveryFee":"number",
   "totalPrice":"number"
   "orderNum": "string",
   "paymentType": "string",
   "paymentInfo": "object",
   "customerName": "string",
   "orderDelivery": {
     "id": "string",
     "code": "string", // 택베사 코드
     "name": "string", // 택배사 이름
     "trackingNumber": "string", // 운송장번호
     "createdAt": "datetime",
     "updatedAt": "datetime"
   }
}
```

</details>










<details>
  <summary>주문 취소</summary>
<br>

@황승호 (Unlicensed) 



```
POST /product/orders/cancel

>> REQUEST
headers:
	Authorization: jwt token or guest phoneNo

data:
{
	"orderId": string Not Blank,	// 주문 ID
	"reason": string Not Blank,		// 주문 취소 사유
	
	// 이하 가상계좌만
	"refundBank": string,			// 환불 계좌 은행 (ex. 국민은행, 하나은행, etc.)
	"refundHolder": string,			// 환불 계좌 예금주명
	"refundAccount": string,		// 환불 계좌 번호
	"refundPhoneNum": string		// 환불 계좌 예금주 연락처
}
<<

>> RESOPONSE
data:
{
	"message": string
	// 바로 주문 취소 시, '주문이 취소되었습니다.'
	// 주문 취소 요청 시, '주문 취소가 요청되었습니다.'
}

status:
200:OK            주문 취소 성공
400:BadRequest    RequestData의 파라미터를 잘못 요청한 경우, 또는 이미 주문 취소한 경우, 주문 상태가 ORDERED 이상인 경우
401:Unauthorized  JWT 토큰이 유효하지 않은 경우
403:Forbidden     요청자의 주문이 아닌 경우
404:NotFound      요청 주문이 없는 경우
500:InternalServerError 서버 내부 오류
```

</details>






<br>
<br>
<br>

## 리뷰

<details>
<summary>리뷰 추가 </summary>
<br>

author: @박찬길


```
POST /reviews
Authorization Header

dto: {
  "productName": String //NotBlank
  "rating": number // NotNull, Min(1), Max(5)
   "content" : string //NotEmpty, MinSize(1), MaxSize(1000)
   "orderId": string // NotEmpty
}
images : MultipartFile[]
Response Status
  201: Success
  404: Product,Order not found
```
</details>













<details>
<summary>리뷰 수정 (전체)</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
PUT /reviews/{reviewId}
Authorization Required

Request FormData: {
  "dto": {
    "rating": number, // NotNull, Min(1), Max(5)
    "content": string // NotEmpty, MinSize(1), MaxSize(1000)
  },
  images: MultipartData[] // MinSize(1), MaxSize(10)
}

Response Status:
  204: Success
  400: Invalid body or somthing
  403: Forbbiden. Not your Review
  404: Review not found by reviewId
  
Note:
  삭제하지 않을 이미지도 삭제 후 다시 업로드 (새로운 ID, URL 부여됨)
```
</details>















<details>
<summary>리뷰 수정 (별점, 내용)</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
PATCH /reviews/{reviewId}
Authorization Required

Request Body: {
  "rating": number, // NotNull, Min(1), Max(5)
  "content": string // NotEmpty, MinSize(1), MaxSize(1000)
}

Response Status
  204: Success
  400: Invalid body or somthing
  403: Forbbiden. Not your Review
  404: Review not found by reviewId
```
</details>














<details>
<summary>리뷰 수정 (이미지 추가)</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
POST /reviews/{reviewId}/images
Authorization Required

Request FormData: {
  "images": MultipartFile[] // MinSize(1), MaxSize(10)
}

Response Status
  204: Success
  400: Invalid body or somthing
  403: Forbbiden. Not your Review
  404: Review not found by reviewId

Note
  하나의 리뷰에는 최대 10개의 이미지를 첨부할 수 있습니다. 상한을 초과하는 요청에 대해서 기존 이미지 포함 10개까지만 저장하고 나머지는 무시합니다.
  ex) 이미 이미지가 5개 첨부되어있는 리뷰에 대해 6개의 이미지를 추가하면 마지막 한 개는 무시됩니다.
```
</details>














<details>
<summary>리뷰 수정 (이미지 제거)</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
DELETE /reviews/{reviewId}/images
Authorization Required

Request Body: {
  "urls": string[] // NotEmpty
}

Response Status
  204: Success
  400: Invalid body or somthing
  403: Forbbiden. Not your Review
  404: Review not found by reviewId

Note
  이미지 URL을 기반으로 첨부 이미지를 제거합니다.
```
</details>














<details>
<summary>리뷰 조회</summary>
<br>

author : @규현 (Unlicensed) 

productId 에는 LIB-001 을 넣어주시면 됩니다.


```
[GET] /product/reviews/products/{productId}?size=number&page=number&photoFilter=boolean
// page는 0부터 시작, currentPage를 리턴 받았다면 currentPage 를 보내기,
// size는 한 화면에 몇개까지 출력할 지 설정
// photoFilter 포토 구매평만 보기

header : 
authorization : access_token or guestId or  null 
// 엑세스 토큰 전달 OR 비회원 주문 연락처 전달 OR 주문 안한 비회원의 조회(null)

response status : 200
리뷰가 없는 경우 -> contents가 비어있고 page값이 0인 경우
{
   "contents":[
      {
         "reviewId":"string", 리뷰 아이디
         "rating":"number",  평점
         "content":"string", 내용
         "imageUrls":[       첨부 이미지 주소
            "string..."
         ],
         "isYours":"boolean", 자신이 작성한 것인지 유무 // true 일 경우 삭제 or 수정 버튼 표기
         "authorName":"string",   작성자 표기내용
         "authorProfileUrl":"string",
         "replies":[
            {
               "replyId":"string",             답글 아이디
               "isYours":"boolean",            자신이 작성한 것인지 유무 // true 일 경우 삭제 or 수정 버튼 표기
               "authorName":"string",          작성자 닉네임
               "authorProfileUrl":"string",    작성자 프로필 사진 // null 일 경우엔 기본 이미지 표시
               "content":"string"              내용
            }
         ],
         "nofReply":"number"                  답글 수
      }
   ],
   "currentPage":"number",                  현재 페이지
   "startPage":"number",                    시작 페이지
   "lastPage":"number"                      마지막 페이지
}
```


![](https://velog.velcdn.com/images/gun_123/post/529bf71b-4e39-4c85-b538-03204bc73bb7/image.png)

![](https://velog.velcdn.com/images/gun_123/post/5e34d70d-c36a-4315-bedf-c5b1248b2845/image.png)
</details>














<details>
  <summary>리뷰(Review) 삭제</summary>
<br>

author: @안수민 


```
-회원
DELETE/reviews/{reviewId}
Authorization Header //reviewerId

Response Status
  200: Success
  404: reviewId not found
```
</details>



<br>
<br>


## 상품 정보

<details>
<summary>상품 리스트 조회</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
GET /products
페이징 가능. ?page=0&size=10&sort=price,desc&sort=name

Response Body: {
  contents: [{
    id: string,       LIB-001, 제품 아이디
    name: string,     Liberty 52_Frame,  제품 이름
    state: string,    onSale , 판매 상태
    price: number     100원 , 가격
    introductionImageUrl: string    상품소개 이미지
  }],
  totalCount: number,
  numberOfElements: number,
  pageNumber: number,
  hasPrev: boolean,
  hasNext: boolean,
  first: boolean,
  last: boolean
}

Response Status: 200
```
</details>




<details>
<summary>상품 상세 조회</summary>
<br>

author: @Jin Lee (Unlicensed) 


```
GET /products/{productId}
Response Body: {
  id: string,                  LIB-001, 제품 아이디
  name: string,                Liberty 52_Frame, 제품 이름
  state: string,               onSale ,  판매 상태
  price: number,                100원 ,   가격
  content: string    상품소개 이미지
  isCustom: boolean            상품타입 커스텀 여부
  courierName: string          택배회사
  deliveryFee: int             택배비

  options: [{
    id: string,               옵션 아이디
    name: string,             옵션 이름
    require: boolean,         옵션 필수 여부
    optionItems: [{
      id: string,             상세 옵션 아이디
      name: string,           이젤 거치형/벽걸이형  상세 옵션 이름
      price: number           상세 옵션 추가 요금
      isOnSale; boolean       상세 옵션 품절 여부
      stock: Integer          상품 옵션 재고량
    }]
  }]
}

Response Status:
  200: Success
  404: productId에 해당하는 Product가 없음
```
</details>



## 이미지

<details>
<summary>업스케일링</summary>
<br>

author: @jinlee0
```yaml
# authorization required
mehotd: POST
url: /images/upscaling
request-body:
  url: string
  scale: number
```
</details>

## 라이선스 이미지

<details>
<summary> 라이센스 이미지 조회</summary>
<br>


@안수민(Unlicensed) 


```java
GET /licenseImage

RESPONSE
{
     [
        imageId : 라이센스 이미지 id
	artistName : 작가 이름
	artName : 작품 이름
	startDate : 이벤트 시작일
	endDate : 이벤트 종료일
	imageUrl : 작품 이미지 url
	stock : 작품 수량
      ]
}
``` 
</details>

## 라이선스 옵션
<details>
<summary> 라이센스 옵션 조회</summary>
<br>


@안수민(Unlicensed) 


```java
GET /licenseProductOptionInfo/{productId}

RESPONSE
{
  id String : 옵션ID
  name String : 옵션이름
    optionItems: [
        id String : 라이센스 이미지 id
	artName String : 작품 이름
        artistName String : 작가 이름
	stock int :작품 수량
	artUrl String : 작품 이미지 url
	price int : 작품 가
      ]
}
``` 
</details>