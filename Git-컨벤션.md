<h3>커밋 컨벤션</h3>
<p><strong>Squash merge</strong></p>
<ul>
<li>선택 이유
<ul>
<li>불필요한 커밋 히스토리를 깔끔하게 정리 가능</li>
<li>대분류, 소분류가 발생하기에 장애 발생시 히스토리 추적이 쉽다.</li>
</ul>
</li>
</ul>
<p><strong>커밋 메시지 컨벤션</strong></p>

Type | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정
style | 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락 등)
refactor | 코드 리팩토링
test | 테스트 코드 추가
chore | 빌드 업무 수정, 패키지 매니저 수정


<p>ex)</p>
<pre><code class="language-java">feat: 초기 기능 개발 

- 상세내용1 (필요시)
</code></pre>
<h3>✅ 이슈 컨벤션</h3>
<p><strong>Issue Template</strong></p>
<ul>
<li>Task Template</li>
</ul>
<pre><code>## 🔨 어떤 작업인가요?
&gt; 작업에 대해 간결하게 설명해주세요

## ✅ 작업 상세 내용
- [ ] TODO
- [ ] TODO
- [ ] TODO

## 🙋🏻 참고할만한 자료(선택)
</code></pre>
<ul>
<li>Bug Template</li>
</ul>
<pre><code>## 🐞 어떤 버그인가요?
&gt; 어떤 버그인지 간결하게 설명해주세요

## 💻 어떤 상황에서 발생한 버그인가요?
&gt; (가능하면) Given-When-Then 형식으로 서술해주세요

## ✅ 예상 결과
&gt; 예상했던 정상적인 결과가 어떤 것이었는지 설명해주세요

### 📄 로그
_No response_

## 참고할만한 자료(선택)

</code></pre>
<p><strong>Issue 네이밍 컨벤션</strong></p>
<ul>
<li>작업 내용만 적기</li>
</ul>
<p>issue label을 달기</p>
<ul>
<li><a href="https://github.com/FashionForecast/FashionForecast-server/issues?q=state%3Aopen%20label%3A%E2%9C%A8feature">**✨feature</a>** 새로운 기능 추가</li>
<li><a href="https://github.com/FashionForecast/FashionForecast-server/issues?q=state%3Aopen%20label%3A%22%F0%9F%8E%AC%20release%22">**🎬 release</a>** 배포 작업</li>
<li><a href="https://github.com/FashionForecast/FashionForecast-server/issues?q=state%3Aopen%20label%3A%F0%9F%90%9Bbug">**🐛bug</a>** 버그수정</li>
<li><a href="https://github.com/FashionForecast/FashionForecast-server/issues?q=state%3Aopen%20label%3A%F0%9F%90%A4frontend">**🐤frontend</a>** 프론트엔드 작업</li>
<li><a href="https://github.com/FashionForecast/FashionForecast-server/issues?q=state%3Aopen%20label%3A%F0%9F%90%A7backend">**🐧backend</a>** 백엔드 작업</li>
<li><a href="https://github.com/FashionForecast/FashionForecast-server/issues?q=state%3Aopen%20label%3A%F0%9F%9B%A0%EF%B8%8Frefactor">**🛠️refactor</a>** 리팩토링</li>
</ul>
<h3>✅ PR 컨벤션</h3>
<p><strong>PR Template</strong></p>
<pre><code class="language-java">## 😉 연관 이슈

## 🚀 작업 내용

## 💬 리뷰 중점사항
</code></pre>
<p><strong>PR 네이밍 컨벤션</strong></p>
<ul>
<li>작업 내용만 적기</li>
</ul>
<h3>✅ 브랜치 전략</h3>
<ul>
<li>
<p>브랜치 네이밍 컨벤션</p>
<p>: <code>{prefix}/#{이슈번호}-{도메인}</code></p>
</li>
<li>
<p>prefix는 feature, hotfix, refactor, fix로 구성</p>
</li>
</ul>
<pre><code class="language-java">feature/#1-도메인
hotfix/#2-도메인
refactor/
fix/
</code></pre>
<h3>Git flow</h3>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/9601251a-7b91-4a00-b891-5e1156925e41/7fd34d9f-c54d-488f-a933-1da3a3afb089/Untitled.png" alt="Untitled"></p>
<ul>
<li>release는 필요없음. (release 서버를 띄울 시기가 아니라고 판단)</li>
</ul>
<!-- notionvc: eace5717-666b-4243-8d7a-656f5c212a0a -->### 커밋 컨벤션

**Squash merge**

- 선택 이유
    - 불필요한 커밋 히스토리를 깔끔하게 정리 가능
    - 대분류, 소분류가 발생하기에 장애 발생시 히스토리 추적이 쉽다.

**커밋 메시지 컨벤션**

| Type | 설명 |
| --- | --- |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락 등) |
| refactor | 코드 리팩토링 |
| test | 테스트 코드 추가 |
| chore | 빌드 업무 수정, 패키지 매니저 수정 |

ex)

```java
feat: 초기 기능 개발 

- 상세내용1 (필요시)
```

### ✅ 이슈 컨벤션

**Issue Template**

- Task Template

```
## 🔨 어떤 작업인가요?
> 작업에 대해 간결하게 설명해주세요

## ✅ 작업 상세 내용
- [ ] TODO
- [ ] TODO
- [ ] TODO

## 🙋🏻 참고할만한 자료(선택)
```

- Bug Template

```
## 🐞 어떤 버그인가요?
> 어떤 버그인지 간결하게 설명해주세요

## 💻 어떤 상황에서 발생한 버그인가요?
> (가능하면) Given-When-Then 형식으로 서술해주세요

## ✅ 예상 결과
> 예상했던 정상적인 결과가 어떤 것이었는지 설명해주세요

### 📄 로그
_No response_

## 참고할만한 자료(선택)

```

**Issue 네이밍 컨벤션**

- 작업 내용만 적기

issue label을 달기

- ✨feature 새로운 기능 추가
- 🎬release 배포 작업
- 🐛bug 버그 트러블 슈팅
- 🐤frontend 프론트엔드 작업
- 🐧backend 백엔드 작업
- 🛠️refactor 리팩토링

### ✅ PR 컨벤션

**PR Template**

```java
## 😉 연관 이슈

## 🚀 작업 내용

## 💬 리뷰 중점사항
```

**PR 네이밍 컨벤션**

- 작업 내용만 적기

### ✅ 브랜치 전략

- 브랜치 네이밍 컨벤션
    
    : `{prefix}/#{이슈번호}-{도메인}` 
    
- prefix는 feature, hotfix, refactor, fix로 구성

```java
feature/#1-도메인
hotfix/#2-도메인
refactor/
fix/
```

### Git flow

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9601251a-7b91-4a00-b891-5e1156925e41/7fd34d9f-c54d-488f-a933-1da3a3afb089/Untitled.png)

- release는 필요없음. (release 서버를 띄울 시기가 아니라고 판단)