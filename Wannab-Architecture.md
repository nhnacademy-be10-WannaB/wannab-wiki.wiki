# 현재 설계된 아키텍쳐 구조도
![Architecture](https://github.com/nhnacademy-be10-WannaB/WannaB-wiki/blob/main/WannaB-Architecture.png)
- 초안이고 MSA 첫 도전이라 부족한 부분이 많습니다. 반박, 지적, 태클, 훈수 언제나 환영입니다

<br>

# 고민했던 내용
### SPOF
- MSA 구조 공부 중, 중요하다고 생각했던 내용은 SPOF(단일 장애 지점)이 없도록 하는 것이었습니다.
- 물론, 배정받은 서버와 요구사항의 기능을 충족해야하지만 최대한 이를 만족하고 싶었습니다.
- Service Discovery 패턴과 Gateway 패턴을 적용한 구조에서 Eureka Client들을 관리하는 Eureka Server와 Gateway가 1개만 운영될 경우 각각 SPOF가 될 수 있습니다.
  - 유레카 서버는 peer1 과 peer2 로 총 2대의 서버를 clustered 하여 운영하고 있습니다.
    - 이를 통해 유레카 서버는 SPOF를 극복하고자 했습니다.
- 현재는 Spring Cloud Gateway에 대한 학습이 부족하여 어떻게 SPOF를 극복할지 고민중입니다.

<br>

### 무중단 배포 전략
- 유레카 서버 두대는 무중단 배포를 롤링 방식으로 채택하였습니다.
  - 이미 2대가 운영되고 있기 때문에, 서버의 리소스를 최대한 덜 사용하는 무중단 배포 전략으로 채택하고자 했습니다.
  - 이때, peer1이 재배포 되기 위해서는 peer2의 Health를 check한 후 안정적일때만 진행하도록 스크립트를 구현하였습니다. (당연히, 그 역도 같습니다)
- 그 외의 타 서비스들은 전부 블루-그린 무중단 배포 전략을 채택하였습니다.

<br>

## 현재 각 서비스에게 할당한 포트 번호

서비스명 | 인스턴스 | 포트 번호
-- | -- | --
Eureka | peer1 | 10380
  | peer2 | 10381
Gateway | green | 10382
  | blue | 10383
Front | green | 10384
  | blue | 10385
유저 | green | 10386
  | blue | 10387
쿠폰 | green | 10388
  | blue | 10389
도서 | green | 10390
  | blue | 10391
주문/결제 | green | 10392
  | blue | 10393