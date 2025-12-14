# Tier 모니터링 대시보드 요구사항 작성 요청서

> **Version**: 1.0.0
> **Created**: 2025-12-14
> **Purpose**: UI/UX 기획을 위한 시스템 정보 및 요구사항 정의
> **Target**: Commerce SKU-RAG Tier Management Dashboard

---

## 1. 시스템 개요

### 1.1 배경

Commerce SKU-RAG 시스템의 SRD(Sales Requirement Document) 문서들은 3-Tier 구조로 관리됩니다. 문서의 성과에 따라 자동으로 승격/강등이 이루어지며, 이 과정을 실시간으로 모니터링하고 관리할 수 있는 대시보드가 필요합니다.

### 1.2 목적

- Tier별 문서 현황 실시간 파악
- 승격/강등 추이 시각화
- 성과 기반 의사결정 지원
- 이상 징후 조기 감지

---

## 2. 데이터 소스

### 2.1 BigQuery 테이블

| 테이블명 | 위치 | 용도 |
|----------|------|------|
| `srd_index` | `sharezone-446700.commerce_learning.srd_index` | SRD 문서 메타데이터 |
| `sku_performance` | `sharezone-446700.commerce_learning.sku_performance` | SKU 성과 데이터 |
| `promotion_history` | `sharezone-446700.commerce_learning.promotion_history` | Tier 변경 이력 |
| `template_registry` | `sharezone-446700.commerce_learning.template_registry` | 시드 템플릿 |

### 2.2 srd_index 스키마

```
row_id              STRING      문서 고유 ID
sku_id              STRING      SKU ID
doc_type            STRING      문서 유형
section_name        STRING      섹션명
content             STRING      콘텐츠
context             STRING      컨텍스트
effect_type         STRING      Effect 유형 (8종)
category            STRING      카테고리 (HL, JB, DG 등)
marketplace         STRING      마켓플레이스 (naver, coupang)
avg_performance     FLOAT64     평균 성과
usage_count         INT64       사용 횟수
last_used_at        TIMESTAMP   마지막 사용 시각
created_at          TIMESTAMP   생성 시각
updated_at          TIMESTAMP   수정 시각
version             INT64       버전
tier                STRING      현재 Tier (verified/candidate/archived)
validation_status   STRING      검증 상태 (pending/validated/rejected/deprecated)
promoted_at         TIMESTAMP   승격 시각
promoted_from       STRING      이전 Tier
```

### 2.3 sku_performance 스키마

```
record_id           STRING      레코드 ID
sku_id              STRING      SKU ID
marketplace         STRING      마켓플레이스
srd_id              STRING      연결된 SRD ID
impressions         INT64       노출수
clicks              INT64       클릭수
conversions         INT64       전환수
gmv                 FLOAT64     총 거래액 (원)
ctr                 FLOAT64     클릭률
conversion_rate     FLOAT64     전환율
predicted_rate      FLOAT64     예측 전환율
prediction_error    FLOAT64     예측 오차
date_from           DATE        시작일
date_to             DATE        종료일
updated_at          TIMESTAMP   수정 시각
```

### 2.4 promotion_history 스키마

```
history_id                  STRING      이력 ID
row_id                      STRING      문서 ID
sku_id                      STRING      SKU ID
from_tier                   STRING      이전 Tier
to_tier                     STRING      변경 Tier
avg_performance_at_change   FLOAT64     변경 시점 평균 성과
usage_count_at_change       INT64       변경 시점 사용 횟수
change_reason               STRING      변경 사유
changed_by                  STRING      변경 주체
created_at                  TIMESTAMP   변경 시각
```

---

## 3. 핵심 지표 (KPIs)

### 3.1 Tier 현황 지표

| 지표명 | 계산식 | 설명 |
|--------|--------|------|
| **Tier별 문서 수** | COUNT(*) GROUP BY tier | 각 Tier의 문서 수 |
| **Verified 비율** | verified / total × 100 | 검증 완료 비율 |
| **Candidate 체류 시간** | AVG(NOW - created_at) WHERE tier='candidate' | 평균 대기 기간 |
| **Archive 비율** | archived / total × 100 | 비활성화 비율 |

### 3.2 성과 지표

