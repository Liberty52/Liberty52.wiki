# AUTH API


AUTH 서버와 관련된 API 문서입니다. AUTH 서버는 방문자와 GUEST, USER에 대한 서비스를 제공합니다.

AUTH 서버는 주로 인증 서버 역할을 합니다.

또한, AUTH 서버는 공지사항, 문의 등 회원의 부가적인 서비스를 제공합니다.



<br>
<br>
<br>



## 회원 (인증)

<details>
  <summary>회원가입 - 이메일</summary>

<br>

author: @Jin Lee (Unlicensed) 

```
POST /sign-up
201 CREATED
BODY: {
    "dto": {
        "email": string not null,
        "password": string not null,
		"phoneNumber": string,
		"name": string,
		"recommender": string
    }
    "file": MulipartFile
}
```
- dto.email과 기존 계정의 email이 중복이면 안됩니다. (400 Bad Request)
- 프로필 이미지 업로드는 aws s3가 준비되는 대로 구현 예정

</details>







<details>
  <summary>로그인 - 이메일</summary>

<br>

```
POST auth/login
Status : 401 Unauthorized(실패)
Request 
Body: {
 dto : {
        "email": string not null,
        "password": string not null
        "isAutoLogin" : Boolean not null
 }
}

Response 
Header: {
    "accessToken": String not null,
    "refreshToken": String not null
    }
LoginResponseDto: {
    "name": String
    "profileUrl": String
    "role": String not null,
  }
```


- 로그인에 성공시 LoginResponseDto 반환예정
- role을 반환하는 타입은 수정될 수도 있음
  
</details>







<details>
  <summary>로그인 - 휴대폰 번호와 이름으로 ID 찾기</summary>

<br>

```
POST /find-email
Status : 200(성공),400(실패)
Request Body: {
 "name" : String
 "phoneNumber" : String
}
```

- 휴대폰 번호와 이름으로 ID 찾기
- body에 phoneNumber,name를 요청한다
- 응답으로 body에다가 emailList를 담아 반환한다

</details>







<details>
  <summary>로그인 - 이메일로 비밀번호 변경 - 메일 발송</summary>

<br>


```
POST /password/send-mail

>> REQUEST
Body: {
  "email": String
}
<<

>> RESPONSE
200 OK - 성공
400 BadRequest - 잘못된 요청 (이메일이 없는 경우 등)
500 InternalServerError - 서버 내부 오류 (메일 발송에 오류가 발생한 경우 등)
<<
```

- 이메일로 비밀번호 찾기를 하기 위해 입력한 메일로 비밀번호 변경 페이지를 발송하는 API
- body에 유저의 email을 요청한다.
- 비밀번호 변경페이지 URL (Liberty52 )
- 비밀번호 변경페이지를 호출할 때, 현재 시간이 limitTime 이후라면, 403 Forbidden

</details>







<details>
  <summary>로그인 - 이메일로 비밀번호 변경 - 비밀번호 변경 요청</summary>

<br>

```
PATCH /password

>> REQUEST
Body: {
  "emailToken": String,
  "password": String
}
<<

>> RESPONSE
200 OK - 비밀번호 변경 성공
400 BadRequest - 잘못된 요청 (이메일이 없는 경우 등)
```

- 메일로 발송된 비밀번호 변경 페이지에서 비밀번호를 변경하는 API
- 비밀번호 변경페이지로 전달된 ‘emailToken’과 변경할 비밀번호를 Body에 담아 요청

</details>







<details>
  <summary>회원 정보 조회</summary>

<br>

```
GET /my
Status : 200(성공),401(실패)
Request Header: {
 "AUTHORIZATION" : ${userId}
}

Response Header: {
  LoginResponseDto: {
    "profileUrl": String 
    "email": String 
    "name": String
    "phoneNumber": String
  }
}  
```

- 회원 정보 조회
- key 값을 “AUTHORIZATION” 으로 설정한다
- value 값을 userId로 설정한다

</details>







<details>
  <summary>회원 정보 수정</summary>

<br>

```
PUT /my
Status : 204(성공),400(비밀번호 오류),401(ID 오류)
Request Header: {
 "AUTHORIZATION" : ${userId}
}
BODY: {
    "dto": {
        "originPassword": string not null,
        "updatePassword": string not null,
		"phoneNumber”: string not null,
	   “name”: string
    }
    “file”: MulipartFile
}
```

- 회원 정보 수정
- key 값을 “AUTHORIZATION” 으로 설정한다
- value 값을 userId로 설정한다
  
</details>







<details>
  <summary>회원 탈퇴</summary>

<br>

authot: @규현 (Unlicensed)

```
DELETE /auth/member
Status : 200(삭제 완료) , 401(토큰 만료), 403(토큰 오류)
Request Header: {
 "Authorization" : "${access_token}"
}
```

