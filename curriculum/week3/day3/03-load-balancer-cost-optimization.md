# 로드 밸런서 비용 최적화

## 🎯 학습 목표
- ALB, NLB, CLB의 비용 구조 및 선택 기준 완전 이해 (SAA-C03 시험 필수)
- 로드 밸런서 통합을 통한 비용 절감 전략 습득
- 타겟 그룹 최적화 및 헬스 체크 비용 관리 방법 학습
- 실제 네트워크 집약적 기업들의 로드 밸런서 최적화 사례 분석
- 월 수천 달러 절감하는 실제 최적화 전략 학습

## 🏢 네트워크 집약적 기업의 로드 밸런서 최적화 사례

### 실제 기업들의 로드 밸런서 비용 절감 현황
> **중요**: SAA-C03 시험에서 자주 출제되는 로드 밸런서 최적화 시나리오들

#### 1. 마이크로서비스 플랫폼 - Uber 유사 사례
**배경**: 수백 개의 마이크로서비스를 운영하는 글로벌 플랫폼
- **기존 구성**: 각 서비스별 개별 ALB 운영 (150개 ALB)
- **기존 비용**: 월 $2,430 (ALB 기본 요금만)
- **최적화 후**: 10개 통합 ALB로 재구성
- **최적화 후 비용**: 월 $162 (93% 절감)

**최적화 전략**:
```
1. 서비스 통합 전략
   - 관련 서비스들을 하나의 ALB로 통합
   - 호스트 기반 라우팅 활용
   - 경로 기반 라우팅으로 세분화

2. 타겟 그룹 최적화
   - 불필요한 헬스 체크 간격 조정
   - 헬스 체크 경로 최적화
   - 드레이닝 시간 단축

3. 리스너 규칙 최적화
   - 규칙 평가 순서 최적화
   - 불필요한 조건 제거
   - 와일드카드 패턴 활용

4. 모니터링 및 알림
   - LCU 사용량 실시간 모니터링
   - 비용 임계값 알림 설정
   - 자동 스케일링 정책 수립
```

#### 2. 게임 서버 플랫폼 - Epic Games 유사 사례
**배경**: 실시간 멀티플레이어 게임 서버 운영
- **기존 구성**: CLB 50개 + ALB 30개 혼재 운영
- **기존 비용**: 월 $1,386 (CLB: $900, ALB: $486)
- **최적화 후**: NLB 15개로 통합
- **최적화 후 비용**: 월 $243 (82% 절감)

**최적화 전략**:
```
1. 로드 밸런서 유형 최적화
   - TCP 기반 게임 트래픽에 NLB 최적
   - 초저지연 요구사항 충족
   - 정적 IP로 방화벽 설정 단순화

2. 연결 드레이닝 최적화
   - 게임 세션 종료 시점 고려
   - 점진적 트래픽 이동
   - 사용자 경험 최소 영향

3. 헬스 체크 최적화
   - TCP 헬스 체크로 오버헤드 최소화
   - 체크 간격 조정 (30초 → 10초)
   - 빠른 장애 감지 및 복구

4. 지역별 최적화
   - 리전별 NLB 배치
   - 지연시간 기반 라우팅
   - 글로벌 로드 밸런싱 구현
```

#### 3. API 게이트웨이 서비스 - Stripe 유사 사례
**배경**: 대용량 API 트래픽 처리 서비스
- **기존 구성**: ALB 25개 (API별 개별 구성)
- **기존 비용**: 월 $405 + 높은 LCU 비용 $800 = $1,205
- **최적화 후**: ALB 5개로 통합 + 규칙 최적화
- **최적화 후 비용**: 월 $81 + LCU $320 = $401 (67% 절감)

**최적화 전략**:
```
1. API 라우팅 통합
   - 경로 기반 라우팅으로 API 통합
   - 버전별 라우팅 규칙 최적화
   - 레거시 API 점진적 마이그레이션

2. 규칙 평가 최적화
   - 자주 사용되는 API 우선 순위 배치
   - 정규식 패턴 최적화
   - 불필요한 조건 제거

3. 캐싱 및 압축
   - 응답 캐싱으로 백엔드 부하 감소
   - Gzip 압축으로 전송량 최소화
   - 정적 응답 CDN 연동

4. 모니터링 강화
   - API별 성능 메트릭 수집
   - 비용 할당 태그 활용
   - 자동화된 비용 리포트
```

#### 4. IoT 데이터 수집 플랫폼 - AWS IoT 유사 사례
**배경**: 수백만 IoT 디바이스 데이터 수집
- **기존 구성**: ALB 20개 (지역별 분산)
- **기존 비용**: 월 $324 + LCU $600 = $924
- **최적화 후**: NLB 8개 + 커넥션 풀링
- **최적화 후 비용**: 월 $130 + NLCU $200 = $330 (64% 절감)

**최적화 전략**:
```
1. 프로토콜 최적화
   - HTTP에서 TCP/UDP로 전환
   - 커넥션 풀링으로 연결 수 최소화
   - 배치 처리로 요청 수 감소

2. 로드 밸런싱 알고리즘
   - 라운드 로빈에서 최소 연결로 변경
   - 스티키 세션 제거
   - 연결 지속성 최적화

3. 헬스 체크 효율화
   - 간단한 TCP 체크 사용
   - 체크 간격 최적화
   - 불필요한 메트릭 수집 제거

4. 오토 스케일링 연동
   - 트래픽 패턴 기반 예측 스케일링
   - 시간대별 용량 조정
   - 비용 효율적 인스턴스 타입 선택
```

## 📚 로드 밸런서 유형별 비용 분석

![로드 밸런서 유형별 비교](images/load-balancer-types-comparison.svg)

### 1. 로드 밸런서 비용 구조 개요
> **비유**: 교통 정리 시스템 - 기본 운영비 + 처리량에 따른 추가 비용

#### 로드 밸런서 유형별 상세 비용 구조

**Application Load Balancer (ALB)**
```
고정 비용:
• 시간당 기본 요금: $0.0225/시간 ($16.20/월)
• Load Balancer Capacity Unit (LCU): $0.008/시간

LCU 계산 기준 (시간당 최대값):
• 새 연결: 25개
• 활성 연결: 3,000개
• 처리된 바이트: 1GB
• 규칙 평가: 1,000개

적합한 사용 사례:
• HTTP/HTTPS 트래픽
• 마이크로서비스 아키텍처
• 콘텐츠 기반 라우팅 필요
• SSL 종료 필요
```

**Network Load Balancer (NLB)**
```
고정 비용:
• 시간당 기본 요금: $0.0225/시간 ($16.20/월)
• Network Load Balancer Capacity Unit (NLCU): $0.006/시간 (25% 저렴)

NLCU 계산 기준 (시간당 최대값):
• 새 연결: 800개
• 활성 연결: 100,000개
• 처리된 바이트: 1GB
• 대상 평가: 1,000개

적합한 사용 사례:
• TCP/UDP 트래픽
• 초고성능 요구사항 (수백만 RPS)
• 정적 IP 주소 필요
• 극저지연 애플리케이션
```

