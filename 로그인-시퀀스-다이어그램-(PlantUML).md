# 일반 로그인

![트립텔러일반](https://github.com/user-attachments/assets/bc0a6fe2-2483-4f64-baaf-cc4958f8e2ab)

<details>
<summary>텍스트</summary>

```
actor 사용자 as User
actor 프론트엔드 as FE
participant AuthMiddleware
participant AuthController
participant AuthService

== 로그인 ==

User -> FE: 로그인 요청 (email, password)
FE -> AuthController: POST /auth/sign-in (로그인 요청)
AuthController -> AuthService: signIn(SignInDto)
AuthService -> AuthService: 비밀번호 확인 (verifyPassword)
AuthService -> AuthService: 토큰 생성 (createTokens)
AuthService --> AuthController: accessToken + refreshToken
AuthController -> FE: 액세스 토큰 + 리프레시 토큰 (HTTP 헤더, 쿠키)

== 액세스 토큰 만료 ==

FE -> AuthMiddleware: API 요청 (액세스 토큰 포함)
AuthMiddleware -> AuthService: 토큰 검증 (verifyToken)
alt 액세스 토큰 만료됨
    AuthService --> AuthMiddleware: "Access token expired" 오류
    AuthMiddleware --> FE : "Access token expired" 오류
    FE -> AuthController: POST /auth/refresh-accessToken (리프레시 토큰 포함)
    AuthController -> AuthService: verifyToken(refreshToken)
    alt 리프레시 토큰 유효
        AuthService -> AuthService: 새로운 액세스 토큰 생성 (createAccessTokenAgain)
        AuthService --> AuthController: 새로운 액세스 토큰
        AuthController -> FE: 새로운 액세스 토큰
    else 리프레시 토큰 만료됨
        AuthService --> AuthController: "Refresh token expired" 오류
        AuthController -> FE: "Refresh token expired" 오류
        FE -> User: 로그인 페이지로 이동
    end
end

== 유효한 액세스 토큰 ==

FE -> AuthMiddleware: API 요청 (액세스 토큰 포함)
AuthMiddleware -> AuthService: 토큰 검증 (verifyToken)
alt 액세스 토큰 유효
    AuthService --> AuthMiddleware: "토큰 유효" 응답
    AuthMiddleware -> FE: 요청 처리 결과
end
```

</details>

# 카카오 소셜로그인

![트립텔러카카오](https://github.com/user-attachments/assets/fe6d9f09-6e4d-4f12-8903-46183cfeba3f)

<details>
<summary>텍스트</summary>
```
@startuml
actor 사용자
participant "프론트엔드 (FE)" as FE
participant "백엔드 (BE)" as BE
participant 카카오
participant MongoDB

사용자 -> FE : 카카오 로그인 버튼 클릭
FE -> 카카오 : 카카오 로그인 페이지로 리다이렉트
카카오 -> 사용자 : 카카오 로그인 페이지
사용자 -> 카카오 : 카카오 로그인 및 인가
카카오 -> 사용자 : 인증 완료 후, 인가 코드 발급 \n redirect_uri(login/redirect)로 리디렉션
사용자 -> FE : 카카오 로그인 완료 후 리디렉션 \n(인가 코드 포함된 URI)
FE -> BE : 로그인 API를 호출하여 인가 코드 전달 \n (POST /sign-in/kakao)
BE -> BE : 쿼리 파라미터에서 인가 코드 추출
BE -> 카카오 : 액세스 토큰 요청 \n (POST /oauth/token)
카카오 -> BE : 액세스 토큰 반환
BE -> 카카오 : 유저 정보 요청 \n (GET /v2/user/me)
카카오 -> BE : 유저 정보 반환 (이메일, 닉네임 등)
BE -> MongoDB : 이메일로 사용자 조회
alt 사용자 존재
    MongoDB -> BE : 사용자 정보 반환
    BE -> BE : 서버 토큰 발급 (AccessToken, RefreshToken)
else 사용자 미가입
    BE -> MongoDB : 새로운 사용자 등록
    MongoDB -> BE : 사용자 저장 완료
    BE -> BE : 서버 토큰 발급 (AccessToken, RefreshToken)
end
BE -> FE : RefreshToken 쿠키 설정
BE -> FE : AccessToken 반환
FE -> 사용자 : 로그인 완료
@enduml
```
</details>