# porko database table DDL
> - DBMS : MySQL 8.0
> - Dialect : MySQL8Dialect
> - 추출 library : JPA Buddy

```sql
CREATE TABLE member (
    id BIGINT AUTO_INCREMENT NOT NULL,
    member_id VARCHAR(20) NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(10) NOT NULL,
    email VARCHAR(40) NOT NULL,
    phone_number VARCHAR(11) NOT NULL,
    road_name VARCHAR(255) NOT NULL,
    detail VARCHAR(30) NOT NULL,
    gender ENUM ('MALE','FEMALE') NOT NULL,
    created_at datetime(6) NOT NULL,
    updated_at datetime(6) NOT NULL,
    CONSTRAINT pk_member PRIMARY KEY (id)
) engine=InnoDB;

ALTER TABLE member 
    ADD CONSTRAINT UK_MEMBER_ID UNIQUE (member_id);

ALTER TABLE member 
    ADD CONSTRAINT UK_MEMBER_EMAIL UNIQUE (email);
```