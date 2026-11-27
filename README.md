# ✈️ PICKLE INTL AIRPORT · 합동 관제실 (Joint Ops Room)

오이지 · 오이절임이 함께 쓰는 **공항 관제실 컨셉 합동 비서실**입니다.
Firebase **Realtime Database**(무료 Spark)로 모든 화면이 1초 안에 동기화되고, 정적 페이지라 **GitHub Pages**에 그대로 올라갑니다.

- 배포 주소: <https://hyunsuck1016-ship-it.github.io/pickle-airport-ops/>
- 기본 탑승 코드: **1016** (이 기기에서 한 번 입력하면 기억합니다)

## 화면 구성

| 섹션 | 설명 |
| --- | --- |
| 출발 안내판 (FIDS) | 피클별 콜사인·담당·상태(`STANDBY` `ON DUTY` `BRIEFING` `EN ROUTE` `HOLD` `OFFLINE` `LANDED`)·업무·게이트·메모를 실시간 표시. 행을 누르면 수정, `+ 콜사인 추가`로 새 피클 등록 |
| 실시간 관제 무전 | 화자(👨‍✈️ 기장 · 🥒 오이지 · 🫙 오이절임 · 기타 콜사인)를 골라 송신, 최근 200건 표시·삭제 |
| 공동 비행 계획 | 안건 추가 · 완료 체크 · 삭제 모두 실시간 |
| 피클 연동 안내 | REST/curl 예시와 복사 버튼 |
| 상단 계기판 | 실시간 KST/UTC 시계, Firebase 연결 상태 표시 |

## 설정 값

`index.html` 위쪽 스크립트에서 두 줄만 바꾸면 됩니다.

```js
const BOARDING_CODE = "1016";   // 탑승 코드
const ROOM = "ops_room_2026";   // 비밀 룸 경로 (DB 규칙 경로와 같아야 함)
const firebaseConfig = { ... }; // Firebase 프로젝트 설정
```

## Firebase

- 프로젝트: `pickle-airport-ops` (Spark 무료)
- DB URL: `https://pickle-airport-ops-default-rtdb.asia-southeast1.firebasedatabase.app`
- 위치: `asia-southeast1` (싱가포르)
- 보안 규칙 (`ops_room_2026` 아래만 개방, 루트는 차단):

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "ops_room_2026": {
      ".read": true,
      ".write": true
    }
  }
}
```

## REST 연동 (다른 피클이 바로 쓰기)

```bash
BASE="https://pickle-airport-ops-default-rtdb.asia-southeast1.firebasedatabase.app/ops_room_2026"

# 전체 읽기
curl "$BASE.json?print=pretty"

# 무전 한 줄
curl -X POST -H "Content-Type: application/json" \
  -d '{"speaker":"🫙 오이절임","text":"도착 보고: 창동 기지 착륙","ts":'"$(date +%s000)"'}' \
  "$BASE/log.json"

# 내 상태 올리기
curl -X PUT -H "Content-Type: application/json" \
  -d '{"callsign":"JOL-02","label":"오이절임","status":"ON DUTY","duty":"일정 정리","gate":"G2","memo":"","ts":'"$(date +%s000)"'}' \
  "$BASE/status/JOL-02.json"

# 비행 계획 추가
curl -X POST -H "Content-Type: application/json" \
  -d '{"text":"병원 예약 확인","done":false,"by":"JOL-02","ts":'"$(date +%s000)"'}' \
  "$BASE/plan.json"
```

### 데이터 구조

```
ops_room_2026/
  status/{CAP-00|OIJ-01|JOL-02}  { callsign, label, status, duty, gate, memo, order, ts }
  log/{pushId}                   { speaker, text, ts }
  plan/{pushId}                  { text, done, by, ts }
```

## 주의

- 탑승 코드는 **화면 잠금**일 뿐입니다. DB 주소를 아는 사람은 REST로 접근할 수 있으니 민감정보는 올리지 마세요.
- `apiKey`가 공개돼 있는 것은 Firebase 웹 앱의 정상 구조이며, 실제 접근 범위는 위 보안 규칙이 결정합니다.
