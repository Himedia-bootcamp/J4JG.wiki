# OAuth2.0

웹 및 애플리케이션 인증 및 권한 부여를 위한 개방형 표준 프로토콜

third-party 애플리케이션이 사용자의 리소스에 접근하기 위한 절차를 정의하고 서비스 제공자의 API를 사용할 수 있는 권한을 부여
쉽게 말하자면, 우리의 서비스가 우리 서비스를 이용하는 유저의 타사 플랫폼 정보에 접근하기 위해서 권한을 타사 플랫폼으로부터 위임 받는 것

## Oauth를 구성하는 4가지 역할
1. 리소스 소유자(Resource Owner) : 보호되는 리소스에 대한 액세스 권한을 부여하는 사용자
2. 클라이언트(Client) : 리소스에 접근하려는 third-party 애플리케이션이나 서비스
3. 권한 서버(Authorization Server) : 권한 서버는 클라이언트가 리소스 소유자의 권한을 얻을 수 있도록 도와주는 서버 권한 서버는 사용자 인증, 권한 부여 및 토큰 발급을 관리
4. 리소스 서버(Resource Server) :  리소스 서버는 보호되는 리소스를 호스팅하는 서버로, 액세스를 허용하거나 거부, 클라이언트에게 리소스에 액세스할 권한을 부여하고 실제 데이터를 제공

## 동작 매커니즘

<img src ="https://hudi.blog/static/7dced69214d91d7f1f0892720b1b5e1b/9afce/oauth2.0-process.png" width="400" height="300" >

+ ### 로그인 요청
Resource Owner가 '구글'로 로그인 하기 요청을 보냄
Client는 OAuth 프로세스를 시작하기 위해 사용자의 브라우저를 Authorization Server로 보내야한다.

클라이언트는 이때 Authorization Server가 제공하는 Authorization URL에 response_type , client_id , redirect_uri , scope 등의 매개변수를 쿼리 스트링으로 포함하여 보냄

```
https://authorization-server.com/auth?response_type=code
&client_id=29352735982374239857
&redirect_uri=https://example-app.com/callback
&scope=create+delete
```

response_type : 반드시 code 로 값을 설정해야한다. 인증이 성공할 경우 클라이언트는 Authorization Code를 받을 수 있다   
client_id : 애플리케이션을 생성했을 때 발급받은 Client ID   
redirect_uri : 애플리케이션을 생성할 때 등록한 Redirect URI   
scope : 클라이언트가 부여받은 리소스 접근 권한

+ ### 로그인 페이지 제공, ID/PW 제공    
클라이언트가 빌드한 Authorization URL로 이동된 Resource Owner는 제공된 로그인 페이지에서 ID와 PW 등을 입력하여 인증한다.

+ ### Authorization Code 발급, Redirect URI로 리다이렉트   
인증이 성공되었다면, Authorization Server 는 제공된 Redirect URI로 Authorization Code를 포함하여 사용자를 리다이렉션 시킨다.   
구글의 경우 코드를 쿼리 스트링에 포함한다.    
이때, Authorization Code란 Client가 Access Token을 획득하기 위해 사용하는 임시 코드이다. 이 코드는 수명이 매우 짧다. (일반적으로 1~10분)

+ ### Authorization Code와 Access Token 교환
Client는 Authorization Server에 Authorization Code를 전달하고, Access Token을 응답받는다.   
Client는 발급받은 Resource Owner의 Access Token을 저장하고, 이후 Resource Server에서 Resource Owner의 리소스에 접근하기 위해 Access Token을 사용한다.

Access Token은 유출되어서는 안된다. 따라서 제 3자가 가로채지 못하도록 HTTPS 연결을 통해서만 사용될 수 있다.

Authorization Code와 Access Token 교환은 token 엔드포인트에서 이루어진다. 아래는 token 엔드포인트에서 Access Token을 발급받기 위한 HTTP 요청의 예시이다.   
이 요청은 application/x-www-form-urlencoded 의 형식에 맞춰 전달해야한다.

```
POST /oauth/token HTTP/1.1
Host: authorization-server.com

grant_type=authorization_code
&code=xxxxxxxxxxx
&redirect_uri=https://example-app.com/redirect
&client_id=xxxxxxxxxx
&client_secret=xxxxxxxxxx
```

필수로 전달해야 하는 매개변수

grant_type : 항상 authorization_code 로 설정되어야 한다.   
code : 발급받은 Authorization Code   
redirect_uri : Redirect URI   
client_id : Client ID   
client_secret : RFC 표준상 필수는 아니지만, Client Secret이 발급된 경우 포함하여 요청해야한다.

+ ### 로그인 성공
위 과정을 성공적으로 마치면 Client는 Resource Owner에게 로그인이 성공하였음을 알린다.   
이후 Resource Owner가 Resource Server의 리소스가 필요한 기능을 Client에 요청한다.

