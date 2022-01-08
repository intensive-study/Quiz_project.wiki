# 1. API 기본정보

## 1-1. User Service

| 메서드 | 요청 URL                       | 출력 포맷 | 설명                                             |
| :----: | :----------------------------- | :-------: | :----------------------------------------------- |
|  GET   | `/admin/users`                 |   json    | [admin]가입한 전체 회원의 모든 정보 호출         |
|  GET   | `/admin/users/<username>`      |   json    | [admin]username에 해당하는 회원 정보 조회        |
|  PUT   | `/admin/activate/<username>`   |   json    | [admin]pathvariable로 전달된 유저 활성화         |
|  PUT   | `/admin/deactivate/<username>` |   json    | [admin]pathvariable로 전달된 유저 비활성화       |
|  POST  | `/signup`                      |   json    | username, password, nickname을 활용하여 회원가입 |
|  POST  | `/login`                       |   json    | username, password, nickname을 활용하여 로그인 |
|  GET   | `/users/me`                    |   json    | 로그인한 회원(본인)의 정보 조회                  |
|  POST  | `/users/me`                    |   json    | 로그인한 회원(본인)의 정보(username, password, nickname, activated) 수정|
|  GET   | `/users/ranking`               |   json    | 전체 회원들의 점수 랭킹 조회                     |

## 1-2. Quiz Service

| 메서드 | 요청 URL                               | 출력 포맷 | 설명                                        |
| :----: | :------------------------------------- | :-------: | :------------------------------------------ |
|  GET   | `/admin/category`                      |   json    | [admin]전체 카테고리 조회                   |
|  POST  | `/admin/category`                      |   json    | [admin]카테고리 추가                        |
|  PUT   | `/admin/category`                      |   json    | [admin]카테고리명 수정                      |
| DELETE | `/admin/category/<categoryNum>`        |   json    | [admin]categoryNum에 해당되는 카테고리 삭제 |
|  GET   | `/quiz/`                               |   json    | 문제 전체 조회                              |
|  GET   | `/quiz/category`                       |   json    | 전체 카테고리 조회                          |
|  GET   | `/quiz/category/<categoryNum>`         |   json    | 카테고리 별 문제 조회                       |
|  GET   | `/quiz/<quizNum>`                      |   json    | 개별 문제 조회                              |
|  POST  | `/quiz`                                |   json    | 문제 생성                                   |
|  PUT   | `/quiz`                                |   json    | 문제 내용 수정                              |
| DELETE | `/quiz/<quizNum>`                      |   json    | quizNum에 해당되는 문제 삭제                |
|  POST  | `/quiz/user/solution`                  |   json    | 문제 풀이 서비스                            |

<br/>

# 2. 요청변수

Request body가 필요한 API의 내용을 기록했습니다.

### 공통 Header (회원가입/로그인 제외)

|     항목      |        값        |      설명      |
| :-----------: | :--------------: | :------------: |
| Content-Type  | application/json | JSON 형식 사용 |
| Authorization |       JWT        |      JWT       |

<br/>

## 2-1. 회원가입

### URL: POST /signup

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
status : 201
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

## 2-3. 회원 정보 수정

### URL: PUT /users/me

### Request Body

| 요청 변수명 | 타입    | 필수 여부 | 기본값 | 설명            |
| ----------- | ------- | --------- | ------ | --------------- |
| username    | String  | Y         |        | 사용자 이름     |
| password    | String  | Y         |        | 사용자 비밀번호 |
| nickname    | String  | Y         |        | 사용자 별명     |
| activated   | boolean | Y         |  true      | 계정 활성 여부  |

