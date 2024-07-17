##### 본 내용은 Spring boot 3.x 버전대를 사용하기 때문에 Spring Security 6.x 버전대에 맞춰서 작성되었습니다.

# 스프링 시큐리티?
   
스프링 시큐리티란 스프링 기반의 애플리케이션 보안(인증, 인가)을 담당하는 스프링 하위 프레임워크   
인증과 인가에 관한 부분을 filter의 흐름에 따라 처리하며, 보안과 관련해서 많은 옵션을 제공해 줍니다.
   
# 인증과 인가
   
인증(Authentication) : 해당 사용자가 본인이 맞는지 확인하는 절차 

인가(Authorization) : 인증된 사용자가 요청한 자원에 접근 가능한지를 결정하는 절차
    
## Spring Security Architecture

<img src="https://yummi-image-1.s3.amazonaws.com/image-acb2ac95-68a4-4b43-87e5-22cbf4d4dd06.jpg" alt="image" width="500" height="350">
<img src="https://github.com/user-attachments/assets/2e8a7361-3994-4765-9440-03183d33e41d" alt="image" width="500" height="350">
   
스프링 시큐리티는 필터체인을 이용해 요청을 가로채고 필요한 보안처리를 수행한다.   
   
1. 사용자의 요청이 서버로 들어온다.(유저가 로그인 시도 http request)
2. AuthoticationFilter가 요청을 가로채고 AuthoticationManager로 요청 위임
3. AuthoticationManager는 등록된 AuthoticationProvider를 조회하며 인증 요구
4. AuthoticationProvider가 실제 데이터를 조회하여 UserDetails결과를 돌려준다.
5. 결과는 SecurityContextHolder에 저장되어 있는 유저 정보를 Spring Controller에서 사용할 수 있게 된다.

```java
//필터체인을 직접 구성할 수 있다.
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http

            .csrf(AbstractHttpConfigurer::disable)

            .formLogin(AbstractHttpConfigurer::disable)
            .httpBasic(AbstractHttpConfigurer::disable)

            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/login", "/", "/join").permitAll()
                    .requestMatchers("/admin").hasAnyRole("ADMIN")
                    .anyRequest().authenticated()
            )

            //사용자가 custom한 필터를 추가한다.
            .addFilterBefore(new JWTFilter(jwtUtil), LoginFilter.class)
            .addFilterAt(new LoginFilter(authenticationManager(authenticationConfiguration), jwtUtil), UsernamePasswordAuthenticationFilter.class)

            .sessionManagement(session -> session
                    .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .build();
}
```
   
## Spring Security 내부 구조

<img src="https://github.com/user-attachments/assets/79e33ccd-a56c-4a60-aa4d-22d9b394d75e" alt="image" width="500" height="350">
   
1. 사용자가 자격 증명 정보를 제출하면, AbstractAuthenticationProcessingFilter가 Authentication 객체 생성
2. Authentication 객체가 AuthenticaitonManager 에게 전달
3. 인증에 실패 -> 로그인 된 유저정보가 저장된 SecurityContextHolder의 값이 지워지고 RememberMeService.joinFail()실행, AuthenticationFailureHandler 실행
4. 인증에 성공 -> SessionAuthenticationStrategy가 새로운 로그인이 되었음을 알리고 Authentication이 SecurityContextHolder에 저장됨, 이후 SecurityContextPersistenceFilter가 SecurityContext를 HttpSession에 저장하면서 로그인 세션 정보 저장됨
5. RememberMeServices.loginSuccess()실행, ApplicationEventPublisher가 InteractiveAuthenticationSuccessEvent발생, AuthenticationSuccessHandler 실행

-----
Authentication

Authotication Filter

Authotication Manager

Authotication Provider

Security Context :   
Authentication 객체가 직접 저장되는 저장소
언제든지 Authentication 객체를 꺼내서 사용할 수 있도록 제공되는 클래스   
ThreadLocal 에 저장되어서 같은 스레드라면 전역적으로 어디든 접근 가능하다.

SecurityContextHolder :   
Security Context 를 관리하는 객체
전략에 따라 SecurityContext를 갖는 범위가 다르다.
* MODE_THREADLOCAL   
* MODE_INHERITABLETHREADLOCAL   
* MODE_GLOBAL   

# JWT

Json Web Token  
<img src="https://github.com/user-attachments/assets/441aad40-37c9-45ec-a4f0-e9c83073b83b" alt="image" width="400" height="250">   
header : jwt명시, 사용된 암호화 알고리즘   
payload : 정보   
signature : 암호화 알고리즘   
로 구성되어 있다.   
내부정보를 단순히 BASE64 방식으로 인코딩 하기 때문에 외부에서 쉽게 디코딩 할 수 있다. => 외부에서 열람해도 되는 정보를 담아야 한다.   
발급처에 대한 보장 및 검증을 확실하게 해야하는 경우에 사용된다.
   
암호화 방식에는 양방향과 단방향이 있다. 

사용이유

발급방법


   
