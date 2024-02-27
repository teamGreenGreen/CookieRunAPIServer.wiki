각 요청에 따른 Sequence Flow 입니다.   
```mermaid
sequenceDiagram
    actor A as client
    participant B as 인증 서버
    participant C as APIGameServer
    participant D as AccountDB
    participant E as GameDB
    participant F as Redis

    %% 로그인
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 로그인, 토큰 발급
    A->>B: 로그인 요청
    B->>D: 사용자 계정 인증
    D--)B: HIVE 토큰
    B--)A: HIVE 토큰
    end

    %% 인증 요청
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 인증 요청
    A->>C: 인증 토큰 전송
    C--)B: HIVE 토큰 인증 요청
    B->>C: HIVE 토큰 인증 결과
    C->>F: Access 토큰 인증 요청
    F--)C: Access 토큰 인증 결과 반환
    C->>E: 유저 정보 요청
    E--)C: 유저 정보
    C--)A: 유저 정보
    end

    %% 친구 신청 요청
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 친구 신청 요청
    A->>C: 친구 신청 요청<br>나의 user_name과 친구로 요청할 유저의 user_name 전달
    C->>E: 자신의 name인지 확인
    C--)A: 자신의 name인 경우 거절 응답
    C->>E: 친구로 요청할 유저가 존재하는지 확인
    C--)A: 없는 유저인 경우 거절 응답
    C->>E: 이미 친구인지 확인
    C--)A: 이미 친구인 경우 거절 응답
    C->>E: 동일한 신청이 이미 있는지 확인
    C--)A: 동일한 신청 존재 시 거절 응답
    C->>E: 최대 친구 수 넘지 않는지 확인
    C--)A: 최대 친구 수 초과 시 거절 응답
    C->>E: 역방향 신청이 있는지 확인
    C->>E: 신청이 있는 경우 상대방의 최대 친구 수 확인
    C--)A: 상대방의 최대 친구 초과 시 거절 응답
    C->>E: 친구 테이블에 등록
    C->>E: 자신의 현재 친구 수 + 1
    C->>E: 상대방의 현재 친구 수 + 1
    E->>F: 자신의 현재 친구 수 + 1
    E->>F: 상대방의 현재 친구 수 + 1
    C--)A: 친구 등록 완료 응답
    C->>E: 친구 신청 테이블에 등록
    C--)A: 친구 신청 요청 완료 응답
    end

    %% 친구 신청 목록 조회
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 친구 신청 목록 <br>조회
    A->>C: 친구 신청 목록 조회 요청<br>나의 user_name 전달
    C->>E: to_user_name가 내 user_name인 항목 조회
    C--)A: 친구 신청 목록 응답
    end

    %% 친구 목록 조회
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 친구 목록 조회
    A->>C: 친구 목록 조회 요청<br>나의 user_name 전달
    C->>E: from_user_name가 내 user_name인 항목 조회
    C--)A: 친구 목록 응답
    end

    %% 친구 신청 수락 요청
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 친구 신청 수락 <br>요청
    A->>C: 친구 신청 수락 요청<br>해당 신청의 from_user_name과 to_user_name 전달
    C->>E: 자신의 최대 친구 수 확인
    C--)A: 최대 친구 초과 시 거절 응답
    C->>E: 상대방의 최대 친구 수 확인
    C--)A: 상대방의 최대 친구 초과 시 거절 응답
    C->>E: A->B / B->A 항목 둘 다 친구 테이블에 등록
    E->>F: A->B / B->A 항목 둘 다 친구 테이블에 등록
    C->>E: 테이블에서 해당 신청 삭제
    C->>E: 자신의 현재 친구 수 + 1
    C->>E: 상대방의 현재 친구 수 + 1
    E->>F: 자신의 현재 친구 수 + 1
    E->>F: 상대방의 현재 친구 수 + 1
    C--)A: 친구 신청 수락 요청 완료 응답
    end

    %% 친구 신청 거절 요청
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 친구 신청 거절 <br>요청
    A->>C: 친구 신청 거절 요청<br>해당 신청의 from_user_name과 to_user_name 전달
    C->>E: 테이블에서 해당 신청 삭제
    C--)A: 친구 신청 거절 요청 완료 응답
    end

    %% 친구 삭제 요청
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 친구 삭제 요청
    A->>C: 친구 삭제 요청<br> 나의 user_name과 삭제할 친구의 user_name 전달
    C->>E: A->B / B->A 항목 둘 다 친구 테이블에서 삭제
    E->>F: A->B / B->A 항목 둘 다 친구 테이블에서 삭제
    C->>E: 자신의 현재 친구 수 - 1
    C->>E: 상대방의 현재 친구 수 - 1
    E->>F: 자신의 현재 친구 수 - 1
    E->>F: 상대방의 현재 친구 수 - 1
    C--)A: 친구 삭제 요청 완료 응답
    end

    %% 게임 결과
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 게임 결과
    A->>C: [POST] game-server/GameResult
    C->>F: 유저 정보 요청
    F--)A: [에러코드:3005] 유저 정보 반환 실패
    F--)C: 유저 정보 반환
    C--)A: [에러코드:3000] 속도 조작한 경우
    C--)A: [에러코드:3001] 재화, 점수 조작한 경우
    C--)A: [에러코드:3002] 경험치, 레벨, 최고 점수 계산에 실패한 경우
    C->>E: 유저 정보 업데이트
    C--)A: [에러코드:3004] 유저 정보 업데이트에 실패한 경우
    C--)A: [에러코드:3003] 레벨 업 보상 지급에 실패한 경우
    C->>F: 유저 정보 업데이트
    C--)A: [에러코드:3006] 유저 정보 업데이트에 실패한 경우
    C--)A: 새로운 레벨, 재화, 경험치 반환
    end

    %% 전체 랭킹 조회
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 전체 랭킹 조회
    A->>C: 전체 랭킹 조회<br>POST 요청: 조회하는 page_index 전달
    C->>F: 페이지에 해당하는 랭킹 검색<br>page_index*15+1 ~ (page_index+1)*15  범위 조회
    F--)C: 해당 범위의 정보 반환<br>해당 랭킹 정보(nick_name과 score) 반환
    C--)A: 랭킹 정보 반환<br>반환된 정보로 UI 동적 생성
    end

    %% 내 랭킹 조회
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 내 랭킹 조회
    A->>C: 내 랭킹 조회<br>GET 요청
    C->>F: 특정 유저 랭킹 조회<br>조회할 member (nick_name) 전달
    F--)C: 특정 유저의 ZRank 반환<br>ZRank 함수로 해당 멤버의 등 수 반환
    C--)A: 내 랭킹 정보 반환<br>반환된 정보로 UI 동적 생성
    end

    %% 최고 점수 업데이트
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 최고 점수<br>업데이트
    A->>C: 게임 종료<br>POST 요청
    C->>F: 최고 점수 업데이트<br>달성한 member(nick_name)의 score값 변경
    C--)A: 내 최고 점수 변경<br>클라이언트에 기록된 최고 점수 업데이트
    end

    %% 출석부
    rect rgb(51, 51, 51)
    A-->F: 
    note left of A: 출석부
    A->>C: 로그인 시 로비 입장하며 1회 출석 요청<br>GET 요청
    C->>F: 유저 최근 출석 날짜 조회<br>user_info의 attendance_date 조회
    F--)C: 해당 정보 반환<br>오늘 날짜와 비교하여 출석 가능여부 검토
    C->>F: 출석 정보 업데이트<br>attendance_date, attendance_count, 보상으로 인한 재화 업데이트
    C--)A: 출석 보상 지급<br>attendance_count에 따른 보상 지급
    end
```

