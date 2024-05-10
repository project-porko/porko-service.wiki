```sql
CREATE TABLE member (
  id BIGINT AUTO_INCREMENT NOT NULL,
   member_id VARCHAR(20) NOT NULL,
   password VARCHAR(20) NOT NULL,
   name VARCHAR(10) NOT NULL,
   email VARCHAR(40) NOT NULL,
   gender VARCHAR(255) NULL,
   is_promotion_agree BIT(1) NOT NULL,
   CONSTRAINT pk_member PRIMARY KEY (id)
);

ALTER TABLE member ADD CONSTRAINT UK_MEMBER_ID UNIQUE (``);
```