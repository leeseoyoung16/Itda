# 🗺️ 잇다 · Itda

**참여형 미션 지도로 지역 상권을 살리는 리뷰 플랫폼**

사장님이 기간과 선착순 보상 수량을 정해 리뷰 미션을 열면, 미션이 지도에 표시됩니다. 리뷰어는 가게를 방문해 리뷰를 남기고, 사장님이 리뷰를 승인하면 바우처를 받습니다. 쌓인 리뷰는 Gemini가 장단점을 담아 한 줄로 요약해 지도에 함께 보여줍니다.

| 역할 | 팀 | 기간 | 결과 |
| --- | --- | --- | --- |
| 백엔드 개발 | 백엔드 · 프론트엔드 협업 ([FE 저장소](https://github.com/JunHyeong1109/Simba-front)) | 2025.08 | 서버 배포 (현재 종료) |

[기획 배경](#-기획-배경) · [시연](#-시연) · [주요 기능](#-주요-기능) · [서비스 구조](#-서비스-구조) · [기술 스택](#-기술-스택) · [설계와 개선 사례](#-설계와-개선-사례) · [API 명세](#-api-명세)

<br>

## 🎯 기획 배경

**문제**　동네 가게는 홍보 채널이 부족하고 손님의 재방문을 이끌어 내기 어렵습니다. 기존 리뷰 플랫폼은 후기를 모으는 데서 그치고, 리뷰에 대한 보상이나 지도 기반 탐색, 사장님이 직접 여는 홍보 기능은 부족합니다.

**해결**　리뷰 작성에 **직접적인 보상**을 연결하고, 미션을 **지도 위에서 탐색**하게 해 자발적인 리뷰와 방문이 이어지도록 했습니다.

| 서비스 | 주요 기능 | 한계 |
| --- | --- | --- |
| 네이버 플레이스 | 사용자 리뷰, 매장 노출 | 리뷰에 대한 보상 없음 |
| 당근마켓 | 지역 커뮤니티, 상점 노출 | 상점 후기 기능이 약함 |
| 캐시워크 | 미션 수행 후 포인트 지급 | 지역 상권과 연계가 부족함 |
| 맛집·뷰티 체험단 | 미션형 리뷰 작성 | 특정 분야에 한정, 일회성 |

➡ **잇다는** 업종에 상관없이 모든 지역 가게가 쓸 수 있고, 사장님이 보상 수량과 기간을 직접 정하며, AI 요약으로 다른 가게 탐방까지 이어지게 합니다.

**타깃**　적은 비용으로 리뷰와 손님을 늘리고 싶은 **동네 사장님**, 가볍게 참여하고 혜택을 받으며 새로운 가게를 찾고 싶은 **지역 주민·직장인**

<br>

## 🎬 시연

[![잇다 시연 영상 재생](https://i.ytimg.com/vi/OWefESpjllQ/hqdefault.jpg)](https://youtu.be/OWefESpjllQ?t=48)

[▶ 기능 시연 바로 보기 (0:48~)](https://youtu.be/OWefESpjllQ?t=48)　·　[▶ 처음부터 보기](https://youtu.be/OWefESpjllQ)

<br>

## ✨ 주요 기능

| 사용자 | 기능 |
| --- | --- |
| 사장님 | 매장 등록 (사업자 번호 · 주소 · 위도/경도 · 카테고리) |
| 사장님 | 리뷰 미션 생성 (설명 · 보상 내용 · 선착순 수량 · 기간 · 포스터 이미지) |
| 사장님 | 리뷰 승인 · 거절 → 승인 시 바우처 자동 발급 |
| 리뷰어 | 지도에서 진행 중인 미션과 매장 확인 (진행 중이면서 보상이 남은 미션만 노출) |
| 리뷰어 | 미션 참여 리뷰 작성 (별점 · 내용 · 사진) |
| 리뷰어 | 받은 바우처 상태별 조회 · 사용 (발급 후 7일간 유효) |
| 공통 | **AI 리뷰 요약** — 매장의 최신 리뷰 500개를 Gemini가 장단점 한 줄로 정리 |
| 관리자 | 부적절한 리뷰 · 바우처 삭제 |

<br>

## 🏗 서비스 구조

### 미션 흐름

```mermaid
flowchart TD
    A["사장님: 미션 생성 (선착순 보상 N개)"] --> B["리뷰어: 리뷰 작성 (보상 재고 -1)"]
    B --> C{"사장님 검토"}
    C -->|승인| D["바우처 발급 (7일 유효)"]
    C -->|거절| E["보상 재고 +1"]
    D --> F["사용 / 만료"]
```

### ERD

```mermaid
erDiagram
    USER ||--o{ STORE : "소유"
    STORE ||--o{ MISSION : "진행"
    MISSION ||--o{ REVIEW : "참여"
    USER ||--o{ REVIEW : "작성"
    REVIEW ||--o| VOUCHER : "승인 시 발급"

    USER {
        Long id PK
        String username
        String email
        String role "USER, OWNER, ADMIN"
    }
    STORE {
        Long id PK
        String name
        String business_number
        String address
        Decimal latitude
        Decimal longitude
        String category "RESTAURANT, CAFE, ETC"
    }
    MISSION {
        Long id PK
        String title
        String reward_content
        int reward_total_count
        int reward_remaining_count
        String img_url
        DateTime start_at
        DateTime end_at
    }
    REVIEW {
        Long id PK
        int rating
        String content
        String img_url
        String status "PENDING, APPROVED, REJECTED"
    }
    VOUCHER {
        Long id PK
        String v_status "ISSUED, USED, EXPIRED"
        DateTime issued_at
        DateTime expire_at
        DateTime used_at
    }
```

<br>

## 🛠 기술 스택

| 분류 | 기술 | 쓰인 곳 |
| --- | --- | --- |
| Backend | Java 17 · Spring Boot 3.5 · Spring Data JPA | 전체 |
| 인증 | Spring Security · 세션 | 로그인, 역할별(USER · OWNER · ADMIN) 권한 |
| Data | MySQL | 매장, 미션, 리뷰, 바우처 |
| AI | Google Gemini API (gemini-2.5-flash) | 리뷰 한 줄 요약 |
| Frontend | React | 화면 (빌드 결과를 Spring Boot에서 함께 서빙) |
| 문서 | Swagger(springdoc) | API 문서 |

<br>

## 💡 설계와 개선 사례

### 1. 보상이 1개 남았을 때 두 사람이 동시에 리뷰를 쓰면?

**문제**　보상은 선착순입니다. 두 요청이 동시에 남은 수량 1을 읽으면 둘 다 차감에 성공해, 준비한 보상보다 많은 바우처가 나갈 수 있습니다.

**해결**　리뷰를 작성할 때 미션을 **비관적 쓰기 락**으로 조회한 뒤 남은 수량을 확인하고 차감합니다. 뒤따른 요청은 앞선 차감이 끝난 수량을 읽기 때문에, 수량이 0이면 참여할 수 없습니다.

**재고 복구**　사장님이 리뷰를 거절하거나, 승인된 리뷰가 삭제되어 바우처가 회수되면 수량을 되돌립니다. 이미 사용된 바우처가 있는 리뷰는 삭제할 수 없게 막았습니다.

### 2. 미션 상태와 바우처 만료는 언제 바뀔까?

**해결**　미션 상태(예정 · 진행 중 · 종료)를 컬럼으로 저장하지 않고, 조회 시점에 시작·종료 시각과 비교해 계산합니다. 바우처는 조회할 때 만료 시각이 지난 것을 한 번에 만료 처리합니다.

**효과**　스케줄러 없이도 상태가 실제 시간과 어긋나지 않습니다.

### 3. AI 요약이 리뷰에 없는 내용을 지어내지 않으려면?

**해결**
- 프롬프트에 “리뷰에 명시된 내용만 사용하고, 장점과 단점을 모두 포함”하도록 조건을 넣었습니다.
- temperature를 0.2로 낮춰 표현이 크게 흔들리지 않게 했습니다.
- 입력은 최신 리뷰 500개, 최대 8,000자로 제한했습니다.
- 요약에 실패하면 오류 대신 안내 문구를 돌려줍니다.

### 4. 프론트 연동 QA에서 나온 문제를 배포 전에 고치기

프론트엔드와 연동한 뒤 화면을 함께 점검하며 문제를 정리했고, 백엔드에서 고칠 부분은 배포 전에 반영했습니다.

| QA에서 나온 문제 | 백엔드 수정 |
| --- | --- |
| 지도에서 미션 포스터 이미지가 나오지 않음 | 미션에 이미지 경로(`img_url`)를 저장하고 응답에 포함 |
| 마커를 눌러도 매장 정보가 보이지 않음 | 미션 응답에 매장 이름 · 주소 추가 |
| DB에 있는 시간이 화면에 `null`로 표시됨 | 날짜·시간 형식을 ISO로 통일 |
| 바우처의 보상 내용이 “바우처”로 고정되어 보임 | 바우처 응답에 미션의 보상 내용과 매장 정보 포함 |

<br>

## 📡 API 명세

모든 API는 `/itda` 프리픽스를 사용합니다.

### 🔐 사용자 인증

| 메서드 | URI | 설명 | 권한 |
| --- | --- | --- | --- |
| POST | `/itda/auth/register` | 회원 가입 | ALL |
| POST | `/itda/auth/login` | 로그인 | ALL |
| POST | `/itda/auth/logout` | 로그아웃 | USER |

### 🏪 매장(Store)

| 메서드 | URI | 설명 | 권한 |
| --- | --- | --- | --- |
| POST | `/itda/stores` | 매장 등록 | USER |
| DELETE | `/itda/stores/{storeId}` | 매장 삭제 | USER(본인), ADMIN |
| GET | `/itda/stores?category={category}` | 카테고리별 매장 조회 (`RESTAURANT`, `CAFE`, `ETC`) | ALL |
| GET | `/itda/stores` | 매장 목록 조회 | ALL |
| GET | `/itda/stores/{storeId}` | 매장 단건 조회 | ALL |
| GET | `/itda/stores/{storeId}/summary` | 매장별 리뷰 한 줄 요약 (최신 500개 기준) | ALL |

### 🎯 미션(Mission)

| 메서드 | URI | 설명 | 권한 |
| --- | --- | --- | --- |
| POST | `/itda/missions` | 미션 생성 | OWNER |
| PATCH | `/itda/missions/{missionId}` | 미션 수정 (미션명, 설명, 종료 시각) | OWNER(본인) |
| DELETE | `/itda/missions/{missionId}` | 미션 삭제 | OWNER(본인) |
| GET | `/itda/missions/{missionId}` | 미션 단건 조회 | ALL |
| GET | `/itda/missions/joinable` | 현재 참여 가능한 미션 조회 | ALL |
| GET | `/itda/missions?storeId={storeId}` | 매장별 미션 조회 | ALL |
| GET | `/itda/missions?status={status}` | 상태별 조회 (`SCHEDULED`, `ONGOING`, `ENDED`) | ALL |

### ✉️ 리뷰(Review)

| 메서드 | URI | 설명 | 권한 |
| --- | --- | --- | --- |
| POST | `/itda/missions/{missionId}/reviews` | 리뷰 작성 (별점 · 내용 · 이미지) | USER |
| PATCH | `/itda/reviews/{reviewId}` | 리뷰 수정 (`PENDING`일 때만) | USER(본인) |
| DELETE | `/itda/reviews/{reviewId}` | 리뷰 삭제 | USER(본인), ADMIN |
| PATCH | `/itda/reviews/{reviewId}/status={status}` | 리뷰 승인 · 거절 (`APPROVED` / `REJECTED`) | OWNER(본인), ADMIN |
| GET | `/itda/reviews/{reviewId}` | 리뷰 단건 조회 | ALL |
| GET | `/itda/reviews?userId={userId}` | 사용자별 리뷰 조회 | ALL |
| GET | `/itda/reviews?storeId={storeId}` | 매장별 리뷰 조회 | ALL |

### 🎟️ 바우처(Voucher)

| 메서드 | URI | 설명 | 권한 |
| --- | --- | --- | --- |
| GET | `/itda/me/vouchers?filter={filter}` | 내 바우처 조회 (`ISSUED`(기본), `USED`, `EXPIRED`) | USER(본인) |
| GET | `/itda/me/vouchers/{voucherId}` | 내 바우처 단건 조회 | USER(본인) |
| PATCH | `/itda/me/vouchers/{voucherId}/use` | 바우처 사용 처리 | USER(본인) |
| DELETE | `/itda/vouchers/{voucherId}` | 바우처 삭제 (운영용) | ADMIN |
