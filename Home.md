# 1. API 기본정보

## 1-1. User Service

| 메서드 | 요청 URL                       | 출력 포맷 | 설명                                             |
| :----: | :----------------------------- | :-------: | :----------------------------------------------- |
|  GET   | `/admin/users`                 |   json    | [admin]가입한 전체 회원의 모든 정보 호출         |
|  GET   | `/admin/users/<username>`      |   json    | [admin]username에 해당하는 회원 권한 조회        |
|  PUT   | `/admin/activate/<username>`   |   json    | [admin]pathvariable로 전달된 유저 활성화         |
|  PUT   | `/admin/deactivate/<username>` |   json    | [admin]pathvariable로 전달된 유저 비활성화       |
|  POST  | `/signup`                      |   json    | username, password, nickname을 활용하여 회원가입 |
|  POST  | `/login`                       |   json    | username, password, nickname을 활용하여 로그인 |
|  GET   | `/users/me`                    |   json    | 로그인한 회원(본인)의 정보 조회                  |
|  GET   | `/users/ranking`               |   json    | 전체 회원들의 점수 랭킹 조회                     |

## 1-2. Quiz Service

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  GET   | `/admin/category`                      |   json    | [admin]전체 카테고리 조회                   |
|  POST  | `/admin/category/create`               |   json    | [admin]카테고리 추가                        |
|  PUT   | `/admin/category/update`               |   json    | [admin]카테고리명 수정                      |
| DELETE | `/admin/category/delete/<categoryNum>` |   json    | [admin]categoryNum에 해당되는 카테고리 삭제 |
|  GET   | `/quiz/`                               |   json    | 문제 전체 조회                              |
|  GET   | `/quiz/category`                       |   json    | 전체 카테고리 조회                          |
|  GET   | `/quiz/category/<categoryNum>`         |   json    | 카테고리 별 문제 조회                       |
|  GET   | `/quiz/<quizNum>`                      |   json    | 개별 문제 조회                              |
|  POST  | `/quiz/create`                         |   json    | 문제 생성                                   |
|  PUT   | `/quiz/update`                         |   json    | 문제 내용 수정                              |
| DELETE | `/quiz/delete/<quizNum>`               |   json    | quizNum에 해당되는 문제 삭제                |
|  POST  | `/quiz/user/solution`                  |   json    | 문제 풀이 서비스                            |

<br/>

# 2. 요청변수

Request body가 필요한 API의 내용을 기록했습니다.

## 2-1. 회원가입

### URL: POST /signup

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 |  타입  | 필수 여부 | 기본값 | 설명            |
| :---------: | :----: | :-------: | :----: | :-------------- |
|  username   | String |     Y     |        | 사용자 이름     |
|  password   | String |     Y     |        | 사용자 비밀번호 |
|  nickname   | String |     N     |        | 사용자 별명     |

```json
{
    "username": "새 사용자이름",
    "password" : "새 비밀번호",
    "nickname" : "새 별명"
}
```

### Response

```
status : 200
```

### Response Body

|   응답 변수명   |  타입   | 필수 여부 | 기본값 | 설명                  |
| :-------------: | :-----: | :-------: | :----: | :-------------------- |
|    username     | String  |     Y     |        | 사용자 이름           |
|    password     | String  |     Y     |        | 사용자 비밀번호       |
|    nickname     | String  |     N     |        | 사용자 별명           |
|    activated    | Boolean |     Y     |  true  | 사용자 계정 활성 여부 |
|   totalScore    | Double  |     Y     |  0.0   | 사용자 통합 점수      |
| authorityDtoSet |   Set   |     Y     |        | 사용자의 권한정보     |


```json
{
    "username": "나의 이름",
    "password": "암호화된 나의 비밀번호",
	"nickname": "나의 별명",
    "activated": true,
    "totalScore": 0.0,
    "authorityDtoSet": [
        {
            "authorityName": "ROLE_USER"
        }
    ]
}
```

<br/>

## 2-2. 로그인

### URL: POST /login

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 |  타입  | 필수 여부 | 기본값 | 설명            |
| :---------: | :----: | :-------: | :----: | :-------------- |
|  username   | String |     Y     |        | 사용자 이름     |
|  password   | String |     Y     |        | 사용자 비밀번호 |
|  nickname   | String |     N     |        | 사용자 별명     |

