# ADMIN API

ADMIN 서버와 관련된 API 문서입니다. 

ADMIN 서버의 목적은 관리자가 각 서비스의 리소스들을 관리할 수 있도록 하는 것이며, 실제 리소스의 관리는 각 서비스에서 수행되며, ADMIN 서버는 각 서비스의 리소스를 관리할 수 있는 인터페이스 역할을 합니다. 

ADMIN 서버의 모든 API는 ADMIN 계정에 한하여 제공됩니다.

ADMIN 서버의 API는 각 도메인의 서비스에게 Feign Client를 통해 요청 및 응답된 결과를 반환합니다.

<br>
<br>
<br>

## 관리자 인증


<details>
  <summary>관리자 로그인</summary>
<br>

@황승호 (Unlicensed) 


```
POST /admin/login

>> REQUEST
Body: 
{
	"id": string Not Blank,
	"password": string Not Blank
}
// 기존 로그인의 'email'과 관리자 로그인의 'id'가 DTO 필드 이름이 상이하기에, 요청 시 주의하길 바람.
// 관리자 로그인의 요청 DTO의 아이디에 해당하는 필드의 이름은 'id'여야 함.
<<

>> RESPONSE
header
{
    "access": string,     // 액세스 토큰
    "refresh": string     // 리프레시 토큰
}

data(JSON)
{
	"name": string,
	"role": string
}

status
200 OK - 로그인 성공
400 BadRequest - 잘못된 요청 (요청 DTO의 필드 이름이 옳지 않거나 값이 비어있을 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 로그인을 시도한 경우 등)
500 InternalServerError - 서버 내부 오류
<<
```

주의: Request JSON 중 아이디에 해당하는 키 값은 email이 아니라 id입니다.

임시 관리자 계정


| ID                   | PW         | NAME       |
|----------------------|------------|------------|
| admin                | admin      | 관리자     |
| mju.omnm@gmail.com   | admin      | OMNM_관리자|
| admin@liberty.com    | admin      | LIBERTY_관리자 |

</details>
 
<br>
<br>
<br>

 

## 회원 관리
 

<br>
<br>
<br>


## 공지사항 관리

<details>
  <summary>[관리자] 공지사항 조회 API - 공지사항 리스트 조회</summary>
<br>

@황승호 (Unlicensed) 


```
GET /admin/notices?page={number}&size={number}

>> REQUEST
headers:
Authorization: access_token
<<

>> RESPONSE
data(JSON)
{
	"contents": [					
		"noticeId": string,			// 공지사항 ID
		"title": string,			// 공지사항 제목
		"createdAt": string			// 공지사항 생성일자
	],
	"startPage": number,			// 시작 페이지
	"currentPage": number,			// 현재 페이지
	"lastPage": number,				// 마지막 페이지
	"totalPage": number,			// 총 페이지 수
	"totalCount": number			// 전체 데이터 수
}

status
200 OK - 조회 성공
400 BadRequest - 잘못된 요청 (page나 size 등이 유효하지 않은 경우)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>


<details>
  <summary>[관리자] 공지사항 조회 API - 공지사항 단건 상세정보 조회</summary>
<br>


@황승호 (Unlicensed) 


```
GET /admin/notices/{noticeId}

>> REQUEST
headers:
Authorization: access_token
<<

>> RESPONSE
data(JSON)
{
	"noticeId": string,			// 공지사항 ID
	"title": string,			// 공지사항 제목
	"content": string,			// 공지사항 내용
	"createdAt": string,		// 공지사항 생성일자
	"commentable": boolean		// 공지사항 댓글 작성 가능 여부
}

status
200 OK - 조회 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>

<br>
<br>
<br>


## 문의 및 문의 답변 관리
 
<br>
<br>
<br>

 

## 리뷰 및 리뷰 답변 관리
 
<br>
<br>
<br>

 

## 주문 관리
<details>
  <summary> [관리자] 주문 상태 변경 </summary>
  <br>
  author: @박찬길 (Unlicensed) 

```
PUT  /admin/orders/{orderId}/status
Authorization : LB-Role
Request Param : 요청한 상태 입력
```
</details>



<details>
  <summary>[관리자] 주문 내역 조회 - 주문 리스트 조회</summary>