| 지표명 | 계산식 | 설명 |
|--------|--------|------|
| **평균 전환율** | AVG(conversion_rate) | 전체 평균 전환율 |
| **Tier별 평균 전환율** | AVG(conversion_rate) GROUP BY tier | Tier별 성과 비교 |
| **예측 정확도 (MAE)** | AVG(ABS(actual - predicted)) | 예측 오차 |
| **총 GMV** | SUM(gmv) | 총 거래액 |

### 3.3 활동 지표

| 지표명 | 계산식 | 설명 |
|--------|--------|------|
| **일일 승격 수** | COUNT(*) WHERE to_tier='verified' AND date=today | 당일 승격 |
| **일일 강등 수** | COUNT(*) WHERE to_tier IN ('candidate','archived') | 당일 강등 |
| **주간 Tier 변경 추이** | GROUP BY DATE_TRUNC(created_at, WEEK) | 주간 트렌드 |
| **신규 문서 수** | COUNT(*) WHERE created_at >= today-7 | 최근 7일 신규 |

### 3.4 품질 지표

| 지표명 | 계산식 | 설명 |
|--------|--------|------|
| **Validation 대기 수** | COUNT(*) WHERE validation_status='pending' | 검증 대기 |
| **Rejection 비율** | rejected / (validated + rejected) × 100 | 거부율 |
| **Effect 다양성** | COUNT(DISTINCT effect_type) | 활용 Effect 종류 |

---

## 4. 사용자 시나리오

### 4.1 페르소나

| 역할 | 주요 관심사 | 사용 빈도 |
|------|-------------|-----------|
| **Commerce Manager** | 전체 현황, 성과 트렌드 | 매일 1-2회 |
| **Content Curator** | 검증 대기 문서, 강등 대상 | 매일 3-5회 |
| **Data Analyst** | 상세 메트릭, 기간 비교 | 주 2-3회 |
| **System Admin** | 배치 상태, 에러 모니터링 | 필요시 |

### 4.2 사용자 스토리

```
[US-01] Commerce Manager로서
        전체 Tier 분포를 한눈에 파악하고 싶다
        빠른 의사결정을 위해

[US-02] Content Curator로서
        오늘 검증이 필요한 문서 목록을 보고 싶다
        효율적인 검증 작업을 위해

[US-03] Content Curator로서
        강등 위험이 있는 문서를 미리 파악하고 싶다
        사전 개선 작업을 위해

[US-04] Data Analyst로서
        기간별 승격/강등 추이를 비교하고 싶다
        트렌드 분석을 위해

[US-05] Data Analyst로서
        Effect Type별 성과를 비교하고 싶다
        콘텐츠 전략 수립을 위해

[US-06] System Admin으로서
        배치 실행 결과와 에러를 확인하고 싶다
        시스템 모니터링을 위해
```

---

## 5. 기능 요구사항

### 5.1 필수 기능 (MVP)

| ID | 기능 | 우선순위 | 설명 |
|----|------|----------|------|
| F-01 | Tier 분포 현황 | P0 | 도넛/파이 차트로 tier별 문서 수 표시 |
| F-02 | 핵심 KPI 카드 | P0 | 4-6개 핵심 지표 카드 형태 표시 |
| F-03 | 승격/강등 추이 | P0 | 일/주/월별 라인 차트 |
| F-04 | 문서 목록 테이블 | P0 | 필터/정렬 가능한 문서 목록 |
| F-05 | 기간 필터 | P0 | 오늘/7일/30일/커스텀 기간 선택 |

### 5.2 권장 기능

| ID | 기능 | 우선순위 | 설명 |
|----|------|----------|------|
| F-06 | 카테고리별 필터 | P1 | HL/JB/DG 카테고리 필터 |
| F-07 | 마켓플레이스별 필터 | P1 | naver/coupang 필터 |
| F-08 | Effect Type 성과 비교 | P1 | 8가지 Effect 성과 바 차트 |
| F-09 | 예측 정확도 분석 | P1 | actual vs predicted 스캐터 플롯 |
| F-10 | 최근 변경 이력 | P1 | promotion_history 최근 N건 |

### 5.3 선택 기능

