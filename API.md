# General Response
여기에 있는 response들은 모든 endpoint로부터 나올 수 있습니다.

## Error Response
|Property|Type|Details|
|-|-|-|
|res|number|실패 코드입니다. Error response인 경우 10000 이상입니다.|
|reason|string|사람이 읽을 수 있는 에러 원인입니다.|
|additional|See below table|실패 원인에 대한 자세한 정보를 포합합니다. 만약 아래 테이블에 없을 경우 이 property는 존재하지 않습니다. (`undefined`)|

### Additional details
|res code|Type|


# 로그인
`/login`
## Body
|Property|Type|Details|
|-|-|-|
|email|string|사용자의 이메일입니다. 'someone@example.com' 형식을 따릅니다.|
|hash|string|사용자의 비밀번호를 ArrayBuffer로 변환한 후, `PBKDF2`를 10만번 실행한 결과를 Base64로 변환하여 보냅니다.|

## Response

헤더에 'Authorization: Bearer <JWT>' 를 넣으면 사용자 인증이 됩니다.