```json
{
    "username": "새 사용자이름",
    "password" : "새 비밀번호",
    "nickname" : "새 별명"
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명 |  타입  | 필수 여부 | 기본값 | 설명      |
| :---------: | :----: | :-------: | :----: | :-------- |
|    token    | String |     Y     |        | 토큰 정보 |

```json
{
    "token": "토큰 문자열"
}
```

<br/>
## 2-3. 계정 활성화(관리자 권한)

### URL: PUT /admin/activate/{username}

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명 |
| :---------: | :--: | :-------: | :----: | :--- |
|             |      |           |        |      |

```json
{
    "categoryNum": 1
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명 | 타입 | 필수 여부 | 기본값 | 설명 |
| :---------: | :--: | :-------: | :----: | :--- |
|             |      |           |        |      |

```json
{
    
}
```

<br/>

## 2-4. 계정 비활성화(관리자 권한)

### URL: PUT /admin/deactivate/{username}

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명 |
| :---------: | :--: | :-------: | :----: | :--- |
|             |      |           |        |      |
|             |      |           |        |      |

```json
{
    
}
```

<br/>

### Response

```
status : 201
```

### Response Body

| 응답 변수명 | 타입 | 필수 여부 | 기본값 | 설명 |
| :---------: | :--: | :-------: | :----: | :--- |
|             |      |           |        |      |
|             |      |           |        |      |

```json
{
    
}
```

<br/>

## 2-5. 카테고리 추가

### URL: POST /quiz/category/create

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명  |  타입  | 필수 여부 | 기본값 | 설명          |
| :----------: | :----: | :-------: | :----: | :------------ |
| categoryName | String |     Y     |        | 카테고리 이름 |

```json
{
    "categoryName": "새 카테고리"
}
```

### Response

```
status : 201
```

### Response Body

| 응답 변수명  |  타입  | 필수 여부 | 기본값 | 설명            |
| :----------: | :----: | :-------: | :----: | :-------------- |
| categoryNum  |  Long  |     Y     |        | 카테고리 식별자 |
| categoryName | String |     Y     |        | 카테고리 이름   |


```json
{
    "categoryNum": 1,
    "categoryName": "새 카테고리"
}
```

<br/>

## 2-6. 카테고리 변경

### URL: POST /quiz/category/update

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명  |  타입  | 필수 여부 | 기본값 | 설명            |
| :----------: | :----: | :-------: | :----: | :-------------- |
| categoryNum  |  Long  |     Y     |        | 카테고리 식별자 |
| categoryName | String |     Y     |        | 카테고리 이름   |

```json
{
    "categoryNum": 1,
    "categoryName": "나의 카테고리"
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명  |  타입  | 필수 여부 | 기본값 | 설명            |
| :----------: | :----: | :-------: | :----: | :-------------- |
| categoryNum  |  Long  |     Y     |        | 카테고리 식별자 |
| categoryName | String |     Y     |        | 카테고리 이름   |

```json
{
    "categoryNum": 1,
    "categoryName": "나의 카테고리"
}
```

<br/>

## 2-7. 카테고리 삭제

### URL: Delete /admin/category/delete/`<categoryNum>`

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명            |
| :---------: | :--: | :-------: | :----: | :-------------- |
| categoryNum | Long |     Y     |        | 카테고리 식별자 |

```json
{
    "categoryNum": 1
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명 |  타입  | 필수 여부 | 기본값 | 설명        |
| :---------: | :----: | :-------: | :----: | :---------- |
| category id | String |     Y     |        | 삭제 메세지 |

```json
{
    "category id": "1 삭제 완료",
}
```

<br/>

## 2-8. 퀴즈 생성

### URL: Post /quiz/create

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명  |  타입   | 필수 여부 | 기본값 | 설명                   |
| :----------: | :-----: | :-------: | :----: | :--------------------- |
|   quizNum    |  Long   |     Y     |        | 퀴즈 식별자            |
| categoryNum  |  Long   |     Y     |        | 퀴즈가 소속될 카테고리 |
|    userId    |  Long   |     Y     |        | 제작자                 |
|  quizScore   | Integer |     Y     |        | 퀴즈 점수              |
| quizContents | String  |     Y     |        | 문제 질문              |
|  quizAnswer  | String  |     Y     |        | 문제 정답              |
|   choice1    | String  |     Y     |        | 객관식 1번             |
|   choice2    | String  |     Y     |        | 객관식 2번             |
|   choice3    | String  |     Y     |        | 객관식 3번             |
|   choice4    | String  |     Y     |        | 객관식 4번             |
|   choice5    | String  |     Y     |        | 객관식 5번             |

```json
{
    "quizNum": 1,
    "categoryNum": 4,
    "userId": 15,
    "quizScore": 5,
    "quizContents": "Python에 대한 설명 중 틀린 것은?",
    "quizAnswer": "1. python은 컴파일 언어다.",
    "choice1" : "1. python은 컴파일 언어다.",
    "choice2": "2. python은 인터프리터 언어다.",
    "choice3": "3. python은 동적언어다.",
    "choice4": "4. dict의 내부 구현체는 해시 테이블이다.",
    "choice5": "5. python은 다중 상속을 지원하다."
}
```

<br/>

### Response

```
status : 201
```

### Response Body

|  응답 변수명   |  타입   | 필수 여부 | 기본값 | 설명           |
| :------------: | :-----: | :-------: | :----: | :------------- |
|    quizNum     |  Long   |     Y     |        | 퀴즈 식별자    |
|   quizDetail   | Object  |     Y     |        | 퀴즈 세부 정보 |
| categoryEntity | Object  |     Y     |        | 카테고리 정보  |
|     userId     |  Long   |     Y     |        | 제작자         |
|   quizScore    | Integer |     Y     |        | 퀴즈 점수      |
|  quizContents  | String  |     Y     |        | 문제 질문      |
|   quizAnswer   | String  |     Y     |        | 문제 정답      |
|    choice1     | String  |     Y     |        | 객관식 1번     |
|    choice2     | String  |     Y     |        | 객관식 2번     |
|    choice3     | String  |     Y     |        | 객관식 3번     |
|    choice4     | String  |     Y     |        | 객관식 4번     |
|    choice5     | String  |     Y     |        | 객관식 5번     |

```json
{
    "quizNum": 1,
    "quizDetail": {
        "quizNum": 1,
        "answerRate": 0.0,
        "trialCount": 0,
        "answerUserCount": 0
    },
    
    "categotyEntity": {
        "categoryNum": 4,
        "categoryName": "프로그래밍"
    },
    
    "userId": 15,
    "quizScore": 5,
    "quizContents": "Python에 대한 설명 중 틀린 것은?",
    "quizAnswer": "1. python은 컴파일 언어다.",
    "choice1" : "1. python은 컴파일 언어다."
    "choice2": "2. python은 인터프리터 언어다.",
    "choice3": "3. python은 동적언어다.",
    "choice4": "4. dict의 내부 구현체는 해시 테이블이다.",
    "choice5": "5. python은 다중 상속을 지원하다."
}
```

<br/>

## 2-9. 퀴즈 내용 변경

### URL: Post /quiz/update

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명  |  타입   | 필수 여부 | 기본값 | 설명                   |
| :----------: | :-----: | :-------: | :----: | :--------------------- |
|   quizNum    |  Long   |     Y     |        | 퀴즈 식별자            |
| categoryNum  |  Long   |     Y     |        | 퀴즈가 소속될 카테고리 |
|    userId    |  Long   |     Y     |        | 제작자                 |
|  quizScore   | Integer |     Y     |        | 퀴즈 점수              |
| quizContents | String  |     Y     |        | 문제 질문              |
|  quizAnswer  | String  |     Y     |        | 문제 정답              |
|   choice1    | String  |     Y     |        | 객관식 1번             |
|   choice2    | String  |     Y     |        | 객관식 2번             |
|   choice3    | String  |     Y     |        | 객관식 3번             |
|   choice4    | String  |     Y     |        | 객관식 4번             |
|   choice5    | String  |     Y     |        | 객관식 5번             |

```json
{
    "quizNum": 1,
    "categoryNum": 4,
    "userId": 15,
    "quizScore": 10,
    "quizContents": "Python에 대한 설명 중 틀린 것은?",
    "quizAnswer": "1. python은 컴파일 언어다.",
    "choice1" : "1. python은 컴파일 언어다.",
    "choice2": "2. python은 인터프리터 언어다.",
    "choice3": "3. python은 동적언어다.",
    "choice4": "4. dict의 내부 구현체는 해시 테이블이다.",
    "choice5": "5. python은 다중 상속을 지원하다."
}
```

<br/>

### Response

```
status : 200
```

### Response Body

|  응답 변수명   |  타입   | 필수 여부 | 기본값 | 설명           |
| :------------: | :-----: | :-------: | :----: | :------------- |
|    quizNum     |  Long   |     Y     |        | 퀴즈 식별자    |
|   quizDetail   | Object  |     Y     |        | 퀴즈 세부 정보 |
| categoryEntity | Object  |     Y     |        | 카테고리 정보  |
|     userId     |  Long   |     Y     |        | 제작자         |
|   quizScore    | Integer |     Y     |        | 퀴즈 점수      |
|  quizContents  | String  |     Y     |        | 문제 질문      |
|   quizAnswer   | String  |     Y     |        | 문제 정답      |
|    choice1     | String  |     Y     |        | 객관식 1번     |
|    choice2     | String  |     Y     |        | 객관식 2번     |
|    choice3     | String  |     Y     |        | 객관식 3번     |
|    choice4     | String  |     Y     |        | 객관식 4번     |
|    choice5     | String  |     Y     |        | 객관식 5번     |

```json
{
    "quizNum": 1,
    "quizDetail": {
        "quizNum": 1,
        "answerRate": 0.0,
        "trialCount": 0,
        "answerUserCount": 0
    },
    
    "categotyEntity": {
        "categoryNum": 4,
        "categoryName": "프로그래밍"
    },
    
    "userId": 15,
    "quizScore": 10,
    "quizContents": "Python에 대한 설명 중 틀린 것은?",
    "quizAnswer": "1. python은 컴파일 언어다.",
    "choice1" : "1. python은 컴파일 언어다."
    "choice2": "2. python은 인터프리터 언어다.",
    "choice3": "3. python은 동적언어다.",
    "choice4": "4. dict의 내부 구현체는 해시 테이블이다.",
    "choice5": "5. python은 다중 상속을 지원하다."
}
```

<br/>

## 2-10. 퀴즈 삭제

### URL: Delete /quiz/delete/`<quizNum>`

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명        |
| :---------: | :--: | :-------: | :----: | :---------- |
|   quizNum   | Long |     Y     |        | 퀴즈 식별자 |
|   userId    | Long |     Y     |        | 제작자      |

```json
{
    "quizNum": 1,
    "userId": 15    
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명 |  타입  | 필수 여부 | 기본값 | 설명        |
| :---------: | :----: | :-------: | :----: | :---------- |
|   quiz id   | String |     Y     |        | 삭제 메세지 |

```json
{
    "quiz id": "quiz id : 1 삭제 완료",
}
```

<br/>

## 2-11. 답안지 제출

### URL: Post /user/solution

### Header

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

### Request Body

| 요청 변수명 |  타입  | 필수 여부 | 기본값 | 설명               |
| :---------: | :----: | :-------: | :----: | :----------------- |
|   userId    |  Long  |     Y     |        | 문제를 푼 사용자   |
|   quizNum   |  Long  |     Y     |        | 사용자가 푼 문제   |
|  "answer"   | String |     Y     |        | 사용자가 제출한 답 |

```json
{
    "userId": 4,
    "quizNum": 1,
    "answer": "1. python은 컴파일 언어다."
}
```

<br/>

### Response

```
status : 200
```

### Response Body

| 응답 변수명 |  타입   | 필수 여부 | 기본값 | 설명             |
| :---------: | :-----: | :-------: | :----: | :--------------- |
|   quizNum   | String  |     Y     |        | 삭제 메세지      |
|   userId    |  Long   |     Y     |        | 문제를 푼 사용자 |
| solveScore  |  float  |     Y     |        | 점수             |
|  solveTime  | String  |     Y     |        | 채점 시간        |
|   solved    | boolean |     Y     |        | 정답여부         |

```json
{
    "quizNum": 1,
    "userId": 4,
    "solveScore": 10.0,
    "solveTime": "2022-01-08T06:12:14.137+00:00",
    "solved": true
}
```

<br/>