**Gateway Load Balancer (GWLB)** - SAA-C03 시험 필수
```
고정 비용:
• 시간당 기본 요금: $0.0225/시간 ($16.20/월)
• Gateway Load Balancer Capacity Unit (GLCU): $0.004/시간 (가장 저렴)

GLCU 계산 기준 (시간당 최대값):
• 새 연결: 600개
• 활성 연결: 60,000개
• 처리된 바이트: 1GB
• 대상 평가: 1,000개

적합한 사용 사례:
• 보안 어플라이언스 통합 (방화벽, IDS/IPS)
• 네트워크 가상 어플라이언스 (NVA)
• 투명한 네트워크 게이트웨이
• Layer 3 패킷 레벨 처리
```

**Classic Load Balancer (CLB)** - 레거시
```
고정 비용:
• 시간당 기본 요금: $0.025/시간 ($18.00/월)
• 데이터 처리: $0.008/GB

적합한 사용 사례:
• 레거시 애플리케이션 지원만
• 신규 구축 시 사용 비권장
• 기능 제한적, 비용 비효율적
```

### 2. Gateway Load Balancer 심화 분석 (SAA-C03 시험 중요)

#### GWLB 아키텍처 및 동작 원리
```
GWLB 핵심 개념:
• Layer 3 Gateway: IP 패킷 레벨에서 동작
• GENEVE 프로토콜: 캡슐화를 통한 투명한 전달
• Bump-in-the-wire: 기존 네트워크 구조 변경 없이 삽입
• 양방향 트래픽: 인바운드/아웃바운드 모든 트래픽 처리

동작 흐름:
1. 클라이언트 → GWLB Endpoint
2. GWLB → 보안 어플라이언스 (검사/필터링)
3. 보안 어플라이언스 → GWLB
4. GWLB → 실제 애플리케이션
```

#### GWLB 실제 기업 사례 - 금융 회사 보안 아키텍처
**배경**: 규제 준수가 중요한 금융 서비스 플랫폼
- **기존 구성**: 각 서비스별 개별 보안 어플라이언스 (복잡한 네트워크)
- **기존 비용**: 월 $8,500 (보안 어플라이언스 + 네트워크 복잡성)
- **GWLB 도입 후**: 월 $3,200 (62% 절감)

**최적화 전략**:
```
1. 중앙집중식 보안 아키텍처
   - 모든 트래픽이 GWLB를 통해 보안 검사
   - Palo Alto 방화벽 클러스터 통합
   - IDS/IPS 시스템 중앙화
   - DLP 솔루션 통합

2. 비용 최적화 효과
   - 보안 어플라이언스 수량 50% 감소
   - 네트워크 복잡성 대폭 단순화
   - 운영 관리 비용 70% 절감
   - GLCU 비용이 가장 저렴 ($0.004/시간)

3. 성능 및 가용성 향상
   - 자동 장애 조치 (Auto Scaling)
   - 다중 AZ 배포로 고가용성
   - 보안 정책 중앙 관리
   - 규정 준수 감사 단순화
```

#### GWLB vs 기존 보안 아키텍처 비교
```
기존 방식 (인라인 보안 어플라이언스):
❌ 단일 장애점 (SPOF) 위험
❌ 복잡한 네트워크 구성
❌ 확장성 제한
❌ 높은 운영 복잡성
❌ 어플라이언스별 개별 관리

GWLB 방식:
✅ 고가용성 및 자동 장애 조치
✅ 투명한 네트워크 삽입
✅ 자동 확장 (Auto Scaling)
✅ 중앙집중식 관리
✅ 벤더 중립적 (멀티 벤더 지원)
```

### 3. 시험 출제 관점에서의 로드 밸런서 선택 기준

#### SAA-C03 시험에서 자주 출제되는 시나리오별 선택 가이드
```
웹 애플리케이션 (HTTP/HTTPS):
→ ALB 선택
• 경로 기반 라우팅 (/api/*, /admin/*)
• 호스트 기반 라우팅 (api.example.com)
• SSL 종료 및 인증서 관리
• WAF 통합 가능

고성능 TCP/UDP 애플리케이션:
→ NLB 선택
• 게임 서버 (낮은 지연시간 필수)
• IoT 데이터 수집 (대용량 연결)
• 데이터베이스 연결 (정적 IP 필요)
• 실시간 스트리밍

보안 검사가 필요한 모든 트래픽:
→ GWLB 선택
• 방화벽을 통한 모든 트래픽 검사
• IDS/IPS 시스템 통합
• 규정 준수 요구사항 (금융, 의료)
• Zero Trust 아키텍처 구현

레거시 애플리케이션:
→ CLB (비권장, 마이그레이션 권장)
• 기존 EC2-Classic 환경
• 단순한 로드 밸런싱만 필요
• 신규 구축 시 절대 선택하지 말 것
```

## 🚀 로드 밸런서 통합 최적화 전략

![로드 밸런서 통합 최적화](images/load-balancer-consolidation.svg)

### 1. 로드 밸런서 통합의 핵심 원리

#### 통합 가능한 시나리오 (SAA-C03 시험 필수)
```
마이크로서비스 아키텍처:
• 여러 서비스가 동일한 프로토콜 사용 (HTTP/HTTPS)
• 트래픽 패턴이 유사한 서비스들
• 보안 요구사항이 동일한 서비스들
• 지리적으로 동일한 리전에 위치

통합 불가능한 시나리오:
• 서로 다른 프로토콜 (HTTP vs TCP)
• 극도로 다른 보안 요구사항
• 서로 다른 가용 영역 요구사항
• 독립적인 스케일링이 필요한 경우
```

#### 라우팅 전략별 비용 효과
```
경로 기반 라우팅 (Path-based):
• /api/users/* → User Service
• /api/orders/* → Order Service
• 가장 일반적이고 관리하기 쉬움
• 규칙 평가 비용 최소화

호스트 기반 라우팅 (Host-based):
• users.api.company.com → User Service
• orders.api.company.com → Order Service
• DNS 관리 복잡성 증가
• 서비스별 독립적인 도메인 필요

헤더 기반 라우팅:
• API 버전별 라우팅
• 클라이언트 유형별 라우팅
• 고급 트래픽 제어 가능
• 규칙 복잡성 증가
```

### 2. LCU/NLCU 최적화 전략

#### LCU(Load Balancer Capacity Unit) 계산 최적화
```
LCU 구성 요소 (시간당 최대값 기준):
1. 새 연결: 25개
2. 활성 연결: 3,000개  
3. 처리된 바이트: 1GB
4. 규칙 평가: 1,000개

최적화 방법:
• 연결 재사용: Keep-Alive 활성화
• 규칙 순서: 자주 매칭되는 규칙을 상위에 배치
• 불필요한 규칙 제거: 와일드카드 패턴 활용
• 헬스 체크 최적화: 간격 및 타임아웃 조정
```

