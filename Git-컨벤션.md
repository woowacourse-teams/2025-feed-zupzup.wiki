## 커밋 컨벤션

### ✅ Squash merge

#### 선택 이유
- 불필요한 커밋 히스토리를 깔끔하게 정리 가능
- 대분류, 소분류가 발생하기에 장애 발생시 히스토리 추적이 쉽다

### ✅ 커밋 메시지 컨벤션

| Type | 설명 |
|------|------|
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| style | 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락 등) |
| refactor | 코드 리팩토링 |
| test | 테스트 코드 추가 |
| chore | 빌드 업무 수정, 패키지 매니저 수정 |

#### 예시
```text
feat: 초기 기능 개발

상세내용1 (필요시)
```

## 이슈 컨벤션

### ✅ Issue Template

#### Task Template
```text
## 🔨 어떤 작업인가요?
> 작업에 대해 간결하게 설명해주세요

## ✅ 작업 상세 내용
- [ ] TODO
- [ ] TODO
- [ ] TODO

## 🙋🏻 참고할만한 자료(선택)
```
#### Bug Template
```text
## 🐞 어떤 버그인가요?
> 어떤 버그인지 간결하게 설명해주세요

## 💻 어떤 상황에서 발생한 버그인가요?
> (가능하면) Given-When-Then 형식으로 서술해주세요

## ✅ 예상 결과
> 예상했던 정상적인 결과가 어떤 것이었는지 설명해주세요

### 📄 로그
*No response*

## 참고할만한 자료(선택)
```

### ✅ 네이밍 컨벤션

- 작업 내용만 적기

### ✅ Issue Label
```text
✨feature : 새로운 기능 추가
🎬release : 배포 작업
🐛bug : 버그 트러블 슈팅
🐤frontend : 프론트엔드 작업
🐧backend : 백엔드 작업
🛠️refactor : 리팩토링
```

## PR 컨벤션

### ✅ PR Template

```text
## 😉 연관 이슈

## 🚀 작업 내용

## 💬 리뷰 중점사항
```

### ✅ PR 네이밍 컨벤션

- 작업 내용만 적기

## 브랜치 전략

### ✅ Git Flow

<img width="600" height="400" alt="Image" src="https://github.com/user-attachments/assets/285aca38-e7bc-4edd-957b-5509d10d54db" />

```text
main: 배포된 코드
release : 배포 가능한 안정적인 코드
develop: 개발 중인 코드
feature branches: 기능별 개발 브랜치
fix branches: 수정 브랜치
````
참고사항
release 브랜치는 사용하지 않음 (현재 프로젝트 단계에서 불필요하다고 판단)

### ✅ 브랜치 네이밍 컨벤션
```text
{prefix}/#{이슈번호}-{도메인}
```

### ✅ Prefix 종류
```text
feature: 새로운 기능 개발
hotfix: 긴급 버그 수정
refactor: 리팩토링
fix: 버그 수정
```
#### 예시
```text
feature/#1-login
hotfix/#2-payment
refactor/#3-user
fix/#4-validation
```text