<br>


author: @황승호 (Unlicensed) 


```
GET /admin/orders?page={number}&size={number}
// page는 0부터 시작. currentPage를 받았다면 currentPage로 요청
// size는 한 화면에 몇 개의 주문을 출력할지 설정

>> REQUEST
headers:
Authorization: access_token
<<

>> RESPONSE
data (JSON)
{
	"orders": [
		"orderId": string,		// 주문ID
		"orderNumber": string,	// 주문번호
		"productName": string,	// 상품명
		"orderDate": string,	// 주문일자
		"customerName": string,	// 고객명
		"orderStatus": string	// 주문상태
	],
	"currentPage": number,		// 현재 페이지 수
	"startPage": number,		// 시작 페이지 수
	"lastPage": number,			// 마지막 페이지 수
	"totalLastPage": number		// 전체 페이지 수
}

status
200 OK - 조회 성공 (만일 주문이 하나도 없을 경우에도, 200 응답하며 orders 배열이 empty)
400 BadRequest - 잘못된 요청 (page나 size를 잘못 요청할 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않았을 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청했을 경우 등)
<<
```
</details>




<details>
  <summary>[관리자] 주문 내역 조회 - 주문 상세정보 조회</summary>
<br>


author: @황승호 (Unlicensed) 


```
GET /admin/orders/{orderId}
// orderId: 주문 ID

>> REQUEST
headers:
Authorization: access_token
<<

>> RESPONSE
data (JSON)
{
	"orderId": string,				// 주문 ID
	"orderDate": string,			// 주문 일자		
	"orderStatus": string,			// 주문 상태
	"address": string,				// 수취자 주소
	"receiverEmail": string,		// 수취자 이메일
	"receiverName": string,			// 수취자 이름
	"receiverPhoneNumber": string,	// 수취자 휴대폰번호
	"productRepresentUrl": string,	// 상품 대표이미지 URL
	"totalProductPrice": number,	// 상품 전체 가격 (배송비 제외)
	"deliveryFee": number,			// 배송비
	"totalPrice": number,			// 주문 전체 가격 (배송비 포함)
	"orderNum": string,				// 주문 번호
	"paymentType": string,			// 결제 타입 ("신용카드", "가상 계좌")
	"paymentInfo": object,			// 결제 정보 (하단 참고)
	"products": [					// 주문 커스텀 상품 정보 배열
		"name": string,					// 각 커스텀 상품 이름
		"quantity": number,				// 각 커스텀 상품 수량
		"price": number,				// 각 커스텀 상품 가격
		"productUrl": string,			// 각 커스텀 상품 이미지 URL
		"options": array(string)		// 각 커스텀 상품의 옵션 배열
	],
	"customerName": string			// 주문자 이름
        "orderDelivery": {
          "id": "string",
          "code": "string", // 택베사 코드
          "name": "string", // 택배사 이름
          "trackingNumber": "string", // 운송장번호
          "createdAt": "datetime",
          "updatedAt": "datetime"
        }
}

// Object PaymentInfo: 결제타입이 신용카드와 가상계좌에 따라 서로 다른 객체로 반환
case 신용카드
{
	"cardName": string,				// 카드사 이름
	"cardNumber": string,			// 카드 번호
	"cardQuota": number,			// 할부 개월 수
	"paidAt": string				// 결제 일자
}

case 가상계좌
{
	"vbankInfo": string,			// 가상계좌 정보 (리버티 계좌)
	"depositorBank": string,		// 입금자 은행
	"depositorName": string,		// 입금자 이름
	"depositorAccount": string,		// 입금자 계좌번호
	"isApplyCashReceipt": boolean,	// 현금영수증 신청 여부
	"paidAt": string				// 결제 일자
}


status
200 OK - 조회 성공
400 BadRequest - 잘못된 요청 (orderId가 유효하지 않는 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청했을 경우 등)

<<
```
</details>

<details>
  <summary>[관리자] 주문 취소 관리 - 취소 주문 리스트 조회</summary>
<br>


@황승호 (Unlicensed) 