```
{
    "username": "새 사용자이름",
    "password" : "새 비밀번호",
    "nickname" : "새 별명",
    "activated" : true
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


```json
{
    "username": "나의 이름",
    "password": "암호화된 나의 비밀번호",
	"nickname": "나의 별명",
    "activated": true,
}
```

<br/>

## 2-4. 계정 활성화(관리자 권한)

### URL: PUT /admin/activate/{username}

### Request Body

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
### Response
```
status : 201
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
    "activated": false,
    "totalScore": 0.0,
    "authorityDtoSet": [
        {
            "authorityName": "ROLE_USER"
        }
    ]
}
```

<br/>

## 2-5. 계정 비활성화(관리자 권한)

### URL: PUT /admin/deactivate/{username}

### Request Body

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
    "activated": false,
    "totalScore": 0.0,
    "authorityDtoSet": [
        {
            "authorityName": "ROLE_USER"
        }
    ]
}
```

### Response

```
status : 201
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


## 2-6. 카테고리 추가

### URL: POST /quiz/category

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

| 응답 변수명  |  타입  | 기본값 | 설명            |
| :----------: | :----: | :----: | :-------------- |
| categoryNum  |  Long  |        | 카테고리 식별자 |
| categoryName | String |        | 카테고리 이름   |


```json
{
    "categoryNum": 1,
    "categoryName": "새 카테고리"
}
```

### 오류 처리 1

동일한 카테고리 이름을 추가하는 경우, “NAME-DUPLICATED-ERR-406”의 NOT_ACCEPTABLE 상태를 반환한다.

```json
{
    "status": "NOT_ACCEPTABLE",
    "code": "NAME-DUPLICATED-ERR-406",
    "message": "동일한 이름이 존재합니다."
}
```

<br/>

## 2-7. 카테고리 변경

### URL: PUT /quiz/category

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
status : 201
```

### Response Body

| 응답 변수명  |  타입  | 기본값 | 설명            |
| :----------: | :----: | :----: | :-------------- |
| categoryNum  |  Long  |        | 카테고리 식별자 |
| categoryName | String |        | 카테고리 이름   |

```json
{
    "categoryNum": 1,
    "categoryName": "나의 카테고리"
}
```

### 오류 처리 1

categoryNum에 해당하는 값이 없을 때, 공통 오류 처리 3에 따라 “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

### 오류 처리 2

변경하려는 카테고리 이름이 이미 있거나 request body에서 매개 변수 값이 올바르지 않은 경우, 공통 오류 처리 2에 따라 "NOT-ACCEPTABLE-QUERY-ERR-406”의 NOT_ACCEPTABLE 상태를 반환한다.

<br/>

## 2-8. 카테고리 삭제

### URL: Delete /admin/category/`<categoryNum>`

<br/>

### Response

```
status : 200
```

### Response Body

```json
"category id : 1{#categoryNum} 삭제 완료"
```
### 오류 처리 1

categoryNum에 해당하는 값이 없을 때, 공통 오류 처리 3에 따라 “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

### 오류 처리 2

변경하려는 카테고리 이름이 이미 있는 경우, 공통 오류 처리 2에 따라 "NOT-ACCEPTABLE-QUERY-ERR-406”의 NOT_ACCEPTABLE 상태를 반환한다.

<br/>

## 2-9. 퀴즈 생성

### URL: Post /quiz

### Request Body

| 요청 변수명  |  타입   | 필수 여부 | 기본값 | 설명                   |
| :----------: | :-----: | :-------: | :----: | :--------------------- |
| categoryNum  |  Long   |     Y     |        | 퀴즈가 소속될 카테고리 |
|    userId    |  Long   |     Y     |        | 제작자                 |
|  quizScore   | Integer |     Y     |        | 퀴즈 점수              |
| quizContents | String  |     Y     |        | 문제 질문              |
|  quizAnswer  | String  |     Y     |        | 문제 정답              |
|   choice1    | String  |     N     |        | 객관식 1번             |
|   choice2    | String  |     N     |        | 객관식 2번             |
|   choice3    | String  |     N     |        | 객관식 3번             |
|   choice4    | String  |     N     |        | 객관식 4번             |
|   choice5    | String  |     N     |        | 객관식 5번             |

