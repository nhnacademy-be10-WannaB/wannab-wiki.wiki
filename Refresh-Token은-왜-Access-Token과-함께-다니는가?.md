# 1. Refresh Token이 AccessToken과 항상 함께 다니고 있는데.. 그러면 Refresh Token과 Access Token이 뭐가 다른거지? 라는 의문이 있었음.

- 만료시간 빼고는 차이가 없잖아.
- 어차피 Redis에 Refresh Token 값이 있잖아.

### 만약에, refresh token이 access token을 재발급 해주기 위한 용도뿐이라면, 굳이 항상 같이 다닐 필요 없다.

- 왜냐하면, access token이 만료가 되면 그 user id를 key 값으로 redis를 뒤져서 refresh token을 찾아봐
- refresh token이 유효하다면 (만료가 되지 않았다면), access token을 그냥 발급해주면되니까

> 이 과정을 통하면 되기 때문에, 굳이 access token과 refresh token이 같이 다닐 필요가 없다.
> 

# 하지만, 다중 로그인을 막을 수 있다는 장점이 있다.

---

## 시나리오 1 : redis에만 refresh token을 저장하면?

1. 사용자 1이 컴퓨터 1로 로그인을 해
2. Redis에 사용자 1, 컴퓨터 1의 refresh token이 있어
3. 사용자 1이 컴퓨터 2로 로그인을 해
    1. 로그인 요청이니까 refresh token이 redis에 다시 저장돼
4. 사용자 1이 컴퓨터 1로 인증이 필요한 요청을 보내
    1. 그럴때, access token이 유효하면 일단 인정 그냥 너 통과
    2. 근데 access token이 만료가 된 상황에서 refresh token이 redis에 있네? 그러면 access token 다시 발급해줘
    3. 그러면 사용자 1은 그냥 무난하게 사용할 수 있는거지

 

## 시나리오 2 : redis에도 저장하고, 사용자에게도 주면?

1. 사용자 1이 컴퓨터 1로 로그인을 해
    1. Redis에 사용자, 컴퓨터 1의 refresh token이 있어
    2. 당연히 응답에 access token과 refresh token도 줘
2. 사용자 1이 컴퓨터 2로 로그인을 해
    1. 로그인 요청이니까 refresh token이 Redis에 갱신되어버려
    2. 응답에 access token과 refresh token도 줘
3. 사용자 1이 컴퓨터 1로 인증이 필요한 요청을 보내
    1. 그럴때, access token이 유효하면 이경우에도 그냥 통과긴함 일단
    2. 근데 access token이 만료가 된 상황에서는 유저가 들고있는 refresh token이 redis의 refresh token과 일치하는지 볼수있음
    3. 이때 일치하지않으면 요청 막을테니까 다중 로그인을 막을 수 있는 것

# 2. refresh토큰 없이 access만 사용하게 된다면

## (문제점)js를 통한 fetch, axios를 통한 비동기 요청이 불가하다

# 하지만 2개를 같이 사용하면 js 사용 가능!

## 시나리오 1 : access만 사용

access가 탈취 당했을 때 위험이 있기 때문에 access토큰을 httponly 설정 → js에서 사용 불가

## 시나리오 2 : access refresh 사용

access 토큰의 만료 시간을 짧게 두고 httponly설정X

refresh 토큰은 httponly 설정!! → 보안 설정으로 개발자 도구에서 확인 불가

ㄴ→ access가 탈취당해도 만료시간이 기존보다 짧게 설정되어있어 그나마 낫다..