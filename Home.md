- YOUSINSA는 MUSINSA와 같은 온라인 편집샵의 `대용량 서버`를 `설계부터 구현, 최적화`까지 진행해보는 프로젝트입니다.

- Version은 Version 4까지 계획중입니다.

- Version 별 개발 사항은 오른쪽 SideBar를 통해 구분되어 있으며 테마별 개발 사항은 아래 링크를 통해 Wiki를 볼 수 있습니다.
   - [LINK](https://github.com/f-lab-edu/yousinsa/wiki#feature)
---

# 👕 프로젝트 중점사항
프로젝트를 진행하면서 중점적으로 도입해 볼 목록을 정리했습니다.

[Common]

- Version 관리 전략
- 문서화

[Spring]

- Spring 기능을 충분히 활용
- Spring 내부 동작과 구조를 숙지하면서 사용
- 글로벌 서비스 기준

[Performance]

- 서버 확장성
- 대규모 트래픽을 처리에 대한 고려
- 비동기 처리를 경험해 볼 수 있도록
- 테이블 설계에 대한 고려 사항 체험

[Code Quality]

- Code Convention을 준수
- OOP와 관련된 원칙들을 준수
- 테스트가 쉽도록 설계 준수
- Layer에 대한 구분 준수

[문제 상황 Simulation]

- 한정 판매로 정해진 수량의 물품만 판매 - 수량의 제한
- 주문 데이터가 많은 경우 정산에 대한 처리 시간 문제
- 이벤트 시 한번의 트래픽이 몰리는 경우
- 어쩔 수 없이 서버가 다운되는 경우에 대한 Fail-Over 테스트
- 비동기적인 처리를 통해 처리 속도가 향상되어야 하는 문제

---

# 🩲 Feature

## 기능별 Tech-Doc 링크
- [Yousinsa Tech-Doc](https://be-the-key.notion.site/YOUSINSA-Tech-Doc-c78df8d1462a48799b25b84c6d3e1487)

- 🚧 : 작성중입니다!

### User-Domain
- 회원 가입[🚧] : [회원 가입 Tech-Doc](https://be-the-key.notion.site/56c9cad743ef4130a11d93574715b105)
- 회원 탈퇴[🚧] : [회원 탈퇴 Tech-Doc](https://be-the-key.notion.site/36a5fa1924b44bfeaba34c0fd95fb4aa)
- 로그인[🚧] : [로그인 Tech-Doc](https://be-the-key.notion.site/9e8c894e0492424c80eb2dc521dfd640)
- 로그아웃[🚧] : [로그아웃 Tech-Doc](https://be-the-key.notion.site/60568d01bc5b4637993da9c253ebf3f5)

### Store-Domain
- 입점 신청[🚧] : [입점 신청 Tech-Doc](https://be-the-key.notion.site/e701c3790f1745f69db3f0a39724b7dd)

### [Product-Domain](https://be-the-key.notion.site/Domain-85e300971e124b9c94036599cb8435fa)
- 물품 등록 : [물품 등록 Tech-Doc](https://be-the-key.notion.site/Domain-85e300971e124b9c94036599cb8435fa)
- 물품 조회 : [물품 조회 Tech-Doc](https://be-the-key.notion.site/3081a95885f44cd4a1968e08399eaa80)

### [Order-Domain](https://be-the-key.notion.site/3081a95885f44cd4a1968e08399eaa80)
- 물품 구매 주문 : [물품 구매 주문 Tech-Doc](https://be-the-key.notion.site/37a7ef0cd86a4bf796a32b4c28ceb3ac)
- 물품 구매 주문 취소 : [물품 구매 주문 취소 Tech-Doc](https://be-the-key.notion.site/37a7ef0cd86a4bf796a32b4c28ceb3ac)

### [Event-Domain🚧](https://be-the-key.notion.site/Domain-56b303112df746c58b84f3b5039b48fd)
- 선착순 할인 이벤트 생성[🚧] : [선착순 할인 이벤트 생성 Tech-Doc](https://be-the-key.notion.site/Domain-56b303112df746c58b84f3b5039b48fd)
- 선착순 할인 이벤트 참여[🚧] : [선착순 할인 이벤트 참여 Tech-Doc](https://be-the-key.notion.site/e30c0910c2ca4c0bbf459bcc6fc99bbb)

### Admin 기능
- 입점 수락[🚧] : [입점 수락 Tech-Doc](https://be-the-key.notion.site/80b9f19fe0fd429090bd07f53ed10fe4)
