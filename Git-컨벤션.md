<html><head></head><body><h1>Git 컨벤션</h1>
<h2>📝 커밋 컨벤션</h2>
<h3>Squash merge</h3>
<ul>
<li><strong>선택 이유</strong>
<ul>
<li>불필요한 커밋 히스토리를 깔끔하게 정리 가능</li>
<li>대분류, 소분류가 발생하기에 장애 발생시 히스토리 추적이 쉽다</li>
</ul>
</li>
</ul>
<h3>커밋 메시지 컨벤션</h3>

Type | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정
style | 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락 등)
refactor | 코드 리팩토링
test | 테스트 코드 추가
chore | 빌드 업무 수정, 패키지 매니저 수정


<p><strong>예시</strong></p>
<pre><code>feat: 초기 기능 개발 

- 상세내용1 (필요시)
</code></pre>
<h2>📋 이슈 컨벤션</h2>
<h3>Issue Template</h3>
<p><strong>Task Template</strong></p>
<pre><code>## 🔨 어떤 작업인가요?
&gt; 작업에 대해 간결하게 설명해주세요

## ✅ 작업 상세 내용
- [ ] TODO
- [ ] TODO
- [ ] TODO

## 🙋🏻 참고할만한 자료(선택)
</code></pre>
<p><strong>Bug Template</strong></p>
<pre><code>## 🐞 어떤 버그인가요?
&gt; 어떤 버그인지 간결하게 설명해주세요

## 💻 어떤 상황에서 발생한 버그인가요?
&gt; (가능하면) Given-When-Then 형식으로 서술해주세요

## ✅ 예상 결과
&gt; 예상했던 정상적인 결과가 어떤 것이었는지 설명해주세요

### 📄 로그
_No response_

## 참고할만한 자료(선택)
</code></pre>
<h3>Issue 네이밍 컨벤션</h3>
<ul>
<li>작업 내용만 적기</li>
</ul>
<h3>Issue Label</h3>
<ul>
<li><strong>✨feature</strong> 새로운 기능 추가</li>
<li><strong>🎬release</strong> 배포 작업</li>
<li><strong>🐛bug</strong> 버그 트러블 슈팅</li>
<li><strong>🐤frontend</strong> 프론트엔드 작업</li>
<li><strong>🐧backend</strong> 백엔드 작업</li>
<li><strong>🛠️refactor</strong> 리팩토링</li>
</ul>
<h2>🔀 PR 컨벤션</h2>
<h3>PR Template</h3>
<pre><code>## 😉 연관 이슈

## 🚀 작업 내용

## 💬 리뷰 중점사항
</code></pre>
<h3>PR 네이밍 컨벤션</h3>
<ul>
<li>작업 내용만 적기</li>
</ul>
<h2>🌿 브랜치 전략</h2>
<h3>브랜치 네이밍 컨벤션</h3>
<p><code>{prefix}/#{이슈번호}-{도메인}</code></p>
<h3>Prefix 종류</h3>
<ul>
<li><code>feature</code>: 새로운 기능 개발</li>
<li><code>hotfix</code>: 긴급 버그 수정</li>
<li><code>refactor</code>: 리팩토링</li>
<li><code>fix</code>: 버그 수정</li>
</ul>
<p><strong>예시</strong></p>
<pre><code>feature/#1-login
hotfix/#2-payment
refactor/#3-user
fix/#4-validation
</code></pre>
<h3>Git Flow</h3>
<ul>
<li><strong>main</strong>: 배포 가능한 안정적인 코드</li>
<li><strong>develop</strong>: 개발 중인 코드</li>
<li><strong>feature branches</strong>: 기능별 개발 브랜치</li>
<li><strong>hotfix branches</strong>: 긴급 수정 브랜치</li>
</ul>
<p><strong>참고사항</strong></p>
<ul>
<li>release 브랜치는 사용하지 않음 (현재 프로젝트 단계에서 불필요하다고 판단)</li>
</ul></body></html>