- 회원이 마이 페이지에서 회원 탈퇴 버튼을 클릭했을 때 작동하는 API ← Sprint 1 진행
- 회원 정보가 DB상에서 삭제되고, 회원이 작성한 글 & 댓글들에 대한 작성자 명이 [알 수 없음] (임의)로 변경된다.
- 회원이 가입한 이메일로 '회원 탈퇴가 완료되었습니다' 메일을 전달한다.



</details>







<details>
  <summary>토큰 - Refesh Token 재발급</summary>

<br>

author : @박찬길

 ```
GET auth/refresh
Status : 204(성공),400(실패)
Request Header: {
 "LB-RefreshToken" : "${refresh_token}"
}
 ``` 

</details>


<br>
<br>
<br>

## 공지사항

<details>
  <summary>공지사항 댓글 생성</summary>

<br>
author : @김건우

```
POST /notices/{noticeId}/comments

<Request>
Header: {
 "Authorization" : ${access_token}
}
Body: {
 "content" : String //댓글 내용(Not Blank)
}

<Response>
Status : 200(성공),400(잘못된 데이터로 요청),401(존재하지 않는 유저),403(권한 없음)
Body : {
  "commentId": "72735f0a-4a15-4a1d-ab03-e8f200bbe476", //댓글id
  "noticeId": "NOTICE-001", //해당 댓글이 속한 공지사항id
  "writerId": "TESTER-001", //해당 댓글 작성자id
  "writerName": "김테스터", //해당 댓글 작성자 이름
  "writerEmail": "test@gmail.com", //해당 댓글 작성자 이메일
  "content": "수정된 댓글이에요", //댓글 내용
  "createdAt": "2023-11-02T22:45:18.586432", //생성시각
  "updatedAt": "2023-11-05T08:20:15.336432", //수정시각
  "mine": true //현재 로그인한 유저가 작성한 글인지 여부(이 경우 반드시 true 반환)
 }
}  
```
</details>


<details>
  <summary>공지사항 댓글 조회</summary>

<br>
author : @김건우

```
GET /notices/{noticeId}/comments?page={페이지번호}&size={사이즈}&sort={정렬기준필드명},{정렬방식}
* 0페이지가 1페이지임
* 예시 요청 = /notices/NOTICE-001/comments?page=0&size=5&sort=createdAt,desc
* 예시 요청에서는 김테스터 계정으로 로그인된 상황으로 가정, header에 access token을 담아 전송했다고 가정
<Request>
Header: {
 "Authorization" : ${access_token} (required=false)
}


<Response>
Status : 200(성공),404(없는 공지사항),500(잘못된 pageable 요청)
Body : {
    "content": [
        {
            "commentId": "c02c1b40-7286-418f-a110-99df48b9212f",
            "noticeId": "NOTICE-001",
            "writerId": "TESTER-001",
            "writerName": "김테스터",
            "writerEmail": "test@gmail.com",
            "content": "댓글이에요5",
            "createdAt": "2023-11-04T02:01:29.270715",
            "updatedAt": null,
            "mine": true //현재 로그인한 유저가 작성한 글인지 여부 (아닐 경우 false)
        },
        {
            "commentId": "3640fbd3-6d4b-4159-83a1-a8378487559c",
            "noticeId": "NOTICE-001",
            "writerId": "TESTER-001",
            "writerName": "김테스터",
            "writerEmail": "test@gmail.com",
            "content": "댓글이에요4",
            "createdAt": "2023-11-04T02:01:26.759",
            "updatedAt": null,
            "mine": true
        },
        {
            "commentId": "10a7b973-53bb-41d7-a4b9-d38bbfc8e50b",
            "noticeId": "NOTICE-001",
            "writerId": "TESTER-001",
            "writerName": "김테스터",
            "writerEmail": "test@gmail.com",
            "content": "댓글이에요3",
            "createdAt": "2023-11-04T02:01:23.105506",
            "updatedAt": null,
            "mine": true
        },
        {
            "commentId": "bfe640ab-c09e-4329-a736-55af22022f97",
            "noticeId": "NOTICE-001",
            "writerId": "TESTER-001",
            "writerName": "김테스터",
            "writerEmail": "test@gmail.com",
            "content": "댓글이에요2",
            "createdAt": "2023-11-04T02:01:20.379802",
            "updatedAt": null,
            "mine": true
        },
        {
            "commentId": "294ff417-1677-46bd-9781-3a3f8b1a7957",
            "noticeId": "NOTICE-001",
            "writerId": "TESTER-001",
            "writerName": "김테스터",
            "writerEmail": "test@gmail.com",
            "content": "댓글이에요1",
            "createdAt": "2023-11-04T02:01:17.698397",
            "updatedAt": null,
            "mine": true
        }
    ],
    "pageable": {
        "sort": [
            {
                "direction": "DESC",
                "property": "createdAt",
                "ignoreCase": false,
                "nullHandling": "NATIVE",
                "descending": true,
                "ascending": false
            }
        ],
        "offset": 0,
        "pageSize": 5,
        "pageNumber": 0,
        "paged": true,
        "unpaged": false
    },
    "last": false,
    "totalElements": 14,
    "totalPages": 3,
    "first": true,
    "size": 5,
    "number": 0,
    "sort": [
        {
            "direction": "DESC",
            "property": "createdAt",
            "ignoreCase": false,
            "nullHandling": "NATIVE",
            "descending": true,
            "ascending": false
        }
    ],
    "numberOfElements": 5,
    "empty": false
}  
```
</details>


