
![porko-erd](https://github.com/project-porko/porko-service/assets/14158670/d466b33a-09e4-4d48-b137-2de8d8938c9a)



---

![image](https://github.com/project-porko/porko-service/assets/141790867/fdefd693-44ba-4a35-a009-510fd2fcd50d)




# 회원 : MEMBER

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|회원 번호|bigint|NOT NULL|
|UK|user_id|user id|varchar|NOT NULL|
||password|비밀번호|varchar|NOT NULL|
||name|이름|varchar|NOT NULL|
||email|이메일|varchar|NOT NULL|
||phone_number|휴대폰번호|varchar|NOT NULL|
||gender|성별|bit|NOT NULL|

# 친구 : FRIEND

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|친구 테이블 번호||NOT NULL|
|FK|member_id|요청 회원 ID||NOT NULL|
|FK|friend_member_id|친구 목록 ID||NOT NULL|

# 주소 : ADDRESS

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|주소 번호||NOT NULL|
||roadname|도로명주소||NOT NULL|
||detail|상세주소||NOT NULL|

---

# 입출금 내역 : HISTORY

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|입출금 내역 번호|bigint|NOT NULL|
|FK|member_id|회원 번호|bigint|NOT NULL|
||cost|지출 금액|bigdecimal|NOT NULL|
||place|결제처|varchar|NOT NULL|
||used_at|결제 일시|timestamp|NOT NULL|
||regret|후회 여부|boolean|NOT NULL|
||type|수입/지출 타입|varchar|NOT NULL|
||pay_type|결제 수단|varchar|NOT NULL|
||memo|메모|varchar|NULLABLE|
|FK|category_id|소비 카테고리 번호|bigint|NOT NULL|

- type
    - “수입”, “지출”

# 소비 카테고리 : SPENDING_CATEGORY

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|카테고리 번호|bigint|NOT NULL|
||name|카테고리명|varchar|NOT NULL|

- 수입/이체 카테고리 추가 시 변경 예정

# 목표 예산: BUDGET

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|지출 목표 번호|bigint|NOT NULL|
|FK|member_id|회원 번호|bigint|NOT NULL|
||goal_cost|목표 예산|bigdecimal|NOT NULL|
||year|목표 년도|bigint|NOT NULL|
||month|목표 달|bigint|NOT NULL|

---

# 반응 : REACTION

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|반응 번호|bigint|NOT NULL|
||member_id|회원 번호|varchar|NOT NULL|
||created_at|누른 날짜|timestamp|NOT NULL|
||id (이름 뭘로..)|스티커&이모티콘 id|bigint|NOT NULL|

# 스티커&이모티콘 : REACTION_RESOURCE

|key|컬럼|컬럼 설명|타입|Null 여부|
|---|---|---|---|---|
|PK|id|번호|bigint|NOT NULL|
|UK|name|이름|varchar|NOT NULL|
||type|타입|char|NOT NULL|

- type
    - S : sticker
    - E : emoticon






















