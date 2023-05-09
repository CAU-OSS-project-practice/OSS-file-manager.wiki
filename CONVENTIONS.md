# 코딩컨벤션

# git flow

이슈 파기 → 판 다음 레이블달고, 이슈를 브랜치랑 프로젝트 연결 → 브랜치에서 작업 → Develop에 PR 날리기

# git convention

```jsx
FEATURE : 기능 구현
DESIGN : 디자인 코드 수정(css 등)
REFACTOR : 코드 리팩토링
CHORE : 빌드 및 패키지 관련 작업
DOCS : 문서(README 등)
```

## issue convention

ex) git add 기능을 구현할 것이다 ~

이슈명 정하고 내용은 형식대로 맞춰서 작성

커밋단위보단 크게 잡기

```jsx
[FEATURE] View 에 새로운 영역 만들기
```

## PR convention

이슈명+이슈넘버

```jsx
[CHORE] 개발환경 세팅 #1
```

## branch convention

master branch : 최종 빌드

develop branch : 개발

`develop branch` 에서 자기가 개발할 내용 브랜치 따기

ex) 이름/개발내용/이슈넘버

```jsx
gh/design/30
```

## commit convention

ex) issue number : #30, 기능개발

```jsx
[FEATURE] #30 - 커밋메세지
```

## naming convention

### 전역변수명 (g + 밑줄 + 변수명)

```
# Correct
g_text
g_text_length
```

# PR 날리기 전 conflict 방지

local develop브랜치에서 origin/develop을 pull받는다

```jsx
git fetch
git checkout develop
git pull origin delveop
```

내 브랜치를 원격 develop 브랜치에 merge

```jsx
git checkout gh/feature/1
git merge develop
```