<h2>✅ 1. SSR vs CSR 차이점</h2>

항목 | SSR (Server-Side Rendering) | CSR (Client-Side Rendering, SPA)
-- | -- | --
렌더링 위치 | 서버가 HTML 생성 후 브라우저에 전달 | 브라우저가 JS로 HTML을 렌더링
최초 속도 | 첫 로딩 빠름 (HTML 바로 옴) | 첫 로딩 느림 (JS 다운로드 후 렌더링)
SEO | 우수 (크롤러가 HTML을 바로 읽음) | 보통 별도 설정 필요
동적 처리 | 적고 간단한 사이트에 적합 | 동적/복잡한 인터랙션에 적합
사용 기술 | JSP, Thymeleaf, Next.js (서버 기능 포함) 등 | React, Vue, Angular 등 SPA 프레임워크

<h2>✅ 2. JWT 인증 방식은 상황에 따라 다르게 사용</h2>
<h3>🔹 CSR(SPA)에서는 → <code>Bearer 토큰 방식</code> 사용</h3>
<p>이유</p>
<hr>
<p>토큰을</p>
<pre><code>localStorage
</code></pre>
<p>/</p>
<pre><code>sessionStorage
</code></pre>
<p>에 저장 후,</p>
<hr>
<p>JS 코드로 요청마다</p>
<pre><code>Authorization: Bearer
</code></pre>
<p>헤더에 붙여 전송</p>
<hr>
<p>→ 서버에서 헤더의 토큰을 꺼내 검증</p>
<hr>
<pre><code>// React 등에서 사용 예시
axios.get(&quot;/api/mypage&quot;, {
  headers: {
    Authorization: `Bearer ${token}`
  }
});

</code></pre>
<p>🟡 장점: 유연함, 모바일 앱과 공통 사용</p>
<p>🔴 단점: XSS에 취약 (JS에서 토큰 접근 가능)</p>
<hr>
<h3>🔸 SSR에서는 → <code>HttpOnly 쿠키 방식</code> 사용</h3>
<p>이유</p>
<hr>
<p>JWT를</p>
<p><strong>HttpOnly 쿠키에 저장</strong></p>
<p>하고,</p>
<hr>
<p>브라우저가 요청 시</p>
<pre><code>Cookie
</code></pre>
<p>헤더에 자동 포함</p>
<hr>
<p>서버는 쿠키에서 토큰을 꺼내 인증 처리</p>
<hr>
<pre><code>GET /mypage
Cookie: access_token=eyJhbGciOi...
</code></pre>
<p>🟢 장점: 보안 우수 (XSS 방지), JS 없이 인증 가능</p>
<p>🔴 단점: CSRF 대응 필요 (SameSite, CSRF 토큰 등)</p>
<hr>
<h2>✅ 결론 요약</h2>

환경 | 적합한 인증 방식 | 이유
-- | -- | --
CSR (SPA) | Bearer 방식 | JS에서 토큰 관리, API 중심 구조에 적합
SSR | HttpOnly 쿠키 | 요청 시 자동 인증, 보안 우수, 렌더링 전 인증 가능


<h1>SSR 에서 JWT를 헤더로 관리한다면  ?</h1>
<h2>❗ 주요 불편함과 문제점</h2>

문제 | 설명
-- | --
❌ 헤더는 브라우저가 자동으로 안 붙임 | Authorization: Bearer <token>은 JS가 직접 붙여야 함. 하지만 SSR에서는 JS가 렌더링 전에 실행되지 않음.
❌ HTML 렌더링 전에 사용자 인증 불가 | 서버는 헤더를 통해 사용자 인증을 해야 하는데, 프론트에서 토큰을 꺼내기 전에 서버는 이미 렌더링을 시작함.
❌ 초기 페이지 진입 시 인증 정보 없음 | 첫 화면 접근 시, 서버는 클라이언트가 보내줄 Authorization 헤더가 없으면 인증 불가 상태로 판단할 수 있음.
❌ 토큰 유지 어려움 | localStorage나 sessionStorage에 저장된 토큰은 JS가 꺼내기 전까진 무용지물. 즉 SSR에서 불편함이 큼.
❌ 브라우저 새로고침마다 인증 끊김 | 새로고침 시 JS가 실행되기 전에는 헤더를 설정할 수 없어 SSR에서 사용자 인증 상태를 유지하기 어려움.


<hr>
<h2></h2>
<!-- notionvc: 0a580dd3-462f-4095-b3f5-8f1a71b3ac6a -->
<hr>
<h2>📌 정리</h2>
<blockquote>
<p>SSR에서 JWT를 헤더로 보내려면, 사용자가 요청을 보낼 때마다 프론트에서 JS로 토큰을 꺼내서 수동으로 붙여야 한다.</p>
</blockquote>
<!-- notionvc: 4677c9fe-03cd-47e2-93c1-bbc928530d48 -->