<details>
  <summary>공지사항 댓글 수정</summary>

<br>
author : @김건우

```
PATCH /notices/{noticeId}/comments/{commentId}

<Request>
Header: {
 "Authorization" : ${access_token}
}
Body: {
 "content" : String //수정할 댓글 내용(Not Blank)
}

<Response>
Status : 200(성공),400(잘못된 데이터로 요청),401(존재하지 않는 유저),403(권한 없음),404(존재하지 않는 공지사항 or 댓글)
Body : {
  "commentId": "72735f0a-4a15-4a1d-ab03-e8f200bbe476", //댓글id
  "noticeId": "NOTICE-001", //해당 댓글이 속한 공지사항id
  "writerId": "TESTER-001", //해당 댓글 작성자id
  "writerName": "김테스터", //해당 댓글 작성자 이름
  "writerEmail": "test@gmail.com", //해당 댓글 작성자 이메일
  "content": "댓글이에요", //댓글 내용
  "createdAt": "2023-11-02T22:45:18.586432", //생성시각
  "updatedAt": null, //수정시각
  "mine": true //현재 로그인한 유저가 작성한 글인지 여부(이 경우 반드시 true 반환)
 }
}  
```
</details>


<details>
  <summary>공지사항 댓글 삭제</summary>

<br>
author : @김건우

```
DELETE /notices/{noticeId}/comments/{commentId}

<Request>
Header: {
 "Authorization" : ${access_token}
}

<Response>
Status : 204(성공),400(잘못된 데이터로 요청),401(존재하지 않는 유저),403(권한 없음),404(존재하지 않는 공지사항 or 댓글)

```
</details>


<details>
  <summary>공지사항 댓글 삭제 (관리자)</summary>

<br>
author : @김건우

```
DELETE admin/notices/{noticeId}/comments/{commentId}

<Request>
Header: {
 "LB-Role" : Role
}

<Response>
Status : 204(성공),400(잘못된 데이터로 요청),401(존재하지 않는 유저),403(권한 없음),404(존재하지 않는 공지사항 or 댓글)

```
</details>

<br>
<br>
<br>


## 문의




<details>
  <summary>문의 추가</summary>
<br>

author: @안수민 


```
-회원
POST /auth/questions
Authorization Header //writererId
Request Body: {
  "dto": {
    "title": string, 
    "content": string 
    }
  }
Response Status
  201: Success(create)
```

</details>







<details>
  <summary>문의 삭제</summary>
<br>

author: @안수민


```

```

  
</details>







<details>
  <summary>문의 수정</summary>
<br>

author: @Jin Lee (Unlicensed)

```
PUT /auth/questions/{questionId}
Request Header: {Authorization}
Request Body: {
  "title": string, // NotEmpty, Size(max=50)
  "content": string, // NotEmpty, Size(max=10000)
}
Response Status: {
  204: Success,
  403: The resource is not yours so you cannot modify it.
  404: Question Not Found by questionId in path variable,
  500: Resouce constraint error. sorry.
}
```
  
</details>







<details>
  <summary>문의 조회</summary>
<br>

author: @박찬길

```
Request
GET /auth/questions
Request Header: AUTHORIZATION
Requset Param : page : 요청할 페이지 번호(기본값0)
Requset Param : size : 페이지당 출력할 데이터 개수(기본값10)

Response
{
 {
    "content": [
        {
            "id": 문의 id
            "status": "WAITING",
            "title": 제목
            "content": 컨텐츠,
            "writerId": 작성자 ID,
            "createdAt": "2023-04-27",
        }
    ],
           "currentPage": 1,
            "startPage": 1,
            "lastPage": 1,
            "totalPage": 1

}
Response Status: {
  200: Success,
  400: 유효하지 않은 페이지 번호, 유효하지 않은 페이지 사이즈
  401: Auth Not Found
}
```
  
</details>







<details>
  <summary>상세 문의 조회</summary>
<br>

author: @박찬길

```
Request
GET /auth/questions/{questionId}
Request Header: AUTHORIZATION

Response
{
    "id": 문의 id,
    "title": 제목,
    "content":  내용,
    "status": "WAITING",
    "writerId": "TESTER-001",
    "createdAt": "2023-05-04"
    "questionReplyResponse" : {
      "replyId" : 답변 id,
      "replyContent" : 답변 내용,
      "replyWriterId" : 답변 작성자(관리자id),
      "replyCreatedAt" : 2023-05-04
    }
}
Response Status: {
  200: Success,
  401: Auth Not Found
  404: Question Not Found ById
}
```
  
</details>

