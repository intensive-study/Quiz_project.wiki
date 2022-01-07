# 1. API 기본정보
## 1-1. User Service
### 1-1-(1). Admin 관리자 권한
| 메서드| 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/admin/users`  |  json  |  가입한 전체 회원의 모든 정보 호출 |
|  GET  |  `/admin/users/<username>`  |  json  |  user_info의 테이블의 username값에 해당하는 데이터 호출 |
|  GET  |  `/admin/category`  |  json  |  category테이블의 categoryNum, categoryName값에 해당하는 데이터 호출 |
|  POST |  `/admin/category/create`  |  json  |  카테고리 추가  |
|  PUT |  `/admin/category/update`  |  json  |  카테고리명 수정  |
|  DELETE |  `/admin/category/delete/<categoryNum>`  |  json  |  categoryNum에 해당되는 카테고리 삭제  |
### 1-1-(2). User 회원 권한
| 메서드| 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  POST  |  `/signup`  |  json  |  username, password, nickname을 활용하여 회원가입 |
|  GET  |  `/users/me`  |  json  |  로그인한 회원(본인)의 username과 권한(admin/user)에 해당하는 데이터 호출 |
|  GET  |  `/users/ranking`  |  json  |  totalScore를 내림차순으로 정렬한 회원들의 username,totalScore에 해당하는 데이터 호출 |

## 1-2. Quiz Service
| 메서드 | 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/quiz/`  |  json  |  문제 전체 조회  |
|  GET  |  `/quiz/category`  |  json  |  카테고리 전체 조회  |
|  GET  |  `/quiz/<quizNum>`  |  json  |  문제 개별 조회  |
|  POST |  `/quiz/create`  |  json  |  문제 생성  |
|  PUT |  `/quiz/update`  |  json  |  문제 내용 수정  |
|  DELETE |  `/quiz/delete/<quizNum>`  |  json  |  quizNum에 해당되는 문제 삭제  |
|  POST |  `/quiz/user/solutuin`  |  json  |  문제 풀이 서비스  |
<br/>

# 2. 요청변수
## 2-1. 카테고리 추가
### URL: POST /quiz/category/create
### Header
| 항목 | 값 | 설명| 
|:--: |:--: |:--: |
| Content-Type | application/json | JSON 형식 사용 |

### Request Body
| 요청 변수명 | 타입 | 필수 여부	 | 기본값 | 설명 | 
|:--:   |:--:    |:--:    |:--:   |:-- |
|  categoryName |  String |  Y  |    |  카테고리 이름 |
```json
{
    "categoryName": "새 카테고리"
}
```
### Response Body
```json
{
    "categoryNum": 1,
    "categoryName": "새 카테고리"
}
```

