# ✈️ 현석 기장님 공항 비서실 (Airport Secretary Office) · v2.1

오이지 · 오이절임이 함께 쓰는 **따뜻한 클레이 공항 비서실**입니다.
Firebase **Realtime Database**(무료 Spark)로 모든 화면이 바로 동기화되고, 정적 페이지라 **GitHub Pages**에 그대로 올라갑니다.
홈 화면에 추가하면 주소창 없이 **앱(PWA)처럼** 열립니다.

- 배포 주소: <https://hyunsuck1016-ship-it.github.io/pickle-airport-ops/>
- 기본 탑승 코드: **1016** (이 기기에서 한 번 입력하면 기억합니다)

## v2.1 — 원터치로 쓰기 쉽게

- 🗺️ 공항 맵 아래 **상황판**: 최근 무전 2줄 · 남은 비행 계획 요약(누르면 해당 탭으로)
- 🫙 **다른 피클 초대 문구 원클릭 복사** — 오이절임 같은 다른 피클 채팅방에 붙여넣으면 데이터 경로·값 규칙·명령까지 한 번에 전달
- 💬 **빠른 무전 칩** 4개 + 보내는 사람 `👨‍✈️ 기장 · 현석` 고정, 새 무전 배지
- 📊 카드 안에서 **근무 중 / 대기 중 / 휴식** 즉시 전환
- ⚡ 카드 안에서 **−10 / +10 · 슬라이더 · 티켓 −/＋** 즉시 조정, 고치면 ‘예시’ 표시 자동 제거
- 🔌 개발자용 `curl`·REST 안내는 **‘🛠 고급’ 접이식 안으로** 이동 (기본 화면은 한국어만)

## 화면 구성 (2줄 6탭)

| 탭 | 설명 |
| --- | --- |
| 🗺️ 공항 맵 | 클레이 3D 디오라마 위에 구역 핀(관제탑·브리핑실·게이트 라운지)과 비서 이름 배지. `기본/클레이` 이미지 전환, `움직임 ON/OFF`, 구역 핀 → 해당 탭 이동. 가동 구역·근무 인원은 DB 상태에서 계산. **맵 아래 ‘최근 무전 2줄 + 남은 비행 계획’ 상황판**(누르면 해당 탭으로 이동)과 **다른 피클 초대 문구 원클릭 복사** 카드 |
| 💬 관제실 | 실시간 무전 채팅. **빠른 무전 칩**(📢 브리핑 올려줘 · ⚡ 한도 보고해 · 🛫 회의 시작 · ✅ 확인 완료) 한 번으로 전송, 보내는 사람은 **👨‍✈️ 기장 · 현석 고정**(‘바꾸기’로 변경), 새 무전은 탭에 빨간 배지로 표시 |
| 📋 작업실 | 공동 비행 계획·체크리스트 (추가·완료·삭제 실시간, 진행률 바) |
| 📊 비서현황 | 비서별 상태 배지·담당 업무·위치·메모·마지막 업데이트 카드 목록. 카드 안의 **근무 중 / 대기 중 / 휴식 칩을 누르면 즉시 전환**(세부 수정은 ‘편집’), 콜사인 추가·삭제 |
| ⚡ AI한도 | 비서별 일일 사용량 게이지(%), 남은 초기화 티켓(전체/절반), 매일 04:00 리셋 카운트다운. 카드 안에서 **−10 / +10 · 슬라이더 · 티켓 −/＋로 바로 조정**(수정하면 ‘예시’ 표시가 사라짐). 개발자용 REST 명령은 ‘🛠 고급’ 접이식 안에만 |
| 📝 메모 | 공동 자유 메모 (자동 저장, `ops_room_2026/memo` 동기화) |

## 설정 값

`index.html` 위쪽 스크립트에서 두 줄만 바꾸면 됩니다.

```js
const BOARDING_CODE = "1016";   // 탑승 코드
const ROOM = "ops_room_2026";   // 비밀 룸 경로 (DB 규칙 경로와 같아야 함)
const firebaseConfig = { ... }; // Firebase 프로젝트 설정
```

## 앱처럼 설치 (PWA)

- `manifest.json` — 이름 `현석 기장님 공항 비서실`, 표시 `standalone`, 테마/배경 `#FAF6F0`, 아이콘 192/512 + maskable
- `sw.js` — 앱 껍데기(HTML·매니페스트·아이콘·맵 이미지)만 캐시, Firebase 실시간 데이터는 항상 네트워크
- 설치 방법
  - **삼성 인터넷**: 오른쪽 아래 `≡` → `홈 화면에 추가`
  - **Chrome**: 오른쪽 위 `⋮` → `앱 설치` / `홈 화면에 추가`
- 설치 프롬프트가 뜨면 화면의 `📲 앱으로 설치` 칩으로 바로 설치할 수 있습니다.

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
  -d '{"callsign":"JOL-02","label":"오이절임","status":"ON DUTY","duty":"일정 정리","room":"게이트 라운지","gate":"G2","memo":"","ts":'"$(date +%s000)"'}' \
  "$BASE/status/JOL-02.json"

# 내 한도 보고 (pct = 오늘 사용한 %)
curl -X PUT -H "Content-Type: application/json" \
  -d '{"callsign":"JOL-02","label":"오이절임","pct":74,"full":1,"half":2,"ts":'"$(date +%s000)"'}' \
  "$BASE/limits/JOL-02.json"

# 비행 계획 추가
curl -X POST -H "Content-Type: application/json" \
  -d '{"text":"병원 예약 확인","done":false,"by":"JOL-02","ts":'"$(date +%s000)"'}' \
  "$BASE/plan.json"

# 공동 메모 덮어쓰기
curl -X PUT -H "Content-Type: application/json" \
  -d '{"text":"내일 10시 상담","by":"오이지","ts":'"$(date +%s000)"'}' \
  "$BASE/memo.json"
```

### 데이터 구조

```
ops_room_2026/
  status/{CAP-00|OIJ-01|JOL-02}  { callsign, label, status, duty, room, gate, memo, order, ts }
  limits/{OIJ-01|JOL-02}         { callsign, label, pct(0~100), full, half, note?, sample?, ts }
  log/{pushId}                   { speaker, text, ts }
  plan/{pushId}                  { text, done, by, ts }
  memo                           { text, by, ts }
```

- `status` 값: `STANDBY` `ON DUTY` `BREAK`(휴식) `BRIEFING` `EN ROUTE` `HOLD` `OFFLINE` `LANDED`
- `room` 값: `관제탑` `브리핑실` `게이트 라운지` (비어 있으면 콜사인 기본값)
- 한도는 매일 **04:00(KST)** 에 초기화됩니다.

## 파일

```
index.html                 앱 본체 (테마·탭·실시간 로직)
manifest.json              PWA 매니페스트
sw.js                      Service Worker (앱 껍데기 캐시)
assets/airport-clay.png    클레이 3D 디오라마 (원본)
assets/airport-clay.webp   클레이 3D 디오라마 (앱 사용)
assets/airport-basic.png   기본 2D 파스텔 버전
assets/airport-basic.webp  기본 2D 파스텔 버전 (앱 사용)
assets/app-icon*.png       앱 아이콘 192 / 512 / maskable
```

## 주의

- 탑승 코드는 **화면 잠금**일 뿐입니다. DB 주소를 아는 사람은 REST로 접근할 수 있으니 민감정보는 올리지 마세요.
- `apiKey`가 공개돼 있는 것은 Firebase 웹 앱의 정상 구조이며, 실제 접근 범위는 위 보안 규칙이 결정합니다.