#### 실제 LCU 비용 계산 예시
```python
def calculate_lcu_cost(new_connections_per_hour, active_connections, 
                      processed_gb_per_hour, rule_evaluations_per_hour):
    """LCU 비용 계산"""
    
    # LCU 기준값
    lcu_new_connections = 25
    lcu_active_connections = 3000
    lcu_processed_gb = 1
    lcu_rule_evaluations = 1000
    
    # 각 차원별 LCU 계산
    lcu_by_new_conn = new_connections_per_hour / lcu_new_connections
    lcu_by_active_conn = active_connections / lcu_active_connections
    lcu_by_processed_data = processed_gb_per_hour / lcu_processed_gb
    lcu_by_rules = rule_evaluations_per_hour / lcu_rule_evaluations
    
    # 최대값이 실제 LCU
    actual_lcu = max(lcu_by_new_conn, lcu_by_active_conn, 
                     lcu_by_processed_data, lcu_by_rules)
    
    # 월 비용 계산 (시간당 $0.008)
    hourly_cost = actual_lcu * 0.008
    monthly_cost = hourly_cost * 24 * 30
    
    return {
        'lcu_breakdown': {
            'new_connections': lcu_by_new_conn,
            'active_connections': lcu_by_active_conn,
            'processed_data': lcu_by_processed_data,
            'rule_evaluations': lcu_by_rules
        },
        'actual_lcu': actual_lcu,
        'monthly_cost': monthly_cost
    }

# 실제 계산 예시
result = calculate_lcu_cost(
    new_connections_per_hour=100,
    active_connections=5000,
    processed_gb_per_hour=2,
    rule_evaluations_per_hour=5000
)

print(f"실제 LCU: {result['actual_lcu']:.2f}")
print(f"월 비용: ${result['monthly_cost']:.2f}")
```

### 3. 헬스 체크 최적화

#### 헬스 체크 비용 구조
```
헬스 체크 요청 수 계산:
• 타겟 수 × 헬스 체크 간격 × AZ 수
• 예시: 10개 타겟 × 30초 간격 × 3 AZ = 월 777,600 요청

비용 영향:
• 각 헬스 체크 요청도 LCU에 포함
• 불필요한 헬스 체크는 비용 증가 요인
• 적절한 간격과 타임아웃 설정 필요

최적화 방법:
• 헬스 체크 간격: 30초 → 60초 (50% 요청 감소)
• 헬스 체크 경로: 가벼운 엔드포인트 사용
• 불필요한 헬스 체크 제거
```

#### 헬스 체크 설정 최적화 예시
```bash
# 최적화된 헬스 체크 설정
aws elbv2 modify-target-group \
    --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-targets/1234567890123456 \
    --health-check-interval-seconds 60 \
    --health-check-timeout-seconds 5 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3 \
    --health-check-path "/health" \
    --health-check-protocol HTTP \
    --health-check-port traffic-port
```

### 4. 타겟 그룹 최적화

#### 타겟 그룹 통합 전략
```
통합 가능한 경우:
• 동일한 애플리케이션의 여러 인스턴스
• 유사한 성능 특성을 가진 서비스
• 동일한 헬스 체크 요구사항

통합 시 고려사항:
• 트래픽 분산 알고리즘
• 스티키 세션 요구사항
• 드레이닝 시간 설정
• 모니터링 및 알림 설정
```

#### 드레이닝 최적화
```
연결 드레이닝 설정:
• 기본값: 300초
• 웹 애플리케이션: 60-120초
• API 서비스: 30-60초
• 배치 작업: 600초 이상

비용 영향:
• 긴 드레이닝 시간 = 더 많은 인스턴스 시간
• 짧은 드레이닝 시간 = 연결 끊김 위험
• 애플리케이션 특성에 맞는 최적값 설정
```

## 🎯 SAA-C03 시험 대비 핵심 포인트

### 자주 출제되는 로드 밸런서 시나리오

#### 시나리오 1: 마이크로서비스 비용 최적화
**문제 유형**: "20개의 마이크로서비스가 각각 개별 ALB를 사용하고 있어 높은 비용이 발생하고 있습니다. 비용을 최적화하는 방법은?"

**정답 패턴**:
1. **ALB 통합** - 경로 기반 라우팅으로 여러 서비스 통합
2. **라우팅 규칙 최적화** - 자주 사용되는 경로를 상위에 배치
3. **헬스 체크 최적화** - 간격 조정 및 불필요한 체크 제거
4. **타겟 그룹 통합** - 유사한 서비스들의 타겟 그룹 통합

**비용 절감 계산**:
```
통합 전: 20개 ALB × $16.20 = $324/월
통합 후: 3개 ALB × $16.20 = $48.60/월
절감액: $275.40/월 (85% 절감)
```

#### 시나리오 2: 로드 밸런서 유형 선택
**문제 유형**: "고성능 TCP 기반 게임 서버에 적합한 로드 밸런서는?"

**정답 패턴**:
1. **Network Load Balancer (NLB)** - TCP/UDP 트래픽에 최적화
2. **초저지연** - 마이크로초 단위 지연시간
3. **정적 IP** - 방화벽 설정 단순화
4. **고성능** - 수백만 RPS 처리 가능

**함정 선택지 주의**:
- ❌ "ALB 사용" (HTTP/HTTPS 전용, TCP 게임에 부적합)
- ❌ "CLB 사용" (레거시, 성능 제한)
- ❌ "여러 ALB 조합" (불필요한 복잡성)

#### 시나리오 3: LCU 최적화
**문제 유형**: "ALB의 LCU 비용이 높게 나오고 있습니다. 가장 효과적인 최적화 방법은?"

**정답 패턴**:
1. **규칙 평가 최적화** - 자주 매칭되는 규칙을 상위 배치
2. **연결 재사용** - Keep-Alive 헤더 활성화
3. **헬스 체크 최적화** - 간격 조정 및 경로 최적화
4. **불필요한 규칙 제거** - 와일드카드 패턴 활용

### 핵심 암기 사항 (시험 출제 빈도 높음)

#### 로드 밸런서 비용 구조
```
ALB (Application Load Balancer):
• 기본 요금: $0.0225/시간 ($16.20/월)
• LCU: $0.008/시간
• 적용: HTTP/HTTPS 트래픽

NLB (Network Load Balancer):
• 기본 요금: $0.0225/시간 ($16.20/월)  
• NLCU: $0.006/시간 (ALB보다 25% 저렴)
• 적용: TCP/UDP 트래픽

GWLB (Gateway Load Balancer): ⭐ SAA-C03 필수
• 기본 요금: $0.0225/시간 ($16.20/월)
• GLCU: $0.004/시간 (가장 저렴한 LCU)
• 적용: 보안 어플라이언스 통합, Layer 3 패킷 처리

CLB (Classic Load Balancer):
• 기본 요금: $0.025/시간 ($18.00/월)
• 데이터 처리: $0.008/GB
• 적용: 레거시 지원만 (신규 사용 비권장)
```

