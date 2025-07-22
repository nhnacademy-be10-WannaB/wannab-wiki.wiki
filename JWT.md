<p><strong>Http의 특징</strong></p>
<ol>
<li>무상태성 : 서버가 클라이언트의 이전 요청 상태를 기억하지 않음 → 각 요청은 독립적임</li>
<li>비연결성 : 클라이언트(요청) → 서버(응답) → 연결 끊김</li>
</ol>
<p>위의 같은 특징으로 각 요청마다 사용자를 검증할 필요가 있음!!</p>
<p><strong>이전에 사용한 세션 방식</strong></p>
<ol>
<li>로그인 시 세션ID가 생성되어 DB에 저장됨</li>
<li>이후 클라이언트가 요청할 때마다 클라이언트 쿠키에 있는 세션ID와 DB의 세션ID를 검증</li>
<li>검증이 완료된 후(filter) 요청처리</li>
</ol>
<p><strong>문제점</strong></p>
<ol>
<li>세션이 많아질수록 서버 메모리 or db  부하 증가</li>
<li>수평 확장에 문제 발생(서버 분산 구조) : 세션 정보가 한 서버에만 존재 → 인증 오류 발생 가능성 있음</li>
<li>세션 탈취? 쿠키 탈취? → 계정 도용</li>
</ol>
<h3>JWT(Java Web Token)</h3>
<p>jwt는 서버가 세션을 저장하지 않아도 되도록하는 방식</p>
<p><strong>동작과정</strong></p>
<ol>
<li>로그인 성공 시 : 서버가 클라이언트에게 jwt를 생성하여 전달</li>
<li>클라이언트는 jwt를 localStorage 또는 쿠키에 저장</li>
<li>이후 클라이언트가 보내는 요청에는 http header에 jwt를 붙어서 감</li>
<li>서버는 요청마다 jwt만 검사해서 사용자를 확인? 검증?한다</li>
</ol>
<p><strong>jwt의 구조</strong></p>
<p>Header - 토큰 타입, signature 알고리즘</p>
<p>Payload - 사용자 정보(userId, role)</p>
<pre><code class="language-jsx">Header:  { &quot;alg&quot;: &quot;HS256&quot;, &quot;typ&quot;: &quot;JWT&quot; }
Payload: { &quot;userId&quot;: 123, &quot;role&quot;: &quot;admin&quot; }
</code></pre>
<p>Signature - Base64로 인코딩된 header, payload와 비밀키를 서명 알고리즘으로 생성</p>
<pre><code class="language-jsx">message = base64UrlEncode(Header) + &quot;.&quot; + base64UrlEncode(Payload)
Signature = HMAC-SHA256(message, secret_key)
</code></pre>
<p><strong>Signature 알고리즘 종류</strong></p>
<p>대칭키 기반(HMAC) - 간단하고 빠름, 소규모 서비스나 서버 간 신뢰가 있는 구조에서 적합</p>

알고리즘 | 설명
-- | --
HS256 | HMAC + SHA-256 (가장 널리 사용)
HS384 | HMAC + SHA-384
HS512 | HMAC + SHA-512

<p>비대칭키 기반(RSA, ECDSA) - 서명자와 검증자 분리가 필요한 환경</p>

알고리즘 | 설명
-- | --
RS256 | RSA + SHA-256 (공개키/개인키 방식)
RS384 | RSA + SHA-384
RS512 | RSA + SHA-512
ES256 | ECDSA + SHA-256 (타원곡선 암호방식)
ES384 | ECDSA + SHA-384
ES512 | ECDSA + SHA-512

**주의할 점**

1. payload에 사용자 정보를 저장 → 민감한 정보는 저장X

jwt는 암호화가 아닌 base64로 인코딩된 문자열 → 디코딩 가능 : payload 내용을 알아낼 가능성이 있음

1. jwt를 localStorage에 저장하면 xss에 취약함(자바 스크립트로 localStorage를 건드릴 수 있는듯함)

그래서 쿠키에 저장하고 CSRF 대비책으로 http-only, secure 옵션을 사용하도록 함

++ localStorage가 아닌 쿠키에 저장하면 직접 헤더를 설정할 필요없이 자동으로 요청에 붙어감 ^^>

ㄴ→ 쿠키가 자동으로 요청에 붙어가도록 두면 각 rest api 서버에서 파싱하는 코드가 중복됨

ㄴ→ jwt 토큰을 gateway에서 디코딩 → 파싱 → header에 붙임

SSR(서버 사이드 렌더링)에서는 주로 HttpOnly + Secure + 쿠키로 jwt토큰을 저장

httponly 옵션이 있으면 js에서는 쿠키를 읽어올 수 없음 → credential 옵션을 사용하여 직접 쿠키에 있는 Jwt 토큰을 확인할 수는없지만 js에서 비동기로 보내는 요청에 대해 쿠키를 자동전송할 수 있게 해줌

### access, refresh Token

access token : 인증된 사용자임을 증명하는 것(만료기간이 지나지 않았을 경우)

refresh token : 사용자가 재 로그인 하는 번거로움을 없애기 위해 access token이 만료되고 refresh token이 만료되지 않았을 때 access token을 재발급 하는데 사용되는 것

### FeignClient

이 친구로 요청한 response의 쿠키는 client에게 가지 않음 → 왜? 브라우저가 아님

jwt토큰을 쿠키를 저장하는 곳은 api를 호출하는 front 서버!