| ID | 기능 | 우선순위 | 설명 |
|----|------|----------|------|
| F-11 | 알림 설정 | P2 | 임계치 초과 시 알림 |
| F-12 | 리포트 다운로드 | P2 | CSV/PDF 내보내기 |
| F-13 | 실시간 업데이트 | P2 | WebSocket 기반 실시간 갱신 |
| F-14 | 대시보드 커스터마이징 | P2 | 위젯 배치 변경 |

---

## 6. 비기능 요구사항

### 6.1 성능

| 항목 | 요구사항 |
|------|----------|
| 초기 로딩 | < 3초 |
| 필터 적용 | < 1초 |
| 데이터 갱신 주기 | 5분 (또는 수동 새로고침) |
| 동시 사용자 | 최대 20명 |

### 6.2 호환성

| 항목 | 요구사항 |
|------|----------|
| 브라우저 | Chrome, Edge, Safari (최신 2버전) |
| 해상도 | 1280×720 이상 |
| 반응형 | 1024px 이상 (모바일 미지원 가능) |

### 6.3 보안

| 항목 | 요구사항 |
|------|----------|
| 인증 | Google OAuth / 사내 SSO |
| 권한 | 읽기 전용 (수정 기능 없음) |
| 데이터 | BigQuery 읽기 권한만 필요 |

---

## 7. 데이터 접근 방식

### 7.1 API 옵션

| 방식 | 장점 | 단점 |
|------|------|------|
| **BigQuery 직접 연결** | 실시간 데이터, 유연한 쿼리 | 비용 발생, 권한 관리 |
| **REST API (Backend)** | 캐싱 가능, 보안 관리 용이 | 개발 필요 |
| **Looker Studio** | 빠른 구축, 무료 | 커스터마이징 한계 |

### 7.2 권장: REST API 백엔드

```
GET /api/dashboard/tier-summary
    → Tier별 문서 수, 비율

GET /api/dashboard/performance-stats
    → 평균 전환율, GMV, 예측 정확도

GET /api/dashboard/tier-changes?period=7d
    → 기간별 승격/강등 추이

GET /api/dashboard/documents?tier=candidate&status=pending&limit=50
    → 문서 목록 (필터/페이지네이션)

GET /api/dashboard/effect-performance?category=HL&marketplace=naver
    → Effect Type별 성과
```

---

## 8. 샘플 쿼리

### 8.1 Tier 분포 현황

```sql
SELECT
    tier,
    validation_status,
    COUNT(*) as doc_count,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) as percentage
FROM `sharezone-446700.commerce_learning.srd_index`
GROUP BY tier, validation_status
ORDER BY tier, validation_status;
```

### 8.2 Tier별 평균 성과

```sql
WITH perf AS (
    SELECT sku_id, AVG(conversion_rate) as avg_conv, SUM(gmv) as total_gmv
    FROM `sharezone-446700.commerce_learning.sku_performance`
    GROUP BY sku_id
)
SELECT
    s.tier,
    COUNT(DISTINCT s.sku_id) as sku_count,
    ROUND(AVG(p.avg_conv), 4) as avg_conversion_rate,
    ROUND(SUM(p.total_gmv), 0) as total_gmv
FROM `sharezone-446700.commerce_learning.srd_index` s
LEFT JOIN perf p ON s.sku_id = p.sku_id
GROUP BY s.tier
ORDER BY avg_conversion_rate DESC;
```

### 8.3 주간 승격/강등 추이

```sql
SELECT
    DATE_TRUNC(created_at, WEEK) as week,
    to_tier,
    COUNT(*) as change_count
FROM `sharezone-446700.commerce_learning.promotion_history`
WHERE created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 8 WEEK)
GROUP BY week, to_tier
ORDER BY week DESC, to_tier;
```

### 8.4 Effect Type별 성과

```sql
SELECT
    s.effect_type,
    COUNT(DISTINCT s.sku_id) as sku_count,
    ROUND(AVG(p.conversion_rate), 4) as avg_conversion_rate,
    ROUND(SUM(p.gmv), 0) as total_gmv
FROM `sharezone-446700.commerce_learning.srd_index` s
JOIN `sharezone-446700.commerce_learning.sku_performance` p ON s.sku_id = p.sku_id
WHERE s.tier = 'verified'
GROUP BY s.effect_type
ORDER BY avg_conversion_rate DESC;
```