```
GET /admin/orders/cancel?page={page}&size={size}&type={type}

>> REQUEST
Query String
  "page": 요청 페이지 수,
  "size": 한 페이지 당 요청 데이터 수,
  "type": 요청하는 주문 취소 타입.
        1. Null or Blank -> 모든 주문 취소 관련 데이터
        2. "REQUESTED" -> 주문 취소 요청 (환불 요청) 데이터만 조회
        3. "CANCELED" -> 주문 취소 완료 데이터만 조회
        
headers:
  Authorization: {jwt token}      
<<

>> RESPONSE
data:
{
  "orders": {
		"orderId": string,				// 주문 ID
		"orderNumber": string,			// 주문 번호
		"productName": string,			// 상품 이름
		"orderDate": string,			// 주문 일자
		"customerName": string,			// 주문자(고객) 이름
		"orderStatus": string,			// 주문 상태
		"reqAt": string,				// 주문 취소 요청 일시
		"canceledAt":string,			// 주문 취소 완료 일시
		"approvedAdminName": string		// 주문 취소 완료 담당자 이름
  },
  "currentPage": number,                // 현재 요청 페이지 + 1
  "startPage": number,                  // 처음 페이지
  "lastPage": number,                   // 마지막 페이지
  "totalLastPage": number               // 총 마지막 페이지
}

status:
200: OK			    조회 성공
400: Bad Request	파라미터를 잘못 요청한 경우
401: Unauthorized	JWT 토큰이 없거나 유효하지 않은 경우
403: Forbidden		ADMIN이 아닌 경우
404: Not Found		리소스를 찾을 수 없는 경우
<<
```
</details>


<details>
  <summary>[관리자] 주문 취소 관리 - 취소 주문 상세정보 조회</summary>
<br>


@황승호 (Unlicensed) 


```
GET /admin/orders/cancel/{orderId}

>> REQUEST
Path Variable
  "orderId": 주문 ID
  
headers:
  Authorization: {jwt token}
<<

>> RESPONSE
data:
{
	"basicOrderDetail": {
		"orderId": string,						// 주문 ID
		"orderDate": string,					// 주문 일시
		"orderStatus": string,					// 주문 상태
		"address": string,						// 수취자 주소
		"receiverEmail": string,				// 수취자 이메일
		"receiverName": string,					// 수취자 이름
		"receiverPhoneNumber": string,			// 수취자 휴대폰 번호
		"productRepresentUrl": string,			// 상품 예시 이미지 URL
		"totalProductPrice": number,			// 총 상품 가격
		"deliveryFee": number,					// 배송비
		"totalPrice": number,					// 총 주문 가격 (상품 가격 + 배송비)
		"orderNum": string,						// 주문 번호
		"paymentType": string,					// 결제 수단 타입 (ex. "신용카드" or "가상계좌")
		"paymentInfo": {
			// case card						// 신용카드의 경우
			"paidAt": string,					// 결제 일시
			"cardName": string,					// 카드사 이름
			"cardNumber": string,				// 카드 번호 (마스킹)
			"cardQuota": number					// 할부개월 수

			// case vbank						// 가상계좌의 경우
			"vbankInfo": string,				// 가상계좌 정보
			"depositorBank": string,			// 입금자 은행
			"depositorName": string,			// 입금자 이름
			"depositorAccount": string,			// 입금자 계좌
			"isApplyCashReceipt":  boolean,		// 현금영수증 신청 여부
			"paidAt": string,					// 결제 일시
			"refundBank": string,				// 환불 계좌 은행
			"refundHolder": string,				// 환불 계좌 예금주명
			"refundAccount": string,			// 환불 계좌 번호
			"refundPhoneNum": string			// 환불 계좌 예금주 휴대폰 번호
		},
		"products": [
			{
				"customProductId": string,		// 상품 ID
				"name": string,					// 상품 이름
				"quantity": number,				// 상품 수량
				"price": number,				// 상품 가격
				"productUrl": string,			// 상품 이미지 URL
				"options": string[]				// 상품 옵션 배열
			}
		],
		"customerName": string					// 주문자(고객) 이름
	},
	"canceledInfo": {
		"reason": string,						// 취소 사유
		"reqAt": string,						// 취소 요청 일시
		"canceledAt": string,					// 취소 완료 일시
		"fee": number,							// 취소 비용
		"approvedAdminName": string				// 취소 승인 담당자 이름
	}
}

status:
200: OK			    주문 단건 조회 성공
400: BadRequest		잘못된 요청
401: Unauthorized	JWT 토큰이 없거나 유효하지 않은 경우
403: Forbidden		ADMIN이 아닌 경우
404: NotFound		리소스가 없는 경우
<<
```
</details>


