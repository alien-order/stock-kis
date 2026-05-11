# stock-kis

alien-core 생태계의 한국투자증권(KIS) 자동매매 서비스.

## 개요

멀티테넌트 구조로, 관리자는 전체 데이터 수집 및 사용자 통계를 관리하고
일반 사용자는 자신의 KIS API 키로 개인 설정에 따라 자동매매를 실행한다.

## 아키텍처

```
alien-core (인증/게이트웨이)
└── stock-kis
    ├── 관리자
    │   ├── 실시간 데이터 수집 설정
    │   ├── 전체 사용자 통계
    │   └── 사용자별 수익 현황
    └── 일반 사용자
        ├── KIS API 키 등록 (암호화 저장)
        ├── 매매 전략 설정
        └── 내 수익 / 거래내역 조회
```

## 인증 흐름

alien-core에서 로그인 후 발급된 JWT를 stock-kis API 호출 시 헤더에 포함.
stock-kis는 JWT를 디코딩해 `user_id`와 `role`을 확인한다.

```
사용자 → alien-core 로그인 → JWT 발급
       → stock-kis API 요청 (Authorization: Bearer <token>)
       → stock-kis JWT 검증 → user_id + role 추출
```

## 데이터 수집 vs 매매 실행

- **데이터 수집기**: 관리자가 설정, 공용 KIS 키로 시세 데이터 수집 → DB/Redis 저장
- **매매 실행기**: 각 사용자의 KIS 키로 개인 주문 실행

```
[데이터 수집기] → 시세 데이터 → DB / Redis (공용)
[매매 실행기]  → user_A 키로 user_A 주문
               → user_B 키로 user_B 주문
```

## DB 스키마 (예정)

| 테이블 | 설명 |
|---|---|
| `users` | alien-core user_id 참조 |
| `user_kis_credentials` | AES-256 암호화된 KIS 키 |
| `user_settings` | 매매 전략 설정 (종목, 금액, 조건 등) |
| `trades` | 사용자별 거래 내역 |
| `portfolio_snapshots` | 일별 수익 스냅샷 |
| `market_data` | 공용 시세 데이터 |

## 기술 스택

- **Runtime**: Python 3.12
- **API**: FastAPI (REST)
- **DB**: PostgreSQL (`stock_kis` DB, `alien` 유저)
- **Cache / Queue**: Redis
- **KIS**: 실거래 / 모의투자 분리 (환경변수로 전환)
- **인프라**: Docker / docker-compose

## 구현 순서 (예정)

1. alien-core 사용자 등록 및 연동
2. FastAPI 기본 구조 + JWT 검증
3. DB 스키마 및 SQLAlchemy 모델
4. KIS API 연동 모듈 (인증 토큰, 시세, 주문)
5. 데이터 수집기 (스케줄러)
6. 매매 실행기 (사용자별)
7. 관리자 통계 API
