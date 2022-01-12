### 1. error too many redirects
* Spring Security를 적용한 결과 "localhost에서 리디렉션한 횟수가 너무 많습니다."라는 오류가 발생.
* 1차 시도 : PC 쿠키의 문제라고 판단하여 모든 쿠키를 삭제하였지만 해결 불가능.
* 해결 : 설정한 리소스의 접근을 인증절차 없이 허용하는 .permitAll()를 쓰지 않아 발생한 것을 확인하여 해결.

### 2. 웹 페이지 이슈 발생
* 로그인 페이지에 CSS가 적용되지 않음.
<img width="668" alt="스크린샷 2022-01-08 오후 8 33 51" src="https://user-images.githubusercontent.com/77442567/148642651-0683f60c-f01a-4091-8cb4-2bddd75eef8b.png">

* 해결 : 개발자도구로 에러 내용을 확인 후 Spring Security의 URL 허용 정책에 변경이 필요하다가 판단 후 해결.

### 3. 권한 제어
* index.html에 admin id를 가진 div를 추가하기로 함. 상품 조회 시 역할 별로 분리하여 API 호출하는데 일반 회원에게도 관리자 권한을 갖게 되는 이슈 발생.
<img width="700" alt="스크린샷 2022-01-12 오후 10 54 21" src="https://user-images.githubusercontent.com/77442567/149153818-e69f574b-2ab0-40af-93da-2a6760b4475d.png">

* 해결 : Spring Security에 권한을 설정하여 API 별 권한 제어 실행.