# 보스 메소 기록장 (웹 + 자동 업데이트 Android APK)

메이플스토리 캐릭터별(닉네임 기준) 주간 보스 결정석·드롭 분배금 수익을 기록하고, 전체 합산까지 한 번에 관리하는 개인용 앱입니다.

## 바로 사용하기

- **웹사이트 (PC / 모바일)**: `https://ppns12.github.io/maple-boss-ledger/`
- **안드로이드 APK 내려받기**: 이 저장소의 **Releases → latest → `maple-boss-ledger.apk`**

## 자동 업데이트 방식

- 이 APK는 배포된 웹사이트(`https://ppns12.github.io/maple-boss-ledger/`)를 실시간으로 불러오는 구조입니다.
- 기능 추가, 버그 수정, 결정석 가격표 업데이트가 있을 때 **APK를 다시 깔 필요 없이 앱을 열면 자동으로 최신 버전이 반영**됩니다.

## 보안

- **넥슨 오픈 API 키**와 **클라우드 동기화(Supabase) 설정**은 이 저장소에 저장하지 않고, 사용자의 기기 브라우저(`localStorage`)에만 보관됩니다.
