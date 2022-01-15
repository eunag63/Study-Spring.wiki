# 📚 knowledge
### 1. 리팩토링
* 기능상의 변화는 전혀 없이 코드를 개선해서 읽기 쉽게 하는 것

### 2. DI


### 3. IoC


### 4. 인증/인가
* 인증 : 로그인을 통해 본인임을 확인
* 인가 : 주로 역할에 따른 사용 권한 관리


### 5. 쿠키/세션
* 쿠키 : 클라이언트에 저장
* 세션 : 서버에 저장


### 6. HTTP/HTTPS
* HTTP는 상태를 정하지 않는다.


### 7. Spring Security
* .permitAll() : 설정한 리소스의 접근을 인증절차 없이 허용한다.
* 인증/인가 성공 시에만 Controller에게 회원 정보 전달 (UserDetails)
* CSRF : 사이트 간 요청 위조 공격
  * 스프링 시큐리티 3.2부터는 CSRF 보안이 기본 설정으로 활성화
  * 비활성화(_csrf.disable()_)한다면 애플리케이션에 제출되는 폼을 성공적으로 얻오 오는데 문제가 발생하거나 CSRF 공격에 그냥 방치하는 것과 같기에 좋은 방법이 아니다.
* 권한 설정
  * `ROLE_`로 시작해야 하는 권한 이름 규칙이 있다.
  * GrantedAuthority는 ID, Password 기반 인증에서 UserDetailsService를 통해서 조회된다.
  * getAuthorities() 메소드를 통하여, 인증받은 사용자의 authorities를 조회할 수 있다.


### 8. PK


### 9. 일방향 암호 알고리즘
* 암호화는 가능하나 복화는 불가능한 것이 **일방향 암호 알고리즘**
1) 사용자가 로그인을 위해 아이디, 패스워드(평문)를 입력
2) 서버에 로그인 요청 (평문 -> 암호화 알고리즘 -> 암호문)
3) DB에 저장된 아이디, 패스워드(암호문)와 일치 여부 확인
* Spring Security에서 권고하는 'BCrypt 해시함수'를 사용해 패스워드를 암호화하여 DB에 저장


### 10. Bean
* Spring의 DI Container에 의해 관리되는 POJO(Plain Old Java Object)
* Bean 등록하고자 한다면 @Bean과 @Configuration 어노테이션을 활용
* @Configuration : 해당 클래스에서 1개 이상의 Bean을 생성하고 있음을 명시, @Bean 어노테이션을 사용하는 클래스의 경우 반드시 함께 사용
  * 물론 @Configuration 없이 사용 가능하나 메소드 호출을 통해 객체를 생성할 때 싱글톤을 보장하지 못함
* @Component : Bean으로 설정

### 11. 인터페이스/클래스


### 12. model.addAttribute() 메소드
* View에 데이터 전달하는 방법 중 하나
* key, value 쌍으로 전달
* 사용 방법
  * Model addAttribute(String name, Object value)
  * Model addAttribute(Object value)

### 13. 추상클래스
- 반드시 클래스 내에 충상메소드 abstract가 존재해야 한다.
- 단일상속만 가능하다
- class A extends B라고 하면 A는 B라는 클래스를 상속 받겠다

### 14. annotation
- @PathVariable : URL 정의 부분과 Method 내의 Parameter 부분에 정의를 하여 사용이 가능
- @RequestBody : 컨트롤러에서 데이터를 인자에 할당하는 대표적인 방법
- @RequestParam : 단일 파라미터를 전달 받을 때 사용
- @AllArgsConstructor : 생성자를 자동으로 생성 ❗️

### 15. OAuth2
- 사용자가 애플리케이션에게 모든 권한을 넘기지 않고 사용자 대신 서비스를 이용할 수 있게 해주는 HTTP 기반의 보안 프로토콜

### 16. JPA 관계매핑
- 다대일(M:1) 단방향 단계
    - `@ManyToOne` , `@JoinColum(name=””)` 을 이용해서 할 수 있다

### 17. Test
- annotation
  - @Nested : 예쁘게 단을 나눌 수 있음
  - @BeforeEach : 모든 test에서 한 번씩 걸치고 test를 하라는 의미

### 18. static
- 다른 클래스 안에 함수를 사용하고 싶을때 함수 앞에 static라고 표시해주기
- public이여야함

### 19. getter / setter
- 클래스의 멤버 변수는 `private`로 접근제한자를 설정한 후 getter/setter을 통해 멤버변수의 값을 변경, 호출
- getter - 호출
  - 외부에서 객체의 데이터를 읽을 때도 메소드를 사용
- setter - 변경
  - 외부에서 메소드를 통해 데이터에 접근하도록 유도

<br>

# 🛠 trouble shooting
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


### 4. Mockito 를 사용한 단위 테스트 오류
* Mockito 를 사용한 단위 테스트를 하던 중 오류 발생. 
<img width="800" alt="스크린샷 2022-01-14 오후 10 08 05" src="https://user-images.githubusercontent.com/77442567/149520422-70e635c4-3c72-4bf2-be6c-08c8e0e3bb51.png">
* 해결 : Mock만 선언하고 사용 케이스를 제대로 정의하지 못함. Mock 사용 케이스 추가하여 해결함.

