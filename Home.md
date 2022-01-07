# 1. API 기본정보
## 1-1. User Service
| 메서드| 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/admin/users`  |  json  |  [admin]가입한 전체 회원의 모든 정보 호출 |
|  GET  |  `/admin/users/<username>`  |  json  |  [admin]username에 해당하는 회원 권한 조회 |
|  PUT  |  `/admin/activate/<username>`  |  json  |  [admin]pathvariable로 전달된 유저 활성화 |
|  PUT  |  `/admin/deactivate/<username>`  |  json  |  [admin]pathvariable로 전달된 유저 비활성화 |
|  POST  |  `/signup`  |  json  |  username, password, nickname을 활용하여 회원가입 |
|  GET  |  `/users/me`  |  json  |  로그인한 회원(본인)의 정보 조회 |
|  GET  |  `/users/ranking`  |  json  |  전체 회원들의 점수 랭킹 조회 |

## 1-2. Quiz Service
| 메서드 | 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/admin/category`  |  json  |  [admin]전체 카테고리 조회 |
|  POST |  `/admin/category/create`  |  json  |  [admin]카테고리 추가  |
|  PUT |  `/admin/category/update`  |  json  |  [admin]카테고리명 수정  |
|  DELETE |  `/admin/category/delete/<categoryNum>`  |  json  |  [admin]categoryNum에 해당되는 카테고리 삭제  |
|  GET  |  `/quiz/`  |  json  |  문제 전체 조회  |
|  GET  |  `/quiz/category`  |  json  |  전체 카테고리 조회  |
|  GET  |  `/quiz/category/<categoryNum>`  |  json  |  카테고리 별 문제 조회  |
|  GET  |  `/quiz/<quizNum>`  |  json  |  개별 문제 조회  |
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