### 8.5 검증 대기 문서 목록

```sql
SELECT
    row_id,
    sku_id,
    category,
    effect_type,
    TIMESTAMP_DIFF(CURRENT_TIMESTAMP(), created_at, DAY) as days_waiting,
    created_at
FROM `sharezone-446700.commerce_learning.srd_index`
WHERE tier = 'candidate'
  AND validation_status = 'pending'
ORDER BY created_at ASC
LIMIT 50;
```

---

## 9. 현재 데이터 현황 (참고)

```
srd_index:
├── Total: 4 documents
├── candidate/validated: 4
└── verified: 0

sku_performance:
├── Total: 29 records
├── Unique SKUs: 1
└── Avg conversion: 3.62%

promotion_history:
└── Total: 0 records (아직 변경 이력 없음)

template_registry:
├── Total: 15 seed templates
├── cosmetics: 5
├── kitchen: 5
└── electronics: 5
```

---

## 10. 제약사항 및 고려사항

### 10.1 데이터 제약

- 현재 데이터 양이 적음 (테스트 단계)
- promotion_history가 비어있어 추이 차트는 더미 데이터 또는 "데이터 없음" 표시 필요
- 실제 운영 시 데이터 볼륨 증가 예상

### 10.2 기술 제약

- BigQuery 쿼리 비용 고려 (캐싱 권장)
- 실시간 업데이트보다 주기적 갱신 권장
- 복잡한 집계 쿼리는 Materialized View 고려

### 10.3 운영 고려

- 배치 실행 시간 (02:00-04:00 KST) 고려
- 주말/공휴일 데이터 패턴 차이
- 카테고리/마켓플레이스별 데이터 불균형

---

## 11. 용어 정의

| 용어 | 정의 |
|------|------|
| **Tier** | 문서 품질 등급 (verified > candidate > archived) |
| **SRD** | Sales Requirement Document, 판매 콘텐츠 문서 |
| **Effect Type** | 콘텐츠 심리 효과 유형 (8종) |
| **Promotion** | 상위 Tier로 승격 |
| **Demotion** | 하위 Tier로 강등 |
| **Validation** | pending → validated/rejected 전환 |
| **GMV** | Gross Merchandise Value, 총 거래액 |
| **Conversion Rate** | 전환율 = conversions / clicks |

---

## 12. Effect Type 종류 (8종)

| Effect Type | 한글명 | 설명 |
|-------------|--------|------|
| problem_empathy | 문제 공감 | 고객 고민에 공감 |
| trust_reinforcement | 신뢰 강화 | 인증, 수상 강조 |
| urgency_trigger | 긴급성 유발 | 한정, 마감 강조 |
| social_proof | 사회적 증거 | 리뷰, 판매량 강조 |
| clarity_boost | 명확성 강화 | 스펙, 성분 명시 |
| price_objection | 가격 저항 해소 | 가성비 강조 |
| scarcity_fomo | 희소성 FOMO | 재고 부족 강조 |
| authority_credibility | 권위 신뢰 | 전문가 추천 |

---

## 13. 카테고리 코드

| 코드 | 카테고리 | 설명 |
|------|----------|------|
| HL | 화장품 (Cosmetics) | 스킨케어, 메이크업 |
| JB | 주방용품 (Kitchen) | 조리기구, 식기 |
| DG | 디지털/가전 (Electronics) | 가전, IT기기 |
| HM | 홈/리빙 (Home) | 가구, 인테리어 |
| FA | 패션 (Fashion) | 의류, 잡화 |

---

## 14. 첨부 파일

| 파일 | 위치 | 설명 |
|------|------|------|
| Tier 정책 문서 | `docs/policies/tier-promotion-demotion-policy.md` | 승격/강등 기준 상세 |
| 업로드 SOP | `docs/sop/srd-upload-process-sop.md` | 운영 절차 |
| TierManager 코드 | `services/rag-agent/app/tier_manager.py` | 백엔드 로직 |
| 배치 스크립트 | `services/rag-agent/scripts/tier_management_batch.py` | 배치 실행 |

---

**작성자**: Claude (Opus 4.5)
**검토 요청**: UI/UX 기획 후 기술 검토 필요
