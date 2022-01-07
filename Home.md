# 1. API 기본정보
## 1-1. User Service
| 메서드| 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/users`  |  json  |  추가 예정 |
|  GET  |  `/tableName/<id>`  |  json  |  tableName의 테이블의 id값에 해당하는 데이터 호출 |
|  POST  |  `/signup`  |  json  |  username, password, nickname을 활용하여 회원가입 |
|  POST   |  `/login`  |  json  |  username, password를 통하여 로그인 |
|  DELETE  |  `/tableName/<id>`  |  json  |   tableName의 테이블 내 id 값 삭제 |

## 1-2. Quiz 부분
| 메서드 | 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/quiz/`  |  json  |  문제 전체 조회  |
|  GET  |  `/quiz/<quizNum>`  |  json  |  문제 개별 조회  |
|  GET  |  `/quiz/category`  |  json  |  카테고리 전체 조회  |
|  POST |  `/quiz/category/create`  |  json  |  카테고리 추가  |
|  PUT |  `/quiz/category/update`  |  json  |  카테고리명 수정  |
|  DELETE |  `/quiz/category/delete/<categoryNum>`  |  json  |  categoryNum에 해당되는 카테고리 삭제  |
|  POST |  `/quiz/create`  |  json  |  문제 추가  |
|  PUT |  `/quiz/update`  |  json  |  문제 내용 수정  |
|  DELETE |  `/quiz/delete/<quizNum>`  |  json  |  quizNum에 해당되는 문제 삭제  |
|  POST |  `/quiz/user/solutuin`  |  json  |  문제 풀이 서비스  |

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