<details>
  <summary>[관리자] 주문 취소 관리 - 주문 취소 요청 (환불 요청) - 가상계좌 환불 처리</summary>
<br>


@황승호 (Unlicensed) 


```
POST /admin/orders/refund

>> REQUEST
headers:
  Authorization: {jwt token}

data:
{
	"orderId": string,		// 주문 ID
	"fee": number			// 취소 비용
}
<<

>> RESPONSE
status:
204: No Content		환불처리 성공
400: Bad Request		OrderId나 fee가 없는 경우, 해당 주문의 결제타입이 가상계좌가 아닌 경우, 이미 주문 취소되었거나 환불처리할 수 없는 주문상태인 경우
401: Unauthorized	JWT 토큰이 없거나 유효하지 않은 경우
403: Fobidden		ADMIN이 아닌 경우
404: Not Found		주문 리소스가 없는 경우
<<
```
</details>

<details>
  <summary>[관리자] 택배사 리스트 조회</summary>
<br>


```
- GET /admin/orders/courier-companies
- 파라미터
  - query-string
    - "international"default: false) -> false: 국내택배사 리스트 조회, true: 국제택배사 리스트 조회
- 정책
  - 관리자가 아닌 경우 -> 403
  - 스마트택배 API 호출이 정상적으로 요청되지 않은 경우 -> 500

예시: GET /admin/orders/courier-companies?international=false

response:
{
  "meta": {
    "international": boolean,
    "totalCount": int
  },
  "documents": [
    {
      "courierCode": string,
      "courierName": string
    }
  ]
}
```

</details>

<details>
  <summary>[관리자] 택배정보(택배사코드, 택배사이름, 운송장번호) 등록</summary>
<br>

```
- POST /admin/orders/{orderId}/delivery
- 파라미터
  - uri-variable
    - "orderId": 운송장번호 등록할 주문 ID
  - data
    - "courierCompanyCode": string, 택배사 코드
    - "courierCompanyName": string, 택배사 이름
    - "trackingNumber": string, 운송장번호
- 정책
  - 관리자가 아닌 경우 -> 403
  - 상기 파라미터 중 하나라도 누락되어 있는 경우 -> 400
  - 요청 택배사 코드 및 택배사 이름이 실제로 존재하지 않는 경우 -> 400
  - 주문ID에 해당하는 주문 정보가 존재하지 않는 경우 -> 404
  - 택배사 코드 및 택배사 이름 검증을 위한 스마트택배API 호출에 실패한 경우 -> 500

request:
{
  "courierCompanyCode": string,
  "courierCompanyName": string,
  "trackingNumber": string
}

response:
{
  "orderId": string,
  "courierCompanyCode": string,
  "courierCompanyName": string,
  "trackingNumber": string
}
```

</details>

 
<br>
<br>
<br>

 

## 상품 관리

<details>
  <summary>[관리자] 상품 API - 상품 단건 상세정보 조회</summary>
<br>


 

조회


```
GET /admin/productInfo/{productId}

>> REQUEST
headers:
LB-Role: role
<<

>> RESPONSE
data(JSON)
{
	"id": String,			// 상품 ID
	"pictureUrl": string,		// 상품 사진 url
	"name": string,			// 상품 제목
	"price": long,		        // 상품 가격
	"meanRating": float// 평균평점
	"ratingCount": int,		// 리뷰수(평점 매긴 수)
	"state": String,		// 상품 판매 상태
        "introductionImageUrl": String  //상품 설명 이미지
	
}

status
200 OK - 조회 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>



<details>
  <summary>[관리자] 상품 API - 상품 목록 상세정보 조회</summary>
<br>


 

조회


```
GET /admin/productInfo

>> REQUEST
headers:
LB-Role: role
<<