```json
{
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

|  응답 변수명   |  타입   |  기본값 | 설명           |
| :------------: | :-----: |  :----: | :------------- |
|    quizNum     |  Long   |         | 퀴즈 식별자    |
|   quizDetail    | Object  |        | 퀴즈 세부 정보    |
|   answerRate    | float   |  0.0   | 퀴즈 정답률       |
|   trialCount    | Integer |   0    | 퀴즈 풀이 시도 수 |
| answerUserCount | Integer |   0    | 퀴즈 정답 수      |
| categoryEntity  | Object  |        | 카테고리 정보     |
|   categoryNum   |  Long   |        | 카테고리 식별자   |
|  categoryName   | String  |        | 카테고리 이름     |
|     userId     |  Long   |         | 제작자         |
|   quizScore    | Integer |         | 퀴즈 점수      |
|  quizContents  | String  |         | 문제 질문      |
|   quizAnswer   | String  |         | 문제 정답      |
|    choice1     | String  |         | 객관식 1번     |
|    choice2     | String  |         | 객관식 2번     |
|    choice3     | String  |         | 객관식 3번     |
|    choice4     | String  |         | 객관식 4번     |
|    choice5     | String  |         | 객관식 5번     |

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
### 오류 처리 1

Method Request body에 필수로 지정된 매개 변수가 없는 경우 “BAD_REQUEST_ARGUMENT-400”의  BAD_REQUEST 상태를 반환한다.

### 오류 처리 2

주어진 categoryNum 또는 userId에 해당되는 값이 없는 경우, 공통 오류 처리 3에 따라 “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

<br/>

## 2-10. 퀴즈 내용 변경

### URL: Put /quiz

### Request Body

| 요청 변수명  |  타입   | 필수 여부 | 기본값 | 설명                   |
| :----------: | :-----: | :-------: | :----: | :--------------------- |
|   quizNum    |  Long   |     Y     |        | 퀴즈 식별자            |
| categoryNum  |  Long   |     Y     |        | 퀴즈가 소속될 카테고리 |
|    userId    |  Long   |     Y     |        | 제작자                 |
|  quizScore   | Integer |     Y     |        | 퀴즈 점수              |
| quizContents | String  |     Y     |        | 문제 질문              |
|  quizAnswer  | String  |     Y     |        | 문제 정답              |
|   choice1    | String  |     N     |        | 객관식 1번             |
|   choice2    | String  |     N     |        | 객관식 2번             |
|   choice3    | String  |     N     |        | 객관식 3번             |
|   choice4    | String  |     N     |        | 객관식 4번             |
|   choice5    | String  |     N     |        | 객관식 5번             |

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
status : 201
```

### Response Body

|  응답 변수명    |  타입   | 기본값 | 설명           |
| :------------:  | :-----: | :----: | :------------- |
|    quizNum      |  Long   |        | 퀴즈 식별자    |
|   quizDetail    | Object  |        | 퀴즈 세부 정보    |
|   answerRate    | float   |  0.0   | 퀴즈 정답률       |
|   trialCount    | Integer |   0    | 퀴즈 풀이 시도 수 |
| answerUserCount | Integer |   0    | 퀴즈 정답 수      |
| categoryEntity  | Object  |        | 카테고리 정보     |
|   categoryNum   |  Long   |        | 카테고리 식별자   |
|  categoryName   | String  |        | 카테고리 이름     |
|     userId      |  Long   |        | 제작자         |
|   quizScore     | Integer |        | 퀴즈 점수      |
|  quizContents   | String  |        | 문제 질문      |
|   quizAnswer    | String  |        | 문제 정답      |
|    choice1      | String  |        | 객관식 1번     |
|    choice2      | String  |        | 객관식 2번     |
|    choice3      | String  |        | 객관식 3번     |
|    choice4      | String  |        | 객관식 4번     |
|    choice5      | String  |        | 객관식 5번     |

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
### 오류 처리 1

