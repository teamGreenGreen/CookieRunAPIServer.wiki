# AccountDB
```mermaid
erDiagram
    ACCOUNT{
        bigint user_id PK
        varchar email UK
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
    `user_id`              BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `email`                VARCHAR(50)	       UNIQUE,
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
        bigint uid PK
        bigint user_id
        varchar user_name UK
        int level
        int exp
        int money
        int max_score
        int acquired_cookie_id
        int diamond
    }
    FREIND_RELATIONSHIP {
        bigint relationship_id
        varchar(27) from_user_name
        varchar(27) to_user_name
    }
    FREIND_REQUEST {
        bigint request_id
        varchar(27) from_user_name
        varchar(27) to_user_name
    }
    MAILBOX {
        int mailbox_id PK
        bigint uid
        varchar sender
        text content
        varchar reward_type
        int count
        tinyint(1) is_read
        datetime expired_at
        datetime created_at
    }
    ATTENDANCE_INFO {
        bigint attendance_id PK
        bigint uid
        int attendance_count
        date attendance_date
    }
```

## USER_INFO 테이블
게임에서 생성된 계정 정보들을 가지고 있는 테이블
```sql
CREATE TABLE USER_INFO 
(
    `uid`                  BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `user_id`              BIGINT,
    `user_name`            VARCHAR(27)         UNIQUE,
    `level`                INT,
    `exp`                  INT,
    `money`                INT,
    `max_score`            INT,
    `acquired_cookie_id`   INT,
    `diamond`              INT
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
CREATE TABLE FRIEND_REQUEST
(
    `request_id`           BIGINT              AUTO_INCREMENT PRIMARY KEY,
    `from_user_name`       VARCHAR(27),
    `to_user_name`         VARCHAR(27)
)
```

## MAILBOX 테이블
유저의 메일함 정보를 가지고 있는 테이블

```sql
CREATE TABLE MAILBOX
(
    'mailbox_id'            INT                 AUTO_INCREMENT PRIMARY KEY,
    'uid'                   BIGINT,
    'sender'                VARCHAR,
    'content'               TEXT,
    'reward_type'           VARCHAR,
    'count'                 INT,
    'is_read'               TINYINT(1),
    'expired_at'            DATETIME,
    'created_at'            DATETIME
)
```

## ATTENDANCE_INFO 테이블
유저의 출석 정보를 가지고 있는 테이블   

```sql
CREATE TABLE `GameDB`.`ATTENDANCE_INFO`
(
  `attendance_id`            BIGINT              AUTO_INCREMENT PRIMARY KEY,
  `uid`                      BIGINT              NOT NULL,
  `attendance_count`         INT                 NOT NULL,
  `attendance_date`          DATE                NOT NULL
)
```