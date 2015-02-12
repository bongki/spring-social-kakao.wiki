Welcome to the spring-social-kakao wiki!

#How to use

>Make authorize url

<pre>
KakaoConnectionFactory connectionFactory = new KakaoConnectionFactory("your rest api key");
OAuth2Operations oauthOperations = connectionFactory.getOAuthOperations();
OAuth2Parameters params = new OAuth2Parameters();
params.setRedirectUri("your callback uri");
String authorizeUrl = oauthOperations.buildAuthorizeUrl(GrantType.AUTHORIZATION_CODE, params);
</pre>

>Get token (access, refresh)

<pre>
KakaoConnectionFactory connectionFactory = new KakaoConnectionFactory("your rest api key");
OAuth2Operations oauthOperation = connectionFactory.getOAuthOperations();
AccessGrant accessGrant = oauthOperation.exchangeForAccess("'code' value in callback uri request parameters", "your callback uri", null);

String accessToken = accessGrant.getAccessToken();
String refreshToken = accessGrant.getRefreshToken();
long expireTime = accessGrant.getExpireTime();
</pre>

>Get token from refresh token

<pre>
KakaoConnectionFactory connectionFactory = new KakaoConnectionFactory("your rest api key");
OAuth2Operations oauthOperation = connectionFactory.getOAuthOperations();
AccessGrant accessGrant = oauthOperation.refreshAccess("your refresh token", null);
</pre>

>Create kakao template

<pre>
Kakao kakao = new KakaoTemplate("your access token", "your admin key");
</pre>

>[User opreation](https://developer.kakao.com/docs/restapi#사용자-관리)

<pre>
kakao.userOperation()
</pre>

>[Story operation](https://developer.kakao.com/docs/restapi#카카오스토리)

<pre>
kakao.storyOperation()
</pre>

>[Talk operation](https://developer.kakao.com/docs/restapi#카카오톡-프로필-요청)

<pre>
kakao.talkOperation()
</pre>

>[Push operation](https://developer.kakao.com/docs/restapi#푸시-알림)

<pre>
kakao.pushOperation()
</pre>