>> RESPONSE
data(JSON)
{   
  [
		"id": String,			// 상품 ID
    	        "pictureUrl": string,	        // 상품 사진 url
		"name": string,			// 상품 제목
		"price": long,			// 상품 가격
		"meanRating": float		// 평균평점
		"ratingCount": int,		// 리뷰수(평점 매긴 수)
		"state": String,		// 상품 판매 상태
                "introductionImageUrl": String,  //상품 설명 이미지
	]
}

status
200 OK - 조회 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>


<details>
  <summary>[관리자] 상품 API - 상품 옵션 조회</summary>
<br>
 
 

조회


```
GET /admin/productOptionInfo/{productId}

>> REQUEST
headers:
LB-Role: role
<<

REQUEST Param:
{
  "onSail": boolean
}

>> RESPONSE

data(JSON)
{   
  [
        "optionId" : String
		"optionName": String,			// 옵션 이름
    	"require": boolean,      	// 필수 선택 여부
		"onSale": boolean,			// 현재 판매 중인 옵션인지 여부
		"optionDetailList": [
		
			"optionDetailId": String
			"optionDetailName": String	// 선택항목 이름
			"price": Integer,		// 해당 옵션 추가가격(평점 매긴 수)
			"onSale": boolean,		// 현재 판매 중인 선택항목 여부
                        "stock": Integer                // 해당 옵션 재고량
		]			

	]
}

status
200 OK - 조회 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>



<details>
  <summary>[관리자] 상품 API - 상품 옵션 선택지 추가</summary>
<br>


 

추가


```
POST /admin/optionDetail/{optionId}

>> REQUEST
headers:
LB-Role: role
<<

data(JSON)
{   
        
		"name": String,		// 옵션 이름
    	        "price": Integer,      	// 옵션 가격
		"onSale": Boolean,	// 현재 판매 중인 옵션인지 여부

}

status
201 create - 추가 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>


<details>
  <summary>[관리자] 상품 API - 상품 옵션 선택지 삭제</summary>
<br>


 

삭제


```
PUT /admin/optionDetailOnSale/{optionDetailId}

>> REQUEST
headers:
LB-Role: role
<<



status
200 ok - 삭제 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>




<details>
  <summary>[관리자] 상품 API - 상품 옵션 선택지 수정</summary>
<br>
 

수정


```
PUT /admin/optionDetail/{optionDetailId}

>> REQUEST
headers:
LB-Role: role
<<

data(JSON)
{
  "name": String,
  "price": Integer,
  "onSale": Boolean,
  "stock" : Integer

}

status
200 ok - 삭제 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 optionDetailId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>



<details>
  <summary>[관리자] 상품 API - 상품 옵션 추가</summary>
<br>


 

추가


```
POST /admin/productOption/{productId}

>> REQUEST
headers:
LB-Role: role
<<

data(JSON)
{   
   "name": String,	// 옵션 이름
   "require": Boolean,  // 필수 선택 여부
   "onSale": Boolean,	// 현재 판매 중인 옵션인지 여부

}

status
201 create - 추가 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>

<details>
  <summary>[관리자] 상품 API - 상품 옵션 삭제</summary>
<br>


 

삭제


```
PUT /admin/productOptionOnSale/{optionId}

>> REQUEST
headers:
LB-Role: role
<<



status
200 ok - 삭제 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>

<details>
  <summary>[관리자] 상품 API - 상품 옵션 수정</summary>
<br>
 
 

수정


```
PUT /admin/productOption/{optionId}

>> REQUEST
headers:
LB-Role: role
<<

data(JSON)
{
  "name": String,
  "require": Boolean,
  "onSale": Boolean
}

status
200 ok - 삭제 성공
400 BadRequest - 잘못된 요청 (유효하지 않은 noticeId로 요청한 경우 등)
401 Unauthorized - 인증 실패 (로그인을 하지 않은 경우 등)
403 Forbidden - 인가 실패 (관리자가 아닌 계정으로 요청한 경우 등)
<<
```
</details>

<details>
  <summary>[관리자] 상품 API - 상품 소개 생성 및 수정</summary>
<br>

```
PATCH  /admin/product/{productId}/introduction

>> REQUEST 
Headers: {
  LB-Role: role
}

RequestBody: {
  content : String (maxSize : 10000)
}

>> RESPONSE
Status: 
  204: 생성 및 수정 성공
  403 : ADMIN 인증 X
  404: 존재하지 않는 productId 등의 Not Found
<<
```

