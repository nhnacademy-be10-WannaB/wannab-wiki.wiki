<img width="1150" height="1524" alt="image (1)" src="https://github.com/user-attachments/assets/5d12f10f-c8c9-4821-a773-1544fd73870e" />

- Master 브랜치는 거의 최종에 병합할때만 쓰니까, 사용을 안한다고 보면 됩니다
- 주로 Feature 브랜치와 Develop 브랜치를 쓰게 될텐데, Feature 브랜치는 무조건 Develop 브랜치에서 분기를 해야합니다.
    - Develop 브랜치에서 분기해야한다는 말은
        1. 내가 현재 Develop 브랜치에 있다
        2. Develop 브랜치에서 Feature 브랜치를 생성한다
    - 위와 같습니다
- Feature 브랜치와 Develop 브랜치에서는 H2 데이버테이스를 사용하게 됩니다.
    - 이때는 `application-dev.yml` 을 사용한다고 보면 됩니다.
- Develop 브랜치에서 어느정도 기능 개발이 완료되었다 싶으면, Release 브랜치로 병합합니다.
- Release 브랜치로 병합하게 되면 자동으로 CI/CD를 통해 서버에 배포되게 됩니다.
    - 이때는 서버의 MySQL 를 사용하게 됩니다.
    - 당연히 `application-prod.yml`을 쓰게 되겠죠?