#### LCU/NLCU/GLCU 계산 기준
```
LCU (시간당 최대값):
• 새 연결: 25개
• 활성 연결: 3,000개
• 처리된 바이트: 1GB
• 규칙 평가: 1,000개

NLCU (시간당 최대값):
• 새 연결: 800개
• 활성 연결: 100,000개
• 처리된 바이트: 1GB
• 대상 평가: 1,000개

GLCU (시간당 최대값): ⭐ SAA-C03 필수
• 새 연결: 600개
• 활성 연결: 60,000개
• 처리된 바이트: 1GB
• 대상 평가: 1,000개
```

### 함정 문제 주의사항

#### 1. 로드 밸런서 유형 선택 오해
```
❌ 잘못된 이해: "ALB가 항상 최선의 선택"
✅ 올바른 이해: "트래픽 유형과 요구사항에 따라 선택"

선택 기준:
• HTTP/HTTPS + 고급 라우팅: ALB
• TCP/UDP + 고성능: NLB  
• 레거시 지원: CLB (비권장)
```

#### 2. 통합 시 성능 영향 오해
```
❌ 잘못된 이해: "통합하면 성능이 저하됨"
✅ 올바른 이해: "적절한 통합은 성능 영향 없이 비용 절감"

통합 시 고려사항:
• 트래픽 패턴 분석
• 라우팅 규칙 최적화
• 헬스 체크 설정 조정
• 모니터링 강화
```

#### 3. LCU 비용 계산 오해
```
❌ 잘못된 이해: "LCU는 모든 차원의 합계"
✅ 올바른 이해: "4개 차원 중 최대값이 실제 LCU"

최적화 포인트:
• 병목 차원 식별 (보통 규칙 평가 또는 새 연결)
• 해당 차원 집중 최적화
• 다른 차원은 여유 있게 설정 가능
```

#### Network Load Balancer (NLB)
```
고정 비용:
- 시간당 기본 요금: $0.0225/시간 ($16.20/월)
- Network Load Balancer Capacity Unit (NLCU): $0.006/시간

NLCU 계산 기준 (시간당 최대값):
- 새 연결: 800개
- 활성 연결: 100,000개
- 처리된 바이트: 1GB
- 대상 그룹 평가: 1,000개

적합한 사용 사례:
- TCP/UDP 트래픽
- 초고성능 요구사항
- 정적 IP 필요
- 극도로 낮은 지연시간 필요
```

#### Classic Load Balancer (CLB)
```
고정 비용:
- 시간당 기본 요금: $0.025/시간 ($18/월)

변동 비용:
- 처리된 데이터: $0.008/GB

특징:
- 레거시 로드 밸런서
- 새로운 기능 지원 제한
- 비용 효율성 낮음
- 마이그레이션 권장
```

### 3. 비용 비교 시나리오

```mermaid
graph TB
    subgraph "저트래픽 시나리오 (월 100GB)"
        A1[ALB: $16.20 + $5.76 = $21.96]
        A2[NLB: $16.20 + $4.32 = $20.52]
        A3[CLB: $18 + $0.80 = $18.80]
    end
    
    subgraph "고트래픽 시나리오 (월 10TB)"
        B1[ALB: $16.20 + $576 = $592.20]
        B2[NLB: $16.20 + $432 = $448.20]
        B3[CLB: $18 + $80 = $98.00]
    end
    
    style A3 fill:#c8e6c9
    style B3 fill:#c8e6c9
```

## 🏗️ 실습: 로드 밸런서 비용 최적화

### 실습 1: 로드 밸런서 유형 선택 및 설정

#### AWS 콘솔에서 ALB 생성 시연
**강사 시연 내용:**

1. **ALB 생성 과정**
   - EC2 콘솔 → Load Balancers → Create Load Balancer
   - Application Load Balancer 선택
   - 기본 구성: 이름, 스키마, IP 주소 유형

2. **네트워크 매핑 최적화**
   - VPC 및 가용 영역 선택
   - 같은 AZ 내 타겟 배치로 데이터 전송 비용 절약
   - 최소 2개 AZ 선택 (고가용성)

3. **보안 그룹 설정**
   - 필요한 포트만 개방
   - 소스 IP 범위 최소화
   - 불필요한 규칙 제거

```mermaid
graph LR
    A[로드 밸런서 선택] --> B{트래픽 유형}
    B -->|HTTP/HTTPS| C[ALB 선택]
    B -->|TCP/UDP| D[NLB 선택]
    B -->|레거시| E[CLB → ALB 마이그레이션]
    
    C --> F[콘텐츠 기반 라우팅]
    D --> G[고성능, 정적 IP]
    E --> H[기능 제한, 높은 비용]
```

### 실습 2: 타겟 그룹 최적화

#### 타겟 그룹 설정 및 헬스 체크 최적화 시연
**강사 시연 내용:**

1. **타겟 그룹 생성**
   - Target Groups → Create target group
   - 타겟 유형: Instance, IP, Lambda 선택
   - 프로토콜 및 포트 설정

2. **헬스 체크 최적화**
   - Health check path: 가벼운 엔드포인트 선택
   - Health check interval: 30초 (기본값)
   - Healthy threshold: 2회 (기본값)
   - Timeout: 5초 (기본값)

3. **고급 설정**
   - Deregistration delay: 300초 → 30초로 단축
   - Stickiness: 필요한 경우만 활성화
   - Load balancing algorithm: 라운드 로빈 vs 최소 요청

```mermaid
graph TB
    A[헬스 체크 최적화] --> B[체크 경로 최적화]
    A --> C[체크 간격 조정]
    A --> D[타임아웃 설정]
    
    B --> B1[가벼운 엔드포인트 사용]
    B --> B2[데이터베이스 연결 제외]
    
    C --> C1[30초 간격 유지]
    C --> C2[너무 짧으면 비용 증가]
    
    D --> D1[5초 타임아웃]
    D --> D2[네트워크 지연 고려]
```

### 실습 3: 로드 밸런서 통합 전략

#### 여러 로드 밸런서 통합 시연
**강사 시연 내용:**

1. **현재 로드 밸런서 분석**
   - 기존 로드 밸런서 목록 확인
   - 각각의 사용률 및 비용 분석
   - 통합 가능성 검토

2. **리스너 규칙 활용**
   - 호스트 기반 라우팅 설정
   - 경로 기반 라우팅 설정
   - 여러 서비스를 하나의 ALB로 통합

3. **통합 후 비용 절감 확인**
   - 로드 밸런서 수 감소
   - 고정 비용 절감 효과
   - 관리 복잡성 감소

## 📊 로드 밸런서 비용 최적화 전략

### 1. 로드 밸런서 선택 기준

