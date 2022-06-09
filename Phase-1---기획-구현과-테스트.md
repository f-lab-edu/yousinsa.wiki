- 기획 구현
- Unit Test
- Integration Test

# 👖 UseCase

필요한 정책이 추가적으로 생길 수 있습니다.

[Common]

- user는 `회원 가입`을 통해 Role을 획득할 수 있다.
- user는 `회원 탈퇴`를 할 수 있다.
- user는 `로그인`을 통해 서비스를 사용할 수 있다.
- user는 `로그아웃` 을 통해 서비스 사용을 종료할 수 있다.

[Buyer]

- buyer는 `물품 목록 조회`를 할 수 있다.
- buyer는 `물품 상세 조회`를 할 수 있다.
- buyer는 `물품을 장바구니에 추가` 할 수 있다.
- buyer는 `물품을 장바구니에서 제거` 할 수 있다.
- buyer는 `물품을 즐겨찾기` 할 수 있다.
- buyer는 `물품 구매`를 할 수 있다.
- buyer는 `물품 구매 취소`를 할 수 있다.
- buyer는 `주문 내역 조회`를 할 수 있다.
- buyer는 `이벤트 참여`를 할 수 있다.

[Store Owner]

- store owner는 `입점 신청` 을 진행할 수 있다.
- store owner는 입점이 완료되면 `물품 등록` 을 진행할 수 있다.
- store owner는 신청된 `주문을 수락` 할 수 있다.
- store owner는 신청된 `주문을 취소` 할 수 있다.
- store owner는 `해당 샵에서 진행하는 이벤트를 개최` 할 수 있다.
- store owner는 `매출 통계` 를 통해 월별 매출, 품목별 매출을 확인할 수 있다.

[Admin]

- admin은 `입점 신청을 수락`할 수 있다.
- admin은 `모든 User의 정보를 조회` 할 수 있다.
