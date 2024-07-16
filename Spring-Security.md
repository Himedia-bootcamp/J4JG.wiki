##### 본 내용은 Spring boot 3.x 버전대를 사용하기 때문에 Spring Security 6.x 버전대에 맞춰서 작성되었습니다.

# 스프링 시큐리티?
   
스프링 시큐리티란 스프링 기반의 애플리케이션 보안(인증, 인가)을 담당하는 스프링 하위 프레임워크   
인증과 인가에 관한 부분을 filter의 흐름에 따라 처리하며, 보안과 관련해서 많은 옵션을 제공해 줍니다.


# 인증과 인가
   
인증(Authentication) : 해당 사용자가 본인이 맞는지 확인하는 절차 

인가(Authorization) : 인증된 사용자가 요청한 자원에 접근 가능한지를 결정하는 절차
    
## Spring Security Architecture

![image](https://github.com/user-attachments/assets/2e8a7361-3994-4765-9440-03183d33e41d)