#### 트래픽 패턴별 최적 선택
**강사 설명 포인트:**

```
저트래픽 (월 1TB 미만):
- CLB 고려 (단순한 경우)
- ALB (HTTP/HTTPS 기능 필요시)
- 고정 비용이 주요 요소

중간 트래픽 (월 1-10TB):
- ALB 권장 (HTTP/HTTPS)
- NLB 권장 (TCP/UDP)
- 기능 vs 비용 균형 고려

고트래픽 (월 10TB 이상):
- NLB 권장 (성능 우선)
- ALB (고급 라우팅 필요시)
- 처리량 비용이 주요 요소
```

#### 기능 요구사항별 선택
```mermaid
graph TB
    A[기능 요구사항] --> B{SSL 종료 필요?}
    B -->|Yes| C[ALB 또는 NLB]
    B -->|No| D[모든 유형 가능]
    
    C --> E{콘텐츠 기반 라우팅?}
    E -->|Yes| F[ALB 선택]
    E -->|No| G[NLB 고려]
    
    D --> H{정적 IP 필요?}
    H -->|Yes| I[NLB 선택]
    H -->|No| J[ALB 권장]
```

### 2. 비용 절감 기법

#### 로드 밸런서 통합
**강사 설명 포인트:**
- **호스트 기반 라우팅**: 여러 도메인을 하나의 ALB로 처리
- **경로 기반 라우팅**: 마이크로서비스를 하나의 ALB로 통합
- **포트 기반 라우팅**: 다양한 서비스 포트를 통합 관리
- **고정 비용 절감**: N개 로드 밸런서 → 1개로 통합 시 월 $16.20 × (N-1) 절약

#### 헬스 체크 최적화
**강사 설명 포인트:**
- **가벼운 엔드포인트**: `/health` 같은 간단한 응답
- **적절한 간격**: 30초 간격 유지 (너무 짧으면 비용 증가)
- **빠른 등록 해제**: Deregistration delay 단축으로 리소스 절약
- **불필요한 체크 제거**: 사용하지 않는 타겟 그룹 정리

### 3. 모니터링 및 최적화

#### CloudWatch 메트릭 활용
**강사 시연 내용:**
1. **주요 메트릭 확인**
   - RequestCount: 총 요청 수
   - ActiveConnectionCount: 활성 연결 수
   - NewConnectionCount: 새 연결 수
   - ProcessedBytes: 처리된 바이트 수

2. **LCU/NLCU 사용량 분석**
   - 각 차원별 사용량 확인
   - 병목 지점 식별
   - 최적화 포인트 도출

3. **비용 알림 설정**
   - 월 예산 기반 알림
   - 사용량 급증 알림
   - 비정상 패턴 감지

```mermaid
graph TB
    A[로드 밸런서 모니터링] --> B[성능 메트릭]
    A --> C[비용 메트릭]
    A --> D[헬스 메트릭]
    
    B --> B1[응답 시간]
    B --> B2[처리량]
    B --> B3[연결 수]
    
    C --> C1[LCU/NLCU 사용량]
    C --> C2[데이터 전송량]
    C --> C3[월 비용 추이]
    
    D --> D1[타겟 상태]
    D --> D2[헬스 체크 성공률]
    D --> D3[에러율]
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **로드 밸런서 선택**: "마이크로서비스 아키텍처에 적합한 로드 밸런서"
2. **비용 최적화**: "여러 로드 밸런서 비용을 줄이는 방법"
3. **성능 요구사항**: "초저지연이 필요한 애플리케이션"
4. **SSL 종료**: "SSL 인증서 관리를 위한 로드 밸런서"

### 핵심 암기 사항 (시험 출제 빈도 높음)
```
로드 밸런서 기본 비용:
- ALB/NLB: $0.0225/시간 ($16.20/월)
- CLB: $0.025/시간 ($18/월)

용량 단위 비용:
- ALB LCU: $0.008/시간
- NLB NLCU: $0.006/시간

LCU 기준 (시간당):
- 새 연결: 25개
- 활성 연결: 3,000개
- 처리 바이트: 1GB
- 규칙 평가: 1,000개

NLCU 기준 (시간당):
- 새 연결: 800개
- 활성 연결: 100,000개
- 처리 바이트: 1GB
```

### 함정 문제 주의사항 (AWS 문서 기반)
- **크로스 AZ 로드 밸런싱**: 다른 AZ 타겟 시 데이터 전송 비용 발생
- **SSL 인증서**: ACM 인증서는 무료, 타사 인증서 업로드 시 추가 비용 없음
- **헬스 체크**: 체크 간격이 짧을수록 비용 증가
- **CLB 마이그레이션**: 새로운 기능 지원 안 함, ALB/NLB 마이그레이션 권장

## 💡 실무 팁 (AWS 모범 사례 기반)

### 로드 밸런서 비용 최적화 체크리스트
1. **로드 밸런서 통합**
   - 여러 서비스를 하나의 ALB로 통합
   - 호스트/경로 기반 라우팅 활용
   - 고정 비용 절감 효과 극대화

2. **적절한 유형 선택**
   - HTTP/HTTPS: ALB 선택
   - TCP/UDP 고성능: NLB 선택
   - 레거시 CLB는 마이그레이션

3. **헬스 체크 최적화**
   - 가벼운 헬스 체크 엔드포인트
   - 적절한 체크 간격 유지
   - 불필요한 타겟 그룹 정리

### 일반적인 실수와 해결방안
1. **실수**: 서비스마다 별도 로드 밸런서 생성
   **해결**: 리스너 규칙으로 통합

2. **실수**: 과도한 헬스 체크 빈도
   **해결**: 30초 간격 유지

3. **실수**: 모든 AZ에 타겟 분산
   **해결**: 필요한 AZ만 사용하여 데이터 전송 비용 절약

### 성능 vs 비용 균형점
1. **저비용 우선**: CLB 또는 단일 ALB 통합
2. **성능 우선**: NLB 또는 다중 ALB 분산
3. **균형**: ALB + 적절한 타겟 그룹 설정
4. **모니터링**: 지속적인 성능 및 비용 추적

---

## 📝 퀴즈

### 문제 1
마이크로서비스 아키텍처에서 여러 서비스를 하나의 로드 밸런서로 통합하려면?

A) Network Load Balancer 사용
B) Classic Load Balancer 사용
C) Application Load Balancer의 리스너 규칙 활용
D) 각 서비스마다 별도 로드 밸런서 사용

**정답: C) Application Load Balancer의 리스너 규칙 활용**
**해설**: ALB의 호스트 기반, 경로 기반 라우팅을 통해 여러 마이크로서비스를 하나의 로드 밸런서로 통합할 수 있습니다.

### 문제 2
초저지연이 중요한 게임 서버에 가장 적합한 로드 밸런서는?

A) Application Load Balancer
B) Network Load Balancer
C) Classic Load Balancer
D) Gateway Load Balancer

**정답: B) Network Load Balancer**
**해설**: NLB는 Layer 4에서 동작하여 가장 낮은 지연시간을 제공하며, 고성능 TCP/UDP 트래픽에 최적화되어 있습니다.

### 문제 3
ALB의 LCU 계산에서 시간당 기준이 아닌 것은?

A) 새 연결 25개
B) 활성 연결 3,000개
C) 처리된 바이트 1GB
D) 총 타겟 수 100개

**정답: D) 총 타겟 수 100개**
**해설**: LCU는 새 연결, 활성 연결, 처리된 바이트, 규칙 평가 수를 기준으로 계산되며, 타겟 수는 직접적인 계산 요소가 아닙니다.

---

## 🔗 AWS 공식 문서 참고 자료

### 로드 밸런서 요금 및 비교
- [Elastic Load Balancing 요금](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [ALB vs NLB vs CLB 비교](https://aws.amazon.com/elasticloadbalancing/features/)
- [로드 밸런서 선택 가이드](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)

### Application Load Balancer
- [ALB 사용자 가이드](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
- [ALB 리스너 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-rules.html)
- [ALB 타겟 그룹](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [ALB 헬스 체크](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

### Network Load Balancer
- [NLB 사용자 가이드](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/)
- [NLB 타겟 그룹](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-target-groups.html)
- [NLB 정적 IP](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/network-load-balancers.html#load-balancer-ip-address-type)

### 모니터링 및 최적화
- [ELB CloudWatch 메트릭](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [ELB 액세스 로그](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
- [로드 밸런서 모범 사례](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/best-practices.html)

### 마이그레이션 가이드
- [CLB에서 ALB로 마이그레이션](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-migrate-classic-to-application.html)
- [CLB에서 NLB로 마이그레이션](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-migrate-classic-to-network.html)
## 🏗️ 실습: 로드 밸런서 비용 최적화

### 실습 1: 로드 밸런서 통합 구현

#### 현재 상태 분석
```bash
# 현재 로드 밸런서 목록 조회
aws elbv2 describe-load-balancers --query 'LoadBalancers[*].[LoadBalancerName,Type,State.Code]' --output table

