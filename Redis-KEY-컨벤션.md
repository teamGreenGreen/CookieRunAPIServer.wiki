Redis Key 컨벤션입니다.   

### 유저 정보 테이블 ( Redis )
<hr>

```mermaid
erDiagram
    "user_info:uid:{uid}"{
        hash session_id
        hash user_name
        hash level
        hash exp
        hash money
        hash diamond
        hash max_score
        hash acquired_cookie_id
    }
```  

### 출석부 테이블 ( Redis )
<hr>   

```mermaid
erDiagram
    "attendance_date_info:start"{
        string attendance_date
    }
```   

### 친구 관계 테이블 ( Redis )
<hr>

```mermaid
erDiagram
    "friend_relationship:from_user_name"{
        set to_user_name
    }
```  