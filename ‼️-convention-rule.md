# Commit convention

* `feat` : 새로운 기능 추가, 기존의 기능을 요구 사항에 맞추어 수정
* `fix` : 기능에 대한 버그 수정
* `build` : 빌드 관련 수정
* `chore` : 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
* `ci` : CI 관련 설정 수정
* `docs` : 문서(주석) 수정
* `style` : 코드 스타일, 포맷팅에 대한 수정
* `refactor` : 기능의 변화가 아닌 코드 리팩터링 ex) 변수 이름 변경
* `test` : 테스트 코드 추가/수정
* `release` : 버전 릴리즈


# PR convention

```
Background
---
배경: 인증에 메일 서비스를 연동하기로 하여 리서치 후 mailgun을 사용하기로 했다.

Change
---
기존 회원가입 로직에 이메일 인증을 통해 가입해야 하는 1step을 더 추가했다.

Test
---
이메일 발송을 통한 실 테스트 확인
테스트 코드 함께 작성

Analatics
---
성능 테스트 결과, 비용 이메일 발송에 한건당 30원 필요. 현재 가입 추이로...

Discuss
---
for문 여러개로 작성 하였지만, 좋은 방법이라고 생각하지는 않습니다.
혹시나 더 좋은 방법이 있으면 말씀해 주시면 적극 반영해 보겠습니다.
```

# Branch convention
```
개인 fork branch → Feature → Develop → Main
```
- 개인 원격 Branch → 랩슐랭 Feature / ~ (ex: feature/login)
    - `일반 Commit & Merge`
    - 코드리뷰 O, Approve 최소 1명

- 랩슐랭 Feature → Develop
    - `Squash And Merge`
    - 코드리뷰 X,  Approve 최소 1명

- 랩슐랭 Develop → Main
    - `Rebase And Merge`
    - 코드리뷰 X,  Approve 최소 2명