</details>

<details>
  <summary>[관리자] 상품 API - 상품 소개 삭제</summary>
<br>

```
DELETE  /admin/product/{productId}/introduction

>> REQUEST 
Headers: {
  LB-Role: role
}

>> RESPONSE
Status: 
  200: 삭제 성공
  403: 관리자 아님
  404: 존재하지 않는 productId 등의 Not Found
<<
```

</details>


</details>

<details>
  <summary>[관리자] 상품 API - 상품 소개 이미지 url 반환 </summary>
<br>

```
POST /admin/productIntroduction/img

>> REQUEST 
Headers: {
  LB-Role: role
}

file: {
  MultipartFile (required = true) //상품 사진
}

>> RESPONSE
Status: 
  200: url 반환 성공
  403: 관리자 아님
<<
```

</details>

<br>
<br>
<br>


## 가상계좌 정보 관리

<details>
  <summary>[관리자] 가상계좌 추가</summary>
<br>


@황승호 (Unlicensed) 


```
POST /admin/product/vbanks

>> REQUEST
Header: 
	Authorization: {token}
	
data:
{
  "bank": string,				// 가상계좌 은행
  "accountNumber": string,		// 가상계좌 계좌번호
  "holder": string				// 가상계좌 예금주명
}
<<

>> RESPONSE
{
  "vbankId": string,			// 가상계좌 ID
  "bankOfVBank": string,		// 가상계좌 은행
  "accountNumber": string,		// 가상계좌 계좌 번호
  "holder": string,				// 가상계좌 예금주명
  "vbank": string,				// 가상계좌 정보 ("{은행} {계좌번호} {예금주명}")
  "createdAt": string			// 생성 일시
}
status
201: CREATED
400: Bad Request       
401: Unauthorized
403: Forbidden
404: Not Found
<<
```
</details>


<details>
  <summary>[관리자] 가상계좌 수정</summary>
<br>


@황승호 (Unlicensed) 


```
PUT /admin/product/vbanks/{vbankId}

>> REQUEST
Path Variable
  "vbankId": 수정할 가상계좌 ID
  
Header: 
	Authorizaton : {token}
	
data:
{
  "bank": string,				// 가상계좌 은행
  "accountNumber": string,		// 가상계좌 계좌번호
  "holder": string				// 가상계좌 예금주명
}
<<

>> RESPONSE
{
  "vbankId": string,			// 가상계좌 ID
  "bankOfVBank": string,		// 가상계좌 은행
  "accountNumber": string,		// 가상계좌 계좌 번호
  "holder": string,				// 가상계좌 예금주명
  "vbank": string,				// 가상계좌 정보 ("{은행} {계좌번호} {예금주명}")
  "updatedAt": string           // 수정 일시
}

status
200: OK
400: Bad Request
401: Unauthorization
403: Forbidden
404: Not Found
<<
```
</details>


<details>
  <summary>[관리자] 가상계좌 삭제</summary>
<br>


@황승호 (Unlicensed) 


```
DELETE /product/admin/vbanks/{vbankId}

>> REQUEST
Path Variable
  "vbankId": 삭제할 가상계좌 ID
  
Header: 
	Authorizaton : {token}
<<

>> RESPONSE
status
200: OK
400: Bad Request
401: Unauthorization
403: Forbidden
404: Not Found
<<
```
</details>

<br>
<br>
<br>



## 배송 정보 관리

<details>
  <summary>[관리자] 배송비 조회</summary>
<br>


@황승호 (Unlicensed) 


```
GET /admin/product/options/delivery/fee

>> REQUEST
<<

>> RESPONSE
{
	"fee": string		// 배송비
}

status
200: OK
<<
```
</details>


<details>
  <summary>[관리자] 배송비 수정</summary>
<br>


@황승호 (Unlicensed) 


```
PATCH /admin/product/options/delivery/fee

>> REQUEST
Header: 
	Authorization: {token}
	
data:
{
	"fee": number Not null Min(0) Max(1_000_000) // 수정할 배송비
}
<<

>> RESPONSE
{
	"fee": string		// 배송비
}

status
200: OK
400: Bad Request
401: Unauthorization
403: Forbidden
404: Not Found
<<
```
</details>


