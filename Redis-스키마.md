Redis Key 컨벤션입니다.   

### 유저 정보 테이블 ( Redis )
<hr>

```mermaid
erDiagram
    "user_info:session_id:{session_id}"{
        string UserInfo(JSON)
    }
```  
기존에 Hash로 저장하였으나, String 자료구조로 수정됐다.   
String으로 UserInfo 인스턴스 값을 저장하기 위해서 Json 형태로 저장한다.   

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

### 현재 착용 쿠키 테이블 ( Redis )
<hr>

```mermaid
erDiagram
    "now_cookie_id:uid:{uid}"{
        string now_cookie_id
    }
```  

### 랭킹 테이블 ( Redis )
<hr>

```mermaid
erDiagram
    "rank ( zset )" {
        Member user_name
        Score max_score
    }
```   