Method Request body에 필수로 지정된 매개 변수가 없는 경우 “BAD_REQUEST_ARGUMENT-400”의  BAD_REQUEST 상태를 반환한다.

### 오류 처리 2

주어진 categoryNum 또는 userId에 해당되는 값이 없는 경우, 공통 오류 처리 3에 따라 “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

### 오류 처리 3

퀴즈 작성자가 아닌 사용자가 수정하는 경우, 공통 오류 처리 4에 따라 “NON-AUTHORITATIVE-ERR-203”의 NON_AUTHORITATIVE_INFORMATION 상태를 반환한다.

<br/>

## 2-11. 퀴즈 삭제

### URL: Delete /quiz/`<quizNum>`

### Request Body

| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명           |
| :---------: | :--: | :-------: | :----: | :----------    |
|   userId    | Long |     Y     |        |  작성자 아이디 |

```
{
    "userId":"15"
}
 
```

<br/>

### Response

```
status : 200
```

### Response Body

```json
"quiz id : 1{#quizNum} 삭제 완료"
```
### 오류 처리 1

주어진 quizNum에 해당되는 값이 없는 경우, 공통 오류 처리 3에 따라 “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

### 오류 처리 2

퀴즈 작성자가 아닌 사용자가 수정하는 경우, 공통 오류 처리 4에 따라 “NON-AUTHORITATIVE-ERR-203”의 NON_AUTHORITATIVE_INFORMATION 상태를 반환한다.

<br/>

## 2-11. 답안지 제출

### URL: Post quiz/user/solution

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

| 응답 변수명 |  타입   | 기본값 | 설명             |
| :---------: | :-----: | :----: | :--------------- |
|   quizNum   | String  |        | 문제 번호        |
|   userId    |  Long   |        | 문제를 푼 사용자 |
| solveScore  |  float  |        | 점수             |
|  solveTime  | String  |        | 채점 시간        |
|   solved    | boolean |        | 정답여부         |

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

# 3. 공통 오류
### 공통 오류 처리 1

Method Request body에 필수로 지정된 매개 변수가 없는 경우 “BAD_REQUEST_ARGUMENT-400”의  BAD_REQUEST 상태를 반환한다.

```json
{
    "status": "BAD_REQUEST",
    "code": "BAD_REQUEST_ARGUMENT-400",
    "message": "메소드 호출 시 전달 값이 올바르지 않습니다."
}
```

### 공통 오류 처리 2

정상적이지 않은 전달 값을 가지거나 SQL을 수행할 수 없는 경우 “NOT-ACCEPTABLE-QUERY-ERR-406”의  NOT_ACCEPTABLE 상태를 반환한다.

```json
{
    "status": "NOT_ACCEPTABLE",
    "code": "NOT-ACCEPTABLE-QUERY-ERR-406",
    "message": "해당 명령을 수행할 수 없습니다. (SOL 수행 실패)"
}
```

### 공통 오류 처리 3

주어진 ID에 해당하는 값이 없을 때, “ID-NOT-EXIST-ERR-404”의 NOT_FOUND 상태를 반환한다.

```json
{
    "status": "NOT_FOUND",
    "code": "ID-NOT-EXIST-ERR-404",
    "message": "해당 ID를 가진 데이터가 없습니다."
}
```

### 공통 오류 처리 4

퀴즈 작성자가 아닌 사용자가 수정 또는 삭제하는 경우, “NON-AUTHORITATIVE-ERR-203”의 NON_AUTHORITATIVE_INFORMATION 상태를 반환한다.

```json
{
    "status": "NON_AUTHORITATIVE_INFORMATION",
    "code": "NON-AUTHORITATIVE-ERR-203",
    "message": "수정 / 삭제 권한이 없습니다."
}
```