## 상품 관리


<details>
  <summary>[관리자] 상품 추가</summary>
<br>


@김건우 (Unlicensed) 


```
POST admin/product

>> REQUEST 
Headers: {
  LB-Role: role
}

image : {
  MultipartFile (required = false) //상품 사진
}

data (Content-type : application/json): { 
  "name" : String(Not Blank), //상품명
  "productState" : String(Not Null), //상품 상태(Enum : "ON_SALE" or "NOT_SALE"),
  "price" : Long(Min:0), //상품 가격
  "isCustom" : Boolean(Not Null) //커스텀 상품인지(true), 라이선스 이미지 전용 상품인지(false)
}

>> RESPONSE
Status: 
  201: 생성 성공
  400: 잘못된 요청 데이터로 요청
  415: data 요청 Content-type을 application/json로 요청하지 않는 등 잘못된 요청 타입으로 요청시 발생하는 에러
Data:
   {
    "id": "647c573f-2e36-4240-9c7a-c614577884eb",//생성된 상품 id
    "name": "TestProduct", //생성된 상품명
    "productState": "NOT_SALE", //생성된 상품 상태
    "price": 100, //생성된 상품 가격
    "custom": true //생성된 상품 커스텀 여부
   }
<<
```
</details>


<details>
  <summary>[관리자] 상품 수정</summary>
<br>


@김건우 (Unlicensed) 


```
PATCH admin/product/{productId}

>> REQUEST 
Headers: {
  LB-Role: role
}

image : {
  MultipartFile (required = false) //상품 사진
}

data (Content-type : application/json, required = false): { 
  "name" : String(Null or Not Blank), //상품명
  "productState" : String(Null or Enum), //상품 상태(Enum : "ON_SALE" or "NOT_SALE"),
  "price" : Long(Null or >0), //상품 가격
  "isCustom" : Boolean(Null or Boolean) //커스텀 상품인지(true), 라이선스 이미지 전용 상품인지(false)
}

* notice) data없이 image만 보낼 수 있고, image없이 data만 보낼 수 있음, data 중에서도 수정 원하는 필드만 선택적으로 보낼 수 있음

>> RESPONSE
Status: 
  200: 수정 성공
  400: 잘못된 요청 데이터로 요청
  404: 존재하지 않는 productId 등의 Not Found
  415: data 요청 Content-type을 application/json로 요청하지 않는 등 잘못된 요청 타입으로 요청시 발생하는 에러
Data:
   {
    "id": "647c573f-2e36-4240-9c7a-c614577884eb",//수정된 상품 id
    "name": "newTestProduct", //수정된 상품명
    "productState": "ON_SALE", //수정된 상품 상태
    "price": 200, //수정된 상품 가격
    "custom": false //수정된 상품 커스텀 여부
   }
<<
```
</details>

<details>
  <summary>[관리자] 상품 삭제</summary>
<br>


@김건우 (Unlicensed) 


```
DELETE admin/product/{productId}

>> REQUEST 
Headers: {
  LB-Role: role
}

>> RESPONSE
Status: 
  204: 삭제 성공
  403: 관리자 아님
  404: 존재하지 않는 productId 등의 Not Found
<<
```
</details>




## 상품 설명 관리


<details>
  <summary>[관리자] 상품 설명 추가</summary>
<br>


@박찬길 (Unlicensed) 


```
api
POST  /product/{productId}/introduction
Status: 
  201: 추가 성공 (nullable = true이기 때문에 이미지 파일 안 넣어도 201이 뜨긴함)
  404: productId에 해당하는 Product가 없음

>> REQUEST 
Headers: {
  LB-Role: role
}

Data: {
  "images": MultipartFile (required = false)
}
<<
```
</details>


<details>
  <summary>[관리자] 상품 설명 조회</summary>
<br>


@안수민 (Unlicensed) 


```
GET /admin/product/introduction

>> REQUEST
Header: 
	Authorization: {token}
	


>> RESPONSE
data:
{
    "productId" : String
	"multipartfile": Multipartfile 
}

status
200: OK
<<
```
</details>


<details>
  <summary>[관리자] 상품 설명 수정</summary>
<br>


@김건우 (Unlicensed) 


