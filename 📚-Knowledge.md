### 1. 리팩토링

---
### 2. DI

---
### 3. IoC

---
### 4. 인증/인가
* 인증 : 로그인을 통해 본인임을 확인
* 인가 : 주로 역할에 따른 사용 권한 관리

---
### 5. 쿠키/세션
* 쿠키 : 클라이언트에 저장
* 세션 : 서버에 저장

---
### 6. HTTP/HTTPS
* HTTP는 상태를 정하지 않는다.

---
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

---
### 8. PK

---
### 9. 일방향 암호 알고리즘
* 암호화는 가능하나 복화는 불가능한 것이 **일방향 암호 알고리즘**
1) 사용자가 로그인을 위해 아이디, 패스워드(평문)를 입력
2) 서버에 로그인 요청 (평문 -> 암호화 알고리즘 -> 암호문)
3) DB에 저장된 아이디, 패스워드(암호문)와 일치 여부 확인
* Spring Security에서 권고하는 'BCrypt 해시함수'를 사용해 패스워드를 암호화하여 DB에 저장

---
### 10. Bean
* Spring의 DI Container에 의해 관리되는 POJO(Plain Old Java Object)
* Bean 등록하고자 한다면 @Bean과 @Configuration 어노테이션을 활용
* @Configuration : 해당 클래스에서 1개 이상의 Bean을 생성하고 있음을 명시, @Bean 어노테이션을 사용하는 클래스의 경우 반드시 함께 사용
  * 물론 @Configuration 없이 사용 가능하나 메소드 호출을 통해 객체를 생성할 때 싱글톤을 보장하지 못함

---
### 11. 인터페이스/클래스

---
### 12. model.addAttribute() 메소드
* View에 데이터 전달하는 방법 중 하나
* key, value 쌍으로 전달
* 사용 방법
  * Model addAttribute(String name, Object value)
  * Model addAttribute(Object value)