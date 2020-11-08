TypeORM 기준으로 작성됐습니다.


## Soft Remove

### 장점
- 데이터가 삭제 되지 않음

### 단점
- 데이터베이스 Insert 일어나고 SELECT 쿼리가 한 번 나감
- 