```
PATCH admin/product/{productId}/introduction

>> REQUEST 
Headers: {
  LB-Role: role
}

Data: {
  "images": MultipartFile (required = false)
}

>> RESPONSE
Status: 
  204: 수정 성공
  404: productId에 해당하는 Product가 없음
<<
```
</details>

## 라이센스 이미지
<details>
  <summary>[관리자] 라이센스 이미지 추가</summary>
<br>


@박찬길 (Unlicensed) 


```java
POST /admin/licenseImage
REQUEST
{
  "LB-Role" : accessToken,
  "dto" : 
 {
    "artistName":"박찬길",
    "artName":"별이 빛나는 밤",
    "startDate":"2023-11-01",
    "endDate":"2023-11-30",
    "stock":5
 },
"image" : MultiPartFile (필수, required=true)

``` 
</details>

<details>
  <summary>[관리자] 라이센스 이미지 조회</summary>
<br>


@박찬길 (Unlicensed) 


```java
GET /admin/licenseImage
REQUEST
{
  "LB-Role" : accessToken
}
RESPONSE
{
        id : 라이센스 이미지 id
	artistName : 작가 이름
	artName : 작품 이름
	startDate : 이벤트 시작일
	endDate : 이벤트 종료일
	licenseImageUrl : 작품 이미지 url
	stock : 작품 수량
}
``` 
</details>


<details>
 <summary>[관리자] 라이센스 이미지 상세 조회</summary>
<br>
@박찬길 (Unlicensed) 


```java
GET /admin/licenseImage/{licenseImageId}
REQUEST
{
  "LB-Role" : accessToken,
}
RESPONSE
{
        id : 라이센스 이미지 id
	artistName : 작가 이름
	artName : 작품 이름
	startDate : 이벤트 시작일
	endDate : 이벤트 종료일
	licenseImageUrl : 작품 이미지 url
	stock : 작품 수량
}
``` 
</details>

<details>
  <summary>[관리자] 라이센스 이미지 수정</summary>
<br>


@박찬길 (Unlicensed) 


```java
PUT /admin/licenseImage/{licenseImageId}
REQUEST
{
  "LB-Role" : accessToken,
  "dto" : 
 {
    "artistName": String,
    "artName": String,
    "startDate": String,
    "endDate": String,
    "stock": Integer
 },
"image" : MultiPartFile (필수는 아님, required=false)

``` 
</details>

<details>
  <summary>[관리자] 라이센스 이미지 삭제</summary>
<br>


@박찬길 (Unlicensed) 


```java
DELETE /admin/licenseImage/{licenseImageId}
REQUEST
{
  "LB-Role" : accessToken,
}
``` 
</details>





## 경영


<details>
  <summary>매출 정보 조회</summary>
<br>


@김건우 (Unlicensed) 



```
POST /admin/sales
Request Header
{
  "LB-Role" : accessToken,
}
Request Body
{
  "startDate" : LocalDate (required = false)
  "endDate" : LocalDate (required = false)
  "productName" : String (required = false)
  "optionDetailId" : String (required = false)
}
* 요청 예시
전체 기간에 대한 조회 : body없이 요청
상품별 조회 : productName만 명시해 요청
특정 옵션디테일별 조회 : optionDetailId만 명시해 요청
특정 기간 이후의 조회 : startDate만 명시해 요청
특정 기간 까지의 조회 : endDate만 명시해 요청
특정 기간 사이의 조회 : startDate, endDate 명시해 요청
위 조건들은 모두 선택적으로 명시해 복합조건으로 조회할 수 있음
...
Response Status : 200(성공), 400(잘못된 요청데이터 양식), 401(토큰 없음 - 비 로그인 상태 등), 403(권한 없음 - 관리자 아님 등)
Response Body
{
    "totalSalesMoney": 전체 매출액,
    "totalSalesQuantity": 전체 판매량,
    "monthlySales": [
        {
            "year": "2022", //해당 연도
            "month": "11", //해당 월
            "salesMoney": 1500, //해당 년-월 매출액
            "salesQuantity": 3 //해당 년-월 판매량
        },
        {
            "year": "2023",
            "month": "11",
            "salesMoney": 6500,
            "salesQuantity": 13
        }
    ]
}
``` 
</details>