<details>
<summary>전체 Sequenc Flow</summary>
<div markdown="1">
<img src = "https://github.com/teamGreenGreen/CookieRunAPIServer/assets/116438020/8314be24-7877-4f1a-91cf-9b0aaa9dcaa3">   
</div>
</details>
<details>
<summary>랭킹 및 출석 Sequenc Flow</summary>
<div markdown="1">
<img src = "https://github.com/teamGreenGreen/CookieRunAPIServer/assets/116438020/10e08e28-97cb-4f91-94f6-862ab4c9fe45e">   
</div>
</details>
<details>
<summary>친구 시스템 Sequenc Flow</summary>
<div markdown="1">
<img src = "https://github.com/teamGreenGreen/CookieRunAPIServer/assets/116438020/ba7f3376-474f-4e2a-83b0-1ca441ecbb33">   
</div>
</details>
<details>
<summary>게임 결과 Sequenc Flow</summary>
<div markdown="1">
<img src = "https://github.com/teamGreenGreen/CookieRunAPIServer/assets/116438020/e7ed511b-4b5d-4ca6-be5c-50373420f503">   
</div>
</details>
<details>
<summary>로그인 및 인증 Sequenc Flow</summary>
<div markdown="1">
<img src = "https://github.com/teamGreenGreen/CookieRunAPIServer/assets/116438020/b6175ecd-34b9-4286-b767-34aa56804ff9">   
</div>
</details>