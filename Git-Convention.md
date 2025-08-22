# 1. Commit Message Convention

### 1 -1. Commit Type

> 아래 Commit Type을 사용한다.
> 

| **Type** | **Description** |
| --- | --- |
| **feat** | 새로운 기능 구현 |
| **fix** | 버그 및 오류 해결 |
| **ui** | UI 작업 (화면 등) |
| **design** | Type, Color, Theme값 및 XML 작업 |
| **style** | 코드 포맷·세미콜론 누락 등 스타일 변경 (기능 변경 無) |
| **refactor** | 코드 리팩토링 또는 성능 개선, 기능 개선 등 모두 포함 |
| **test** | 테스트 코드 추가·수정 |
| **chore** | 빌드 스크립트 수정, 패키지 매니저·CI 설정, 파일 추가·삭제, 파일 혹은 폴더명 변경 등 잡일 |
| **dosc** | 문서(README, 코멘트) 개정 |

### 1 -2. Commit Message Structure

> 아래 Commit Structure를 준수한다.
> 

```css
[Type/#IssueNumber] 제목

(한줄 띄어 분리)

본문 (Body)

---

[feat/#15] 카카오 로그인 개발

카카오 로그인 개발을 위해 카카오SDK를 활용하여 로그인 기능 개발
```

- **[Type/#IssueNumber]**
    - `Type` : Commit Type
    - `#IssueNumber` : 연관된 이슈 번호 (Github Issue 번호)
    - 대괄호 `[ ]` 안에 붙여쓰고, 한 칸 띄워 제목 작성
- **예시**
    
    ![commit.PNG](attachment:88e5fd00-87ca-45ca-a1d9-b78c830f1688:commit.png)
    

# 2. Branch Convention

> 아래 Branch Convention을 준수한다.
> 

```css
Type/#IssueNumber-description-description-description

---

feat/#15-kakao-login
```

- **Type/**
    - 1 -1. Commit Type을 기반하여 아래 형식으로 작성한다.
        - feat/
        - fix/
        - 등등
- **#IssueNumber**
    - 연관된 이슈 번호 (Github Issue 번호)
- **description**
    - 단어 사이에는 하이픈 `-`을 사용한다.
- **예시**
    
    ![branch.PNG](attachment:fb62b69e-bd17-4cd2-9bdf-41cb8284e148:branch.png)
    

# 3. Issue & PR Convention

### 3 -1. Label

> Issue와 PR의 작업 내용에 해당하는 Label을 명시한다.
> 

| **Type** | **Description** |
| --- | --- |
| **FEAT** | 새로운 기능 구현 |
| **FIX** | 버그 및 오류 해결 |
| **UI** | UI 작업 (화면 등) |
| **DESIGN** | Type, Color, Theme값 및 XML 작업 |
| **REFACTOR** | 코드 리팩토링 또는 성능 개선, 기능 개선 등 모두 포함 |
| **CHORE** | 빌드 스크립트 수정, 패키지 매니저·CI 설정, 파일 추가·삭제, 파일 혹은 폴더명 변경 등 잡일 |
| **TEST** | 테스트 코드 추가·수정 |
| **BUG** | 버그 및 오류 발생 (발생한 버그를 알립니다.) |
| QUESTION | 질문 |
| **DOSC** | 문서(README, 코멘트) 개정 |
|  |  |

### 3 -2. Issue Convention

> Issue Template
> 
- Issue 제목 양식은 없다.
- 버그발생, 질문을 제외한 모든 이슈는 해당 템플릿을 사용한다.

```markdown
## **🛠 What is this issue?**
<!-- 어떤 이슈가 있는지 작성합니다. -->
- 
- 

## **🏃‍♀️ Progress**
<!-- 진행 상황을 확인하기 위해 할 일을 작성하고 체크합니다. -->
- [ ] 할 일 1 (아직 안 함)
- [x] 할 일 2 (완료)

```

> Bug Template
> 
- 발견한 버그, 알려야할 버그등은 해당 템플릿을 사용한다.

```markdown
## **🚨 What is this Bug**
<!-- 어떤 버그가 있는지 작성합니다. -->
-
-

## **📸 Screenshot**
<!-- 발생한 버그에 대한 스크린샷 또는 gif를 업로드합니다. -->

```

> Question Template
> 
- 질문이 있다면 해당 템플릿을 사용한다. ( 도움요청 등)

```markdown
## **I have Question**
<!-- 어떤 질문 있는지 작성합니다. -->
-
-

## **📸 Screenshot**
<!-- 질문에 대한 스크린샷 또는 gif를 업로드합니다. -->
```

### 3 -3. PR Convention

> 아래 PR Convention을 준수한다.
> 
- PR 제목 작성 요령

```markdown
[LabelType/#IssueNumber] Summary
```

- 예시
    
    ![pr.PNG](attachment:8360c0a9-9ce7-47a7-b691-30885874ffb3:pr.png)
    

```markdown
## **🛠 Related issue**
<!-- 꼭 이슈 번호를 기재합니다. -->
- resolved #IssueNumber

## **✏️ Work Description**
<!-- 어떤 작업을 어떻게 했는지 작성합니다. -->
- 
- 
- 

## **📸 Screenshot**
<!-- 작업물에 대한 스크린샷 또는 gif를 업로드합니다. -->

## **📢 To Reviewers**
<!-- 따로 할 말이 있다면 작성합니다. -->
<!-- ex) dialog에 대한 작업은 다음 이슈에서 진행합니다. -->
```

# 4. Git flow Convention

![](https://wac-cdn.atlassian.com/dam/jcr:34c86360-8dea-4be4-92f7-6597d4d5bfae/02%20Feature%20branches.svg?cdnVersion=2893)

> Main, Develop, Feature 형식만 응용한다.
> 
- Main에서 문제가 발생했을시 Develop에서 해결한다.

[**[참고링크](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)**](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)