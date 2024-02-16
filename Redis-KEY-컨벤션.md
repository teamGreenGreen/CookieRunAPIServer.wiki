Redis Key 컨벤션입니다.   

### 출석부 테이블 ( Redis )
<hr>   

```mermaid
erDiagram
    "attendance_date_info:start"{
        string attendance_date
    }
```   

### 친구 테이블 ( Redis )
<hr>

```mermaid
erDiagram
    "friend_relationship:from_user_name"{
        string to_user_name
    }
```  