# 각 로드 밸런서의 타겟 그룹 확인
aws elbv2 describe-target-groups --query 'TargetGroups[*].[TargetGroupName,Protocol,Port,LoadBalancerArns[0]]' --output table

# 월별 비용 추정
aws ce get-cost-and-usage \
    --time-period Start=2024-01-01,End=2024-02-01 \
    --granularity MONTHLY \
    --metrics BlendedCost \
    --group-by Type=DIMENSION,Key=SERVICE \
    --filter file://elb-filter.json
```

#### 통합 ALB 생성
```bash
# 통합 ALB 생성
aws elbv2 create-load-balancer \
    --name consolidated-alb \
    --subnets subnet-12345678 subnet-87654321 \
    --security-groups sg-12345678 \
    --scheme internet-facing \
    --type application \
    --ip-address-type ipv4 \
    --tags Key=Purpose,Value=Consolidation Key=CostOptimization,Value=true

# 리스너 생성
aws elbv2 create-listener \
    --load-balancer-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/consolidated-alb/1234567890123456 \
    --protocol HTTPS \
    --port 443 \
    --certificates CertificateArn=arn:aws:acm:us-east-1:123456789012:certificate/12345678-1234-1234-1234-123456789012 \
    --default-actions Type=fixed-response,FixedResponseConfig='{MessageBody="Default Response",StatusCode="200",ContentType="text/plain"}'
```

#### 라우팅 규칙 구성
```python
import boto3

def create_routing_rules():
    """마이크로서비스별 라우팅 규칙 생성"""
    
    elbv2 = boto3.client('elbv2')
    
    # 서비스별 라우팅 규칙 정의
    services = [
        {'path': '/api/users/*', 'target_group': 'user-service-tg', 'priority': 100},
        {'path': '/api/orders/*', 'target_group': 'order-service-tg', 'priority': 200},
        {'path': '/api/payments/*', 'target_group': 'payment-service-tg', 'priority': 300},
        {'path': '/api/products/*', 'target_group': 'product-service-tg', 'priority': 400},
        {'path': '/api/auth/*', 'target_group': 'auth-service-tg', 'priority': 500},
        {'path': '/api/cart/*', 'target_group': 'cart-service-tg', 'priority': 600},
        {'path': '/api/reviews/*', 'target_group': 'review-service-tg', 'priority': 700},
        {'path': '/api/search/*', 'target_group': 'search-service-tg', 'priority': 800}
    ]
    
    listener_arn = "arn:aws:elasticloadbalancing:us-east-1:123456789012:listener/app/consolidated-alb/1234567890123456/1234567890123456"
    
    for service in services:
        # 타겟 그룹 ARN 조회
        target_groups = elbv2.describe_target_groups(Names=[service['target_group']])
        target_group_arn = target_groups['TargetGroups'][0]['TargetGroupArn']
        
        # 라우팅 규칙 생성
        response = elbv2.create_rule(
            ListenerArn=listener_arn,
            Conditions=[
                {
                    'Field': 'path-pattern',
                    'Values': [service['path']]
                }
            ],
            Priority=service['priority'],
            Actions=[
                {
                    'Type': 'forward',
                    'TargetGroupArn': target_group_arn
                }
            ]
        )
        
        print(f"Created rule for {service['path']}: {response['Rules'][0]['RuleArn']}")

# 실행
create_routing_rules()
```

### 실습 2: LCU 모니터링 및 최적화

#### CloudWatch 메트릭 모니터링
```python
import boto3
from datetime import datetime, timedelta

def monitor_lcu_usage(load_balancer_name, days=7):
    """ALB LCU 사용량 모니터링"""
    
    cloudwatch = boto3.client('cloudwatch')
    
    end_time = datetime.utcnow()
    start_time = end_time - timedelta(days=days)
    
    # LCU 관련 메트릭들
    metrics = [
        'ConsumedLCUs',
        'NewConnectionCount', 
        'ActiveConnectionCount',
        'ProcessedBytes',
        'RuleEvaluations'
    ]
    
    for metric in metrics:
        response = cloudwatch.get_metric_statistics(
            Namespace='AWS/ApplicationELB',
            MetricName=metric,
            Dimensions=[
                {
                    'Name': 'LoadBalancer',
                    'Value': load_balancer_name
                }
            ],
            StartTime=start_time,
            EndTime=end_time,
            Period=3600,  # 1시간 단위
            Statistics=['Average', 'Maximum']
        )
        
        if response['Datapoints']:
            datapoints = sorted(response['Datapoints'], key=lambda x: x['Timestamp'])
            avg_value = sum(dp['Average'] for dp in datapoints) / len(datapoints)
            max_value = max(dp['Maximum'] for dp in datapoints)
            
            print(f"{metric}:")
            print(f"  평균: {avg_value:.2f}")
            print(f"  최대: {max_value:.2f}")
            
            # 비용 계산 (ConsumedLCUs의 경우)
            if metric == 'ConsumedLCUs':
                hourly_cost = avg_value * 0.008
                monthly_cost = hourly_cost * 24 * 30
                print(f"  예상 월 LCU 비용: ${monthly_cost:.2f}")
            print()

