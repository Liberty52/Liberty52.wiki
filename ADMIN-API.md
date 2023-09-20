<details>
  <summary>회원 (인증)</summary>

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
  <summary></summary>

  
</details>
