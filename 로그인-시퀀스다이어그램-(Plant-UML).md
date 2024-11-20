# 카카오 소셜로그인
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