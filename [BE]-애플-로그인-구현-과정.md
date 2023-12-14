### 비대칭 키 암호화

- 암호화와 복호화를 위해 사용하는 키가 다르다.
- `smile`을 `key1`이라는 키로 암호화 했다면, 복호화 할 때에는 `key1`을 사용할 수 없다. `key2`라는 키로 복호화 해야 한다.
- 애플 측은 본인들의 비밀키로 암호화 한 `IdentityToken`을 넘겨준다.
- API 서버는 애플 측에 실시간으로 변하는 공개 키를 요청해서 `IdentityToken`을 복호화한다.

### 로직

![traveline 로그인 로직](https://github.com/boostcampwm2023/iOS07-traveline/assets/138637345/8bb396b5-7bc8-44bf-b014-810d93e84ca5)

1. 클라이언트는 앱에서 애플 서버에 로그인 요청 전송
2. 요청 결과로 credential을 받는다
    
    cridential에는 5가지 값이 들어있다
    
    - user identifier
    - full name
    - email
    - authorization code
    - identity token
3. 이 중 identity token을 API 서버에 보낸다.
    
    identity token은 발급 후 10분 뒤에 만료된다.
    
4. API 서버는 apple 서버에 요청을 보내 공개 키 3개에 대한 정보를  담은 배열을 받아온다.
    
    GET https://appleid.apple.com/auth/keys
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/2fd3892c-b804-4fa2-a04b-b6a07f6de5c7/e1fb4117-f42a-4d7b-8016-c8d74f956f0d/Untitled.png)
    
5. identity token의 헤더는 base64로 암호화되어있으므로 헤더를 복호화 한다.
6. 복호화 한 헤더의 `kid-alg` 쌍을 4번에서 받아온 3개 키들의 `kid-alg`쌍과 비교한다.
    
    `kid-alg`쌍이 일치하는 키를 이용해 복호화에 사용할 공개키를 만든다.
    
7. 공개 키는 apple이 제공한 key의 `n`과 `e`를 이용하여 만든다.
8. 만든 공개키로 identity token을 복호화 한다.
9. 복호화 한 토큰의 payload에 들어있는 정보를 확인한다.
    - 발행인이 apple이 맞는지
    - client id가 애플 개발자 계정에서 설정한 것과 일치하는지
    - 만료되지 않았는지 (만료 여부는 jwt 모듈로 디코딩 시 자동확인)
    
    위 3가지 요소를 통과해야 한다.
    
    payload의 sub 값은 사용자마다 고유한 값이다. (우리 서비스에서 `resource_id`로 이용하게 될 것이다.)
    
10. `resourc_id`가존재하는지 DB를 검색한다.
    
    있으면 사용자 정보를 받아온다.
    
    없으면 사용자를 생성하여 정보를 받아온다.
    
11. 사용자 id (우리 서비스 자체 uuid)를 넣은 access token과 refresh token을 반환한다.
    
    access token의 유효기간은 6시간, refresh token의 유효기간은 30일이다.