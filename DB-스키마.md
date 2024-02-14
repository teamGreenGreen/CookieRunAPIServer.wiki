# AccountDB
```mermaid
erDiagram
    ACCOUNT{
        bigint uid PK
        varchar account_name
        varchar password
        varchar salt_value
        DATETIME CreatedAt
    }
```

## ACCOUNT 테이블
하이브 계정 정보를 가지고 있는 테이블
```sql
CREATE TABLE ACCOUNT
(
    `uid`                  BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `account_name`         VARCHAR(50),
    `password`             VARCHAR(100),
    `salt_value`           VARCHAR(100),
    `created_at`           DATETIME
)
```

<br>

# GameDB
 ```mermaid
erDiagram
    USER_INFO {
        bigint info_id PK
        bigint uid
        varchar user_name
        int level
        int exp
        int money
        int max_score
        bit(8) acquired_cookie_id
    }
    FREIND_REQUEST {
        bigint request_id
        varchar(27) from_user_name
        varchar(27) to_user_name
    }
    FREIND_RELATIONSHIP {
        bigint relationship_id
        varchar(27) from_user_name
        varchar(27) to_user_name
    }
```

## USER_INFO 테이블
게임에서 생성된 계정 정보들을 가지고 있는 테이블
```sql
CREATE TABLE USER_INFO 
(
    `info_id`              BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `uid`                  BIGINT,
    `user_name`            VARCHAR(27),
    `level`                INT,
    `money`                INT,
    `max_score`            INT,
    `acquired_cookie_id`   BIT(8),
)
```

## FRIEND_RELATIONSHIP 테이블
친구 관계 테이블
```sql
CREATE TABLE FRIEND_RELATIONSHIP 
(
    `relationship_id`      BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `from_user_name`       VARCHAR(27),
    `to_user_name`         VARCHAR(27)
)
```

## FRIEND_REQUEST 테이블
친구 요청 테이블
```sql
CREATE TABLE FRIEND_RELATIONSHIP 
(
    `request_id`           BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `from_user_name`       VARCHAR(27),
    `to_user_name`         VARCHAR(27)
)
```