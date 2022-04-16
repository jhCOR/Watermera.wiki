# Request
만약 request가 정상적으로 작동한다면 `body.res`는 언제나 0입니다. 에러는 `body.res`가 0이 아닐 때를 가리키며, 범위에 따라 3가지로 분류됩니다.
- 10000 이상인 경우: Invalid Request Response이며, 기본적인 request 확인에서 실패한 경우에 받는 response입니다.
- 음수인 경우: General Error Response이며, 기본적인 request 확인을 통과했지만, 모든 endpoint에서 발생할 수 있는 error response입니다.
- 1~9999: 해당 endpoint에서만 발생할 수 있는 에러입니다. 발생 원인은 해당 endpoint의 documentation을 확인할 수 있습니다.
`body.res`가 0일 경우, `body.data`에 response의 데이터가 포함되어 있습니다. `body.res`가 0이 아닌 경우, `body.data`는 언제나 `null`입니다.

## Invalid Request Response
해당 error인 경우 `res` property가 10000 이상입니다.
|Property|Type|Details|
|-|-|-|
|res|number|실패 코드입니다.|
|reason|string|사람이 읽을 수 있는 에러 원인입니다.|
|additional|See below table|실패 원인에 대한 자세한 정보를 포합합니다|

### Example
```
{
	res: 10000,
	reason: Body is missing critical property.
	additional: email
}
```

### Error codes
|res code|Details|`additional` Type|Data in `additional`|
|-|-|-|-|
|10000|Body에 있어야 할 필수 property가 없을 경우에 보내집니다.|string|Body에 없는 property 이름|
|10001|클라이언트가 보낸 JWT가 유효하지 않습니다.|-|-| 
|10002|`Authorization` 헤더가 존재하지 않아 토큰을 확인할 수 없습니다.|-|-|

## General Error Response
해당 error인 경우 `res` property가 음수입니다.
|Property|Type|Details|
|-|-|-|
|res|number|실패 코드입니다. 이 response에서는 언제나 음수입니다.|
|reason|string|사람이 읽을 수 있는 에러 원인입니다.|

### Error codes
|res code|Details|
|-|-|
|-999|Backend에서 response를 생성할 때 기본적으로 설정되는 값입니다. 클라이언트가 절대 받으면 안되는 코드입니다.|
|-1|Backend의 SQL에서 에러가 발생했습니다.|

# 로그인: `POST /login`
## Body
|Property|Type|Details|
|-|-|-|
|email|string|사용자의 이메일입니다. 'someone@example.com' 형식을 따릅니다.|
|hash|string|사용자의 비밀번호를 ArrayBuffer로 변환한 후, `PBKDF2`를 10만번 실행한 결과를 Base64로 변환하여 보냅니다.|

### Example
```
{
	email: someone@example.com,
	hash: fp6T0qFD...Q==
}
```

## Response
|Property|Type|Details|
|-|-|-|
|uid|string|사용자의 UUIDv4입니다.|
|token|string|사용자의 JWT입니다. 이후 request들의 헤더에 `Authorization: Bearer <token>` 를 넣으면 사용자 인증이 됩니다.|

### Example
```
{
	res: 0,
	data: {
		uid: 6beb7a74-004f-464d-9206-8a98d688b3b2,
		token: eyJhbGciOiJIUzI1N...1Ia0jRQytfIhvi2w
	}
}
```

### Error codes
|Result Code|Details|
|-|-|
|1|사용자의 이메일이 서버에 존재하지 않습니다.|
|2|사용자의 이메일에 대응하는 비밀번호가 맞지 않습니다.|

# 가입: `POST /register`
## Body
|Property|Type|Details|
|-|-|-|
|email|string|사용자의 이메일입니다. 'someone@example.com' 형식을 따릅니다.|
|hash|string|사용자의 비밀번호를 ArrayBuffer로 변환한 후, `PBKDF2`를 10만번 실행한 결과를 Base64로 변환하여 보냅니다.|
|name|string|사용자의 실명입니다.|
|dob|Date|사용자의 생년월일입니다.|
|phone|string|사용자의 전화번호입니다.|
|address|string|사용자의 집주소입니다.|

### Example
```
{
	email: someone@example.com,
	hash: fp6T0qFD...Q==,
	name: 홍길동,
	dob: 2000-01-01,
	phone: 01011223344,
	address: 서울특별시 강남구 테헤란로 152
}
```

## Response
|Property|Type|Details|
|-|-|-|
|uid|string|사용자의 UUIDv4입니다.|
|token|string|사용자의 JWT입니다. 이후 request들의 헤더에 `Authorization: Bearer <token>` 를 넣으면 사용자 인증이 됩니다.|

### Example
```
{
	res: 0,
	data: {
		uid: 6beb7a74-004f-464d-9206-8a98d688b3b2,
		token: eyJhbGciOiJIUzI1N...1Ia0jRQytfIhvi2w
	}
}
```

### Error codes
|Result Code|Details|
|-|-|
|1|사용자의 이메일이 유효하지 않습니다.|
|2|사용자의 이메일로 가입된 계정이 이미 존재합니다.|

# 수질 테스트 요청 생성: `POST /request` (로그인 필수)
## Body
|Property|Type|Details|
|-|-|-|
|location|string|수질검사를 진행할 위치입니다.|
|note|string|이 검사 시행 요청과 같이 보내질 세부 내용입니다.|

### Example
```
{
	location: 서울특별시 강남구 테헤란로 152,
	note: 수질검사를 요청합니다.
}
```

## Response
|Property|Type|Details|
|-|-|-|
|reqid|string|생성된 수질검사 요청 글의 UUIDv4입니다.|

### Example
```
{
	res: 0,
	data: {
		reqid: 6beb7a74-004f-464d-9206-8a98d688b3b2
	}
}
```

# 수질 테스트 요청 수정: `PUT /request/:reqid` (로그인 필수)
## URL Parameters
|Parameter|Details|
|-|-|-|
|reqid|string|수정할 수질 검사 요청 글의 UUIDv4입니다.|
## Body
|Property|Type|Details|
|-|-|-|
|location|string|수질검사를 진행할 위치입니다.|
|note|string|이 검사 시행 요청과 같이 보내질 세부 내용입니다.|

### Example
```
{
	location: 서울특별시 강남구 테헤란로 152,
	note: 수질검사를 요청합니다.
}
```

## Response
|Property|Type|Details|
|-|-|-|
|reqid|string|생성된 수질검사 요청 글의 UUIDv4입니다.|

### Example
```
{
	res: 0,
	data: {
		reqid: 6beb7a74-004f-464d-9206-8a98d688b3b2
	}
}
```