# 실제 모니터링 실행
monitor_lcu_usage('app/consolidated-alb/1234567890123456')
```

#### 규칙 최적화 분석
```python
def analyze_rule_performance():
    """라우팅 규칙 성능 분석 및 최적화 제안"""
    
    elbv2 = boto3.client('elbv2')
    cloudwatch = boto3.client('cloudwatch')
    
    # 리스너 규칙 조회
    listener_arn = "arn:aws:elasticloadbalancing:us-east-1:123456789012:listener/app/consolidated-alb/1234567890123456/1234567890123456"
    rules = elbv2.describe_rules(ListenerArn=listener_arn)
    
    rule_stats = []
    
    for rule in rules['Rules']:
        if rule['Priority'] != 'default':
            # 각 규칙별 요청 수 조회 (타겟 그룹 기준)
            for action in rule['Actions']:
                if action['Type'] == 'forward':
                    target_group_arn = action['TargetGroupArn']
                    target_group_name = target_group_arn.split('/')[-2]
                    
                    # 타겟 그룹별 요청 수 조회
                    response = cloudwatch.get_metric_statistics(
                        Namespace='AWS/ApplicationELB',
                        MetricName='RequestCount',
                        Dimensions=[
                            {
                                'Name': 'TargetGroup',
                                'Value': target_group_name
                            }
                        ],
                        StartTime=datetime.utcnow() - timedelta(days=1),
                        EndTime=datetime.utcnow(),
                        Period=3600,
                        Statistics=['Sum']
                    )
                    
                    if response['Datapoints']:
                        total_requests = sum(dp['Sum'] for dp in response['Datapoints'])
                        rule_stats.append({
                            'priority': rule['Priority'],
                            'path': rule['Conditions'][0]['Values'][0] if rule['Conditions'] else 'N/A',
                            'requests': total_requests
                        })
    
    # 요청 수 기준 정렬 (내림차순)
    rule_stats.sort(key=lambda x: x['requests'], reverse=True)
    
    print("규칙 성능 분석 결과:")
    print("Priority | Path | Requests (24h)")
    print("-" * 40)
    
    for i, stat in enumerate(rule_stats):
        print(f"{stat['priority']:8} | {stat['path']:20} | {stat['requests']:10.0f}")
        
        # 최적화 제안
        if i < 3 and int(stat['priority']) > 100:
            print(f"  → 제안: Priority를 {(i+1)*10}으로 변경하여 규칙 평가 최적화")
    
    return rule_stats

# 분석 실행
analyze_rule_performance()
```

### 실습 3: 헬스 체크 최적화

#### 헬스 체크 설정 최적화
```bash
# 현재 헬스 체크 설정 확인
aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-targets/1234567890123456

# 헬스 체크 최적화 적용
aws elbv2 modify-target-group \
    --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-targets/1234567890123456 \
    --health-check-interval-seconds 60 \
    --health-check-timeout-seconds 5 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3 \
    --health-check-path "/health/quick" \
    --health-check-protocol HTTP \
    --health-check-port traffic-port \
    --health-check-grace-period-seconds 300
```

#### 헬스 체크 비용 계산
```python
def calculate_health_check_cost(target_count, check_interval, az_count, monthly_hours=720):
    """헬스 체크 비용 계산"""
    
    # 월간 헬스 체크 요청 수
    checks_per_hour = target_count * (3600 / check_interval) * az_count
    monthly_checks = checks_per_hour * monthly_hours
    
    # LCU 영향 계산 (규칙 평가 차원)
    lcu_from_health_checks = monthly_checks / (1000 * monthly_hours)  # 시간당 1000개 기준
    
    # 비용 계산
    monthly_lcu_cost = lcu_from_health_checks * 0.008 * monthly_hours
    
    print(f"헬스 체크 설정:")
    print(f"  타겟 수: {target_count}")
    print(f"  체크 간격: {check_interval}초")
    print(f"  가용 영역: {az_count}개")
    print(f"  월간 헬스 체크 요청: {monthly_checks:,.0f}")
    print(f"  LCU 영향: {lcu_from_health_checks:.4f}")
    print(f"  월 추가 비용: ${monthly_lcu_cost:.2f}")
    
    return monthly_lcu_cost

# 최적화 전후 비교
print("=== 최적화 전 (30초 간격) ===")
cost_before = calculate_health_check_cost(10, 30, 3)

print("\n=== 최적화 후 (60초 간격) ===")
cost_after = calculate_health_check_cost(10, 60, 3)

