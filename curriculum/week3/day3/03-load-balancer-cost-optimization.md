# 로드 밸런서 비용 최적화

## 🎯 학습 목표
- ALB, NLB, CLB의 비용 구조 및 선택 기준 완전 이해
- 로드 밸런서 통합을 통한 비용 절감 전략 습득
- 타겟 그룹 최적화 및 헬스 체크 비용 관리 방법 학습
- 실제 워크로드에서의 로드 밸런서 비용 효율성 분석

## 📚 로드 밸런서 유형별 비용 분석

### 1. 로드 밸런서 비용 구조 개요
> **비유**: 교통 정리 시스템 - 기본 운영비 + 처리량에 따른 추가 비용

```mermaid
graph TB
    A[로드 밸런서 비용] --> B[고정 비용]
    A --> C[변동 비용]
    
    B --> B1[시간당 운영 비용]
    B --> B2[로드 밸런서 용량 단위]
    
    C --> C1[처리된 바이트 수]
    C --> C2[규칙 평가 수]
    C --> C3[새 연결 수]
    
    style B fill:#ffcdd2
    style C fill:#c8e6c9
```

### 2. 로드 밸런서 유형별 상세 비용

#### Application Load Balancer (ALB)
```
고정 비용:
- 시간당 기본 요금: $0.0225/시간 ($16.20/월)
- Load Balancer Capacity Unit (LCU): $0.008/시간

LCU 계산 기준 (시간당 최대값):
- 새 연결: 25개
- 활성 연결: 3,000개
- 처리된 바이트: 1GB
- 규칙 평가: 1,000개

적합한 사용 사례:
- HTTP/HTTPS 트래픽
- 마이크로서비스 아키텍처
- 콘텐츠 기반 라우팅 필요
- SSL 종료 필요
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