토큰 발급 : client → front → gateway → user api(토큰 발급) → gateway → front(쿠키저장) → client(브라우저) 

토큰 검증 : client → front(헤더에 토큰 저장) → gateway(토큰 검증) → api

토큰 재발급 : client → front → gateway(재발급 예외처리) → front(예외처리 재발급 api 요청) → gateway → api(토큰 발급) → gateway → front(쿠키에 토큰 저장) → client(브라우저 쿠키 재발급 완료) → js에서 기존 요청 기억해서 다시 요청하기(어떻게하지..)

### 토큰 저장
<h3></h3>
<!-- notionvc: 01beb041-bb54-461d-b22c-5e0e2970dec1 -->

<h3>jwt 유틸 클래스</h3>
<pre><code class="language-jsx">package com.example.jwt.demo_jwt;

import static java.security.KeyRep.Type.SECRET;

import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import java.nio.charset.StandardCharsets;
import java.security.Key;
import java.util.Date;

public class JwtUtil {
    private static final String SECRET = &quot;P3C+yJU3dv7iXM2umvApxy7NTkfm2BL6V3GBIPTbe/Q=&quot;;
    private static final Key SECRET_KEY = Keys.hmacShaKeyFor(SECRET.getBytes(StandardCharsets.UTF_8));

    public static String createAccessToken(String username) {
        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + 15 * 60 * 1000)) // 15분
                .signWith(SignatureAlgorithm.HS256, SECRET_KEY)
                .compact();
    }

    public static String createRefreshToken(String username) {
        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + 7 * 24 * 60 * 60 * 1000)) // 7일
                .claim(&quot;type&quot;, &quot;refresh&quot;) // 추가 구분자 claim
                .signWith(SignatureAlgorithm.HS256, SECRET_KEY)
                .compact();
    }

    // 토큰 검증 및 파싱
    public static String validateAndGetUsername(String token) {
        return Jwts.parser()
                .setSigningKey(SECRET_KEY)
                .parseClaimsJws(token)
                .getBody()
                .getSubject();
    }
}

</code></pre>
<h3>로그인 컨트롤러 jwt 쿠키설정</h3>
<pre><code class="language-jsx">import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.web.bind.annotation.*;

@RestController
public class AuthController {

    @PostMapping(&quot;/login&quot;)
    public String login(@RequestParam String username,
                        @RequestParam String password,
                        HttpServletResponse response) {

        // 실제로는 username/password를 DB에서 검증해야 함
        if (&quot;user&quot;.equals(username) &amp;&amp; &quot;1234&quot;.equals(password)) {
            String jwt = JwtUtil.generateToken(username);

            Cookie cookie = new Cookie(&quot;access_token&quot;, jwt);
            cookie.setHttpOnly(true);           // 자바스크립트에서 접근 불가
            cookie.setSecure(true);             // HTTPS 환경에서만 전송
            cookie.setPath(&quot;/&quot;);                // 전체 경로에서 사용 가능
            cookie.setMaxAge(60 * 60);          // 1시간 유효

            response.addCookie(cookie);

            return &quot;로그인 성공&quot;;
        } else {
            return &quot;아이디 또는 비밀번호 오류&quot;;
        }
    }
}
</code></pre>
<h3>서버 설정 주의</h3>
<pre><code class="language-jsx">@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping(&quot;/**&quot;)
                .allowedOrigins(&quot;&lt;http://localhost:3000&gt;&quot;) // 프론트 주소
                .allowedMethods(&quot;*&quot;)
                .allowCredentials(true); // -&gt; 허용 해줘야함
    }
}

</code></pre>
<h3>쿠키 자동 전송 설정</h3>
<pre><code class="language-jsx">axios.post(&quot;&lt;https://yourdomain.com/login&gt;&quot;, {
  username: &quot;user&quot;,
  password: &quot;1234&quot;
}, {
  withCredentials: true // -&gt; 설정 
});
</code></pre>
<h3>의존성</h3>
<pre><code class="language-jsx">        &lt;dependency&gt;
            &lt;groupId&gt;io.jsonwebtoken&lt;/groupId&gt;
            &lt;artifactId&gt;jjwt-api&lt;/artifactId&gt;
            &lt;version&gt;0.11.5&lt;/version&gt;
        &lt;/dependency&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;io.jsonwebtoken&lt;/groupId&gt;
            &lt;artifactId&gt;jjwt-impl&lt;/artifactId&gt;
            &lt;version&gt;0.11.5&lt;/version&gt;
        &lt;/dependency&gt;
        &lt;dependency&gt;
            &lt;groupId&gt;io.jsonwebtoken&lt;/groupId&gt;
            &lt;artifactId&gt;jjwt-jackson&lt;/artifactId&gt;
            &lt;version&gt;0.11.5&lt;/version&gt;
        &lt;/dependency&gt;
</code></pre>
<p>비밀키 설정 - HS256(널리 사용된다고 함)</p>
<pre><code class="language-jsx">byte[] keyBytes = new byte[byteLength];
new SecureRandom().nextBytes(keyBytes);
return Base64.getEncoder().encodeToString(32); // 32바이트 = 256비트

private static final String SECRET = &quot;P3C+yJU3dv7iXM2umvApxy7NTkfm2BL6V3GBIPTbe/Q=&quot;;
private static final Key SECRET_KEY = Keys.hmacShaKeyFor(SECRET.getBytes(StandardCharsets.UTF_8));
</code></pre>
<!-- notionvc: 50daa1f8-e496-473f-9486-b7927eae70ae -->