print(f"\n월 절감액: ${cost_before - cost_after:.2f}")
```

---

## 📝 SAA-C03 시험 대비 퀴즈

### 문제 1 (시험 출제 빈도: 매우 높음)
한 회사가 15개의 마이크로서비스를 운영하고 있으며, 각각 개별 ALB를 사용하여 월 $243의 기본 요금이 발생하고 있습니다. 모든 서비스는 HTTP/HTTPS 트래픽을 처리하며 유사한 보안 요구사항을 가지고 있습니다. 가장 비용 효율적인 최적화 방법은?

A) 모든 서비스를 하나의 NLB로 통합
B) 경로 기반 라우팅을 사용하여 3개의 ALB로 통합
C) 각 서비스를 CLB로 변경
D) Auto Scaling을 사용하여 ALB 수 동적 조정

**정답: B) 경로 기반 라우팅을 사용하여 3개의 ALB로 통합**

**상세 해설:**
- 15개 ALB → 3개 ALB로 통합 시 월 $194.40 절감 (80% 절감)
- 경로 기반 라우팅(/api/users/*, /api/orders/* 등)으로 서비스별 트래픽 분리
- HTTP/HTTPS 트래픽에는 ALB가 최적화되어 있음
- A) NLB는 TCP/UDP 트래픽용으로 HTTP 고급 기능 제한
- C) CLB는 더 비싸고 기능 제한적
- D) Auto Scaling은 로드 밸런서 수 조정 불가

### 문제 2 (시험 출제 빈도: 높음)
ALB의 LCU 비용이 예상보다 높게 나오고 있습니다. CloudWatch 메트릭을 확인한 결과 RuleEvaluations가 시간당 5,000개로 가장 높은 값을 보이고 있습니다. 가장 효과적인 최적화 방법은?

A) 더 많은 타겟을 추가하여 부하 분산
B) 자주 매칭되는 규칙을 낮은 우선순위로 이동
C) 자주 매칭되는 규칙을 높은 우선순위로 이동
D) 모든 규칙을 와일드카드 패턴으로 변경

**정답: C) 자주 매칭되는 규칙을 높은 우선순위로 이동**

**상세 해설:**
- ALB는 우선순위 순서대로 규칙을 평가하므로 자주 매칭되는 규칙을 상위에 배치하면 평가 횟수 감소
- 현재 5,000개 평가 → 최적화 후 2,000개로 감소 가능 (60% 절감)
- LCU 기준: 시간당 1,000개 규칙 평가이므로 5 LCU → 2 LCU로 감소
- A) 타겟 추가는 규칙 평가와 무관
- B) 낮은 우선순위로 이동하면 더 많은 평가 필요
- D) 와일드카드만으로는 근본적 해결 불가

### 문제 3 (시험 출제 빈도: 중간)
게임 서버 클러스터에서 TCP 트래픽을 처리하기 위해 로드 밸런서를 선택해야 합니다. 요구사항은 다음과 같습니다: 초저지연(마이크로초), 정적 IP 주소, 수백만 RPS 처리. 가장 적합한 로드 밸런서는?

A) Application Load Balancer (ALB)
B) Network Load Balancer (NLB)  
C) Classic Load Balancer (CLB)
D) 여러 ALB를 조합하여 사용

**정답: B) Network Load Balancer (NLB)**

**상세 해설:**
- NLB는 TCP/UDP 트래픽에 최적화되어 마이크로초 단위 지연시간 제공
- 정적 IP 주소 지원으로 방화벽 설정 단순화
- 수백만 RPS 처리 가능한 고성능
- NLCU 비용도 ALB의 LCU보다 25% 저렴 ($0.006 vs $0.008)
- A) ALB는 HTTP/HTTPS 전용으로 TCP 게임 트래픽에 부적합
- C) CLB는 성능 제한 및 높은 비용
- D) ALB 조합은 복잡성만 증가

### 문제 4 (시험 출제 빈도: 높음)
웹 애플리케이션에서 ALB를 사용하고 있으며, 10개의 EC2 인스턴스가 3개 AZ에 분산되어 있습니다. 현재 헬스 체크 간격이 30초로 설정되어 있어 월 777,600개의 헬스 체크 요청이 발생하고 있습니다. 비용을 최적화하면서 안정성을 유지하는 방법은?

A) 헬스 체크를 완전히 비활성화
B) 헬스 체크 간격을 60초로 변경
C) 모든 인스턴스를 하나의 AZ로 이동
D) 헬스 체크 경로를 더 복잡한 로직으로 변경

**정답: B) 헬스 체크 간격을 60초로 변경**

**상세 해설:**
- 헬스 체크 간격을 30초 → 60초로 변경하면 요청 수 50% 감소
- 월 777,600개 → 388,800개로 감소하여 LCU 비용 절감
- 60초 간격도 충분히 빠른 장애 감지 제공 (일반적으로 30-120초 권장)
- A) 헬스 체크 비활성화는 장애 감지 불가로 위험
- C) 단일 AZ는 가용성 위험 증가
- D) 복잡한 헬스 체크는 오히려 비용 증가

### 문제 5 (시험 출제 빈도: 높음)
금융 회사에서 모든 인바운드 및 아웃바운드 트래픽이 보안 어플라이언스(방화벽, IDS/IPS)를 통과해야 하는 규정 준수 요구사항이 있습니다. 현재 각 서비스별로 개별 보안 어플라이언스를 운영하고 있어 복잡성과 비용이 높습니다. 가장 적절한 아키텍처는?

A) Application Load Balancer와 WAF 조합
B) Network Load Balancer와 Security Groups 조합  
C) Gateway Load Balancer와 중앙집중식 보안 어플라이언스
D) 각 서비스에 개별 Classic Load Balancer 배치

**정답: C) Gateway Load Balancer와 중앙집중식 보안 어플라이언스**

**상세 해설:**
- GWLB는 Layer 3에서 동작하여 모든 IP 패킷을 투명하게 보안 어플라이언스로 전달
- GENEVE 프로토콜을 사용하여 기존 네트워크 구조 변경 없이 보안 계층 삽입
- 중앙집중식 보안 정책 관리로 규정 준수 요구사항 충족
- 보안 어플라이언스의 Auto Scaling과 고가용성 제공
- A) WAF는 웹 애플리케이션 보안만 담당, 모든 트래픽 검사 불가
- B) Security Groups는 stateful 방화벽이지만 고급 보안 검사 기능 제한
- D) 개별 CLB는 복잡성과 비용만 증가

### 문제 6 (시험 출제 빈도: 중간)
레거시 애플리케이션이 Classic Load Balancer(CLB)를 사용하고 있어 월 $25의 기본 요금과 추가 데이터 처리 비용이 발생하고 있습니다. 애플리케이션은 HTTP 트래픽만 처리하며 고급 라우팅 기능은 필요하지 않습니다. 가장 적절한 마이그레이션 전략은?

A) CLB를 그대로 유지 (안정성 우선)
B) ALB로 마이그레이션하여 고급 기능 활용
C) NLB로 마이그레이션하여 성능 향상
D) 여러 CLB를 병렬로 구성

**정답: B) ALB로 마이그레이션하여 고급 기능 활용**

**상세 해설:**
- CLB($25/월) → ALB($16.20/월 + LCU)로 마이그레이션하면 기본 요금 35% 절감
- 소규모 트래픽에서는 LCU 비용이 낮아 전체적으로 비용 절감
- ALB는 더 나은 성능, 보안, 모니터링 기능 제공
- 향후 확장성과 고급 기능 활용 가능
- A) CLB는 레거시로 신규 기능 업데이트 없음
- C) NLB는 HTTP 트래픽에 최적화되지 않음
- D) 여러 CLB는 비용만 증가

---

## 🔗 AWS 공식 문서 참고 자료

### 로드 밸런서 요금 및 최적화
- [Elastic Load Balancing 요금](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Application Load Balancer 사용 설명서](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
- [Network Load Balancer 사용 설명서](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/)
- [Gateway Load Balancer 사용 설명서](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/)

### 성능 최적화
- [로드 밸런서 성능 최적화](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [헬스 체크 구성](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [연결 드레이닝](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html#deregistration-delay)

### 모니터링 및 분석
- [CloudWatch 메트릭](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html)
- [액세스 로그](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
- [AWS X-Ray 통합](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-request-tracing.html)

### 마이그레이션 가이드
- [CLB에서 ALB로 마이그레이션](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-migrate-classic-to-application.html)
- [로드 밸런서 비교](https://aws.amazon.com/elasticloadbalancing/features/)
- [아키텍처 모범 사례](https://aws.amazon.com/architecture/well-architected/)

### Gateway Load Balancer 전용 자료
- [Gateway Load Balancer 개요](https://aws.amazon.com/elasticloadbalancing/gateway-load-balancer/)
- [GWLB 아키텍처 가이드](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [보안 어플라이언스 통합 가이드](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/getting-started.html)
- [GENEVE 프로토콜 이해](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/how-elastic-load-balancing-works.html)
