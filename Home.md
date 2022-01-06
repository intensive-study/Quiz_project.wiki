# 1. API 기본정보
## 1-1. User-service
| 메서드| 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/users`  |  json  |  추가 예정 |
|  GET  |  `/tableName/<id>`  |  json  |  tableName의 테이블의 id값에 해당하는 데이터 호출 |
|  POST  |  `/signup`  |  json  |  username, password, nickname을 활용하여 회원가입 |
|  POST   |  `/login`  |  json  |  username, password를 통하여 로그인 |
|  DELETE  |  `/tableName/<id>`  |  json  |   tableName의 테이블 내 id 값 삭제 |
## 1-2. VIEW 정보
| 메서드 | 요청 URL | 출력 포맷 | 설명 |
|:--:   |:--    |:--:    |:--   |
|  GET  |  `/tableName/`  |  json  |  tableName의  테이블의 뷰정보 전체 호출  |
|  GET  |  `/tableName/<id>`  |  json  |  tableName의 테이블에 id값에 해당하는 데이터 호출  |

# 2. 요청변수
## 2-1. Standard ID 정보 추가, 수정
| 요청 변수명 | 타입 | 필수 여부	 | 기본값 | 설명|
|:--:   |:--:    |:--:    |:--:   |:-- |
|  cst_id  |  String |  Y  |    |  고객 아이디, Demand Plan의 부모 데이터  |
|  prod_id |  String |  Y  |    |  제품 정보, Demand Plan의 부모 데이터  |
|  lot_id |  String |  Y  |    |  재공품 아이디, EQP Plan의 부모 데이터  |
|  eqp_id |  String |  Y  |    |  설비명 ,  EQP Plan의 부모 데이터 |
|  step_id |  String |  Y  |    |  공정 스텝 정보,  std_eqp의 부모 데이터 |
|  create_t |  Datetime|  N  |  datetime.now(최초 입력시)  |  데이터 입력 시간  |
|  update_t |  Datetime|  N  |  datetime.now(수정 입력시)  |  데이터 수정 시간  |

###추가, 수정 방식( json 형식으로 넘겨줌)
```json
{
   "id": "새로운 id값"
}
```

###Standard ID 스키마
```python
class StdSchema(ma.Schema):
    class Meta:
        fields = ('id', 'create_t', 'update_t')
```

## 2-2. Demand Plan 수정하기
| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명|
|:--:   |:--:    |:--:    |:--:   |:-- |
|  id  |  String |  Y  |    |  요청정보 아이디  |
|  prod_id |  String |  Y  |    |  제품 아이디, std_prod 참조 |
|  cst_id |  String |  Y  |    |  고객 아이디, std_cst 참조  |
|  due_d |  Datetime |  Y  |  'Not Determined'  |  마감 기한  |
|  qty |  Integer |  Y  |  'Not Determined'  |  요청 갯수  |


###Demand Plan 스키마
```python
class PlanDMSchema(ma.Schema):
    class Meta:
        fields = ('id', 'prod_id','cst_id', 'due_d', 'qty')
```

## 2-3. EQP Plan 수정하기
| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명|
|:--:   |:--:    |:--:    |:--:   |:-- |
|  lot_id| String |  Y  |    |  재공품 아이디, std_lot 참조 |
|  state_id|  String |  Y  |    |  기기 상태  |
|  start_t|  Datetime |  Y  |  'Not Determined'  |  state 시작 시간 |
|  end_t|  Datetime |  Y  |  'Not Determined'  |  state 종료 시간  |
|  prod_id|  String |  Y  |   |  제품 아이디, std_prod 참조  |
|  lot_size|  Integer |  Y  |   |  한 번에 처리되는 양, ist_lot 참조  |
|  line_eqp_id|  Integer |  Y  |    |  line과 eqp 정보를 함께 가지는 아이디  |
|  line_id|  String |  Y  |    |  라인 정보, std_line 참조  |
|  eqp_id|  String |  Y  |    |  설비 정보, std_eqp 참조  |



###EQP Plan 스키마
```python
class PlanEQPSchema(ma.Schema):
   class Meta:
      fields = ('lot_id', 'state_id', 'start_t', 'end_t', 'prod_id', 'lot_size', 'line_eqp_id')
```

## 2-4. View result 정보 조회하기
| 요청 변수명 | 타입 | 필수 여부 | 기본값 | 설명|
|:--:   |:--:    |:--:    |:--:   |:-- |
|  line_eqp_id|  Integer |  Y  |    |  line과 eqp 정보를 함께 가지는 아이디 |
|  line_id|  String |  Y  |    |  라인 정보, std_line 참조 |
|  eqp_id|  String |  Y  |    |  설비 정보, std_eqp 참조 |
|  t_day|  Datetime|  Y  |   | 해당 날짜 |
|  setup|  Float|  N  |  '-'  | 설비 준비 시간 비율  |
|  busy|  Float|  N  |  '-'  | 해당 제품 작업 시간 비율 |
|  idle|  Float|  N  |  '-'  | 작업 대기 시간 비율 |
|  pm |  Float|  N  |  0  | 설비 유지보수 시간 비율 |
|  down|  Float|  N  |  0  |  사용 불가 시간 비율 |

```python
class ResEQPSchema(ma.Schema):
    class Meta:
        fields = ('line_eqp_id', 't_day', 'setup','busy','idle','pm','down')
```

