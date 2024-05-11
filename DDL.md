### DBMS : MySQL 8.0
### Dialect : MySQL8Dialect

```sql
CREATE TABLE member (
    id BIGINT AUTO_INCREMENT NOT NULL,
    member_id VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(10) NOT NULL,
    email VARCHAR(40) NOT NULL,
    road_name VARCHAR(255) NOT NULL,
    detail VARCHAR(30) NOT NULL,
    gender ENUM ('MALE','FEMALE') NOT NULL,
    is_promotion_agree BIT(1) NOT NULL,
    created_at datetime(6) NOT NULL,
    CONSTRAINT pk_member PRIMARY KEY (id)
) engine=InnoDB;

alter table member 
   add constraint UK_MEMBER_ID unique (member_id);
```